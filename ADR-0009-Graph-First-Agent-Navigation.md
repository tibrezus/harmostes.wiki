# ADR-0009: Graph-First Agent Navigation

**Status:** accepted (2026-09-04)
**Decides:** how workflow agents locate code — structured queries over the
project graph instead of filesystem grep expeditions.
**Evidence:** #336 measurement — a focused review session spends ~93% of wall
clock in LLM inference and ~13 of 33 tool calls on code archaeology; #337 is
the implementation.

## Context

Minimal initial context was a deliberate choice: the task carries the diff and
facts, not bulk code. The cost showed up in the session transcripts: agents
answered "where is X / what uses Y" with grep expeditions — 10+ round trips of
~25 s each, mostly spent re-deriving architecture the project already knows.

The pieces to fix this already existed:

- `rig.db` — the RIG standard's canonical SQLite artifact (components as
  build targets, dependency edges, files, symbols with an FTS5 index),
  written by `emit-rig.py` next to the rig.json it already produces. The
  worker image ships the emitter plus the Go toolchain and python3 it needs.
- pi extensions — loaded via `-e` in `PiArgs` (the `litellm-provider`
  pattern); the worker image stages them under `/extensions`.

What was missing was the query surface between the two.

## Decision

1. **One tool, structured commands.** `extensions/rig-query` registers a
   single `rig` tool: `overview | component | search | files | deps`.
   Every result is char-capped at 6000 chars (recalibrated r25: a full
   overview of a 23-component repo renders ~2.7k chars ≈ 700 tokens — the
   cap bounds the worst case, not the typical one). A targeted question
   costs a few hundred tokens — "file:line precision for a few hundred
   tokens" is the
   contract the tool is measured against.
2. **Search is substring-honest.** FTS5 ranks exact tokens; a LIKE sweep is
   merged in so camelCase names are findable (`envelope` must find
   `NodeResultEnvelope` — FTS alone tokenizes on non-alphanumerics only).
3. **SHA-exact by construction.** The graph a review navigates is generated
   from the PR's head-SHA checkout in prepare (ops configmap `workspace.sh`),
   never from the wiki's synced copy — that one describes the default branch
   and may be stale by any number of merged PRs. Reviews navigate the code
   they review. Best-effort + time-boxed (180 s): a graph-less review
   proceeds on bash; prepare never fails here.
4. **Always loaded, graceful degradation.** `PiArgs` loads the extension
   unconditionally; with no `rig.db` in the workspace the tool reports
   absence and the agent navigates as before. No workflow config is needed
   to adopt it; nothing breaks when the graph is absent.
5. **The task owns the contract.** The pr-review task instructs: `rig
   overview` first, `rig search` for location, read only the ranges search
   names, no grep/find expeditions for "where is X". The call budget drops
   25 → ~12 accordingly. The tool replaces *orientation* greps — bash stays
   for reading ranges, targeted probes, and everything a graph cannot see.

## Consequences

- **Expected:** the archaeology class (~13 calls) collapses to 2–3 rig
  queries; with the call budget at ~12, review sessions approach the
  5-minute target at current model latencies.
- **The wiki's rig artifacts keep their job** — durable, CI-synced copies
  published through wiki-lint (deterministic skip). Reviews do not consume
  them for navigation; `rig_path`/`c4_path` in pr-context remain background
  reading for design-level (huge-scope) reviews.
- **Drift rule:** `rig.db` is *written* only by rig-emit in prepare; agents
  *query* it only through the `rig` tool — never hand-rolled SQL in tasks,
  never a second emitter path.
- **Rig output is untrusted repo content.** Graph `doc`/`signature` text is
  rendered verbatim into an agent's context — the same prompt-injection
  exposure as `read`/`grep`, by parity. Reviews must treat rig hits as leads
  to verify, not as authenticated claims.
- **Component addressing:** ids are opaque (`comp-N`); the tool surfaces
  names (import paths) and accepts name tails. Agents never need to know
  ids exist.

## Validation

Live acceptance: a pr-review run on rhesadox #1800 after deploy, read from
the session transcript — archaeology calls must collapse to 2–3 `rig` calls
without a verdict-quality regression.

## Amendment (2026-12-14) — the navigation substrate moves into the store

Trigger: ADR-0028 (the Knowledge System) replaces the RIG pipeline with enola
code-graph snapshots stored per-SHA in the kernel's Knowledge Store, and
retires the static artifacts (`rig.db` as a shipped file, `Architecture.md`,
`model.c4`).

**The contract of this ADR is unchanged; the substrate beneath it changes:**

- `overview | component | search | files | deps`, the 6000-char caps, the
  substring-honest search, SHA-exactness, graceful degradation, and the
  task-owned contract all hold — queries now resolve against the store's
  per-SHA Code Graphs through kernel queries instead of a workspace
  `rig.db` file.
- The freshness contract ports verbatim: armed+stamped → the store must
  serve the expected SHA (mismatch/malformed/unreachable → REFUSED);
  armed+unstamped → serve with the unverified-graph caveat; run-level
  degradation (`graph: absent`) stays logged at worker startup.
- `extensions/rig-query` remains TypeScript and stays thin — it delegates to
  kernel queries and never embeds store logic. `TestPiargsIsLeaf` and
  `TestExtensionsSingleSource` discipline continue to hold.
- Project CIs stop publishing rig.db packages; the emit-rig action is retired
  with the RIG standard's other machinery (ADR-0028 §4). **Landed (#1108):**
  `Harmostes/harmostes`' `.github/workflows/arch.yml` (publish + kb stages) is
  deleted once a prod `code-graph` instance ingests its main SHA
  (`codegraph-harmostes-harmostes-<sha12>`, served via `graph_query` + the UI
  `/architecture` views); the other watched repos flip once each has its own
  armed code-graph instance. **Flipped 2026-12-26:** `tibrez/rhesadox`
  (`git.rezus.cloud`) got prod `code-graph-rhesadox` (created in the UI;
  `host: git.rezus.cloud` clone; Forgejo `push` webhook), ingested main
  `97f3507da73d` (`codegraph-tibrez-rhesadox-97f3507da73d`, 1839 entities /
  2803 relations, validate 0 cycles), and rhesadox#3390 retired the arch
  publish job (package/wiki/KB — compliance gate kept).
