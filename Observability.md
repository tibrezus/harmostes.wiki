# Observability

> **How-to** — set up traces, metrics, logs, SigNoz integration.

Harmostes is fully observable through OpenTelemetry (OTLP). Traces, metrics, and
structured logs flow from the controller, worker, and UI into a single
observability backend (SigNoz in production).

---

## Overview

```
  Controller ──┐
               ├──▶ OTel SDK ──▶ OTLP (gRPC) ──▶ SigNoz Collector ──▶ ClickHouse
  Worker     ──┤                                                         │
  UI        ──┘                                                         │
                                                                        ▼
  daprd sidecar ──▶ OTLP bridge ──▶ ──────────────────────────▶ SigNoz UI
  (worker pods)                                                         │
                                                                        ▼
  Prometheus ── scrape daprd :9090 ───────────────────────────▶ SigNoz UI
```

Three telemetry signals:

| Signal | Source | Transport |
|---|---|---|
| **Traces** | Controller reconcile spans, worker pipeline spans, agent loop spans, Dapr client spans | OTLP push (SDK) |
| **Metrics** | `harmostes_*` (agent turns, tool calls, gate attempts, durations) + `dapr_*` (runtime) | OTLP push (SDK) + Prometheus scrape |
| **Logs** | Structured JSON logger (slog) | OTLP push (SDK) |

---

## Trace structure

A typical workflow run produces this trace tree:

```
harmostes.controller.reconcile          (controller — root)
└── harmostes.worker.run                (worker — child via traceparent)
    ├── node prepare                    (worker — plugin span)
    │   └── plugin execution
    ├── node agent                      (worker — agent span)
    │   ├── agent.turn #1
    │   │   ├── tool: read
    │   │   ├── tool: bash
    │   │   └── tool: edit
    │   ├── gate attempt #1             (failed)
    │   ├── agent.turn #2 (feedback)
    │   │   └── tool: edit
    │   └── gate attempt #2             (green)
    ├── dapr.publish                    (worker — Dapr client span)
    └── node deploy                     (worker — plugin span)
        └── daprd.runtime.publish       (daprd — child of client span)
```

### Cross-pod trace propagation

The controller stamps a **W3C traceparent** on the worker Job env
(`HARMOSTES_TRACEPARENT`). The worker's root span is a **child** of the
controller's reconcile span, so the entire workflow run appears as one
continuous trace across pods.

### Dapr client spans

The worker emits a client span for every Dapr call (publish, state get/set).
These carry:
- `rpcSystem = dapr`
- `rpc.method = publish | state/get | state/set`
- The store/topic name
- Error status

The daprd runtime span appears as a **child** of this client span, so you can
see both the harmostes-side call and the daprd-side execution in one trace.

---

## Metrics

### Harmostes application metrics

All metrics use the `harmostes_` prefix and are exported via OTLP:

| Metric | Type | Labels | Description |
|---|---|---|---|
| `harmostes_agent_turns_total` | counter | workflow, model | Total agent turns across all runs |
| `harmostes_agent_tool_calls_total` | counter | workflow, tool | Total tool calls by the agent |
| `harmostes_agent_gate_attempts` | counter | workflow, outcome | Gate attempts (green/failed) |
| `harmostes_agent_seconds` | histogram | workflow | Agent execution duration |
| `harmostes_reconcile_seconds` | histogram | workflow | Controller reconcile duration |

### Dapr runtime metrics

The daprd sidecar exposes `dapr_*` runtime metrics (latency, throughput, error
rate) on port 9090, scraped by the `prometheus/dapr` receiver:

| Metric | Description |
|---|---|
| `dapr_http_server_latency_bucket` | daprd HTTP handler latency |
| `dapr_http_server_resp_count_total` | Response count by status code |
| `dapr_component_loaded` | Component load events |

---

## Privacy (by design)

Telemetry emits **sizes only**, never raw content. This is a hard design
constraint — secrets and prompt bodies can never leak to the observability
backend:

| What is emitted | What is NOT emitted |
|---|---|
| `message_chars` (prompt length) | The prompt text |
| `args_chars` (tool args length) | The tool arguments |
| `feedback_chars` (gate feedback length) | The gate feedback text |
| Tool name (`read`, `bash`, `edit`) | Tool output |
| Model name (`litellm/zai/glm-4.7`) | API key, response body |

Additionally, the worker applies **defense-in-depth credential redaction** at all
output choke points (logs, fatal errors, attempt outcomes). Any string matching
the pattern `https://user:password@host` is stripped to `https://host` before
it reaches any output.

---

## Configuration

Observability is configured in the Helm chart values:

```yaml
observability:
  enabled: true
  daprdImage: ghcr.io/rezuscloud/daprd:otel-metrics-latest-amd64
  otlpEndpoint: signoz-otel-collector.signoz.svc.cluster.local:4317
  otlpInsecure: true           # cluster-internal collector uses plain gRPC
  samplingRate: "0.5"          # Dapr tracing sample fraction
  controllerSidecar: false     # controller doesn't need daprd (direct HTTP webhooks)
```

### Forked daprd

Harmostes uses a **forked daprd** (`rezuscloud/dapr`) that exports metrics,
logs, and traces via a unified `spec.observability.otel` OTLP push block, instead
of the stock daprd's separate tracing/metrics/log configurations. This is
deployed per-pod via `dapr.io/sidecar-image`.

To disable observability and fall back to stock daprd:

```yaml
observability:
  enabled: false
```

---

## Environment variables

The worker and controller read these from env (set by the chart):

| Variable | Description |
|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP collector endpoint (e.g. `signoz-otel-collector.signoz.svc:4317`) |
| `OTEL_EXPORTER_OTLP_INSECURE` | `true` for cluster-internal collectors (plain gRPC) |
| `OTEL_SERVICE_NAME` | `harmostes-controller`, `harmostes-worker`, or `harmostes-ui` |
| `HARMOSTES_TRACEPARENT` | W3C trace context injected by the controller for cross-pod tracing |
| `HARMOSTES_RUN_NAME` | Job name (via downward API) — used for run identity in Attempt history |
| `HARMOSTES_ATTEMPT` | Attempt CR name — worker records outcomes against this |

---

## Viewing telemetry

### SigNoz

If you're using SigNoz:

```bash
# Port-forward the SigNoz UI
kubectl port-forward svc/signoz -n signoz 8088:8088

# Open http://localhost:8088
```

The production deployment includes a pre-built "Harmostes" dashboard with panels
for agent turns, tool calls, gate outcomes, reconcile duration, and Dapr
dependency health.

### Querying traces

Use the SigNoz API (or ClickHouse directly) to find workflow runs:

```sql
-- Find all failed agent runs in the last hour
SELECT trace_id, attrs['workflow'] AS workflow,
       attrs['harmostes.agent.status'] AS status,
       duration_nano / 1e9 AS duration_s
FROM signoz_traces
WHERE service_name = 'harmostes-worker'
  AND attrs['harmostes.agent.status'] = 'failed'
  AND timestamp > now() - INTERVAL 1 HOUR
ORDER BY timestamp DESC
```

---

## See also

- [Architecture](./Architecture) — how telemetry fits into the component model
- [Deployment](./Deployment) — configuring observability in the Helm chart
- [Concept: Harmostes Observability](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/concepts/harmostes-observability.md) — detailed design (in the llm-wiki KB)
- [Guide: OTLP Observability Deployment](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/guides/otlp-observability-deployment.md) — deployment guide (in the llm-wiki KB)
