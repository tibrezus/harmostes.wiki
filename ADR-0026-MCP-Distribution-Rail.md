# ADR-0026: The MCP Surface Ships on the Industry's Distribution Rail

**Date:** 2026-12-08 · **Status:** Accepted · **Refs:** #1019, #1020, ADR-0024, ADR-0025

## Context

ADR-0024 made `harmostes mcp` the canonical agent surface (13 generated tools,
ADR-0025). But an MCP surface that only reaches hosts via *build from git* is
not a product surface: every host needs a Go toolchain and a fresh checkout,
and hosts that lack one resolve `harmostes` to whatever is on PATH —
live on the fleet that meant the Python orchestrator stub (see #1020). MCP
hosts (`mcp.json` entries like `command: "harmostes", args: ["mcp"]`) resolve
per-host, silently.

The industry-standard install for an MCP server is: **an npm package an agent
can `npx` with zero host setup**, plus **an MCP Registry listing** so hosts
can discover it. That is the rail this ADR adopts.

## Decision

1. **npm packaging, esbuild-style (binary via platform packages, no install
   script).** One main package plus four platform packages:
   `@Harmostes/harmostes` (JS shim in `bin`, `optionalDependencies` on the
   platform packages) and `@Harmostes/harmostes-{darwin,linux}-{x64,arm64}`
   (each carries the Go binary, gated by npm's `os`/`arch` fields — only the
   matching platform downloads). npm arch names are node's (`x64`, not
   `amd64`); the shim resolves `require.resolve`/`node_modules` layout and
   execs the binary, passing argv through. Same version across all five
   packages, published together from the release tag with **provenance**
   (SLSA attestations from the Actions run — the provenance record IS the
   audit trail; no hand-run publishes). The flag is **conditional, never
   fixed**: `--provenance` makes npm sign from the CI *identity* (`sigstore.attest`),
   so it is requested only when the Actions OIDC identity is present. A
   `NPM_TOKEN` is a credential, not an identity — a token-mode publish asks
   for nothing it cannot attest, and says which mode it took
   (`provenance: on|off`).
2. **Scope is `@tibrezus`** — an npm *user* scope, which npm ties to the
   publisher's **npm username**. (The issue's `@rezus` was unclaimed and
   unverifiable.) Note this is a DIFFERENT namespace rule from the MCP Registry
   in the next point, which is tied to the **GitHub** username: the repo owner
   is `tibrezus`, the npm account measured on 2026-12-11 is `tibrez`, so the
   two halves of one coordinate are not guaranteed to share a name. If the
   npm account cannot claim `@tibrezus`, the coordinates move to the account's
   real scope (`@tibrez/...`) while the registry name stays
   `io.github.Harmostes/harmostes` — that is a new decision, not a typo fix,
   and it must be made BEFORE the first publish (npm never releases a name
   once used). A claimed scope doubles as ownership proof for the registry.
3. **MCP Registry listing via `server.json` + `mcp-publisher`.** Registry
   names are namespace-bound by auth: GitHub auth grants
   `io.github.<username>/*` (org namespace needs Owner role — fleet PAT lacks
   `read:org`), so the registered name is **`io.github.Harmostes/harmostes`**
   (NOT bare `harmostes` — illegal), mirrored in `package.json` as
   `"mcpName"`. The publish step pins `mcp-publisher` to a release with a
   committed sha256 (their own CI guidance; never `releases/latest`), and runs
   in the release workflow behind the same opt-in gate as npm — one version,
   three registries (GitHub Release assets + npm + registry metadata).
   **Auth is the Actions OIDC identity, not a stored token**: `mcp-publisher
   login github-oidc` exchanges `ACTIONS_ID_TOKEN_*` with the registry, so
   the job's existing `id-token: write` covers both publishes. (An earlier
   draft gated on an `MCP_GITHUB_TOKEN` secret and passed `publish --token
   --path`; the tool has **neither flag** and refuses without a prior
   `login` — verified against the pinned binary's own `--help`.)
4. **Release assets already exist and stay as-is.** #1019's premise
   ("zero assets") read a **DRAFT** `v1.2.0-186` — three stale drafts pollute
   `releases[0]`. Deleting drafts is hygiene, part of this PR's steps; the
   asset rail (cli tarballs per OS/arch) predates it and feeds the npm
   publish (the publish step reuses goreleaser's built binaries — no second
   compiler invocation that could drift from the release).
5. **Security model is unchanged and must be stated at install sites**:
   kubeconfig scoping. `harmostes mcp` takes credentials from the host's
   kubeconfig — installing via npx changes nothing about what it can reach;
   the host's kubeconfig scope is the boundary (wiki: How-to-Connect-Agents-via-MCP).

## Consequences

- `npx -y @Harmostes/harmostes mcp -n <ns>` is the fleet/agents install line;
  `mcp.json` entries stop being host-specific.
- **Publish rights end at the Actions OIDC identity — no long-lived credential
  in the steady state.** npm trusted publishing is the target: `npm trust
  github <pkg> --file release.yml --repo Harmostes/harmostes --allow-publish`
  per package (5 of them; one trust config per package — revoke then recreate
  to change it), and the registry side exchanges the same identity
  (`mcp-publisher login github-oidc`). `NPM_TOKEN` is the BOOTSTRAP ONLY —
  npm's own trust prerequisites list "package must exist", so trusted
  publishing cannot be the first publish. It is now provisioned (BSM key
  `NPM_ACCESS_TOKEN` → Actions secret); the rail's success is measured by it
  becoming deletable. Neither publish may run from a
  `pull_request_target`-triggered job (a trigger this fleet deleted in
  #1018 anyway).
- **Enabling the rail is an operator action, not a code change.** The publish
  steps sit behind `vars.NPM_PUBLISH == 'on'` so an unconfigured repo cannot
  red — or half-publish — every release. As of 2026-12-11 the variable is
  unset and nothing is published; the two npm-side blockers (2FA-locked token
  → `EOTP`; account username `tibrez` vs the `@tibrezus` scope) are recorded
  on the how-to page, since both are settled on npmjs.com, not in this repo.
- Five packages, one version: a partial publish is a failed release. The
  publish step is one ordered transaction (platform packages first, main
  last — the main package is what hosts see; if platforms fail, main must
  not exist).
- #1020 (the Python stub) is NOT closed by this: packaging distributes the
  Go CLI; the resolver must still migrate off the stub. Distribution and
  runtime migration stay separate work.
- amd64-only cluster binaries are untouched; the npm rail uses the `cli`
  build's four cross-compiled pairs.

## Amendment (2026-12-14) — knowledge tools ride the same rail

ADR-0028 adds three tools to the generated surface (ADR-0025 ops registry):
`knowledge.query` (auto-routed hybrid recall over the Knowledge Store),
`graph.query` (per-SHA code graphs — the re-platformed rig surface),
`wiki.read` (compiled pages). Naming law: the registry generates
`noun_verb`, so the tools surface as `graph_query`, `knowledge_query`,
`wiki_read` — the ADRs' dot notation is prose, not wire names.
`graph_query` ships with KS-8 (#1076 item 8). Packaging, npm/registry coordinates, the
provenance gate, and the versioning discipline are unchanged — the rail
carries the new tools with the next release; MCP-Tools-Reference updates in
the same change.
