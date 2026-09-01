# ADR-0005 — Canonical Orchestration History

Status: accepted

## Context

A single implementation effort may span commits, issue comments, wiki edits,
reviews, and cluster state across multiple triggers, retries, and repair loops.
The user requirement was explicit: track the *history of a specific
implementation* across these systems, not just a stream of runs. If history is
inferred ad hoc by querying each external system, there is no stable
cross-surface audit trail.

## Decision

Harmostes maintains a **Canonical Orchestration History**. External systems keep
their native artifacts, but Harmostes is the authoritative cross-surface
execution timeline. External artifacts are linked into that history through
**Evidence References**.

The unit of history is an **Implementation Attempt**, not a **Workflow Run**. A
run is one execution episode inside an attempt; an attempt may contain many runs,
retries, repair loops, validations, and publications.

Every Implementation Attempt is anchored by an **Implementation Objective** with
a small canonical structure:
- **Objective Kind** (`documentation-sync`, `pr-review`, `fork-sync`,
  `deployment-change`, …),
- **Objective Subject** — one **Primary Subject** plus zero or more **Related
  Subjects** (each a bound object),
- **Desired Outcome** — the intended terminal result.

An Implementation Attempt is a **Reconciliation Goal toward a Targeted State**,
not merely event-handling. Triggers (webhooks, schedules, manual) are wake-ups;
runs keep happening until the targeted state is validated as achieved, superseded
by a new target state, or terminally failed.

New triggers **continue** an existing Implementation Attempt when the
**Objective Identity** remains the same. **Objective Identity** includes both the
subject and the **Targeted State** (revision, head SHA, release, desired spec
hash). Same subject, different targeted state → a distinct implementation
attempt.

## Considered options

- **History inferred ad hoc from external systems (rejected):** no stable
  cross-surface narrative; history fragments every time an external API changes.
- **Run-oriented history (rejected):** too low-level; retries, repair loops, and
  cross-surface publication break the "one story per change" requirement.
- **Attempt anchored by trigger (rejected):** fragments one implementation into
  many attempts; makes correlation heuristic.
- **Subject-only objective identity (rejected):** collapses distinct
  implementations of the same subject (different revisions/releases/specs) into
  one misleading attempt.
- **Attempt as event-driven reaction (rejected):** loses the reconciliation
  semantics and the clean completion rule (validated / superseded / terminally
  failed).

## Incremental arrival (amended by #297)

Before the first run finishes, the history is still authoritative but thin. The
ledger therefore accepts **incremental writes**: the worker records each node
result into `status.nodeResults` as its envelope is synthesized — not only at
attempt completion. Semantics:

- The ledger is keyed `(NodeID, RunID)`; appending a new key preserves retry
  history (one pod = one run = one envelope), replacing an existing key is
  idempotent (a re-delivered outcome upserts, never duplicates).
- `RecordRunOutcome` uses the same upsert path — completion is a write like any
  other, so the ledger cannot diverge from what arrived incrementally.
- Consumers (the run-detail timeline graph, live position) read the ledger
  directly and advance node-by-node; the graph stream accelerates freshness,
  never determines state.

## Consequences

- Harmostes is the system of orchestration record; it does not try to replace the
  native external systems it coordinates.
- The UI has a stable "case file" to render per implementation: objective,
  current state, runs, claims (with trust classes), evidence, final outcome.
- Objective identity is a load-bearing concept: it must be computed deterministically
  from kind + primary subject + targeted state so that dedup/merge across triggers
  is explicit, not heuristic.
- Completion is declarative: an attempt ends when its targeted state is
  validated, superseded, or terminally failed — not when the last run finishes.
