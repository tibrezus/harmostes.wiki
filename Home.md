# Harmostes ADRs

Architecture Decision Records for harmostes. The canonical project glossary
lives in `CONTEXT.md` in the repository; these ADRs record *why* the architecture
is shaped the way it is.

The domain language is consolidated in [CONTEXT.md](../) (repo). If a term here
is bolded, it is defined there.

## Index

- [ADR-0001 — Graph-native orchestration kernel](./ADR-0001-graph-native-orchestration-kernel)
- [ADR-0002 — Execution classes](./ADR-0002-execution-classes)
- [ADR-0003 — External System Bindings](./ADR-0003-external-system-bindings)
- [ADR-0004 — Node Result Envelope and Claims](./ADR-0004-node-result-envelope-and-claims)
- [ADR-0005 — Canonical Orchestration History](./ADR-0005-canonical-orchestration-history)

## Read order

The ADRs are dependency-ordered. 0001 defines the execution model everything
else assumes; 0005 depends on the authority model established in 0003–0004.
