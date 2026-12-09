---
name: devbox
description: 'Reproducible developer environments via Nix packages: devbox.json with @latest packages and devbox.lock as the source of truth, .envrc with direnv, a minimal init_hook that installs git hooks, the in-devbox wrapper for hooks fired outside the shell, scripts that delegate to Taskfile tasks, and the weekly lock-update workflow. CI does not run devbox but must install exactly what devbox.lock resolved. Use when adding or editing devbox.json, devbox.lock or .envrc, adding or bumping a tool, setting up direnv or pre-commit, or onboarding a developer shell. Triggers on devbox, direnv, .envrc, "dev environment", "pin a tool".'
license: Apache-2.0
---

# Devbox

Devbox installs the project's CLI tools from Nix so every developer gets the same environment —
not global installs, not brew. **`devbox.lock` is the source of truth for every tool version**:
the laptop runs what it resolved, and CI's `setup-tools` action installs exactly those versions
(see *CI does not use devbox — but must match it*).

## .envrc — the project entry point

```bash
eval "$(devbox generate direnv --print-envrc)"
```

Commit it. Each developer runs `direnv allow` once; `cd`-ing in activates the environment, out
deactivates it. This form needs no separate direnv plugin and shows what it does.

## devbox.json — `@latest`, the lock decides

```json
{
  "$schema": "https://raw.githubusercontent.com/jetify-com/devbox/main/.schema/devbox.schema.json",
  "packages": [
    "go-task@latest",
    "jq@latest",
    "yq-go@latest",
    "pre-commit@latest",
    "gitleaks@latest"
  ],
  "shell": {
    "init_hook": ["task install:hooks"],
    "scripts": {
      "lint": ["task lint"],
      "test": ["task test"],
      "audit": ["task audit"]
    }
  }
}
```

- **Every package is `@latest`; `devbox.lock` pins the exact version** (and Nix store path).
  The constraint in `devbox.json` decides nothing — there is one place a version lives, and it
  is the lock. Commit both files.
- **Bumping is `devbox update`** (everything) or `devbox update <pkg>` (one tool), and the
  resulting lock diff is the reviewable change. A weekly workflow opens that PR (below).
- **A version that must be held back** gets an explicit constraint with a comment saying why
  (`"kubectl@1.33" // cluster is 1.33; skew policy`). That is the exception, not the default.

## Common packages by domain

| Domain | Packages |
|---|---|
| Always | `go-task`, `jq`, `yq-go`, `pre-commit`, `gitleaks` |
| Kubernetes | `kubernetes-helm`, `kubectl`, `kind`, `skaffold`, `kubeconform`, `kubescape` |
| Containers | `hadolint`, `trivy` |
| CI | `actionlint` |
| Load / e2e | `k6` |
| Terraform | `terraform`, `tflint`, `trivy`, `terraform-docs` |
| Languages | `go`, `rustup` (+ `rust-toolchain.toml`), `nodejs`, `python3` + `uv`, `temurin-bin-21` |
| Cloud / secrets | `awscli2`, `google-cloud-sdk`, `vault` |

Use the nixpkgs names: `kubernetes-helm` (not `helm`), `yq-go` (not `yq`, which is the Python
wrapper). Don't add packages the project doesn't use — each is a download and a PATH entry.
A language whose toolchain is pinned by its own file (`rust-toolchain.toml`, `.python-version`)
gets the version manager from devbox and the version from that file.

## Scripts delegate to tasks — all of them

`devbox run <name>` is an alias for `task <name>`, nothing more. Local-cluster lifecycle included:
it is an idempotent task (`deploy:kind`, `cluster:up`, see `taskfile`), so there is no logic left
that only devbox can hold.

```json
"scripts": {
  "lint": ["task lint"],
  "deploy:kind": ["task deploy:kind"],
  "reset:kind": ["task reset:kind"]
}
```

## init_hook — fast, idempotent, offline-safe

The hook runs on every shell entry, every direnv reload **and every `devbox run`** — including
the git hooks below and any agent driving the repo. Keep it to setup that is quick, needs no
network when already done, and never prompts:

```json
"init_hook": [
  "rustup show active-toolchain > /dev/null 2>&1 || rustup toolchain install",
  "task install:hooks"
]
```

`task install:hooks` is idempotent through its `status:` (the hook file already mentions
pre-commit), so re-entry costs nothing.

### Optional: SSO and dev secrets on entry

Only when the team wants it, and guarded so it never blocks a non-interactive run:

```json
"init_hook": [
  "if [ -t 1 ]; then aws sts get-caller-identity --profile \"$AWS_PROFILE\" >/dev/null 2>&1 || aws sso login --profile \"$AWS_PROFILE\"; fi"
]
```

Dev secrets are **files**, not exported env vars: `task pull:secrets` writes
`./secrets/<block>/<key>` from the same Vault paths the cluster reads, and local runs depend on
it (`secrets` skill). Exporting secrets into every shell puts them in every child process's
environment and in no way matches how the workload reads them.

## Git hooks: `scripts/in-devbox`

Hooks fired from an editor or GUI start outside the devbox shell, where a global `task` may exist
but the pinned tools do not. Route every local hook through a wrapper:

```sh
#!/bin/sh
# Run a command with the devbox toolchain on PATH.
set -eu
if [ -n "${DEVBOX_PROJECT_ROOT:-}" ]; then exec "$@"; fi
command -v devbox >/dev/null 2>&1 || { echo "in-devbox: devbox not found on PATH" >&2; exit 1; }
exec devbox run -- "$@"
```

```yaml
# .pre-commit-config.yaml — project checks are local hooks that call tasks,
# so a hook and its CI job run the same command.
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-merge-conflict
      - id: check-added-large-files
      - id: check-yaml
        args: [--allow-multiple-documents]
        exclude: ^deploy/charts/[^/]+/templates/   # Go templates, not YAML
  - repo: local
    hooks:
      - id: scan-secrets
        name: gitleaks (task scan:secrets)
        entry: scripts/in-devbox task scan:secrets
        language: system
        pass_filenames: false
        always_run: true
      - id: lint-charts
        name: helm lint + kubeconform (task lint:dev lint:prod)
        entry: scripts/in-devbox task lint:dev lint:prod
        language: system
        pass_filenames: false
        files: ^deploy/
```

Scope each local hook with `files:` to what it checks, so a docs commit doesn't run clippy. A
hook is skippable with `--no-verify`; the same task as a required CI check is not.

## CI does not use devbox — but must match it

Devbox owns the developer's machine. On a runner it costs a large Nix closure per job and an
opaque failure mode, so CI installs tools through pinned setup actions in a `setup-tools`
composite action (`github-actions` skill). What CI must keep is the version: **each CI pin equals
the version `devbox.lock` resolved**, annotated `# devbox.lock: <pkg>` and enforced by
`task lint:versions`. A `devbox update` that moves a tool therefore fails lint until
`setup-tools` moves with it, in the same PR.

The one workflow that runs devbox re-resolves the lock weekly (Dependabot has no devbox
ecosystem):

```yaml
name: devbox update
on:
  schedule: [{ cron: "0 6 * * 1" }]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  update:
    runs-on: ubuntu-latest
    permissions: { contents: write, pull-requests: write }
    steps:
      - uses: actions/checkout@<sha> # vX
        with: { persist-credentials: false }
      - uses: jetify-com/devbox-install-action@<sha> # vX
        with: { enable-cache: "true" }
      - run: devbox update
      - uses: peter-evans/create-pull-request@<sha> # vX
        with:
          branch: chore/devbox-update
          commit-message: "chore(deps): update devbox.lock"
          title: "chore(deps): update devbox.lock"
          add-paths: devbox.lock
```

That PR fails `lint:versions` whenever a tool moved, by design: whoever merges it bumps
`setup-tools` in the same branch. PRs opened with `GITHUB_TOKEN` don't trigger CI — close and
reopen, or open it with an App token.

## Common usage

```bash
devbox shell                  # enter the shell (direnv does this on cd)
devbox run task lint          # one command without entering the shell
devbox update [pkg]           # re-resolve devbox.lock
devbox add <pkg>@latest       # add a tool and lock it
devbox info <pkg>             # resolved version
devbox doctor                 # missing Nix, broken PATH, direnv not hooked
```

## Gotchas

- **Not a container.** Devbox uses the host kernel and libc; macOS vs Linux differences remain.
- **Language dependencies** (npm, go modules, crates) belong to the language's lockfile.
- Some toolchains inherit a stale `LIBRARY_PATH` from Nix; unset it in the hook when the path
  doesn't exist (`[ -d "$LIBRARY_PATH" ] || unset LIBRARY_PATH`).

## When devbox isn't right

| Need | Use instead |
|---|---|
| Strict OS/glibc isolation | Dev container (match it to `devbox.lock` with the same parity check) |
| Long-running services (postgres, kafka) | The local kind cluster or compose |
| Project dependency pinning | Language lockfiles |

## Companion skills — offer after completing

| Skill | Offer when |
|-------|-----------|
| `taskfile` | No `Taskfile.yaml`, or no `install:hooks` / `scan:secrets` tasks for the hook to call |
| `github-actions` | No `setup-tools` action, no `lint:versions`, or no lock-update workflow |
| `document` | README doesn't say `direnv allow` / `devbox shell` is the first step |

Ask as a single grouped question — not mid-task, not separately for each.
