# Architecture

The runtime components of Harmostes, how they interact, and the execution
model from trigger to deployment.

For the *why* behind these structural decisions, see
[Design Principles](./Design-Principles) and the
[ADRs](./Home#adrs-architecture-decisions).

For the step-by-step execution flow, see
[Execution Model](./Execution-Model).

---

## Components

```
  ┌──────────────────────────────────────────────────────────────────┐
  │                     Kubernetes cluster                          │
  │                                                                  │
  │  ┌──────────────┐                        ┌──────────────┐       │
  │  │  Controller   │─── pub/sub ──▶  ┌─────│  Worker Pool  │       │
  │  │  (always-on)  │    TriggerEvent │     │  (always-on)  │       │
  │  │               │                 │     │               │       │
  │  │ • reconcile   │                 │     │ • consume     │       │
  │  │ • schedule    │                 │     │ • prepare     │       │
  │  │ • webhook HTTP│                 │     │ • agent       │       │
  │  │ • track       │                 │     │ • gate        │       │
  │  │   attempts    │                 │     │ • deploy      │       │
  │  └──────────────┘                 │     │ • events      │       │
  │         │                         │     └───────┬───────┘       │
  │         │                         │             │ daprd         │
  │  ┌──────▼──────┐                   │     ┌───────▼───────┐       │
  │  │  UI Server   │◀── SSE ──────────┘     │   daprd       │       │
  │  │  (always-on) │     lifecycle events    │  (sidecar)    │       │
  │  │              │                        └───────┬───────┘       │
  │  │ • map        │                                │               │
  │  │ • flows      │                        ┌───────▼───────┐       │
  │  │ • sessions   │                        │  Conflict     │       │
  │  │ • attempts   │                        │  Resolver     │       │
  │  │ • metrics    │                        │  (fork-maint) │       │
  │  │ • live       │                        └───────────────┘       │
  │  └──────────────┘                                                │
  │                                                                  │
  │  ┌─────────────────────────────────────────────────────────────┐ │
  │  │                    Dapr fabric                               │ │
  │  │  pub/sub (triggers+events)    state (sessions, dedup)       │ │
  │  │                    backed by Valkey                          │ │
  │  └─────────────────────────────────────────────────────────────┘ │
  └──────────────────────────────────────────────────────────────────┘
```

---

## Controller (`harmostes-controller`)

A single always-on Deployment (controller-runtime Go controller). It is the
**Deterministic Orchestration Kernel**.

**Responsibilities:**
- **Reconciles** Workflow CRs on every change
- **Schedules** runs by publishing `TriggerEvent` CloudEvents to Dapr pub/sub
  (topic: `harmostes-triggers`)
- **Hosts the webhook HTTP server** (port 8082) for event-driven triggers with
  HMAC verification
- **Tracks Implementation Attempts** — resolves or creates the Attempt CR
- **Patches Workflow status** (last run, gate status)
- **Injects OTLP trace context** — stamps `HARMOSTES_TRACEPARENT` on the
  TriggerEvent so the worker continues the same distributed trace

The controller does **not** create Kubernetes Jobs, run agents, or interpret
output. It publishes, records, and advances.

> The controller does **not** carry a daprd sidecar — it publishes triggers
> via direct Dapr HTTP API calls.

---

## Worker Pool (`harmostes-worker-pool`)

A long-running Deployment that subscribes to the `harmostes-triggers` topic via
its daprd sidecar. When a `TriggerEvent` arrives:

1. **Single-flight check** — rejects concurrent runs of the same workflow
2. **Consumer-exec** — the consumer process exec's a one-shot worker that
   inherits the pod environment (credentials, Dapr, OTel)
3. **Pipeline execution** — runs the workflow's phases
4. **Lifecycle events** — publishes events to Dapr pub/sub for the UI

**Two execution paths:**
- **Declarative mode** (default): `spec.prepare` → `spec.agent` →
  `spec.deploy` via `worker.Run()`
- **Graph-native mode** (when `spec.graph` is set): executes typed nodes via
  the graph executor

The worker pool replaced the batchv1.Job-per-run model. Benefits: no pod
bloat, instant startup (no image pull per run), shared daprd sidecar, lower
resource overhead.

> See [Event-Driven Worker Pool](./Event-Driven-Worker-Pool).

---

## UI Server (`harmostes-ui`)

A Go HTTP server (HTMX + Alpine.js + Cytoscape.js — no React SPA). Provides
eight views:

| View | Purpose |
|------|---------|
| **Map** | Topology graph (Cytoscape.js) with live run status |
| **Flows** | Execution timeline (phase events) |
| **Sessions** | Agent conversation transcripts (from Dapr state) |
| **Attempts** | Agent execution history (Attempt CRs) |
| **Metrics** | Token usage analytics (from SigNoz) |
| **Live** | Real-time event stream (terminal-style SSE) |
| **Workflows** | Configuration catalog (grouped by gate) |
| **Templates** | Gate archetype catalog |

Authenticated via Authentik forward-auth. Each user sees only workflows
labeled `harmostes.dev/owner=<username>`.

> See [Observability Views](./Observability-Views) for the full reference.

---

## Conflict Resolver (`fork-conflict-resolver`)

An always-on Deployment specific to fork-maintenance. When `sync-fork.sh`
detects a conflict, it POSTs a `fork.conflict.needs-resolution` event directly
to this service's `/events` endpoint (direct HTTP, not Dapr pub/sub). The
resolver:
1. Spawns `resolve-conflict.sh` detached
2. Uses `pi` + the fork-maintenance skill to resolve the conflict
3. Re-validates and pushes the resolution

> See [Fork Maintenance](./Fork-Maintenance) for the full model.

---

## Dapr fabric

The deterministic event-system application layer:

| Building block | Backend | Purpose |
|---------------|---------|---------|
| **pub/sub** | Valkey (DB 3) | Triggers + lifecycle events |
| **state** | Valkey (DB 3) | Session transcripts, dedup |
| **secret store** | Kubernetes Secrets | Credential abstraction |

The controller publishes triggers; the worker pool consumes them. The UI
subscribes to lifecycle events via SSE. Session transcripts are written to
state by the worker and read by the UI.

---

## Execution model summary

```
  Trigger              Controller           Dapr pub/sub          Worker Pool
  ───────              ──────────           ────────────          ───────────
  schedule    ──▶      isDue?       ──▶     TriggerEvent  ──▶    consume event
  webhook             resolveAttempt       (CloudEvent)          single-flight check
                      publish trigger      + traceparent         exec one-shot worker
                                                                 prepare plugin
                                                                 agent (optional)
                                                                 gate (validate)
                                                                 deploy plugin
                                                                 publish events
                      ◀──                 lifecycle events  ──▶  record outcome
                      patch Workflow                             patch Attempt
                      record Attempt
```

For the detailed execution flow, see [Execution Model](./Execution-Model).

---

## Repository layout

```
CONTEXT.md              # canonical glossary — read first
README.md               # index (points to this wiki)
ARCHITECTURE.md         # pointer to this wiki page
api/v1alpha1/           # CRD Go types (Workflow, Pipeline, Attempt, Binding, …)
chart/                  # the Helm chart (controller, worker-pool, ui, crds)
cmd/                    # harmostes-{controller,worker,agent,ui} entrypoints
internal/               # controller, worker, agent, graph executor, ui, webhook,
                        #   dapr, observability, capability, claim, attempt
plugins/                # reference plugins (rig-emit, git-push, wiki-lint, …)
examples/               # example Workflow CRs
.agents/                # git submodule — agent skills (dev-workflow, fork-maintenance, …)
```

---

## See also

- [Execution Model](./Execution-Model) — detailed trigger-to-deployment flow
- [Design Principles](./Design-Principles) — the ten guiding principles
- [Overview](./Overview) — what Harmostes is, in plain language
- [ADRs](./Home#adrs-architecture-decisions) — architectural decisions
