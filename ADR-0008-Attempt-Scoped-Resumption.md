# ADR-0008 — Attempt-Scoped Resumption

**Status**: accepted (2026-09-04) · **Implements**: #334 · **Depends on**: ADR-0004 (envelopes), ADR-0005 (history), ADR-0007 (job-per-attempt)

## Context

Runs inside one Attempt (same Workflow, same trigger identity — for pr-review, the same PR head) were strangers: every run re-executed the whole graph and the agent started from zero, regardless of what predecessor runs had already established before being killed. The ledger (`status.NodeResults`, ADR-0004) and the session transcript were written for the UI, never consumed by the successor. The executor even checkpointed node results to Dapr "for resume" — write-only, never read back.

This was tolerable when kills were rare. The 30-minute `OneShotRunBound` (ADR-0006) makes kills **routine** for big reviews (#1800 burned 19 cycles; each redid deterministic prepare work and lost ~25 minutes of agent analysis). Routine work loss is a design gap, not an edge case.

## Decision

The Attempt **is** the grouping entity (deterministic per workflow+head, single alive writer by exactly-once dispatch). Resumption lives *inside* it — no new entity. Three layers:

1. **Node-result reuse (kernel).** The worker seeds the executor from the attempt's envelope ledger (`WithPriorResults`). Nodes marked `resume: "green"` in the spec skip re-execution when the latest prior result for that node is green; the reused result is re-recorded under the current run stamped `resumed`/`resumedFrom` outputs — the ledger stays complete per run, and downstream nodes consume the prior outputs unchanged. **Opt-in per node; default off.** Envelope `Outputs` (stringified scalars) is the durable data bus that makes this possible.
2. **Agent handoff (dispatch).** The run process builds a brief from the attempt ledger + the predecessor's persisted session and appends it to agent task prompts. Two modes, deterministic:
   - **CONTINUE** — predecessor(s) interrupted (killed/lost, no verdict) and this dispatch is the same-premise re-arm. Framing: *"its work is yours to continue — do not redo what is recorded."* Carries completed nodes, run facts, and the last response's tail.
   - **SUMMARY** — predecessor work ended deliberately or under a changed premise (verdict consumed, human label wake, standdown, succeeded predecessor). Framing: *"background, not your own unfinished work."*
3. **Workspace persistence (deferred).** The `/workspace` emptyDir dies with the pod; the checkout is the cheap loss (~1–2 min). A git shared-cache volume may be added later if profiling justifies; PVC-per-attempt is explicitly rejected (churn vs. benefit).

## Decision 2 (2026-09-04, user directive): runs don't die by default

"Runs once started do not just die." The 30-minute death sentence is
**retired as the default**: `spec.runBound` on the Workflow (snapshotted onto
the Attempt at creation, like Bindings) — **empty = unlimited**. A run
completes or fails on its own; the kernel never kills it. A finite duration
(`"90m"`) opts back into the deadline for workflows that want one.

- The Job's `activeDeadlineSeconds` is set from the bound; **empty = the 2h
  wedged-run reaper** (a real review finishes in minutes — a 2h-old run is
  hung, and would hold its claim slot forever), `"0"` = truly unlimited.
  The in-pod `graphCtx` uses the same value — the run is bounded in exactly
  one place, not two.
- `DispatchTimeout` demotes to a pure backstop: deaths are **fact-based**
  (#331/#332 — a death is counted only when the Job is observably gone), so
  a long live run is never presumed dead and never falsely counted.
- The breaker (#328) still bounds zombie *claims*; resumption (Decision 1)
  covers deaths we cannot prevent — crashes, OOM, node loss — by making the
  successor continue rather than restart.

## Decision 3 (2026-09-04, #336): the 5–10 minute review budget

Measured on a live session: 29.6 min = 71 sequential LLM round-trips (~25 s
each) — chunked file re-reads, full-filesystem methodology hunts, and a cold
Go toolchain (`go test -race` with empty caches; the single longest op).
Prepare itself takes 6 s. The lever is **round-trip count**, not model speed:

- `spec.cache` is now **implemented**: `cache.pvc` + `cache.go`/`cache.npm`
  mounts the shared cache at `/toolchain-cache` and points GOCACHE/
  GOMODCACHE/npm_config_cache at it — warm verification in seconds.
- The agent handoff brief carries the **run clock** (hard bound or the
  ~10-minute soft target) so the model paces itself and always writes the
  review.
- Task contract (ops config): precomputed architecture context (wiki/RIG
  attached to the workflow), whole-file reads, ≤2 mutation probes, skill
  path stated inline, review written by minute 8.

## Safety properties

- **Single writer**: exactly-once dispatch (ADR-0006) means one alive run per attempt — resume never faces concurrent writers.
- **No cross-version contamination**: a head move creates a *new* attempt (determinism), so resume never mixes heads. The old Dapr checkpoint scheme (`pipeline/<wf>/nodes/<id>`, unscoped) would have — it stays write-only and is superseded by the ledger.
- **Breaker interplay**: a resumed run that dies still counts a dead dispatch (#328). Resume shrinks the death rate; it never hides deaths.
- **Degradation**: seed/brief failures degrade to a fresh run — never a failed one.

## Consequences

- Killed runs become **pauses, not resets**: the spent tokens are recovered as context, not regenerated as labor.
- The pr-review workflow opts its `prepare` node in (`resume: "green"`); agents get continuation context automatically when a predecessor was interrupted.
- Envelope `outputs` is new CRD surface (attempts.harmostes.dev); nodes gain `resume` (workflows.harmostes.dev).
