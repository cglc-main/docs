# Rebuilding a node

A node is replaced by a fresh Debian 13 with the same name and addresses, from its cloud-init
(`tofu output cloud_init`, rendered from `hosts/cloud-init.yaml`). cglc-1 is the k3s server, cglc-2 and cglc-3
are agents (`server_node` in `tofu/nodes.tf`).

## An agent

It rejoins the cluster on its own.

1. Drain it: `kubectl drain cglc-N --ignore-daemonsets --delete-emptydir-data`.
2. Remove it from the cluster: `kubectl delete node cglc-N`.
3. Rebuild (commands in [initial-release.md](initial-release.md), step 3). Its local-path volumes are erased:
   a Postgres instance there is recreated with `kubectl cnpg destroy pg <instance> -n data` (on another node or on
   this one once it is back); vmsingle or vlsingle start with an empty history.
4. Back into the mesh at the same address (below).

## The server

Rebuilding cglc-1 erases etcd, the cluster state. Its cloud-init starts an empty cluster (`cluster-init`), so a
rebuild is always followed by a restore of the last etcd snapshot from R2 ([restore.md](restore.md), "Cluster
state"). Before a planned rebuild, take a snapshot: `k3s etcd-snapshot save` on cglc-1.

## Back into the mesh

At the same address 100.64.0.N (k3s's `tls-san` and the `*.int` records expect it): delete the old machine in
Headscale (`headscale nodes delete`), then restart Headscale
(`kubectl -n headscale rollout restart deploy/headscale`). Headscale hands out addresses after the last one it gave,
and only a restart makes it start again from the lowest free one. Then on the node
`tailscale up --login-server https://hs.bulbashenko.com --authkey <key> --accept-dns=false` (a new key, as in
[initial-release.md](initial-release.md) step 5) and check `tailscale ip -4`. For cglc-1, kubectl goes through the
SSH tunnel of [initial-release.md](initial-release.md) step 4 until it is back in the mesh.
