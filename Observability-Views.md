# Observability Views

> **Reference** — the UI views and what each shows.

The harmostes UI provides 8 views, each with a distinct scope. This page
explains what each view shows, when it has data, and how they relate.

---

## The observability hierarchy

```
Workflows (configuration — declared as YAML)
  └── Flows (runs — every execution: trigger → prepare → agent → deploy)
        ├── Attempts (agent iterations — the claim→run→gate-feedback loop)
        │     └── Sessions (messages — agent transcripts, tool calls, tokens)
        └── Metrics (aggregate — token usage, cost, duration)
```

Each level zooms in: Flows shows runs, Attempts shows agent iterations within a
run, Sessions shows individual messages within an agent iteration.

---

## Views

### Map — System Topology

| | |
|---|---|
| **Level** | Topology |
| **What** | Interactive Cytoscape.js graph showing the selected workflow's compiled pipeline structure with live run status overlaid on each node |
| **When it has data** | Always — renders the pipeline graph from the workflow spec |
| **URL** | `/map?workflow=<name>` |

The Map shows the pipeline phases as nodes (prepare → agent → gate → deploy)
connected by edges. Node colors reflect the latest run status (green, red,
grey). For graph-native workflows, the full node topology is rendered.

### Flows — Execution Timeline

| | |
|---|---|
| **Level** | Run |
| **What** | A table of recent workflow run events: when each phase started, how long it took, and the outcome |
| **When it has data** | After any workflow run produces lifecycle events |
| **URL** | `/flows?workflow=<name>` |

Each row is one lifecycle event (node.started, node.completed, node.failed).
The Duration column shows phase timing. Historical events are loaded from
Attempt CRs; live events stream via SSE.

### Sessions — Agent Transcripts

| | |
|---|---|
| **Level** | Message |
| **What** | The agent's full conversation transcript: messages, tool calls, LLM responses, token counts |
| **When it has data** | **Only for agent-powered workflows** (agent.enabled ≠ false). Deterministic workflows (fork-maintenance) have no sessions. |
| **URL** | `/sessions?workflow=<name>` |

Sessions are read from Dapr state (the worker's `statestore` component). Each
session is keyed `{workflow}:{runID}:session`. The session viewer shows the
full content (owner-only, behind Authentik SSO).

> **Flows vs Sessions:** Flows shows the *run-level* timeline (which phases ran,
> when, how long). Sessions shows the *message-level* agent conversation (what
> the agent said, which tools it called, how it responded).

### Attempts — Agent Execution History

| | |
|---|---|
| **Level** | Agent iteration |
| **What** | The agent's iterative loop toward the gate objective: prepare output → agent work → gate validation → feedback → fix |
| **When it has data** | **Only for agent-powered workflows** with an agent gate. Multiple attempts per run when maxFixes > 1. |
| **URL** | `/attempts` |

An Attempt is the canonical history unit (ADR-0005). It tracks the
reconciliation goal toward a target state across multiple runs.

> **Flows vs Attempts:** Flows shows *phase events* (when did prepare start,
> when did gate finish). Attempts shows the *agent's iterative structure*
> (what objective, how many iterations, what feedback).

### Metrics — Token Analytics

| | |
|---|---|
| **Level** | Aggregate |
| **What** | Token usage histogram (input/output/cache tokens over time) from SigNoz |
| **When it has data** | **Only for agent-powered workflows** that have recently run. Deterministic workflows have no tokens. |
| **URL** | `/metrics?workflow=<name>` |

Metrics are fetched from the SigNoz Prometheus-compatible API
(`/api/v1/query_range`). The histogram shows stacked bars (input, output,
cache-read) per time bucket.

### Live — Real-time Event Stream

| | |
|---|---|
| **Level** | Real-time |
| **What** | Terminal-style SSE stream of all pipeline events as they happen |
| **When it has data** | During active runs |
| **URL** | `/live?workflow=<name>` |

Always rendered in dark mode (retro terminal aesthetic). Events appear in
real time via Server-Sent Events.

### Workflows — Configuration Catalog

| | |
|---|---|
| **Level** | Configuration |
| **What** | Read-only list of all Workflow CRs, grouped by gate archetype |
| **URL** | `/workflows` |

Shows each workflow's gate, schedule, last run, and status. Configuration
changes are GitOps-only (the UI can trigger and toggle, but structural changes
are reverted by Flux).

### Templates — the Template Registry

| | |
|---|---|
| **URL** | `/templates` |
| **Data** | WorkflowTemplate CRs (the single archetype registry) |

Each template shows its description, prepare/gate/deploy plugins, model and
skill, a mini pipeline preview, and — since the scope rework — the declared
`spec.scope` is what the creation form renders. This is where to check what
logic a new instance will inherit before creating it. Detail pages show
compiled pipeline graphs (via `CompileTemplate`, which delegates to
`CompileWorkflow` — one compiler, one defaults policy) and list the
instances using the template.

## Which views have data for deterministic workflows?

Fork-maintenance workflows (`agent.enabled: false`) produce data only for:

| View | Has data? | Why |
|------|-----------|-----|
| Map | ✅ | Pipeline graph is always available |
| Flows | ✅ | prepare/gate/deploy events exist |
| Live | ✅ | Real-time events during runs |
| Workflows | ✅ | Configuration always shown |
| Templates | ✅ | Templates always shown |
| Sessions | ❌ | No agent = no conversation |
| Attempts | ❌ | No agent = no iterative loop |
| Metrics | ❌ | No LLM = no tokens |

This is expected behavior, not a bug. The description banner on each view
explains why data may be absent.
