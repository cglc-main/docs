# Access

Who can do what, how access is given, and how it is taken away. Two roles: the **owner** (bulbashenko), who changes
production and holds the secrets, and a **developer**, who sees everything except secrets and changes things only
through pull requests the owner approves.

| | Owner | Developer |
|---|---|---|
| GitHub | Organization owner. Merges their own PRs through the rulesets' bypass (nobody else can approve them) | Team `devs`, write on all five repositories. A PR into `main` merges after its checks and the owner's approval, given after its last push (`.github/CODEOWNERS`: `* @bulbashenko`). No push to `main`, no settings, rulesets, environments or secrets. 2FA required by the organization |
| SSO groups (`users.int.bulbashenko.com`) | `infra-admins` (only the owner) and whatever else they use | `vpn-users`, `infra-viewers`; `mail-users`, `cloud-users` if they use mail and Nextcloud. Never `infra-admins` |
| Admin UIs behind forward-auth (logs, Goldilocks, mail admin) and the people admin page | yes | no (403) |
| Grafana | GrafanaAdmin | Viewer |
| Flux web UI | administers (reconcile, suspend, resume) | sees everything the role `infra-viewer` lets them see; no actions |
| Cluster (kubectl) | OIDC, group `oidc:infra-admins` → `cluster-admin`; `k3s.yaml` on cglc-1 is the break-glass ([operations/incident.md](operations/incident.md)) | OIDC, group `oidc:infra-viewers` → ClusterRole `infra-viewer`: get, list and watch on everything except Secrets. Changes only through a PR in infra |
| SOPS (secrets in Git) | the age key | none: a PR carries a placeholder, the owner sets the value ([operations/secrets.md](operations/secrets.md)) |
| GitHub Actions secrets | sets them | none |

The kubeconfig for both: [onboarding.md](onboarding.md), step 5.

## GitHub

The rulesets are code in [cglc-main/.github](https://github.com/cglc-main/.github) (`rulesets/`); the owner applies
them with `scripts/apply-rulesets.sh`. A change made in GitHub's settings is overwritten by the next run.

- **`main`** in every repository: no deletion, no force push, PRs only, one approval of a code owner after the last
  push (a new push dismisses it), squash merges, the repository's required checks.
- **Bypass:** organization owners (their own PRs) and the GitHub App cglc-auto-bot (Renovate's PRs, `revert-pin`
  in infra merge themselves).
- **Release tags `v*`** in auth and bulbashenko.com: only the release workflow creates them, nobody moves or deletes
  them (Flux deploys an app from its tag).
- How to work: `CONTRIBUTING.md` and the PR template of cglc-main/.github, shared by every repository.

**Actions secrets live only in environments**, never on a repository or the organization. A job gets them only by
naming the environment, and the environment decides when:

| Environment | Repositories | What uses it | Runs when |
|---|---|---|---|
| `plan` | infra | `tofu plan` on a PR (`tofu.yml`): the tofu secrets | the owner approves the run (required reviewer). A PR's plan never starts on its own |
| `production` | infra | `tofu apply` after the merge (`tofu.yml`): the same secrets | `main` only, and the owner approves |
| `bot` | all five | the key of cglc-auto-bot (`BOT_PRIVATE_KEY`): Renovate (`.github`), `revert-pin.yml` (infra), the release's `deliver` job (auth, bulbashenko.com), the wiki sync (docs) | `main` only, no approval: these run from `main` by themselves |

## Giving access

1. The SSO account and groups, the mesh, GitHub: [onboarding.md](onboarding.md).
2. Write on the repositories: add the person to the team `devs`
   (`gh api -X PUT orgs/cglc-main/teams/devs/memberships/<login>`); the team has write on every repository.
3. Check with the person: a test PR waits for the owner's review; `kubectl auth can-i get secrets -A` says `no`.

## Taking it away (offboarding)

In this order, on the same day:

1. **GitHub.** Remove them from the organization (this drops the team too):
   `gh api -X DELETE orgs/cglc-main/members/<login>`. Close or take over their open PRs.
2. **SSO.** On `users.int.bulbashenko.com`: remove their groups (this revokes their tokens), end their sessions,
   then disable or delete the person. An ID token kubectl already holds stays valid until it expires (one hour);
   refresh tokens stop working at once.
3. **Mesh.** Delete their devices in Headscale
   ([services/headscale.md](services/headscale.md)):
   ```sh
   kubectl -n headscale exec deploy/headscale -- headscale nodes list            # find their devices
   kubectl -n headscale exec deploy/headscale -- headscale nodes delete --identifier <id>
   ```
4. **Their own data**, if they had any: the mailbox in Stalwart, the Nextcloud account. Keep or delete as agreed.
5. **Rotate what they could have seen** ([operations/secrets.md](operations/secrets.md)): any value handed to them
   by hand, and any credential that sits outside a Secret (a ConfigMap, a pod spec, a workflow log), since
   `infra-viewer` reads those. Secrets themselves were never readable to them. If they ever had `infra-admins`, the
   age key or `k3s.yaml`, rotate everything.
