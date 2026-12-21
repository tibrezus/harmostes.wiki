# Code Graph Coverage

> **Reference** — what the code-graph extractor (`enola`, pinned in the
> worker Dockerfiles) actually produces for each language/framework the
> fleet relies on, and how that claim is kept honest in CI.

*Diátaxis: this page is the reference; [Node Type Reference](./Node-Type-Reference) describes the `codegraph` node; [ADR-0028](./ADR-0028-The-Knowledge-System) owns the Knowledge System decision.*

## How the claim is gated

The coverage table is not prose — it IS the expectations table in
`internal/knowledge/codegraph/langs_matrix_test.go` (`langMatrix`), and
every row is a real fixture repo under
`internal/knowledge/codegraph/testdata/langs/<name>/` run through the
production code path (`codegraph.Generate` → `codegraph.LoadSnapshotDir`):

- the fixture must produce **at least one entity carrying the language**
  (`props.language`),
- the **representative fact kinds** of that language,
- a **cross-file relation** (a reference whose endpoints live in
  different files) where the format has files to link,
- the **exact fact-kind and relation-kind vocabulary** the fixture
  produces — a new or vanished kind fails the matrix until the
  expectations are updated deliberately next to the enola pin bump.

Two tiers run it:

| Where | What runs | Needs enola binary |
|---|---|---|
| `go test ./...` (CI `go` job + local) | `TestEnolaLanguageMatrixTable` — table well-formedness (sorted, no duplicate/missing kinds, every `WantKinds` in the vocabulary) and fixture↔row parity (an orphan fixture fails) | no |
| CI `Code graph (enola language matrix)` job | `TestEnolaLanguageMatrix` — the full matrix against the pinned binary | yes |

The CI job **derives the enola version from `Dockerfile.worker`'s enola
block** (no literal in the workflow — a hardcoded copy would silently
stale the matrix on a pin bump; the pin itself is guarded by
`TestPinnedVersionsAgree`) and verifies the release `sha256` before
running. Locally the matrix test **skips with a note** when no binary is
on `PATH` and `ENOLA_BIN` is unset:

```bash
ENOLA_BIN=/path/to/enola go test ./internal/knowledge/codegraph/ -run TestEnolaLanguageMatrix -v
```

## The matrix (enola v0.5.8)

| Fixture | `props.language` | Fact kinds | Relation kinds | Cross-file link |
|---|---|---|---|---|
| `go` | `go` | `dependency`, `extraction`, `module`, `symbol` | `calls`, `declares`, `imports`, `instantiates` | yes (call across packages) |
| `typescript` | `typescript` | `dependency`, `extraction`, `file_ref`, `module`, `symbol` | `calls`, `declares`, `imports` | yes (import + call) |
| `javascript` | `typescript` | `dependency`, `extraction`, `file_ref`, `module`, `symbol` | `calls`, `declares`, `imports` | yes (import + call) |
| `python` | `python` | `dependency`, `file_ref`, `module`, `symbol` | `calls`, `declares`, `imports`, `instantiates` | yes (import + call) |
| `rust` | `rust` | `extraction`, `module`, `symbol` | `calls`, `declares` | yes (call across modules) |
| `java` | `java` | `module`, `symbol` | `declares`, `instantiates` | yes (instantiation across classes) |
| `csharp` | `csharp` | `module`, `symbol` | `calls`, `declares`, `instantiates` | yes (instantiation + call across classes) |
| `ruby` | `ruby` | `dependency`, `extraction`, `file_ref`, `module`, `symbol` | `calls`, `declares`, `imports`, `instantiates` | yes (`require_relative` + call) |
| `terraform` | `hcl` | `module`, `symbol` | `declares`, `depends_on` | yes (`var.region` across files) |
| `kubernetes` | `kubernetes` | `module`, `symbol` | `declares`, `depends_on` | yes (Deployment → ConfigMap reference) |
| `openapi` | `openapi` | `route` | `declares` | no — a single-file spec; an external `$ref` does not produce a cross-file edge in v0.5.8 |

Notes:

- enola emits **one TS/JS extractor**: a `.js` file is reported with
  `language: typescript`. The table records what the extractor produces,
  not what the file extension suggests.
- `extraction` facts are enola's manifest bookkeeping (e.g.
  `manifests:files`); they appear in the vocabulary on purpose — a new
  extraction site is a vocabulary change the matrix should surface.
- The "representative fact kinds" a fixture must produce are narrower
  than its vocabulary (see `WantKinds` per row in the test) — e.g. every
  code language must produce `symbol`, not merely an `extraction` or
  `dependency` fact.
- Coverage boundary (carried from rig, ADR-0009 as amended): only
  enola-indexed kinds are in the graph — **a miss is not evidence of
  absence**; grep the checkout for anything plausibly unexported.

## Adding or changing a row

1. Add the tiny fixture under `internal/knowledge/codegraph/testdata/langs/<name>/`
   (a couple of files, one cross-file reference — not a full project).
2. Run the matrix with the pinned binary (`ENOLA_BIN=…`) and record the
   vocabulary, `WantKinds`, the `props.language` value and whether a
   cross-file relation is produced.
3. Add the row to `langMatrix` and the table above.
4. If the row changes because of an enola pin bump, ship the table, the
   fixture and the pin bump in the same PR.

See also: [Node Type Reference](./Node-Type-Reference) (`codegraph`
node), [MCP Tools Reference](./MCP-Tools-Reference) (`graph_query`) and
[CLI Reference](./CLI-Reference) (`harmostes graph query`).
