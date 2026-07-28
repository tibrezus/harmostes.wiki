# ADR-0001 — Graph-native orchestration kernel with explicit non-deterministic node boundaries

Status: accepted

## Context

Harmostes combines deterministic operations with non-deterministic operations
(agentic reasoning, external judgment). The repository historically described a
fixed phase loop — `monitor → prepare → agent → gate → deploy → state` — but the
implementation had already drifted toward a graph model. We needed to pick the
canonical functional model before scaling the platform.

## Decision

Harmostes is a **graph-native orchestration kernel**. A **Workflow** is a graph
of typed **Nodes** and edges. The `prepare → agent → gate → deploy` loop and the
gate archetypes are *templates over the graph*, not the core model.

The kernel itself is a **Deterministic Orchestration Kernel**: it may schedule
nodes, record their inputs and outputs, evaluate rules, and advance workflow
state, but it may **not** make interpretive decisions. All non-determinism lives
behind an explicit **Execution Boundary** inside **Non-Deterministic Nodes**
(e.g. agent, human-approval). If a decision depends on interpretation or unstable
outside state, it must happen inside a node and produce an explicit durable
output.

## Considered options

- **Phase-first engine (rejected):** keep `prepare/agent/deploy` as the core
  model, treat graphs as a visualization. Rejected because it cannot model
  branches, parallel paths, approval gating, or cross-cutting deployment
  semantics cleanly, and it traps the docs behind a fixed shape the code had
  already outgrown.
- **Phase-first with smart controller (rejected):** let the controller itself
  call LLMs or branch on ad hoc observations during reconcile. Rejected because
  it destroys replay, audit, and the deterministic-kernel guarantee that makes
  validation meaningful.
- **Temporal/Dapr durable-replay model (not adopted as-is):** we adopt the
  *semantic contract* (deterministic orchestrator, non-deterministic activities)
  but express it as a graph kernel rather than as replayed orchestrator code.

## Consequences

- The fixed-loop documentation (`ARCHITECTURE.md`, `README.md`) describes only one
  possible graph shape and must be read as such.
- Gate templates become first-class *generators* of graph structure, not hard-coded phases.
- The kernel contract — "never think, only advance from recorded node outputs" —
  is the load-bearing invariant that all later ADRs build on.
