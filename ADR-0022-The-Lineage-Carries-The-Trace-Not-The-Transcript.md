# ADR-0022: The Lineage Carries the Trace, Not the Transcript

Status: Accepted · Date: 2026-10-28 · Relates: ADR-0010 (PR-scoped agent sessions — resume economics superseded), ADR-0016 (compounding review context), ADR-0021 (the compound is served), ADR-0007 (job-per-attempt) · Evidence: rhesadox#2833 outage lineage, owner prefill measurement 2026-10-25

## Context

ADR-0010's "resume, don't rebuild" was decided on a KV-cache-economics
argument: resuming one PR's conversation meant the expensive prefix (repo
map, skill, prior findings) was paid once per PR, and the provider-side
prompt cache could hit across rounds. Two facts have since reversed the
argument:

1. **The engine's prefill is slow.** The then-pinned primary
   (`litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16` — retired by
   owner ruling 2026-11-15, #776; the standing primary is
   `litellm/strata/anthropic/q2_0`) prefills at
   ~100 tok/s (owner measurement, 2026-10-25; a 23k-token request took
   224s). Pi's own auto-compaction is itself a full-window request —
   resuming a large lineage means paying a window-sized prefill before
   turn one, and compounding it again at the compaction turn.
2. **Lineages grow without bound across rounds.** rhesadox#2833's lineage
   accumulated ~162k window tokens over six days of rounds
   (2026-10-22 → 10-28; 2.5 MB of JSONL, 443 events, one `context_edit`).
   Resuming it costs ~1,600 seconds of prefill — every dispatch times out
   before the first token of work. The lineage that was supposed to save
   time made every round impossible.

Meanwhile the review-post tooling (ADR-0019) made cross-round memory
mostly redundant at the tool layer: `review_findings_list` reads landed
threads from the HOST (authoritative), and the verdict-standing check
refuses duplicate verdicts at a head. Session-side state is no longer the
dedup mechanism of record.

## Decision

The PRLineage actor keeps owning one lineage per PR (ADR-0010's
durability, isolation, and turn-serialization all stand). What changes is
the payload and the spawn:

1. **Publish the trace, not the transcript.** At round end the worker
   extracts a bounded deterministic carry from the (redacted) session
   JSONL — span, models, turn/tool inventory, files touched, the closing
   rationale — folds it onto the prior carry (newest first), caps it at
   `MaxCarryBytes` (24 KB ≈ 6k tokens ≈ ~1 minute of prefill), and
   publishes `Lineage{Carry}`. `Session`/`File` stay empty from now on.
   The raw transcript still lands in the per-workflow session store
   (`SavePiSession`, TTL-pruned) for forensics — durable, never resumed.
2. **Start fresh, serve the carry.** At round start the worker clears the
   PR's local transcripts from the shared PVC (`ResetLineage` — the
   workflow-SubPath means a stale file would otherwise be silently
   adopted), spawns pi with no materialized session, and composes the
   session note as DATA (the existing executor seam): "this is a FRESH
   session … the trace below is the record of what those rounds did."
   A legacy lineage still holding a raw transcript is folded to a carry
   at fetch, once, and never resumed — no data migration.
3. **Dedup stays host-authoritative.** Thread dedup on a re-round is
   `review_findings_list` (the host's landed state); verdict dedup is the
   standing-trailer check. The pillar checklist re-seeds per round —
   correct by design, since the checklist is re-evaluated per head.

## Consequences

- **Bounded rounds, by construction.** A round's resume cost is the
  carry (~6k tokens worst case), not the transcript (unbounded). The
  #2833 failure mode — a 27-minute prefill before turn one — cannot
  recur.
- **Continuity survives as a trace.** Measured on the real outage blob:
  2,540,501 bytes → 3,051 bytes (0.1%), preserving the complete
  REQUEST_CHANGES rationale with all four findings. What a reviewer needs
  from prior rounds is what they did and concluded — not their grep
  output.
- **Per-round orientation is re-paid.** Repo map, skill load, and CI
  reads re-run each round. That cost is bounded and warm (fresh sessions
  prefill in seconds); the ADR-0016/0021 serving layer (research digest,
  rig briefing, playbook pillars) is untouched and continues to absorb
  the cold-start cost.
- **In-round continuity is untouched.** The stable session id still gives
  pi turn-to-turn continuity within a round, and the sol-pi store link
  (keyed by the id) keeps compounding across rounds.
- **`Materialize` is gone.** The client-settable `File` field and its
  P4.1 traversal validation served only the resume path; with no
  materialization there is no write path from stored state to disk.

## Amendment 2026-11-12 / 2026-11-14 — the sol-pi store's read boundary (#707)

The store link is repository-scoped with a **per-workflow leaf**
(`<mount>/<workflow>`). Two structural facts drove the current shape:

- **Payloads are raw.** The durable-session publisher redacts; the byte-pristine
  extension writes raw tool output, permanently (no GC by design). Upstream
  SoL-Pi PR #124 (NVlabs) adds a config-level scrub at the store-write boundary
  plus atomic content-addressed writers — open, unattended, not rejected.
- **uid separation is LIVE (chart 1.11.8, dev-proven).** Every attempt pod used
  to run as root; the leaf's `0700` modes organized but did not enforce. The
  chart now carries `worker.runAsUser/runAsGroup/fsGroup` (0 = historical
  posture, byte-identical render), the dispatcher forwards them to per-Attempt
  Jobs, and a **`session-ownership` init** runs as root to chown the workflow
  leaf and seed a per-pod HOME with git identity — HOME deliberately off the
  sessions claim so the janitor's newest-file TTL clock is not defeated.
  Live-proven on harmostes-dev: uid 10001 resumed an existing lineage and
  committed from the seeded HOME. A uid flip without a sessions claim refuses
  at dispatch time. Prod stays at uid 0 until the owner flips it.

### Correction 2026-11-14 — uid separation is not per-workflow isolation

The uid is **fleet-wide** (one `HARMOSTES_RUN_UID` for every workflow). It
removes *root*, so the leaf modes are honoured rather than overridden by a
superuser; it does **not** create a per-workflow trust domain — two workflows
on the same repo mount run under the same uid and can read each other's leaf.
The leaf therefore remains a convention, and this ADR must not be read as
claiming enforcement between workflows.

### OWNER RULING 2026-11-14 — the leaf is permanent; the widening track is closed

`<mount>/<workflow>` → `<mount>` is **not deferred, it is closed**. The
per-workflow leaf stays by design:

- Cross-workflow sharing buys dedup efficiency; it costs payload exposure.
  The fleet has exactly one pr-review workflow per repository, so the
  boundary is not exercised in production and the widening has no consumer.
- The upstream redaction hook (#124) is an independent improvement
  (scrub + atomic repair), not a precondition for this shape. #707's
  "wait for upstream" framing is retired with the widening track.
- A true per-workflow uid would be a separate design: uid resolved per
  workflow, plus a root-capable janitor (the janitor runs inside the pool as
  the fleet uid and prunes on a per-workflow SubPath, so it never crosses
  leaves today — that part is sound, but the uid is shared).

### Live defects found and fixed in the shipped uid half

1. **Pod-level `runAsNonRoot` refuses the root init.** The render applied
   `runAsNonRoot` to the PodSpec, which applies to every container; the
   `session-ownership` init legitimately runs as uid 0 and was refused live:
   `container's runAsUser breaks non-root policy`. The fix puts
   `runAsNonRoot` on the run container only; the pod carries `fsGroup`.
2. **The init mounted the claim root, not the leaf.** A root mount makes
   `chown -R /sessions` migrate *every* workflow's tree on the shared claim —
   a cross-workflow write on the boundary this migration exists to protect.
   The fix gives the init the same `SubPath` as the run container. Verified
   live: a `SubPath` mount to a missing leaf is created empty by kubelet, so a
   first run is safe.
