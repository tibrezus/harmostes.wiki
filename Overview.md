# Overview

> **Explanation** — what harmostes is and for whom.

> ἁρμοστής — *one who fits things together.*

Harmostes is a **Kubernetes-native orchestration platform** for workflows that
combine deterministic operations with explicitly non-deterministic operations
such as agentic reasoning. Its core is a **graph-native workflow kernel**: a
deterministic orchestrator schedules typed nodes and advances state from their
recorded outputs, while all interpretation happens behind explicit node
boundaries and must be deterministically validated before it becomes
authoritative.

---

## The problem it solves

Most automation that involves an LLM today is either:

1. **All agent, all the time** — a prompt calls tools freely, including ones that
   publish, deploy, or merge. No deterministic gate sits between the LLM's
   output and the effect. A hallucination ships to production.

2. **All deterministic, no interpretation** — a CI pipeline that can't handle
   the fuzzy parts (merging conflict regions, updating docs to match code,
   reviewing a PR). Those parts stay manual.

Harmostes occupies the middle: **deterministic components do everything they
can before and after the LLM, and a deterministic gate must pass before anything
ships.** The LLM is never the first resort and never the last word.

---

## Core concepts (plain language)

### Workflows and Nodes

A **Workflow** is a graph of typed **Nodes** connected by edges. Each node does
one unit of work. The kernel schedules nodes in dependency order and advances
based on their recorded outputs.

The most common shape is the gate template — a standard graph that looks like
this:

```
prepare → agent → gate → deploy
```

1. **prepare** — a deterministic plugin produces an artifact (e.g. a code-graph
   RIG, a merged branch, a fetched PR). No LLM.
2. **agent** — the LLM does the interpretive work (update docs, resolve
   conflicts, review code). It commits its work in a warm session.
3. **gate** — a deterministic plugin validates the agent's output. If it fails,
   the gate's stderr is fed back to the same warm agent session; the agent
   fixes and the gate re-runs — up to `maxFixes` times.
4. **deploy** — a deterministic plugin publishes the green result (push to a
   wiki, merge a PR, tag a release).

This shape is a *template over the graph*, not the only option. Workflows can
have branches, parallel paths, fan-out, conditional edges, and arbitrary
topology. See [Graph-Native Workflows](./Graph-Native-Workflows).

### The deterministic kernel

The controller (the **Deterministic Orchestration Kernel**) never makes
interpretive decisions. It schedules nodes, records inputs and outputs,
evaluates edge conditions, and advances state. If a decision depends on
interpretation, it must happen inside a **Non-Deterministic Node** (the agent)
and produce an explicit output. This is what makes validation meaningful: the
kernel is a neutral umpire, not a co-conspirator.

### Node Result Envelopes and trust

Every node produces a **Node Result Envelope** — a universal structured result
with status, artifacts, outputs, and optional claims. Claims from
non-deterministic nodes (the agent) are **not authoritative until deterministic
validation promotes them.** A gate that succeeds can promote matching claims
from `observed` to `validated`. See
[ADR-0004](./ADR-0004-node-result-envelope-and-claims).

### Implementation Attempts

Harmostes tracks the **history of a specific implementation effort** across
multiple runs, not just a stream of individual runs. An **Implementation
Attempt** represents the kernel trying to achieve a specific objective
(documentation sync, PR review, fork sync) toward a **Targeted State** (a
specific revision or version). New triggers continue an existing attempt when
the objective identity is the same. See
[ADR-0005](./ADR-0005-canonical-orchestration-history).

### External System Bindings

A Workflow declares which external surfaces it may touch — repositories, issue
trackers, wikis — as **External System Bindings** with explicit surface
contracts and capability requests. The kernel enforces **Capability Policy**
before letting a node exercise a requested capability. Binding presence does not
imply blanket access. See [ADR-0003](./ADR-0003-external-system-bindings).

---

## What it looks like in practice

A documentation-sync workflow (the most common pattern):

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: platform-website
  namespace: harmostes
spec:
  source:
    kind: git
    repo: https://github.com/rezuscloud/platform-website.git
    branch: master
    language: go
  prepare:
    plugin: { name: pr-fetch }
    detect: changed
  agent:
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/pr-review/SKILL.md
    tools: [read, bash, edit, grep]
    taskTemplate: { name: pr-review, configMap: harmostes-tasks, key: pr-review.txt }
    gate: { plugin: { name: pr-review } }
    maxFixes: 1
  deploy:
    plugin: { name: post-review }
```

The controller watches this CR. On schedule or webhook trigger, it publishes a
TriggerEvent to Dapr pub/sub. The worker pool consumes it and runs the
pipeline: prepare → agent → gate → deploy. The result is recorded in the
Workflow status and the Attempt history.

> The example above is the **pr-review** gate archetype. Harmostes has three
live gate archetypes (wiki-lint retired with the arch-sync artifacts —
item 9, ADR-0028 §4) — see [Gate Catalog](./Gate-Catalog).
gates — see [Gate Catalog](./Gate-Catalog).

---

## Who is it for?

- **Platform teams** who want to automate documentation sync, PR review, or fork
  maintenance with LLM-assisted workflows that are validated before shipping.
- **Teams running multiple LLM workflows** that are tired of bespoke scripts
  for each one (the bespoke monitor → agent → gate → deploy loop, rewritten per
  project). Harmostes absorbs the loop; workflows become declarative CRs.
- **Anyone who wants the LLM to never be the last word** — where a deterministic
  gate always validates before anything is published.

---

## Where to go next

| If you want to... | Go to |
|---|---|
| Understand the design philosophy | [Design Principles](./Design-Principles) |
| Understand the components and execution model | [Architecture](./Architecture) |
| Install Harmostes and create your first workflow | [Getting Started](./Getting-Started) |
| See the full Workflow CRD field reference | [Workflow CRD Reference](./Workflow-CRD-Reference) |
| Understand the gate-centric model | [Gate Catalog](./Gate-Catalog) |
| Understand how a workflow runs end-to-end | [Execution Model](./Graph-Native-Workflows) |
| Understand fork maintenance | [Fork Maintenance](./Fork-Maintenance) |
| Understand the UI views | [Observability Views](./Observability) |
| Write a graph-native workflow | [Graph-Native Workflows](./Graph-Native-Workflows) |
| Understand every node type | [Node Type Reference](./Node-Type-Reference) |
| Write or use a plugin | [Plugins](./Plugins) |
| Set up webhook triggers | [Webhook Triggers](./Webhook-Triggers) |
| Understand observability | [Observability](./Observability) |
| Deploy via Helm + GitOps | [Deployment](./Deployment) |
| Manage credentials | [Credential Management](./Credential-Management) |
| Use the web UI | [Web UI & Multi-Tenancy](./Web-UI) |
| Read the architecture decisions | [ADRs](./Home#adrs-architecture-decisions) |
