# Delivery

How a change reaches production. People decide by merging pull requests; the GitHub App **cglc-auto-bot** and Flux do
everything else.

## An app (auth, the site)

```
PR (title: feat: / fix: / ...) ─► test (required) + the owner's approval ─► merge (squash)
  └► release.yml (main only): the org's reusable release, as cglc-auto-bot (environment bot):
     semantic-release ─► tag vX.Y.Z + GitHub Release with the changelog
       └► images :X.Y.Z, each scanned by Trivy before it is pushed (a critical vulnerability with a fix stops here),
          each with a build provenance attestation of the app's release.yml on main
            └► deliver (environment bot) dispatches Renovate at once
                 └► one PR in infra, "deploy: update <app> to vX.Y.Z": the version and every image's digest in pins.env
                      └► validate (required; manifests checks each digest's attestation) ─► merges itself
                           └► Flux: GitRepository at vX.Y.Z, the base with the images of X.Y.Z, rollout
                                └► smoke Job against production
                                     ├► passes: commit status on the app's commit, message in Telegram
                                     └► fails (or the rollout never becomes ready):
                                          revert-pin.yml (environment bot) reverts the pins.env commit (PR, merges itself),
                                          the previous version comes back, alert in Telegram
```

- **Who merges.** Every PR needs a code owner's approval (the owner, `.github/CODEOWNERS`) after its last push; the
  owner merges their own through the rulesets' bypass, and cglc-auto-bot's PRs (Renovate, reverts) merge themselves
  through the bot's bypass ([access.md](access.md)). Only the bot writes to the branches `renovate/**` and
  `revert/**`, so nobody can add a commit to a PR that merges without review.
- **Who releases.** The app's `release.yml` calls the reusable `release.yml` of cglc-main/.github, which takes the
  bot's token in the environment `bot` and pushes the tag. Only cglc-auto-bot (and the owner) may create `v*` tags,
  and nobody moves or deletes them (tag rulesets): a workflow pushed to another branch cannot cut a release. The
  images are pushed with `GITHUB_TOKEN` (ghcr takes no App token); each package grants Actions write only to its
  own repository, without inherited access.
- **The reusable workflows' pins.** An app calls `release.yml` and `pr-title.yml` of cglc-main/.github at a commit.
  Renovate's PR that moves that pin never merges itself (label `shared-workflow`): a new reusable workflow may need
  new inputs or secrets, so a person updates the caller in the same PR before merging it.
- **The bot's key** (`BOT_PRIVATE_KEY`) is a secret of the environment `bot`, which runs only from `main`: the
  `deliver` job of the apps' releases, `revert-pin.yml`, Renovate, the docs' wiki sync.
- **Versions.** `feat:` → minor, `fix:` / `perf:` → patch, `feat!:` or `BREAKING CHANGE:` → major. Other types
  (`chore:`, `docs:`, `test:`, `ci:`) make no release. The PR title is the commit (squash merges), and `pr-title`
  checks it.
- **Big changes as a stack.** Split a feature into small PRs with `gh stack`: each layer is reviewed on its own,
  and `gh stack merge` on the top one lands the whole stack in one push, hence one release.
- **Hotfixes** are their own small `fix:` PR straight to `main`: a patch release minutes later.
- **One release, one commit.** `AUTH_VERSION=1.4.2` in `pins.env` (Renovate reads it from the repository's tags,
  `datasource=github-tags`) sets the GitRepository tag `v1.4.2`; under it, each image has a `# image: <name>:1.4.2`
  line and its `*_DIGEST`, and pods run `<image>:1.4.2@sha256:…` (`postBuild.substituteFrom`). Renovate moves an
  app's version and digests together in one grouped PR.
- **The check before a deploy.** `validate` / `manifests` runs `scripts/verify-releases.sh` in infra: each image's tag
  equals the app's version (a release whose images are not all pushed yet waits), each digest has a provenance
  attestation signed by `https://github.com/cglc-main/<app>/.github/workflows/release.yml@refs/heads/main` from
  `refs/heads/main` on a GitHub-hosted runner (`gh attestation verify`), and every image in `releases/` uses its
  digest. Transition: the digests that ran before attestations (auth 1.0.12, bulbashenko.com 1.0.8) are listed as
  `unattested` in the script; an app's lines go once two attested releases of it have deployed.
- **Reverts.** Flux reports a failed health check or smoke Job to infra (`repository_dispatch`); `revert-pin.yml`
  first checks the event (one of our apps' Kustomizations, a revision `vX.Y.Z@sha1:<40 hex>`; anything else fails
  the run before the bot's token is created), and acts only if the failing version is the one pins.env runs. It
  reverts the release's one commit, version and digests together. Renovate does not offer a reverted version
  again; the next release does.
- **What a deploy must survive.** The app's Deployments use `maxUnavailable: 0` and a `minReadySeconds` longer
  than the liveness window, and a `progressDeadlineSeconds`: a version that dies never replaces the running one, and
  the deadline turns it into a failed health check.
- **By hand**, should it be needed: revert the release's commit in infra. Editing pins.env to an older version
  needs that version's digests too (from its own commit).

## The platform (infra)

- Every PR runs `validate`: every Kustomization builds and validates (kubeconform with CRD schemas), every secret is
  encrypted, OpenTofu formats and validates, `hosts/cloud-init.yaml` renders and every `*-arg` item of the k3s
  `config.yaml` it writes is a string (`scripts/check-cloud-init.sh`), workflows lint.
- Renovate keeps charts, images (by digest), Actions, OpenTofu providers and k3s current: minor and patch updates
  merge themselves after `validate`; majors of what runs in the cluster wait for a person, our apps' releases and
  Actions do not ([security.md](security.md)). A chart update waits 2 hours after its release: Flux reads chart
  repository indexes every hour, and a version missing from the index stalls the HelmRelease until the next read.
- **When Renovate runs.** Every 30 minutes, for every repository: the CronJob `flux-system/renovate-dispatch` in infra
  dispatches `renovate.yml` in `.github`, because GitHub drops most scheduled runs (the workflow's own schedule,
  every 3 hours, is only a fallback). An app release dispatches it at once. Runs and logs: the Actions tab of `.github`.
- Flux applies `main` (layers in `clusters/prod/layers.yaml`: CRDs → controllers → configs → monitoring and apps →
  releases). Failures reach Telegram.
- **OpenTofu** (`tofu/`, `hosts/`): a PR's plan waits for the owner's approval in the GitHub Environment `plan`
  (the plan needs the tofu secrets, so no PR gets them unseen), then comes as a comment; after the merge, the apply
  waits for the owner's approval in `production` (`main` only). `revert-pin.yml` runs in the environment `bot`.

## What only a person does

- Approve and merge other people's PRs (every repository; [access.md](access.md)).
- Merge the major updates the checks cannot prove (listed in [security.md](security.md)).
- Approve `tofu plan` on a PR (Environment `plan`) and `tofu apply` (Environment `production`).
- Change secrets (`sops`, [operations/secrets.md](operations/secrets.md)).
- Restore from backups, delete data.
- Manage people and groups (`users.int.bulbashenko.com`), and GitHub's settings, rulesets and environments.
- Suspend or resume Flux ([operations/incident.md](operations/incident.md)).
- The steps of [operations/initial-release.md](operations/initial-release.md) that cannot be automated.
