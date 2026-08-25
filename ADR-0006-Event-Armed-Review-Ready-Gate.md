---
status: accepted
quadrant: Reference
---

# Event-Armed Review-Ready Gate (ADR-0006)

The PR-review workflow's trigger was a standing poll (pr-fetch scanning repos every ~5 min for a label). We decided to replace it with an **event-armed Review-Ready Gate**: git hosts send native `pull_request` events (GitHub-consolidated semantics — one event, `action`-dispatched) to the existing per-instance webhook endpoint `POST /webhook/{workflow}`; the handler stays dumb (verify HMAC → parse repo/PR/head/action → set trigger annotation) and a **native Go gate node** holds all decision logic: the required label is present AND every merge-rule required context is green at the head SHA, re-verified idempotently at ~5-min requeue while CI runs, standing down on red/label-removed/closed or a 6h horizon. The repository's **merge rules are the single definition of "CI green"** — GitHub `required_status_checks.contexts` and Forgejo `status_check_contexts` normalize to Required Contexts — so review readiness and merge readiness read the same contract, and hosts stay clean of harmostes logic.

## Considered Options

- **Hardened poll** (no kernel change) — kept a standing reconciler; the legacy/new overlap this ADR exists to delete.
- **Skill-driven trigger** (dev tool POSTs the webhook) — coupled every dev environment to cluster ingress; label would stop being the single portable trigger surface; human-ticked label no longer equivalent.
- **Fat webhook** (host-side filtering on label+green) — logic outside the platform, unobservable, per-host duplication.

## Consequences

- Labels stay **orthogonal and platform-uniform**: `needs-review` (single label everywhere) = review request; repo-local CI-dispatch labels (e.g. rhesadox's `full-pipeline`) are invisible to the platform — the gate only ever reads merge rules, never triggers CI.
- The kernel provisions the **knowns** (Workspace Provisioning: clone at head, tools, PR pointer, skill, task — via the decision-stripped `workspace` plugin), the agent investigates only the **unknowns** (design fit, security, correctness). pr-fetch's decision code is deleted.
- Label lifecycle: set by requester, **consumed only by a posted verdict at the exact reviewed SHA**; a moved head means no post and a re-arm via the `sync` event.
- **Label-absent standdown is verdict-aware** (kernel #237/#238, live incident rhesadox #1635): an evaluation observes the PR at one instant, and that instant can be stale — an `unlabeled` wake racing a newer `labeled` arm (label rm+add cycles from the trigger helpers), or a wake lost to a host API outage. Standing down on raw label-absent disarmed still-pending requests permanently (the schedule tick re-evaluates only the ARMED state). Now: label absent **and a verdict trailer present** in the PR's recent comments → stand down (the post-review consume); label absent **without a verdict** → stay armed and wait — the next evaluation re-fetches the PR and converges (label present → normal path; horizon exceeded → stand down, so the recovery stays bounded). The verdict scan is **time-windowed** (`since = armedAt − 5 min`; both hosts filter `updated_at ≥ since`): the hosts' issue comments are oldest-first with no sort param, so a page-1-only fetch would hide a fresh verdict behind 100 stale comments on a busy PR — the window, not the page, decides, and old verdicts from prior review cycles cannot consume a fresh request. A head that moved during the ambiguity window inherits a fresh horizon clock (consistent with the label-present path).
- Red CI at label time is a non-event (no verdict) — review adds nothing the dev doesn't already see.
