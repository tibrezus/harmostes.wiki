# ADR-0010: PR-Scoped Agent Sessions — Resume, Don't Rebuild

Status: **Partially superseded by [ADR-0022](ADR-0022-The-Lineage-Carries-The-Trace-Not-The-Transcript)** (2026-10-28: the lineage carries the bounded trace, not the transcript — the resume economics below are reversed; the actor's durability, isolation, and one-lineage-per-PR stand) · Originally Accepted 2026-09-07 · Relates: ADR-0006 (event-armed gate), ADR-0007 (job-per-attempt), ADR-0008 (attempt-scoped resumption), #243 (session persistence), #343 (churn safeguards), #359 (model fallback)

## Context

A pr-review round is one agent Job (ADR-0007). Today every Job starts a
**fresh pi conversation**: `SessionRoot` (#243) persists each run's session
file, but the id is a timestamp (`harmostes-<nanos>`) and nothing ever feeds
a previous session back in. Consequences, measured on harmostes itself:

- Every review round re-pays full orientation (repo map, CI reads, skill
  load) — the expensive prefix of every conversation.
- An **interrupted** run (30-min OneShotRunBound death, pod eviction, model
  failure) loses everything; the retry restarts from zero. The r13–r19
  review chains routinely burned 2–3 full restarts per round.
- The provider-side prompt/KV cache cannot hit across rounds: a fresh
  conversation is a fresh prefix. Re-sending the same repo map + skill +
  findings history at cache-miss price is pure waste.

The pr-review template is **PR-shaped**: the same PR returns for every
round (new head SHA after fixes, re-label) and for every retry. The
conversation is the natural unit of reuse — the model already holds the
graph orientation, the prior findings, and its own verdict reasoning.

## Decision

The architecture gains a **Session Association** component, and the agent
executor's contract becomes: **one session lineage per PR — resumed, never
rebuilt**.

### Components

1. **Session Association (state)** — maps PR identity
   (`host/owner/repo#number`) → the live session lineage
   (pi session id + store path + last head SHA + generation). Owned by the
   review gate at dispatch time; persisted on the Attempt status
   (`agent.harmostes.dev/session`). Terminal PR ⇒ lineage archived; a new
   PR never inherits another's lineage.

2. **Session Store (persistence)** — the existing `SessionRoot` volume,
   re-keyed by PR: `sessions/<repo>~<pr>/<sessionId>.jsonl`. It outlives
   the per-attempt Jobs (ADR-0007 unchanged — Jobs stay ephemeral, the
   store is the durable side). The Dapr/Valkey `SessionRecord` stays the
   UI mirror; pi's native session file is the resume source.

3. **Resume semantics (execution)** — the agent node starts pi with the
   lineage's session id (`--session-dir + --session-id` of the existing
   lineage), plus a **delta prompt** describing what changed since the last
   turn ("head `a1b2…` → `c3d4…`, re-review"; or "the previous run was
   interrupted after reading CI — continue"). Three cases:
   - **New round, same PR** → resume + delta. The model re-reads only the
     changed files; prior findings and verdict reasoning are in-context.
   - **Interrupted run** (deadline, eviction, model failover) → the next
     dispatch resumes the SAME lineage. An interrupted 20-minute review
     must not restart from zero — this is the efficiency contract.
   - **Fresh start ONLY when**: the lineage is absent (first round), the
     session file is corrupt/missing (fallback, counted), or a human
     explicitly dismisses the lineage. Churn safeguards (#343) are
     unaffected: resume changes what the agent starts with, not whether
     the gate dispatches — budget refusals still refuse.

### Why it matters (the KV-cache economics)

A resumed session sends the **same prefix** as the previous turn — the
provider's prompt/KV cache hits (implicit on the ali/anthropic endpoint),
so round N+1 pays only the delta at cache-hit price. Wall-clock wins even
where the cache cannot: tool-call round trips (file reads, CI fetch) are
the real sink of the 15-minute contract, and a resumed model does not
repeat them. One caveat, stated plainly: a mid-run model failover (#359)
switches models and forfeits the cache prefix — the transcript reuse still
saves the tool-call work, which dominates.

## Layer boundary (vs ADR-0008)

ADR-0008 resumes the **workflow state** (which attempt, which node, which
claim). ADR-0010 resumes the **conversation state** (what the model has
already read and reasoned). They compose: an interrupted attempt resumes
its workflow position AND its session lineage — neither substitutes for
the other.

## Consequences

- Round-over-round review cost drops toward the delta cost; interrupted
  runs cost one retry, not a full restart.
- Session ids become PR-scoped and stable (audit: one lineage per PR,
  timestamped generations within it).
- The store needs a lifecycle (archive on PR close; cap per-repo size).
- Implementation issue: re-key `SessionRoot` by PR; thread the session id
  through dispatch → Attempt status; add the resume flag + delta prompt
  builder; tests: same-PR resume, interrupt-resume, corrupt-session
  fallback, cross-PR isolation.
