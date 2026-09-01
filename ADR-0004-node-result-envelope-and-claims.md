# ADR-0004 — Node Result Envelope and Claims

Status: accepted

## Context

If the kernel is deterministic (ADR-0001) and external authority is bounded by
bindings (ADR-0003), the kernel must not "read tea leaves" from node logs or
inferred side effects to make control-flow decisions. We needed a stable output
contract and a trust model for node results, especially for non-deterministic
nodes.

## Decision

Every **Node** produces a universal **Node Result Envelope** consumed by the
kernel for control-flow, provenance, and policy. The envelope has universal
top-level fields (status, summary, artifacts, claims, provenance, references,
outputs). Node-type-specific detail lives in a nested **Node Payload**.

A **Claim** inside an envelope is a **Reference-Backed Fact** — a typed statement
tied to durable identifiers (commit SHA, issue number, page path, resource name,
URL) and associated with the relevant **External System Binding**. Narrative
assertions like "the docs are correct now" are *not* valid claims.

Claims carry a **Claim Trust Class** (`observed`, `validated`, …). **Claims from
Non-Deterministic Nodes are never authoritative on their own.** They must be
promoted by **Deterministic Validation** before the kernel may rely on them.

**Deterministic Validation must confirm both** the local artifact/state *and*
any claimed **External Side Effects** on the relevant binding when those side
effects are part of the result. A gate that only lints a local file does not
validate a claim that an issue comment was posted; the validator must confirm the
comment exists on the bound issue tracker.

## Considered options

- **Ad hoc per-node result shapes (rejected):** the kernel would store opaque
  JSON and only a few nodes would understand a few others; provenance, UI
  rendering, and policy become node-specific.
- **Trust node claims directly (rejected):** lets non-deterministic nodes smuggle
  policy decisions into free text; destroys auditability.
- **Validate local artifacts only (rejected):** "validated" would mean "locally
  consistent," not "actually happened on the bound external surface" — the
  boundary that matters most would be unguarded.

## Consequences

- Harmostes is a **deterministic fact-promotion system**: non-deterministic
  nodes may propose or observe facts, but only deterministic validators can make
  them authoritative.
- Gates are elevated from pass/fail checks to **fact-promoters**: a claim's trust
  class only reaches `validated` after deterministic confirmation.
- Provenance and audit are concrete and cross-surface, because every trusted fact
  is reference-backed and binding-linked.
- The UI, policy engine, and dead-letter/retry paths all read the same envelope
  contract.
- Amended by #298: every envelope carries `durationMs` (measured by the
  executor, persisted through the Attempt CR — the CRD schema must carry the
  field or the API server prunes it; guarded by the CRD-conformance test,
  #300). The run-detail timing waterfall renders wall-clock share from it.
