# Event-Driven Worker Pool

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
EXECUTION LAYER (worker pool)
  Worker Deployment (daprd sidecar)
    subscribes to harmostes-triggers
    consumes ONE event at a time (single-flight)
    execs /proc/self/exe in one-shot mode
    ACK on success / NACK on failure (at-least-once)
```

## How It Works

### Trigger Publishing (Controller)

When a workflow is due (webhook, schedule, or spec change), the controller publishes a CloudEvent to the `harmostes-triggers` Dapr pub/sub topic:

```json
{
  "type": "harmostes.trigger",
  "source": "harmostes-controller",
  "subject": "wiki-lint-harmostes",
  "data": {
    "workflow": "wiki-lint-harmostes",
    "namespace": "harmostes",
    "triggerType": "webhook",
    "revision": "abc123def456",
    "traceparent": "00-...",
    "attemptName": "attempt-wiki-lint-harmostes-xxx"
  }
}
```

### Trigger Consumption (Worker Pool)

The worker pool is a Kubernetes Deployment with a Dapr sidecar. On startup:

1. daprd calls `GET /dapr/subscribe` on the worker → discovers the `harmostes-triggers` subscription
2. When a trigger event arrives, daprd delivers it as `POST /triggers`
3. The worker parses the CloudEvent, extracts the workflow name
4. **Single-flight**: only one concurrent run per pod (mutex). If busy, returns 503 so daprd re-delivers to another pod or retries later
5. The worker execs `/proc/self/exe` in one-shot mode (process isolation per run)
6. On success: returns 200 (ACK — daprd removes from Redis Streams)
7. On failure: returns 500 (NACK — daprd re-delivers, at-least-once semantics)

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
| `HARMOSTES_CONSUMER_MODE` | (unset) | Set to `true` to start in consumer mode |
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

- **Phase 1** (current): pub/sub publishing + consumer pool, running **in parallel** with Jobs. Opt-in via `workerPool.enabled`.
- **Phase 2**: verify events flow correctly, workers pick them up, workflows complete
- **Phase 3**: cut over — stop creating Jobs, remove `batchv1` from controller
- **Phase 4**: cleanup + KEDA scale-to-zero

## See Also

- [Architecture](Architecture)
- [Webhook-Triggers](Webhook-Triggers)
- [Observability](Observability)
