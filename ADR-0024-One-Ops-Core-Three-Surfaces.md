# ADR-0024: One Ops Core, Three Surfaces

Date: 2026-12-06 · Status: accepted · Issue: [#996](https://github.com/Harmostes/harmostes/issues/996)

## Context

Harmostes was operable only through raw `kubectl` incantations (annotation
triggers, CR reads, pod-log plumbing) and a web UI for humans. Every agent
and operator re-derived the same incantations from the wiki and the skill.
The platform needed to be *delivered* as a suite: a CLI, an MCP server, an
agent skill, and docs — without four diverging implementations.

The seams all existed: the controller consumes `harmostes.dev/trigger-revision`
annotations, pods carry `harmostes.dev/attempt` labels, the UI already knew
how to discover run pods and stream logs, and attempt phases have a closed
vocabulary (`reconciling | validated | superseded | failed`).

## Decision

**One operations core, three surfaces over it.**

`internal/ops` holds the typed operations — list/get/trigger workflows,
list/get/logs/wait attempts, list templates — against a kubeconfig-driven
controller-runtime client. The `harmostes` CLI renders its summary structs
(tables for humans, `-o json` for scripts); the `harmostes mcp` server
serves the same structs as MCP tools over stdio. The agent skill documents
both; the wiki references them.

The **summaries, not the CRD structs, are the surface contract**: CLI
tables and MCP tool schemas stay stable while the CRDs evolve.

## Consequences

- **No drift is structural, not disciplinary.** A new op lands once in
  `internal/ops`; every surface gains it in the same commit.
- **Single-sourcing extended.** Pod container resolution, exit codes, and
  attempt terminal phases moved to `internal/k8s` and the `api` package —
  the UI was migrated onto them; its tests prove the seams.
- **Bounds respected.** The CLI/MCP see what their kubeconfig sees; no
  in-cluster identity, no Dapr/timeline access from the laptop (the
  Attempt CR remains the canonical index — ADR-0005), no decision values
  (AGENTS.md: logic only).
- **Delivery is the release machine.** GoReleaser ships the CLI
  (darwin+linux × amd64+arm64 — a laptop tool, unlike the linux/amd64
  cluster binaries) in every release archive.
- **Non-goal (recorded):** no HTTP API server / remote auth. The
  kubeconfig path matches how operators work today; a server API with
  token auth is a later decision if a need materializes.

## Alternatives considered

- **kubectl wrapper scripts** — rejected: stringly-typed, untestable, and
  three hosts would still drift.
- **HTTP API + CLI over it** — rejected for now: needs an auth story
  (Authentik SSO is UI-grade, not CLI-grade); kubeconfig is already the
  operator's credential, and agents run where it exists.
- **Separate MCP server binary** — rejected: two artifacts to ship, one
  version matrix more; `harmostes mcp` keeps one binary as the suite.
