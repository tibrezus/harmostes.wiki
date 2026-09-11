# How Harmostes Works

> **Explanation** — the complete model in one page: what a workflow is, how
> it comes to exist, how it runs, and how you observe it. This is the page
> that ties the others together; each section links out to the deep dive.

---

## The one-paragraph version

Harmostes is a Kubernetes-native orchestration platform for workflows that
combine deterministic operations with agentic reasoning. A **workflow** is a
typed graph of nodes (`prepare → agent → gate → deploy` is the common shape)
where deterministic plugins do everything they can, an LLM does the
interpretive work, and a **deterministic gate** must pass before anything
ships. Workflows are created **only in the UI** by instantiating a reusable
**template**; the controller triggers them on schedule/webhook/git events via
Dapr pub/sub; the worker pool executes the graph; everything lands in the
**Attempt** history you can browse.

---

## The three layers: template → instance → surface

Everything about workflow authoring follows from one separation:

| Layer | What it holds | Where it lives | Who changes it |
|---|---|---|---|
| **WorkflowTemplate** | The pipeline **shape**: gate, prepare/agent/deploy plugins, skill, task template, model — **plus its declared instance-config scope** (`spec.scope`: name/kind/label/default), which the UI creation form renders and the instance `config` stores | k8s-config `platform/harmostes/workflow-templates.yaml` (Flux-managed) | Operators, via MR |
| **Workflow (instance)** | The **scope**: which repos, which label, what schedule, whose it is | In-cluster only, created via the UI | Anyone, via `/workflows/new` |
| **UI** | The **surface**: creation, triggering, toggling, deletion, and all observability | `harmostes-ui` (Authentik-authenticated) | Product code (kernel PRs) |

A workflow instance is deliberately **thin**. Its CR stores three things:

```yaml
spec:
  templateRef: pr-review        # the shape
  source: { kind: schedule, schedule: "*/10 * * * *" }   # the trigger
  config: { label: needs-review, repos: ["tibrezus/harmostes"] }  # the scope
```

Nothing else. The pipeline shape lives in exactly one place — the template —
and is resolved at every point of use (field-level contract:
[Templates and Instances](./Templates-and-Instances)):

- **The worker** resolves `templateRef` at run start
  (`ApplyTemplateDefaults`: field-wise overlay, instance-set fields win,
  `spec.config` overlays `prepare.config`), so every trigger path executes
  the merged spec.
- **The UI** resolves it for rendering (list grouping, detail pipeline, the
  graph API), so you always see the real node structure, never the bare CR.

This is the reuse story of the platform: **N workflows over M templates**,
where adding a workflow costs seconds (a form) and improving a pipeline shape
fixes every instance at once. Templates define the logic; instances apply
configuration on top; the creation form and stored `config` follow the
template's own scope declaration — so templates are the single archetype
registry (the UI reads everything from the CRs; there is no hardcoded catalog).

CRDs are single-sourced too: Flux applies `chart/crds/` **from the kernel
repo** (`harmostes-crds` GitRepository + Kustomization, `prune: false`), so
the tree that ships the schema is the tree that applies it — the hand-copied
CRD YAML is gone and cannot drift again.

### The creation invariant

> **Workflows are created in the harmostes UI and nowhere else.**
>
> **Status (2026-09-12):** the UI creation path was pruned by #291
> (observe-only contract). Since then the sanctioned path is **GitOps**:
> thin instances (owner-labeled) adopted into `k8s-config` after the #348
> live-drift incident. [ADR-0012](./ADR-0012-UI-v3-Temporal-Chassis-Console)
> returns creation to the UI (milestone `ui-v3`) — this section describes
> that target, not the deployed state.

The reason is not aesthetics — it is ownership. The UI stamps the
`harmostes.dev/owner` label from your authenticated identity
(`StampOwnerLabel`, server-set, anti-spoofed). Every read surface in the UI is
owner-scoped. Therefore: **a workflow created through the UI is visible to
its creator by construction**, and a mechanism that could produce workflows
nobody can see must not exist. The GitOps/YAML creation path was dismantled
precisely because it violated this (it produced an invisible workflow). There
is no `kubectl apply` path, no `workflows/` directory in GitOps, no example
CRs in the repo. If it isn't visible in the UI, it must not exist.

---

## The lifecycle

### 1. Existence (UI)

1. An operator maintains templates in k8s-config (MR → Flux). Templates are
   the reusable gate archetypes: `pr-review`, `wiki-lint`, `fork-maintenance`,
   `noop`.
2. A user opens **Workflows → New Workflow**, picks a template, and supplies
   name (convention `{gate}-{targetSlug}`), schedule, and scope
   (repos/label/wiki).
3. The UI creates the thin CR with the owner label stamped from the session.
   The workflow immediately appears in the creator's list.

### 2. Trigger (controller)

The controller watches Workflow CRs. When one is due — schedule cron fired,
webhook matched, git revision changed, or the UI's **Trigger** button set the
`trigger-revision` annotation — it publishes a `TriggerEvent` to the Dapr
pub/sub topic (`harmostes-triggers`). No Job is created; the event *is* the
scheduling. See [Event-Driven Worker Pool](./Event-Driven-Worker-Pool).

### 3. Execution (worker pool)

An always-on worker pod subscribes to the topic, consumes the event, and
execs a one-shot worker process. The worker:

1. Fetches the Workflow CR and **resolves `templateRef`** into the effective
   spec.
2. Compiles the spec (declarative or graph-native) into the node graph.
3. Runs nodes in dependency order:
   - **prepare** (plugin) — deterministic artifact: fetch the PR, extract the
     code graph, merge the branch. `detect: changed` skips no-op runs.
   - **agent** (LLM) — the interpretive step, running the template's skill
     with the task text from the ConfigMap. Tools are allowlisted; the agent
     works in a recorded session.
   - **gate** (plugin) — deterministic validation of the agent's output. On
     failure the stderr becomes feedback **into the same warm session**; the
     agent fixes and the gate re-runs, up to `maxFixes`.
   - **deploy** (plugin) — publishes the green result: post the review, push
     the wiki, merge the PR.
4. Records a **Node Result Envelope** per node and updates the **Attempt** CR
   (the canonical orchestration history — [ADR-0005](./ADR-0005-canonical-orchestration-history)).

Execution properties: single-flight per pod, at-least-once delivery via
Redis Streams, zero Job bloat. Deep dive: [Execution Model](./Graph-Native-Workflows).

### 4. Observation (UI, always)

Everything the run produced is queryable **in the UI**:

- **Map** — the topology graph with live status (Cytoscape; renders the
  merged template shape for thin instances)
- **Flows** — the execution timeline
- **Sessions** — the agent's full conversation transcript (from Dapr state)
- **Attempts** — the canonical history with per-node envelopes
- **Metrics** — token usage, durations, cost (SigNoz)

Observability is not a bolt-on: attempts are the source of truth the UI
reads, sessions are recorded by the worker during the run, and traces/logs/
metrics flow through OTel into SigNoz. See
[Observability Views](./Observability).

---

## What is deliberately *not* part of the model

| Mechanism | Status | Why |
|---|---|---|
| GitOps/YAML workflow creation (`workflows/` dir, `kubectl apply`) | **Dismantled** | Could create workflows invisible in the UI (owner never stamped) — violates the creation invariant |
| Directly writing Workflow CRs (scripts, controllers, examples) | **Forbidden** | Same violation; the UI is the only surface that stamps ownership |
| Duplicating a template's spec into an instance ("fat" instances) | **Rejected** | Pipeline shape would live in N places and drift; templates are the single source |
| Standing fork-maintenance engine workflows | **Retired for forgejo** | Fork sync is self-hosted (`sync.yml` in the fork repo) — a deliberate transport decision; the engine remains for manual/legacy defs |

---

## Where to go next

- **Operate**: [Managing Workflows](./Managing-Workflows) — the step-by-step
- **Understand the machinery**: [Architecture](./Architecture) ·
  [Execution Model](./Graph-Native-Workflows)
- **Why it looks like this**: [Design Principles](./Design-Principles) ·
  [ADRs](./Home#adrs-architecture-decisions)
- **Fields**: [Workflow CRD Reference](./Workflow-CRD-Reference) ·
  [Gate Catalog](./Gate-Catalog)
