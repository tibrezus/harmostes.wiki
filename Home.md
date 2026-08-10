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

## How-to guides — solve a problem

Task-oriented recipes for specific goals.

| Page | What it covers |
|---|---|
| [**Managing Workflows**](./Managing-Workflows) | Create, deploy, trigger, monitor, and remove workflows (step-by-step) |
| [**Webhook Triggers**](./Webhook-Triggers) | Event-driven triggers (eliminate the 5-minute poll delay) |
| [**Deployment**](./Deployment) | Helm chart values, GitOps (Flux), atomic release model |
| [**Credential Management**](./Credential-Management) | Secrets, Dapr secret store, per-user tokens, ExternalSecrets |
| [**Observability Setup**](./Observability) | OTel traces, metrics, logs, SigNoz integration |
| [**Web UI & Multi-Tenancy**](./Web-UI) | The web interface, Authentik SSO, per-user isolation |

## Reference — look it up

Technical description of the machinery. No instruction — just facts.

| Page | What it covers |
|---|---|
| [**Workflow CRD Reference**](./Workflow-CRD-Reference) | Every field of the declarative Workflow spec |
| [**WorkflowTemplate CRD**](./Graph-Native-Workflows) | The graph model, nodes, edges, edge conditions |
| [**Node Type Reference**](./Node-Type-Reference) | All node types with config schemas and examples |
| [**Plugins**](./Plugins) | The plugin contract, writing plugins, reference plugins |
| [**Gate Catalog**](./Gate-Catalog) | The four gates (wiki-lint, pr-review, fork-maintenance, noop) and their structure |
| [**Observability Views**](./Observability-Views) | The eight UI views — Map, Flows, Sessions, Attempts, Metrics, Live, Workflows, Templates |
| [**Execution Model**](./Execution-Model) | How a workflow runs end-to-end: trigger → controller → pub/sub → worker → pipeline |

## Explanation — understand why

Discursive accounts that illuminate the design.

| Page | What it covers |
|---|---|
| [**Overview**](./Overview) | What Harmostes is, core concepts in plain language, who it's for |
| [**Architecture**](./Architecture) | Components (controller, worker, UI, Dapr), execution model, data flow |
| [**Design Principles**](./Design-Principles) | The ten guiding principles — why harmostes works the way it does |
| [**Fork Maintenance**](./Fork-Maintenance) | The fork-maintenance execution model: sync engine, conflict resolution, auto-merge |
| [**Event-Driven Worker Pool**](./Event-Driven-Worker-Pool) | Why pub/sub replaced Job-per-run (the execution model evolution) |

## ADRs — architecture decisions

Dependency-ordered. 0001 defines the execution model everything else assumes;
0005 depends on the authority model in 0003–0004.

- [ADR-0001 — Graph-native orchestration kernel](./ADR-0001-graph-native-orchestration-kernel)
- [ADR-0002 — Execution classes](./ADR-0002-execution-classes)
- [ADR-0003 — External System Bindings](./ADR-0003-external-system-bindings)
- [ADR-0004 — Node Result Envelope and Claims](./ADR-0004-node-result-envelope-and-claims)
- [ADR-0005 — Canonical Orchestration History](./ADR-0005-canonical-orchestration-history)

## Legacy & reference docs

Kept for design history. Each is labelled with its status and which ADR
supersedes it.

- [Legacy Architecture — Phase Loop](./Legacy-Architecture--Phase-Loop) — superseded by ADR-0001
- [Plugin Interface (legacy)](./Plugin-Interface--legacy) — superseded as a result shape by ADR-0004
- [Design Note — Event-Driven Triggers](./Design-Note--Event-Driven-Triggers) — implemented in v0.15.0

## External resources

- **[Canonical glossary (`CONTEXT.md`)](https://github.com/tibrezus/harmostes/blob/main/CONTEXT.md)** — the authoritative domain language
- **[Harmostes observability concept](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/concepts/harmostes-observability.md)** — detailed observability design (llm-wiki KB)
- **[OTLP observability deployment guide](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/guides/otlp-observability-deployment.md)** — SigNoz + daprd setup (llm-wiki KB)
