# Execution Model

> **Reference** — how a workflow runs end-to-end, step by step.

How a workflow runs end-to-end: from trigger to deployment, through the
worker pool, with full observability.

---

## Overview

```
 ┌──────────┐     ┌───────────────┐     ┌─────────────┐     ┌──────────┐
 │ Trigger  │────▶│   Controller  │────▶│  Dapr       │────▶│  Worker  │
 │ (cron/   │     │  (reconcile)  │     │  pub/sub    │     │  Pool    │
 │  webhook)│     │               │     │             │     │          │
 └──────────┘     └───────────────┘     └─────────────┘     └────┬─────┘
                                                                │
                       ┌────────────────────────────────────────┘
                       ▼
                  ┌─────────────────────────────────┐
                  │         Pipeline                │
                  │                                 │
                  │  prepare → agent → gate → deploy│
                  │                                 │
                  │  (each phase = a node)          │
                  └────────────┬────────────────────┘
                               │
                  ┌────────────▼────────────────┐
                  │    Lifecycle Events          │
                  │  (published to Dapr pub/sub) │
                  │  → UI Live stream            │
                  │  → Attempt tracking          │
                  │  → Trace spans               │
                  └─────────────────────────────┘
```

---

## Trigger

A workflow starts in one of two ways:

### Schedule (cron)

The controller reconciles Workflow CRs on a poll interval (default 5m). For
workflows with `source.kind: schedule`, the controller checks if enough time
has elapsed since the last run and publishes a `TriggerEvent`.

### Webhook

The controller exposes `POST /webhook/{workflow-name}` (port 8082, routed
externally via `harmostes.rezus.cloud/webhook/*`). An external system
(GitHub, GitLab, Forgejo) pushes a webhook. The controller verifies the
HMAC signature using a per-workflow secret, then publishes a `TriggerEvent`.

Webhook-only workflows (`source.kind: webhook`) **never trigger on schedule**
— they wait exclusively for push events. This is the trigger model for
fork-maintenance: a GitHub Action on the fork repo keeps a mirror branch in
sync with the upstream, and the push webhook fires only when upstream
actually changes.

> See [Webhook Triggers](./Webhook-Triggers) and
> [Fork Maintenance](./Fork-Maintenance) for setup and architecture.

---

## Controller → pub/sub

The controller does **not** create Kubernetes Jobs. Instead, it publishes a
CloudEvent to the Dapr `harmostes-triggers` topic:

```json
{
  "source": "harmostes-controller",
  "type": "harmostes.trigger",
  "data": {
    "workflow": "fork-maintenance-forgejo",
    "trigger_type": "schedule",
    "revision": "abc123",
    "traceparent": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
  }
}
```

The `traceparent` field carries the OpenTelemetry trace context so the worker
continues the same distributed trace.

---

## Worker Pool

A long-running Deployment (replica count configurable) subscribes to the
`harmostes-triggers` topic via its daprd sidecar. When a `TriggerEvent`
arrives:

1. **Single-flight check** — if a workflow already has a run in progress, the
   event is rejected (logged as `concurrent run rejected`).
2. **Environment setup** — the consumer-exec'd one-shot worker inherits the pod
   environment (credentials, Dapr endpoint, OTel endpoint).
3. **Pipeline execution** — the worker runs the workflow's pipeline.

> The worker pool replaced the batchv1.Job-per-run model (Phase 3). See
> [Event-Driven Worker Pool](./Event-Driven-Worker-Pool).

---

## Pipeline execution

The worker executes the workflow spec's phases in order. Each phase is a node
in the pipeline graph:

### prepare

Runs the prepare plugin (e.g., `fork-sync`, `rig-emit`, `pr-fetch`). The
plugin produces an artifact and outputs a
[PluginResult JSON](./Plugins#pluginresult-json).

If the artifact hasn't changed (`detect: changed`), the pipeline short-circuits
— no agent, no gate, no deploy.

### agent (optional)

If `agent.enabled` is not `false`, the worker invokes `pi` (the pi.dev agent
runtime) with:
- The model from `spec.agent.model`
- The skill from `spec.agent.skill` (e.g., `/skills/fork-maintenance/SKILL.md`)
- The task text from the named ConfigMap
- The prepare artifact as input

The agent runs in RPC mode, streaming messages and tool calls. The session
transcript is written to Dapr state for the UI's session viewer.

> **Deterministic-only workflows** (like fork-maintenance) set
> `agent.enabled: false`. The prepare plugin handles everything; no LLM is
> invoked.

### gate

Runs the gate plugin (e.g., `wiki-lint`, `noop`). The gate validates the
agent's output:

- **Exit 0** — green. Claims promoted to *validated*. Proceed to deploy.
- **Exit 1** — failed. Feedback is fed back to the agent for another attempt
  (up to `maxFixes`). After exhausting fixes, the pipeline fails.

### deploy

Runs the deploy plugin (e.g., `git-push`, `noop`). Ships the result: pushes
commits, merges PRs, tags releases.

---

## Lifecycle events

Throughout execution, the worker publishes events to Dapr pub/sub:

| Event | When | Payload |
|-------|------|---------|
| `pipeline.started` | Pipeline begins | workflow, run ID |
| `node.started` | Each phase starts | node name |
| `node.completed` | Each phase finishes | duration, result |
| `node.failed` | A phase fails | error, feedback |
| `pipeline.completed` | Pipeline finishes | status, summary |

These events are consumed by:
- **UI Live view** — real-time terminal stream
- **UI Flows view** — historical execution timeline
- **Attempt tracker** — updates the Attempt CR's status

---

## Observability

Every run produces:

| Signal | What | Where |
|--------|------|-------|
| **Traces** | Root span `harmostes.worker.run` + child spans per phase | SigNoz via OTLP |
| **Metrics** | Token usage (input/output/cache), phase durations | SigNoz via OTLP |
| **Logs** | Structured JSON logs with trace correlation | SigNoz via OTLP |
| **Events** | Lifecycle events on Dapr pub/sub | UI (Flows, Live) |
| **Session** | Agent transcript (messages, tool calls) | Dapr state (UI session viewer) |

> See [Observability](./Observability) for the full setup guide.

---

## Fork-maintenance today

Fork maintenance is **deterministic-only** and runs mostly *outside* the
platform now: forgejo sync is self-hosted (`sync.yml` in the fork repo —
merge, validate, push on a nightly cron; conflicts open a
needs-conflict-resolution PR). The in-cluster engine remains for manual and
legacy defs and exits with a self-hosted pointer when a def has moved.

When a `fork-maintenance` workflow *does* run, it is prepare-heavy and
agent/gate `noop`: no sessions, no token metrics — no LLM is invoked.

> See [Fork Maintenance](./Fork-Maintenance) for the full model.
