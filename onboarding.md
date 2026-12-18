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
5. **kubectl** through the SSO, with [kubelogin](https://github.com/int128/kubelogin): `kubectl krew install
   oidc-login`, or the package `kubelogin`. The API (port 6443) is closed to the internet and answers on the mesh.
   `~/.kube/cglc-sso.yaml`:

   ```yaml
   apiVersion: v1
   kind: Config
   clusters:
     - name: cglc
       cluster:
         server: https://100.64.0.1:6443
         # The k3s server's CA (public; the same as the ConfigMap kube-root-ca.crt). A rebuilt cluster has a new one.
         certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkekNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUzT1RVMk5USTJNVFV3SGhjTk1qWXhNVEkxTWpNeU16TTFXaGNOTXpZeE1USXlNak15TXpNMQpXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUzT1RVMk5USTJNVFV3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFRa0VIaDNhTUtwbmFnb0xRR3BRSmMrSW9xSVJaMFJ1a21KK2pHNDEwUFkKd0VJTGhuOFlycG43akdudjM4WktGay93NEZNcHpXUUkzdjNHb2hYQUJITXVvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVTVTNktaRlJ5WHcrV1Y1azlJT0JiCmcrcVFMSUV3Q2dZSUtvWkl6ajBFQXdJRFNBQXdSUUlnYnBMdHhwVWJVY3JLcko2dmZKMUNXaDBPTjM4QWE1YW4KV1U0eUdpaWh0dHNDSVFEdUUrV1NvNGZyanQ3YyticTB1K1RrMmI4Q1E0QTNPOEhjY2xlK1AxSHByQT09Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K
   users:
     - name: cglc-sso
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
           interactiveMode: Never
   contexts:
     - name: cglc
       context: { cluster: cglc, user: cglc-sso }
   current-context: cglc
   ```

   The client `kubectl` is public: no client secret, PKCE. The first command opens the browser for the SSO;
   kubelogin listens on `localhost:8000` (or `18000` when that is taken) for the answer and caches the tokens in
   `~/.kube/cache/oidc-login`, refreshing them with the refresh token. The API sees the person as `oidc:<email>` in
   the groups `oidc:<group>` ([access.md](access.md), "The cluster"). Check:

   ```sh
   export KUBECONFIG=~/.kube/cglc-sso.yaml
   kubectl auth whoami                  # oidc:<email>, groups oidc:infra-viewers ...
   kubectl auth can-i get secrets -A    # no, for a developer
   ```

   `/etc/rancher/k3s/k3s.yaml` on cglc-1 (cluster-admin without the SSO) is the owner's break-glass only
   ([operations/incident.md](operations/incident.md)) and is never handed out.
