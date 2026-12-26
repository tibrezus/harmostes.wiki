# Node Type Reference

> **Reference** — every node type with config schemas.

This page documents every node type available in graph-native workflows
(`spec.graph.nodes[].type`). For the graph model and edge conditions, see
[Graph-Native Workflows](./Graph-Native-Workflows).

Each node type has a config schema (the `config` field on the node). Configs
are raw JSON — type-specific validation happens at execution time.

---

## Summary

| Type | Execution Class | Deterministic | Description |
|---|---|---|---|
| [`plugin`](#plugin) | Workload | yes | Run a legacy phase plugin (prepare/gate/deploy) |
| [`agent`](#agent) | Workload | **no** | Run the LLM agent with a gate feedback loop |
| [`gate`](#gate) | Workload | yes | Run a gate plugin (exit 0 = green) |
| [`branch`](#branch) | Pure orchestration | yes | Evaluate a template condition |
| [`dapr-state-get`](#dapr-state-get) | Workload | yes | Read a key from a Dapr state store |
| [`dapr-state-set`](#dapr-state-set) | Workload | yes | Write a key to a Dapr state store |
| [`dapr-publish`](#dapr-publish) | Workload | yes | Publish a message to a Dapr pub/sub topic |
| [`vela-app`](#vela-app) | K8s API | yes | Create/update/delete/wait a KubeVela Application CR |
| [`flux-reconcile`](#flux-reconcile) | K8s API | yes | Trigger Flux reconciliation of a resource |
| [`knowledge-write`](#knowledge-write) | Pure orchestration | yes | One Knowledge Store mutation (ADR-0028) |
| [`knowledge-read`](#knowledge-read) | Pure orchestration | yes | Query one Knowledge Scope (search/entity/stats) |
| [`codegraph`](#codegraph) | Workload | yes | enola snapshot → receipt-verified import (per-SHA code graph) |
| [`codegraph-validate`](#codegraph-validate) | Workload | yes | code-graph import gate — cycles over the imported scope (RED findings, no evidence refs) |
| [`wiki-import`](#wiki-import) | Workload | yes | Deterministic wiki checkout → Knowledge Store (pages/links/frontmatter/catalog) |
| [`store-validate`](#store-validate) | Workload | yes | Graph-grounded wiki gate (dead links, orphans, catalog, ontology, store drift) |

> `http-call` and `human-gate` are planned but not yet implemented.

---

## plugin

Runs a legacy phase plugin as a subprocess. The plugin contract (env vars, exit
codes, JSON output) is documented in [Plugins](./Plugins).

```yaml
- id: prepare
  type: plugin
  config:
    name: rig-emit
    args: ["--language=go"]
    configMap: harmostes-plugins     # optional: override lookup source
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Plugin name (looked up in built-ins or ConfigMap) |
| `args` | []string | no | Positional args passed to the plugin |
| `configMap` | string | no | ConfigMap to resolve the plugin from |

The plugin receives the standard env vars (`HARMOSTES_WORKFLOW`,
`HARMOSTES_SOURCE_URL`, `HARMOSTES_WORKDIR`, etc.) plus the workflow context
injected via `WithWorkflowContext`.

---

## agent

Runs the LLM agent — the **non-deterministic** node. This is the only node type
whose claims start at trust class `observed` (not authoritative until validated).

```yaml
- id: agent
  type: agent
  config:
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/wiki/SKILL.md
    task: "Update the architecture docs to match the code."
    tools: [read, bash, edit, grep]
    gate:
      plugin: { name: wiki-lint }
    maxFixes: 3
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `model` | string | yes | LLM model identifier |
| `skill` | string | yes | Path to the SKILL.md file |
| `task` | string | yes | Inline task text OR a TaskResolver reference |
| `tools` | []string | no | Tool allowlist (default: all tools) |
| `gate` | [GateNodeConfig](#gate-config) | no | Validation gate. If absent, agent runs once with no feedback loop. |
| `maxFixes` | int | no | Max gate-retry iterations (default: 3) |

When the `gate` is present, the agent runs in a warm session: it does the task,
commits, the gate validates, and on failure the gate's stderr is fed back to the
**same session** (the agent keeps its context). This repeats up to `maxFixes`
times.

---

## gate

Runs a gate plugin. Exit 0 = green (success), nonzero = failed. The gate's
stderr becomes the feedback message.

An optional `validates` field declares the claim scope this gate
deterministically confirms. On green, the kernel promotes matching `observed`
claims to `validated` (see [ADR-0004](./ADR-0004-node-result-envelope-and-claims)).

```yaml
- id: validate
  type: gate
  config:
    plugin:
      name: wiki-lint
    validates:
      - surfaceKind: repository
        pattern: "rezuscloud/llm-wiki"
```

**Config schema (GateNodeConfig):**

| Field | Type | Required | Description |
|---|---|---|---|
| `plugin` | [PluginNodeConfig](#plugin) | yes | The gate plugin |
| `validates` | []ValidationScope | no | Claim scopes this gate promotes on green |

---

## branch

A pure orchestration node that evaluates a Go `text/template` condition against
its inputs. If the rendered output is `"true"` (case-insensitive), the branch
outputs `changed=true`.

```yaml
- id: check-changed
  type: branch
  config:
    condition: "{{ eq (index .inputs \"prepare\").outputs.changed \"true\" }}"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `condition` | string | yes | Go text/template expression. Renders to `true`/`false`. |

Downstream edges use `when: changed` to traverse only when the branch returns
true.

---

## dapr-state-get

Reads a key from a Dapr state store. A missing key is not an error — the output
value is an empty string.

```yaml
- id: get-last-hash
  type: dapr-state-get
  config:
    store: harmostes-state
    key: "{{ .Workflow }}:source-hash"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `store` | string | yes | Dapr state store component name |
| `key` | string | yes | State key (supports template expressions) |

---

## dapr-state-set

Writes a key to a Dapr state store.

```yaml
- id: save-hash
  type: dapr-state-set
  config:
    store: harmostes-state
    key: "{{ .Workflow }}:source-hash"
    value: "{{ nodes.prepare.outputs.hash }}"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `store` | string | yes | Dapr state store component name |
| `key` | string | yes | State key (supports template expressions) |
| `value` | string | yes | Value to write (supports template expressions) |

---

## dapr-publish

Publishes a JSON message to a Dapr pub/sub topic.

```yaml
- id: notify
  type: dapr-publish
  config:
    pubsub: harmostes-pubsub
    topic: workflow.completed
    payload: '{"workflow":"{{ .Workflow }}","status":"{{ .Status }}"}'
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `pubsub` | string | yes | Dapr pub/sub component name |
| `topic` | string | yes | Topic name |
| `payload` | string | yes | JSON payload (supports template expressions) |

---

## vela-app

A **Kubernetes API node** — creates, updates, deletes, or waits on a KubeVela
Application CR. No pod is launched; the kernel acts directly against the API
server (Declarative Cluster Intent per [ADR-0002](./ADR-0002-execution-classes)).

```yaml
- id: deploy
  type: vela-app
  config:
    action: apply
    name: my-app
    namespace: production
    application:
      components:
        - name: api
          type: webservice
          properties:
            image: ghcr.io/myorg/api:latest
            port: 8080
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `action` | string | yes | `apply` \| `delete` \| `wait` |
| `name` | string | yes | Application name |
| `namespace` | string | no | Target namespace (default: workflow namespace) |
| `application` | object | yes | Raw KubeVela Application spec (components, traits, policies — no metadata) |
| `timeout` | string | no | For `wait` action (e.g. `600s`) |

> **RBAC:** The `vela-app` node type requires `worker.deployRBAC.enabled: true`
> in the Helm chart (cluster-wide access to KubeVela Application CRs). In the UI,
> it is restricted to `ops` or `admin` groups by default.

---

## flux-reconcile

A **Kubernetes API node** — triggers Flux reconciliation of a resource by
annotating it with `fluxcd.io/reconcileAt`, then optionally polls until
`Ready=True`.

```yaml
- id: reconcile
  type: flux-reconcile
  config:
    resource: helmrelease/my-app
    namespace: production
    wait: true
    timeout: 600s
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `resource` | string | yes | `kind/name` (e.g. `helmrelease/my-service`) |
| `namespace` | string | no | Target namespace (default: workflow namespace) |
| `wait` | bool | no | Poll until Ready=True |
| `timeout` | string | no | e.g. `600s` (default: `300s`) |

> **RBAC:** Same as `vela-app` — requires `worker.deployRBAC.enabled: true`.

---

## knowledge-write

A **Knowledge Store mutation** (KS-2, ADR-0028): one store write against a
Knowledge Scope. Exactly the chosen op's sub-config must be present —
strict-parsed, so a typo'd field fails loud. Provenance (attempt + node +
input SHA) is stamped on every row; the store's own audit rows become the
node's evidence references.

```yaml
- id: record
  type: knowledge-write
  config:
    scope: wiki-harmostes
    op: upsert-entity
    entity: { id: "…", kind: concept, name: "…" }
```

**Ops:** `upsert-entity` | `upsert-relation` | `add-fact` | `retract-by-source`.
Config strings are template-resolved (both grammar forms). `arm` names
Workflows to wake after the commit.

## knowledge-read

A **Knowledge Scope query** (KS-2): `search` (FTS, limit ≤ 50),
`entity` (dossier: facts + relations), or `stats` (counts). Reads produce
no evidence — they are not mutations.

## codegraph

The **per-SHA code graph** node (KS-6, ADR-0028 §4): runs the worker
image's vendored `enola` binary against a checked-out source dir
(`enola --generate <dir> --out <out>`), verifies the snapshot against its
receipt (`format_version` gate + facts-hash), and imports it into the
Knowledge Scope `codegraph-<repo-slug>-<sha12>`.

```yaml
- id: snapshot
  type: codegraph
  timeout: 12m
  config:
    repo: "{{ nodes.clone.outputs.repo }}"
    dir: "{{ nodes.clone.outputs.dir }}"
    out: "{{ nodes.clone.outputs.dir }}/../snapshot"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `repo` | string | yes | Canonical repo identity (`owner/name`) — the scope slug's weight |
| `dir` | string | yes | Checked-out source dir (the prepare node's clone output) |
| `out` | string | no | Snapshot dir (default `<dir>/.enola`); explicit is better for cluster runs |

**Outputs:** `scope`, `revision`, `factsSHA` (the evidence-chain join key),
`entities`, `relations`, `routes`, `skipped` (edges with no target id on
the wire), `outOfSnapshot` (edges this snapshot parked because their
target is outside it — kept in `pending_relations`, not dropped),
`pending` (parked edges the scope holds after this import), `promoted`
(parked edges that became real relations this import — **0 in current
per-SHA scopes**: a re-import is the same snapshot and can never promote a
parked edge; the output is the forward seam for a writer landing a second
snapshot into one scope — do not read `0` as "nothing was promotable"),
`parseErrors`.

**Refusals (all loud):** binary absent (non-worker image), source dir
missing, unresolvable config, callerless attempt (`HARMOSTES_ATTEMPT`
unset), receipt violation, commitless receipt (identity is
revision-scoped), **empty graph** (a vacuum is not a green node).
Parse errors are surfaced, never a rejection.

Deterministic: same tree, same graph, same scope — re-import is upsert.
Cluster mode rides free: enola auto-detects a folder of ≥2 repos and
links them; the `matched-route` relations land like any other edge.

The scope is per (repo, SHA) (`codegraph-<slug>-<sha12>`) and immutable per
revision: a push re-imports the SAME snapshot when the SHA is unchanged, and
a new SHA is a new scope — no current writer lands a second snapshot into one
scope, so parked edges remain parked (`pending` / `unresolved`) and
`promoted` stays 0. Promotion is the forward seam for a writer that does.
The retention pass (`harmostes graph gc`, #1137) keeps the newest N per repo
(keep from k8s-config; wiki scopes are never GC'd).

Every imported entity carries the deterministic `generated` attribute —
`*.pb.go`, `zz_generated*`, `*_gen.*`, a `vendor/`/`node_modules/`/
`third_party/` path component, or enola's `synthetic` prop — set once at
import (`IsGeneratedPath`); the `generated:` search filter and the search
damping read that flag (one truth, no per-query path guesses).

The languages/frameworks the extractor covers (and the CI matrix that
pins the claim) are in [Code Graph Coverage](./Code-Graph-Coverage).

The scope is read through `graph_query` / `harmostes graph query` —
`overview`, `entity`, `search`, `routes`, `deps`, `unresolved`,
`callers`, `callees`, `impact`, `path`, `implementations`, `context`
(traversal ops: BFS order fixed, `hops` on impact rows, `steps` + `note`
on path, edge-kind `kinds` filter). The `context` op / `graph_context`
tool returns a budgeted neighbourhood dossier whose entities carry
`file:line` **pointers** into the caller's own checkout — the store
holds locations and descriptions, never source text, so nothing is
sliced or pretended. Edge evidence (`attributes`: `snapshot_id`,
`target`, matched-route `confidence`/`method`/`route`, wire extras) and
parked edges (`pending_relations`, `pendingRelationCount`, `unresolved`)
are documented in `MCP-Tools-Reference` §graph_query. The op contract
lives in `MCP-Tools-Reference` §graph_query / §graph_context.

---

## codegraph-validate

The **code-graph import gate** (follow-up to #1134): runs the deterministic
`cycles` op over the Knowledge Scope the preceding `codegraph` node imported,
through `ops.Core.GraphQuery` — all graph reads go through the one ops core
(ADR-0024/ADR-0028). Node semantics follow the gate contract: a finding (one or
more cycles) is a RED node with the findings as feedback, **not** a system
error; the gate is a read (no claims, no evidence references). An op refusal
(unpinned or unknown revision, no store root) is a system error and fails
loudly.

```yaml
- id: validate
  type: codegraph-validate
  timeout: 5m
  config:
    repo: "{{ nodes.clone.outputs.repo }}"
    sha: "{{ nodes.snapshot.outputs.revision }}"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `repo` | string | yes | Canonical repo identity (the scope slug's weight) |
| `sha` | string | yes | Revision pin (full commit or ≥7-hex prefix); template it from the `codegraph` node's `revision` output so the gate checks the graph this run imported |

**Outputs:** `scope`, `revision`, `green` (`true`/`false`), `cycles` (number
of strongly connected components), `entities` (members inside cycles), `note`
(when the snapshot carries no import/dependency relation kinds — an honest
qualifier; an empty vocabulary is not a silent pass).

**Findings:** the feedback lists each cycle as `cycle N (M entities): name
(kind, file:line), …`, capped at 25 with `… and N more`; the outputs carry the
total.

---

## wiki-import

The **structural wiki importer** (KS item 10, ADR-0028 §3): parses a
checked-out wiki repo deterministically and writes it into the repo's
Knowledge Scope `wiki-<repo-slug>`. No LLM, no inference.

```yaml
- id: import
  type: wiki-import
  timeout: 5m
  config:
    repo: "{{ nodes.clone.outputs.repo }}"
    dir: "{{ nodes.clone.outputs.dir }}"
    revision: "{{ nodes.clone.outputs.revision }}"
```

**Config schema:**

| Field | Type | Required | Description |
|---|---|---|---|
| `repo` | string | yes | Canonical repo identity (`owner/name`, e.g. `Harmostes/harmostes.wiki`) — the scope slug's weight; stamped unfolded as `ingested_repo` |
| `dir` | string | yes | Checked-out wiki dir (the clone node's output) |
| `root` | string | no | Page root override; empty = auto (`wiki/` when present — the llm-wiki layout — else the checkout root, the flat GitHub-wiki layout) |
| `revision` | string | no | The checkout's git SHA — recorded as provenance revision |

**What it imports:** page file → entity (id `wiki/<path>`; kind from
frontmatter `type` or the ontology directory, else `page`; name from
frontmatter `title` or the H1; description from the first paragraph);
resolved link → relation (body `links`, See-Also `see-also`, catalog-page
entries `catalogues`); frontmatter → flattened attributes. Fenced code is
ignored; external/asset links are skipped; links to existing non-page
files (`raw/` sources) are dropped, not counted dead. Dead links never
become edges. Re-import **replaces** the structural graph: stale edges
of the structural kinds are pruned, and ghost page entities (a page
deleted or renamed out of the wiki) are deleted — each prune logged in
the audit chain. A ghost whose facts still reference it is NEVER
deleted (facts are never deleted, ADR-0028 §5.2): it stays and the gate
reports it.

**Outputs:** `scope`, `repo`, `revision`, `inputSHA` (the deterministic
content digest), `pages`, `entities`, `relations`, `links`, `seeAlso`,
`catalogues`, `deadLinks`, `pruned`, `removedEntities`, `staleEntities`.

**Refusals (all loud):** no knowledge store opener, unresolvable config,
callerless attempt, missing dir, **empty checkout**, and a scope that
already holds a FOREIGN `ingested_repo` (slug-fold collision — the
unfolded identity is the guard).

## store-validate

The **graph-grounded wiki gate** (KS item 10, ADR-0028 §3): parses the
same checkout and verifies the scope's graph against it. Node semantics
follow the gate contract — findings are a RED node with the findings as
feedback (not a system error); the gate is a read (no evidence
references).

```yaml
- id: validate
  type: store-validate
  timeout: 5m
  config:
    repo: "{{ nodes.clone.outputs.repo }}"
    dir: "{{ nodes.clone.outputs.dir }}"
```

**Config schema:** `repo`, `dir`, `root` (as wiki-import).

**Checks:** `dead-link` (a link resolves to no page), `orphan` (no
inbound link from another page), `uncatalogued` (no catalog page lists
it, when the wiki has a catalog), `type-mismatch` (frontmatter type vs
ontology directory), `frontmatter` (unparsable block), `missing-entity`,
`foreign-repo`, `store-drift` (the store's structural edges differ from
the snapshot), `stale-entity` (a wiki entity in the scope that no
snapshot page accounts for — a deleted/renamed page's ghost, kept only
when facts reference it).

**Outputs:** `scope`, `green`, `violations`, `deadLinks`, `orphans`,
`uncatalogued`, `storeDrift`, `staleEntities`.

---

## Adding a new node type

Node types are extensible. To add a new one:

1. Implement the `NodeExecutor` interface (`Type() string`, `Deterministic() bool`,
   `Execute(ctx, node, env) (NodeResult, error)`).
2. Register it in the `DefaultRegistry()` function in `internal/graph/node.go`.
3. Add a config struct in `internal/graph/config.go`.

No framework-wide changes needed — the executor discovers node types from the
registry at runtime.

---

## See also

- [Graph-Native Workflows](./Graph-Native-Workflows) — graph model and edges
- [Workflow CRD Reference](./Workflow-CRD-Reference) — the declarative form
- [ADR-0002](./ADR-0002-execution-classes) — execution classes decision
- [Plugins](./Plugins) — the plugin contract (for `plugin` and `gate` nodes)
