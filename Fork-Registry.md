# Fork Registry

> **Reference** — the mapping tables, per fork. One place where branch names exist.

Every fork is a [mapping table](./Fork-Maintenance): rows map `theirs → ours`;
the invariant is `ours ⊇ theirs`; the release rule derives identity from
*them* and an ordinal from *us*. The registry defs live in
`k8s-config/platform/harmostes/fork-maintenance/forks/`.

## forgejo — self-hosted transport

| | |
|---|---|
| def | `forks/forgejo.yaml` (mapping-table shape) |
| row | `v16.0/forgejo → rezus/forgejo-16` (`tags: derive`) |
| upstream | `codeberg.org/forgejo/forgejo` |
| transport | `.github/workflows/sync.yml` in `rezuscloud/forgejo` — daily 03:00 UTC + dispatch; walks `ROWS`, fetches upstream directly |
| validation | `.github/fork/sync-validate.sh` — SDK regen (on swagger change), `go mod tidy`, build staging modules + `cmd/fj`, delta signatures (`go.mod` staging `replace` lines) |
| images | `dev-build.yml` on every push to the row: `16.0.2-dev.NNNNNN` (ordering), `16.0.2-dev-<sha8>` (addressable), `dev-16`/`dev` (mutable); multi-arch |
| prod | Flux `ImagePolicy flux-system/forgejo-dev` → `apps/forgejo` values (`image.fullOverride` setter) |
| stable | deliberate cuts → `release.yml` (see [How-to Cut a Stable Release](./How-to-Cut-a-Stable-Release)) |
| CLI/chart | `fj` tarballs + chart (`<major+2>.<minor>.<patch>-rezus.N`) from the GitHub release |

Delta shape: additive trees (`staging/`, `cmd/fj/`, `charts/forgejo.rezuscloud/`,
`distributions/`, `docs/arch/`) + two upstream-touched files (`go.mod`, `go.sum`).

**In-cluster presence:** the `fork-maintenance-forgejo` Workflow (thin
`fork-maintenance` template instance, daily 04:00) makes this fork visible in
the harmostes UI. Its runs are pointer no-ops — the engine guard detects the
mapping-table def and exits green with the self-hosted message; the real sync
never runs in-cluster.

## dapr — engine transport

| | |
|---|---|
| def | `forks/dapr.yaml` (legacy shape) |
| row | `master → rezus/master` |
| upstream | `github.com/dapr/dapr` |
| transport | engine (`sync-fork.sh dapr`), manual/on-demand invocation from the worker |
| notes | merge-upstream API experiments live on this fork (daprd OTLP bridge, issue #32) |

## signoz — engine transport

| | |
|---|---|
| def | `forks/signoz.yaml` (legacy shape) |
| row | `main → rezus/main` |
| upstream | `github.com/SigNoz/signoz` |
| transport | engine, manual/on-demand |
| images | `gor-signoz-community` workflow builds on auto-merged sync PRs; Flux image automation rolls the chart |

## llama-cpp — engine transport

| | |
|---|---|
| def | `forks/llama-cpp.yaml` (legacy shape) |
| row | `master → rezus/main` |
| upstream | `github.com/ggml-org/llama.cpp` |
| transport | engine, manual/on-demand |

## Adding a fork or a line

See [How-to Add a Fork Line](./How-to-Add-a-Fork-Line). Choose the transport
by need: self-hosted (`sync.yml` pattern — 4 files in the fork repo, zero
platform machinery) for forks you own end-to-end; engine when you want the
platform's plugin/gate/agent machinery around the sync.
