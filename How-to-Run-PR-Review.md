# How to Run PR Review

> **How-to** — get the agent gate to review a PR.

The `pr-review` template reviews PRs that **ask for it** — a label, not a
hook. ([Why](./PR-Review-Workflow))

## On-demand (a single PR)

Label it on the host:

```bash
gh pr edit 123 -R tibrezus/harmostes --add-label needs-review
```

An instantiated pr-review workflow (schedule-driven) picks it up within its
poll interval; the review posts to the PR as the gate envelope. Withdraw by
removing the label.

## Standing reviewer (a repo or set)

Instantiate from the template (one-time, k8s-config MR):

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata: { name: pr-review-harmostes, namespace: harmostes }
spec:
  templateRef: { name: pr-review }
  source:
    kind: schedule
    schedule: "*/10 * * * *"
  config:
    label: needs-review
    repos: ["tibrezus/harmostes", "tibrezus/agents"]
```

Field reference: [Workflow CRD Reference](./Workflow-CRD-Reference).

## In CI (deterministic-first)

The `dev-workflow` skill's `review` subcommand runs the same pillar method
inside a pipeline job — use it when the review must be a required check.
Agent runs in-platform; CI consumes the verdict.

## Reading the output

The envelope reports per-pillar verdicts (coupling, correctness, security,
performance, observability, tests, …) with citations, and marks non-applicable
pillars N/A. Treat verdicts as review input, not as CI status: the merge
decision stays with the human (or the explicit `auto-merge` opt-in).
