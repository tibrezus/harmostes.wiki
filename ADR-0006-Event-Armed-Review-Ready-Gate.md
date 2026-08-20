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
- Red CI at label time is a non-event (no verdict) — review adds nothing the dev doesn't already see.
