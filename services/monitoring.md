# Monitoring

One chart, victoria-metrics-k8s-stack (`infra/clusters/prod/monitoring/`), tier-3 except the per-node agents
(node-exporter, vlagent: `tier-0`) and the two stores pinned to a node by their volumes (vmsingle,
vlsingle: `tier-2`).

| | Where |
|---|---|
| Grafana | `grafana.int.bulbashenko.com` (SSO for `infra-admins` and `infra-viewers`; `infra-admins` are GrafanaAdmin, everyone else Viewer). Break-glass: user `_admin` at `/login?disableAutoLogin`, Secret `grafana-admin`. Only the Prometheus (VictoriaMetrics) and Alertmanager datasources are loaded: Grafana 13 runs each bundled datasource as its own process, so the others are listed in `disable_plugins`, and the catalog apps are off (`preinstall_disabled`). A new datasource type: remove it from that list first. The datasources are read once at start by an init container (an init container's request does not add to the pod's, ~96 MiB less room): a changed datasource needs `kubectl -n monitoring rollout restart deploy/vm-grafana`. Dashboards are still picked up live. |
| Our dashboards | **Health** (is anything broken; every tile green at 0) and **Resources** (memory, swap, CPU, disk) in Grafana; JSON in `infra/clusters/prod/monitoring/dashboards/` |
| Logs (VictoriaLogs, 14 days) | `logs.int.bulbashenko.com` (UI at `/select/vmui`) |
| Requests and VPA recommendations | `goldilocks.int.bulbashenko.com` |
| Flux | `flux.int.bulbashenko.com` (SSO for `infra-admins` and `infra-viewers`). The UI acts as the person, with the groups of their token, so the cluster's RBAC decides: `infra-admins` → `flux-web-admin` (reconcile, suspend, resume), `infra-viewers` → `infra-viewer` (read, no Secrets, no actions) |
| Alerts | Telegram (Alertmanager; Flux failures directly) |

- **Alert rules** are the standard kube-prometheus ones, and the group `r2` (in `release/stack.yaml`). `Watchdog`
  pings healthchecks.io every minute; when the pings stop, healthchecks.io tells Telegram (the dead man's switch).
- **R2's free tier** (10 GB-month of storage, 1 million Class A and 10 million Class B operations a month) has no cap
  of Cloudflare's; the cap is the R2 guard ([operations/r2-guard.md](../operations/r2-guard.md)). These alerts come
  earlier. `cloudflare-exporter` (`monitoring/cloudflare-exporter/`; user token `cglc-r2-metrics`, Account Analytics
  Read and Account Settings Read: exporter 0.2.3 exits on an account token) reads Cloudflare's analytics every minute.
  `R2StorageNearFreeTier` fires above 8 GB for an hour; `R2ClassAOperationsOverFreeTier` /
  `R2ClassBOperationsOverFreeTier` when one day (UTC) uses more than a 31st of the month's operations;
  `R2UsageUnknown` when the exporter reports nothing for an hour; `R2GuardNotRunning` / `R2GuardFailing` when the
  guard has not run for 30 minutes or throws. Not covered: an exporter that keeps reporting the last value it read
  (its errors are only in its logs).
- **Logs for an agent or a terminal:** VictoriaLogs' CLI `vlogscli -datasource.url=https://logs.int.bulbashenko.com/select/logsql/query`
  from a device in the mesh (forward-auth needs a browser session; on a node use the Service
  `vlsingle-vm.monitoring:9428` directly). LogsQL, e.g. `_time:1h kubernetes.pod_namespace:auth error`.

## Reading memory

Resources shows memory two ways, both out of the node's physical RAM (3.74 GiB on a CX23):

- **Physical:** pods (working set) + k3s (the cgroup `k3s.service` on the server, `k3s-agent.service` on the agents:
  k3s and containerd, the number kubeReserved is sized by) + system (OS, kernel) + available.
- **Scheduler:** k3s reserve (`capacity − allocatable`: kubeReserved, 1750Mi on the server and 275M on the agents, + eviction 100Mi) + pods' requests (set by
  VPA, native sidecars included, completed pods left out) + free for new pods.

The chart's dashboards show memory over 100 % because they divide the whole node's usage, k3s included, by
allocatable, which already excludes k3s. "Fits after losing a node?" over 100 % is what the alert
`KubeMemoryOvercommit` reports: when a node dies, the lowest tiers stay Pending. It assumes the largest node is the
one lost, an agent; without the server nothing is rescheduled anyway.
