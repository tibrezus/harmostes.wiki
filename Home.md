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
in the repository. Bolded terms throughout this wiki are defined there.

---

## Start here

| Page | What it covers |
|---|---|
| [**Overview**](./Overview) | What Harmostes is, core concepts in plain language, who it's for |
| [**Getting Started**](./Getting-Started) | Install the chart, create your first workflow, verify it runs |
| [**Architecture**](./Architecture) | Components (controller, worker, UI, Dapr), execution model, data flow |

## Reference

| Page | What it covers |
|---|---|
| [**Workflow CRD Reference**](./Workflow-CRD-Reference) | Every field of the declarative Workflow spec |
| [**Graph-Native Workflows**](./Graph-Native-Workflows) | The graph model, nodes, edges, edge conditions |
| [**Node Type Reference**](./Node-Type-Reference) | All 9 node types with config schemas and examples |
| [**Plugins**](./Plugins) | The plugin contract, writing plugins, reference plugins |

## Guides

| Page | What it covers |
|---|---|
| [**Managing Workflows**](./Managing-Workflows) | **Start here** — create, deploy, trigger, monitor, and remove workflows (step-by-step) |
| [**Webhook Triggers**](./Webhook-Triggers) | Event-driven triggers (eliminate the 5-minute poll delay) |
| [**Event-Driven Worker Pool**](./Event-Driven-Worker-Pool) | Dapr pub/sub worker pool — replaces Job-per-run, eliminates pod bloat |
| [**Observability**](./Observability) | OTel traces, metrics, logs, SigNoz integration |
| [**Deployment**](./Deployment) | Helm chart values, GitOps (Flux), atomic release model |
| [**Web UI & Multi-Tenancy**](./Web-UI) | The web interface, Authentik SSO, per-user isolation |

## ADRs (current architecture)

Dependency-ordered. 0001 defines the execution model everything else assumes;
0005 depends on the authority model in 0003–0004.

- [ADR-0001 — Graph-native orchestration kernel](./ADR-0001-graph-native-orchestration-kernel)
- [ADR-0002 — Execution classes](./ADR-0002-execution-classes)
- [ADR-0003 — External System Bindings](./ADR-0003-external-system-bindings)
- [ADR-0004 — Node Result Envelope and Claims](./ADR-0004-node-result-envelope-and-claims)
- [ADR-0005 — Canonical Orchestration History](./ADR-0005-canonical-orchestration-history)

## Legacy & reference docs (migrated from the repo)

Kept for design history. Each is labelled with its status and which ADR
supersedes it.

- [Legacy Architecture — Phase Loop](./Legacy-Architecture--Phase-Loop) — the original `prepare → agent → gate → deploy` model. Superseded by ADR-0001; preserved as design history and migration context.
- [Plugin Interface (legacy)](./Plugin-Interface--legacy) — the phase-based plugin invocation contract. Superseded as a result shape by ADR-0004 (Node Result Envelope); the invocation contract is still accurate for the legacy executor.
- [Design Note — Event-Driven Triggers](./Design-Note--Event-Driven-Triggers) — the webhook-trigger proposal. Implemented in v0.15.0; see [Webhook Triggers](./Webhook-Triggers) for the current guide.

## External resources

- **[Canonical glossary (`CONTEXT.md`)](https://github.com/tibrezus/harmostes/blob/main/CONTEXT.md)** — the authoritative domain language
- **[Harmostes observability concept](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/concepts/harmostes-observability.md)** — detailed observability design (llm-wiki KB)
- **[OTLP observability deployment guide](https://github.com/rezuscloud/llm-wiki/blob/main/wiki/guides/otlp-observability-deployment.md)** — SigNoz + daprd setup (llm-wiki KB)
