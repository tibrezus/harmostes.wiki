# Event-Driven Worker Pool

> **Explanation** — why pub/sub replaced Job-per-run.

## Overview

harmostes uses an **event-driven worker pool** for workflow execution, replacing the legacy `batchv1.Job`-per-run model. The controller publishes trigger events to a Dapr pub/sub topic; a long-running worker pool subscribes and processes them. This eliminates pod bloat from accumulated completed/failed Jobs.

## Architecture

```
TRIGGER LAYER (event sources)
  Git webhooks ─────────────┐
  Flux GitRepository ───────┤──► Controller
  Cron timer ───────────────┘    validates + publishes CloudEvent
  Manual trigger (UI)             to Dapr pub/sub
                                        │
                                        ▼
EXECUTION LAYER (worker pool = DISPATCHER, ADR-0007)
  Worker Deployment (daprd sidecar)
    subscribes to harmostes-triggers
    validates each trigger through the Review-Ready Gate (in-process, ms)
    applies capacity (maxConcurrent live claims per workflow)
    creates Attempt (the claim) + Job (one pod per run) and ACKs in ms
    the Job pod runs `harmostes-worker run` with its own dapr sidecar,
      its own /workspace, and activeDeadlineSeconds = OneShotRunBound
    ACK on accepted dispatch / NACK on failure (at-least-once; the gate
      and claim state make redelivery idempotent)
```

## How It Works

### Trigger Publishing (Controller)

When a workflow is due (webhook, schedule, or spec change), the controller publishes the raw **TriggerEvent** JSON to the `harmostes-triggers` Dapr pub/sub topic. Dapr wraps it in a CloudEvent on delivery — the consumer receives `event.data = TriggerEvent`.

```json
{
  "workflow": "wiki-lint-harmostes",
  "namespace": "harmostes",
  "triggerType": "webhook",
  "revision": "abc123def456",
  "source": "main",
  "traceparent": "00-...",
  "attemptName": "attempt-wiki-lint-harmostes-xxx"
}
```

> **Why raw JSON, not a CloudEvent?** If the controller publishes a CloudEvent with `Content-Type: application/json`, Dapr treats it as raw data and wraps it in a **new** CloudEvent. The consumer then receives a double-wrapped event where `event.DataAs()` finds a nested CloudEvent, not the TriggerEvent. Publishing raw JSON avoids this — Dapr's wrapping is the only one.

### Trigger Consumption (Worker Pool)

The worker pool is a Kubernetes Deployment with a Dapr sidecar. On startup:

1. daprd calls `GET /dapr/subscribe` on the worker → discovers the `harmostes-triggers` subscription
2. When a trigger event arrives, daprd delivers it as a CloudEvent via `POST /triggers`
3. The worker parses the CloudEvent, extracts the TriggerEvent from `event.data`
4. **Gate → capacity → dispatch** (ADR-0007 phases 3-4): the dispatcher runs the Review-Ready Gate in-process, applies the workflow's `maxConcurrent` against live claims (Attempts), and creates the Attempt + Job. The run-scoped single-flight mutex is GONE — graphs run in Job pods, never in the pool. A create-section mutex + live-Job-per-Attempt check dedupes racing wakes.
5. Claims live on Attempt CRs (`status.review`): PR pointer, head SHA, horizon clock, dispatch marker, release state. `status.reviewReady` on the Workflow carries aggregates only.
6. On success: returns 200 (ACK — daprd removes from Redis Streams); waiting/standdown/at-capacity also ACK (the claim state is the durable queue)
7. On failure: returns 500 (NACK — daprd re-delivers; the gate is idempotent)

### Credential Injection

The consumer-exec'd one-shot worker inherits the pod's environment. The worker pool Deployment mounts the same secrets the controller injects into Job-based workers:

| Env Var | Secret | Key |
|---------|--------|-----|
| `HARMOSTES_GIT_TOKEN` | `harmostes-github-token` | `token` |
| `HARMOSTES_RZC_USERNAME` | `harmostes-rzc-token` | `username` |
| `HARMOSTES_RZC_PASSWORD` | `harmostes-rzc-token` | `password` |
| `LITELLM_URL` | `harmostes-litellm-token` | `url` |
| `LITELLM_API_KEY` | `harmostes-litellm-token` | `key` |

The `buildChildEnv()` function passes the parent environment through and adds the per-trigger fields (`HARMOSTES_WORKFLOW`, `HARMOSTES_NAMESPACE`, `HARMOSTES_SOURCE`, `HARMOSTES_ATTEMPT`, `HARMOSTES_TRACEPARENT`).

> **Per-user tokens**: not yet supported in pool mode. Workflows with a `spec.workspaceRepo.tokenRef` fall back to the shared cluster token. Phase 3 will carry per-user tokens in the TriggerEvent payload.

### At-Least-Once Delivery + Dedup

The pub/sub component is `pubsub.redis` (Redis Streams), which provides:
- **Message persistence**: messages survive pod restarts
- **Consumer groups**: multiple worker pods share the load
- **ACK-based consumption**: unacked messages are re-delivered

Dedup is handled by the Attempt CR lifecycle: each trigger carries an `attemptName`, and the worker checks whether the attempt already has a terminal status before re-processing.

## Dapr Components

| Component | Type | Purpose |
|-----------|------|---------|
| `pubsub` | `pubsub.redis` | Trigger queue (`harmostes-triggers` topic) + lifecycle events (`harmostes-events` topic) |
| `statestore` | `state.redis` | Session transcripts, state management |

## Configuration

### Chart Values

```yaml
workerPool:
  enabled: true           # enable the pub/sub worker pool
  replicas: 1             # fixed replica count (KEDA scale-to-zero in a follow-up)
  pubsubName: pubsub      # Dapr pub/sub component name
  topic: harmostes-triggers  # topic the controller publishes to
```

### Controller Flags

| Flag | Env Var | Default | Description |
|------|---------|---------|-------------|
| `--pubsub-triggers` | `HARMOSTES_PUBSUB_TRIGGERS` | `false` | Publish trigger events to Dapr pub/sub |
| `--trigger-topic` | `HARMOSTES_TRIGGER_TOPIC` | `harmostes-triggers` | Pub/sub topic for trigger events |

### Worker Consumer Env Vars

| Env Var | Default | Description |
|---------|---------|-------------|
| *(argv)* | — | The pool pod runs `harmostes-worker consumer`; per-run children and per-Attempt Jobs run `harmostes-worker run` (ADR-0007 phase 2) |
| `HARMOSTES_CONSUMER_PORT` | `8084` | HTTP server port (daprd calls this) |
| `HARMOSTES_PUBSUB_NAME` | `pubsub` | Dapr pub/sub component name |
| `HARMOSTES_TRIGGER_TOPIC` | `harmostes-triggers` | Topic to subscribe to |

## Benefits Over Jobs

| Metric | Jobs (legacy) | Pub/Sub Pool |
|--------|---------------|--------------|
| Dead pods when idle | 80+ | 0 (or 1 waiting) |
| Pod cleanup needed | TTL 3600s | None |
| Cold start | Full pod boot + skills clone | First scale-up only |
| Trigger latency | Poll interval (5 min) | Instant (webhook) |
| Max concurrent | 1 per workflow | Configurable (replicas) |

## Migration Phases

- **Phase 1** ✅: pub/sub publishing + consumer pool, running **in parallel** with Jobs. Opt-in via `workerPool.enabled`.
- **Phase 2** ✅: trigger pipeline verified end-to-end — events flow correctly, workers execute workflows (git auth, source revision, deterministic skip all working). Pod count dropped from 82 to 3.
- **Phase 3** ✅: **cutover complete** — the controller stops creating `batchv1.Job` objects when `PubSubTriggers` is enabled. Pub/sub is the only execution path. The legacy Job path is preserved behind `!PubSubTriggers` for rollback safety. Zero Jobs created, 3 pods stable.
- **Phase 4** (next): KEDA scale-to-zero (worker pool scales from 0 to N based on Redis Streams topic depth).

## See Also

- [Architecture](Architecture)
- [Webhook-Triggers](Webhook-Triggers)
- [Observability](Observability)
