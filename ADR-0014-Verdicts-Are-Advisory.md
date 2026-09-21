# ADR-0014 — Verdicts Are Advisory: Adversarial Review Is a Testing Pass, Not Merge Authority

## Status

Accepted (2026-09-21). Amends **ADR-0006** (Event-Armed Review-Ready
Gate): the arming and dispatch contract stands; the *interpretation* of
the verdict changes — an adversarial review is a **testing signal** that
informs a merge, never the thing a production merge stands on. Ratified
live on rhesadox#2359 (merged via recorded owner-bypass) and codified in
the dev-workflow and pr-review skills at r18 (agents `4e8fe94`).

## Context

The #2359 arc exposed what non-deterministic review verdicts do to a
branch-based workflow when they are treated as merge currency:

- **Eight arms / eight REQUEST_CHANGES rounds** over one PR whose diff
  was ready from round 2. Re-arm-as-retry was *rational* for the dev
  precisely because a re-review of an unchanged diff could flip the
  verdict — a slot machine, not a gate.
- Thread-resolution state carried across rounds inconsistently
  (standalone COMMENT reviews never resolved the original threads), so
  unresolved-count escalated while the actual findings were long fixed.
- The final blocker was platform weather (a misread "storage anomaly",
  issue #569), not the code — yet the doctrine as written would have
  blocked the merge indefinitely awaiting a guaranteed APPROVE.

The #567/#568 kernel work (standing verdicts, one-review-per-head
determinism, refusal memos) fixes the *churn*. This ADR fixes the
*philosophy*: an LLM reviewer's output is not reproducible, so it cannot
be a guarantee, and a workflow that idles on a guarantee it can never
have is broken by design.

## Decision

1. **Adversarial review = testing pass.** Its product is the
   **findings**; its verdict is corroboration. A fresh pair of model
   eyes on a diff finds what deterministic gates cannot — that value is
   real and kept.
2. **Merge authority is deterministic.** Green CI, conformance gates
   (behavioral `go_test`-class checks, signatures where armed), and
   owner judgment. No production merge waits on, or is blocked solely
   by, an LLM verdict.
3. **Owner-bypass with recorded rationale is a sanctioned close-out.**
   When verdicts are stale, missing, or blocked by platform weather and
   the deterministic evidence is complete (CI green; findings fixed AND
   threads resolved; acceptance criteria met), the merge proceeds under
   owner authority with the evidence recorded on the PR. Not an
   exception to hide — the documented exit.
4. **Never gamble on flips.** Re-arming to re-roll a non-deterministic
   reviewer is prohibited; the #567 gate refuses same-head re-dispatch
   server-side, and the skills forbid it client-side.
5. **Verdict trailers remain the transport.** The `pr-review:` trailer
   contract (gate-12, ADR-0006) still records every verdict for
   observability; what changes is that nothing downstream may treat a
   missing or REQUEST_CHANGES verdict as an indefinite merge veto when
   the deterministic evidence is complete.

## Consequences

- `dw_wait_review` timeouts no longer stall a ready PR: the agent
  escalates to a recorded owner-bypass instead of re-arming.
- Branch protection that *requires* a review approval stays legal — but
  is understood as one input to owner judgment, and bypass authority is
  exercised openly when it misfires.
- The review workflow's own economics improve: reviews are spent where
  they find things (pre-merge testing), not where they ration merges.
- Future work: surface "verdict = advisory" in the UI's review-ready
  status, and keep #569's stale-state nits from re-teaching this lesson
  the hard way.
