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
└── dapr.publish                        (controller — Dapr client span)
    └── daprd.delivery                  (daprd — the pub/sub hop)
        └── worker.trigger.dispatch     (worker pool — the wake's dispatch decision)
            └── graph.pipeline.run      (Job pod — child via traceparent)
                ├── graph.node.plugin   (prepare)
                ├── graph.node.agent
                │   ├── agent.task      (turn 1 — message SIZE only, never the body)
                │   │   ├── read        (tool spans, named by the tool)
                │   │   ├── bash
                │   │   └── edit
                │   ├── gate.shell / gate.evaluate  (deterministic gate — failed)
                │   ├── agent.feedback#1 (feedback turn)
                │   │   └── edit
                │   └── gate.evaluate   (green)
                ├── graph.node.dapr-publish (Dapr client span)
                │   └── daprd.runtime.publish (daprd — child of client span)
                └── graph.node.plugin   (deploy)
```

### Cross-pod trace propagation

An event-armed wake crosses three pods, and each hop must carry the context or
the trace breaks in the middle:

1. The **controller** stamps a W3C traceparent on the trigger event it
   publishes (`publishTrigger`), and Dapr propagates it to the delivery.
2. The **worker pool** (the consumer) extracts the delivery's `traceparent`
   and opens `worker.trigger.dispatch` under it — the span that owns the wake
  's decision: the gate sweep, the capacity check, the Attempt mint, the Job
   create. It then stamps **its own** traceparent on the dispatched Job env
   (`HARMOSTES_TRACEPARENT`), so the run nests under the hop that decided it
   rather than skipping straight to the controller (#928).
3. The **Job pod** extracts that env var (`ContextWithTraceparent`) and its
   root span becomes a child of the dispatch span.

Parent selection on the consumer is: the delivery header, then the payload
stamp (used when the message arrives with no header — published outside Dapr,
or an older sidecar), then nothing. The fallback matters because the consumer
pod may be running with telemetry disabled (`OTEL_EXPORTER_OTLP_ENDPOINT`
unset); in that case its span records nothing and the inherited context is
passed through unchanged, so the run never loses a link the controller already
established. Nothing is ever fabricated: with no context anywhere, the dispatch
is simply the trace root.

The fast-poll reconciliation floor (#556) has no delivery to nest under, so
each pass opens `worker.fast-poll.sweep` as its root and its dispatches nest
under it — one trace per pass instead of orphaned dispatches.

### Which pods can export at all

A traceparent only produces a trace where a **collector** exists. The endpoint
is one chart decision — `observability.otlpEndpoint` (+ `otlpInsecure`) — and it
reaches every telemetry-bearing process from that single source:

| Process | How the endpoint arrives | Effect if absent |
|---|---|---|
| Controller Deployment | rendered container env (`observability.enabled`) | `observability.Init` is a no-op — no reconcile spans |
| Worker pool Deployment | rendered container env | no dispatch spans, and the pool's own logs lose `trace_id`/`span_id` |
| Attempt Job pod | **forwarded by the dispatcher** (#943): parsed once in `DispatchConfigFromEnv`, carried through `JobParams` into `BuildJob`'s env | the run's spans are created against otel's no-op provider — the trace ends at `worker.trigger.dispatch`, one hop short of the work |
| Plugin/agent child processes | inherited (`extraEnv = os.Environ()`) | plugin self-telemetry (Phase 6b) is inert |

The forwarding is deliberately **not** routed through `jobEnvAllowlist`: that
list's contract is credentials plus the LLM endpoint, and everything on it is
re-screened by the fail-closed `spawnSafeEnv` set for armed review sessions.
A collector address carries no secret material, so forcing it through the
credential channel would require justifying a non-credential in a
credentials-only filter — the config channel is the honest one.

An unset endpoint is the inert default: no env is emitted and the Job renders
byte-identical. The pair is rendered as one contract (the insecure flag rides
with the endpoint, as `false` when explicitly unset) so the SDK's TLS default is
decided explicitly rather than inherited from daprd's sidecar annotation.

**Transport security is one knob, everywhere.** `observability.otlpInsecure` is
rendered on every pod — controller, worker pool, UI, daprd config (`isSecure:
not otlpInsecure`) — and the dispatcher forwards the pool's value to every
Attempt Job, sidecar annotation included. A literal `true` on any of those
sites would split a TLS-collector fleet across two protocols: the exporter
connects plain gRPC while the collector expects TLS, and the trace simply never
arrives.

The flag is read through **one helper**, `observability.InsecureFromEnv`, used by
every binary and by the dispatcher. Its grammar is the OTel SDK's own —
`otlptracegrpc`'s `WithBool` is `strings.EqualFold(v, "true")`, so `True`/`TRUE`
are insecure but `1` is **not**. Anything outside `true`/`false` fails fast at
boot rather than silently defaulting to secure. Two parsers of one env var is how
one fleet ends up speaking two protocols: the pool's exporter reads `1` as secure
while a helper reading it as insecure stamps `true` on every Attempt Job.
CI asserts both shapes of the rendered decision — the container env **and** the
`dapr.io/env` sidecar annotation — for `otlpInsecure: false` and `true`.
CI asserts both knob paths render their documented value.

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
| Model name (`litellm/zai/anthropic/glm-5.3-flash`) | API key, response body |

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

- [How Harmostes Works](./How-Harmostes-Works) — how telemetry fits into the component model
- [Deployment](./Deployment) — configuring observability in the Helm chart
- [Concept: Harmostes Observability](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/concepts/harmostes-observability.md) — detailed design (in the llm-wiki KB)
- [Guide: OTLP Observability Deployment](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/guides/otlp-observability-deployment.md) — deployment guide (in the llm-wiki KB)

---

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
