# .dockerignore

## Contents

- [Placement](#placement)
- [How patterns match](#how-patterns-match)
- [Template](#template)

Every Dockerfile gets a `.dockerignore`. Since stages use explicit `COPY` commands (never
`COPY . .`), it serves two purposes:

1. **Speed** — large generated directories never cross into the build context.
2. **Security** — secrets can't enter the context even by accident.

## Placement

The file lives at the **root of the build context**, and the build context is the service's own
directory:

| Layout | Context | `.dockerignore` |
|---|---|---|
| Single service | `.` | `/.dockerignore` |
| Monorepo | `services/<svc>/` | `services/<svc>/.dockerignore` — one per service |
| A service that must copy shared code from the repo root | `.` | `services/<svc>/Dockerfile.dockerignore` next to its Dockerfile (BuildKit reads `<Dockerfile>.dockerignore` first) — never one root file for all services |

Keep the context at the service directory whenever possible: the context is then small by
construction, and the service's ignore file only names that service's language.

## How patterns match

Unlike `.gitignore`, patterns match **from the context root only**. `.env` excludes `./.env`,
not `./config/.env` — prefix `**/` for any depth. There are no trailing comments either: a `#`
after a pattern becomes part of it.

## Template

A menu, not a file to paste — keep only the sections that apply to this service:

```dockerignore
# Build context: this directory. Patterns match from the context root only; **/ makes them
# match at any depth (.gitignore does that implicitly, .dockerignore does not).

# VCS and ignore files, at any depth
.git
**/.gitignore
.dockerignore
Dockerfile

# Editor / OS
**/.DS_Store
.idea
.vscode
**/*.swp

# Local secrets — never in the context
secrets
**/.env
**/.env.*
**/*.pem
**/*.key
!.env.example

# Generated — the build stage reinstalls and recompiles
# Go
bin
# Node / TypeScript
node_modules
dist
coverage
# Python
**/__pycache__
.venv
.pytest_cache
# Rust / JVM
target
build
.gradle

# Local dev tooling — not part of the image
# (chart is the symlink to deploy/charts/<svc> in a monorepo)
chart
skaffold.yaml
Taskfile.yaml
compose.yaml
devbox.json
devbox.lock
.devbox

# Docs
*.md
```

**Keep it lean.** Exclude what exists in the context and is large or sensitive; a Go service
has no `node_modules` to exclude, and listing it makes the real entries harder to review.

**Allowlist instead** when the service copies only a few paths and the context holds a lot
else:

```dockerignore
# Everything out, then back in only what the Dockerfile COPYs
*
!go.mod
!go.sum
!cmd
!internal
```

The cost: every new `COPY` source needs a `!` line, or the build fails with "not found".
