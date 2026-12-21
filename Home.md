# Harmostes wiki

> ἁρμοστής — *one who fits things together.*

Harmostes is a **Kubernetes-native orchestration platform** for workflows that
combine deterministic operations with explicitly non-deterministic operations
such as agentic reasoning. Its core is a **graph-native workflow kernel**: a
deterministic orchestrator schedules typed nodes and advances state from their
recorded outputs, while all interpretation happens behind explicit node
boundaries and must be deterministically validated before it becomes
authoritative.

The canonical project glossary lives in [`CONTEXT.md`](https://github.com/tibrezus/harmostes/blob/main/CONTEXT.md)
in the repository.

---

This documentation follows the [Diátaxis framework](https://diataxis.fr/):
four modes, each serving a different need.

## Tutorials — learn by doing

Step-by-step guides that take you from zero to a working workflow.

| Page | What you'll learn |
|---|---|
| [**Getting Started**](./Getting-Started) | Install the chart, create your first workflow, trigger it, watch it run |
| [**Track a Fork**](./Tutorial-Track-a-Fork) | The fork-maintenance model hands-on: a mapping row, no-op, merge, conflict |

## How-to guides — solve a problem

Task-oriented recipes for specific goals.

| Page | What it covers |
|---|---|
| [**Managing Workflows**](./Managing-Workflows) | Create, deploy, trigger, monitor, and remove workflows (step-by-step) |
| [**Operate with the CLI**](./How-to-Operate-with-the-CLI) | Install and drive the fleet with the `harmostes` CLI — trigger, follow attempts, read logs |
| [**Connect Agents via MCP**](./How-to-Connect-Agents-via-MCP) | Serve the fleet to any MCP host (pi, …) — the ops core as tools |
| [**Webhook Triggers**](./Webhook-Triggers) | Event-driven triggers (eliminate the 5-minute poll delay) |
| [**Deployment**](./Deployment) | Helm chart values, GitOps (Flux), atomic release model |
| [**Credential Management**](./Credential-Management) | Secrets, Dapr secret store, per-user tokens, ExternalSecrets |
| [**Observability Setup**](./Observability) | OTel traces, metrics, logs, SigNoz integration |
| [**Web UI & Multi-Tenancy**](./Web-UI) | The web interface, Authentik SSO, per-user isolation |
| [**UI Design System**](./UI-Design-System) | The v2 operations-console principles — table-first, failed-first, copied from the orchestration canon |
| [**Cut a Stable Release**](./How-to-Cut-a-Stable-Release) | Tag → release.yml → artifacts (images, chart, CLI) |
| [**Pin Prod to a Stable Image**](./How-to-Pin-Prod-to-a-Stable-Image) | Take prod off the dev channel (and back) |
| [**Backport a Fix**](./How-to-Backport-a-Fix) | Carry an upstream fix onto the release row |
| [**Add a Fork Line**](./How-to-Add-a-Fork-Line) | New fork or next major — a row operation |
| [**Resolve a Sync Conflict**](./How-to-Resolve-a-Sync-Conflict) | Handle the needs-conflict-resolution PR |
| [**Run PR Review**](./How-to-Run-PR-Review) | Label a PR for the agent reviewer; read the verdict envelope |
| [**Update Documentation**](./How-to-Update-Documentation) | Edit this wiki; Diátaxis rules; per-workflow doc sets |
| [**Change a Configuration Value**](./How-to-Change-a-Configuration-Value) | Models, windows, timeouts, budgets — k8s-config MR, Flux rolls it; never the kernel |

## Reference — look it up

Technical description of the machinery. No instruction — just facts.

| Page | What it covers |
|---|---|
| [**Templates and Instances**](./Templates-and-Instances) | The two CRDs: WorkflowTemplate (logic + scope schema) ↔ Workflow (thin instance) — fields and merge semantics |
| [**Workflow CRD Reference**](./Workflow-CRD-Reference) | Every field of the Workflow spec (instance fields + declarative form) |
| [**CLI Reference**](./CLI-Reference) | Every `harmostes` command, flag, and exit code |
| [**MCP Tools Reference**](./MCP-Tools-Reference) | The eight tools served by `harmostes mcp` |
| [**Code Graph Coverage**](./Code-Graph-Coverage) | What the pinned `enola` extractor produces per language/framework, and the CI matrix that keeps the claim honest |
| [**WorkflowTemplate CRD**](./Graph-Native-Workflows) | The graph model, nodes, edges, edge conditions |
| [**Node Type Reference**](./Node-Type-Reference) | All node types with config schemas and examples |
| [**Plugins**](./Plugins) | The plugin contract, writing plugins, reference plugins |
| [**Gate Catalog**](./Gate-Catalog) | The gates (pr-review, fork-maintenance, noop; wiki-lint retired) and the graph-native gate node types |
| [**Observability Views**](./Observability) | The eight UI views — Map, Flows, Sessions, Attempts, Metrics, Live, Workflows, Templates |
| [**Execution Model**](./Graph-Native-Workflows) | How a workflow runs end-to-end: trigger → controller → pub/sub → worker → pipeline |
| [**Fork Registry**](./Fork-Registry) | Every fork's mapping table, transport, validation, images |
| [**Workflow Catalog**](./Workflow-Catalog) | Every workflow that exists, where it lives, how it fires |
| [**Configuration Contract**](./Configuration-Contract) | What is config (k8s-config) vs logic (kernel); mandatory parameters; decision log |
| [**Requirements — pr-review**](./Requirements-pr-review) | The immutable hard requirements the pr-review workflow must satisfy |

## Explanation — understand why

Discursive accounts that illuminate the design.

| Page | What it covers |
|---|---|
| [**How Harmostes Works**](./How-Harmostes-Works) | **Start here** — the complete model in one page: template → instance → UI, lifecycle, invariants |
| [**Overview**](./Overview) | What Harmostes is, core concepts in plain language, who it's for |
| [**Design Principles**](./Design-Principles) | The ten guiding principles — why harmostes works the way it does |
| [**Fork Maintenance**](./Fork-Maintenance) | The generic model: mapping table, invariant `ours ⊇ theirs`, row operations |
| [**PR Review**](./PR-Review-Workflow) | Why PR review is an agent behind gates, not a bot comment |
| [**Event-Driven Worker Pool**](./Event-Driven-Worker-Pool) | Why pub/sub replaced Job-per-run (the execution model evolution) |

## Per-workflow documentation map

Each workflow is documented across all applicable Diátaxis quadrants:

| Workflow | Tutorial | How-to | Reference | Explanation |
|---|---|---|---|---|
| fork-maintenance (self-hosted: forgejo) | [Track a Fork](./Tutorial-Track-a-Fork) | [Cut a release](./How-to-Cut-a-Stable-Release) · [Backport](./How-to-Backport-a-Fix) · [Add a line](./How-to-Add-a-Fork-Line) · [Resolve a conflict](./How-to-Resolve-a-Sync-Conflict) · [Pin prod](./How-to-Pin-Prod-to-a-Stable-Image) | [Fork Registry](./Fork-Registry) | [The model](./Fork-Maintenance) |
| fork-maintenance (engine: dapr, signoz, llama-cpp) | — | [Add a line](./How-to-Add-a-Fork-Line) · [Backport](./How-to-Backport-a-Fix) | [Fork Registry](./Fork-Registry) | [The model](./Fork-Maintenance) |
| pr-review | — | [Run PR Review](./How-to-Run-PR-Review) | [Gate Catalog](./Gate-Catalog) | [PR Review design](./PR-Review-Workflow) |
| wiki-maintenance | — | [Update docs](./How-to-Update-Documentation) | [Gate Catalog](./Gate-Catalog) | — |
| code-graph | — | — | [Node Types](./Node-Type-Reference) | — |
| all workflows | [Getting Started](./Getting-Started) | [Managing Workflows](./Managing-Workflows) | [Workflow Catalog](./Workflow-Catalog) · [CRD](./Workflow-CRD-Reference) | [Execution Model](./Graph-Native-Workflows) |

## ADRs — architecture decisions

Dependency-ordered. 0001 defines the execution model everything else assumes;
0005 depends on the authority model in 0003–0004.

_ADR policy (owner, 2026-12-13): amend existing ADRs; a new ADR number is created only for a genuinely new decision, never to record an increment of an existing one._

- [ADR-0001 — Graph-native orchestration kernel](./ADR-0001-graph-native-orchestration-kernel)
- [ADR-0002 — Execution classes](./ADR-0002-execution-classes)
- [ADR-0003 — External System Bindings](./ADR-0003-external-system-bindings)
- [ADR-0004 — Node Result Envelope and Claims](./ADR-0004-node-result-envelope-and-claims)
- [ADR-0005 — Canonical Orchestration History](./ADR-0005-canonical-orchestration-history)
- [ADR-0006 — Event-Armed Review-Ready Gate](./ADR-0006-Event-Armed-Review-Ready-Gate)
- [ADR-0007 — Job-Per-Attempt Concurrent Reviews](./ADR-0007-Job-Per-Attempt-Concurrent-Reviews)
- [ADR-0008 — Attempt-Scoped Resumption](./ADR-0008-Attempt-Scoped-Resumption)
- [ADR-0009 — Graph-First Agent Navigation](./ADR-0009-Graph-First-Agent-Navigation)
- [ADR-0010 — PR-Scoped Agent Sessions: Resume, Don't Rebuild](./ADR-0010-PR-Scoped-Agent-Sessions)
- [ADR-0011 — Helm-Chart-Owned Deployment](./ADR-0011-Helm-Chart-Owned-Deployment)
- [ADR-0012 — UI v3: Temporal-Chassis Console with Schema-Driven Projections](./ADR-0012-UI-v3-Temporal-Chassis-Console)
- [ADR-0013 — Event-Driven Condition Convergence](./ADR-0013-Event-Driven-Condition-Convergence)
- [ADR-0014 — Verdicts Are Advisory](./ADR-0014-Verdicts-Are-Advisory)
- [ADR-0013 — Event-Driven Condition Convergence](./ADR-0013-Event-Driven-Condition-Convergence)
- [ADR-0014 — Verdicts Are Advisory](./ADR-0014-Verdicts-Are-Advisory)
- [ADR-0015 — pi Runtime Version Pinning](./ADR-0015-pi-runtime-version-pinning)
- [ADR-0016 — The Review Context Compounds](./ADR-0016-Compounding-Review-Context)
- [ADR-0017 — The Pillar Walk Is Asynchronous](./ADR-0017-Asynchronous-Pillar-Scan)
- [ADR-0018 — The Pillar Checklist Is Owned by the Skill and Seeded by Machinery](./ADR-0018-The-Pillar-Checklist-Is-Seeded)
- [ADR-0019 — The Reviewer's Machinery Is the Reviewer's Tools](./ADR-0019-The-Reviewers-Machinery-Is-The-Reviewers-Tools)
- [ADR-0020 — Conventional-Commits Releases via release-please *(Amended 2026-11-01: patch-ONLY automatic cuts — feat ships as patch; minors are milestone closures via `Release-As`, owner-gated)*](./ADR-0020-Conventional-Commits-Releases-Via-Release-Please)
- [ADR-0021 — The Compound Is Served, Not Searched For](./ADR-0021-The-Compound-Is-Served-Not-Searched-For)
- [ADR-0011 — Helm-Chart-Owned Deployment *(Amended 2026-10-25: configuration is deployment-owned)*](./ADR-0011-Helm-Chart-Owned-Deployment)
- [ADR-0022 — The Lineage Carries the Trace, Not the Transcript](./ADR-0022-The-Lineage-Carries-The-Trace-Not-The-Transcript)
- [ADR-0023 — The Fleet Is Decode-Bound: Thinking Is a Bounded Budget](./ADR-0023-The-Fleet-Is-Decode-Bound-Thinking-Is-A-Bounded-Budget)
- [ADR-0024 — One Ops Core, Three Surfaces](./ADR-0024-One-Ops-Core-Three-Surfaces)
- [ADR-0025 — The Surface Is Generated From The Ops Registry](./ADR-0025-The-Surface-Is-Generated-From-The-Ops-Registry)
- [ADR-0026 — The MCP Surface Ships On The Industry's Distribution Rail](./ADR-0026-MCP-Distribution-Rail)
- [ADR-0027 — Fork Maintenance Via a Temp K8s Job / the component-localization hard requirement](./ADR-0027-Running-Fork-Maintenance-Via-A-Temp-K8s-Job)
- [ADR-0028 — The Knowledge System *(2026-12-14: kernel-embedded store, sealed machine/human domains, enola code graphs, Knowledge Scopes; amends ADR-0009/0021/0026)*](./ADR-0028-The-Knowledge-System)

## Legacy & reference docs

Kept for design history. Each is labelled with its status and which ADR
supersedes it.

- [Legacy Architecture — Phase Loop](./How-Harmostes-Works) — superseded by ADR-0001
- [Plugin Interface (legacy)](./Plugins) — superseded as a result shape by ADR-0004
- [Design Note — Event-Driven Triggers](./Webhook-Triggers) — implemented in v0.15.0
- [Observe-only UI contract (#290/#291)](./Web-UI) — superseded by [ADR-0012](./ADR-0012-UI-v3-Temporal-Chassis-Console) (accepted 2026-09-12, implementation gated on the `ui-v3` milestone)

## External resources

- **[Canonical glossary (`CONTEXT.md`)](https://github.com/tibrezus/harmostes/blob/main/CONTEXT.md)** — the authoritative domain language
- **[Harmostes observability concept](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/concepts/harmostes-observability.md)** — detailed observability design (llm-wiki KB)
- **[OTLP observability deployment guide](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/guides/otlp-observability-deployment.md)** — SigNoz + daprd setup (llm-wiki KB)
