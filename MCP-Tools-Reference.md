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
| `deps`), `target` (entity id or exact name for `entity`/`deps`; search
term for `search`), `limit` (row cap, default 40, max 200), `reverse`
(`deps` only — incoming edges, the blast radius).

The scope is derived by the SAME functions the importer used
(`SlugFor`/`ShortSHA` → `codegraph-<slug>-<sha12>`) — write and read
cannot drift. Because scope-name folds collide (`my/org-widgets` and
`my-org/widgets` derive one scope), the importer stamps the UNFOLDED
identity (`ingested_repo`) on every entity and every query verifies it:
a colliding caller is refused with the foreign identity named — never a
foreign graph with satisfied-looking provenance. Pre-stamping scopes
fail closed (re-run the workflow to query them). Every answer echoes
`scope` + `revision` (the pin actually served).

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

Returns `{scope, repo, revision, op, ...}` plus the op's payload:
`kindCounts` + `relationKindCounts` (overview), `entity` dossier with
`relations` (entity), `entities` (search), `relations` of kind
`matched-route` (routes), `relations` from/to the target (deps).
`truncated` marks a capped answer.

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
