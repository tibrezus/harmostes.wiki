# ADR-0028: The Knowledge System

**Status:** Accepted (2026-12-14)
**Decides:** harmostes gains a knowledge & context subsystem — a machine-domain Knowledge Store (facts, Code Graphs, recall) sealed from human writes, a minimal human Wiki layer, and a one-way mirror between them. The platform is promoted from workflow orchestrator to universal agentic tool.
**Evidence:** #1076 (design issue: decision stack, cognee feature mapping, implementation plan) — outcome of a design-grilling session, 2026-12-14. Reference designs studied: cognee (`topoteretes/cognee`, incl. enola), Zep/Graphiti, Mem0, GraphRAG.

## Context

Knowledge management lives outside the runtime today: `llm-wiki-core` (a submodule-propagated tooling module — schemas, lint CI, bootstrap, RIG extractor, agent skill) serves two wiki instances (GitHub, Codeberg) whose machine-side artifacts (`rig.db`, `model.c4`, qmd index) are stitched together by convention. Serving to agents is tool-by-tool (qmd here, rig there); there is no conflict machinery, no cross-scope recall, and propagation is hand-run. The retired GitOps controller (WikiMap CRD, CronJob reconcile) left its auto-update loop "to be reimplemented cleanly later" — this ADR is that clean reimplementation: what was a bespoke controller is now workflows.

The industry converged on the same lesson from the other side (Graphiti's invalidated-not-deleted, cognee's human-resolved conflicts, Mem0's consolidation): compiled knowledge beats retrieval over raw text, provenance is mandatory, and derived structure must trace to durable sources. harmostes' own model already carries the hard parts: claims that are non-authoritative until deterministic validation (ADR-0004), event-armed execution (ADR-0006), attempt-scoped everything (ADR-0007/0008/0010), and an ops core that generates its surfaces (ADR-0024/0025/0026).

## Decision

### 1. Two sealed domains, one lever

- **Machine domain — the Knowledge Store**: facts, claims, Code Graphs, recall indexes. **Fully autonomous. Humans never write it, never resolve its conflicts, never act in its queues.** The UI observes it (what the store believes and why) read-only.
- **Human domain — the Wiki**: minimal, high-level, cross-project prose. The **system of record for the human layer**. Written by humans directly and maintained agent-direct per the llm-wiki founding pattern (agent on one side, Obsidian on the other); git history and human review-after are the safety net. Pages stay thin because the maintenance task text says so — policy in the briefing, not a gate. The store **never writes** the wiki.
- **The lever**: a human corrects knowledge by **editing the wiki page** (and steering agents via the `harmostes knowledge` CLI). Import picks it up; the store adapts. Human authority flows through the wiki into the store, asynchronously, with no human operating the machine layer.

### 2. The store is kernel-embedded and boring on purpose

- **One SQLite file per Knowledge Scope** on PVC (`modernc.org/sqlite`, pure Go — the kernel's first database, and deliberately the only one): typed tables for entities/relations/facts/claims, **FTS5** for lexical search, a small in-process vector set (scoped cosine — see §3). Graph traversal via recursive CTEs. Precedent: rig.db.
- **`KnowledgeScope` is a CRD** (everything here is): spec = description, storage ref, Authentik group ACLs (read/write/resolve/administer), binding-style write grants for workflow templates (Capability Policy, internalized). Status = entity/fact counts, last ingest.
- **No native engines.** cognee's defaults (Kuzu/Ladybug graph, LanceDB vector) validate the *shape* — embedded, file-per-scope, zero servers — and its own code documents the tax: platform-specific wheel pins, segfault workarounds, `ladybug_migrate`, Redis lock paths and subprocess proxies for multi-process access, `lancedb`↔`pylance` lockstep. Ladybug has no Go client at all; Kuzu/LanceDB Go bindings are cgo/FFI. harmostes' topology (one writer worker, reads through the kernel API) is single-writer SQLite's ideal shape — no lock machinery to port.

### 3. Wiki-as-ontology ingestion; vectors are scoped

- The wiki repo is a **serialized knowledge graph**: directories are the ontology (entities/concepts/guides/reference), wikilinks/See-Also are edges, frontmatter is attributes, `index.md` is the catalog. Ingestion is **deterministic structural import** (file → node, link → edge, frontmatter → attribute) — no LLM, millisecond re-imports, exact.
- **LLM enrichment is strictly additive**: embeddings + contradiction detection, scoped to **new-source-vs-established** — never between the wiki's own redundant variants (an index line vs its page is a wiki convention, not a conflict). Extraction emits *claims*: non-authoritative until deterministic validation (ADR-0004).
- **Vectors cover page prose + entity descriptions only — never code symbols.** Symbol recall is graph-query-first (ADR-0009); this keeps the vector tier tiny and the "served, not searched" discipline intact (ADR-0021, amended).
- Loaders v1: **markdown + JSON** (the `raw/` layer is markdown-first: 61 `.md` + 9 `.json` today, zero PDFs/images). PDF/image loaders deferred until a real source demands them. Presort ships as dedupe/version triage; PII detection is out of scope v1.

### 4. Code graphs: enola; static architecture artifacts die

- **enola** (`enola-labs/enola`, Go, deterministic, no LLM) replaces RIG generation as the code-graph producer; its `format_version` contract discipline (additive vocabulary; refuse unknown generations) is ported verbatim into the snapshot reader. Cluster mode links cross-repo (frontend call ↔ backend route). Snapshots are keyed repo+SHA in the store; delta reloads ride existing changed-detection.
- **Removed**: `Architecture.md`, `model.c4`, rig.db-as-shipped-artifact, `arch-sync`, rig.db package publishing. Architecture renders from the store in the UI.
- The rig navigation **contract survives, the substrate changes** (see ADR-0009 amendment).

### 5. Machine resolution policy (no human adjudication)

1. **Trust classes**: claims imported from wiki pages carry human authority by origin and outrank agent-enriched claims. Within a class, newer provenance wins (source date / page revision).
2. **Never delete** (Graphiti's rule): the losing claim stays, annotated `superseded by <claim, provenance>`; retrieval surfaces the winner and mentions the loser. Every adjudication is recorded — which sources, which rule, why — visible as history, not as a queue.
3. **Ambiguity escalates by surfacing, not by waiting**: same-class ties or non-adjudicable contradictions hand *both* claims to the consuming agent with provenance; the store records what was served. Disagreement with a store conclusion is corrected through the lever (§1), not through the machine domain.

### 6. Serving and steering

- **MCP** (ADR-0026 rail, registry-generated per ADR-0025): `knowledge.query` (auto-routed hybrid recall), `graph.query` (code graphs, SHA-pinned), `wiki.read`. The router is a small deterministic classifier kernel-side.
- **UI**: Knowledge views in the console language — scopes table, entity dossiers (facts + provenance + sources), adjudication history, ingestion attempts, architecture views. Read-only on the machine domain.
- **CLI**: `harmostes knowledge …` verbs — the human steering instrument alongside wiki edits.
- All of it is **workflows** — ingestion, validation, enrichment, adjudication, publishing run as templates in `templates/` (wiki-maintenance, code-graph, knowledge-ingest, wiki-report). Provenance is free: every store mutation records the attempt, node, and input SHA that produced it — a fact's lineage is its Attempt's evidence chain (ADR-0005/0016). Crash semantics are ADR-0007/0008's, not new machinery.

### 7. Rejected alternatives (with reasons)

- **cognee-the-platform as dependency/sidecar** — a second orchestration-and-storage platform; the exact consolidation this ADR removes. Cognee is the reference design; enola is the only artifact adopted wholesale.
- **Chunk-as-truth RAG over wiki markdown** — flattens a serialized knowledge graph into prose and re-derives a worse one; phantom conflicts from intentional wiki redundancy; provenance dead-ends at the projection.
- **Postgres/pgvector** — the kernel's first external database; breaks the embedded-decision. SQLite's scale envelope (hundreds of pages, dozens of graphs per scope) is not a compromise at this fleet size.
- **Bidirectional store↔wiki reconcile** (two doors, Human Revision ceremony, prose-PR proposals, publish landing correlation) — machinery for a coupling that does not exist under the sealed-domain model. Deleted at design review; the mirror is one-way.
- **Human conflict resolution in the store** — contradicts the sealed machine domain; replaced by the machine resolution policy (§5) and the lever.

## Consequences

- **Expected:** agents finally query the compiled knowledge instead of grepping it (`knowledge.query` + `graph.query`); the wikis shed their machine-side features and shrink to thin human pointers; propagation and maintenance become workflows with attempt history; cross-scope recall exists for the first time.
- **The kernel gains its first database** — the PVC/velero backup story covers it; per-scope files make teardown and export trivial (`scp` a scope).
- **Migration** is phased in #1076 (store → code graphs → wiki ingestion → serving → llm-wiki-core retirement); project CIs stop publishing rig packages; wiki CI shrinks to formatting-only.
- **Config discipline** (ADR-0011 three-tier) applies to every store decision value: embedder, chunk sizes, routing thresholds, budgets — k8s-config decides, chart carries empty defaults + `required`.

**Relates:** ADR-0004 (claims/trust classes — extended, not amended), ADR-0005/0016 (history/evidence = provenance), ADR-0006 (event-armed arming), ADR-0007/0008/0010 (attempt semantics), **ADR-0009 (amended: substrate)**, ADR-0011 (config tier), **ADR-0021 (amended: recall layer)**, ADR-0023 (bounded budgets — dry-run costing on enrichment), ADR-0024/0025 (ops core, generated surfaces), **ADR-0026 (amended: knowledge tools)**.
