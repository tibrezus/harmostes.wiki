# Harmostes wiki

The canonical project glossary lives in [`CONTEXT.md`](../) in the repository.
This wiki holds the **ADRs** (why the architecture is shaped this way) plus
**legacy/reference docs** migrated out of the repo.

Bolded terms here are defined in `CONTEXT.md`.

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
- [Plugin Interface (legacy)](./Plugin-Interface--legacy) — the phase-based plugin invocation contract (env vars, exit codes, stdout JSON). Superseded as a result shape by ADR-0004 (Node Result Envelope); the invocation contract is still accurate for the legacy executor.
- [Design Note — Event-Driven Triggers](./Design-Note--Event-Driven-Triggers) — the webhook-trigger proposal. Implemented in v0.15.0; reframed by ADR-0005 (triggers as wake-ups for reconciliation toward a Targeted State).
