# ADR-0018: The Pillar Checklist Is Owned by the Skill and Seeded by Machinery

Status: Accepted · Date: 2026-10-22 · Relates: ADR-0017 (asynchronous pillar scan), ADR-0016 (compounding context), #739 (pillar-todo extension + workspace manifest), tibrezus/agents#82 (playbook seeding contract)

## Context

The pillar set (Boundaries, Design intent, Interface stability, CI cost,
Correctness, Security, Performance, Observability, Test quality) lives in
the pr-review skill's playbook — but the checklist the reviewer actually
worked was **re-typed by the agent every round** from the task text. That
cost turns on every round and invited drift: the walked list was whatever
the model chose to write down.

## Decision

The checklist is **seeded, never rebuilt**. Four halves with strict
ownership:

1. **The skill owns the pillar set** — the playbook's `## ` headings (the
   block before `## Hardened checks`) are the single source. Changing the
   pillars is a skill PR; no code changes.
2. **The workspace block only parses** — it extracts the served playbook's
   headings into `/workspace/pillar-todos.json` (golden-tested against the
   block-before-Hardened-checks marker, so playbook edits re-flow without
   code).
3. **The extension only seeds fresh sessions** — the in-tree
   `pillar-todo` extension (pi's todo-tool contract: state persists in
   tool-result details, reconstructed from the session branch) seeds the
   list from the manifest **only when the branch carries no todo history
   at all**. Any `todo` toolResult in the lineage — even a `clear` — means
   the branch owns the state: ticks persist across rounds through the
   session lineage (ADR-0010). A round that died before ever calling the
   tool is indistinguishable from fresh and gets a fresh checklist.
4. **The tool persists, the agent works** — ticks happen per pillar as
   findings are proven and posted (ADR-0016); "clear and reseed" for a
   deliberate full re-sweep is an explicit `seed` action that re-reads
   the manifest (session_start fires once per session, so without it a
   cleared list was a one-way door — fixed in review).

The method stays in the playbook; the task text carries only environment
facts (where the manifest is, that the list arrives seeded, that it
persists). The task text is pinned against methodology regrowth.

## Why it matters (verified live)

- **Zero checklist-building turns.** The first verification round's first
  `todo list` returned all nine pillars, unticked, in playbook order —
  nothing re-typed, nothing drifted.
- **Per-pillar progress is lineage evidence.** `todo` toolCalls per pillar
  (what was checked, in what order, when ticked) land in the session
  lineage — pillar independence is now a query, not prose.

## Consequences

- The seeding chain has three seams (playbook → manifest → session), each
  golden- or unit-tested; a malformed manifest poisons the seed to an
  empty, working tool rather than a wrong checklist.
- Resumed sessions keep branch ticks (persistence through the lineage);
  the fresh-vs-resumed boundary is the "no todo history" rule above,
  pinned by tests in both directions.
- Implementation: #739; the in-tree extension follows the rig-query
  pattern (typebox-only devDeps, load-probed in both Dockerfiles).
