---
name: bootstrap
description: 'Scaffold a new service repository — layout, .gitignore, git hooks, and sequenced skill invocation (devbox → taskfile → dockerfile → docker-compose → helm → skaffold → argo-applicationset → ci → document) for single-service and multi-service monorepo layouts, with the delivery choices (image tag scheme, promotion mode, cluster topology) asked up front. Use when starting a repository or service from nothing: "new repo", "scaffold a project", "set up a monorepo", "start a new service". To bring an existing repo up to the conventions use housekeeping instead.'
license: Apache-2.0
metadata:
  requires: git devbox taskfile dockerfile docker-compose helm skaffold argo-applicationset ci secrets document
---

# Bootstrap

Scaffolds the standard layout, then drives each skill in order, so a new service repo has its
dev environment, gates, local loop, chart, GitOps wiring and CI in one pass. Every later skill
fills a directory this one created; nothing here restates their rules.

## What bootstrap does NOT do

- **Application source code** — the skeleton, not the implementation.
- **The platform app-of-apps** that syncs `deploy/argo/` — a platform-repo concern.
- **Cloud resources** — `deploy/terraform/` is scaffolded on request, then it's the `terraform`
  skill's.

## Process

```
PHASE 1: GATHER  →  PHASE 2: SCAFFOLD  →  PHASE 3: SKILLS
```

Ask one phase at a time.

### Phase 1: Gather

#### 1.1 Layout (blocking)

```
1. Single service  — source at the repo root, one chart
2. Monorepo        — source under services/<name>/, one chart and one Taskfile per service
```

#### 1.2 Names

The service name(s); for a monorepo also a short alias per service (`payment-service` →
`payment`) for `task payment:test`.

#### 1.3 Delivery

These depend on the case — ask, offering the default (`github-actions/delivery.md`):

| Choice | Default | Alternative |
|---|---|---|
| Image tags | short commit sha, pinned by digest in values | moving `:main` for dev + full-sha tags, prod by digest |
| Promotion lands as | pull request | bot commit to `main` (GitHub App, `[skip ci]`) |
| ArgoCD topology | one ArgoCD per cluster (cluster generator by `environment` label) | one ArgoCD for all clusters (`destination.name`) |
| Environments | `dev`, `prod` | add more env elements |

#### 1.4 Extras

Service-owned cloud resources (→ `deploy/terraform/`)? Shared local infrastructure the services
need on kind (a database, a broker, a mesh → a local umbrella chart in `deploy/local/charts/`)?
Dashboards (→ `deploy/dashboards/`)?

#### 1.5 Confirm

Present the plan — layout, names, the four delivery choices, extras, and the file tree below —
and wait for confirmation before writing anything.

### Phase 2: Scaffold

#### Directory structure

```
README.md
docs/                          # document fills: architecture.md (+ api.md if there is an API)
Taskfile.yaml                  # taskfile
devbox.json  devbox.lock       # devbox
.envrc
.pre-commit-config.yaml        # devbox: local hooks call tasks via scripts/in-devbox
scripts/in-devbox
Dockerfile  .dockerignore      # dockerfile (per service in a monorepo)
compose.yaml                   # docker-compose: production image + develop profile
skaffold.yaml                  # skaffold (root `requires:` in a monorepo)
.github/
  actions/setup-tools/action.yaml
  workflows/{audit,default,production,devbox-update}.yaml
  dependabot.yaml              # github-actions ecosystem
  actionlint.yaml              # only if self-hosted runner labels
deploy/
  argo/applicationset.yaml     # argo-applicationset
  charts/<service>/            # helm — values.yaml, defaults/, dev/, prod/, local/, templates/tests/
  local/kind.yaml              # kind cluster config (+ local/charts/ for shared local infra)
  dashboards/                  # if dashboards
  terraform/                   # if cloud resources
```

Monorepo additions:

```
.task/service.yaml             # tasks every service shares (build:image, template, lint:deploy)
services/<service>/
  Taskfile.yaml                # language tasks; includes ../../.task/service.yaml flattened
  .gitignore                   # this service's build output and local env files
  skaffold.yaml
  Dockerfile  .dockerignore
  chart -> ../../deploy/charts/<service>
```

Create the symlinks with `ln -s ../../deploy/charts/<service> services/<service>/chart` and check
they resolve. No `.gitkeep` files: every directory is filled in Phase 3.

#### `.gitignore` and `.dockerignore`

Always both. In a monorepo each service gets its own `services/<svc>/.gitignore` (language build
output, local env files) and `services/<svc>/.dockerignore` (written by `dockerfile`); the root
`.gitignore` keeps only what is repo-wide (`git` skill, *.gitignore*):

```gitignore
# Rendered manifests (task template:<env>)
.argo/
# Local secret files (pull:secrets / generate:secrets)
secrets/
.devbox/
# Exported kind kubeconfig, if a task writes one
.kube/
# go-task's own state — not .task/service.yaml
.task/checksum/
```

Plus the editor/OS block. The language's build output (`target/`, `node_modules/`, `dist/`) goes
in the root file only for a single-service repo; in a monorepo it is in the service's own file.

### Phase 3: Run skills in sequence

Each skill runs its own flow; pass it the Phase 1 answers instead of letting it re-ask.

| Step | Skill | Produces |
|---|---|---|
| 1 | `devbox` | `devbox.json` (`@latest`), `devbox.lock`, `.envrc`, `scripts/in-devbox`, `.pre-commit-config.yaml` |
| 2 | `taskfile` | Standard tasks, local-loop and promotion tasks, `.task/service.yaml` in a monorepo |
| 3 | `dockerfile` | Four-stage Dockerfile per service, `.dockerignore` |
| 4 | `docker-compose` | `compose.yaml` with the production service and the `dev` profile |
| 5 | `helm` | One chart per service, including `local/values.yaml` and `templates/tests/` |
| 6 | `skaffold` | `skaffold.yaml` (per service + root `requires:` in a monorepo), `deploy/local/kind.yaml` |
| 7 | `argo-applicationset` | `deploy/argo/applicationset.yaml` with the env elements and revisions from 1.3 |
| 8 | `ci` | `setup-tools`, the four workflows, `lint:versions` (orchestrates `github-actions`) |
| 9 | `document` | `README.md`, `docs/architecture.md` |

Then run `task lint` and `task audit` and fix what they report before handing over — a new
repo starts green.

```
Bootstrap complete.
  direnv allow            # once
  task --list
  task watch:kind         # or task watch:compose
```

## Companion skills — offer after completing

| Skill | Offer when |
|-------|-----------|
| `terraform` | Service-owned cloud resources were requested |
| `tagging` | OCI labels, chart labels or ArgoCD labels need the team's values |
| `secrets` | The service has a credential with no Vault path yet (`generate:secrets` stands in) |
