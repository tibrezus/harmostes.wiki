# Design Principles

> **Explanation** — the guiding principles — why harmostes works the way it does.

The decisions that shape Harmostes. Each principle is an ADR-backed rule, not
a preference.

---

## 1. The Deterministic Orchestration Kernel never interprets

The controller reconciles Workflow CRs, schedules nodes, and advances state —
**it never calls an LLM**. All interpretation happens inside explicit
Non-Deterministic Nodes (typically the agent phase). The kernel treats agent
output as untrusted until a deterministic gate validates it.

> See [ADR-0001](./ADR-0001-graph-native-orchestration-kernel).

**Consequence:** The reconcile loop is fast, reproducible, and safe to retry.
A hallucination can never cause the controller to merge, deploy, or publish.

---

## 2. Graph-native, not phase-loop

A **Workflow** is fundamentally a directed graph of typed nodes. The
`prepare → agent → gate → deploy` shape is one common projection (supplied by
a [Gate Template](./Gate-Catalog)), not the execution model itself.

Graph-native workflows support branching, parallel execution, conditional
edges, and arbitrary topology — all validated by the kernel before any node
runs.

> See [Graph-Native Workflows](./Graph-Native-Workflows).

**Consequence:** You can express complex pipelines (parallel validation,
retry loops, conditional deploys) that a fixed phase loop cannot.

---

## 3. Gates are the organizing principle

A **Gate** is not just "one field among many" — it is the archetype that
determines the entire workflow structure. When you pick a gate, you get:

- A prepare plugin (produces the artifact)
- A skill (guides the agent)
- A gate plugin (validates the result)
- A deploy plugin (ships the output)

The gate catalog is the UI's source of truth for what workflows *are*.

> See [Gate Catalog](./Gate-Catalog).

**Consequence:** Creating a workflow is a one-decision process: pick the gate,
provide the target repo. The structure is determined automatically.

---

## 4. One execution system

Harmostes is the single execution engine for all workflows. There are no
CronJobs, no external schedulers, no parallel systems. Every workflow —
documentation sync, PR review, fork maintenance — runs through the same path:

```
Controller → Dapr pub/sub → Worker Pool → Pipeline → Lifecycle Events
```

**Consequence:** Every workflow is observable in the same UI, triggers the
same way (schedule or webhook), and produces the same telemetry.

---

## 5. Every Node emits a Node Result Envelope

All nodes — plugins, agents, gates, deploy steps — return the same universal
structured result. The kernel reads the envelope for control-flow, provenance,
and policy decisions. Node-specific detail lives inside a typed payload.

Claims (typed, reference-backed statements) inside the envelope have a
**trust class**: claims from non-deterministic nodes are *observed* until a
deterministic gate promotes them to *validated*.

> See [ADR-0004](./ADR-0004-node-result-envelope-and-claims).

**Consequence:** The kernel never trusts agent output on faith. "I pushed the
commit" is a claim that the gate must verify against the actual git ref.

---

## 6. Canonical Orchestration History

The authoritative timeline of a workflow's execution lives in Harmostes, not
scattered across external systems. The primary unit is an **Implementation
Attempt** — a reconciliation goal toward a target state, which may span
multiple workflow runs.

External artifacts (commits, PRs, wiki pages) are linked through
**Evidence References**, not duplicated.

> See [ADR-0005](./ADR-0005-canonical-orchestration-history).

**Consequence:** You can answer "what happened and why" without consulting
five different external systems.

---

## 7. External System Bindings, not "platforms"

A Workflow declares explicit **External System Bindings** — each pointing at a
specific surface (a repo, an issue tracker, a wiki) with an explicit role and
surface contract. The set of declared bindings defines the **Binding Authority
Boundary**: nodes may not expand it at runtime.

Nodes request **Surface Capabilities** (read, push, comment, verify); the
kernel enforces **Capability Policy** before execution.

> See [ADR-0003](./ADR-0003-external-system-bindings).

**Consequence:** A workflow cannot "discover" a new target at runtime and
start writing to it. Authority is declared up front.

---

## 8. Observable by default

Every workflow run produces:
- **OpenTelemetry traces** (root span: `harmostes.worker.run`, child spans per
  phase)
- **Dapr dependency spans** (client-side spans for state/pubsub calls)
- **Metrics** (token usage, durations, error rates)
- **Lifecycle events** (published to Dapr pub/sub, streamed to the UI)

All telemetry flows to SigNoz via OTLP. The UI provides real-time visibility
without a separate observability stack.

> See [Observability](./Observability) and [Observability Views](./Observability-Views).

**Consequence:** There is no "add observability later" step — it ships with
every workflow.

---

## 9. GitOps-native configuration

Workflows are declared as YAML and applied via Flux. The UI is read-only for
configuration (it can trigger and toggle, but structural changes are reverted
by Flux on the next reconcile). This keeps the cluster state reproducible and
auditable.

**Consequence:** The cluster is always reconstructable from the GitOps repo.
No configuration drift.

---

## 10. Privacy: sizes, not bodies

Telemetry emits **sizes only** (`message_chars`, `args_chars`,
`feedback_chars`), never raw prompt/feedback/tool-arg bodies. Secrets and
sensitive content cannot leak to SigNoz.

The **exception** is the UI's agent session viewer — it shows full agent
transcripts (messages, tool calls, responses) but only to the authenticated
owner, behind Authentik SSO.

**Consequence:** Telemetry is safe to share. Session transcripts are
owner-private.
