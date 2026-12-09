# GitHub Actions — Delivery (build once, promote through git)

## Contents

- [The model](#the-model)
- [Choices per repo](#choices-per-repo)
- [Image job](#image-job)
- [Promoting dev](#promoting-dev)
- [Promoting prod](#promoting-prod)
- [Rollback](#rollback)
- [Never](#never)

Companion to `SKILL.md`. PR-time checks are in `kubernetes-ci.md`; promotion into a *separate*
GitOps repo is `cross-repo-promotion.md`. This file is the default: the ApplicationSet, the
charts and the code live in the same repo.

## The model

```
push to main ──► default.yaml ──► image <registry>/<app>:<short sha>@<digest>
                                   └─► dev:  values or :main tag ──► ArgoCD (dev tracks main)
run by hand  ──► production.yaml ─► prod: <env>/values.yaml image.* + ApplicationSet revision pin
                                         ──► ArgoCD (prod tracks a pinned commit)
```

- **Build once per commit**, on `main`. Branches build without pushing (or not at all).
- **Every environment is a git edit.** CI never runs `kubectl`/`helm` against a real cluster;
  ArgoCD syncs what git says.
- **dev tracks `main`.** **prod is pinned to a full 40-char commit SHA** in the ApplicationSet's
  env element (`argo-applicationset`), so a merge to main reaches prod only through
  `production.yaml`, and the chart, values and image move to prod together.
- The edits themselves are tasks (`promote:<env>`, `release:<env>`, `taskfile` skill) so a human
  can run the same thing to roll back.

## Choices per repo

These depend on the case. Ask, or read them off the repo; don't mix them within one repo.

**Image tag** — the default is short sha + digest.

| Scheme | dev picks up a new build by | Use when |
|---|---|---|
| **`:<short sha>`, pinned `@sha256:` in values (default)** | a values commit to `main` (`promote:dev`) | One deployable, or every image moves together; the values file always says exactly what runs |
| `:main` (moving) + `:sha-<full sha>` | ArgoCD re-pulling `:main` (`pullPolicy: Always`), no commit | Several services building in a matrix, where a values commit per service per push is churn. prod still pins digests |

Whatever the scheme, **prod is deployed by digest**, and the chart refuses to render prod without
one (`image.requireDigest`, `helm` skill).

**How a promotion lands on `main`**

| Mode | How | Use when |
|---|---|---|
| **Bot commit** | A GitHub App token commits to `main` with `[skip ci]`; needs a ruleset bypass for the App | The team accepts automated commits to `main`; fastest path; prod still gated by the `prod` environment's required reviewers |
| **Pull request** | The job edits the file and opens a PR (or uploads it as an artifact for a human to PR); merging is the rollout | `main` is fully protected, or prod changes must be reviewed as diffs |

## Image job

`default.yaml`, one job per image (matrix in a monorepo):

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: default
  cancel-in-progress: false      # never abandon a half-pushed image or values update

jobs:
  image:
    runs-on: ubuntu-latest
    environment: dev             # OIDC subject the registry role trusts
    permissions:
      contents: read
      id-token: write            # OIDC → registry; also keyless signing
      attestations: write        # build provenance (optional)
    outputs:
      tag: ${{ steps.ref.outputs.tag }}
      digest: ${{ steps.digest.outputs.digest }}
    steps:
      - uses: actions/checkout@<sha> # vX
        with: { persist-credentials: false }
      - uses: ./.github/actions/setup-tools
        with: { trivy: "true", buildx: "true" }
      # … registry login via OIDC (cloud credentials action, or docker/login-action for ghcr)

      - name: Compute the image reference
        id: ref
        env: { REGISTRY: "<registry>", REPOSITORY: "<app>", SHA: "${{ github.sha }}" }
        run: |
          set -euo pipefail
          tag="${SHA::7}"
          echo "repository=${REGISTRY}/${REPOSITORY}" >> "$GITHUB_OUTPUT"
          echo "tag=${tag}" >> "$GITHUB_OUTPUT"
          # A re-run must not push over an existing (possibly immutable) tag.
          if docker buildx imagetools inspect "${REGISTRY}/${REPOSITORY}:${tag}" >/dev/null 2>&1; then
            echo "exists=true" >> "$GITHUB_OUTPUT"
          else
            echo "exists=false" >> "$GITHUB_OUTPUT"
          fi

      # Scan before anything is pushed.
      - if: steps.ref.outputs.exists == 'false'
        run: task scan:image

      - if: steps.ref.outputs.exists == 'false'
        env: { REPOSITORY: "${{ steps.ref.outputs.repository }}", TAG: "${{ steps.ref.outputs.tag }}" }
        run: task publish:image TAGS="${REPOSITORY}:${TAG}" VERSION="$TAG" CACHE=true

      # Built now or by an earlier run: either way, pin the digest.
      - id: digest
        env: { REPOSITORY: "${{ steps.ref.outputs.repository }}", TAG: "${{ steps.ref.outputs.tag }}" }
        run: |
          set -euo pipefail
          digest="sha256:$(docker buildx imagetools inspect "${REPOSITORY}:${TAG}" --raw | sha256sum | cut -d' ' -f1)"
          echo "$digest" | grep -Eq '^sha256:[0-9a-f]{64}$' || { echo "::error::no digest for ${REPOSITORY}:${TAG}"; exit 1; }
          echo "digest=${digest}" >> "$GITHUB_OUTPUT"
          echo "image \`${REPOSITORY}:${TAG}@${digest}\`" >> "$GITHUB_STEP_SUMMARY"
```

- `publish:image` (a task) does the multi-arch `buildx` build with OCI labels from CI
  (`version`, `revision`, `created` — `tagging` skill) and the GHA layer cache.
- **Provenance and signing** are cheap once OIDC is wired: `actions/attest-build-provenance` and
  a keyless `cosign sign <image>@<digest>`. Always sign the digest, never a tag.
- Registry credentials come from OIDC. A long-lived registry password in a repo secret is a
  finding (`GITHUB_TOKEN` for ghcr is fine).

## Promoting dev

Bot-commit mode, the job after `image`. It needs no cloud credentials, so it runs GitHub-hosted:

```yaml
  values:
    needs: image
    runs-on: ubuntu-latest
    steps:
      - id: app
        uses: actions/create-github-app-token@<sha> # vX
        with:
          app-id: ${{ secrets.RELEASE_BOT_ID }}
          private-key: ${{ secrets.RELEASE_BOT_PRIVATE_KEY }}
      - uses: actions/checkout@<sha> # vX
        with: { ref: main, token: "${{ steps.app.outputs.token }}" }
      - uses: ./.github/actions/setup-tools
        with: { yq: "true" }
      - env:
          TAG: ${{ needs.image.outputs.tag }}
          DIGEST: ${{ needs.image.outputs.digest }}
          APP_SLUG: ${{ steps.app.outputs.app-slug }}
        run: |
          set -euo pipefail
          git config user.name "${APP_SLUG}[bot]"
          git config user.email "${APP_SLUG}[bot]@users.noreply.github.com"
          for attempt in 1 2 3; do
            git fetch origin main && git reset --hard origin/main
            task promote:dev TAG="$TAG" DIGEST="$DIGEST"
            if git diff --quiet; then echo "dev already at ${TAG}"; exit 0; fi
            git commit -am "chore(deploy): dev → ${TAG} [skip ci]"
            git push origin HEAD:main && exit 0
            echo "push raced another commit (attempt ${attempt}); retrying"
          done
          echo "::error::could not push the dev values update"; exit 1
```

`[skip ci]` stops the values commit from re-triggering the build. The retry loop re-applies the
task on a fresh `main` rather than rebasing. In PR mode, replace the push with
`peter-evans/create-pull-request` (App token, so CI runs on it). With the moving-`:main` scheme
there is no dev job at all.

## Promoting prod

`production.yaml`, `workflow_dispatch` with an optional `revision` input:

1. Check out `main` with `fetch-depth: 0`; resolve `revision` (empty = `main` HEAD) and fail
   unless it is an ancestor of `origin/main`.
2. Make sure an image for it exists — build it as above (skipped when it exists), or, when the
   default workflow already pushed every commit, resolve its digest and fail if missing ("was
   its build on main green?").
3. `task promote:prod TAG=… DIGEST=…`, then `task release:prod REVISION=<the commit carrying those
   values>`, so the pin and the image reference move together.
4. Land it — bot commit (`[skip ci]`, same retry loop) or PR — and write the before/after diff
   to `$GITHUB_STEP_SUMMARY`.

Gate it with the `prod` GitHub environment (required reviewers) on the job that pushes.
`concurrency: { group: production, cancel-in-progress: false }`. Wrap it locally as
`task trigger:production` (with `prompt:`).

## Rollback

- **Image**: run `production.yaml` again with an older `revision`; its image already exists and
  is reused, not rebuilt.
- **Chart or values**: revert on `main`, then promote.
- **By hand**: `task promote:prod TAG=… DIGEST=…` and `task release:prod REVISION=…`, then commit —
  the same tasks CI runs.

## Never

- `kubectl apply` / `helm upgrade` from CI against a real cluster.
- A floating tag (`:latest`, `:main`) in prod, or a tag without a digest.
- Rebuilding an image for prod from a different commit than the one pinned.
- A long-lived PAT for the bot — use a GitHub App token.
