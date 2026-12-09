---
name: skaffold
description: 'Skaffold + kind for the local development inner loop: image sideloading to kind without a registry, the canonical skaffold.yaml with the Helm deployer and a skaffold-only local/values.yaml overlay, a pinned kube context, per-module configs aggregated with requires in monorepos, and when skaffold is and isn''t the right tool. Use when adding or editing skaffold.yaml, setting up a local kind cluster, getting images into kind, or choosing between skaffold and docker-compose for local dev. Triggers on skaffold, kind, "skaffold dev", "local cluster", "inner loop".'
license: Apache-2.0
metadata:
  requires: taskfile helm
---

# Skaffold (local dev with kind)

## Load first

- `taskfile` — the local-loop tasks that drive skaffold (`deploy:kind`, `watch:kind`,
  `stop:kind`, `delete:kind`), the idempotent cluster creation and the kind-context guard
- `helm` — chart layout and values layering that `valuesFiles` must follow

Skaffold is the inner loop against a real chart: edit → rebuild → sideload into kind → the pod
rolls. It targets the local kind cluster only. Every other environment goes through ArgoCD off
committed manifests.

## Mental model

```
developer machine
├── kind cluster  'kind-<name>'  created by a task, config in deploy/local/
└── docker daemon               shared with kind for sideloading
```

1. Build the `develop` image locally
2. **Sideload** it into kind — no registry push
3. Install the chart as a Helm release with `values.yaml → defaults/ → local/`
4. Watch sources, sync or rebuild, repeat

## Canonical skaffold.yaml

```yaml
# Run via `task watch:kind` / `task deploy:kind`; standalone `skaffold dev` works too.
# Keep deploy.kubeContext: skaffold must never deploy to the current kubectl context.
apiVersion: skaffold/v4beta13
kind: Config
metadata:
  name: my-service

build:
  local:
    push: false               # sideload to kind, never push
    useBuildkit: true
  artifacts:
    - image: my-service       # bare local name
      context: .
      docker:
        dockerfile: Dockerfile
        target: develop       # REQUIRED — see below
      sync:
        manual:               # file sync instead of a rebuild for source edits
          - src: "src/**/*.ts"
            dest: .

deploy:
  kubeContext: kind-my-service
  # Helm deployer, not render + kubectl: a real release, so `helm test` and `helm list` work.
  helm:
    releases:
      - name: my-service
        chartPath: deploy/charts/my-service
        namespace: my-service
        createNamespace: true
        skipTests: true       # task test:chart runs them explicitly
        valuesFiles:
          - deploy/charts/my-service/values.yaml
          - deploy/charts/my-service/defaults/values.yaml
          - deploy/charts/my-service/local/values.yaml
        setValueTemplates:
          image.repository: "{{.IMAGE_REPO_my_service}}"
          image.tag: "{{.IMAGE_TAG_my_service}}"

portForward:
  - resourceType: service
    resourceName: my-service
    namespace: my-service
    port: 8080
    localPort: 8080
```

Run it with `--port-forward=user` so only these forwards open, not one per container port.

## The `local/` overlay

`<chart>/local/values.yaml` is the **skaffold-only** environment. ArgoCD never lists it, and
`dev/values.yaml` stays exactly what the dev cluster gets. It holds what only a laptop needs:

```yaml
image:
  pullPolicy: Never           # the sideloaded image or nothing — never a registry pull
imagePullSecrets: []          # no registry credentials on kind
resources: {}                 # or small requests that fit a laptop
replicaCount: 1
```

Credentials on kind use the chart-internal or a locally generated Secret (`secrets` skill);
anything that needs the platform (ExternalSecret, Vault) stays off here.

## Build the develop stage

`target: develop` is not optional. Without it Docker builds the **last** stage, which the
`dockerfile` skill defines as `production`: distroless, no shell, no reload daemon. Skaffold
sideloads it and the pod runs, so the failure is quiet — edits never appear, and file sync has
nothing to sync into.

| Symptom | Cause |
|---|---|
| Edits don't appear without a full rebuild | `target: develop` missing — you're running `production` |
| `exec: "sh": executable file not found` on `skaffold debug` | Same — distroless has no shell |
| `ErrImageNeverPull` | The image wasn't sideloaded: wrong context, or the artifact name doesn't match `image.repository` |

## Context safety

Two independent guards, because a mistake here deploys to a platform cluster:

1. `deploy.kubeContext: kind-<cluster>` in every config.
2. The tasks pass `--kube-context` and refuse any context that isn't the local kind cluster with
   a localhost API server (`taskfile`, *Local inner loop*).

## Monorepos

One config per module next to its source (`services/<svc>/skaffold.yaml`, paths relative to it;
a `chart` symlink to `deploy/charts/<svc>` keeps them short), aggregated at the root:

```yaml
apiVersion: skaffold/v4beta13
kind: Config
metadata:
  name: my-platform
requires:
  - path: services/order-service
  - path: services/payment-service
```

Each module keeps its `metadata.name`, so `skaffold dev -m payment-service` (or
`task watch:payment`) selects one. Shared local infrastructure (an operator, a database, a mesh)
is **not** a skaffold module: it is a local umbrella chart under `deploy/local/charts/`,
installed once by a task before the workloads.

## Usage

Through tasks (`taskfile`); the raw commands they wrap:

```bash
skaffold dev --kube-context kind-<c> --port-forward=user        # watch:kind
skaffold run --kube-context kind-<c> --status-check=true        # deploy:kind
skaffold run --kube-context kind-<c> --port-forward=user --tail # run:kind
skaffold delete --kube-context kind-<c>                         # stop:kind
skaffold render                                                 # what it would apply
```

## Behaviour notes

- **Layering must match `task template:<env>`** apart from the env layer (`local/` here,
  `<env>/` in ArgoCD). If `task template:dev` works and `skaffold dev` doesn't, diff the
  `valuesFiles`.
- **Profiles are for local variations** (a variant overlay, a debug build), never for targeting
  another cluster:

  ```yaml
  profiles:
    - name: <variant>
      patches:
        - op: add
          path: /deploy/helm/releases/0/valuesFiles/-
          value: deploy/charts/my-service/local/<variant>.yaml
  ```

## When skaffold isn't the right tool

| Goal | Use instead |
|---|---|
| Render manifests for review or a PR check | `task template:<env>` |
| Run one service and a database, no chart | `docker-compose` (`run:compose`, `watch:compose`) |
| Test against the real dev cluster | Merge to `main`; ArgoCD syncs dev |
| Unit tests | `task test:unit` |

## Companion skills — offer after completing

| Skill | Offer when |
|-------|-----------|
| `helm` | No chart, or the chart has no `local/values.yaml` |
| `taskfile` | No `deploy:kind` / `watch:kind` tasks, or no kind-context guard |
| `document` | README doesn't describe the local loop |

Ask as a single grouped question — not mid-task, not separately for each.
