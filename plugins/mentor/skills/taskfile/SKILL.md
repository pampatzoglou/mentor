---
name: taskfile
description: 'Standard Taskfile conventions across all projects: CI, git hooks and developers call the same tasks; verb:qualifier naming (lint:rust, template:dev, run:kind); a check-only lint; parity checks; local-cluster, test-tier and promotion tasks; monorepo includes. Use when creating or editing Taskfile.yml / Taskfile.yaml, adding or renaming tasks, or moving inline CI, hook or README commands into tasks. Triggers on Taskfile, go-task, "task check", "task lint", "add a task".'
license: Apache-2.0
---

# Taskfile

All project automation lives in `Taskfile.yaml` (go-task). CI jobs, pre-commit hooks, devbox
scripts and developers call the same task — no divergence between "how it runs locally" and
"how CI runs it". The task name is the contract; its body may change freely.

## Core principle

CI must call project tasks, not contain inline command logic:

```yaml
# BAD — logic lives in CI, can't reproduce locally the same way
- run: helm lint ./charts && kubescape scan framework nsa .argo/

# GOOD — CI delegates to project automation
- run: task audit:dev
```

The same holds for git hooks (`entry: scripts/in-devbox task lint:image`, see `devbox`) and for
`devbox.json` scripts (`"lint": ["task lint"]`). A red CI job is reproduced with the task name
printed in its log.

## Naming

**`verb` or `verb:qualifier`.** The verb comes first; the qualifier narrows what it acts on.
A bare verb is the aggregate over its qualifiers.

| Qualifier kind | Examples | Bare verb |
|---|---|---|
| Environment | `template:dev`, `audit:prod`, `promote:dev` | every env in order (dev → prod) — except destructive verbs |
| Tool or surface | `lint:rust`, `lint:image`, `lint:workflows`, `lint:versions`, `scan:image`, `scan:secrets` | all of them |
| Runtime target | `run:compose`, `watch:kind`, `deploy:kind`, `stop:compose` | none — pick a target |
| Test tier | `test:unit`, `test:smoke`, `test:e2e`, `test:k6`, `test:chart` | the tiers in order, cheapest first |
| Artifact | `build:image`, `publish:image`, `generate:secrets` | — |

Rules:

- **Never reversed.** `lint:dev`, not `dev:lint` or `lint-dev`. `task lint:<TAB>` must list every
  lint.
- **One qualifier.** A second dimension with free-form values (chart name, region, tag) is a
  `KEY=VALUE` variable: `task template:dev CHART_NAME=api`. Qualifiers are a small fixed set;
  variables are open-ended. `template:dev:api` multiplies the task list combinatorially.
- **A long-lived local resource may own a namespace** when it has several verbs —
  `cluster:up`, `cluster:down`, `cluster:reset` — instead of `create:kind`/`delete:kind`. Pick
  one form per repo.
- **`_name` with `internal: true`** for helpers (`_charts`, `_promote`, `_skaffold`). They take
  their inputs through `requires: vars:`.
- **Per-module wildcards** in monorepos: `deploy:*` with `{{index .MATCH 0}}`, validated
  against the known module list in a precondition. An exact name (`deploy:all`) wins over the
  wildcard.

## Standard tasks

| Task | Contract |
|---|---|
| `default` | `task --list` |
| `fmt` | **Rewrites** files. Local and hooks only — never CI |
| `validate` | Type/syntax check plus the repo's parity checks (see below) |
| `lint` | **Checks only**: formatters in `--check` mode, linters with warnings as errors. Fans out to every `lint:*` |
| `test` | Every tier in order; CI calls the tiers it can run (`test:unit`) |
| `build` | Local build artifact |
| `build:image` / `publish:image` | Local single-arch image / multi-arch build and push (CI) |
| `scan` | Dependency advisories and licences; `scan:image` (trivy), `scan:secrets` (gitleaks) |
| `audit` | The full pre-merge gate: validate → lint → test → scan → per-env chart audits |
| `clean` | Remove generated artifacts (the local cluster is `delete:kind`/`cluster:down`, not this) |
| `install:hooks` | `pre-commit install`, idempotent via `status:` — devbox's `init_hook` calls it |

Domain tasks extend the set: `template`/`plan` for Helm and Terraform, the local-loop and
promotion groups below. `audit` keeps one meaning in every repo so CI can call it blind.

## Variables

Derive values from the files that own them, never retype them:

```yaml
vars:
  APP:
    sh: sed -n 's/^name = "\(.*\)"/\1/p' Cargo.toml | head -1   # or go.mod, package.json
  IMAGE: '{{.IMAGE | default .APP}}'
  TAG: '{{.TAG | default "dev"}}'
  CHARTS_DIR: deploy/charts
  OUTPUT_DIR: .argo
```

Renaming the app or bumping a toolchain then needs no Taskfile edit. Every variable takes a
command-line override through `default`.

## Parity checks

A value that must agree in two files gets a check, run from `validate` (or `lint:versions`)
so hooks and CI catch drift on the commit that causes it:

```yaml
_parity:
  internal: true
  vars:
    DOCKERFILE_TOOLCHAIN: { sh: "sed -n 's/^ARG TOOLCHAIN_VERSION=//p' Dockerfile" }
    CHART_APP_VERSION: { sh: "yq '.appVersion' {{.CHARTS_DIR}}/{{.APP}}/Chart.yaml" }
  preconditions:
    - sh: test "{{.DOCKERFILE_TOOLCHAIN}}" = "{{.TOOLCHAIN_VERSION}}"
      msg: Dockerfile ARG TOOLCHAIN_VERSION={{.DOCKERFILE_TOOLCHAIN}} but the toolchain file pins {{.TOOLCHAIN_VERSION}}
    - sh: test "{{.CHART_APP_VERSION}}" = "{{.VERSION}}"
      msg: Chart appVersion {{.CHART_APP_VERSION}} but the app is {{.VERSION}}
```

Typical pairs: Dockerfile `ARG` defaults ↔ toolchain file (compose builds with the defaults);
chart `appVersion` ↔ app version; CI tool pins ↔ `devbox.lock` (`lint:versions`, owned by
`github-actions`); values layering ↔ ApplicationSet ↔ skaffold.

## Local inner loop

Group local runs as `<verb>:<target>` so `compose` and `kind` read the same:

| Verb | Meaning |
|---|---|
| `run:<t>` | Production image, cluster constraints, attached (logs, port-forwards) |
| `watch:<t>` | Develop image with hot reload (`docker compose up --watch`, `skaffold dev`) |
| `deploy:<t>` | Build and deploy once, detached |
| `stop:<t>` | Remove the workload, keep the cluster / volumes |
| `delete:<t>` / `reset:<t>` | Destroy (and recreate) the local cluster — with `prompt:` |

Plain `run` (no qualifier) runs the binary on the host with debug logging.

**The local cluster is created by a task, idempotently**, and every task that talks to it
depends on that and refuses any other context:

```yaml
_create:kind:
  internal: true
  status:
    - kind get clusters | grep -qx {{.KIND_CLUSTER}}
  cmds:
    - kind create cluster --name {{.KIND_CLUSTER}} --config deploy/local/kind.yaml

deploy:kind:
  deps: [_create:kind]
  preconditions:
    # Anchored once, then `- *kind_context` on every other task that talks to the cluster.
    # CONTEXT is overridable, so pin it and require a localhost API server, which a
    # platform cluster's context can't satisfy even if renamed.
    - &kind_context
      sh: |
        [ "{{.CONTEXT}}" = "kind-{{.KIND_CLUSTER}}" ] || exit 1
        server=$(kubectl config view -o jsonpath='{.clusters[?(@.name=="{{.CONTEXT}}")].cluster.server}')
        case "$server" in https://127.0.0.1:*|https://localhost:*) ;; *) exit 1 ;; esac
      msg: refusing to run against '{{.CONTEXT}}' — only the local kind cluster
  cmds:
    - skaffold run --kube-context {{.CONTEXT}} --status-check=true
```

Pass `--context`/`--kube-context` explicitly on every `kubectl`, `helm` and `skaffold` call; a
bare one follows whatever context happens to be current. Tasks that may run unattended set
`SKAFFOLD_INTERACTIVE=false`.

Secrets the local run needs come from a dependency (`deps: [generate:secrets]` or
`pull:secrets`), never from the developer remembering — see `secrets`.

## Test tiers

| Tier | Needs | In CI |
|---|---|---|
| `test:unit` | nothing | every PR |
| `test:smoke` | a running instance (`run`, `run:compose`, `run:kind`) | optional |
| `test:chart` | a release on the local cluster (`helm test`) | PR e2e job |
| `test:e2e` | the full stack on kind | PR e2e job |
| `test:k6` | the **release** image, not a debug build | PR e2e job or on demand |

Tiers that need a target check for it first and say how to start one:

```yaml
preconditions:
  - sh: curl -fsS -m 2 -o /dev/null http://{{.HOST}}:{{.METRICS_PORT}}/healthz
    msg: Nothing healthy on {{.HOST}}:{{.METRICS_PORT}}; start it with `task run:compose` or `task run:kind`.
```

## Release and promotion tasks

Promotion is a values or ApplicationSet edit, so it is a task — CI runs it, and a human runs the
same task to roll back or pin by hand (see `github-actions` for the workflows that call them):

```yaml
_promote:
  internal: true
  requires: { vars: [ENV, TAG] }
  vars:
    FILE: '{{.CHARTS_DIR}}/{{.APP}}/{{.ENV}}/values.yaml'
  preconditions:
    - sh: 'echo "{{.TAG}}" | grep -Eq "^[A-Za-z0-9_][A-Za-z0-9_.-]{0,127}$"'
      msg: "TAG={{.TAG}} is not a valid image tag"
    - sh: 'test -z "{{.DIGEST}}" || echo "{{.DIGEST}}" | grep -Eq "^sha256:[0-9a-f]{64}$"'
      msg: "DIGEST={{.DIGEST}} is not a sha256 digest"
  cmds:
    - yq -i '.image.tag = "{{.TAG}}"' {{.FILE}}
    # The digest wins over the tag in the chart: a tag-only promote must not keep a stale one.
    - '{{if .DIGEST}}yq -i ''.image.digest = "{{.DIGEST}}"'' {{.FILE}}{{else}}yq -i ''del(.image.digest)'' {{.FILE}}{{end}}'
```

- Validate every input before editing (tag shape, `sha256:` digest, full 40-char revision that
  is an ancestor of `HEAD`).
- `yq` exits 0 when a selector matches nothing — re-read the value and fail if it didn't change.
- `promote:<env>` sets the image; `release:<env>` moves an env's pinned revision in the
  ApplicationSet (`argo-applicationset`). `trigger:<workflow>` wraps `gh workflow run`, with
  `prompt:` for production.

## Monorepos

One Taskfile per module, included under its name with a short alias; logic every module shares
lives once in `.task/<kind>.yaml`, included flattened by each module:

```yaml
# Taskfile.yaml (root)
includes:
  payment-service: { taskfile: services/payment-service, dir: services/payment-service, aliases: [payment] }

tasks:
  lint:
    deps: [lint:versions, payment-service:lint, order-service:lint]
```

```yaml
# services/payment-service/Taskfile.yaml
includes:
  service:
    taskfile: ../../.task/service.yaml
    dir: ../..
    flatten: true
    vars: { SERVICE: payment-service, SERVICE_DIR: services/payment-service }
```

Module tasks are `task payment:test`; cross-module actions stay verb-first at the root
(`deploy:payment`, `test:e2e`). Shared-file variables use `'{{.X | default "…"}}'`: an included
file's vars take precedence over its includer's.

## Task dependencies

`deps:` run in parallel before `cmds`; `task:` calls in `cmds` run in order. Use `cmds` when
order matters (`audit`), `deps` for independent fan-out (`lint`). A helper several deps share
gets `run: once`.

## Destructive tasks — always `prompt:`

Anything that deletes data, mutates infrastructure or releases to production carries `prompt:`
(`delete:kind`, `reset:kind`, `destroy:prod`, `trigger:production`). `prompt:` fires even when
called as a dependency; CI that must run one non-interactively passes `--yes` explicitly.
Destructive verbs have no bare all-envs variant — `task destroy` must not exist.

## Shell gotchas

Task runs commands with its own POSIX shell (mvdan/sh), not bash:

- Under `set -e`, a loop whose last command fails ends the script — `[ -f "$f" ] && X=…` in a
  loop aborts on a missing file. Use an explicit `if`.
- No `umask`, no process substitution. Create restricted files with `install -m 600 /dev/null f`.
- Inline Go templates in a value that itself is templated need escaping:
  `{{"{{"}}.Group{{"}}"}}`.

## Helm chart tasks

For repos that deploy Helm charts, `template`, `lint` and `audit` per environment follow the
layering the ApplicationSet uses. The full reference — output directories, the canonical
chart Taskfile, kubeconform and kubescape configuration — is **`helm-tasks.md`**. Load it when a
`deploy/charts/` directory is present.

## What not to add

- Reversed or hyphenated names (`dev:lint`, `lint-dev`).
- A second `:` qualifier — use a variable.
- A `fmt` call inside `lint`/`audit` — CI must not rewrite the tree and pass.
- Inline logic that belongs in the build system — if `npm run build` exists, call it.
- Destructive tasks without `prompt:`, or a bare all-envs variant of one.

## Companion skills — offer after completing

| Skill | Offer when |
|-------|-----------|
| `devbox` | No `devbox.json` — tasks won't have pinned tools without it |
| `github-actions` | No `.github/workflows/`, or workflows don't call tasks |
| `document` | README doesn't document `task --list` and the main tasks |

Ask as a single grouped question — not mid-task, not separately for each.
