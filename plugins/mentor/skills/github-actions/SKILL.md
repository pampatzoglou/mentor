---
name: github-actions
description: 'GitHub Actions CI that delegates all job logic to Taskfile tasks: the checkout + setup-tools + task pattern, the reusable setup-tools composite action and its exact version parity with devbox.lock, SHA pinning, security hardening, OIDC auth, matrix strategies, environment protection, and the audit / default / production workflow set that builds sha-tagged, digest-pinned images and promotes them through GitOps. Use when editing files under .github/workflows/ or .github/actions/, pinning actions by SHA, setting permissions, wiring OIDC to a cloud, or adding a matrix or environment gate. For generating a repo''s CI from scratch use the ci skill.'
license: Apache-2.0
---

# GitHub Actions

All CI workflows follow one principle: **the workflow handles infrastructure (checkout, tool installation, auth, caching); tasks handle logic (`task X`)**. Workflows with inline commands are harder to reproduce locally, harder to test, and harder to maintain.

## Core pattern

Every job: check out, install the tools this job needs, then call a task.

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  with:
    persist-credentials: false
- uses: ./.github/actions/setup-tools     # installs pinned tools — see below
  with:
    helm: "true"
    kubectl: "true"
- run: task audit:dev
```

**Do not use devbox in CI.** Devbox is the *developer's* environment manager — it owns the
laptop, not the runner. On a runner it adds a large Nix closure to restore on every job, a
third-party action in every job's critical path, and an opaque failure mode (`task: command
not found` meaning "the Nix install failed"). Install tools with their own pinned setup
actions instead.

What devbox is still authoritative for: **the version numbers**. `devbox.lock` resolved the
toolchain; CI installs exactly those versions through different means. That parity is an obligation,
not a nicety — see **Keeping CI and devbox in sync** below. If they drift, a chart renders one
way on a laptop and another way in CI, and you find out from a failed deploy.

See the `devbox` skill for the package list and the `taskfile` skill for task conventions.

This file covers the generic foundations. For Kubernetes/ArgoCD delivery, two reference files go deeper: `kubernetes-ci.md` (PR-time lint/template/audit) and `cross-repo-promotion.md` (merge-time image-tag promotion into the GitOps repo).

## The setup-tools composite action

Installing tools inline in every job means the same pinned SHA and version pasted into six
places, which drifts the moment one gets bumped. Put it in one composite action with a toggle
per tool, so each job asks for exactly what it needs.

`.github/actions/setup-tools/action.yaml`:

```yaml
name: Setup tools
description: Install the pinned toolchain for one job. Versions must equal devbox.lock — `task lint:versions`.

inputs:
  task:        { description: Install go-task,     default: "true" }
  helm:        { description: Install helm,        default: "false" }
  kubectl:     { description: Install kubectl,     default: "false" }
  kubeconform: { description: Install kubeconform, default: "false" }
  kubescape:   { description: Install kubescape,   default: "false" }
  terraform:   { description: Install terraform,   default: "false" }
  # … one toggle per tool a job may need: yq, hadolint, trivy, actionlint, k6, a language
  # toolchain, and `buildx` (setup-buildx + the GHA cache token for `publish:image`).

runs:
  using: composite
  steps:
    # go-task is on by default — every job's entry point is `task <name>`.
    - name: Install go-task
      if: inputs.task == 'true'
      uses: go-task/setup-task@a00fbb05ce67b35648be3c78cbc9fd85354c757e # v2.2.0
      with:
        version: 3.53.1                 # devbox.lock: go-task

    - name: Install helm
      if: inputs.helm == 'true'
      uses: azure/setup-helm@9bc31f4ebc9c6b171d7bfbaa5d006ae7abdb4310 # v5.0.1
      with:
        version: v4.3.0                 # devbox.lock: kubernetes-helm

    - name: Install kubectl
      if: inputs.kubectl == 'true'
      uses: azure/setup-kubectl@bda439f5f36b99b262ebdcd3613869bddb064c8e # v5.2.0
      with:
        version: v1.34.2                # devbox.lock: kubectl

    - name: Install terraform
      if: inputs.terraform == 'true'
      uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e # v4.0.1
      with:
        terraform_version: 1.9.8        # devbox.lock: terraform
        terraform_wrapper: false        # the wrapper mangles exit codes task relies on

    # Tools with no maintained setup action: fetch the release, arch-detected.
    - name: Install kubeconform
      if: inputs.kubeconform == 'true'
      shell: bash
      env:
        KUBECONFORM_VERSION: "0.8.0"    # devbox.lock: kubeconform
      run: |
        set -euo pipefail
        arch=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
        curl -fsSL "https://github.com/yannh/kubeconform/releases/download/v${KUBECONFORM_VERSION}/kubeconform-linux-${arch}.tar.gz" \
          | tar -xz -C /usr/local/bin kubeconform

    - name: Install kubescape
      if: inputs.kubescape == 'true'
      shell: bash
      env:
        KUBESCAPE_VERSION: "4.0.15"     # devbox.lock: kubescape
      run: |
        set -euo pipefail
        arch=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
        curl -fsSL -o /usr/local/bin/kubescape \
          "https://github.com/kubescape/kubescape/releases/download/v${KUBESCAPE_VERSION}/kubescape-ubuntu-${arch}"
        chmod +x /usr/local/bin/kubescape
```

Rules for this file:

- **Every `uses:` is SHA-pinned** — composite actions are not exempt (see **Pinning actions to digests**).
- **Every version carries a `# devbox.lock: <pkg>` comment** naming the package as `devbox.json` spells it. That comment is what `task lint:versions` reads.
- **Default to `false`** for everything except `task`. A job that only runs unit tests shouldn't install helm.
- **No arch hardcoding** in the `curl` fallbacks — detect it, same rule as the `dockerfile` skill.
- `terraform_wrapper: false` — the wrapper wraps stdout/exit codes and breaks `task`'s error propagation.

## Keeping CI and devbox in sync

`devbox.lock` resolved one exact version per tool; CI installs **that** version, not one
"compatible" with it. Enforce it as a lint task, so the commit that moves one side fails until
the other moves too:

```yaml
lint:versions:
  desc: Fail if a tool version in .github/actions/setup-tools drifts from devbox.lock
  cmds:
    - |
      set -eu
      status=0
      grep 'devbox.lock:' .github/actions/setup-tools/action.yaml > "${TMPDIR:-/tmp}/ci-versions.$$" || true
      while IFS= read -r line; do
        # version: v1.2.3 | terraform_version: 1.2.3 | KUBECONFORM_VERSION: "1.2.3"
        ver=$(printf '%s' "$line" \
          | sed -n 's/.*[Vv][Ee][Rr][Ss][Ii][Oo][Nn]:[[:space:]]*"\{0,1\}v\{0,1\}\([0-9][0-9A-Za-z.+-]*\).*/\1/p')
        pkg=$(printf '%s' "$line" | sed -n 's/.*devbox\.lock:[[:space:]]*\([A-Za-z0-9_.-]*\).*/\1/p')
        if [ -z "$ver" ] || [ -z "$pkg" ]; then
          echo "✗ unparseable pin: $line"; status=1; continue
        fi
        # `<pkg>@latest` normally; a held-back `<pkg>@1.33` matches too.
        want=$(jq -r --arg p "$pkg" \
          '[.packages | to_entries[] | select(.key | startswith($p + "@")) | .value.version][0] // empty' \
          devbox.lock)
        if [ -z "$want" ]; then echo "✗ $pkg is not in devbox.lock"; status=1; continue; fi
        if [ "$ver" != "$want" ]; then echo "✗ $pkg: CI pins $ver but devbox.lock has $want"; status=1; fi
      done < "${TMPDIR:-/tmp}/ci-versions.$$"
      rm -f "${TMPDIR:-/tmp}/ci-versions.$$"
      if [ "$status" -eq 0 ]; then echo "✓ CI tool versions match devbox.lock"; fi
      exit "$status"
```

An unparseable or unknown pin is a failure, not a skip — a check that silently skips lines
reads as a guarantee while asserting nothing. `lint` depends on it, and a pre-commit hook runs
it when `.github/` or `devbox.lock` changes. A dev container, if the repo has one, gets the same
check against its own pins.

## Workflow set

| Workflow | Trigger | Does |
|---|---|---|
| `audit.yaml` | `pull_request`, push to `main` | The pre-merge gate as parallel jobs: `task lint`, `task test:unit`, `task scan`, `task audit:<env>` (matrix), `task scan:image` |
| `default.yaml` | push to `main` | Build and push the image, promote it to dev — see [delivery.md](delivery.md) |
| `production.yaml` | `workflow_dispatch` (optional `revision` input) | Promote a commit on `main` to prod — see [delivery.md](delivery.md) |
| `devbox-update.yaml` | weekly | `devbox update` as a PR (`devbox` skill) |

Monorepos that run a full-stack test add an e2e job on `pull_request`: `task deploy:all` on a
kind cluster in the runner, then `task test`, and `task status` on failure.

```yaml
name: Audit
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: ./.github/actions/setup-tools
        with:
          helm: "true"
          kubeconform: "true"
          hadolint: "true"
          actionlint: "true"
      - run: task lint        # fmt --check, linters, lint:versions, charts per env

  audit-charts:
    name: audit (${{ matrix.env }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        env: [dev, prod]
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: ./.github/actions/setup-tools
        with:
          helm: "true"
          kubescape: "true"
      - run: task audit:${{ matrix.env }}
```

Every job sets `timeout-minutes`. `actionlint` runs as `task lint:workflows`; self-hosted runner
labels go in `.github/actionlint.yaml` so it doesn't flag them.

## Security hardening

| Practice | How |
|---|---|
| Minimal permissions | `permissions: contents: read` at workflow level; add only what individual jobs actually need |
| OIDC over long-lived tokens | `id-token: write` + cloud OIDC action; never store static credentials in secrets when OIDC is available |
| Pin actions to a commit SHA | Pin **every** `uses:` to a full-length commit SHA — never a tag or branch. Tags are mutable and re-pointable (the `tj-actions/changed-files` 2025 supply-chain attack). Keep the version in a trailing comment; let Dependabot/Renovate bump it. See **Pinning actions to digests** below. |
| No credential persistence | `persist-credentials: false` on `actions/checkout` when downstream steps don't need git push |
| No script injection | Never interpolate untrusted inputs (PR titles, branch names) into `run:` commands |
| Avoid `pull_request_target` | Has secret access but can checkout fork code — dangerous combination |
| Environment protection | Use GitHub Environments with required reviewers for production deploys |
| Cross-repo writes | Mint a scoped GitHub App token (`actions/create-github-app-token`) for git/PR ops against another repo — never store a long-lived PAT |

OIDC example (AWS):
```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@e1253824e5c10ff9df46874f81ed3ec929e19cfd # v6.3.0
    with:
      role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
      aws-region: us-east-1
```

## Pinning actions to digests

Tags (`@v4`, `@v4.2.2`) and branches (`@main`) are **mutable** — whoever controls the action's repo can move them to point at new code. A leaked maintainer token or a poisoned tag re-point then runs arbitrary code in your pipeline with your secrets and `GITHUB_TOKEN`. This is not hypothetical: the March 2025 `tj-actions/changed-files` compromise retroactively altered tags and leaked secrets from thousands of workflows. A full-length commit SHA is immutable — it pins the exact tree you reviewed.

```yaml
# ✅ pinned to a digest; version in a trailing comment for readability + Dependabot
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
- uses: go-task/setup-task@a00fbb05ce67b35648be3c78cbc9fd85354c757e # v2.2.0

# ❌ mutable — never in real workflows
- uses: actions/checkout@v4
- uses: actions/checkout@main
```

Rules:
- Pin **every** `uses:` to a 40-character commit SHA — first-party `actions/*` included. "Trusted org" is not the same as "immutable ref".
- Keep the human-readable version in a trailing `# vX.Y.Z` comment so the pin stays reviewable and bumpable.
- Pin Docker-based actions by digest too: `uses: docker://image@sha256:...`.
- **Automate the bumps** so SHA-pinning doesn't mean stale actions — Dependabot or Renovate updates both the SHA and the comment.

Resolve a tag to its SHA, or convert a whole repo in bulk:
```sh
gh api repos/actions/checkout/commits/v4.2.2 --jq .sha   # one action
pinact run          # or: ratchet pin — rewrites every tag in .github/workflows to a SHA
```

Dependabot keeps them current:
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

## Matrix strategies

Use matrix for running the same job across environments, platforms, or named dimensions:

```yaml
strategy:
  fail-fast: false         # show all failures, not just the first
  matrix:
    env: [dev, prod]

steps:
  - run: task audit:${{ matrix.env }}
```

`fail-fast: false` is almost always correct — seeing all failures at once is more useful than stopping at the first.

## Caching

The setup actions above are fast and need no caching of their own. For language-level caches, add after the setup step:

```yaml
# Go modules
- uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
  with:
    path: ~/go/pkg/mod
    key: go-${{ runner.os }}-${{ hashFiles('**/go.sum') }}

# npm
- uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
  with:
    path: ~/.npm
    key: node-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}

# Cargo
- uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
  with:
    path: ~/.cargo
    key: cargo-${{ runner.os }}-${{ hashFiles('**/Cargo.lock') }}
```

## Delivery

Images are built once per commit on `main`, tagged with the short commit sha and **deployed by
digest**; environments move by editing values or the ApplicationSet in git, never by a CI job
talking to a cluster. Which promotion mode (bot commit or PR), which tag scheme, and same-repo vs
separate GitOps repo are per-repo choices — [delivery.md](delivery.md) has the decision table and
the canonical jobs.

## Uploading artifacts

Upload scan/audit results even on failure so they're available for triage:

```yaml
- uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
  if: always()
  with:
    name: audit-results
    path: audit-results/
    retention-days: 7
```

## Secrets and fork PRs

Fork PRs get no secrets. The `secrets` context is **not available in `if:`**, so map the check
to an env var and test that:

```yaml
jobs:
  integration:
    env:
      HAS_API_KEY: ${{ secrets.API_KEY != '' }}
    steps:
      - name: Run integration tests
        if: env.HAS_API_KEY == 'true'
        run: task test:integration
        env:
          API_KEY: ${{ secrets.API_KEY }}
```

A whole job that needs secrets is simpler to gate on origin:
`if: github.event_name == 'push' || github.event.pull_request.head.repo.full_name == github.repository`.

Document required secrets and variables in the workflow's header comment, including where they
come from (repo secret, org variable, GitHub App).

## Concurrency: cancel vs serialize

`cancel-in-progress: true` — correct for PR checks. Cancel the old run when a new push arrives.

`cancel-in-progress: false` — correct for anything that publishes or deploys: a half-pushed
image or a half-written values commit is worse than a slow queue. A workflow that does both
checks and publishing cancels everywhere except `main`:
`cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}`.

```yaml
# For deploy jobs:
concurrency:
  group: deploy-${{ matrix.env }}-${{ github.ref }}
  cancel-in-progress: false
```

## Common failure patterns

| Symptom | Cause |
|---|---|
| `task: command not found` | the `setup-tools` step was omitted, or its `task` input was set to `"false"` |
| `task X` hangs | Task waiting for stdin — add `--yes` or non-interactive flags |
| a tool works locally but not in CI | its version is missing from `setup-tools`, or drifted from `devbox.lock` — `task lint:versions` |
| Cache miss every run | Cache key changes each run — check that lockfiles aren't being modified before the cache step |
| Fork PRs skip steps | Expected — forks get no secrets; gate on an env var, never `secrets.X` in `if:` |

## Kubernetes CI/CD — reference files

For Helm/ArgoCD repos the pipeline splits across two companion files; read the one that matches the task:

| File | Covers | When |
|---|---|---|
| `kubernetes-ci.md` | lint/template/audit matrix over environments, the `.argo/` render check, branch protection | PR-time checks |
| `delivery.md` | image build on `main`, sha + digest tagging, dev/prod promotion in the same repo | merge-time and release |
| `cross-repo-promotion.md` | promoting into a **separate** GitOps repo via a scoped GitHub App token and an auto-merged PR | merge-time, separate-repo topology only |

## Companion skills — offer after completing

When the CI workflow is done, check the repo and offer whichever of these are missing or incomplete:

| Skill | Offer when |
|-------|-----------|
| `devbox` | No `devbox.json`/`devbox.lock` — CI does not use devbox, but the lock is the source of the versions `setup-tools` installs |
| `taskfile` | No `Taskfile.yaml` / `Taskfile.yml` in the repo root — CI calls tasks, so this is a blocker if missing |
| `document` | No `docs/ARCHITECTURE.md`, or existing README doesn't describe the CI/CD pipeline |

Ask as a single grouped question — not mid-task, not separately for each.
