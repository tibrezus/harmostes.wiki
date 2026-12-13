# ADR-0019 — The reviewer's machinery is the reviewer's tools

Status: accepted (2026-10-24, #749)
Supersedes: the bash-era posting architecture of post-review.sh (#429)

## The contract (one sentence)

**The agent posts a native anchored thread the moment a finding is proven; the gate sweep posts the verdict event and consumes; nothing else exists.**

## Context

post-review.sh's DEPLOY step carried this comment (line 915):

> "the agent never reliably self-posts (attempt 90f9fd63ad9a: 81 bash tools, zero review-api calls …) so the DEPLOY step publishes review.json's comments as real anchored threads"

The observation was circular: the publisher exists because the agent
doesn't post; the agent doesn't post because the publisher exists (and
because the taught channel was a 403-able one — #742 — and the
credential for the working channel was absent by design). pi extensions
break the circle: a registered tool with the credential, the channel
logic, and branch-correct state is first-class. Evidence: pillar-todo
10/10 clean calls in #2833; review-post 6/6 progressive postings with
host-issued refs in #2834, spread across 20 minutes, zero 403s.

## Decision

1. **Posting is proof-time** (progressive): `review_finding_post` the
   moment the proof bar is met. No batching, no ledger-then-publisher
   for findings.
2. **The agent's verdict is the COMMENT** (`review_verdict_post`,
   trailer-carrying). The verdict review EVENT and label consumption are
   the gate sweep's alone — #680 holds **by code** (the extension has no
   verdict-event path on any host, pinned by contract tests) **and by
   identity** (the sweep posts events under the bot credential, which
   never enters the agent process).
3. **State is branch-correct** (the pillar-todo contract): posting state
   lives in tool-result details, reconstructed on resume — a re-round
   never double-posts. `thread_ref` is accepted only from host 2xx
   (#727, now in tool code).
4. **`review.json` is the extension-written export** (#749 Phase 2):
   while armed, the tools maintain `findings[]`, `decision`, and
   `reviewed_sha` (read-modify-write, foreign keys preserved, atomic);
   the agent hand-writes only `todos[]` and `coverage`. Unarmed rounds
   hand-write the whole ledger — the supported inert mode.
5. **One contract, every host**: no channel maps, no per-deployment
   capability flags, no per-host profiles in the skill. Tokens are
   adapted to the architecture, not the reverse. **Amended (owner
   ruling, 2026-10-24): ONE credential serves every workflow —
   `HARMOSTES_FORGEJO_TOKEN` (tibrez). The harmostes-bot entry is
   retired; native review EVENTS on author-owned PRs 422 by forge rule
   (#480) and the trailer COMMENT — which authors may post and the gate
   consumes — is the binding verdict. The verdict-event rework is Phase
   3 scope.**
6. **Hard requirements are immutable and machinery-enforced** (owner
   ruling, 2026-10-24, after rhesadox#2843 landed as a single 11KB
   comment): `requirements/workflows.yaml` states the hard requirement
   per workflow — changed only by explicit owner statement. Every
   requirement carries enforcement pointers that CI verifies
   mechanically (`requirements/conformance.py`); a deleted test or a
   reworded-away marker REDS. PR-REVIEW-1: every finding is a native
   anchored thread on its snippet, posted the moment it is confirmed —
   aggregation into one long comment violates the requirement even if
   the content is identical.
7. **Phasing** (each shippable): 1 extension tools → 2 playbook/task-text
   flip + export → 3 sweep gains verdict-event-from-ledger → 4 delete
   post-review.sh. Live gate per phase: one rhesadox round, lineage as
   evidence.

## Consequences

- The bash-era failures (#742's 403-fighting, #429's premise) are
  structurally impossible: the tool is armed once from env + pr-context;
  a failed post is terminal for the call (no retry storms against a
  frozen env); unarmed degrades to the ledger with zero host calls.
- The fail-closed spawnSafeEnv guard now carries a justified
  credential-shaped entry (`HARMOSTES_FORGEJO_TOKEN`) whose justification
  is decision 2 — revert-first if the contract tests ever stop pinning
  the no-verdict-event property.
- The publisher's residue (trailer-only double verdict comment) is
  transitional and dies with post-review.sh in Phase 4 (Phase 3 of the
  consolidated plan).
