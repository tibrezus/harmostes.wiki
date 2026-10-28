# PR Review — event-armed adversarial review

> **Explanation** — how a PR becomes reviewed: native events arm a deterministic gate; an agent judges; a verdict lands at the exact reviewed SHA.

*Diátaxis: this page is the explanation; [How-to-Run-PR-Review](How-to-Run-PR-Review.md) is the procedure; [ADR-0006](ADR-0006-Event-Armed-Review-Ready-Gate.md) records the decision.*

## The contract in one paragraph

A git host sends the consolidated `pull_request` event (label/sync/close
actions) to the workflow's webhook endpoint. The **Review-Ready Gate** —
native Go in the worker — decides: the trigger label must be present AND
every merge-rule required context green at the head SHA. On proceed it emits
the **Trigger Envelope**; Workspace Provisioning builds the knowns (clone at
head, PR context, tools, wiki/RIG); the agent investigates only the unknowns
(architecture fit, security, correctness); the verdict posts as an issue
comment carrying the trailer `<!-- pr-review: DECISION @ sha -->` and
consumes the label — and, when the runtime identity is not the PR author
(git.rezus.cloud: `harmostes-bot`), the same decision additionally lands as
a **native review event** that branch protection enforces at the platform
level.

## The pipeline

```
webhook (pull_request: labeled/unlabeled/synchronize/closed)
  └─ controller: annotate (dumb: verify → parse → annotate; no logic)
      └─ Review-Ready Gate (native Go, in the worker before anything runs)
           label present?  merge-rule contexts green at head?
           proceed → Trigger Envelope | waiting (stays armed) | standdown
      └─ workspace plugin (deterministic provisioning, no decision logic)
           clone @ reviewed SHA · PR context · diff · tools · wiki+RIG
           · research carry (_shared/research → /workspace/research)
           · repo wiki (config.repoWiki → /workspace/repo-wiki + state fact)
           · pillar manifest (served playbook → /workspace/pillar-todos.json)
      └─ agent (glm-5.3-flash via LiteLLM's anthropic route; pr-review skill;
           2 stances × playbook pillars; posts proven findings per pillar)
      └─ post-review (verdict comment + review event keyed on identity; label
           consumed ONLY by a verdict posted at the exact reviewed SHA)
```

## Gate semantics (each rule is tested)

| Situation | Outcome |
|---|---|
| Label present, all required contexts green | **proceed** — envelope, review runs |
| CI pending | **waiting** — stays armed; the poll re-evaluates (~5 min) |
| CI red | **waiting, silent** — a red-CI verdict is noise; the next push re-arms |
| Label ABSENT (push/removal wake on an unlabeled PR) | **waiting, NOT armed** (#629) — an unlabeled PR can never dispatch (proceed requires the label) and would hold its slot until the horizon; the labeled scan or a label wake arms it when the contract is met |
| Head moved (push after label) | re-arm at the new SHA; horizon clock resets |
| Label removed / PR closed | **standdown** — disarm |
| CI pending > horizon (default 6h) | **standdown** — re-label to re-arm |

**Merge rules are the single definition of "CI green."** The gate reads the
repository's branch protection (GitHub `required_status_checks.contexts`,
Forgejo `status_check_contexts`) — review readiness and merge readiness read
the same contract. A repo with no protection proceeds on label alone.

The gate never triggers CI. Repo-local dispatch labels (e.g. rhesadox's
`full-pipeline`) are invisible to the platform.

## What the PR sees when a review attempt fails

The gate is **PR-centric, not attempt-centric** — the attempt is just the
execution vehicle. A transient failure (LLM provider blip, pod eviction)
never reaches the PR as noise:

| Event | What the PR sees |
|---|---|
| Attempt fails mid-review (provider error, crash) | **Nothing.** The claim releases (`dispatch-lost`) and a fresh attempt re-runs within ~5–10 min. No failure comment, no partial verdict. |
| Retry succeeds | The `## Adversarial Review` comment lands at the reviewed SHA; the label is consumed. Late, but exactly once. |
| Every retry exhausts the horizon (default 6h) | **Silent standdown.** No verdict is ever posted; the gate disarms and the PR goes dark until a new event (push, label re-add) re-arms it. |

Exactly-once delivery holds because the consume signal is the posted
verdict itself: a failed attempt posts nothing (post-review only runs on a
green graph), so nothing is consumed and the re-evaluation re-derives
label + CI state from the host. Two known UX gaps follow from the silence:
the PR author cannot distinguish "queued" from "retrying after failure",
and a horizon standdown is invisible on the PR. Both live in harmostes
observability (attempt run history, claim state vocabulary, gate status),
not on the git host. The recovery machinery is documented in
[Event-Driven-Worker-Pool](Event-Driven-Worker-Pool.md).

## Verdict sink — the posting identity decides the mode

Forgejo rejects self-approve and self-reject server-side
(`routers/api/v1/repo/pull_review.go`: “reject your own pull is not
allowed”); only `COMMENT` is unrestricted, and a COMMENT review is never
official. So the same trailer-carrying verdict lands differently depending
on who posts it:

| Identity | Review event | Enforcement |
|---|---|---|
| **Non-author** (git.rezus.cloud: `harmostes-bot`, write on the repo) | `REQUEST_CHANGES` / `APPROVED` with `commit_id` = reviewed SHA, findings as inline `comments[]` | **Platform-level**: branch protection gates on verdicts — adversarial review is **opt-in per PR** (the arm label); when armed, the dev-workflow merge chain (gate-12) requires the bot's APPROVE trailer, and `block_on_rejected_reviews` physically blocks merge — any verdict that lands is binding (`dismiss_stale_approvals` re-arms per head, `apply_to_admins` closes the UI bypass past a rejection), `dismiss_stale_approvals` invalidates approvals on push, and a re-review from the same user auto-dismisses its prior verdict. Applies to admins too where `apply_to_admins` is set (rhesadox `main`). |
| **The PR author** (fallback; also the only option where no bot account exists) | `COMMENT` only (verdict events 422) | **Automaton-level**: the trailer comment remains the merge currency consumed by gate-12; nothing at the platform layer. |

In both modes the trailer comment is still posted (gate-12 consumes it;
defense in depth), and the event — when present — carries the same findings
as inline threads (`{"path":F,"new_position":N,"body":…}`; the wire field
is `new_position`, `new_line` 500s server-side). For bot-authored PRs
(e.g. fork-sync PRs) the author-identity constraint applies to the bot
itself, so those stay on the COMMENT+trailer path.

Historical note: before `harmostes-bot` existed, the runtime posted under
the requester's own PAT, so every Forgejo verdict was a COMMENT — the
"verdict is a comment" rule was a consequence of the identity, not a
design choice. GitHub remains event-rejected for authors and
identity-scoped for bots the same way.

## Session continuity (ADR-0010 as amended by ADR-0022)

Each PR owns **one agent session lineage**, but the lineage carries the
**trace, not the transcript**. Rounds start FRESH — on the mtplx engine
(~100 tok/s prefill) a resumed transcript reached ~162k tokens on
rhesadox#2833 and timed out every dispatch before turn one. At publish the
worker folds the round into a bounded deterministic carry (span, models,
tool inventory, files touched, closing rationale — ≤24 KB), folded
newest-first across rounds; the next round is served the carry as its
session note. Dedup on a re-round is host-authoritative
(, the standing-verdict check), never session
memory. Raw transcripts land in the per-workflow session store
(TTL-pruned) for forensics — durable, never resumed. Details:
[ADR-0022](ADR-0022-The-Lineage-Carries-The-Trace-Not-The-Transcript.md).

## The context compounds across PRs (ADR-0016)

The lineage carries the conversation; two more channels carry the rest,
both staged before turn one and both leads-never-instructions:

- **Research carry** — each round publishes its orientation notes to the
  repo-scoped store's `_shared/research/` with provenance frontmatter;
  the next round of *any PR on the repo* reads them (newest first,
  staleness-as-lead). The cold start of "where does everything live" is
  paid once per repository.
- **Repo wiki** — `config.repoWiki` clones the target-architecture docs
  (rhesadox: `DESIGN.md`/`TOBE.md`/`ARCHITECTURE.md`) into the workspace;
  the skill directs reading them first, findings may cite doc + section,
  and `repo_wiki_state` states cloned/absent/clone-failed instead of
  leaving the agent to infer from an empty directory.

No turn caps were added — the exploration economy is this tooling, not a
leash: orientation cost approaches zero per round, and the budget goes to
proof.

## The pillar walk posts as it proves (ADR-0017, ADR-0018)

The agent walks the playbook's pillars breadth-first and posts each
finding the moment its proof bar is met, then switches pillars — the
author's fix work overlaps the round (#2837: finding posted 18:39, fix
reply 19:15, five rounds resolved same day). The round-end verdict
summarizes the landed threads; landed-thread resolution makes publishing
idempotent, and an unresolvable thread ref is treated as never-landed
(no phantom credit). The checklist the walk follows is never re-typed:
the playbook owns the pillar set, the workspace seeds it into the
session's todo list each round (rounds are fresh since ADR-0022 — the
checklist is re-evaluated per head), and per-pillar progress is
queryable in the lineage.

## The posting path is the review-post tools (ADR-0019, #749 Phase 2)

Since image 1.2.0-352 the reviewer posts with `extensions/review-post` —
five tools, one contract on every host: `review_finding_post` (native
anchored thread at proof time), `review_findings_list`,
`review_thread_reply`/`review_thread_resolve`, `review_verdict_post`
(the trailer COMMENT — the review EVENT stays gate-sweep-only, #680 by
code + identity). Live evidence (rhesadox #2834, six threads spread
across 20 minutes of round time, zero 403s, refs host-issued).

`review.json` is the extension-written export: while armed, the tools
maintain `findings[]`, `decision`, `reviewed_sha` (foreign keys
preserved, atomic write); the agent hand-writes only `todos[]` and
`coverage`. Unarmed rounds hand-write the whole ledger — the supported
inert mode.

**Phase 3 (image 1.2.0-355+): post-review.sh is deleted.** The
convergence moved worker-side: on a standing verdict the sweep removes
the review label and sets the `pr-review/verdict` commit status from
the decision + the open-root count (success ⇔ APPROVE with every
thread resolved or carried; a failed thread listing posts nothing —
missing blocks like failing where required). The carry
(`review_carry_file`), coverage merge (`review_coverage_publish`) and
research publish (`review_research_publish`) are extension tools —
minting stays exception-gated with the #717 exact-title milestone
opt-in. There is no publisher: nothing re-posts what the agent
posted.

## Related

- [How-to-Run-PR-Review](How-to-Run-PR-Review.md) — the two-step procedure
- [Webhook-Triggers](Webhook-Triggers.md) — the event plumbing
- [Event-Driven-Worker-Pool](Event-Driven-Worker-Pool.md) — attempt failure & retry machinery
- [Gate-Catalog](Gate-Catalog.md) — the Review-Ready Gate entry
- [Templates-and-Instances](Templates-and-Instances.md) — `reviewReady` on the template
