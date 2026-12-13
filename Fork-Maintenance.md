# Fork Maintenance — the generic model

> **Explanation** — the model. Task-oriented docs: the
> [how-to set](./How-to-Update-Documentation#per-workflow-doc-sets) and
> [registry](./Fork-Registry).

Fork maintenance across the platform is **one generic workflow**, stated once.
Every fork — forgejo, dapr, signoz, llama-cpp — is an instance of it.

## The model: a mapping table

Each fork is a **table of mappings**. Each row maps an upstream ref to one of
ours:

```
theirs                →   ours
v16.0/forgejo         →   rezus/forgejo-16
```

**The invariant** (the only rule): `ours ⊇ theirs` — our branch must always
contain all of their work plus all of ours, with history intact. Everything
else in fork maintenance is either *restoring the invariant* or *deriving from
it*.

**The release rule** (tag mapping): identity flows from *them*, only an
ordinal from *us*. `v16.0.2` is their name; `v16.0.2-rezus.3` is our third
build on that identity. A fork therefore never mints a bare version. Stable
tags are cut **deliberately** (when consumables are needed), never per-sync.

## Row semantics — identical for every row

| their side did | what happens |
|---|---|
| nothing | no-op (the common case; zero compute) |
| moved, merges clean | validate → **green run is the review** → push. Invariant restored |
| moved into our delta | conclude merge **with markers**, open ONE `needs-conflict-resolution` PR — human/agent resolves there; merging it restores the invariant |
| moved, validation red | nothing pushed; red run is the signal; next run retries (idempotent) |

Validation (the proof the invariant holds *and our delta survives*): SDK/codegen
regen when inputs changed, `go mod tidy`, build the delta's modules, delta
signatures intact (e.g. the staging `replace` lines in `go.mod`).

## Operations are row operations

- **Add a row** — track a new line. A major upgrade is *adding a row*:
  `v17.0/forgejo → rezus/forgejo-17`; bootstrap = branch from upstream + one
  merge of the old row's `ours` (delta rides in with history); prove with one
  green sync; flip which row serves prod.
- **Delete a row** — retire a line.
- **Edit a row** — move the mapping.

No operation mentions a specific branch name; names live only in the table.

## Transports (one model, two implementations)

The model is *what* must hold. Transports are *how* "their side moved"
reaches us — and should be exactly as rich as that requires, no richer.

**Self-hosted (forgejo)** — `.github/workflows/sync.yml` in the fork repo:
daily + dispatch, fetches upstream directly, walks its mapping table
(ROWS), merges/validates/pushes, opens a conflict PR when needed. Dev
images (`dev-build.yml`, fires on the sync push) + Flux ImagePolicy roll
prod continuously. Four files in the fork repo, zero platform machinery.

**Engine (dapr, signoz)** — the harmostes engine
(`sync-fork.sh`, the single event-driven flow) executes the same row
semantics for forks whose definitions stay engine-shaped. Mapping-table
defs are recognized and politely declined by the engine (self-hosted
pointer). The engine ships in `Harmostes/templates`
(`templates/fork-maintenance` — the templates monorepo, #1073; three-tier:
the template dir owns its engine, ADR-0011) and is
delivered by Flux; the chart has carried no engine bytes since phase 4.
The phased (graph-node) engine mode was removed (owner-ruled #636
Option A, 2026-11-09): the architecture is event-driven — Dapr's
webhook → trigger fabric and the external fork-conflict-resolver own
fan-out; the script runs one linear walk and per-phase invocations
reject loud.

The def in the GitOps values (`platform/harmostes/config/overlays/*/forks/`
in k8s-config — the config tier, ADR-0011) is the **registry**: it states
the mapping table, the patches/signatures, and the transport per row —
one place where branch names exist.

## Why it collapsed to this shape

Research (GitHub's fork teams: git-for-windows "merging rebase",
microsoft/git branch-per-version, github/git plain-merge; Codeberg's
production `build-deploy-forgejo`; Forgejo's own soft-fork CI) shows the
practitioners run *one simple integration mechanism, frequently*, keep the
delta small and upstream-first, resolve conflicts with humans+git, and mint
only the versions they consume. Measured: our delta touches **two upstream
files** (`go.mod`, `go.sum`) — everything else is additive trees. The earlier
transport (mirror branches → webhooks → orchestrated graph → phased engine →
standing canary) modeled a hostile merge surface we do not have. See
[tibrezus/harmostes#201](https://github.com/tibrezus/harmostes/issues/201).

## The stable cut (deliberate)

When consumables (multi-arch images, chart, CLI tarballs) are needed:

```
git tag v16.0.2-rezus.N <merge-sha>   # N = last rezus ordinal + 1
git push origin v16.0.2-rezus.N       # release.yml builds everything from the tag
```

Prod does not run stable artifacts by default — it rolls on the dev channel;
pinning prod to a stable tag is a one-line values edit.

## Backports

`backport.sh <fork> <sha>…` resolves the release row from the mapping table,
verifies the SHA exists on `theirs`, cherry-picks with `RZ/bp:` provenance,
runs the same validation, and opens a PR (agent escalation on conflict).
