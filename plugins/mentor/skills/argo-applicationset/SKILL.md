---
name: argo-applicationset
description: 'Author ArgoCD ApplicationSets for service repos: Go template syntax, matrix generators (apps × envs, apps × variants), per-env revision pins (dev tracks main, prod pinned to a commit), cluster selection, digest pinning via templatePatch, values file layering, managedNamespaceMetadata labels, singleton vs variant split, and the app-of-apps connection. Use when adding or editing an ApplicationSet or app-of-apps manifest, adding an environment or variant to a GitOps repo, or debugging generator output. Triggers on ApplicationSet, "matrix generator", goTemplate, "app of apps", "add an environment".'
license: Apache-2.0
metadata:
  requires: helm kubernetes
---

# ArgoCD ApplicationSet

## Load first

- `helm` — values file layering (`values.yaml` → `defaults/` → `<env>/`) that the ApplicationSet must mirror exactly
- `kubernetes` — resource standards, namespace labels, sync policy conventions

## What this skill covers

Authoring the ApplicationSet(s) that live in `deploy/argo/` and are synced by a parent app-of-apps in the platform repo. This skill does **not** cover the platform app-of-apps itself — that is a platform concern.

## How deploy/argo/ connects to ArgoCD

```
platform repo
└── argocd/sync/
    └── <project>-app.yaml        ← ApplicationSet (app-of-apps)
          source.path: deploy/argo
          source.repoURL: <service-repo>
          source.targetRevision: <branch>
```

ArgoCD syncs `deploy/argo/` and discovers every ApplicationSet file there. Each file becomes an ApplicationSet resource in the `argocd` namespace, which then generates Application CRs pointing at `deploy/charts/<app>`.

**Result**: adding a new chart to `deploy/charts/` + a list entry in the ApplicationSet is all that's needed to deploy a new service.

## File layout

```
deploy/argo/
├── applicationset.yaml     # services that vary by environment or a second axis
└── singletons.yaml         # services that deploy once with no variant axis
```

Split when a meaningful subset of services has no variant axis (e.g., a management console, a one-off job). A single `applicationset.yaml` is fine when everything varies the same way.

## Go templates — always

```yaml
spec:
  goTemplate: true
  goTemplateOptions:
    - missingkey=error     # a typo'd or missing key fails generation instead of rendering "<no value>"
```

`missingkey=default` does **not** render an empty string: Go prints `<no value>`, so a missing
key quietly becomes part of an Application name or a value file path. With `error`, keys that
only some elements carry (`digests`, `variant`) are read with `hasKey`:
`{{- if hasKey . "digests" }}`.

For Helm chart templating (conditionals, helpers, `toYaml`) see the `helm` skill.

## Generator patterns

### Pattern A — apps × envs

One Application per service per environment. **The env element carries what differs per
environment** — its revision, and where it deploys:

```yaml
generators:
  - matrix:
      generators:
        - list:
            elements:
              - app: api
                namespace: backend
              - app: worker
                namespace: backend
        - list:
            elements:
              - env: dev
                cluster: dev
                revision: main                                       # dev tracks main
              - env: prod
                cluster: prod
                revision: 8b7466b6af927a2944fe2cf71295e556d5c76bf6   # prod is pinned
```

Template name: `{{ .app }}-{{ .env }}`, values: `{{ .env }}/values.yaml`,
`targetRevision: "{{ .revision }}"`.

**Selecting the cluster.** Two shapes, pick by how ArgoCD is deployed:

| ArgoCD topology | Generator | Destination |
|---|---|---|
| One ArgoCD manages every cluster | `cluster: <name>` in the env element | `destination.name: "{{ .cluster }}"` |
| One ArgoCD per cluster | add a `clusters` generator matching the local cluster's `environment` label to `{{ .env }}` | `destination.server: https://kubernetes.default.svc` |

```yaml
# One ArgoCD per cluster: only the env matching this cluster's label generates anything.
generators:
  - matrix:
      generators:
        - matrix:
            generators:
              - list: { elements: [ { app: api, namespace: backend } ] }
              - list:
                  elements:
                    - { env: dev, revision: main }
                    - { env: prod, revision: <40-char sha> }
        - clusters:
            selector:
              matchLabels:
                environment: "{{ .env }}"
```

### Pattern B — apps × second axis (variant)

One Application per service per variant — used when a service is deployed once per region, tenant, shard, or any other repeating dimension. The variant is just a key in the list element:

```yaml
generators:
  - matrix:
      generators:
        - list:
            elements:
              - app: data-processor
              - app: api-gateway
        - list:
            elements:
              - variant: us-east
              - variant: eu-west
              - variant: ap-south
```

Template name: `{{ .variant }}-{{ .app }}`  
Values: `dev/{{ .variant }}.yaml` (variant-specific overrides within the environment)

The variant key name is yours to choose (`region`, `tenant`, `shard`, `chain`, etc.) — name it after what it actually represents in your domain.

### Pattern C — singletons (no variant axis)

Single list generator, no matrix:

```yaml
generators:
  - list:
      elements:
        - app: management-console
          namespace: platform
        - app: metrics-exporter
          namespace: monitoring
```

Template name: `{{ .app }}`

### Variant and singleton services

All elements of one ApplicationSet share one `template`, so a singleton (no `env`, no `variant`)
can't sit in a generator whose template names `{{ .env }}` — with `missingkey=error` generation
fails, with `default` it silently produces `<no value>`. Put singletons in their own
`singletons.yaml`.

## Canonical ApplicationSet template

```yaml
# <project> services × environments. Synced from deploy/argo/ by the platform app-of-apps.
#   dev   chart and values from main
#   prod  chart, values and image digest from one pinned commit — moved by the production
#         workflow (github-actions/delivery.md), or by hand to roll back.
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: <project>-apps
  namespace: argocd
  annotations:
    description: "One-line description of what this ApplicationSet manages"
  labels:
    owner: <team>
spec:
  goTemplate: true
  goTemplateOptions:
    - missingkey=error

  generators:
    - matrix:
        generators:
          - list:
              elements:
                - app: my-service
                  namespace: backend
          - list:
              elements:
                - env: dev
                  cluster: dev
                  revision: main
                - env: prod
                  cluster: prod
                  revision: <full 40-char sha>      # written by release:prod

  template:
    metadata:
      name: "{{ .app }}-{{ .env }}"
      labels:
        owner: <team>
        app.kubernetes.io/part-of: <project>
        env: "{{ .env }}"
    spec:
      project: default
      source:
        repoURL: https://github.com/<org>/<repo>
        targetRevision: "{{ .revision }}"
        path: "deploy/charts/{{ .app }}"
        helm:
          releaseName: "{{ .app }}"         # see Naming — depends on cluster topology
          valueFiles:
            - values.yaml
            - defaults/values.yaml
            - "{{ .env }}/values.yaml"
          ignoreMissingValueFiles: true
      destination:
        name: "{{ .cluster }}"
        namespace: "{{ .namespace }}"
      syncPolicy:
        automated: {}                       # prune and selfHeal stay false
        managedNamespaceMetadata:
          labels:
            owner: <team>
            pod-security.kubernetes.io/enforce: restricted
            pod-security.kubernetes.io/enforce-version: latest
            pod-security.kubernetes.io/audit: restricted
            pod-security.kubernetes.io/warn: restricted
            pod-security.kubernetes.io/warn-version: latest
        syncOptions:
          - Validate=true
          - CreateNamespace=true
          - ApplyOutOfSyncOnly=true
          - ServerSideApply=true
          - SkipDryRunOnMissingResource=true   # CRs whose CRD the same sync installs
```

Don't set `argocd.argoproj.io/instance` by hand on the ApplicationSet or the generated
Applications: it is ArgoCD's default resource-tracking label, and a hand-set value makes the
parent app-of-apps claim (or disown) resources it doesn't own. Group in the UI with your own
label (`app.kubernetes.io/part-of`). Likewise leave `argocd.argoproj.io/refresh` out of git —
ArgoCD removes it after acting on it, which reads as perpetual drift on the parent.

### Pinning prod images by digest

When prod images are pinned in the ApplicationSet rather than in `prod/values.yaml` (several
services promoted together), carry them on the prod element and patch them in as Helm
parameters, which override value files:

```yaml
                - env: prod
                  cluster: prod
                  revision: <40-char sha>
                  digests:
                    order-service: sha256:…
                    payment-service: sha256:…
  templatePatch: |
    {{- if hasKey . "digests" }}
    spec:
      source:
        helm:
          parameters:
            - name: image.digest
              value: {{ index .digests .app | quote }}
    {{- end }}
```

With `image.requireDigest: true` in `prod/values.yaml` (`helm` skill), a service whose digest is
empty fails to render instead of running a floating tag.

## targetRevision

| Strategy | When |
|---|---|
| **Per-env `revision` in the env element** (default) | dev `main`, prod a full commit SHA moved by `release:prod`. A full SHA can never resolve to a branch or tag |
| `HEAD` / `main` for every env | Only when every environment really should follow `main` unreviewed |
| Cluster label (`{{ index .metadata.labels "targetRevision" }}`) | Platform repos where clusters, not apps, choose the revision |

A separate `deploy` branch holding CI-written values is the older shape; the pinned-revision
model replaces it — the history of what ran in prod is the history of one field.

## Values file wiring

The `valueFiles` list must match exactly what `helm template` and `task template:<env>` use. The canonical layer ordering and its rationale live in the `helm` skill.

```yaml
valueFiles:
  - values.yaml
  - defaults/values.yaml
  - "{{ .env }}/values.yaml"
ignoreMissingValueFiles: true     # always — not every chart has an override for every env
```

When a second axis adds per-variant overrides:

```yaml
valueFiles:
  - values.yaml
  - defaults/values.yaml
  - "{{ .env }}/values.yaml"
  - "{{ .env }}/{{ .variant }}.yaml"
ignoreMissingValueFiles: true
```

## Naming conventions

| Pattern | Template name | releaseName |
|---|---|---|
| service only | `{{ .app }}` | `{{ .app }}` |
| service + env | `{{ .app }}-{{ .env }}` | `{{ .app }}` when each env is its own cluster; `{{ .app }}-{{ .env }}` when envs share one |
| variant + service | `{{ .variant }}-{{ .app }}` | `{{ .app }}-{{ .variant }}` |
| variant + service + env | `{{ .variant }}-{{ .app }}-{{ .env }}` | `{{ .app }}-{{ .variant }}-{{ .env }}` |

Application names must be unique within the ArgoCD instance — include enough dimensions to guarantee it. `releaseName` becomes the Service name other services call and the prefix of every resource, so with one env per cluster keep it the bare app name; with several envs in one cluster it must carry the env. It must be stable: changing it recreates all Helm-managed resources.

## Ordering between Applications

`argocd.argoproj.io/sync-wave` orders **resources within one sync**. Applications generated by an
ApplicationSet are created by the ApplicationSet controller, not synced as resources of a parent,
so a wave annotation on them orders nothing. When one app must be up before another:

- Put the ordered pieces in **one chart** and use waves or hooks inside it (a migration Job as a
  `PreSync` hook is the common case).
- Make the dependent service tolerate its dependency starting later (retries, readiness) —
  usually the right answer anyway.
- For staged rollouts across Applications, the ApplicationSet's progressive sync
  (`strategy: RollingSync`) is the mechanism, not waves.

Waves inside a chart, and on the ApplicationSets the platform app-of-apps syncs, behave as
documented: negative waves for CRDs, operators and namespaces.

## managedNamespaceMetadata — standard labels

Always include on every ApplicationSet that creates namespaces (`CreateNamespace=true`). These labels control PSA enforcement, Kyverno policies, quota, backup, and monitoring:

```yaml
managedNamespaceMetadata:
  labels:
    owner: <team>
    audit.kubernetes.io/enabled: "true"
    backup.velero.io/backup: "true"
    monitoring: "true"
    # Pod Security Admission — choose one profile:
    pod-security.kubernetes.io/enforce: restricted      # default for services
    # pod-security.kubernetes.io/enforce: privileged    # for system components only
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
```

Add the platform's own namespace labels (backup, monitoring, mesh injection, policy opt-ins)
from its conventions; prefer the platform's domain over `*.kubernetes.io/`, which is reserved for
Kubernetes itself.

`privileged` PSA only for system-level DaemonSets (CNI, CSI, monitoring agents). Everything else uses `restricted`.

## syncPolicy

```yaml
syncPolicy:
  automated: {}              # selfHeal and prune default to false — intentional
  syncOptions:
    - Validate=true
    - CreateNamespace=true
    - ApplyOutOfSyncOnly=true    # only sync resources that are out of sync
    - ServerSideApply=true       # large CRDs and field managers
    - SkipDryRunOnMissingResource=true
```

**`prune: false`** (the default) — resources removed from git are not deleted automatically.
Set `true` only for stateless resources you are certain about.

`SkipDryRunOnMissingResource` goes in `syncOptions` so it covers every resource of the generated
Application. As an `argocd.argoproj.io/sync-options` annotation it applies to the object carrying
it — on the Application, that is the parent's sync of the Application CR, not its contents.

## ignoreDifferences

Add when a controller mutates fields that ArgoCD would otherwise flag as out of sync:

```yaml
spec:
  ignoreDifferences:
    - group: ""
      kind: Secret
      jsonPointers:
        - /metadata/annotations
    - group: admissionregistration.k8s.io
      kind: ValidatingWebhookConfiguration
      jsonPointers:
        - /webhooks/0/clientConfig/caBundle
```

Common candidates: PVC annotations (storage controllers), webhook caBundle (cert-manager injects), Namespace annotations (label controllers).

## Process

1. Identify which services have a variant axis and which are singletons
2. Decide file split: one file or `applicationset.yaml` + `singletons.yaml`
3. Name the variant key after what it represents in your domain
4. Write generators — verify mentally that the matrix produces the expected application names
5. Wire `valueFiles` to match exactly what `task template:<env>` uses
6. Set `namespace` per element or derive it with a Go template expression
7. Choose `targetRevision` strategy
8. Verify: `kubeconform` it in `task lint:<env>` (`taskfile/helm-tasks.md`), and `argocd appset generate deploy/argo/applicationset.yaml` (talks to the ArgoCD server, creates nothing)
9. Commit and confirm ArgoCD picks up the ApplicationSet from `deploy/argo/`

## Checklist

- [ ] `goTemplate: true` and `missingkey=error`; optional element keys read with `hasKey`
- [ ] Each env element carries its `revision`; prod's is a full 40-char SHA
- [ ] prod images pinned by digest (in `prod/values.yaml` or the `digests` patch), never a floating tag
- [ ] Application names are unique across the cluster (include all variant dimensions)
- [ ] `releaseName` is stable and matches the Helm convention
- [ ] `valueFiles` order matches `task template:<env>` exactly
- [ ] `ignoreMissingValueFiles: true` on every Helm source
- [ ] `managedNamespaceMetadata` present on every ApplicationSet that creates namespaces
- [ ] PSA profile is appropriate (`restricted` for services, `privileged` only for system components)
- [ ] `prune` is explicitly set (or intentionally left as default false)
- [ ] `description` annotation is present and meaningful
- [ ] No hand-set `argocd.argoproj.io/instance` label or `refresh` annotation in git

## Companion skills — offer after completing

| Skill | Offer when |
|-------|-----------|
| `helm` | Chart in `deploy/charts/<app>/` is missing or incomplete |
| `kubernetes` | Resource standards (security context, probes, limits) not yet applied to charts |
| `ci` | No workflow builds the image on `main` and promotes it (`github-actions/delivery.md`) |
