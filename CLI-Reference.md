# CLI Reference

> **Reference** — every `harmostes` command, flag, and exit code. Facts
> only; the walkthrough lives in [How-to: Operate with the CLI](./How-to-Operate-with-the-CLI).

```
harmostes <command> [subcommand] [flags]
```

> **Generated (ADR-0025):** the command inventory, verb sets, and usage
> text render from the ops surface registry — `internal/ops/registry.go`.
> A resource added to the API without a surface turns the conformance
> suite red; commands appear when the registry grows, hand-editing help
> text is drift. This page is pinned to the registry by a CI drift gate:
> every registry noun and verb must appear in the inventory below, or CI
> goes red (this page is pushed ahead of the kernel and shared across
> stacked PRs, so it may document a verb a branch's registry does not
> declare yet — never the other way round).

```text
workflow list|get|trigger
attempt list|get|logs|wait
template list|get
graph query|context|diff|gc|status
connectionprofile list|get
agentprofile list|get
```

The `harmostes` binary also ships inside the worker image
(`/usr/local/bin/harmostes`, dev + release recipes) so cluster-scheduled jobs
— the knowledge retention CronJob in k8s-config (#1137) runs
`harmostes graph gc --keep N` — execute the same CLI with the pod's service
account.

Global flags (valid on every command, before or after the noun — last one
wins):

| Flag | Meaning |
|---|---|
| `-n, --namespace string` | namespace to operate in (default: kubeconfig context) |
| `--context string` | kubeconfig context (default: current) |
| `--kubeconfig string` | kubeconfig path (default: `$KUBECONFIG` / `~/.kube/config`) |
| `-o, --output table\|json` | output format (default `table`; `json` emits the same structs the [MCP tools](./MCP-Tools-Reference) serve) |

Exit codes: `0` ok · `1` error (message on stderr; not-found is a clean
`not found: <kind> "<name>" in namespace "<ns>"`) · `2` usage.

Access is kubeconfig-driven: the CLI sees what the kubeconfig sees —
[scoping](./How-to-Connect-Agents-via-MCP#scoping-is-kubeconfig-scoping)
is kubeconfig scoping. No decision values live in the CLI (AGENTS.md).

## `workflow` — instances (what runs)

| Command | Effect |
|---|---|
| `workflow list` | all workflows: name, template, mode (`graph\|declarative`), gate, **trigger-pending**, last run, age; sorted by name |
| `workflow get <name>` | one workflow's full summary (adds owner, source kind, last processed revision, status message) |
| `workflow trigger <name>` | arms `harmostes.dev/trigger-revision` = `manual-<unixnano>`; prints the revision. The controller consumes it (wakes, records, deletes the annotation) — `workflow get` shows `trigger: pending` until then. Two triggers in the same second both fire. |

JSON notes: `triggerPending` is `true` while an annotation sits
unconsumed; `lastProcessedRevision` mirrors `status.lastProcessedRevision`.

## `attempt` — the canonical history (ADR-0005)

| Command | Effect |
|---|---|
| `attempt list [workflow]` | attempts, newest activity first; phase (`reconciling\|validated\|superseded\|failed`), objective kind, targeted state, total runs (live tail + compacted), message |
| `attempt get <name>` | detail: objective (kind → targeted state), primary subject (`binding/object`), desired outcome, recorded runs (started/ended), node-result envelopes (one-line summaries; full text in the CR), evidence count, compaction note when history was truncated (#289) |
| `attempt logs <attempt> <run> [--tail N]` | run's log tail (default 200, `--tail 0` = all). Header line: pod, container, exit code when terminated. A recycled pod (Job-per-attempt GC) prints a `pod recycled …` pointer to the UI session drawer instead — the transcript persists in the state store. A run name not recorded on the attempt is refused (`not recorded`) — forged names never reach pod logs |
| `attempt wait <name> [--timeout 30m] [--interval 3s]` | poll until terminal phase; prints final state (JSON with `-o json`, even on timeout). Timeout exits 1 naming the phase it stalled in. `--timeout`/`--interval` are interface defaults of the CLI, not fleet decisions |

## `template` — what can run

| Command | Effect |
|---|---|
| `template list` | WorkflowTemplates: name, prepare plugin, agent identity (skill path, else model id, else `—no agent—`), deploy plugin, age; sorted by name |
| `template get <name>` | one template: description, prepare/agent/deploy identity, and the **declared scope params** (the instance-config surface the UI form renders from) |
| `graph query <repo> <sha> [op] [target]` | SHA-pinned code-graph query over the Knowledge Store — `overview` (kind counts), `entity` (dossier + edges), `search` (FTS over entity names; accepts the shared search DSL — free text plus `kind:` `path:` `language:` `generated:` filters, generated matches damped, unknown keys refuse), `routes` (matched-route edges), `deps` (entity edges, `--reverse` = blast radius; every edge carries its `attributes` — matched-route confidence/method/route, wire extras, target name), `unresolved` (the parked edges touching one entity — targets outside this scope; `overview` reports `pendingRelationCount`), `callers` / `callees` (direct kind-filterable edges with their neighbours), `impact` (reverse BFS, `--depth` 1..5 default 2, rows carry `hops`), `path` (shortest directed path to `--to`; no path prints a `note` naming the kinds searched), `implementations` (implements/extends/overrides neighbours — empty with a note when the snapshot carries none), `context` (budgeted neighbourhood dossier), `dead-code` (entities with zero incoming relations; entry kinds route/test/file/module excluded unless `--kinds` names entity kinds), `cycles` (strongly connected components over the import/dependency relation family — derived from the snapshot census when `--kinds` is absent; `--fail` exits 1 when any cycle is found while still printing the answer), `affected` (reverse reachability from `--files a,b`; `--depth` 1..5 default 1; `--tests-only` keeps kind `test` entities or `*_test.*` / `test/` paths; seeds `hops` 0, reached `hops` 1..depth). Flags: `--target`, `--limit` (default 40), `--reverse`, `--depth`, `--to`, `--kinds` (comma-separated allowlist), `--budget` (context, default 6000), `--files` (affected, comma-separated changed paths), `--tests-only` (affected), `--fail` (cycles CI gate), `--knowledge-root` (or `$HARMOSTES_KNOWLEDGE_DIR`). Refuses without a pin — never serves another revision's graph |
| `graph diff <repo> <shaA> <shaB>` | Revision-to-revision set difference of one repo's code graph (CLI sugar for `graph query ... diff --to <shaB>`): added/removed entities (content-hash identities — a move shows as remove + add) and edges with entity kind counts per side, rendered as `diff a -> b`, `+`/`-` lines; `-o json` emits the `diff` payload. Both revisions must be ingested (a miss lists the ingested revisions). `--limit` caps each list |
| `graph status <repo>` | What is ingested for a repo and what watches it: revisions (scope, `sha12` pin, stamped full revision, entity/relation counts, import age, per-row unreadable degrade) and the code-graph-template workflows with `config.repo` matching (name, template, disabled, trigger-pending, last attempt revision + phase). An unknown repo prints no revisions + a note (never an error); the cluster half degrades to a note when unreachable. `-o json` emits the `graph_status` struct |
| `graph gc [--repo X] [--keep N] [--dry-run]` | Retention pass over code-graph scopes: keep the newest N scopes per repo (import time = scope file mtime, revision tie-break), delete the rest. `--keep` is REQUIRED (1..500; `$HARMOSTES_KNOWLEDGE_RETENTION_KEEP` is the env form — a k8s-config decision value, no kernel default). `--dry-run` prints the plan with no writes (`gc would remove scope=<name> bytes=<n>`); a live pass logs `gc removed scope=<name> bytes=<n>`. A scope with an active (non-terminal) attempt for its revision is kept (`protected=mid-attempt`); an unreadable scope refuses the whole pass; wiki scopes are never considered |
| `graph context <repo> <sha> <target> [--depth N] [--kinds k1,k2] [--budget N]` | CLI sugar for `graph query ... context`: the bounded neighbourhood dossier — subject + neighbours grouped by (direction, kind), fitted into a deterministic `--budget` (default 6000; `--depth` 1..2 default 1). Prints the dossier in table form (`in declares:` / `out calls:` groups, `budget <used>/<budget> chars`, truncation reason) or the `GraphQueryResult` JSON with `-o json`. Entities are `file:line` pointers, not source |

## `connectionprofile` — external systems

| Command | Effect |
|---|---|
| `connectionprofile list` | profiles: host family, API base URL, auth transport, age; sorted by name |
| `connectionprofile get <name>` | one profile in full — webhook verify mode + secret **name** (contents stay in the store, never in the output) |

## `agentprofile` — agent environments

| Command | Effect |
|---|---|
| `agentprofile list` | profiles: pinned harness runtime, universal extension count, model-window count, age |
| `agentprofile get <name>` | one profile in full |

## `mcp`

| Command | Effect |
|---|---|
| `mcp [-n ns] [--context ctx] [--kubeconfig path]` | serve the [MCP tools](./MCP-Tools-Reference) over stdio until the client disconnects; takes no positional args |

## `version`

Prints `harmostes <version> (<commit>, <buildtime>)` — ldflags-injected
by the release machine.

## Data model in one line

`WorkflowTemplate` (logic) → `Workflow` (instance; trigger) →
`Attempt` (one objective identity; runs, node envelopes) →
`RunRecord` (one job; pod). Fields:
[Workflow CRD Reference](./Workflow-CRD-Reference),
[Templates and Instances](./Templates-and-Instances).
