# Architecture

This page describes the runtime components of Harmostes, how they interact, and
the execution model from trigger to deployment.

For the *why* behind these structural decisions, see the
[ADRs](./Home#adrs-current-architecture).

---

## Components

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                     Kubernetes cluster                          │
  │                                                                  │
  │  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     │
  │  │  Controller   │     │  Worker Job  │     │  UI Server   │     │
  │  │  (always-on)  │────▶│  (ephemeral) │     │  (always-on) │     │
  │  │               │     │              │     │              │     │
  │  │ • reconcile   │     │ • prepare    │     │ • workflows  │     │
  │  │ • schedule    │     │ • agent      │     │ • trigger    │     │
  │  │ • webhook HTTP│     │ • gate       │     │ • tokens     │     │
  │  │ • track       │     │ • deploy     │     │ • canvas     │     │
  │  │   attempts    │     │ • events     │     │ • logs       │     │
  │  └──────────────┘     └──────┬───────┘     └──────┬───────┘     │
  │         │                     │                    │             │
  │         │              ┌──────▼───────┐            │             │
  │         │              │   daprd      │            │             │
  │         │              │  (sidecar)   │            │             │
  │         │              └──────┬───────┘            │             │
  │         │                     │                    │             │
  │  ┌──────▼─────────────────────▼────────────────────▼──────┐     │
  │  │                    Dapr fabric                           │     │
  │  │     pub/sub (events)          state (skip/dedup)        │     │
  │  │                    backed by Valkey                      │     │
  │  └─────────────────────────────────────────────────────────┘     │
  │                                                                  │
  └──────────────────────────────────────────────────────────────────┘
```

### Controller (`harmostes-controller`)

A single always-on Deployment (controller-runtime Go controller). It is the
**Deterministic Orchestration Kernel**. Responsibilities:

- **Reconciles** Workflow CRs on every change (generation or status update).
- **Schedules** worker Jobs when a workflow is due (poll interval, schedule, or
  webhook trigger).
- **Hosts the webhook HTTP server** (port 8082) for event-driven triggers with
  HMAC signature verification (GitHub, GitLab, Forgejo).
- **Tracks Implementation Attempts** — resolves or creates the Attempt CR for
  each run, stamps it on the worker Job env.
- **Patches Workflow status** (last run, processed revision, gate status).
- **Injects OTLP trace context** — stamps a W3C traceparent on the worker Job
  env so the worker's root span is a child of the controller's reconcile span.

The controller does **not** run agents, interpret output, or make decisions. It
schedules, records, and advances.

### Worker (`harmostes-worker`)

An ephemeral Job launched by the controller per run. The worker executes the
workflow graph (or the declarative pipeline for legacy workflows). It carries a
**daprd sidecar** for pub/sub events and state checkpointing.

The worker has two execution paths:

1. **Declarative mode** (default, all production workflows): `spec.prepare` →
   `spec.agent` → `spec.deploy`. Uses the proven `worker.Run()` pipeline. See
   [Workflow CRD Reference](./Workflow-CRD-Reference).
2. **Graph-native mode** (when `spec.graph` is set): executes an explicit graph
   of typed nodes via the graph executor. See
   [Graph-Native Workflows](./Graph-Native-Workflows).

In both modes, the worker:
- Fetches the **workspace repo** (the repo it operates on) into a shared
  workdir.
- Runs **deterministic plugins** (prepare, gate, deploy) as subprocesses.
- Runs the **agent** via the harmostes RPC primitive (`pi --mode rpc`).
- Publishes **lifecycle events** via Dapr pub/sub (consumed by the UI for
  real-time canvas updates).
- Records **Attempt outcomes** (succeeded / failed) and **Node Result
  Envelopes**.

### UI Server (`harmostes-ui`)

A Go HTTP server providing a web interface for workflow management:

- **Workflow list** — grouped by gate archetype, showing status and last run.
- **Workflow detail** — run history, log viewer, action buttons (trigger,
  toggle, delete).
- **Canvas** — a visual graph editor (React Flow) for inspecting and creating
  workflows. For declarative workflows, the canvas is read-only (shows the
  compiled graph). For graph-native workflows, the canvas is editable. New
  workflows can be created directly on the canvas via `/workflows/new/canvas`.
- **Token management** — per-user git token secrets (write-only).
- **Live events** — SSE stream of lifecycle events from Dapr pub/sub.

Authenticated via [Authentik](https://goauthentik.io) forward-auth. Each user
sees only workflows labeled `harmostes.dev/owner=<their-username>`. See
[Web UI & Multi-Tenancy](./Web-UI).

### Dapr fabric

The **deterministic event-system application layer** surrounding the framework.
Two building blocks:

- **State store** (Valkey) — skip/dedup. The worker records the last processed
  artifact hash; the next run skips if nothing changed.
- **Pub/sub** (Valkey) — lifecycle events. The worker publishes node
  started/completed/failed events; the UI subscribes for real-time updates.

Backed by Valkey (Redis-compatible). Abstracted by Dapr — swap to NATS or
PostgreSQL by changing Component CRs, no code changes.

---

## Execution model

### Trigger → run → outcome

```
  Trigger                Controller              Worker Job
  ───────                ──────────              ──────────
  poll (5m)      ──▶     isDue?          ──▶     fetch workspace repo
  schedule (cron)        resolveAttempt          prepare plugin
  webhook (HTTP)         createWorkerJob         agent (LLM + gate loop)
                         stamp traceparent       gate (validate)
                         stamp attempt           deploy plugin
                                                publish events
                         ◀──        record outcome + envelopes
                         patch Workflow status
                         record Attempt outcome
```

### Scheduling

The controller reconciles every Workflow CR. A workflow is **due** when:

1. **No active Job** exists for it (safety: never double-schedule).
2. **Enough time has passed** since the last run (`pollInterval`, default 5m)
   OR a webhook trigger arrived with a new revision.

When due, the controller:
1. Resolves the Attempt (creates or finds an existing Attempt CR by objective
   identity).
2. Creates a worker Job with the workflow env, traceparent, and attempt name.
3. Stamps `LastRunAt` immediately (prevents rapid-fire rescheduling even if the
   worker crashes before patching status).

### The agent loop (inside the worker)

When the workflow has an agent step, the worker runs the harmostes RPC
primitive:

```
  ┌─── one warm pi RPC session ───────────────────────────────────┐
  │                                                                │
  │  pi --mode rpc  ──▶  agent does task, commits                  │
  │                         │                                      │
  │                    run gate plugin                             │
  │                         │                                      │
  │              ┌──── green? ────┐                                │
  │              │                │                                │
  │             yes               no                               │
  │              │                │                                │
  │       emit resolved     feed gate stderr back                  │
  │                         (SAME session, up to maxFixes)         │
  │                                │                               │
  │                         no fixes left                          │
  │                                │                               │
  │                         emit failed                            │
  └────────────────────────────────────────────────────────────────┘
```

The key insight: the agent keeps its context across gate retries. Instead of
restarting from scratch on each validation failure, the fix is a continuation of
one warm session — the agent remembers what it just did.

### Node Result Envelopes

Every finalized node (executed, capability-denied, or registry-error) produces
a synthesized **Node Result Envelope** recorded in the Attempt history. The
envelope carries the node's status, outputs, and any claims. Claims from
non-deterministic nodes start at trust class `observed` and can be promoted to
`validated` by a successful gate with a matching validation scope.

See [ADR-0004](./ADR-0004-node-result-envelope-and-claims).

---

## Repository layout

```
harmostes.py            # standalone RPC primitive (task → gate → feedback)
CONTEXT.md              # canonical glossary — read first
api/v1alpha1/           # CRD Go types (Workflow, Pipeline, Attempt, Binding, …)
chart/                  # the Helm chart (controller, worker, ui)
cmd/                    # harmostes-{controller,worker,agent,ui} entrypoints
internal/               # controller, worker, agent, graph executor, ui, webhook, dapr, observability
plugins/                # reference plugins (rig-emit, git-push, wiki-lint, …)
examples/               # example Workflow CRs
web/                    # the React SPA (canvas editor) — embedded in the UI binary
```

---

## See also

- [Overview](./Overview) — what Harmostes is, in plain language
- [Workflow CRD Reference](./Workflow-CRD-Reference) — declarative spec fields
- [Graph-Native Workflows](./Graph-Native-Workflows) — the graph model
- [ADRs](./Home#adrs-current-architecture) — the architectural decisions
- [Legacy Architecture — Phase Loop](./Legacy-Architecture--Phase-Loop) — design history
