# ADR-0025: The Surface Is Generated From The Ops Registry

Date: 2026-12-06 · Status: accepted · Follows [ADR-0024](./ADR-0024-One-Ops-Core-Three-Surfaces)

## Context

ADR-0024 landed the suite (CLI, MCP, skill over one ops core), but the
coupling between the API surface and the commands was a hope: the CLI's
dispatch switch, help text, and the MCP tool registrations were
hand-copied structures that happened to mirror the CRD surface. Nothing
forced them to grow when the API grows — exactly the drift class the
fork's feature matrix (generative residue → graduate) was built to kill.

## Decision

**The ops surface registry is the tracked contract.** `internal/ops`
holds one `Capability` per resource × verb; everything structural
generates from it:

- **CLI**: help text, per-noun usage, verb validation, and
  unknown-command suggestions render from the registry (`resource.go`).
  Adding a Capability makes the command appear in the structure with no
  hand-editing. Verb *bodies* stay hand-written — they are semantics
  (flags, behavior), not structure.
- **MCP**: one tool per Capability, registration generated; a
  capability without a typed handler fails loudly at startup.
- **Conformance gate, fork-matrix polarity**:
  `TestRegistryCoversScheme` goes RED when `api/v1alpha1` registers a
  resource with no surface entry (generative residue: implement the
  verbs or declare the resource `NotSurfaced` with a reason), and red
  the other way for registry entries without scheme backing.
  Probe-proven with a phantom resource.
- **`NotSurfaced` is a mechanism, not prose** (#1012): a
  `map[string]string` in `registry.go` — Kind → reason naming the
  reviewing PR. The gate checks it bidirectionally: a declared Kind the
  scheme doesn't register is red, as is a declaration on a resource
  that *has* capabilities. Deliberate, visible, reviewable — never a
  silent skip.

The harmostes API surface is **CRD-shaped** — the scheme's persistable
objects are the "endpoints" (there is no HTTP API; ADR-0024's
non-goal stands). If a server API ever lands, the registry gains a
transport dimension; the gate's shape survives.

## Consequences

- **Hand-in-hand is mechanical.** New resource → gate red → implement
  list/get (the floor every resource carries) → green. Resource-specific
  verbs (trigger, logs, wait) extend deliberately.
- **Residue was made real immediately**: `ConnectionProfile` and
  `AgentProfile` were scheme resources with no surface — the gate's
  first catch in design review. Both now surface list/get (secret NAMES
  only, never contents); `template get` completes the floor.
- **Docs are gate-pinned, not generate-adjacent** (#1012): CI checks out
  the wiki and asserts every generated inventory line (CLI-Reference)
  and every `noun_verb` tool header (MCP-Tools-Reference) is present —
  the docs are the human rendering of the same table, and the same-train
  discipline is mechanical.

## Alternatives

- **kubectl-style live discovery** — rejected: harmostes' verbs are
  semantic (trigger, logs, wait), not REST verbs; discovery alone can't
  express them, and offline help/testing needs a static contract.
- **Full command codegen (Go generate)** — deferred: today the registry
  drives validation + help + MCP registration; generating the flag
  bodies too buys little (they're the semantics) at real complexity.
