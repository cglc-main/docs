# Restoring

| What | From | How |
|---|---|---|
| Postgres (all apps' databases) | R2, `pg/pg-<major>/` (WAL + nightly base backups, 14 days), one folder per Postgres major: `pg/pg-19/` now; `pg/pg/` holds Postgres 18 up to its upgrade on 2026-12-06 | A new Cluster with `bootstrap.recovery` from the ObjectStore `r2` (point in time optional, within one major). Test into a scratch cluster first: copy `configs/postgres/cluster.yaml` as `pg-restore` with `bootstrap: { recovery: { source: pg } }`, `externalClusters: [{ name: pg, plugin: { name: barman-cloud.cloudnative-pg.io, parameters: { barmanObjectName: r2, serverName: pg-19 } } }]`. |
| Headscale | R2, `headscale/` (Litestream) | Automatic on every start. A point in time: `litestream restore -timestamp <RFC3339>` in a pod with the same Secret. |
| Nextcloud files, `config.php` | Storage Box snapshots | Hetzner console → Storage Box → Snapshots, or the read-only `.zfs/snapshot/` in the share. |
| Mail bodies | Storage Box snapshots (sub-account `stalwart`); metadata with Postgres | Restore both to the same moment. |
| Cluster state (etcd) | R2, `etcd/` (every 6 h from cglc-1, 2 days) | On the server, below. |
| Everything else | Git | Flux reapplies it. |

## Cluster state

When cglc-1 has lost its disk, or the cluster state itself is broken. The steps are k3s's own (docs.k3s.io,
"etcd-snapshot", restoring snapshots); the snapshot carries the cluster's CA and keys, encrypted with the server
token, which is `k3s_token` in `tofu/secrets.sops.json` and must not have changed since.

1. On cglc-2 and cglc-3: `k3s-killall.sh` (stops k3s and its pods, so nothing writes to the old cluster or to the
   empty one cglc-1 starts with).
2. Rebuild cglc-1 if its disk is gone ([rebuild-node.md](rebuild-node.md), "The server"). Its cloud-init starts an
   empty cluster with the R2 settings in `/etc/rancher/k3s/config.yaml`.
3. On cglc-1: `k3s etcd-snapshot ls` lists the snapshots in R2; pick the last one taken before the problem.
4. On cglc-1: `systemctl stop k3s`, then `k3s server --cluster-reset --cluster-reset-restore-path=<snapshot name>`
   (only the name: the S3 settings come from `config.yaml`). It ends with "restart without --cluster-reset flag now".
5. On cglc-1: `systemctl start k3s`. On cglc-2 and cglc-3: `systemctl start k3s-agent`.
6. `kubectl get nodes`: the three nodes Ready. Flux reapplies what changed after the snapshot. kubectl goes through
   the SSH tunnel of [initial-release.md](initial-release.md) step 4 until cglc-1 is back in the mesh.
