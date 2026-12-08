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
   `@tibrezus/harmostes` (JS shim in `bin`, `optionalDependencies` on the
   platform packages) and `@tibrezus/harmostes-{darwin,linux}-{x64,arm64}`
   (each carries the Go binary, gated by npm's `os`/`arch` fields — only the
   matching platform downloads). npm arch names are node's (`x64`, not
   `amd64`); the shim resolves `require.resolve`/`node_modules` layout and
   execs the binary, passing argv through. Same version across all five
   packages, published together from the release tag with **`--provenance`**
   (SLSA attestations from the Actions run — the provenance record IS the
   audit trail; no hand-run publishes).
2. **Scope is `@tibrezus`** (the GitHub username scope). npm scopes must be
   claimed; the issue's `@rezus` was unclaimed and unverifiable. A taken
   scope doubles as ownership proof for the registry (next point). If a
   `@rezus` org scope is ever claimed deliberately, the coordinates move —
   that is a new decision, not a typo fix.
3. **MCP Registry listing via `server.json` + `mcp-publisher`.** Registry
   names are namespace-bound by auth: GitHub auth grants
   `io.github.<username>/*` (org namespace needs Owner role — fleet PAT lacks
   `read:org`), so the registered name is **`io.github.tibrezus/harmostes`**
   (NOT bare `harmostes` — illegal), mirrored in `package.json` as
   `"mcpName"`. The publish step is gated on the `MCP_GITHUB_TOKEN`
   secret's presence, pins `mcp-publisher` to a release (their own CI
   guidance), and runs in the release workflow — one version, three registries
   (GitHub Release assets + npm + registry metadata).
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

- `npx -y @tibrezus/harmostes mcp -n <ns>` is the fleet/agents install line;
  `mcp.json` entries stop being host-specific.
- Publish rights = npm + GitHub auth: the token that publishes is the high-
  value credential — store `NPM_TOKEN` (or OIDC once npm trusted-publishing
  is enabled for the package) and `MCP_GITHUB_TOKEN` as **environment
  secrets** with branch/tag rules, per the registry's own CI guidance; never
  in a `pull_request_target`-triggered job (a trigger this fleet deleted in
  #1018 anyway).
- Five packages, one version: a partial publish is a failed release. The
  publish step is one ordered transaction (platform packages first, main
  last — the main package is what hosts see; if platforms fail, main must
  not exist).
- #1020 (the Python stub) is NOT closed by this: packaging distributes the
  Go CLI; the resolver must still migrate off the stub. Distribution and
  runtime migration stay separate work.
- amd64-only cluster binaries are untouched; the npm rail uses the `cli`
  build's four cross-compiled pairs.
