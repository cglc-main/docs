# Architecture

## Shape

```mermaid
flowchart TB
    internet((Internet)) -->|Floating IPv4| fw[Hetzner firewall]
    fw --> traefik[Traefik on every node<br/>host network]
    subgraph nodes[3 × Hetzner CX23 · Debian 13 · k3s: 1 server with embedded etcd, 2 agents]
      traefik --> apps[auth · site · Nextcloud · Stalwart · Headscale]
      apps --> pg[(Postgres pg<br/>2 instances)]
      mon[VictoriaMetrics · VictoriaLogs · Grafana]
    end
    pg -->|WAL, nightly base backups| r2[(Cloudflare R2)]
    headscale_db[Headscale SQLite] -->|Litestream| r2
    apps -->|SMB 3| sb[(Storage Box 1 TB<br/>Nextcloud files · mail)]
    mesh[Tailnet devices] -->|*.int.bulbashenko.com| traefik
```

- **Nodes.** Three CX23 (2 vCPU, 4 GB, 40 GB) in one location, on three different physical hosts (placement group
  `cluster`, type `spread`). cglc-1 is the k3s server (control plane, etcd with one member); cglc-2 and cglc-3 are
  agents. All three run workloads. Private network `10.0.1.0/24`; pod traffic between nodes is encrypted (Flannel
  `wireguard-native`). Why one server: [decisions.md](decisions.md).
- **Entry.** One Floating IPv4. keepalived on the nodes gives it to a node whose Traefik answers `/ping`, through the
  Hetzner API. Traefik runs on every node on the host network (it sees clients' real addresses) and implements the
  Gateway API: one Gateway `traefik/main`, one Let's Encrypt certificate for `bulbashenko.com`, `*.bulbashenko.com`,
  `*.int.bulbashenko.com`. Mail ports pass through to Stalwart with PROXY protocol. IPv4 only.
- **Admin UIs** live on `*.int.bulbashenko.com`, which resolves to the nodes' tailnet addresses (100.64.0.1–3):
  only devices in the mesh (Headscale) reach them, and Oathkeeper's forward-auth checks the group `infra-admins`
  for UIs without a login of their own. Grafana and the Flux web UI sign in through the SSO and also admit
  `infra-viewers`, read-only; so does kubectl (OIDC, the API on `100.64.0.1:6443`). Who gets what:
  [access.md](access.md).
- **Sign-in** for everything is the SSO at `auth.bulbashenko.com` ([services/auth.md](services/auth.md)).

## Where data lives

No service keeps state on an agent that is not also elsewhere: a lost agent loses nothing, and every pod can start
on another node. The server holds the cluster state (etcd); losing its disk means restoring the last snapshot
([operations/restore.md](operations/restore.md)).

| Data | Where | Protection |
|---|---|---|
| Postgres (auth, site, Nextcloud, Stalwart metadata) | CloudNativePG `pg`, two instances on two nodes (the agents preferred), synchronous while both run | WAL + nightly base backups in R2, 14 days, point-in-time recovery |
| Nextcloud files, its `config.php` | Storage Box sub-account `nextcloud` (SMB 3, encrypted) | Storage Box snapshots |
| Mail bodies | Storage Box sub-account `stalwart` | Storage Box snapshots |
| Headscale | SQLite in an emptyDir, streamed by Litestream | R2 (continuous), restored on every start |
| Cluster state | etcd on the server (cglc-1) | Snapshots to R2 every 6 hours, kept 2 days |
| Metrics and logs | VictoriaMetrics, VictoriaLogs on a node's disk (`local-path`) | None: history only, 14 days |
| Everything else | Git (this org), secrets encrypted with SOPS | GitHub |

## Memory

The previous clusters failed by running out of memory. Here every layer is standard Kubernetes or a standard tool:

1. **kubelet protects the node** (`hosts/cloud-init.yaml`): memory is reserved for the system and k3s, and pods are
   evicted before the kernel's OOM killer could reach k3s or etcd. The reserve depends on the role.
   - **Server** (cglc-1): 1750 MiB, measured, not GKE's formula (that one assumes the control plane runs elsewhere):
     a k3s server with etcd used 1.5–1.65 GB without page cache, close to the 1606 MB in k3s's own resource
     profiling. With three servers this was ~1.4 GiB on every node (4.2 of the cluster's 11.7 GiB, more than all pods
     together), which is why there is one server now. It runs with `GOGC=50` (`/etc/default/k3s`): Go's default lets
     its heap grow to twice the live heap (~500 MiB) before each collection, 50 to 1.5 times, for more frequent GC.
   - **Agents** (cglc-2, cglc-3): 275 MB, k3s's resource profiling for an agent (kubelet and k3s agent), until the
     agents have run a week; then the measured peak replaces it.

   Measure on Grafana's **Resources** dashboard, panel *k3s memory* (the cgroup `k3s.service` on the server,
   `k3s-agent.service` on the agents, against the reserve), and again after a k3s minor upgrade. cloud-init writes
   `/etc/rancher/k3s/kubelet.yaml` only on a rebuild; on a running node edit it and restart `k3s` or `k3s-agent`, one
   node at a time (pods keep running). The scheduler and the pods' cgroup (`kubepods`) see only what is left: about
   2 GB on the server, about 3.3 GB on an agent.
2. **zram swap** (half the RAM, zstd) with kubelet's `LimitedSwap`: cheap memory for pages nobody touches. The
   scheduler counts only requests, and VPA sizes requests from the working set, which does not include swapped
   pages; so a pod's request is what it keeps in RAM, and its cold pages live in zram. `LimitedSwap` decides who may
   swap and how much: a container gets swap in proportion to its request (request / RAM × swap, about half its
   request here), and pods that are `BestEffort`, `Guaranteed` or `system-node-critical` / `system-cluster-critical`
   get none. That is why our own components use `tier-0` instead of the system classes and every pod has requests.
   Flux keeps `system-cluster-critical` (its controllers start before Flux applies the classes), and so does what k3s
   ships (CoreDNS, metrics-server). k3s itself barely swaps (Go's GC touches its whole live heap; etcd must not wait
   on swap). Grafana's **Resources** dashboard shows who is in swap, each pod's swap and its allowance, and the swap
   traffic: steady swap-in means the node is short of RAM.
3. **VPA** keeps every workload's requests at what it really uses, and never touches limits. Mode `Recreate`: the
   updater recreates a pod whose request has drifted from the recommendation (outside the recommended range at once;
   otherwise after 12 h when it is 10 % off), and the new pod gets the current recommendation. A single-replica pod
   restarts for that, about a minute (`--min-replicas=1`; the default 2 never touched them, and most of ours have one
   replica). At most one eviction every 5 minutes (`--eviction-rate-limit`): without a limit the updater once
   evicted 22 pods in 4 minutes, their startups peaked together and pods whose new request fit no node stayed
   Pending. VPA does not check that an evicted pod fits somewhere (its known limitations); the priority tiers
   decide who waits. Where Goldilocks does not run (`kube-system`, `system-upgrade`), the descheduler, kured and
   system-upgrade-controller have their own VPAs (`configs/vpa-outside-goldilocks.yaml`); the rest of `kube-system`
   (CoreDNS, metrics-server) keeps k3s's requests. Not in place: kubelet refuses in-place resize for containers with
   swap. Not `Initial` (requests only at pod creation): requests went stale, the scheduler counted ~1.5 GiB more than
   pods used, and a pod pinned to its node stayed Pending. Memory requests follow each pod's typical hourly peak
   (`--target-memory-percentile=0.5`, VPA's default is the 90th; `--memory-aggregation-interval=1h` × 192, 8 days,
   VPA's default is one peak a day): pods peak at different times, and the sum of every pod's worst peak does not fit
   the nodes even though their real use does. With one peak a day the request was mostly a pod's start, after which
   its cold pages move to zram: VPA-sized pods requested 3.7 GiB and used 1.8 GiB (2026-11-29). The margin on top is
   5 % (default 15 %). A rarer peak is covered by zram and eviction in priority order. Goldilocks creates the VPAs for
   every namespace with `components/defaults`, and shows them at
   `goldilocks.int.bulbashenko.com`. vmsingle is the exception (VPA off): VictoriaMetrics sizes its caches from its
   limit, so VPA would only follow the limit. Postgres's pods belong to CloudNativePG, not to a Deployment, so they are
   not sized this way. VPA learns only from running pods: one whose recommendation fits no node stays Pending with the
   old recommendation (~8 days of history). After fixing its usage, delete its VPA and VerticalPodAutoscalerCheckpoints;
   Goldilocks recreates the VPA empty and the pod starts on the LimitRange default.
4. **LimitRange** in every app namespace: no pod runs without requests.
5. **Priorities** (`infrastructure/crds/priority-classes.yaml`). `tier-0` (Traefik, the SMB driver, the descheduler,
   node-exporter, vlagent) is never preempted by an app; `tier-1` (auth, site, Postgres, Stalwart, Headscale) stays;
   `tier-2` (the default: Nextcloud, controllers) next; `tier-3` (monitoring) goes first. CloudNativePG's operator is
   `tier-1` too: it, not the instances, promotes a replica when the primary's node is lost, and after a node loss
   `tier-2` may not all fit on the two nodes left. Monitoring's per-node agents
   are `tier-0`: they cannot move to another node, so preempting them left a node without metrics and logs. `tier-0`
   is the highest class of our own, below Kubernetes' system classes, so its pods may swap (point 2). vmsingle and
   vlsingle are `tier-2` for the same reason as the agents: their local-path volumes pin them to one node, so they
   preempt the rest of monitoring, which can move. The descheduler (a Deployment, every 10 minutes) spreads
   two-replica apps again once a lost node is back; it never evicts `tier-0` (`priorityThreshold`).
6. **Alerts**: the standard kube-prometheus rules (OOM kills, memory pressure, overcommit) reach Telegram.

Watch real usage in Goldilocks and Grafana before adding anything heavy (Matrix is the next candidate).

## High availability

The cluster loses an **agent** without anyone acting; everything is back in about 1–2 minutes. It does **not**
heal itself when the **server** (cglc-1) is lost: there is no API, so nothing is rescheduled, no Postgres failover
happens, and Services keep sending part of their traffic to the pods that were on cglc-1 (their endpoints are not
updated without the API). Pods on the agents keep running, and the site keeps answering from them, partly. Someone
brings cglc-1 back: a reboot, or a rebuild and a restore of etcd ([operations/lost-node.md](operations/lost-node.md)).
This is the price of the memory one server saves ([decisions.md](decisions.md)).

| Part | How | Agent lost | Server lost |
|---|---|---|---|
| Entry | Floating IP + keepalived, Traefik on every node | seconds | seconds |
| Control plane | one k3s server, etcd snapshots to R2 | nothing to do | down until cglc-1 is back |
| Cluster DNS | k3s's CoreDNS, kept at two replicas (`configs/coredns.yaml`) | nothing to do | the replica on cglc-1 still gets queries: lookups fail in part |
| Pods of the lost node | moved after 30 s (`default-*-toleration-seconds`) | ~1–1.5 min | not moved |
| Postgres | two instances, the agents preferred; replica promoted by CloudNativePG's operator (`tier-1`); no committed transaction lost | ~30 s | a primary on an agent keeps serving; one on cglc-1 waits for it |
| auth, site | two replicas on different nodes | nothing to do | the replica on an agent serves; requests to the one on cglc-1 fail |
| Stalwart, Headscale, Nextcloud | one replica, nothing on the node | ~1–1.5 min; mail senders retry, the mesh works without Headscale | down if it ran on cglc-1 |
| Monitoring | one instance on a node's disk, on purpose | waits for the node; the dead man's switch reports it | the same |
| Maintenance | kured and system-upgrade-controller, one node at a time (the server first), with PodDisruptionBudgets | nothing to do | — |

A planned restart of cglc-1 (kured, a k3s upgrade) drains it first, so its pods are on the agents before the API
goes down for the restart.

Outside dependencies: Cloudflare (DNS), the Storage Box (Nextcloud's and the site's files, mail bodies: while it
is unreachable, pages render without media and incoming mail waits at the senders), R2 (backups and Litestream:
while it is unreachable everything runs and catches up later).
