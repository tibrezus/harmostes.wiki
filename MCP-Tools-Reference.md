# MCP Tools Reference

> **Reference** — the tools served by `harmostes mcp` (generated from the
> ops surface registry, [ADR-0025](./ADR-0025-The-Surface-Is-Generated-From-The-Ops-Registry) —
> one tool per resource × verb). Facts only;
> setup lives in [How-to: Connect Agents via MCP](./How-to-Connect-Agents-via-MCP).

Server: stdio, newline-delimited JSON-RPC (official MCP go-sdk), server
name `harmostes`, version = binary version. Every tool is a pass-through
to the [ops core](./ADR-0024-One-Ops-Core-Three-Surfaces) — the CLI and
MCP answers cannot drift. Output JSON is identical to the CLI's `-o json`.

Errors: handler failures (including not-found) return MCP **tool errors**
(`isError: true`) with the sentinel text, e.g.
`not found: workflow "ghost" in namespace "harmostes"`.

## workflow_list

List Workflow instances (what runs). No arguments.

Returns `[WorkflowSummary]`: `name`, `owner?`, `templateRef?`, `source?`,
`mode` (`graph|declarative`), `gateStatus?`, `message?`, `lastRunAt?`
(RFC3339), `triggerPending` (bool — an unconsumed
`harmostes.dev/trigger-revision` annotation), `lastProcessedRevision?`,
`age`. Sorted by name.

## workflow_get

One workflow's summary. Arguments: `name` (required).

Returns one `WorkflowSummary` — see `workflow_list`.

## workflow_trigger

Arm a manual trigger — the controller consumes the revision annotation
and starts a run. Arguments: `name` (required).

Returns `{workflow, revision, triggerPending}`. Revision is
`manual-<unixnano>` (unique — two same-second calls both fire).

## attempt_list

List attempts (the canonical history, ADR-0005), newest activity first.
Arguments: `workflow` (optional filter).

Returns `[AttemptSummary]`: `name`, `workflow` (bare name), `phase`
(`reconciling|validated|superseded|failed`), `objectiveKind?`,
`targetedState?`, `message?`, `totalRuns` (live tail + compacted, #289),
`lastRunAt?`, `createdAt?`.

## attempt_get

One attempt in full. Arguments: `name` (required).

Returns `AttemptDetail` = the summary plus: `owner?`, `desiredOutcome?`,
`primarySubject?` (`binding/object`), `runs[]` (`name`, `phase`,
`startedAt?`, `endedAt?`), `nodes[]` (`nodeID`, `runID?`, `status`
(`ok|skipped|failed`), `summary?` — one-line flattened), `evidence`
count, `compactedNote?` when history was truncated (the visible tail is
a window — ADR-0005 amendment).

## attempt_logs

A run's log tail. Arguments: `attempt` (required), `run` (required),
`tail` (optional; **default 200 when omitted**, `0` = all).

Returns `LogResult`: `attempt`, `run`, `pod?`, `container?`, `tail`,
`text?`, `podGone` (bool — Job-per-attempt GC; `note` points at the
session store), `exitCode?`, `note?`. A run name not recorded on the
attempt is refused (tool error) — forged names never reach pod logs.

## attempt_wait

Block until the attempt is terminal. Arguments: `name` (required),
`timeoutSeconds` (optional, default 1800), `pollSeconds` (optional,
default 3).

Returns the final `AttemptDetail`. On timeout: tool error naming the
phase it stalled in (`still "reconciling" after …`). These bounds are
interface defaults of the tool call, not fleet decisions.

## template_list

List WorkflowTemplates (what can run). No arguments.

Returns `[TemplateSummary]`: `name`, `description?`, `prepare` (plugin
name), `agent` (skill path, else model id, else `—no agent—`), `deploy`
(plugin name), `age`. Sorted by name.

## template_get

One template in full. Arguments: `name` (required).

Returns `TemplateDetail`: the summary plus `scope[]` — the declared
instance-config params (`name`, `kind`, `label?`, `description?`) the UI
form renders from.

## graph_query

One SHA-pinned query against a code graph in the Knowledge Store (KS-8,
ADR-0028 §4 — the re-platformed rig query surface). Co-located access
only: the server resolves the store root from `--knowledge-root` or
`$HARMOSTES_KNOWLEDGE_DIR` (the knowledge PVC mount); without it the
tool errors — SQLite is served where it lives, never over a network
mount.

Arguments: `repo` (required — canonical repo identity), `sha` (revision
pin, 7..40 hex — the scope key is the pin folded exactly as the
importer folds the receipt's commit), `op` (`overview` default | `entity` | `search` | `routes`
| `deps` | `unresolved` | `callers` | `callees` | `impact` | `path` | `implementations` | `context` | `dead-code` | `cycles` | `affected` | `diff`),
`target` (entity id or exact name for
`entity`/`deps`/`unresolved`/`callers`/`callees`/`impact`/`path`/`implementations`/`context`;
search query for `search`), `limit` (row cap, default 40, max 200; also
caps each `diff` list), `reverse` (`deps` only — incoming edges, the
blast radius), `depth`
(`impact` only — reverse BFS depth 1..5, default 2; `context` — 1..2,
default 1; `affected` — reverse reachability 1..5, default 1), `to`
(`path` only — the destination entity id or exact name; `diff` — the
OTHER revision to compare against, a sha 7..40 hex), `kinds`
(optional allowlist: edge kinds for `callers`/`callees`/`impact`/`path`/
`implementations`/`context`/`cycles`/`affected`; ENTITY kinds for
`dead-code`, replacing the entry-kind policy), `budget` (`context`
only — character budget 500..20000, default 6000), `files` (`affected`
only — changed paths, e.g. `git diff --name-only`), `testsOnly`
(`affected` only — keep test entities only).

**Search DSL** (`op=search`, shared by the CLI, the MCP tool and the UI
search box — one parser in the store):

- Free-text words are the FTS term (a LIKE sweep merges substring/
  camelCase hits, the rig contract).
- `kind:<entity kind>` — exact (`kind:route`).
- `path:<prefix or glob>` — component-boundary prefix (`path:internal/graph`
  matches `internal/graph/x.go`, never `internal/graphql/x.go`), or a
  `path.Match` glob (`path:server/*.pb.go`; `*` does not cross `/`).
- `language:<lang>` — exact entity attribute `language`, case-insensitive.
- `generated:true|false` — the deterministic generated/vendored flag the
  importer stamps on every entity (`*.pb.go`, `zz_generated*`, `*_gen.*`,
  a `vendor/`/`node_modules/`/`third_party/` component, or enola's
  `synthetic` prop). Generated matches are **damped**: every
  non-generated match ranks before every generated one, each group
  keeping its relevance order (FTS `rank`, then id).
- An **unknown `key:` value** refuses naming the supported keys — a typo
  never silently becomes an FTS phrase. Conditional conflicts
  (`kind:route kind:symbol`) and a non-bool `generated:` refuse too.
- The parsed filters are echoed in the result's `filters` map
  (`kind`/`path`/`language`/`generated`); a plain text search echoes none.

**Traversal ops** (deterministic — BFS order and tie-breaks are fixed,
so repeated calls return identical JSON; they walk the relations the
import actually landed, so a miss is not evidence of absence):

- `callers` / `callees` — direct incoming / outgoing edges of `target`
  (kind-filtered). Returns the kept `relations` plus their neighbour
  `entities`, sorted by id (a capped edge list never resolves
  neighbours it did not return).
- `impact` — reverse BFS over incoming edges up to `depth` (the blast
  radius). `entities` are the affected entities, each carrying `hops`
  (distance from the target; the target itself is `entity`, not in
  `entities`); `relations` are the BFS discovery edges (one per
  affected entity). `limit` caps affected entities; `truncated` marks a
  capped answer.
- `path` — shortest directed path from `target` to `to` over the allowed
  kinds (BFS over outgoing edges; ties broken by ascending endpoint
  id). Returns `steps` (`{from, to, kind}` in traversal order) and
  `entities` as the path's nodes in path order. No path is an honest
  empty answer with a `note` naming the kinds searched — not an error.
  `limit` does not cap a path (a half-path would be wrong); the walk
  stops the first time it reaches `to`.
- `implementations` — `implements` / `extends` / `overrides` neighbours
  of `target` in either direction (a struct points at its interface, an
  interface is pointed at by its implementations). When the snapshot's
  relation vocabulary carries none of those kinds, the answer is empty
  with a `note` naming the kinds that do exist — never a fabricated
  match. A `kinds` filter narrows the set further.

The scope is derived by the SAME functions the importer used
(`SlugFor`/`ShortSHA` → `codegraph-<slug>-<sha12>`) — write and read
cannot drift. Because scope-name folds collide (`my/org-widgets` and
`my-org/widgets` derive one scope), the importer stamps the UNFOLDED
identity (`ingested_repo`) on every entity and every query verifies it:
a colliding caller is refused with the foreign identity named — never a
foreign graph with satisfied-looking provenance. Pre-stamping scopes
fail closed (re-run the workflow to query them). Every answer echoes
`scope` + `revision` (the pin actually served).

**Status first (`graph_status`)** when you do not know a pin: it lists
the repo's ingested revisions (`sha12` + full stamped revision), their
counts, stamps and import age, plus the code-graph workflows watching
the repo. Refusals name the next step: an unpinned query points at
`graph_status` for the `<sha12>` pins; an unknown revision lists the
ingested ones and points at `graph_status` for the watching workflow;
a repo with nothing ingested points at the code-graph workflow.

**SHA-pin contract (the RIG_EXPECTED_SHA analog at the query layer):**
with `RIG_EXPECTED_SHA` armed on the server, an omitted `sha` serves the
armed revision, and a caller `sha` that does not prefix-match it is
REFUSED (`mismatch`); with `RIG_REQUIRE_SHA=1` also armed, an omitted
`sha` refuses (`unchecked`). The arming is REPO-SCOPED: the worker
stamps `RIG_EXPECTED_REPO` (the reviewed repo) next to the sha, and the
armed pin governs only that repo's queries — every other repo falls
back to caller-pin-required, so an armed review session does not
dead-end cross-repo reach. Unarmed, an omitted `sha` refuses — the
store never picks a revision for you. A pin with no ingested scope
refuses and lists the revisions that ARE available for the repo slug
(indistinguishable-from-missing is not good enough). Coverage boundary,
carried over from rig: only enola-indexed kinds are in the graph — a
miss is not evidence of absence.

**Edge evidence and parked edges** (#1135): every returned edge carries
`attributes` — the evidence the importer recorded: `snapshot_id`,
`target` (the peer's name), the matched-route trio (`confidence`,
`method`, `route`), and any scalar wire extras the extractor emitted on
the relation (e.g. `target_origin: stdlib`). An edge whose target is
OUTSIDE this scope is **parked**, not dropped: `overview` reports
`pendingRelationCount` (edges the scope holds that point into another
scope), and `op=unresolved` with a `target` entity lists the parked
edges touching it (both directions), with the external peer unresolved
and the local endpoints as `entities`. Parking is promoted into a real
relation only when a writer lands a second snapshot into the **same** scope
carrying the target. Current code-graph scopes are immutable per (repo, SHA)
(`codegraph-<slug>-<sha12>`): a re-import is the same snapshot and cannot
promote anything, so parked edges stay in `pendingRelationCount` /
`unresolved` for now. Promotion is the forward seam for a future writer —
`promoted=0` must not be read as "nothing was promotable".

**Context dossier** (`op=context`, also served by the dedicated
[`graph_context`](#graph_context) tool): the subject entity plus its
neighbours up to `depth`, grouped by (direction, relation kind) and
fitted into a deterministic character budget.

- `context.subject` is the target entity; `context.groups[]` each carry
  `direction` (`out` = edges leaving the subject, `in` = edges pointing
  at it), `kind`, `entities` (sorted non-generated first, then name,
  then id) and the `edges` that reached them.
- Groups are ordered by (direction, kind); truncation drops from the
  tail of the last group, then whole groups from the end — a group
  header never survives without an item.
- `context.budget` echoes the requested budget; `context.usedChars` is
  the canonical JSON length of the payload content (subject, groups,
  depth, truncation markers) — the measure the budget is enforced on,
  echo fields excluded. `context.depth` echoes the depth used.
- `context.truncated` + `context.truncatedReason` say why anything was
  cut: `budget` (items were dropped to fit) or `subject-exceeds-budget`
  (even the subject alone overruns — it is returned anyway, marked).
- Entities carry `file`/`line` POINTERS into the caller's own checkout:
  the store holds locations and descriptions, never source text — read
  the file at the returned `file:line`. Nothing here is source.

**Analytics ops** (deterministic, no schema change — each walks the
relations the import actually landed; same input ⇒ identical JSON):

- `dead-code` — entities that are the target of NO relation, ordered
  `(kind, name, id)`, each row carrying `reason: "no-incoming-relations"`.
  Entry-point kinds `route`, `test`, `file`, `module` are excluded by
  default (an unreferenced root is normal); a `kinds` filter names
  ENTITY kinds and REPLACES that policy (`kinds: ["module"]` lists
  unreferenced modules). `limit` caps rows, `truncated` marks the cut.
  Parked edges never make an entity "referenced" (their target is
  outside the scope).
- `cycles` — strongly connected components over the import/dependency
  relation family. With no `kinds` allowlist the family is derived from
  the snapshot's ACTUAL relation census (`imports`, `import`,
  `depends_on`, `depends`, `dependency`, `dependencies` — intersected
  with what exists); a census carrying none of them answers empty with a
  `note` naming the kinds that do exist. A component counts when it holds
  more than one entity or a self-edge; cycles sort by (smallest entity
  id, size), entities inside a cycle by id. `kinds` narrows the walk to
  the relation kinds named. The ops core has no exit code — the CLI's
  `--fail` turns the answer into a CI gate (exit 1, output still
  printed).
- `affected` — the entities a changed-file set touches: `files`
  (required — the changed paths, e.g. `git diff --name-only`), seeds are
  entities whose `file` attribute is one of those paths (`hops` 0,
  omitted), expanded by REVERSE reachability (who points at what
  changed) up to `depth` (default 1, max 5), kinds filterable, capped by
  `limit` with `truncated`; `edges` are the BFS discovery edges and
  each reached entity carries `hops`. `testsOnly` narrows the result to
  test entities — the enola census kind `test` when present, else the
  path fallback: the file base name containing `_test.` or a
  `test`/`tests` path component. Unknown paths answer empty, not an
  error.

**`diff`** (`op=diff`, also served by the dedicated
[`graph_diff`](#graph_diff) tool / CLI `graph diff`): the pure set
difference between two INGESTED revisions of one repo — `to` is the
other revision (both go through the same existence/identity checks; a
missing revision refuses and lists the ingested ones). `diff.addedEntities` /
`diff.removedEntities` (entities by content-hash id — a move, same name
with a changed file, shows as remove + add, never a rename),
`diff.addedEdges` / `diff.removedEdges`, and `diff.addedCounts` /
`diff.removedCounts` (entity kind counts per side). Lists are sorted
(entities by kind, name, id; edges by from, to, kind) and EACH is capped
by `limit` with `truncated`. Same revision → empty difference.

Returns `{scope, repo, revision, op, ...}` plus the op's payload:
`kindCounts` + `relationKindCounts` + `pendingRelationCount` (overview),
`entity` dossier with `relations` (entity), `entities` + `filters`
(search), `relations` of kind `matched-route` (routes), `relations`
from/to the target (deps), `relations` + `entities` (unresolved),
`entities` + `relations` + `hops` (impact), `steps` + `entities`
(path), `entities` + `relations` (callers/callees/implementations),
`context` (context), `entities` + `reason` (dead-code), `cycles`
(cycles), `entities` + `edges` + `hops` (affected), `diff` (diff), and
`note`, an honest qualifier on an empty or bounded answer. `truncated`
marks a capped answer.

## graph_status

What is ingested for one repo in the Knowledge Store and what watches
it — the first call when you do not know a `<sha12>` pin. Same ops
implementation behind CLI `graph status <repo>` and the MCP tool.

Arguments: `repo` (required — canonical repo identity, `owner/name`).

Returns `{repo, slug, revisions?, watching?, note?}`:

- `revisions[]` — one per ingested code-graph scope, newest import
  first: `scope`, `sha12` (the scope-key pin a query takes), `revision`
  (the full commit the scope stamped; falls back to `sha12` on scopes
  imported before the stamp existed), `entities`, `relations`,
  `ingestedRepo`, `importedAt` (scope file mtime, RFC3339), `age`, and
  `err` on the per-row degrade (an unreadable scope names its failure
  instead of vanishing).
- `watching[]` — the code-graph-template workflows whose `config.repo`
  names the repo: `name`, `template`, `disabled`, `triggerPending`,
  `lastAttempt{name, revision, phase, lastRunAt}` (newest attempt by
  run time, then name).
- `note` — the honest qualifier: no scope ingested for the repo, no
  watching workflow, or a degraded cluster half (`workflow state
  unavailable…`, `attempt state unavailable…`). An unknown repo is an
  empty `revisions` with a note, never an error.

## graph_context

The bounded context dossier for ONE entity — the agent's "what is
around this symbol" read, without the multi-round-trip of search +
entity + deps. Same SHA-pin contract and scope/identity verification as
[`graph_query`](#graph_query); same ops implementation behind it (CLI
`graph context`, `graph query ... context`, MCP `graph_query`
`op=context`) — the descriptions differ, the behaviour cannot.

Arguments: `repo` (required), `sha` (revision pin 7..40 hex — required
unless `RIG_EXPECTED_SHA` is armed), `target` (required — entity id or
exact name), `depth` (neighbourhood depth 1..2, default 1), `kinds`
(optional edge-kind allowlist; empty = every kind), `budget` (character
budget 500..20000, default 6000 — out of range refuses, never clamps).

Returns the `GraphQueryResult` envelope with `context` populated:
`subject` + `groups[]` (`direction` `out`/`in`, `kind`, `entities`,
`edges`) + `depth` + `budget` + `usedChars` + `truncated` +
`truncatedReason` (`budget` | `subject-exceeds-budget`).

Semantics:

- **Pointers, not source.** Entities carry `file`/`line` into the
  caller's own checkout; the store holds locations and descriptions,
  never source text. Read the file at the returned `file:line`.
- **Deterministic budget.** `usedChars` is the canonical JSON length of
  the payload content; the budget is enforced on exactly that measure.
  Truncation drops the tail item of the last group (groups ordered by
  (direction, kind); entities inside a group by non-generated first,
  then name, then id), then whole groups from the end. A group header
  is never left without an item.
- **Honest overrun.** If the subject alone exceeds the budget, it is
  returned anyway with `truncated: true` and
  `truncatedReason: "subject-exceeds-budget"` — never an error, never a
  silent cut.
- **No invented ranking.** Grouping and ordering come from the graph's
  own edges only (no LLM, no vector score); the same input yields
  identical JSON bytes.

## graph_diff

The revision-to-revision set difference of one repo's code graph — the
deterministic "what did this push change in the graph" read (one
immutable scope per SHA makes it a pure set difference). Same pin and
identity checks as [`graph_query`](#graph_query) on both revisions; the
same ops implementation behind it (CLI `graph diff`, MCP `graph_query`
`op=diff`).

Arguments: `repo` (required), `sha` (the BASE revision pin, 7..40 hex —
required unless `RIG_EXPECTED_SHA` is armed), `to` (required — the other
revision to compare against, 7..40 hex; both must be ingested or the
refusal lists the ingested revisions), `limit` (cap per list, default
40, max 200).

Returns the `GraphQueryResult` envelope with `diff` populated: `from`,
`to`, `addedEntities`, `removedEntities`, `addedEdges`, `removedEdges`,
`addedCounts`, `removedCounts`. Entity ids are content hashes — a move
shows as remove + add, never a rename. Each list is sorted
deterministically and capped by `limit` (`truncated` marks a cut).

## graph_gc

Knowledge Scope retention: keep the newest `keep` code-graph scopes per
repo and remove the rest. Every push creates a new immutable scope file
(`/knowledge/codegraph-<slug>-<sha12>.db`) and nothing else pruned them.

Arguments: `repo` (optional — limit to one repo: canonical identity,
scope slug, or slug fold; empty = every repo), `keep` (REQUIRED, 1..500
— a deployment decision value supplied by the k8s-config scheduled
manifest, never a kernel default; out of range refuses), `dryRun`
(optional — print the plan, delete nothing; do this first).

Semantics:

- Scopes group by repo (the unfolded `ingested_repo` stamp; legacy
  unstamped scopes fall back to their slug) and order newest import
  first (scope file mtime — the durable write-side timestamp — with the
  revision as tie-break); everything past `keep` is removed.
- A scope whose revision has an active (non-terminal) attempt is kept
  regardless of rank and marked `protected` (best effort: an unavailable
  API protects nothing).
- Refuses `keep < 1`, `keep` above the kernel's safe ceiling (500), and
  to plan over an unreadable scope (never act blind). A wiki scope is
  never considered.
- Returns `{keep, dryRun, scopes[{scope, repo?, revision, sizeBytes,
  importedAt, kept, removed?, protected?}], removed, reclaimedBytes}` —
  `removed` counts the scopes marked `removed` (in a dry run: the plan;
  nothing is deleted), `reclaimedBytes` the bytes those removals free.

## connectionprofile_list

List external-system profiles. No arguments.

Returns `[ConnectionProfileSummary]`, sorted by name: `name`,
`hostFamily?`, `apiBaseUrl?`, `webBaseUrl?`, `authTransport?`,
`webhookVerify?`, `webhookSecret?` — the secret **name**, never its
contents — and `age`.

## connectionprofile_get

One profile in full. Arguments: `name` (required). Returns one
`ConnectionProfileSummary` (same shape as the list above).

## agentprofile_list

List agent environments. No arguments.

Returns `[AgentProfileSummary]`, sorted by name: `name`, `harness?`
(pinned runtime, e.g. `pi@1.3.0`), `extensions` (universal-set count),
`models` (time-windowed schedule count), `age`.

## agentprofile_get

One agent environment in full. Arguments: `name` (required). Returns
one `AgentProfileSummary` (same shape as the list above).

## Configuring the server

```json
{ "mcpServers": { "harmostes": { "command": "harmostes",
                                 "args": ["mcp", "-n", "harmostes"] } } }
```

Globals: `-n/--namespace`, `--context`, `--kubeconfig`. The server sees
what the kubeconfig sees.

The server populates the MCP **`Instructions`** field with a short
truthful guide the client surfaces to its agent: the tool list
(`graph_status` / `graph_query` / `graph_context` / `graph_diff` /
`graph_gc`), the SHA-pin rule (pass a `<sha12>` from `graph_status`, or
rely on the armed `RIG_EXPECTED_SHA` for the reviewed repo), that the
store is co-located (no network), that `graph_context` returns
`file:line` pointers and never source text, and the budget/truncation
semantics (`truncated` + `truncatedReason`: `budget` |
`subject-exceeds-budget`).
