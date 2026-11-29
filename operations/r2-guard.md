# R2 guard: the cap on R2's bill

Cloudflare R2 has no spending limit: whatever goes over the free tier is charged to the card on the account. Budget
alerts only send an email the next day. The cap is ours: the S3 token `cglc-r2-s3` is the only key to `cglc-bucket`,
and turning it off stops every charge for operations at once. Requests rejected for their credentials (401) are not
billed, and deleting objects is free ([R2 pricing](https://developers.cloudflare.com/r2/pricing/)).

| Free tier, per month | Expected use (2026-11) | The guard trips at |
|---|---|---|
| 10 GB-month of storage (the average of each day's peak) | ~1.1 GB | 9 GB stored |
| 1 million Class A (writes, LIST) | ~90 thousand | 900 thousand in 31 days |
| 10 million Class B (reads) | a few thousand | 9 million in 31 days |

## What does it

- **The guard**, the Worker `cglc-r2-guard` (infra `cloudflare/r2-guard/`, Workers Free plan: over its limits it
  fails, it is never billed). Every 5 minutes it reads the account's R2 analytics for the last 31 days (at least the
  billing period so far). At 90 % of any line it disables `cglc-r2-s3` and posts to Telegram. Operations it does not
  know count as Class A. Its token `cglc-r2-guard` has Account Analytics Read and Account API Tokens Write; it lives
  only in the Worker's secrets, never in the cluster or in CI.
- **The switch by hand:** `cloudflare/r2-guard/switch.sh off` (and `on`, and without an argument: the status), with
  the cf CLI logged in. Use it whenever something looks wrong; nothing in the cluster has to change.
- **Alerts in Telegram** before that ([services/monitoring.md](../services/monitoring.md)): 8 GB stored, a day's
  operations above a 31st of the month's, the exporter silent; and the guard itself: `R2GuardNotRunning` (no run for
  30 minutes), `R2GuardFailing` (a run threw: it cannot read the usage). It reports its own errors to Telegram at most
  once an hour, too.

Not covered:

- **Storage is measured late.** R2's storage analytics arrive with a delay (hours for a new bucket), operations
  within ~5 minutes. Storage is billed as a 30-day average, so a late trip costs little: 20 GB too many for one day is
  0.7 GB-month.
- **Stored data keeps costing** after a trip if it is above 10 GB: the token stops new writes, not storage. Delete what
  is not needed (free): Cloudflare dashboard → R2 → `cglc-bucket`, or a temporary token.
- Between two runs and the analytics' delay, ~10–15 minutes of operations get through; 10 % of the free tier (100
  thousand Class A) is the margin for that.

## After a trip (or `switch.sh off`)

What stops: Postgres's WAL archive and nightly backups, Litestream (Headscale keeps running; a restarted pod waits in
Init), etcd snapshots, OpenTofu (its state is in the bucket). **Postgres keeps its WAL on its own disk until the
archive works again: ~4.6 GB a day on a 10 GiB volume, so 1–2 days** before Postgres stops
(`KubePersistentVolumeFillingUp` warns).

1. Find the cause: `cloudflare_r2_operation_count` by operation and bucket in Grafana, or the Telegram message.
2. Fix it (a client in a loop, a leaked key: then roll `cglc-r2-s3` and replace it in the four Secrets, see
   [secrets.md](secrets.md)).
3. If the 31-day count is still above 90 %, the guard trips again: wait until it falls, or accept the cost.
4. `switch.sh on`. Archiving catches up by itself; check `kubectl -n data get cluster pg` (`ContinuousArchiving`).

If Postgres's disk is near full and the switch must stay off: turn the archive off in `configs/postgres/cluster.yaml`
(drop `isWALArchiver`; WAL is then recycled, point-in-time recovery stops) and put it back later.

## Changing the guard

`cd cloudflare/r2-guard && npm ci && npx cf deploy --secrets-file <file>`, with the cf CLI logged in. The secrets file
(never committed): `CF_API_TOKEN` (the token `cglc-r2-guard`), `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` (the same
as Alertmanager's, in `monitoring/release/values.sops.yaml`). Not deployed by CI on purpose: its token can disable
other tokens. Renovate updates its dependencies; a merged update is live only after the next deploy.
