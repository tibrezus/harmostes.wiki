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
consumes the label.

## The pipeline

```
webhook (pull_request: labeled/unlabeled/synchronize/closed)
  └─ controller: annotate (dumb: verify → parse → annotate; no logic)
      └─ Review-Ready Gate (native Go, in the worker before anything runs)
           label present?  merge-rule contexts green at head?
           proceed → Trigger Envelope | waiting (stays armed) | standdown
      └─ workspace plugin (deterministic provisioning, no decision logic)
           clone @ reviewed SHA · PR context · diff · tools · wiki+RIG
      └─ agent (glm-5.3-flash via LiteLLM's anthropic route; pr-review skill; 2 stances × 8 pillars)
      └─ post-review (verdict comment + best-effort review event; label
           consumed ONLY by a verdict posted at the exact reviewed SHA)
```

## Gate semantics (each rule is tested)

| Situation | Outcome |
|---|---|
| Label present, all required contexts green | **proceed** — envelope, review runs |
| CI pending | **waiting** — stays armed; the poll re-evaluates (~5 min) |
| CI red | **waiting, silent** — a red-CI verdict is noise; the next push re-arms |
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

## Why the verdict is a comment (not a review event)

On Forgejo, a review event by the PR author never renders in the conversation
(non-official COMMENT) and its body is absent from the issues/comments API
(which `dw_wait_review` polls). On GitHub the author review event is rejected
outright. A plain issue comment always renders, always carries the trailer
(the merge currency), and is always pollable. The review event is best-effort
UI sugar.

## Session continuity (ADR-0010)

Each PR owns **one agent session lineage**. A re-review round (new head SHA,
re-label) and any interrupted run **resume** the lineage — the agent starts
with its prior orientation and findings and receives a delta prompt ("head
moved, re-review" / "previous run was interrupted — continue"), so the
expensive prefix (repo map, CI reads, skill load) is paid once per PR, not
once per round; the matching prefix also lets the provider-side prompt/KV
cache hit. Fresh conversations start only on the first round, a corrupt
session store, or an explicit human dismissal. Details:
[ADR-0010](ADR-0010-PR-Scoped-Agent-Sessions.md).

## Related

- [How-to-Run-PR-Review](How-to-Run-PR-Review.md) — the two-step procedure
- [Webhook-Triggers](Webhook-Triggers.md) — the event plumbing
- [Event-Driven-Worker-Pool](Event-Driven-Worker-Pool.md) — attempt failure & retry machinery
- [Gate-Catalog](Gate-Catalog.md) — the Review-Ready Gate entry
- [Templates-and-Instances](Templates-and-Instances.md) — `reviewReady` on the template
