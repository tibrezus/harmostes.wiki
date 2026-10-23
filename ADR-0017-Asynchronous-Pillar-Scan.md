# ADR-0017: The Pillar Walk Is Asynchronous — Prove, Post, Switch

Status: Accepted · Date: 2026-10-22 · Relates: ADR-0014 (verdicts are advisory), ADR-0016 (compounding context), #727 (pillar-scan posting)

> **Amendment (2026-10-22, #749):** the posting *channel* described here is
> superseded by the #749 uniform contract — proof-time artifacts are
> **issue-level comments on every host** (comment-class by capability on
> Forgejo, by code on GitHub), with anchored threads, the verdict event,
> and consumption at the deterministic seal (gate sweep). The cadence this
> ADR names — prove, post, switch — is unchanged; its assumption that the
> agent posts *threads* mid-round was wrong on Forgejo (capability) and
> unsafe as a default on GitHub (approve-capable token in the agent
> process). See #742 for the observed 403 evidence.

## Context

The review round computed findings per pillar but **posted everything in
one terminal batch**: the #2831→#2832 arc observed proofs finishing up to
30 minutes apart, yet all threads landed together at 17:56:26. The author's
fix work — the other half of the review loop — could not start until the
last pillar closed. On a wide diff the round is the bottleneck of its own
feedback cycle.

## Decision

Findings post **the moment their pillar's proof bar is met** — mid-round,
via the scoped review credential. The skill's Pillar-scan section defines
the cadence: walk the pillars breadth-first; when a gap is *proven*, post
it as a thread and switch to the next pillar; deep proofs continue after
the walk. The verdict comment at round end summarizes the landed threads —
it is no longer the first appearance of the findings.

Two mechanics keep it exact:

- **Landed-thread resolution**: the publisher resolves which threads it
  already landed (by `thread_ref`, taken only from the host's 2xx
  responses) and publishes only never-posted findings; the gate math is
  unchanged — a posted thread is counted exactly once.
- **Unresolvable ref = never landed**: a bogus or hallucinated `thread_ref`
  is treated as a remainder — the finding is published *and* counted in
  `TOTAL_OPEN`. This closes a probe-verified false-APPROVE hole (a claimed
  ref the host never issued). When the thread listing is unavailable, the
  pre-existing trust semantics hold (no republish spam).

Nothing here moves the proof bar or the verdict semantics — ADR-0014
stands: the verdict is advisory, the gate counts what landed.

## Why it matters (measured)

- **The fix loop overlaps the review.** The #2837 arc: finding posted
  18:39, the author's fix reply at 19:15, five rounds and five findings
  all resolved the same day — previously impossible while posting waited
  for the terminal batch.
- Re-review rounds resume the lineage (ADR-0010) and the carry layer
  (ADR-0016), so a re-check after fixes costs the delta, not the walk.

## Consequences

- Thread-idempotence is load-bearing (the remainder rule above is
  golden-tested).
- The full spread of thread timestamps needs a wide-diff round to
  exhibit; observed rounds so far were single-finding re-checks (their
  value showed as ~16-minute re-review turnaround instead).
- Implementation: #732; the pillar checklist the walk follows is seeded
  mechanically — see [ADR-0018](ADR-0018-The-Pillar-Checklist-Is-Seeded).
