# Headscale — the mesh

`hs.bulbashenko.com`: the control server of the tailnet (WireGuard, Tailscale clients). The cluster's admin UIs on
`*.int.bulbashenko.com` answer only to tailnet addresses.

- **Runs:** namespace `headscale`, one replica, tier-1 (`infra/clusters/prod/apps/headscale/`). The mesh keeps
  working while it is down; only joining and changes wait.
- **Data:** SQLite in an emptyDir; Litestream streams it to B2 and restores it on start, on any node. The server's
  Noise key is in the Secret `headscale`, so clients keep trusting it after a move.
- **B2 transaction caps** are daily and shared by the whole account, Postgres's backups included. The `restore` init
  container needs Class B (downloads) and Class C (LIST); when either cap is used up it fails with
  `403 … cap exceeded` and the pod waits in Init until B2 resets caps at 00:00 UTC (Flux alerts on `apps`). Kept
  under the caps: Litestream's L0 check and compaction intervals (`litestream.yml`, LIST), and the Barman plugin's
  retention run once a day instead of every 5 minutes (`configs/postgres/backup.yaml`, it reads every `backup.info`).
  Which client used a cap: B2 → Reports, by API call. Every new pod is a full restore, so VPA only sets Headscale's
  requests when a pod is created and never recreates it to apply a new one (`vpa-update-mode: initial` on the
  Deployment); its requests change on the next rollout.
- **Sign-in** through the SSO (group `vpn-users`). Relays: Tailscale's public DERP servers (used only when two
  devices cannot connect directly; traffic stays end-to-end encrypted).
- **Addresses** are handed out in order: the three nodes are 100.64.0.1–3 (`tofu/dns.tf` points `*.int` there).
- **Join a device:** `tailscale up --login-server https://hs.bulbashenko.com`.
- **Admin:** `kubectl -n headscale exec deploy/headscale -- headscale nodes list` (users, preauthkeys, ...).
