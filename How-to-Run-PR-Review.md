# How to Run PR Review

> **How-to** — get the agent gate to review a PR.

The reviewer is the `pr-review-harmostes` Workflow CR: a schedule-driven poll
of the `needs-review` label. The label is the request; removing it (done
automatically after posting) is the withdrawal.

## Request a review

```bash
gh pr edit 123 -R tibrezus/harmostes --add-label needs-review
```

Within the poll interval (10 min) the workflow runs: `pr-fetch` (context
assembly: metadata, diff, repo checkout at head, CI status) → **agent** (the
`pr-review` skill: 8-pillar adversarial review with deterministic proof) →
`pr-review` gate (output contract) → `post-review` (posts to the PR, removes
the label).

## Read the result

The review lands on the PR as a comment, structured:

```
## Adversarial Review
### Architectural Fit      — Coupling / Design Intent / Interface Stability
### Adversary Findings     — Correctness / Security / Performance / Observability / Test Quality
### Verdict                — APPROVE | REQUEST_CHANGES | COMMENT + reasoning
<!-- pr-review: DECISION @ <sha> -->
```

Every pillar shows either a cited finding or `N/A — (reason)`. The trailing
comment is the **verdict trailer**: decision + exact reviewed SHA — the
merge-currency token dev-workflow's `dw_merge_readiness` consumes.

## What the workflow guarantees

- The gate **rejects** a review whose `reviewed_sha` ≠ PR head or whose body
  lacks the exact trailer — a stale or malformed review never posts.
- Red CI → REQUEST_CHANGES by instruction (the agent verifies CI status
  itself; it never reviews a red delta as if it were green).
- Withdraw mid-run: delete the label; the next poll no-ops.

## Adding another repo

The workflow's scope (`repos`) is instance config, created with the workflow
in the UI. To change it: **Delete** the workflow on its detail page, then
**New Workflow** again with the extended repo list (both UI actions; the
workflow is a thin template instance, so recreating costs nothing). A
separate workflow per repo-set is fine too — the poll is cheap (label check
via API).

## Standing up a new reviewer (other label, wiki context)

Copy the CR; the config keys are `label`, `repos`, `wiki` (a wiki clone for
Design-Intent evidence). Everything else stays.

See also: [PR Review design](./PR-Review-Workflow) (why), the
[pr-review skill](https://github.com/tibrezus/agents/tree/main/skills/pr-review)
(methodology), [Gate Catalog](./Gate-Catalog).
