# Inviting someone

What a developer gets and why: [access.md](access.md). Taking it away: the same page, "Offboarding".

1. **Account in the SSO.** On `users.int.bulbashenko.com`: create the person, give them `vpn-users` (the mesh) and
   `infra-viewers` (Grafana, the Flux web UI and kubectl, read-only), plus `mail-users` and `cloud-users` if they use
   mail and Nextcloud. `infra-admins` is the owner's only. Issue a recovery link and code and hand them over in
   person. They set a password, a passkey and an authenticator app.
2. **The mesh.** With `vpn-users`, they install Tailscale and run
   `tailscale up --login-server https://hs.bulbashenko.com`; signing in goes through the SSO. Then Grafana
   (`grafana.int.bulbashenko.com`), Flux (`flux.int.bulbashenko.com`) and the API (`100.64.0.1:6443`) open for them.
   The other admin UIs need `infra-admins`.
3. **GitHub.** Their account needs 2FA (the organization requires it). Add them to the organization cglc-main and the
   team `devs` (`gh api -X PUT orgs/cglc-main/teams/devs/memberships/<login>`), which has write on every repository.
   They work through PRs as `CONTRIBUTING.md` in [cglc-main/.github](https://github.com/cglc-main/.github) says:
   every PR merges after its checks and the owner's approval; merging into `infra` applies to production.
4. **Secrets** are changed by the owner only. A PR that needs a new or changed secret carries a placeholder and says
   which secret, in which file, for what; the owner encrypts the value with `sops` and pushes it to the PR
   ([operations/secrets.md](operations/secrets.md)). Nobody else is added to `.sops.yaml`.
5. **kubectl** through the SSO, with [kubelogin](https://github.com/int128/kubelogin)
   (`kubectl krew install oidc-login`, or a package). The API (port 6443) is closed to the internet and answers on
   the mesh. `~/.kube/cglc.yaml`:

   ```yaml
   apiVersion: v1
   kind: Config
   clusters:
     - name: cglc
       cluster:
         server: https://100.64.0.1:6443
         certificate-authority-data: <the cluster's CA, from the owner; not a secret>
   users:
     - name: sso
       user:
         exec:
           apiVersion: client.authentication.k8s.io/v1
           command: kubectl
           args:
             - oidc-login
             - get-token
             - --oidc-issuer-url=https://auth.bulbashenko.com
             - --oidc-client-id=kubectl
             - --oidc-extra-scope=email,groups,offline_access
           interactiveMode: IfAvailable
   contexts:
     - name: cglc
       context: { cluster: cglc, user: sso }
   current-context: cglc
   ```

   The client `kubectl` is public: no client secret, PKCE. The first command opens the browser for the SSO;
   kubelogin listens on `localhost:8000` (or `18000` when that is taken) for the answer and caches the tokens in
   `~/.kube/cache/oidc-login`. The cluster sees the person as `oidc:<email>` in the groups `oidc:<group>`:
   `infra-viewers` read everything except Secrets, `infra-admins` (the owner) are cluster-admin. Check:
   `kubectl auth can-i get secrets -A` → `no` for a developer.

   The CA is `certificate-authority-data` of `/etc/rancher/k3s/k3s.yaml` on cglc-1. That file itself (cluster-admin
   without the SSO) is the owner's break-glass only ([operations/incident.md](operations/incident.md)) and is never
   handed out.
