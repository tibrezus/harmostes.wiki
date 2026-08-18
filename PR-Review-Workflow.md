# PR Review — the agent gate

> **Explanation** — why PR review is an agent behind gates, not a bot comment.

## The idea

Peer review checks two things: *does this change belong here* (architecture,
coupling, intent) and *is this change sound* (correctness, security,
performance, tests). The first is judgment; the second is mostly provable.
Harmostes splits accordingly:

- **Deterministic proof first.** CI (lint, unit, integration) and the
  architecture graph answer what can be answered mechanically. The reviewer
  does not re-run what CI already proved.
- **Agent judgment second, bounded.** The `pr-review` template runs an agent
  session over the diff with two adversarial roles — the *Architect* (structural
  fit) and the *Adversary* (behavioral soundness) — and a *Judge* adjudicating.
  Each pillar the diff doesn't exercise is marked N/A: coverage stays visible
  without bloating every review.
- **The envelope is the contract.** The review lands as a structured NodeResult
  envelope (verdicts per pillar, citations to code), posted to the PR. It is
  advisory to humans, authoritative to nothing — same rule as every other node.

## Why not a hook

Labels drive it (`needs-review` by default): adding the label is the explicit
request; removing it withdraws. That keeps the agent out of the hot path of
every push and makes each run's cost visible and intentional.

## Where the bodies are buried

The pillar method and adversarial protocol live in the `pr-review` skill
(`.agents/skills/pr-review`); the fetch/post plugins in the
`harmostes-pr-review` ConfigMap (k8s-config). The wiki page you are reading
explains the design; the [how-to](./How-to-Run-PR-Review) runs it.
