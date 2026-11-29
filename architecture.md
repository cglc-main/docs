# Architecture

## Shape

```mermaid
flowchart TB
    internet((Internet)) -->|Floating IPv4| fw[Hetzner firewall]
    fw --> traefik[Traefik on every node<br/>host network]
    subgraph nodes[3 × Hetzner CX23 · Debian 13 · k3s servers, embedded etcd]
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
  `cluster`, type `spread`). All three are k3s servers (control plane and etcd) and run workloads. Private network `10.0.1.0/24`;
  pod traffic between nodes is encrypted (Flannel `wireguard-native`).
- **Entry.** One Floating IPv4. keepalived on the nodes gives it to a node whose Traefik answers `/ping`, through the
  Hetzner API. Traefik runs on every node on the host network (it sees clients' real addresses) and implements the
  Gateway API: one Gateway `traefik/main`, one Let's Encrypt certificate for `bulbashenko.com`, `*.bulbashenko.com`,
  `*.int.bulbashenko.com`. Mail ports pass through to Stalwart with PROXY protocol. IPv4 only.
- **Admin UIs** live on `*.int.bulbashenko.com`, which resolves to the nodes' tailnet addresses (100.64.0.1–3):
  only devices in the mesh (Headscale) reach them, and Oathkeeper's forward-auth checks the group `infra-admins`
  for UIs without a login of their own.
- **Sign-in** for everything is the SSO at `auth.bulbashenko.com` ([services/auth.md](services/auth.md)).

## Where data lives

No service keeps state on a node: a lost node loses nothing, and every pod can start on another node.

| Data | Where | Protection |
|---|---|---|
| Postgres (auth, site, Nextcloud, Stalwart metadata) | CloudNativePG `pg`, two instances on two nodes, synchronous while both run | WAL + nightly base backups in R2, 14 days, point-in-time recovery |
| Nextcloud files, its `config.php` | Storage Box sub-account `nextcloud` (SMB 3, encrypted) | Storage Box snapshots |
| Mail bodies | Storage Box sub-account `stalwart` | Storage Box snapshots |
| Headscale | SQLite in an emptyDir, streamed by Litestream | R2 (continuous), restored on every start |
| Cluster state | etcd on the three nodes | Snapshots to R2 every 6 hours |
| Metrics and logs | VictoriaMetrics, VictoriaLogs on a node's disk (`local-path`) | None: history only, 14 days |
| Everything else | Git (this org), secrets encrypted with SOPS | GitHub |

## Memory

The previous clusters failed by running out of memory. Here every layer is standard Kubernetes or a standard tool:

1. **kubelet protects the node** (`hosts/cloud-init.yaml`): 1750 MiB reserved for the system and k3s, and pods are
   evicted before the kernel's OOM killer could reach k3s or etcd. The reserve is measured, not GKE's formula (that
   one assumes the control plane runs elsewhere; here every node is a k3s server with etcd): k3s's memory without
   page cache is 1.5–1.65 GB per node, close to the 1606 MB in k3s's own resource profiling. Check it after a k3s
   minor upgrade: `kubectl get --raw /api/v1/nodes/<node>/proxy/stats/summary`, system container `kubelet` (that is
   the whole k3s process). The scheduler and the pods' cgroup (`kubepods`) see only what is left: about 2 GB a node.
   k3s is the biggest consumer of memory in the cluster (1.5–1.7 GiB a node, peaks to ~2 GiB: about half the RAM).
   It runs with `GOGC=50` (`/etc/default/k3s`): Go's default lets its heap grow to twice the live heap (~500 MiB)
   before each collection, 50 to 1.5 times, for more frequent GC. cloud-init writes the file only on a rebuild; on a
   running node write it and `systemctl restart k3s`, one node at a time (pods keep running). The reserve above is
   not lowered by this on its own: measure k3s's peak after a few days and size `kubeReserved` from that.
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
   `tier-2` does not all fit on the two nodes left. Monitoring's per-node agents
   are `tier-0`: they cannot move to another node, so preempting them left a node without metrics and logs. `tier-0`
   is the highest class of our own, below Kubernetes' system classes, so its pods may swap (point 2). vmsingle and
   vlsingle are `tier-2` for the same reason as the agents: their local-path volumes pin them to one node, so they
   preempt the rest of monitoring, which can move. The descheduler (a Deployment, every 10 minutes) spreads
   two-replica apps again once a lost node is back; it never evicts `tier-0` (`priorityThreshold`).
6. **Alerts**: the standard kube-prometheus rules (OOM kills, memory pressure, overcommit) reach Telegram.

Watch real usage in Goldilocks and Grafana before adding anything heavy (Matrix is the next candidate).

## High availability

The cluster loses any one node without anyone acting; everything is back in about 1–2 minutes. Two nodes lost
means etcd has no quorum and the cluster waits for one to return: that is the limit of three nodes.

| Part | How | When a node is lost |
|---|---|---|
| Entry | Floating IP + keepalived, Traefik on every node | seconds |
| Control plane | three k3s servers, etcd quorum 2 of 3 | nothing to do |
| Cluster DNS | k3s's CoreDNS, kept at two replicas (`configs/coredns.yaml`) | nothing to do |
| Pods of the lost node | moved after 30 s (`default-*-toleration-seconds`) | ~1–1.5 min |
| Postgres | replica promoted by CloudNativePG's operator (`tier-1`: it fits on the two nodes left); no committed transaction lost | ~30 s |
| auth, site | two replicas on different nodes | nothing to do |
| Stalwart, Headscale, Nextcloud | one replica, nothing on the node | ~1–1.5 min; mail senders retry, the mesh works without Headscale |
| Monitoring | one instance on a node's disk, on purpose | waits for the node; the dead man's switch reports it |
| Maintenance | kured and system-upgrade-controller, one node at a time, with PodDisruptionBudgets | nothing to do |

Outside dependencies: Cloudflare (DNS), the Storage Box (Nextcloud's and the site's files, mail bodies: while it
is unreachable, pages render without media and incoming mail waits at the senders), R2 (backups and Litestream:
while it is unreachable everything runs and catches up later).
