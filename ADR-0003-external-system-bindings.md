# ADR-0003 — External System Bindings

Status: accepted

## Context

Workflows interact with external systems — GitHub, GitLab, Forgejo, Codeberg —
and with their distinct surfaces: repositories, issue trackers, wikis, review
systems, releases, webhook origins. The codebase conflated these under the word
"platform" (a git-host token label, a repo field, a colloquial substrate), and
stuffed host-specific logic into plugin args ad hoc. We needed a first-class model
for *which external surfaces a workflow is allowed to touch, and how*.

## Decision

A **Workflow** carries multiple **External System Bindings**. A binding is:

- **surface-specific**, not host-wide: it carries a **Surface Contract**. Related
  surfaces on the same host (repo, issues, wiki) are distinct bindings.
- classified by a small kernel-recognized **Canonical Surface Kind**
  (`repository`, `issue-tracker`, `wiki`, `review`, `release`, `webhook-origin`).
- tied to a trusted **Connection Profile** that defines how Harmostes speaks to
  that host family (transport, auth, webhook verification, API behavior).
  Workflows declare *which surfaces*; profiles define *how to talk to them*.

The set of declared bindings defines the **Binding Authority Boundary** of a
Workflow. This boundary is **static**: nodes may create or observe objects
*within* a declared binding at runtime (an issue number, a commit SHA, a wiki
page), but they may **not** create new bindings or expand authority at runtime.

Nodes request explicit **Surface Capabilities** against bindings
(`repository.read`, `repository.push`, `issue-tracker.comment.write`,
`wiki.page.write`, `webhook-origin.verify`, …). The kernel enforces **Capability
Policy** before execution: binding presence does not imply blanket access.

## Considered options

- **One host-wide binding (rejected):** collapses repo vs issues vs wiki, forces
  plugins to guess API shape, and makes capability policy impossible.
- **Nodes may discover/synthesize bindings at runtime (rejected):** lets agents
  and plugins silently expand trust scope; makes validation and audit
  impossible; violates the static-authority requirement.
- **Host mechanics inline per workflow (rejected):** duplicates transport/auth
  logic across every workflow; conflicts with the rule that Harmostes' own
  platform behavior changes only through development or trusted internal config.

## Consequences

- Workflow specs declare surface identity + role + capability intent; they do
  not duplicate GitHub/GitLab/Forgejo mechanics.
- Every external side effect can be validated against a known binding (ADR-0004).
- Multi-tenant safety is enforceable: authority is explicit, declared, and
  capability-scoped.
- The word "platform" is retired for this concept; it remains only as a legacy
  git-token label.
