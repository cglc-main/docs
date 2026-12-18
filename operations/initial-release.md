# Initial release

Building the whole platform from nothing, once: the repositories exist and validate, then the nodes are rebuilt and
Flux brings everything up in order. Later changes go through [delivery.md](../delivery.md).

## 0. Before (the owner)

- The GitHub organization `cglc-main` and the GitHub App `cglc-auto-bot` (permissions: contents, pull requests, statuses,
  actions, issues, workflows; installed on all repositories). Organization variable `BOT_APP_ID`; the App's private
  key goes into the Environments `bot` in step 1. Organization settings: 2FA required, members cannot create repositories; the
  team `devs` ([access.md](../access.md)).
- Tokens: Hetzner Cloud (read/write), a second one for keepalived; Cloudflare (DNS edit and rulesets on the three
  zones); Cloudflare R2 (bucket `cglc-bucket`, an S3 token for it, a read-only analytics token); Telegram bot and
  chat; healthchecks.io check.
- **Data of the cluster that runs now.** Rebuilding the nodes and cleaning the Storage Box erases it. Decide first
  what moves over (mail, Nextcloud files, databases) and copy it out.

## 1. Repositories

1. Fill the secrets: every `@@NAME@@` in infra (`grep -rn '@@' infra`), then `sops -e -i` each `*.sops.*` file
   ([secrets.md](secrets.md)). `tofu/secrets.sops.json` holds OpenTofu's.
2. Push `docs`, `.github`, `infra`, `auth`, `bulbashenko.com`, each with `.github/CODEOWNERS` (`* @bulbashenko`).
   Rulesets: `scripts/apply-rulesets.sh` in `.github` (`main`: PRs with the required checks and a code owner's
   approval, squash only; tags `v*` in the apps created only by the bot; branches `renovate/**`, `revert/**` written
   only by the bot). The apps' packages in ghcr: Actions access (write) from their own repository only, inherited
   access off. In each: auto-merge allowed, Dependabot alerts, secret scanning with push protection, and the
   Environment `bot` (deployment branches: `main` only) with the secret `BOT_PRIVATE_KEY`. In infra also the Environments `plan` (required reviewer: the owner, self-review allowed) and
   `production` (required reviewer, `main` only), each with the secrets `tofu.yml` reads
   ([secrets.md](secrets.md)). Secrets go into environments only, never on the repository or the organization.
3. First releases: merge a `feat:` PR (or re-run `release`) in auth and the site → `v1.0.0` and its attested
   images. Set `pins.env` to those versions and their images' digests (`scripts/verify-releases.sh` checks them).

## 2. Hetzner and Cloudflare

1. Storage Box: list what is on it, confirm, clean it; sub-accounts `nextcloud` and `stalwart` with SMB, snapshots
   every night ([storage-box.md](storage-box.md)).
2. `sops exec-env tofu/secrets.sops.json 'tofu -chdir=tofu apply'`: network, firewall, rDNS, DNS, redirects.
   Remove leftover records of the old cluster in the zone (old AAAA, DKIM, SRV) — tofu does not touch records it
   does not own.

## 3. Nodes, one at a time

For cglc-1 (the k3s server), then cglc-2 and cglc-3 (agents) ([rebuild-node.md](rebuild-node.md)):

```sh
hcloud server poweroff cglc-N
hcloud server add-to-placement-group cglc-N --placement-group cluster
sops exec-env tofu/secrets.sops.json 'tofu -chdir=tofu output -json cloud_init' | jq -r '."cglc-N"' > /tmp/cglc-N.yaml
hcloud server rebuild cglc-N --image debian-13 --user-data-from-file /tmp/cglc-N.yaml
shred -u /tmp/cglc-N.yaml
```

Wait until `kubectl get nodes` shows the node Ready before the next one.

## 4. Flux

The API (6443) is closed to the internet and the mesh comes later (step 5), so until then kubectl goes through an SSH
tunnel to cglc-1. k3s's certificate already covers `127.0.0.1`, the address in its kubeconfig.

```sh
ssh root@<cglc-1 public IP> cat /etc/rancher/k3s/k3s.yaml > ~/.kube/cglc.yaml && chmod 600 ~/.kube/cglc.yaml
ssh -fN -L 6443:127.0.0.1:6443 root@<cglc-1 public IP>
export KUBECONFIG=$HOME/.kube/cglc.yaml   # fish: set -gx KUBECONFIG $HOME/.kube/cglc.yaml
```

From the `infra` repository (the same version as in `clusters/prod/flux-system/flux-operator.yaml`, so Flux takes
over the release without changing it):

```sh
kubectl create namespace flux-system
# The cluster's age key only (the AGE-SECRET-KEY line under "# cglc-main" in ~/.config/sops/age/keys.txt).
grep -A3 '^# cglc-main' ~/.config/sops/age/keys.txt | grep '^AGE-SECRET-KEY' \
  | kubectl -n flux-system create secret generic sops-age --from-file=age.agekey=/dev/stdin
helm install flux-operator oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator -n flux-system --version <version>
kubectl -n flux-system apply -f clusters/prod/flux-system/flux-instance.yaml
```

From then on Flux manages the operator and itself (`clusters/prod/flux-system/`).

Flux then applies everything in order (`clusters/prod/layers.yaml`). Watch with `flux get kustomizations -A`.

## 5. The two steps that need a person

1. **The nodes join the mesh**, one at a time in order (cglc-1, cglc-2, cglc-3), so they get 100.64.0.1–3: the
   addresses k3s's certificate (`tls-san`) and the `*.int` records expect.

   ```sh
   h() { kubectl -n headscale exec deploy/headscale -c headscale -- headscale "$@"; }
   h users create nodes                     # prints the user's ID; --user takes the ID, not the name
   h preauthkeys create --user <ID> --reusable --expiration 15m
   # on each node, in order:
   tailscale up --login-server https://hs.bulbashenko.com --authkey <key> --accept-dns=false
   h preauthkeys expire --id <key ID>       # h preauthkeys list
   h nodes list                             # cglc-N → 100.64.0.N
   ```

   `--accept-dns=false`: the nodes keep their own resolver, which CoreDNS forwards to.
2. **The first person**: `kubectl -n auth exec -it deploy/sso-ui -- node scripts/bootstrap-admin.mjs <username>
   <email> "<Name>"`, then on the link: password, passkey, authenticator app, recovery codes
   ([contracts/auth.md](../contracts/auth.md)). Use an email outside the cluster: recovery must work while the SSO
   or the mail server is down.
3. **Your device and SSH.** `tailscale up --login-server https://hs.bulbashenko.com` (signs in through the SSO).
   Check `ssh root@100.64.0.1`, then switch kubectl to the SSO kubeconfig ([onboarding.md](../onboarding.md), step 5)
   and delete the copy of `k3s.yaml`: from now on it is only the break-glass on cglc-1
   ([incident.md](incident.md)). Then set the repository variable `SSH_FROM_MESH_ONLY=true` in infra and run
   `tofu.yml`: SSH closes to the internet.

## 6. Checks

- `flux get all -A`: everything Ready; both smoke Jobs passed; `kubectl cnpg status pg -n data`: WAL archived.
- Delivery end to end: a `fix:` PR in auth → release → Renovate PR in infra → deploy → commit status and Telegram.
  Then a release whose smoke test fails → the revert PR merges itself.
- Each agent powered off in turn: the Floating IP moves, Stalwart/Headscale/Nextcloud start elsewhere, Postgres fails
  over ([lost-node.md](lost-node.md)). cglc-1 rebooted with a drain (as kured does): the site and the SSO answer
  while the API is down.
- Postgres restored from R2 into a scratch cluster ([restore.md](restore.md)).
- Mail: a message to an outside mailbox passes SPF, DKIM, DMARC; `mail-tester.com` scores 10.
- `*.int.bulbashenko.com` opens from the mesh and not from the internet. `bulbashenko.dev` and `cglc.eu` redirect.
