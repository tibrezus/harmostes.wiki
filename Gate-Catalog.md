# Gate Catalog

> **Reference** — the gate archetypes and their pipeline structure.

**The registry is the WorkflowTemplate CRs** (`k8s-config/platform/harmostes/workflow-templates.yaml`,
rendered in the UI under **Templates**). The UI reads everything from these
CRs — creation, grouping, rendering — with no hardcoded catalog (the Go
gateCatalog was retired after it drifted from the real templates). Each
template declares its gate plugin, its pipeline plugins/skill/task/model,
and its **scope schema** (`spec.scope`) — the instance-config dialect its
prepare plugin consumes from `spec.config`.

Current templates:

| Template | Gate plugin | Scope (`spec.config` keys) | Shape |
|---|---|---|---|
| `pr-review` | `pr-review` | `label` (default `needs-review`), `repos` (list), `wiki` | `pr-fetch` → agent (pr-review skill v2) → `pr-review` gate → `post-review` |
| `fork-maintenance` | `noop` (fork-sync validates internally) | `fork` | `fork-sync` → noop → noop (agent disabled) |
| `noop` | `noop` | *(none declared)* | `rig-emit` → noop → `git-push` |

Adding an archetype = adding a WorkflowTemplate YAML (MR → Flux); the
creation form picks it up automatically, including its scope fields.
Field-level details of `spec.scope` and the merge semantics:
[Templates and Instances](./Templates-and-Instances).

---

## Review-Ready Gate (native)

Not a plugin — a native Go gate (`internal/review`) evaluated by the worker
before any node runs. Declared on the WorkflowTemplate:

```yaml
reviewReady:
  label: needs-review      # the single review-request label
  horizon: 6h              # how long an armed gate waits on pending CI
  dispatchTimeout: 45m     # liveness bound on a dispatched review (#248):
                           # older than this without a verdict = provably dead
                           # (the one-shot run bound is 30m hard) → standdown,
                           # backlog re-arms next sweep; must exceed the run bound
```

| Outcome | Condition | State after |
|---|---|---|
| proceed | label ∧ merge-rule contexts green at head | envelope; stays armed with a durable `dispatchedAt` marker |
| waiting | CI pending or red, or review in flight (dispatched, verdict pending) | stays armed; poll re-evaluates; marker preserved |
| standdown | verdict posted (consumed) / label removed after verdict / PR closed / horizon / **dispatch presumed dead** (no verdict after `dispatchTimeout`) | disarmed (slot + marker released) |

Merge rules (branch-protection required contexts) are the single definition
of CI green. See [PR-Review-Workflow](PR-Review-Workflow.md) and
[ADR-0006](ADR-0006-Event-Armed-Review-Ready-Gate.md).

## The four gates

| Gate | Label | Category | Prepare | Gate | Deploy | Agent? |
|------|-------|----------|---------|------|--------|--------|
| `pr-review` | PR Review | code-review | `pr-fetch` | `pr-review` | `post-review` | ✅ |
| `fork-maintenance` | Fork Maintenance | fork-maintenance | `fork-sync` | `noop` | `noop` | ❌ |
| `noop` | Passthrough | passthrough | `rig-emit` | `noop` | `git-push` | ✅ |

---

## wiki-lint — RETIRED (item 9, ADR-0028 §4)

The wiki-lint template WAS arch-sync end to end (`rig-emit` → arch-sync
prose → `wiki-lint` gate → `git-push`). It retired with the rendered
architecture artifacts (`model.c4`, Mermaid views, the generated
`Architecture.md`): architecture renders from the Knowledge Store in the
UI (`/architecture`), agents query per-SHA graphs via `graph_query`.

**Successor (item 10):** the graph-native `wiki-maintenance` template
replaces the wiki CI's *knowledge* duties — `wiki-import` (structural
import into the Knowledge Store) → `store-validate` (the graph-grounded
gate: dead links, orphans, catalog coverage, ontology fit, store drift).
Formatting checks (markdownlint, page size, mermaid render) stay in the
wiki repo's own CI; the mirror is one-way, so there is no publish stage.

---

## pr-review — PR Review

**Purpose:** Automatically review pull requests against the project's quality
standards.

**Pipeline:**
1. **prepare** (`pr-fetch`) — polls GitHub/Forgejo for PRs labelled
   `needs-review`
2. **agent** — reviews the PR diff using the pr-review skill (pillar-driven
   adversarial review)
3. **gate** (`pr-review`) — validates the review output format
4. **deploy** (`post-review`) — posts the review as a PR comment

**Plugins are ConfigMap-based:** All three plugins live in the
`harmostes-pr-review` ConfigMap, mounted at
`/plugins/harmostes-pr-review/` in the worker pod.

---

## fork-maintenance — Fork Maintenance

**Purpose:** Keep forks of upstream projects continuously synced with upstream,
guaranteeing the release branch is always functional.

**Trigger:** Push webhook — a GitHub Action (`upstream-mirror.yml`) on the
fork repo mirrors ALL upstream release branches every 6h. When a mirror
branch moves, GitHub fires a push webhook → harmostes triggers. When upstream
is static, harmostes receives nothing and dispatches zero workers. See
[Fork Maintenance](Fork-Maintenance) for the full architecture.

**Pipeline:**
1. **prepare** (`fork-sync`) — runs `sync-fork.sh`: merges upstream mirror
   branch, validates (build, divergence, patches), pushes, PRs, auto-merges
2. **agent** — **disabled** (deterministic-only)
3. **gate** (`noop`) — fork-sync validates internally
4. **deploy** (`noop`) — fork-sync deploys internally

**Conflict resolution:** self-hosted sync (`sync.yml` in the fork repo) opens
a needs-conflict-resolution PR; an agent (pi + the fork-maintenance skill)
resolves it, and merging the PR restores the `ours ⊇ theirs` invariant. The
former in-cluster conflict-resolver Deployment was retired with the engine
scale-down.

**The `fork-sync` plugin** is a wrapper that takes the fork name as an
argument:
```yaml
prepare:
  plugin:
    name: fork-sync
    configMap: fork-maintenance-plugins
    args: ["forgejo"]
```

**Why no agent?** Fork maintenance is deterministic — the sync engine
(`sync-fork.sh`) implements the full merge-validate-push-PR-merge cycle
without LLM interpretation. The conflict resolver is a separate async service,
not part of the workflow pipeline.

---

## noop — Passthrough

**Purpose:** Deterministic-only workflows with no LLM validation gate.

**Pipeline:**
1. **prepare** (`rig-emit`) — produces an artifact
2. **agent** — runs (enabled), but with the `noop` gate (no validation)
3. **gate** (`noop`) — always passes
4. **deploy** (`git-push`) — ships the result

**Use case:** Smoke-testing the pipeline without a validation gate, or
workflows where the agent's output is trusted without deterministic validation.

---

## Gate archetype fields

Each gate in the catalog (`internal/ui/gates.go`) specifies:

| Field | Description |
|-------|-------------|
| `Name` | Archetype identity (UI grouping key) |
| `Label` | Human-readable name |
| `Description` | What the gate validates |
| `Category` | UI category (documentation, code-review, fork-maintenance, passthrough) |
| `PreparePlugin` | Prepare plugin name |
| `PrepareConfigMap` | ConfigMap for prepare plugin (empty = builtin) |
| `DeployPlugin` | Deploy plugin name |
| `DeployConfigMap` | ConfigMap for deploy plugin (empty = builtin) |
| `GatePluginName` | Actual gate plugin (may differ from archetype name) |
| `GateConfigMap` | ConfigMap for gate plugin |
| `SkillPath` | Path to SKILL.md |
| `TaskName` | Task template name |

---

## How archetype derivation works

The UI infers a workflow's gate archetype from its spec, not just its gate
plugin name:

1. Match the workflow's prepare plugin against the catalog
2. If exactly one archetype matches → use it
3. If multiple match → disambiguate by gate plugin name
4. If none match → fall back to gate plugin name

This is why `fork-maintenance-forgejo` (gate plugin: `noop`, prepare plugin:
`fork-sync`) shows as "Fork Maintenance" — not "Passthrough" (which is the
`noop` gate archetype that also uses `rig-emit`).

---

## Worker builtins vs ConfigMap plugins

**Builtins** (shipped in the worker image):
- `noop` — always succeeds
- `rig-emit` — extracts RIG JSON (the machine-graph emitter; its CI publishing role retired with `arch.yml` in #1108 — the builtin stays for the `noop` smoke template)
- `wiki-lint` — validates wiki conventions (loaded in the image; its archetype retired with arch-sync — no template uses it until the wiki-maintenance successor)
- `git-push` — pushes commits

**ConfigMap plugins** (mounted from ConfigMaps via the chart's
`pluginConfigMaps` or `forkMaintenance.enabled` values):
- `fork-sync` — fork-maintenance sync engine (ConfigMap: `fork-maintenance-plugins`)
- `pr-fetch`, `pr-review`, `post-review` — PR review pipeline (ConfigMap: `harmostes-pr-review`)

The worker's `BuiltinResolver` resolves plugins as:
`/plugins/{configMap}/{name}.sh`
