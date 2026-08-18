# Workflow Catalog

> **Reference** — every workflow that exists, where it lives, how it fires.

Harmostes workflows come in two families: **cluster Workflow CRs** (instantiated
from [WorkflowTemplates](./Gate-Catalog), see [Managing Workflows](./Managing-Workflows))
and **self-hosted workflows** that live in a fork repo and never touch the
cluster. Today the catalog is deliberately small.

## Self-hosted (fork repos)

| Workflow | Repo | Trigger | Purpose |
|---|---|---|---|
| `sync.yml` | `rezuscloud/forgejo` | daily 03:00 UTC + dispatch | walks the [fork mapping table](./Fork-Registry); merge → validate → push; conflicts → one PR |
| `dev-build.yml` | `rezuscloud/forgejo` | push to `rezus/forgejo-16` | dev channel images; prod rolls via Flux ImagePolicy |
| `release.yml` | `rezuscloud/forgejo` | `v*-rezus.N` tags (deliberate) | stable artifacts: multi-arch images, chart, CLI |
| `ci.yml` | `rezuscloud/forgejo` | PRs + dispatch | fj integration suite vs vanilla upstream container |

## WorkflowTemplates (cluster)

| Template | Gate | Semantics |
|---|---|---|
| `wiki-lint` | wiki-lint | documentation quality gates on a wiki repo |
| `pr-review` | pr-review | fetch labeled PR → agent review → post ([how-to](./How-to-Run-PR-Review), [explanation](./PR-Review-Workflow)) |
| `fork-maintenance` | fork-maintenance | engine sync for legacy-shape defs ([registry](./Fork-Registry)) |
| `noop` | noop | explicit no-op (smoke tests, control experiments) |

No Workflow CR instances are currently deployed. Application deploys
(forgejo prod, platform-website, rezuscloud, rhesadox, signoz chart) are owned
by **Flux HelmReleases + image automation** in k8s-config — harmostes exited
that loop when fork-maintenance simplified (see
[Fork-Maintenance](./Fork-Maintenance)).

## Instantiating from a template

```bash
kubectl apply -f - <<YAML
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata: { name: pr-review-harmostes, namespace: harmostes }
spec:
  templateRef: { name: pr-review }
  source: { kind: schedule, schedule: "*/10 * * * *" }
  config: { label: needs-review, repos: ["tibrezus/harmostes"] }
YAML
```

Full field reference: [Workflow CRD Reference](./Workflow-CRD-Reference).
