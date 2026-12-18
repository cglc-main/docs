# Something broke

What to do when production breaks, especially after your own change. First: say so to the owner at once, with the
PR or commit. A revert is cheap; waiting is not.

## Undo the change

| What broke it | Undo |
|---|---|
| A release of auth or the site | Usually nothing: the smoke Job fails and `revert-pin.yml` reverts the version on its own ([delivery.md](../delivery.md)). If the bad version passed its smoke tests, a PR in infra that reverts the release's commit in `clusters/prod/pins.env` (version and digests together) |
| A merged PR in infra (manifests) | A revert PR: `git revert <sha>` on a new branch (not `revert/...` or `renovate/...`: those names are the bot's), PR titled `revert: ...`. Once the owner approves and it merges, Flux applies it within minutes |
| A merged PR in infra (`tofu/`, `hosts/`) | The same revert PR; its plan runs after the owner approves `plan`, the apply after the owner approves `production`. Look at the plan: tofu does not undo everything by reverting (a replaced server is not the old one) |
| A change by hand to `/etc/rancher/k3s/config.yaml` on cglc-1 (the API is down) | The copy made before it: `cp /etc/rancher/k3s/config.yaml.bak /etc/rancher/k3s/config.yaml && systemctl restart k3s` over SSH on the mesh (kubectl is down with the API). Why it broke: `journalctl -u k3s --since -10min`. A `*-arg` item with a colon in it is quoted (`- "oidc-groups-prefix=oidc:"`): unquoted, YAML reads it as a map, k3s passes `--[{oidc-groups-prefix=oidc <nil>}]` and kube-apiserver does not start (2026-12-18, 16 minutes) |
| Anything else (auth, the site, `.github`, docs) | A revert PR in that repository; for an app, its next release ships the revert |

A developer cannot apply anything by hand: the cluster is read-only for `infra-viewers`, and every change goes through
a PR the owner approves ([access.md](../access.md)).

## Stop Flux (the owner)

Only the owner can suspend: Flux web UI (`flux.int.bulbashenko.com`), or

```sh
flux suspend kustomization <name> -n flux-system     # Flux stops applying it; what runs stays as it is
flux resume kustomization <name> -n flux-system      # after the fix is merged
```

Suspend when Flux keeps re-applying something broken faster than a revert can merge, or before a manual repair it
would undo. A suspended Kustomization is easy to forget: `flux get kustomizations -A --status-selector ready=false`
and the Flux web UI list it.

## Where to look

| | Who |
|---|---|
| Telegram: alerts, Flux failures, smoke results, reverts | everyone in the chat |
| Grafana (`grafana.int.bulbashenko.com`), dashboard **Health** | owner, developer |
| Flux web UI (`flux.int.bulbashenko.com`): what is not Ready and why | owner, developer |
| `kubectl get events -A --sort-by=.lastTimestamp`, `kubectl -n <ns> logs deploy/<name>`, `flux get all -A` | owner, developer |
| Logs of every pod, 14 days (`logs.int.bulbashenko.com`, [services/monitoring.md](../services/monitoring.md)) | owner |
| GitHub Actions: `tofu.yml`, `revert-pin.yml` in infra, `renovate.yml` in `.github`, `release.yml` in the apps | owner, developer |

A node or the server is down: [lost-node.md](lost-node.md). Data lost: [restore.md](restore.md).

## Break-glass (the owner)

kubectl signs in through the SSO. When the SSO is down (or broken by the change), OIDC sign-in fails for everyone.
Then the owner uses the cluster-admin kubeconfig on the server, through the mesh:

```sh
ssh root@100.64.0.1 k3s kubectl get pods -A        # cglc-1; /etc/rancher/k3s/k3s.yaml is used there
```

or copies `/etc/rancher/k3s/k3s.yaml` with `server: https://100.64.0.1:6443` for the time of the repair, and deletes
the copy afterwards. It is never handed to anyone.

- The mesh keeps working while Headscale is down; only joining waits. If the mesh itself is gone, SSH is closed to
  the internet (`SSH_FROM_MESH_ONLY`): use the Hetzner console of cglc-1, or the SSH tunnel of
  [initial-release.md](initial-release.md) step 4 after setting the variable to `false` and running `tofu.yml`.
- Grafana without the SSO: user `_admin` at `/login?disableAutoLogin`, Secret `grafana-admin`.
- Everything done by hand goes back into Git afterwards, or Flux undoes it.
