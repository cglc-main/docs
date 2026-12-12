# Security updates

| What | How | Merges |
|---|---|---|
| Dependencies of every repo (npm, images by digest, Helm charts, Actions by digest, OpenTofu providers) | Renovate (`cglc-main/.github` renovate/default.json); the Dependency Dashboard issue in each repo lists everything pending; no cap on open PRs, so majors waiting for a person never hold back the rest | on their own after the checks, majors included. Majors the checks cannot prove wait for a person (each repo's renovate.json): in infra everything that runs in the cluster (charts, CRDs, images, k3s) except our apps in pins.env, since `validate` only builds manifests and nothing reverts them; in auth Ory (its migrations cannot be reverted) and the e2e Postgres; in bulbashenko.com the dev Postgres and Nextcloud, which follow production's |
| Known vulnerabilities in dependencies | Renovate's vulnerability alerts (GitHub advisories and OSV): PRs at any time, labelled `security` | on their own after the checks, majors included: a broken release is smoke-tested and reverted |
| Known vulnerabilities in transitive npm dependencies | not covered by the alerts above (OSV reaches direct dependencies only): Renovate's lock file maintenance rebuilds every lock file within the declared ranges, Monday before 04:00 Berlin, as a `fix` (an app release); the dashboard's checkbox runs it at once | on its own after the checks. Until it runs, `npm audit` in the app's checks blocks that repo's PRs. A fix that needs a major of the parent package waits for a person |
| Debian packages | `unattended-upgrades` on every node | on their own; **kured** reboots a node that needs it, one at a time, drained first, 02:00–05:00 |
| k3s | system-upgrade-controller, node by node: the server first (Plan `k3s`), then the agents (Plan `k3s-agent`); Renovate proposes the version (`configs/k3s-upgrade.yaml`, `tofu/nodes.tf`) | patch releases on their own; minors and majors wait for a person |
| Flux | Flux Operator follows the latest 2.x (`flux-system/flux-instance.yaml`) | on its own |
| Our images | Trivy in each app's release: a critical vulnerability with a fix available stops the release | — |
| GitHub | Dependabot alerts, secret scanning with push protection, 2FA required for every member. Rulesets as code (`cglc-main/.github` rulesets/, applied by the owner): `main` takes PRs only, with the required checks and a code owner's approval after the last push (`.github/CODEOWNERS` in every repo); release tags `v*` are created only by the release and never moved or deleted. Actions secrets live only in environments: the tofu secrets in `plan` (each run approved by the owner) and `production`, the bot's key in `bot` (`main` only) ([access.md](access.md)) | — |

Watch-list (no automation can do this): Ory publishes open-source releases rarely and without backports; follow the
security advisories of ory/kratos, ory/hydra, ory/keto and ory/oathkeeper.
