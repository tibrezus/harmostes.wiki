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

## Workflow CRs (cluster)

| Workflow | Template | Fires | Purpose |
|---|---|---|---|
| `pr-review-harmostes` | pr-review | schedule */10 (label poll) | standing agent reviewer for `tibrezus/harmostes` ([how-to](./How-to-Run-PR-Review), [explanation](./PR-Review-Workflow)) |
| `pr-review-rhesadox` | pr-review | schedule */10 (label poll) | standing agent reviewer for `git.rezus.cloud/tibrez/rhesadox` (Forgejo; wiki = llm-wiki for RIG/C4 evidence) |
| `fork-maintenance-forgejo` | fork-maintenance | schedule daily 04:00 (manual trigger too) | **presence/pointer instance**: run is green and its node summary states where the real sync lives — `rezuscloud/forgejo` `.github/workflows/sync.yml` (self-hosted transport; see [Fork Registry](./Fork-Registry)) |

## WorkflowTemplates (cluster)

| Template | Gate | Semantics |
|---|---|---|
| `wiki-maintenance` | store-validate | wiki repo → Knowledge Store: structural import (`wiki-import`) + graph-grounded gate (`store-validate`); graph-native |
| `code-graph` | `codegraph-validate` (cycles) | per-SHA enola snapshots into the Knowledge Store (`clone` → `codegraph` → `codegraph-validate`); graph-native, push-armed per instance |
| `pr-review` | pr-review | fetch labeled PR → agent review → gate (output contract) → post |
| `fork-maintenance` | fork-maintenance | engine sync for legacy-shape defs ([registry](./Fork-Registry)) |
| `noop` | noop | explicit no-op (smoke tests, control experiments) |

`wiki-lint` retired with the arch-sync artifacts (item 9) — its successor is
`wiki-maintenance` (item 10).

Application deploys (forgejo prod, platform-website, rezuscloud, rhesadox,
signoz chart) are owned by **Flux HelmReleases + image automation** in
k8s-config — harmostes exited that loop when fork-maintenance simplified
(see [Fork-Maintenance](./Fork-Maintenance)).

Workflow instances are created **in the UI only** (Workflows → New Workflow):
pick a template, set name + schedule + scope. The UI stamps the owner from
your session — every created workflow is visible to its creator; there is no
YAML/GitOps creation path (dismantled after it produced invisible workflows).
Adjusting scope later means delete + recreate (both UI actions). Full field
reference: [Workflow CRD Reference](./Workflow-CRD-Reference).
