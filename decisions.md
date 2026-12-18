# Decisions

Short records of why things are the way they are. A new decision gets a line here in the same PR.

| Decision | Why |
|---|---|
| Ready-made tools first; own code only where nothing exists | Own scripts and hand-picked numbers are what broke before. The own code left: `revert-pin.yml`, `verify-releases.sh` (a wrapper around `gh attestation verify`), `check-cloud-init.sh` (`tofu console` and `yq`), keepalived's one-line hook, Nextcloud's start hook and `prepare`. |
| k3s: one server (cglc-1) and two agents, not three servers | Memory: each k3s server took ~1.4 GiB (4.2 of 11.7 GiB, more than all pods), and the pods' requests (~5.3 GiB) did not fit on two nodes, so three servers did not survive a lost node anyway (2026-12-06). An agent's k3s needs ~0.3 GB. The price: a lost agent heals itself, a lost server does not (no API, no failover, part of the traffic fails) until someone brings it back. Embedded etcd stays (one member) for its R2 snapshots and a way back to three servers. Agents join with their own token (`agent-token`), which cannot join a server. |
| Debian 13 | Lightest current base; kernel with WireGuard and SMB 3 encryption; k3s supports it. |
| IPv4 only | One Floating IP for everything; no AAAA that could point at a dead node. |
| keepalived for the Floating IP | Standard VRRP on the hosts, independent of Kubernetes; the old fip-controller is unmaintained. |
| No state on nodes | A lost agent loses nothing; the server's etcd is in R2 (see architecture.md, "Where data lives"). |
| Headscale on SQLite + Litestream | Headscale recommends SQLite; Litestream restores it on any node. |
| Stalwart: metadata in Postgres, mail on the Storage Box | The pod moves freely; mail bodies cost nothing extra and stay out of R2. |
| Stalwart manages its own mail DNS records and certificate | DKIM rotation, MTA-STS, TLS-RPT and ACME built in. Records that depend on the network (A, MX, SPF, DMARC, CAA) stay in tofu. |
| Nextcloud's code from the image on every start | No volume on a node and no PHP over the network; `config.php` and files are on the Storage Box. |
| Backups and Litestream on Cloudflare R2, not Backblaze B2 | B2's free transaction caps are daily and stop every client of the account until midnight (Headscale's restore failed on 2026-11-28); R2's free tier is monthly, with free egress. |
| Our own cap on R2 (the Worker `cglc-r2-guard`) | Cloudflare has no spending limit and the budget is zero. A disabled token stops every billed request (401 is free); nothing ready-made does it, so ~100 lines of our own code. Outside the cluster and CI: it holds a token that can disable tokens, and works while the cluster is down. |
| CloudNativePG with the Barman Cloud plugin | The built-in object-store backup is removed from CloudNativePG 1.32. |
| Release tags + Renovate instead of commit pins | Readable versions and changelogs; Renovate pins them like any dependency, no own pin tooling. |
| Our images by digest + attestation instead of trusting ghcr tags | Anyone who can run a workflow with `packages: write` can push a tag to ghcr, and a tag can be pushed again. A digest is the exact image; its provenance attestation proves it was built by the app's `release.yml` on `main`. The version comes from the git tag only the bot creates; the required check refuses any other digest. |
| Releases cut by the bot, through one reusable workflow | With `GITHUB_TOKEN`, a workflow pushed to any branch could create a `v*` tag, and Flux deploys from tags. The bot's key sits in an environment limited to `main`, and only the bot may create tags. |
| Big changes as stacked PRs, hotfixes alone | A stack merges at once: one release per feature; a fix ships on its own. |
| Automatic revert of failed deploys | Working alone: a broken release must not wait for a person. |
| One `docs` repository | One place for people and agents; app repos keep only what is about their code. |
| Public repositories | Rulesets and environments are free; secrets are only ever in SOPS and in GitHub Environments. |
| A group `infra-viewers` instead of giving out `infra-admins` | `infra-admins` was the only infrastructure group and gave everything: the people admin page, every admin UI, GrafanaAdmin, Flux actions. A second person needs to see, not to administer; the apps with their own roles (Grafana, Flux, kubectl) admit the viewers read-only, the UIs behind forward-auth stay admins only. |
| kubectl through the SSO (OIDC), `k3s.yaml` only as break-glass | `k3s.yaml` is cluster-admin with a certificate that cannot be revoked short of rotating the CA. OIDC gives each person their own name and groups in the API, RBAC by group, and access that ends when the SSO group is removed. The price: kubectl needs the SSO; when it is down, the owner uses `k3s.yaml` on cglc-1 through the mesh. |
| GitHub Actions secrets only in environments | A repository secret reaches any workflow, including one a PR from a branch changes. An environment's secret reaches only a job that names it, and the environment decides: `plan` waits for the owner, `production` and `bot` run only from `main`. |
| GitHub rulesets as code in `cglc-main/.github` | Five repositories with the same rules (code-owner review, squash, protected `v*` tags) and their own checks: one reviewed file instead of hand edits in five settings pages; the script shows the diff before it applies. |
| No staging in the cluster | Memory; tests and the smoke suite cover what staging did. |
| Monitoring not highly available | Memory; a dead man's switch reports when it is gone. |
