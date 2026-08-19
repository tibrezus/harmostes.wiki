# PR Review — the agent gate

> **Explanation** — why PR review is an agent behind gates, not a bot comment.

## The idea

Peer review checks two things: *does this change belong here* (architecture,
coupling, intent) and *is this change sound* (correctness, security,
performance, tests). The first is judgment; the second is mostly provable.
Harmostes splits accordingly:

- **Deterministic proof first.** CI (lint, unit, integration) and the
  architecture graph answer what can be answered mechanically. The reviewer
  does not re-run what CI already proved — but it *re-verifies* CI status and
  independently builds/tests the delta (phase 0), because nondeterminism and
  drift are things CI cannot see about itself.
- **Agent judgment second, bounded.** The `pr-review` skill runs two
  adversarial stances — the *Architect* (Coupling, Design Intent, Interface
  Stability) and the *Adversary* (Correctness, Security, Performance,
  Observability, Test Quality) — and a *Judge* adjudicates with a severity
  ladder (CRITICAL/MAJOR/MINOR/NIT). Every pillar appears in the output:
  either a finding **with cited evidence** or `N/A — (reason)`. Coverage is
  auditable without investigating everything everywhere.
- **The contract is the trust boundary.** The agent writes a structured
  envelope; the gate — deterministic code — enforces it: decision in
  {APPROVE, REQUEST_CHANGES, COMMENT}, `reviewed_sha` equal to the PR head,
  and the body ending in the exact verdict trailer
  `<!-- pr-review: DECISION @ sha -->`. A malformed, stale, or hallucinated
  review never reaches the PR. The trailer is what downstream tooling
  (dev-workflow's merge-readiness) consumes as merge currency.

## Why a label, not a hook

Adding `needs-review` is the explicit request; the workflow removes it after
posting. The agent stays out of the hot path of every push, each run's cost
is intentional and visible, and withdrawal is trivial. The poll itself is a
cheap API label check every 10 minutes — no compute per push.

## Context economics

The reviewer's advantage over the author is *not* holding the codebase in
head — it's answering sharp questions about a **delta** from minimal
context: the diff, the component graph (RIG) and C4 model when present, wiki
design pages, and targeted tool runs. The workflow assembles exactly that
(`pr-context.json` + checked-out repo + optional wiki) and the skill's Do-NOT
list forbids reading the whole repo.

## Where things live

| Piece | Home |
|---|---|
| methodology (pillars, adversaries, judge) | `pr-review` skill — tibrezus/agents |
| runtime task text | ConfigMap `harmostes-tasks/pr-review.txt` — k8s-config |
| plugins (fetch / gate / post) | ConfigMap `harmostes-pr-review` — k8s-config |
| Workflow instance | created in the harmostes UI (`/workflows/new` → `pr-review` template); thin CR in-cluster |
| manual ingress | `dev-workflow review` (CI job) — same pillars |

Operate it: [How-to Run PR Review](./How-to-Run-PR-Review).
