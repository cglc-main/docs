# auth — single sign-on

`auth.bulbashenko.com` (public), `users.int.bulbashenko.com` (admin page, mesh only). Ory Kratos, Hydra, Keto,
Oathkeeper and a Next.js UI; code and the app's own documentation (sign-in rules, groups, logout, Thunderbird):
[cglc-main/auth README](https://github.com/cglc-main/auth#readme). What the cluster provides:
[contracts/auth.md](../contracts/auth.md).

- **Runs:** namespace `auth`, two replicas of each service (except `kratos-courier`: one, so mail is
  never sent twice), tier-1. Databases `kratos`, `hydra`, `keto` in `pg`.
- **Groups** decide access to every app: `infra-admins`, `infra-viewers`, `site-admins`, `mail-users`,
  `cloud-users`, `vpn-users`, `matrix-users`. A client admits the groups in its `metadata.required_groups` (any one
  of them). `infra-admins` (the owner) get the admin UIs, the admin page and cluster-admin; `infra-viewers` get
  Grafana, the Flux web UI and kubectl, read-only ([access.md](../access.md)).
- **kubectl** signs in through the public client `kubectl` (no secret, PKCE; kubelogin on `localhost:8000` or
  `18000`), [onboarding.md](../onboarding.md) step 5.
- **Mail** (recovery codes) goes out as `noreply@bulbashenko.com` through Stalwart.
- **Logs:** `logs.int.bulbashenko.com`, `{kubernetes.pod_namespace="auth"}`.
