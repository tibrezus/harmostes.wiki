# How to Run a PR Review

> **How-to** — request an adversarial review of a pull request.

*Diátaxis: the explanation lives in [PR-Review-Workflow](PR-Review-Workflow.md).*

## The procedure

1. **Your PR's CI must be green at its head SHA.** The gate reads the repo's
   merge rules — whatever the repo requires to merge is what review waits on.
2. **Set the `needs-review` label** (the UI toggle or
   `dw request review <pr#>` — equivalent ingress; the skill also guards
   against labeling red-CI heads).
3. **Wait.** The webhook wakes the gate immediately; green + label → the
   review runs (minutes). Pending CI → the gate stays armed and proceeds the
   moment CI turns green. Red CI → nothing happens (fix CI first).
4. **Read the verdict** on the PR conversation — it ends with
   `<!-- pr-review: DECISION @ sha -->`. `REQUEST_CHANGES` → address
   findings, push, re-label. `APPROVE` → merge.

## Re-review after a push

The label survives pushes until a verdict posts. A push moves the head → the
gate re-arms at the new SHA → waits for green → reviews the new head. A
verdict only ever posts at the exact SHA it reviewed; if the head moved
mid-review, no post happens and the new head gets a fresh review instead.

## What the reviewer needs from you

- A PR body that says *what* and *why* (the reviewer audits claims vs. diff).
- CI that proves the delta (the reviewer re-verifies independently).
- A design context if the change is structural: the repo's `CONTEXT.md`,
  ADRs, or the wiki RIG give the Architect stance its ground truth.
