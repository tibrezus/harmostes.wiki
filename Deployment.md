# Deployment

> **How-to** — deploy harmostes: chart values, Flux, atomic releases.

Harmostes is deployed as a single Helm chart, consumed via GitOps (Flux). This
page covers the chart structure, values, and the GitOps deployment model.

---

## CRDs — single source

CRDs are applied by the `harmostes-crds` Kustomization, sourced from the
**kernel repo** (`chart/crds/` via a Flux GitRepository, `prune: false`) —
the same tree that ships the schema applies it. The platform kustomization
`dependsOn` it. There is no hand-copied CRD YAML in k8s-config.

> **Fresh-cluster bootstrap:** the `harmostes-crds` GitRepository +
> Kustomization are applied by the platform kustomization, which also
> depends on them — a one-time cycle. On a new cluster, apply
> `platform/harmostes/gitrepository-crds.yaml` directly once
> (`kubectl apply -f`), then let Flux own both from then on.

## Chart structure

```
chart/
  Chart.yaml
  values.yaml
  crds/
    workflows.harmostes.dev.yaml
    pipelines.harmostes.dev.yaml
    attempts.harmostes.dev.yaml
    connectionprofiles.harmostes.dev.yaml
  templates/
    controller.yaml              # always-on Deployment (controller-runtime)
    worker-env.yaml              # ConfigMap with shared worker env
    ui.yaml                      # harmostes-ui Deployment + Service
    ui-rbac.yaml                 # UI RBAC (read workflows, CRUD secrets/jobs)
    dapr.yaml                    # Dapr Configuration + Components (state, pubsub, secrets)
    rbac.yaml                    # controller + worker RBAC
    service.yaml                 # controller Service (webhook + metrics)
    serviceaccount.yaml          # ServiceAccounts
    workflow-templates.yaml      # WorkflowTemplate CRs — rendered from values.workflowTemplates (ADR-0011)
    tasks-configmap.yaml         # agent prompts — rendered from values.tasks (ADR-0011)
    fork-maintenance.yaml        # fork-sync engine ConfigMaps — chart payload + values.forkMaintenance.defs (ADR-0011)
    fork-conflict-resolver.yaml  # conflict resolver Deployment + Service — values.forkMaintenance.resolver (ADR-0011)
    externalsecrets.yaml         # ExternalSecret CRs — rendered from values.credentials (ADR-0011)
  fork-maintenance/              # the sync engine payload (scripts, checks, hooks, skill)
  files/litellm-provider/        # pinned copy of extensions/litellm-provider/ (drift-gated in CI)
```

Installing the chart once gives you:
- The controller (always-on)
- The worker image reference (ephemeral Jobs launched per run)
- The UI (always-on)
- Dapr components (state store + pub/sub + secret store)
- All CRDs
- The WorkflowTemplate registry (from `values.workflowTemplates`)
- The agent task prompts (from `values.tasks`)
- The fork-maintenance engine + conflict resolver (from `values.forkMaintenance`)
- The credentials (from `values.credentials`)

Workflows (instances) are applied separately — created in the UI (ADR-0011:
the chart + values carry everything else; see
[ADR-0011](./ADR-0011-Helm-Chart-Owned-Deployment)).

---

## Helm values

### Images

```yaml
image:
  controller: ghcr.io/tibrezus/harmostes-controller:latest
  worker: ghcr.io/tibrezus/harmostes-worker:latest
  ui: ghcr.io/tibrezus/harmostes-ui:latest
  pullSecret: ghcr-pull          # set to "" to disable
```

### Controller

```yaml
controller:
  serviceAccount: harmostes-controller
  pollInterval: 5m              # default run cadence for workflows without a schedule
  resources:
    requests: { cpu: 100m, memory: 128Mi }
    limits:   { cpu: 1,    memory: 512Mi }
```

### Dapr

```yaml
dapr:
  stateStore: statestore
  pubSub: pubsub
  valkeyHost: valkey.llm-wiki.svc.cluster.local:6379
  valkeyDB: "3"               # isolated DB (don't cross llm-wiki DB 0/1 or fork-maintenance DB 2)
  injectWorker: true          # inject daprd sidecar into worker Jobs
```

### Worker

```yaml
worker:
  deployRBAC:
    enabled: false             # opt-in: cluster-wide access to KubeVela + Flux CRs
```

Enable `deployRBAC` if you use `vela-app` or `flux-reconcile` nodes in
graph-native workflows.

### UI

```yaml
ui:
  enabled: true
  image: ghcr.io/tibrezus/harmostes-ui:latest
  serviceAccount: harmostes-ui
  host: harmostes.rezus.cloud  # Gateway API HTTPRoute hostname
  resources:
    requests: { cpu: 50m,  memory: 64Mi }
    limits:   { cpu: 500m, memory: 256Mi }
  rbac:
    nodeTypePolicy:
      vela-app: ["ops", "admin"]        # restrict deployment nodes to ops/admin
      flux-reconcile: ["ops", "admin"]
```

### Observability

```yaml
observability:
  enabled: true
  daprdImage: ghcr.io/rezuscloud/daprd:otel-metrics-latest-amd64
  otlpEndpoint: signoz-otel-collector.signoz.svc.cluster.local:4317
  otlpInsecure: true
  samplingRate: "0.5"
  controllerSidecar: false
```

See [Observability](./Observability) for details.

### Skills

```yaml
skills:
  repo: https://github.com/tibrezus/agents.git   # cloned by init container into /skills
```

The worker's init container clones this repo into `/skills` on every pod. The
agent reads its SKILL.md from there.

---

## The declarative layer (ADR-0011)

Everything the workflows need beyond the kernel ships as chart values —
k8s-config's `platform/harmostes/` is only the HelmRelease plus genuine
infrastructure (valkey, HTTPRoute, CRD bootstrap, image automation). If a
file there contains `bash`, `python`, or `typescript`, it is in the wrong
repository.

### `workflowTemplates` — the archetype registry

```yaml
workflowTemplates:
  pr-review:
    description: PR review (fetch PR → agent → pr-review → post review)
    scope:
    - name: label
      kind: string
      ...
    prepare:
      plugin:
        name: workspace        # in-image built-in — no configMap ref
    agent:
      model: litellm/...
      skill: /skills/pr-review/SKILL.md
      taskTemplate:
        name: pr-review
        configMap: harmostes-tasks
        key: pr-review.txt
      gate:
        plugin:
          name: pr-review      # in-image built-in
    deploy:
      plugin:
        name: post-review      # in-image built-in
```

Rendered into WorkflowTemplate CRs by `templates/workflow-templates.yaml`.
Changing a template = change the value, release the chart, Flux reconciles.

### `tasks` — agent task prompts

```yaml
tasks:
  pr-review.txt: |
    You are a pillar-driven adversarial PR reviewer ...
```

Rendered into the `harmostes-tasks` ConfigMap; `agent.taskTemplate` points at
it by `configMap` + `key`.

### `forkMaintenance` — engine flag + fork definitions

```yaml
forkMaintenance:
  enabled: true
  defs:                       # rendered into the fork-maintenance-defs ConfigMap
    forgejo.yaml: |
      name: forgejo
      mode: mapping
      ...
  resolver:
    enabled: true
    image: ghcr.io/tibrezus/llm-wiki-controller:0.3.0
```

The engine itself (sync/subtree/mapping scripts, checks, hooks, skill) ships
in the chart (`chart/fork-maintenance/`) — see
[Fork Maintenance](./Fork-Maintenance).

### `credentials` — ExternalSecrets as values

See [Credential Management](./Credential-Management). Empty by default; the
credential set is deployment-specific and lives in the GitOps HelmRelease.

---

## GitOps deployment (Flux)

In production, the chart is deployed via Flux from a GitOps config repository.
The deployment uses an OCI HelmRepository (the chart is published to GHCR as an
OCI artifact alongside the images on every release).

### HelmRepository

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: harmostes
  namespace: harmostes
spec:
  type: oci
  url: oci://ghcr.io/tibrezus/harmostes
  interval: 5m
```

### HelmRelease

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: harmostes
  namespace: harmostes
spec:
  interval: 5m
  chart:
    spec:
      chart: harmostes
      version: ">=0.0.0-0"           # always upgrade to latest (incl. pre-release)
      sourceRef:
        kind: HelmRepository
        name: harmostes
        namespace: harmostes
  values:
    image:
      controller: ghcr.io/tibrezus/harmostes-controller:latest
      worker: ghcr.io/tibrezus/harmostes-worker:latest
      ui: ghcr.io/tibrezus/harmostes-ui:latest
    # ... (all values from above)
```

> **Note:** Flux's HelmRelease CRD does **not** support `OCIRepository` as a
> source — use `HelmRepository(type: oci)`.

---

## Atomic release model

The chart and images are published together at the **same version** on every
release:

```
feat/fix/deps merged to main (conventional subject, squash-merge)
  → release-please opens/updates "chore(main): release X.Y.Z"
  → release PR auto-merges when green → tag vX.Y.Z
  → GitHub Actions builds (release.yml, tag-triggered):
    - ghcr.io/tibrezus/harmostes-controller:X.Y.Z
    - ghcr.io/tibrezus/harmostes-worker:X.Y.Z
    - ghcr.io/tibrezus/harmostes-ui:X.Y.Z
    - oci://ghcr.io/tibrezus/harmostes:harmostes (chart version X.Y.Z)
  → Flux auto-upgrades on the next reconcile (version: ">=0.0.0-0")
```

The chart and its images can never drift — they advance as one unit. The
release pipeline is Conventional-Commits-driven via release-please
(ADR-0020): `feat:` bumps minor, `fix:`/`deps` bump patch, breaking
changes bump major, and `chore`/`ci`/`docs` ride along without releasing
(skills bumps are `fix(skills):` — ship-worthy content is never a chore).

---

## Cluster requirements

| Requirement | Detail |
|---|---|
| **Dapr** | must be installed cluster-wide (`dapr-system` namespace). Workers get daprd sidecars. |
| **Valkey or Redis** | a running instance. Harmostes uses isolated DBs (configurable via `dapr.valkeyDB`). |
| **Gateway API** | for ingress to the UI and webhook endpoint (or use standard Ingress). |
| **KubeVela** (optional) | only if you use `vela-app` nodes in graph-native workflows. |
| **Flux** (optional) | only if you deploy via GitOps. |
| **Authentik** (optional) | for the UI's forward-auth authentication. See [Web UI](./Web-UI). |

---

## CRDs

The chart installs four CRDs:

| CRD | Purpose |
|---|---|
| `workflows.harmostes.dev` | The primary workflow resource (declarative + graph-native) |
| `pipelines.harmostes.dev` | Legacy graph-native pipeline resource (deprecated; use Workflow `spec.graph`) |
| `attempts.harmostes.dev` | Implementation Attempt history (ADR-0005) |
| `connectionprofiles.harmostes.dev` | Connection profiles for external system bindings (ADR-0003) |

> **Production note:** the cluster CRDs are synced from the kernel repo's
> `chart/crds/` via the `harmostes-crds` Flux source — k8s-config holds zero
> CRD bytes. When the chart CRD and the cluster CRD differ, the cluster CRD
> wins (it was applied first). Always sync both when changing CRD schema.

---

## Troubleshooting

### Flux chart version lag

After tagging a new release, Flux's HelmRepository may take multiple reconcile
cycles to pick up the new chart version. Force it:

```bash
# Clear the OCI index cache
kubectl rollout restart deployment source-controller -n flux-system

# Force the HelmRelease upgrade
flux reconcile helmrelease harmostes -n harmostes
```

### Helm release stuck pending

If a Helm upgrade fails mid-flight, it leaves a `pending-upgrade` revision:

```bash
# Find the last good revision
helm history harmostes -n harmostes

# Roll back
helm rollback harmostes <revision> -n harmostes --timeout 2m
```

### Large chart changes timeout

For large chart changes (new Deployments), Flux's 5-minute Helm upgrade timeout
may be exceeded. Workaround: suspend the HelmRelease, do a manual `helm upgrade
--wait --timeout 10m`, then resume.

### Release runs: serialization, idempotency, recovery

The release workflow holds a global `release` concurrency group
(`cancel-in-progress: false`) — releases never interleave, and both jobs are
time-bounded (`version` 10 min, `release`/`snapshot` 30 min) so a hung run
cannot block future releases for GitHub's 360-minute default. Versions are
SHA-deterministic (GitVersion), and a run whose version tag already exists
skips publication — duplicate or zombie dispatch runs are inert.

Recovery for a release killed mid-publish (tag exists, publication incomplete):

```bash
gh workflow run release --ref main -f force=true
```

`force=true` bypasses only the tagExists skip (it never re-creates tags) and
re-attempts publication for the existing version.

---

## See also

- [Getting Started](./Getting-Started) — quick install
- [Observability](./Observability) — OTel configuration
- [Web UI & Multi-Tenancy](./Web-UI) — UI + Authentik setup
- [Webhook Triggers](./Webhook-Triggers) — exposing the webhook endpoint
