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

### Subject derivation (2026-12-08 amendment, #1005)

The subject derives from the **same seam the gate and the workspace plugin
read** — the instance's scope config (`spec.config.repos[]` for the review
class; `spec.config.fork`, the fork-definition name, for fork-maintenance) —
with the explicit `spec.source.repo` / `spec.source.fork` fields kept as
overrides. Config entries are carried **verbatim** so the subject matches the
gate's `repoInScope` comparison byte-for-byte. The template's `spec.source`
is the template-repo locator, a different concept, and is never a subject.
Derivation runs on the **template-resolved** spec (controller included), and
`spec.config.fork` forces the `fork-sync` kind on thin instances. An instance
with no derivable identifier yields an empty subject — the console renders
that honestly as "unattributed". (Before the amendment every Attempt CR in
the fleet minted with an empty primary subject; fork attempts additionally
minted as `documentation-sync`.)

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


## Amendment — status compaction: tail window + counters (#289, PR #310)

The canonical history on the Attempt CR is bounded. Deterministic classes
(one attempt per objective identity, kept forever) grow `runs`,
`nodeResults`, and `evidence` without limit; etcd rejects status patches
past its 1.5MB request size, which turned a fully-grown attempt into a
permanently dead recorder (observed live on an 8-day-old
fork-maintenance-forgejo attempt).

The CR now holds a **bounded tail window** (200 envelopes / 400 runs / 200
evidence references, oldest-side eviction, enforced structurally inside the
shared get-mutate-patch status writers) plus monotonic `compacted*`
counters so totals stay derivable. Per-envelope size drivers are clamped at
record time (oversize opaque payloads dropped; oversize summaries
truncated).

**What the amendment changes:** "canonical history on the CR" means *the
render window plus totals* on the CR, with `compactedThrough` marking the
boundary of what the ledger retains.

**Retention honesty (r2 correction):** the CR tail + counters are the only
durable record. The timeline store receives node-boundary events per run but
is explicitly "evidence, not audit" with a 7-day TTL (DefaultTTL) — it
bridges compaction for about a week, then those events expire too. Beyond
that window, compacted-away entries are genuinely gone; the counters say how
many, `compactedThrough` says until when, and nothing says which. This is an
accepted trade: an unbounded ledger kills the attempt outright (etcd 1.5MB —
the failure that motivated this amendment), while bounded loss degrades
history depth only.

Every CR consumer was audited tail-safe: the run graph resolves
latest-envelope-per-node by `ProducedAt` (count caps aside, byte-side
eviction may enter the current cycle on extreme fan-out graphs — nodes then
render pending mid-run, the disclosed degradation), the live-position pulse
scans only for a running run (recent by definition), and counts read the
totals helpers. Direct log links and run redirects into names compacted
beyond the 400-deep window return 404 — disclosed loss, acceptable at that
depth. The envelope byte budget (1MiB estimated, whole-status ≈1.1MB) keeps
every patch structurally under etcd's 1.5MB request limit.

## Amendment — claimless success finalizes the non-review attempt (#907, 2026-11-17)

The completion rule above ("an attempt ends when its targeted state is
validated, superseded, or terminally failed — not when the last run finishes")
was written for the review class, where a deterministic gate validates the
agent's claims and the claim release stamps the terminal phase (#569). The
worker applied the same rule to EVERY class: a succeeded run without a
validated claim left the attempt `reconciling`.

For the **non-review classes** (fork-maintenance, wiki-lint, noop — the
deterministic, plugin-only graphs) that rule produced a permanent lie:

- The schedule kind resolves to ONE singleton attempt per workflow (same
  revision → same objective identity → same attempt, forever). Every weekly
  episode appended a succeeded run, and every episode re-stamped
  `reconciling`. The wall read these workflows as permanently in-flight.
- The reaper (#653, bounded by #874's run-evidence skip) eventually stamped
  `failed / suspected worker loss` over a healthy ledger — a failed-phase
  attempt whose latest run SUCCEEDED. The #874 skip protected weeklies whose
  last run was inside the window; a weekly whose last run aged past the
  window (or a pre-#874 relic) still reaped. Live: five fork-maintenance
  singletons read `reconciling`, one read `failed` with a succeeded run.

**Decision.** `RecordRunOutcome` now finalizes a succeeded **non-review** run
to `validated`: the deterministic graph executed to its end — the nodes ARE
the confirmation, there is no interpretive claim awaiting a gate. The review
class keeps the old behavior (`reconciling` until the gate's claim release
stamps validated/superseded, #569); the discriminator is the same predicate
the worker branches on (`wf.Spec.ReviewReady != nil`), carried as
`RunOutcome.ReviewClass`.

The reaper gains the matching guard: a non-review attempt whose **latest**
run reached a terminal phase is finished, not stuck — it never reaps, even
with stale evidence. A genuine mid-run loss leaves the *latest* record
`running` (or empty) and still reaps on its own clock; review-class attempts
are untouched (the gate's machinery owns their lifecycle). "Every record
terminal" is the wrong test (corrected in PR #917): a ledger tail can carry an
unclosed record from an episode whose worker died before its outcome landed,
while later episodes finished green — the forgejo weekly's live tail was
`running(Nov 1), succeeded(Nov 8), succeeded(Nov 15)`.

**Consequences.** The singleton schedule attempt reads `validated` between
episodes and `reconciling` only while a run is genuinely in flight. The
reaper's "suspected worker loss" message now means what it says. Pre-#907
relics (reconciling with an all-terminal ledger) are protected from further
reaping; their phase corrects on the next episode's outcome write.

**Completed in PR #915 — the guards that still read the dispatch edge as a
claim.** Every dispatch stamps `Review{DispatchedAt, DispatchedJob}`: the
ownership EDGE (#667). Only `ArmClaim` writes a PR pointer. GC's claim-keep
guard, `SupersedePriorAttempts`, and the reap's release leg all keyed on
`Review != nil && !Released`, so they classified the edge as a live gate era:
terminal fork attempts were uncollectable, fork attempts were never
superseded, and the reap stamped `released` on a review era that never
existed. `api/v1alpha1.HasLiveClaimEra()` (PR pointer present AND unreleased)
is now the single definition behind all three, and the finished-ledger skip
uses it rather than `Review == nil` — the live fork fleet's Review is never
nil, so a nil test silently skips the very attempts the skip protects.

Two legs the finalize alone does not cover:

- **A `skipped` outcome never terminalizes.** A wake that decided not to run
  (gate waiting/standdown) records a skip; nothing ran, nothing was
  confirmed. Terminalizing on a skip would close an objective nothing
  executed.
- **`RecordRunStarted` re-opens a terminal deterministic attempt** when a new
  episode of the same objective identity starts — the #569 revival rule
  applied to the schedule class. Without it a `validated` standing attempt
  could be GC-collected while its fresh run is mid-flight, and the wall would
  render a running sync as done.

The reap's message now names the run that actually wedged (or says the
objective never executed) instead of reading the object's creation clock as
the stuck instant — for a recurring schedule attempt that date is weeks
before the episode that died.

