# ADR-0013 — Event-Driven Condition Convergence: CI Wakes Dispatch Reviews Instantly

## Status

Accepted (2026-09-20). Amends **ADR-0006** (Event-Armed Review-Ready Gate):
the arming contract stands unchanged; the **dispatch cadence** documented
there (cron sweep + 30s synthetic fast-poll + ~5-min gate requeues as the
mechanisms that complete an armed claim) is superseded by event-driven
convergence with a kernel-internal backoff floor. Implements #556.

## Context

ADR-0006 replaced the standing poll with an event-armed gate, but kept
three standing mechanisms on the **dispatch** side:

1. the workflow cron (`*/10`) publishing trigger events,
2. #531's 30s synthetic sweeps for armed-not-dispatched claims,
3. the gate node's ~5-min requeue while CI runs.

Dispatch latency after CI-green was therefore up to 30s by design and
~4 min observed (canary round 20:50→20:54). The owner requirement: once
all conditions are met the workflow starts **instantly** — time-to-start
is not a polling artifact.

The structural insight: of every condition the gate evaluates, exactly one
had **no event** — CI completion. Label add/remove, push (head move),
close/reopen all arrive as `pull_request` webhooks; the verdict arrives
through the platform's own pipeline. Only "the last required context just
finished" relied on re-polling.

## Decision

**Events trigger a refresh from authority; dispatch fires on the
false→true transition of the condition conjunction.**

1. **Host-native CI wakes (#556).** The webhook sink accepts GitHub
   `check_suite.completed`, `workflow_run.completed`, and `status`
   (terminal states) events, normalizes them to `(repo, sha)` with action
   `ci_completed` — the SAME action vocabulary the Forgejo CI-step POST
   already uses — and arms the usual trigger annotations. The payloads
   carry **no PR number** (fork PRs especially): the wake rides
   `TriggerRepoAnnotation`, and the gate **re-derives the PR from its
   armed claims**. The payload's conclusion is never trusted; the gate
   re-verifies label ∧ merge-rule greenness from the host API — the single
   definition of CI green (unchanged ADR-0006). A wake finding nothing
   armed at that sha is a cheap no-op sweep. Red completions wake too and
   stand the claim down: full convergence, not just start.

2. **Dispatch-on-transition is section A, unchanged.** An armed-queued
   claim re-evaluated by a sweep in which its CI is now green completes
   the dispatch in that same sweep (`RunReviewGateSweep` →
   `DecisionProceed` → `GateDispatch`). The wake only needs to *schedule
   the sweep*; webhook → annotation → reconcile → publish → consume is
   single-digit seconds.

3. **The standing loops retire from the workflow surface.** The pr-review
   workflows flip to `source.kind: webhook` (the cron dies at the spec),
   and #531's fixed 30s fast-poll becomes the **kernel backoff floor**:
   the consumer's armed-claims loop backs off exponentially (base =
   `HARMOSTES_GATE_FASTPOLL`, ×2 per stalled pass, 30m cap) and resets to
   base whenever the armed set changes. It fires **only while armed claims
   exist**, publishes no trigger events, and does zero work on an idle
   fleet.

4. **Negative conditions stay lazy.** The 6h horizon and the
   `dispatchTimeout` liveness bound are evaluated when a sweep touches the
   claim — never by timers on the start path. Nothing needs to *start*
   instantly on expiry; a stuck claim stops costing capacity at the next
   event, and a late verdict consumes it anyway (verdict → timeout →
   wait, unchanged).

5. **Wake observability.** The sweep records the trigger that scheduled it
   (`reviewReady.status.lastWake`: `repo#N (labeled)` or
   `repo@shorthash (ci_completed)`); no-wake sweeps preserve the previous
   value — the field answers "what ran this", and a no-op poll must not
   erase the answer.

## Why not Dapr state as a parallel condition store

#556's first draft proposed mirroring the claim condition set into the
Dapr state store (`statestore`). Rejected at implementation: the Attempt
CR **is** the condition store (PR, head SHA, armed/dispatched clocks,
release reasons — §ADR-0007), and the gate's sweep is already the
refresh-from-authority step. A Valkey mirror would be a second copy of
K8s-owned state with a drift surface and no reader. The Dapr building
blocks in play are **Pub/Sub** (the wake delivery — at-least-once, which
the gate's idempotent re-verification absorbs) and the consumer's
Dapr-adjacent run path. State stays where reconciliation already lives.

## Consequences

- **Latency**: CI-green → dispatch drops from ≤30s-by-design (~4 min
  observed) to webhook-propagation seconds on GitHub. The review run
  itself (~3 min finalizer median) is model-side (#408) and untouched.
- **Accepted trade — missed-label arming.** The retired cron's labeled
  scan was the only recovery for a `labeled` webhook lost in flight; the
  backoff floor scans armed claims only, so an un-armed PR stays
  un-armed. The event path accepts that as an operator-visible gap (no
  review arrives; re-applying the label re-arms per the #328 override
  contract) rather than pay a standing fleet-wide scan for it. GitHub
  webhook redelivery covers the persistent case.
- **Webhook loss is bounded, not eliminated.** Host webhooks are
  at-most-once. A CI wake lost to downtime strands an armed claim only
  until the backoff floor's next pass (≤30m at cap) — bounded by the 6h
  horizon as before.
- **Accepted trade — missed-label arming.** The retired cron's labeled
  scan was the only recovery for a `labeled` webhook lost in flight; the
  backoff floor scans armed claims only, so an un-armed PR stays
  un-armed. The event path accepts that as an operator-visible gap (no
  review arrives; re-applying the label re-arms per the #328 override
  contract) rather than pay a standing fleet-wide scan for it. GitHub
  webhook redelivery covers the persistent case.
- **Forgejo** emits no CI-completion webhook event upstream. Forgejo
  repos keep: the CI-step POST (`ci_completed`, PR-shaped) where the
  pipeline can post one, and the backoff floor otherwise. The gap is
  filed upstream per the fj coverage contract.
- **Backoff semantics**: movement in the armed set (dispatch landed, fresh
  arm) resets the cadence to base; only a stalled set decays. The
  observation lag is one interval (the movement is seen at the next pass);
  the cap bounds the worst case.
