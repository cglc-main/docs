# A node is down

Which node it is decides everything ([architecture.md](../architecture.md), "High availability"): cglc-2 and cglc-3
are agents, cglc-1 is the only k3s server.

## An agent (cglc-2 or cglc-3)

Nothing to do in the first minutes:
- the Floating IP moves to a node with a healthy Traefik within seconds;
- after ~1 minute the node's pods start elsewhere; Postgres's replica becomes primary;
- monitoring (tier-3) may be evicted for lack of memory: Telegram still gets the dead man's switch.

Then:
1. Hetzner console: is the server running? A reboot often fixes a hung one.
2. If it is gone for good: [rebuild-node.md](rebuild-node.md). Postgres recreates its second instance on its own
   once the node is back (or `kubectl cnpg destroy pg <instance> -n data` to make it rebuild elsewhere).

## The server (cglc-1)

Nothing heals itself: without the API nothing is rescheduled and Postgres does not fail over. What keeps working:
the Floating IP moves (keepalived does not need Kubernetes), the pods on the agents keep running, and a Postgres
primary on an agent keeps serving. Services still send part of their traffic to the pods that were on cglc-1, so
the site, the SSO and DNS lookups fail in part. The dead man's switch reports it if monitoring went down with it.

1. Hetzner console: is the server running? Reboot it. Once k3s is up, everything catches up on its own.
   Tailscale on cglc-1 cannot log in while its k3s is down (`hs.bulbashenko.com` is the Floating IP, which every
   node also holds on `lo`, so the login goes to its own Traefik), so it drops out of the mesh and SSH over the
   mesh fails. The way in: a temporary firewall rule for your address,
   `hcloud firewall add-rule cluster --direction in --protocol tcp --port 22 --source-ips <your IP>/32`
   (`delete-rule` with the same arguments afterwards), then `ssh root@cglc-1.bulbashenko.com`.
2. k3s on cglc-1 restarts every few seconds (`journalctl -u k3s`) with
   `/var/lib/rancher/k3s/server/cred/passwd newer than datastore`: the file changed after the bootstrap data in etcd
   was written (2026-12-06: `agent-token` added to a running server; k3s writes the new entry to the file but not
   to etcd, so every restart after that fails). Each restart also copies etcd to `db/etcd-tmp` (~15 MB/s of writes
   in the Hetzner graphs). On cglc-1:
   ```sh
   cp -p /var/lib/rancher/k3s/server/cred/passwd /root/passwd.bak && rm /var/lib/rancher/k3s/server/cred/passwd
   systemctl restart k3s   # starts; the file is written again, with the agent-token entry
   # store that file in etcd: a rotation to the same token re-saves the bootstrap data, the tokens stay as they are
   T=$(sed -nE 's/^token: *"?([^"]*)"?$/\1/p' /etc/rancher/k3s/config.yaml)
   k3s token rotate --token "$T" --new-token "$T"
   systemctl restart k3s   # must start: no "newer than datastore" in the log
   ```
   Changing `token` or `agent-token` on the server later needs the same rotation, or the next restart fails.
3. kured cordons cglc-1 before its reboot and uncordons it within the hour; `kubectl uncordon cglc-1` does it now.
4. If its disk is gone: rebuild it ([rebuild-node.md](rebuild-node.md), "The server") and restore the cluster
   state from R2 ([restore.md](restore.md), "Cluster state").
