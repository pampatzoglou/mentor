---
name: housekeeping
description: 'Stateful, idempotent sweep of a Kubernetes service repo. Applies companion skills in pass order (devbox/taskfile → dockerfile/compose → helm → kubernetes → argo/skaffold → github-actions → tidy → prune → document) and iterates until the repo converges, writing .housekeeping/state.yaml breadcrumbs so re-runs skip completed items. Use when asked to clean up, standardize or bring an existing service repo up to the conventions, or to resume a sweep when .housekeeping/state.yaml exists. Does not cover Terraform — use the terraform skill for IaC repos.'
license: Apache-2.0
metadata:
  requires: devbox taskfile dockerfile docker-compose helm argo-applicationset skaffold kubernetes secrets github-actions tidy prune document
---

# Repo Housekeeping

Multi-pass, stateful sweep of a service repo. Each pass applies one companion skill's standards in full. Passes repeat until a complete cycle produces no new changes — at which point the repo has converged.

**Take your time.** This is a marathon, not a sprint. Read each file before touching it. Write state after every item. When something is unclear, flag it and move on — don't guess.

---

## Scope vs sibling skills

| Skill | Responsibility |
|---|---|
| `housekeeping` | Orchestrator — runs companion skills in order, tracks state, iterates to convergence |
| `bootstrap` | Creates a repo from nothing. Housekeeping converges an *existing* one — never scaffold a whole repo from here |
| `platform-review` | Reviews a *diff* and reports. Housekeeping sweeps the whole tree and *fixes* |
| `tidy` | Mechanical style drift — called as Pass 6 |
| `prune` | Removal and dead code — called as Pass 7 |
| `document` | Documentation generation — called as Pass 8 |
| `terraform` | **Out of scope.** No pass covers `.tf` — invoke the `terraform` skill directly |

**This skill holds no standards of its own.** Every rule belongs to the skill named in its
pass. When a pass needs a criterion, load that skill and apply *its* checklist rather than
restating it here — a copy here is a copy that drifts. The tables below are item inventories
and auto-fix policy, not a second source of truth.

Do not inline `tidy`, `prune`, or `document` logic here. Invoke each as its own pass with its own state entries.

---

## State file

**Location**: `.housekeeping/state.yaml` in the root of the repo being swept.

**Persistence**: commit it to share progress across the team. The state file is the authoritative record of what has been done and why.

```yaml
version: "1"
lastRun: ""          # ISO timestamp — updated at the start of each run
repo: ""             # `git remote get-url origin` — sanity-check on re-run (not a path: it differs per clone)
items:
  <item-id>:
    status: pending | completed | skipped | failed | flagged
    completedAt: ""  # set when status is resolved
    action: ""       # what was done, why skipped, or what manual action is needed
```

**Item ID format**: `<pass>.<area>.<target>.<check>`

Examples:
- `p1.devbox.init-hook`
- `p1.taskfile.charts`
- `p1.taskfile.ci-integration`
- `p2.helm.api.chart-yaml.name-matches-dir`
- `p2.helm.api.helpers.selector-no-version`
- `p3.k8s.api.security.run-as-non-root`
- `p3.k8s.api.resources.limits-set`
- `p3.k8s.api.probes.readiness-exists`
- `p4.argo.applicationset.env-revision`
- `p5.ci.workflow.calls-tasks`
- `p6.tidy.helm.api.deployment`
- `p7.prune.helm.api.values`
- `p8.docs.readme`

**Write state after every single item.** Interrupted runs never reprocess completed work.

---

## Run protocol

1. **Load state** — read `.housekeeping/state.yaml`. Create it if absent.
2. **Set `lastRun`** — write current ISO timestamp and save immediately.
3. **Execute passes in order** — for each pass, enumerate items, skip `completed`/`skipped`, process the rest.
4. **Emit a breadcrumb per item** — one line of conversational output:
   ```
   [completed] p1.taskfile.charts — added template:dev and template:prod tasks
   [skipped]   p1.taskfile.local-loop — repo has no kind cluster setup
   [failed]    p2.helm.api.values.no-latest — image.tag: latest in dev/values.yaml — manual fix needed
   ```
5. **Convergence check** — after all passes, the repo has converged when **no item is
   `pending` or `failed`**. Otherwise run another cycle if this one completed anything; if it
   completed nothing, stop and report — what's left needs a human.
6. **Report** remaining `pending`, `failed` and `flagged` items. The next run picks up from state.

`failed` = needs a human fix, blocks convergence. `flagged` = a proposal awaiting the user's
yes/no (every `prune` finding) — reported, never blocking; the user's answer turns it into
`completed` or `skipped`.

---

## When to fix vs when to flag

**Fix automatically** — safe, mechanical, no domain knowledge required:
- Adding missing keys to `values.yaml` with their canonical defaults
- Adding missing helpers to `_helpers.tpl`
- Adding `ignoreMissingValueFiles: true`
- Adding `goTemplate: true` + `missingkey=error`
- Creating stub files (`NOTES.txt`, `.helmignore`, `defaults/values.yaml`)
- Adding standard task definitions (`template:dev`, `lint`, `audit`) from the `taskfile` skill
- Setting `serviceAccount.automount: false`
- Adding missing PSA labels to `managedNamespaceMetadata`

**Flag and set `failed`** — requires human judgment:
- Security issues — hardcoded credentials, tokens, API keys
- Ambiguous values — which Vault path, which cluster name, which namespace
- Structural conflicts — existing patterns that contradict the standards but may be intentional
- Anything where the correct value cannot be derived from the existing code

Never silently drop a finding. If you can't auto-fix it, `status: failed` with a clear `action` is the right outcome.

---

## Passes

### Pass 1 — Foundation

Goal: tooling and automation work before touching chart content.

#### 1a. devbox — load `devbox` skill

| Item | Check | Auto-fix |
|---|---|---|
| `p1.devbox.exists` | `devbox.json` and `devbox.lock` present | Create; `devbox install` writes the lock |
| `p1.devbox.envrc` | `.envrc` with `eval "$(devbox generate direnv --print-envrc)"` | Create |
| `p1.devbox.latest` | Packages are `@latest` (a held-back constraint carries a reason) | Rewrite to `@latest`, `devbox update` — flag if a constraint looks deliberate |
| `p1.devbox.packages` | Every tool a task calls is a devbox package (`kubernetes-helm`, `kubectl`, `kind`, `skaffold`, `kubeconform`, `kubescape`, `hadolint`, `trivy`, `actionlint`, `yq-go`, `pre-commit`, `gitleaks`, as used) | Add |
| `p1.devbox.scripts-delegate` | Every `shell.scripts` entry is `task <name>` | Rewrite; move logic into a task |
| `p1.devbox.init-hook` | `init_hook` is fast and non-interactive (`task install:hooks`, toolchain setup); no secret exports | Move secret fetching to `pull:secrets`; flag interactive logins |
| `p1.devbox.in-devbox` | `scripts/in-devbox` exists; local pre-commit hooks call tasks through it | Add |

#### 1b. Taskfile — load `taskfile` skill

| Item | Check | Auto-fix |
|---|---|---|
| `p1.taskfile.exists` | `Taskfile.yaml` present | Create from the `taskfile` skill and `helm-tasks.md` |
| `p1.taskfile.naming` | `verb:qualifier` everywhere — no `dev:lint`, `lint-dev`, or second qualifier | Rename; update callers (CI, hooks, devbox scripts, README) in the same item |
| `p1.taskfile.lint-check-only` | `lint`/`audit` never run a rewriting `fmt` | Swap for the `--check` form |
| `p1.taskfile.standard` | `default`, `fmt`, `validate`, `lint`, `test`, `scan`, `audit`, `clean`, `install:hooks`, `scan:secrets` | Add |
| `p1.taskfile.charts` | `template:<env>`, `lint:<env>` (helm lint + kubeconform), `audit:<env>` | Add per `helm-tasks.md` |
| `p1.taskfile.parity` | `lint:versions` and the repo's `_parity` checks exist and run from `lint`/`validate` | Add |
| `p1.taskfile.local-loop` | Local cluster created idempotently by a task; `deploy`/`watch`/`stop`/`delete` per target; kind-context guard on every cluster task | Add |
| `p1.taskfile.promotion` | `promote:<env>` / `release:<env>` exist when the repo uses GitOps delivery | Add |
| `p1.taskfile.values-layering` | `_charts`/`_template` passes `values.yaml` → `defaults/values.yaml` → `<env>/values.yaml` | Fix ordering |
| `p1.taskfile.ci-integration` | CI, hooks and devbox scripts call tasks, not inline commands | Flag only — CI is Pass 5 |
| `p1.taskfile.destructive-prompt` | Destructive tasks (`delete:kind`, `reset:kind`, `destroy:*`, `trigger:production`) have `prompt:` | Add |

#### 1c. Container build — load `dockerfile` and `docker-compose` skills

Skip entirely if the repo builds no image (a chart-only platform repo). Otherwise apply each
skill's own success criteria; the items below are the ones that cross into later passes.

**Load `secrets` before touching any `secrets:` block or `*_FILE` env** — here and in Pass 2. It
owns the mount path and env convention that `p1.compose.secrets-from-files` below asserts, and
that the chart's credential blocks must agree with. Compose and Helm each own only their syntax
for it.

| Item | Check | Auto-fix |
|---|---|---|
| `p1.dockerfile.exists` | `Dockerfile` present when the repo has application source | Flag — generating one needs the `dockerfile` skill's full analysis, not a template |
| `p1.dockerfile.stages` | Four named stages: `base`, `build`, `develop`, `production` | Flag — restructuring is not mechanical |
| `p1.dockerfile.no-copy-all` | No `COPY . .` in any stage | Flag |
| `p1.dockerfile.dockerignore` | A `.dockerignore` at every build-context root — per service in a monorepo, none shared at the root | Create from `dockerfile/dockerignore.md`; split a shared root file per service |
| `p1.git.gitignore-layout` | Root `.gitignore` holds only repo-wide entries; each monorepo service has its own `.gitignore` for its language; no trailing comments (`git` skill) | Move per-language lines into the service files |
| `p1.dockerfile.volumes-declared` | Every runtime-writable path declared with `VOLUME` | Flag — the path list comes from reading the app |
| `p1.dockerfile.digest-pinned` | `production` base image pinned by digest | Flag — needs a registry lookup |
| `p1.compose.target-develop` | `docker-compose.yaml` builds `target: develop`, not the default (production) stage | Set |
| `p1.compose.hardening` | `read_only`, `tmpfs`, `cap_drop: [ALL]`, `no-new-privileges`, non-root `user:` on every service | Add |
| `p1.compose.secrets-from-files` | No literal secret in `environment:`; `*_FILE` env pointing at the same `/var/run/secrets/<block>/<key>` path the chart mounts (`secrets` skill) | Fix a flat target; flag literals — never auto-write a secret |
| `p1.uid.single-source` | The Dockerfile `USER` uid matches compose `user:` and the chart's `runAsUser`/`runAsGroup`/`fsGroup` | Align the *consumers* to the Dockerfile — it is the source of truth. Never change the Dockerfile to match a chart |

`p1.uid.single-source` is the seam Pass 3's security items depend on. Resolve it here, before
Pass 3 sets `runAsUser` in `defaults/values.yaml`, or the two passes will disagree.

---

### Pass 2 — Helm charts

Goal: every chart in `deploy/charts/` meets the standards in the `helm` skill, `helm/postgres.md`, and `helm/kafka.md`.

For each chart directory `<chart>` under `deploy/charts/`:

**Load `helm` skill and apply its completion checklist** — plus `secrets` for every credential block, since it owns the contract those blocks implement. Item IDs follow `p2.helm.<chart>.<section>.<check>`. The full checklist lives in `SKILL.md` (foundations) and `patterns.md` (patterns). Run every item in both.

Critical items to verify explicitly (these are commonly missed):

| Item | Check | Auto-fix |
|---|---|---|
| `p2.helm.<chart>.chart-yaml.name-matches-dir` | `name:` field matches directory name | Update |
| `p2.helm.<chart>.chart-yaml.appversion-not-scaffold` | `appVersion` is not `"1.16.0"` | Flag |
| `p2.helm.<chart>.values.standard-keys` | Every standard infrastructure key the `helm` skill lists is present | Add missing with empty defaults |
| `p2.helm.<chart>.values.sa-automount` | `serviceAccount.automount: false` | Set |
| `p2.helm.<chart>.helpers.selector-no-version` | `selectorLabels` does not include `app.kubernetes.io/version` | Remove |
| `p2.helm.<chart>.templates.scheduling-fields` | All 5 scheduling fields in Deployment/StatefulSet/CronJob | Add missing |
| `p2.helm.<chart>.templates.downward-api` | Downward API block (NAMESPACE, POD_NAME, POD_IP, HOST_IP, NODE_NAME, CPU/MEM) in every container | Add |
| `p2.helm.<chart>.templates.checksum` | `checksum/config` annotation on pod template | Add |
| `p2.helm.<chart>.defaults.exists` | `defaults/values.yaml` present | Create stub |
| `p2.helm.<chart>.defaults.security-context` | Security context set from `kubernetes` skill standards | Add |
| `p2.helm.<chart>.defaults.reloader` | `reloader.stakater.com/auto: "true"` in `podAnnotations` | Add |
| `p2.helm.<chart>.local-overlay` | `local/values.yaml` for skaffold (`pullPolicy: Never`, no pull secrets) | Create |
| `p2.helm.<chart>.image-helper` | Images resolve through the `image` helper; `prod/values.yaml` sets `requireDigest: true` | Add |
| `p2.helm.<chart>.tests` | `templates/tests/` has a connectivity test | Add |

**If `database` block exists in values**, load `helm/postgres.md` and apply its checklist under `p2.helm.<chart>.postgres.*`.

**If `kafka` block exists in values**, load `helm/kafka.md` and apply its checklist under `p2.helm.<chart>.kafka.*`.

After applying checklist items, run `helm template` to validate the chart renders cleanly. If it fails, mark the relevant item `failed` with the exact error.

---

### Pass 3 — Kubernetes Manifest Standards

Goal: every rendered workload meets the security, resource, probe, and HA standards in the `kubernetes` skill.

**Load `kubernetes` skill** and apply `reviewing-manifests.md` against the rendered output of each chart. Item IDs: `p3.k8s.<chart>.<category>.<check>`.

Render each chart first:
```bash
helm template <chart> deploy/charts/<chart> \
  -f deploy/charts/<chart>/values.yaml \
  -f deploy/charts/<chart>/defaults/values.yaml \
  -f deploy/charts/<chart>/dev/values.yaml
```

Walk the `reviewing-manifests.md` checklist in blocker-tier-first order, using the check tables
in [pass-3-checks.md](pass-3-checks.md) — security context, resources, image hygiene, probes,
high availability, labels and selectors, GitOps — for item suffixes, conditions and auto-fix rules.

After all checklist items, run kubescape:
```bash
task audit:dev
# or directly:
kubescape scan framework nsa deploy/charts/<chart> --severity-threshold high
```

For each finding from kubescape:
- Auto-fix mechanical issues (missing securityContext fields already covered above)
- For ambiguous findings, set `status: failed` with the control and its rationale, and ask. Only after the user confirms it is intentional, add the `.kubescape/exceptions.json` entry with a `reason` (`kubernetes` skill, *End-of-task audit*)

---

### Pass 4 — ArgoCD and Skaffold

Goal: ApplicationSets and local dev config meet the standards in `argo-applicationset` and `skaffold` skills.

**Load `argo-applicationset` skill** and apply its completion checklist for each file in `deploy/argo/`. Item IDs: `p4.argo.<filename>.<check>`.

| Item | Check | Auto-fix |
|---|---|---|
| `p4.argo.<f>.go-template` | `goTemplate: true` | Add |
| `p4.argo.<f>.missing-key-error` | `goTemplateOptions: [missingkey=error]`; optional keys read with `hasKey` | Set; fix templates that relied on `<no value>` |
| `p4.argo.<f>.env-revision` | Each env element carries `revision`; dev `main`, prod a full SHA; `targetRevision: "{{ .revision }}"` | Flag — the prod SHA must be chosen by a human |
| `p4.argo.<f>.namespace-metadata` | `managedNamespaceMetadata` with the PSA label set | Add standard block |
| `p4.argo.<f>.ignore-missing-values` | `ignoreMissingValueFiles: true` | Add |
| `p4.argo.<f>.values-layering` | `values.yaml → defaults/values.yaml → <env>/values.yaml`; never `local/` | Reorder |
| `p4.argo.<f>.sync-options` | `ServerSideApply`, `ApplyOutOfSyncOnly`, `SkipDryRunOnMissingResource` in `syncOptions`; no `Wait=true` | Fix |
| `p4.argo.<f>.no-tracking-label` | No hand-set `argocd.argoproj.io/instance` label, no `refresh` annotation, no sync-wave on generated Applications | Remove |
| `p4.argo.<f>.prune-explicit` | `prune` explicitly set or intentionally default | Leave default; note it |

**Load `skaffold` skill** and apply its checklist. Item IDs: `p4.skaffold.<check>`.

| Item | Check | Auto-fix |
|---|---|---|
| `p4.skaffold.exists` | `skaffold.yaml` present (per service + root `requires:` in a monorepo) | Create from the `skaffold` skill |
| `p4.skaffold.push-false` | `build.local.push: false`, `target: develop` | Set |
| `p4.skaffold.kube-context` | `deploy.kubeContext: kind-<cluster>` matching the Taskfile's cluster | Set |
| `p4.skaffold.helm-deployer` | `deploy.helm` (a real release), not `manifests.helm` + kubectl | Convert |
| `p4.skaffold.values-layering` | `values.yaml → defaults/ → local/values.yaml` | Fix |

---

### Pass 5 — CI/CD

Goal: every required file and folder for CI and GitOps delivery is present and follows the `github-actions` skill.

**Load `github-actions` skill.** Item IDs: `p5.ci.<check>`.

#### Required directory structure

| Item | Check | Auto-fix |
|---|---|---|
| `p5.ci.dirs.github-workflows` | `.github/workflows/` directory exists | Create |
| `p5.ci.dirs.deploy-argo` | `deploy/argo/` directory exists | Create |
| `p5.ci.dirs.deploy-charts` | `deploy/charts/` directory exists | Create |
| `p5.ci.dirs.argo-output` | `.argo/` render target is gitignored, not committed | Add `.argo/` to `.gitignore`; no `.gitkeep` (the Taskfile creates it) |
| `p5.ci.dirs.kubescape` | `.kubescape/` directory exists | Create |

#### CI workflow files

| Item | Check | Auto-fix |
|---|---|---|
| `p5.ci.workflow.audit-exists` | `audit.yaml` (PR checks) present | Create from the `github-actions` skill |
| `p5.ci.workflow.devbox-update` | Weekly `devbox update` PR workflow present | Create from the `devbox` skill |
| `p5.ci.workflow.calls-tasks` | Every `run:` step delegates to `task X`, no inline helm/kubectl | Flag inline commands for extraction to Taskfile |
| `p5.ci.setup-tools-action` | `.github/actions/setup-tools/action.yaml` exists and each job installs only the tools it needs | Create from the `github-actions` skill template |
| `p5.ci.no-devbox-in-ci` | No `devbox-install-action` and no `devbox run` in any workflow — CI installs tools via pinned setup actions | Replace with a `setup-tools` step |
| `p5.ci.version-parity` | Every version in `setup-tools` carries `# devbox.lock: <pkg>` and equals the lock; `task lint:versions` passes | Set CI to the lock's version — the lock is the source of truth |
| `p5.ci.workflow.concurrency` | `concurrency` on every workflow: cancel for checks, never for publishing/promotion | Add |
| `p5.ci.workflow.timeouts` | Every job sets `timeout-minutes` | Add |
| `p5.ci.workflow.actionlint` | `task lint:workflows` runs actionlint | Add |
| `p5.ci.workflow.minimal-permissions` | `permissions: contents: read` at workflow level | Add |
| `p5.ci.workflow.sha-pinned-actions` | **Every** `uses:` is pinned to a full 40-char commit SHA with the version in a trailing comment — the `github-actions` skill owns this rule; a mutable `@v4`/`@main` tag is a finding, not an acceptable state | Resolve with `gh api repos/<o>/<r>/commits/<tag> --jq .sha`, or `pinact run` for the whole tree. Flag if the SHA can't be resolved offline |
| `p5.ci.workflow.persist-credentials-false` | `actions/checkout` has `persist-credentials: false` when downstream steps don't push | Add |
| `p5.ci.workflow.audit-step` | CI runs `task audit` (or `audit:dev`) | Add step |
| `p5.ci.workflow.matrix-envs` | For multi-env repos, `strategy.matrix.env` produces per-env audit runs | Add matrix |

#### Delivery — load `github-actions/delivery.md`

| Item | Check | Auto-fix |
|---|---|---|
| `p5.ci.delivery.default` | `default.yaml` builds on push to `main`: skip if the tag exists, `scan:image` before push, multi-arch `publish:image`, digest resolved | Flag — registry and auth are repo-specific |
| `p5.ci.delivery.oidc` | Registry and cloud access via OIDC, no long-lived credentials | Flag |
| `p5.ci.delivery.promote-dev` | dev promotion is a task (`promote:dev`) run by CI, or the moving-`:main` scheme | Flag — scheme is the user's choice |
| `p5.ci.delivery.production` | `production.yaml` (`workflow_dispatch`, revision input, ancestor check) runs `promote:prod` + `release:prod`; gated by the `prod` environment | Flag |
| `p5.ci.delivery.no-cluster-access` | No workflow runs `kubectl`/`helm upgrade` against a real cluster | Flag |

#### ArgoCD folder setup

These items complement Pass 4 and ensure the folder structure ArgoCD expects actually exists:

| Item | Check | Auto-fix |
|---|---|---|
| `p5.ci.argo.applicationset-file` | `deploy/argo/applicationset.yaml` present | Create stub from `argo-applicationset` skill template |
| `p5.ci.argo.singletons-file` | `deploy/argo/singletons.yaml` present (if any singleton services) | Create stub if applicable |
| `p5.ci.argo.gitignore-argo-output` | `.argo/` **is** in `.gitignore` — it's a build artifact; ArgoCD renders `deploy/charts/<app>` itself via the ApplicationSet | Add to `.gitignore` if absent |

---

### Pass 6 — Tidy

Goal: mechanical style consistency, per the `tidy` skill.

**Load `tidy` skill.** For each file type in scope, run the full `tidy` checklist. Item IDs: `p6.tidy.<filetype>.<target>.<check>`.

Key areas:
- Helm template separators, empty variables, indentation
- YAML quoting consistency
- No `<no value>` strings in rendered output (run `helm template` to check)
- Trailing whitespace

Auto-fix style issues. If a finding is ambiguous (e.g., inconsistent quoting where both forms appear intentional), flag it.

---

### Pass 7 — Prune

Goal: remove dead code and AI context bloat, per the `prune` skill.

**Load `prune` skill.** Run the full `prune` checklist. Item IDs: `p7.prune.<category>.<target>`.

This pass owns **commented-out code** (`tidy` leaves it to `prune`): every block of disabled code
in source, templates, workflows and Taskfiles is a `flagged` item proposing deletion — git keeps
the history. The one exception is listed below: the recommended shapes `helm` requires in
`values.yaml`.

**Do not auto-delete anything.** Set `status: flagged` for every finding, with the file path, line number, and rationale. Deletion requires explicit confirmation from the user.

### Out of scope for this pass — do not flag

Earlier passes deliberately create things `prune`'s generic heuristics would call bloat. Flagging them makes this pass fight Pass 2 on every run. Skip:

- **The standard infrastructure keys** in `values.yaml` (`nodeSelector: {}`, `tolerations: []`, `extraObjects: []`, …). The `helm` skill mandates all of them, even empty, so overlays can set them without the chart "supporting" them. They are interface, not dead config.
- **Commented-out recommended shapes** in `values.yaml` (the `resources:` / `autoscaling:` / `metrics:` blocks). The `helm` skill requires these as inline documentation of every knob.
- **Placeholder-looking values in the base `values.yaml`** (`example.com`, empty strings). The base layer is scaffold defaults by design; real values live in `defaults/` and `<env>/`. Only flag a placeholder that appears in `defaults/` or an env overlay, where it *is* a bug.
- **`docker-compose.yaml`, `skaffold.yaml`, `.envrc`** being unreferenced by CI. They're local inner-loop tooling; nothing in CI is supposed to call them.

Everything else in the `prune` checklist applies normally: genuinely unreferenced values, unused `_helpers.tpl` partials, dead template files, orphaned scripts, stale dependencies.

Exception: stub files created in Pass 2 that are now empty (e.g., a `NOTES.txt` that is still the placeholder) should be filled in, not deleted.

---

### Pass 8 — Documentation

Goal: README, architecture docs, and chart-level documentation are present and accurate, per the `document` skill.

**Load `document` skill.** Follow its Analyze → Confirm → Generate process. Item IDs: `p8.docs.<check>`.

| Item | Check | Auto-fix |
|---|---|---|
| `p8.docs.readme` | `README.md` present with local dev section | Create or update |
| `p8.docs.architecture` | `docs/ARCHITECTURE.md` present with Mermaid component diagram | Create stub |
| `p8.docs.taskfile-listed` | README documents `task --list` as the entry point | Add |
| `p8.docs.local-dev-loop` | README explains `direnv allow`, then `task watch:kind` / `task watch:compose` | Add |
| `p8.docs.chart-descriptions` | Each `Chart.yaml` has a non-empty `description:` | Flag — needs human input |

**Hard rules from `document` skill** (that skill is authoritative — these are a reminder, not a restatement):
- Mermaid first; SVG only when a diagram genuinely can't be expressed in Mermaid. Never PNG/JPG/drawio.
- Document current code, not aspirations
- No placeholder "TBD" sections — omit rather than stub
- Update, don't overwrite — preserve accurate existing sections

---

## Convergence

**Converged** = after a full cycle (Passes 1–8), no item is `pending` or `failed`, and Pass 8
ran last so the docs describe the final state. `flagged` items are listed for the user's
decision but don't block.

Report format:
```
Converged (5 flagged for your decision).
  Pass 1 (Foundation):       12 completed,  2 skipped
  Pass 2 (Helm):             31 completed,  4 skipped
  Pass 3 (K8s standards):    14 completed,  2 skipped
  Pass 4 (Argo/Skaffold):    11 completed,  1 skipped
  Pass 5 (CI):                9 completed,  2 skipped
  Pass 6 (Tidy):              8 completed
  Pass 7 (Prune):             0 completed,  5 flagged (awaiting confirmation)
  Pass 8 (Docs):              4 completed

  Flagged (prune proposals):
    p7.prune.helm.api.values       — 3 keys unreferenced by any template
    p7.prune.files.scripts         — scripts/old-deploy.sh called by nothing
```

---

## Reasoning breadcrumbs

The `action` field is the human-readable record. Write it for someone who wasn't in this session:
what changed, which convention it follows, and — for `skipped`/`failed` — why, and the exact manual
action needed. Examples for each status are in [breadcrumbs.md](breadcrumbs.md).

---

## Re-run behaviour

1. Load state, verify `repo` matches the `origin` remote.
2. Skip all `completed` and `skipped` items.
3. Re-check `pending` and `failed` — if a human fixed a `failed` item, it will now pass.
4. New files discovered since last run (new chart, new ApplicationSet) produce new item IDs processed as `pending`.
5. Items never go backward in state. To force re-checking a completed item, delete its entry from the state file.

---

## Checklist

- [ ] State file created before any item is processed; `repo` set
- [ ] `lastRun` updated at the **start** of the run, not the end
- [ ] State written after **each item** individually — no batching
- [ ] Every `skipped` item has a human-readable reason
- [ ] Every `failed` item specifies the exact manual action needed
- [ ] Passes run in order 1 → 8; a pass is complete only when all its items are resolved
- [ ] `tidy`, `prune`, and `document` are invoked as passes, not inlined
- [ ] `helm template` is run to validate after Pass 2 items that modify templates
- [ ] Convergence declared only when nothing is `pending` or `failed`
- [ ] `failed` and `flagged` items are always reported in the summary
