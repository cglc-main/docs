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
2. If its disk is gone: rebuild it ([rebuild-node.md](rebuild-node.md), "The server") and restore the cluster
   state from R2 ([restore.md](restore.md), "Cluster state").
