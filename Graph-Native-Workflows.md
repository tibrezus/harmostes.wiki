# Graph-Native Workflows

> **Reference** — the graph model — nodes, edges, conditions.

The declarative `prepare → agent → deploy` form (see
[Workflow CRD Reference](./Workflow-CRD-Reference)) is a shorthand for the most
common graph shape. When you need custom topology — branches, parallel paths,
conditional fan-out, deployment nodes — use the **graph-native form** by setting
`spec.graph`.

Both forms produce the same runtime: the declarative form compiles to a graph
internally. The graph-native form just lets you express arbitrary topology.

---

## When to use graph-native mode

| Use the declarative form when... | Use the graph-native form when... |
|---|---|
| Your workflow is the standard `prepare → agent → deploy` shape | You need branches, parallel paths, or conditional routing |
| You want a concise, readable YAML | You need deployment nodes (KubeVela, Flux) |
| All production workflows use this | You need Dapr state/pub/sub nodes inside the graph |
| | You want fine-grained control over edge conditions |

---

## The graph model

A graph is a set of **nodes** and **edges**:

```yaml
spec:
  graph:
    nodes:
      - id: prepare
        type: plugin
        config:
          name: rig-emit
      - id: agent
        type: agent
        config:
          model: litellm/zai/anthropic/glm-5.3-flash
          skill: /skills/wiki/SKILL.md
          task: "Update the architecture docs to match the code."
          tools: [read, bash, edit, grep]
          gate:
            plugin: { name: wiki-lint }
          maxFixes: 3
      - id: deploy
        type: plugin
        config:
          name: git-push
    edges:
      - from: prepare
        to: agent
        # when: omitted → default "green" (only traverse if prepare succeeded)
      - from: agent
        to: deploy
        # when: omitted → default "green" (only traverse if agent succeeded)
```

---

## Edge conditions

The `when` field on an edge controls traversal:

| `when` value | Traverse when... |
|---|---|
| *(omitted)* | **default: `green`** — the source node succeeded |
| `green` | The source node succeeded (status = green) |
| `failed` | The source node failed (status = failed) |
| `changed` | A branch node output `changed=true` |
| `always` | Always traverse, regardless of the source node's outcome |

> **Important:** The default (omitted `when`) means `green`, not `always`. If
> a node fails, downstream nodes with default edges will **not** execute. Use
> `when: always` explicitly only when you want unconditional traversal (e.g., a
> cleanup node that runs whether the previous node succeeded or failed).

This default was chosen because the most common intent is "only proceed on
success." The previous behavior (default = `always`) caused deploy nodes to run
even after agent failures.

---

## Node data flow

Nodes can access upstream node outputs via template expressions in their config.
The graph executor resolves `{{ nodes.<id>.outputs.<name> }}` expressions before
passing config to the node executor.

```yaml
nodes:
  - id: build
    type: plugin
    config:
      name: build-project
    outputs: [artifact-path]
  - id: deploy
    type: plugin
    config:
      name: deploy-artifact
      args: ["{{ nodes.build.outputs.artifact-path }}"]
```

The `inputs` available to each node include all outputs from upstream nodes
that have already executed (resolved by BFS traversal).

---

## Workflow context injection

Every node's environment (NodeEnv) is populated with the workflow context:

| Field | Source |
|---|---|
| `Workflow` | The Workflow CR name |
| `Namespace` | The namespace |
| `Workdir` | The shared working directory |
| `Source` | The resolved source ref/revision |
| `SourceURL` | The upstream source repo URL (`wf.spec.source.repo`) |
| `SourceBranch` | The upstream source branch (`wf.spec.source.branch`) |
| `Inputs` | Upstream node outputs (nodeID → outputs map) |

The worker injects these via the `WithWorkflowContext` option so that plugin
nodes receive `HARMOSTES_SOURCE_URL`, `HARMOSTES_WORKDIR`, and related env vars —
the same env vars the declarative worker path injects automatically.

---

## Branching example

A workflow that runs different deploy strategies based on a condition:

```yaml
spec:
  graph:
    nodes:
      - id: prepare
        type: plugin
        config: { name: rig-emit }
      - id: check-changed
        type: branch
        config:
          condition: "{{ eq (index .inputs \"prepare\").outputs.changed \"true\" }}"
      - id: agent
        type: agent
        config:
          model: litellm/zai/anthropic/glm-5.3-flash
          skill: /skills/wiki/SKILL.md
          task: "Update docs"
          gate: { plugin: { name: wiki-lint } }
      - id: deploy-full
        type: plugin
        config: { name: git-push }
      - id: deploy-skip
        type: plugin
        config: { name: noop }
    edges:
      - { from: prepare, to: check-changed }
      - { from: check-changed, to: agent, when: changed }
      - { from: check-changed, to: deploy-skip }
      - { from: agent, to: deploy-full }
```

---

## Deployment nodes example

Graph-native mode supports Kubernetes API nodes that act directly on the cluster
(no pod needed). This is useful for deployment workflows:

```yaml
spec:
  graph:
    nodes:
      - id: build
        type: plugin
        config: { name: build-image }
      - id: deploy-vela
        type: vela-app
        config:
          action: apply
          name: my-app
          namespace: production
          application:
            components:
              - name: api
                type: webservice
                properties:
                  image: "{{ nodes.build.outputs.image }}"
      - id: reconcile-flux
        type: flux-reconcile
        config:
          resource: helmrelease/my-app
          namespace: production
          wait: true
          timeout: 600s
    edges:
      - { from: build, to: deploy-vela }
      - { from: deploy-vela, to: reconcile-flux }
```

---

## Status patching

> **Known limitation:** Graph-native workflows currently do not patch
> `status.gateStatus`, `status.lastProcessedRevision`, or other Workflow status
> fields. Declarative workflows (the default) patch status via
> `worker.Run()`. Graph-native workflows execute correctly but the controller
> won't see the result in the Workflow status. This is tracked for a future
> improvement.

---

## See also

- [Node Type Reference](./Node-Type-Reference) — all node types with config schemas
- [Workflow CRD Reference](./Workflow-CRD-Reference) — the declarative form
- [ADR-0001](./ADR-0001-graph-native-orchestration-kernel) — the kernel decision
- [How Harmostes Works](./How-Harmostes-Works) — components and execution model

---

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
