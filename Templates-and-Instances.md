# Templates and Instances

> **Reference** — the two CRDs that model reusable logic and applied
> configuration: `WorkflowTemplate` (the logic) and `Workflow` (the
> instance). This is the field-level contract between them.

The concepts and the *why* live in
[How Harmostes Works](./How-Harmostes-Works); creating instances is a
procedure in [Managing Workflows](./Managing-Workflows). This page documents
what each CRD holds and exactly how they merge.

---

## The pair at a glance

| | WorkflowTemplate | Workflow (instance) |
|---|---|---|
| **Kind** | `workflowtemplates.harmostes.dev/v1alpha1` | `workflows.harmostes.dev/v1alpha1` |
| **Role** | Reusable **logic**: pipeline shape + its declared config dialect | Applied **configuration**: an instance of one template |
| **Holds** | `spec.prepare/agent/deploy` + `spec.scope` | `spec.templateRef` + `spec.source` + `spec.config` |
| **Who writes it** | Operators — chart values (`values.workflowTemplates`), shipped by chart release → Flux (ADR-0011) | **Only the UI** — owner label stamped from the session |
| **Lifecycle** | Long-lived; improving it upgrades every instance | Cheap, disposable: create/trigger/toggle/delete in the UI |

```
WorkflowTemplate (logic)          Workflow (configuration)
  spec.prepare/agent/deploy   ┐     spec.templateRef: pr-review ─┐
  spec.scope: label, repos,   │  +   spec.source: */10 cron      │ → merged spec
  default needs-review        │     spec.config: {label, repos}  │   (worker runs it,
                              ┘                                  ┘    UI renders it)
```

---

## WorkflowTemplate CRD

### `spec.scope` — the declared configuration dialect

The template declares every instance-level parameter its prepare plugin
consumes from the instance's `spec.config`. This declaration is the single
owner of the instance-config surface:

- the **UI creation form renders from it** (fieldsets per template), and
- the **creation handler stores only declared keys** (defaults applied on
  empty input; stray posted keys are ignored).

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Key under the instance's `spec.config` (and the form field name) |
| `kind` | string | yes | `string` (single value) \| `list` (comma-separated in the form, stored as a JSON array) |
| `label` | string | no | Human-readable form label (defaults to `name`) |
| `description` | string | no | Per-field hint shown under the input |
| `default` | string | no | Value used when the field is left empty (a `list` default is comma-separated) |

### `spec.prepare` / `spec.agent` / `spec.deploy` — or `spec.graph`

The pipeline shape — same field structure as the Workflow CR's declarative
form ([Workflow CRD Reference](./Workflow-CRD-Reference)). A template must
carry **full executable defaults** (model, taskTemplate with `configMap` +
`key`, plugin references) because instances inherit everything they don't
override. Since ADR-0011 the plugins reference in-image built-ins by bare
name — a `configMap:` ref in a plugin spec is a legacy exception, not the
norm.

**Graph-native templates (KS-6):** a template may instead declare
`spec.graph` — explicit nodes + edges, the Workflow's graph-native form at
TEMPLATE level. The template is the archetype registry: it may ship ANY
shape. Thin instances inherit the graph whole (they stay thin); a graph on
the instance itself wins. The worker ignores the fixed fields when graph is
set — declare one shape. The instance's `spec.config` (built by the
creation handler from `spec.scope`) overlays the `.config` dialect of
every PLUGIN node per-KEY; typed executors (agent/codegraph/branch) are
never overlaid. Fleet examples: `code-graph` (Harmostes/templates#7) —
clone → snapshot, per-SHA code graphs into the Knowledge Store,
push-armed — and `wiki-maintenance` (item 10) — clone → wiki-import →
store-validate, the human wiki layer imported and its graph validated.

### Example

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: WorkflowTemplate
metadata:
  name: pr-review
  namespace: harmostes
spec:
  description: "PR review (fetch PR → agent → pr-review → post review)"
  scope:
    - name: label
      kind: string
      label: "Label trigger"
      description: "only act when this label is present on a PR"
      default: "needs-review"
    - name: repos
      kind: list
      label: "Repos"
      description: "the scope the prepare plugin operates on (owner/repo)"
    - name: wiki
      kind: string
      label: "Wiki repo"
      description: "context repo some agents use for design evidence"
  prepare:
    plugin: { name: pr-fetch, configMap: harmostes-pr-review }
    detect: changed
  agent:
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/pr-review/SKILL.md
    tools: [read, bash, grep]
    taskTemplate: { name: pr-review, configMap: harmostes-tasks, key: pr-review.txt }
    gate:
      plugin: { name: pr-review, configMap: harmostes-pr-review }
    maxFixes: 1
  deploy:
    plugin: { name: post-review, configMap: harmostes-pr-review }
```

> **Deployed templates** and their scopes: see the
> [Gate Catalog](./Gate-Catalog) table.

---

## Workflow CRD — the instance form

A thin CR with three things — everything else is inherited:

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: pr-review-harmostes
  namespace: harmostes
  labels:
    harmostes.dev/owner: tibrez        # stamped by the UI from the session
spec:
  templateRef: pr-review               # the logic
  source:
    kind: schedule
    schedule: "*/10 * * * *"           # the trigger
  config:                              # the configuration — keys from spec.scope
    label: needs-review
    repos: ["tibrezus/harmostes"]
    wiki: ""
```

| Field | Type | Required | Description |
|---|---|---|---|
| `spec.templateRef` | string | see note | The template whose logic this instance runs. Omitted only for graph-native/standalone specs (grouped as `custom` in the UI) |
| `spec.source` | SourceSpec | yes | Trigger configuration — [Workflow CRD Reference](./Workflow-CRD-Reference) `spec.source` |
| `spec.config` | object | no | Values for the template's declared scope params; overlays `prepare.config` after the merge. Keys the template does not declare are never stored |

> The full declarative form (embedding `prepare/agent/deploy` directly) still
> exists on the CRD for graph-native and standalone workflows — but the
> creation surface produces only thin template instances. **Fat instances**
> (a duplicated pipeline shape) are rejected by policy: the shape would live
> in N places and drift.

---

## The merge — `ApplyTemplateDefaults`

Resolution is field-wise, instance-set fields win, and it happens at **every
point of use** (never written back):

1. **The worker** resolves `templateRef` right after fetching the Workflow
   CR — every trigger path (schedule, webhook, manual) executes the merged
   spec.
2. **The UI** resolves for rendering — list grouping, detail pipeline, and
   the graph API compile the merged spec, so you always see the real node
   structure, never the bare CR.

Semantics:

| Step | Rule |
|---|---|
| Prepare/Agent/Deploy fields | Copied from the template **only when the instance leaves them empty** — an instance field always wins |
| `spec.config` | Overlays `prepare.config` after the template merge (the instance's scope values are what the prepare plugin receives as `HARMOSTES_SPEC.config`) |
| Missing template | UI: degrades to rendering the thin spec. Worker: run fails loudly. (Templates are Flux-managed and `prune: false` — deleting one is an operator decision with visible consequences) |
| Stored CR | Never mutated by resolution — the instance stays thin forever |

The task template reference carries through the merge:
`taskTemplate{configMap, key}` becomes the agent node's
`configmap/key` ref, which the worker's resolver fetches — the task text
reaches the agent.

---

## Authoring rules (the drift contract)

1. **Templates are the only archetype registry.** No Go-side catalogs, no
   hardcoded wiring — adding a template is YAML; the UI form (including its
   scope fields) follows automatically.
2. **A template declares every config key its plugin consumes.** A scope
   key without a declaration never reaches the form and is never stored.
3. **Instances are thin.** `{templateRef, source, config}` — anything else
   is duplication that drifts.
4. **Instances are created only in the UI.** The owner label comes from the
   authenticated session (anti-spoofed, server-set), so a created workflow
   is visible to its creator by construction. There is no YAML path.
5. **CRDs are single-sourced.** Both CRDs apply from the kernel repo's
   `chart/crds/` via the `harmostes-crds` Flux source — k8s-config holds
   zero CRD bytes ([Deployment](./Deployment)).

## See also

- [How Harmostes Works](./How-Harmostes-Works) — the model in one page
- [Managing Workflows](./Managing-Workflows) — creating instances (how-to)
- [Workflow CRD Reference](./Workflow-CRD-Reference) — full declarative spec
- [Gate Catalog](./Gate-Catalog) — the deployed templates and their scopes
- [Deployment](./Deployment) — CRD single-source + bootstrap note


## Review-Ready on templates

A template may declare the Review-Ready Gate (`reviewReady: {label, horizon, dispatchTimeout}`);
instances inherit it via `ApplyTemplateDefaults`. The gate is part of the
template's pipeline shape — every pr-review instance gets the same trigger
contract. Instances supply `spec.config.repos` (the scope allowlist); a
template cannot (spec.config is instance-owned).
