# How-to: Connect Agents via MCP

> **How-to** — give any MCP-capable agent host (pi, …) native access to
> the harmostes fleet: the same operations as the CLI, served as tools.

The `harmostes mcp` subcommand turns the [ops core](./ADR-0024-One-Ops-Core-Three-Surfaces)
into an MCP server over stdio. Thirteen tools
([reference](./MCP-Tools-Reference)); one binary; kubeconfig scoping.

## Install without a Go toolchain: the npm rail

The MCP surface ships on the standard distribution rail
([ADR-0026](./ADR-0026-MCP-Distribution-Rail)): `@tibrezus/harmostes`
plus per-platform binary packages (`@tibrezus/harmostes-{linux,darwin}-{x64,arm64}`,
esbuild-style `optionalDependencies` — only your platform downloads). Published
from the release tag with provenance; listed in the MCP Registry as
`io.github.tibrezus/harmostes` (the Registry's namespace rule — GitHub auth
grants `io.github.<user>/*`; bare names are illegal).

```bash
npx -y @tibrezus/harmostes mcp -n harmostes   # zero host setup
```

> **Status:** the rail is built, gated **off**, and **not yet published** — the
> packages 404 today. `NPM_TOKEN` is provisioned (Actions secret, sourced from
> the `NPM_ACCESS_TOKEN` BSM key); `NPM_PUBLISH` is deliberately still unset,
> because the first publish cannot succeed until the two npm-side conditions
> below are cleared. Enabling in the wrong order reds the release train.
>
> **There is no `npm trusted-publishing` command** (that draft was wrong) and
> the real one — `npm trust github <pkg> --file release.yml --repo tibrezus/harmostes
> --allow-publish` — **requires the package to already exist** on npm, so trusted
> publishing can never be the bootstrap. Order is therefore:
> 1. clear whatever npm refuses the first publish for (see the blockers);
> 2. set `NPM_PUBLISH=on` and let ONE release publish all five coordinates on
>    the legacy token (it reports its mode: `auth: NPM_TOKEN present`,
>    `provenance: off`);
> 3. `npm trust github` per package (5 of them; the registry allows one trust
>    config per package — revoke-and-recreate to change it);
> 4. delete `NPM_TOKEN` from BSM and the Actions secret — `auth: trusted
>    publishing` / `provenance: on` is then the only path, which is the ADR's
>    end state.
>
> **Two blockers measured on 2026-12-11, not guessed:** (a) the BSM token
> authenticates read-only — `npm whoami` returns `tibrez`, but `npm publish`
> answers `EOTP: This operation requires a one-time password` (a 2FA-locked or
> browser-auth-required token; granular tokens with the 2FA-bypass option are
> what npm's trust docs call for). (b) the publishing account's npm username is
> `tibrez`, while the package coordinates say `@tibrezus` — an npm *user* scope
> must match the publisher's username, so `@tibrezus` may not be claimable by
> that account. Neither question is resolvable from the CLI alone (the tokens
> endpoint returns 0 entries for this token, and scopes for all three candidate
> names show 0 packages). Settle both on npmjs.com BEFORE publishing: npm
> never releases a name once used, so a wrong-scope guess is permanent.
> `npm trust` is unavailable while (a) is open — its docs require 2FA-at-the-
> account-level plus non-bypass auth.

An `mcp.json` / `pi.json` entry that needs no host PATH at all:

```json
{
  "mcpServers": {
    "harmostes": {
      "command": "npx",
      "args": ["-y", "@tibrezus/harmostes", "mcp", "-n", "harmostes"]
    }
  }
}
```

Where a released binary is already on PATH, use it directly — it is the
same artifact the npm packages carry:

```bash
pi mcp add harmostes -- harmostes mcp -n harmostes
pi mcp list   # verify
```

In `pi.json` it lands as:

```json
{
  "mcpServers": {
    "harmostes": {
      "command": "harmostes",
      "args": ["mcp", "-n", "harmostes"]
    }
  }
}
```

Any MCP host works the same way — `command: harmostes`, `args: ["mcp", …]`,
stdio transport.

## Scoping is kubeconfig scoping

The server reads the **invoking user's kubeconfig** — the agent can see
and do exactly what that kubeconfig allows, nothing more. This is the
whole security model, and it composes with RBAC: a service-account
kubeconfig bound to read-only roles makes a read-only agent.

Options on the server (same globals as the CLI): `-n/--namespace`,
`--context`, `--kubeconfig`. Pin them per host so an agent cannot wander
across namespaces by accident.

## What the agent gets

| Tool | Purpose |
|---|---|
| `workflow_list` / `workflow_get` | what runs; trigger-pending state |
| `workflow_trigger` | arm a manual trigger (same semantics as the CLI verb) |
| `attempt_list` / `attempt_get` | the canonical history; runs + node envelopes |
| `attempt_logs` | a run's log tail; recycled pods → session-store pointer |
| `attempt_wait` | block until terminal (`validated/superseded/failed`) |
| `template_list` / `template_get` | what can run + declared scope params |
| `graph_status` | what is ingested for a repo + the code-graph workflow watching it (the pin source) |
| `graph_query` / `graph_context` / `graph_diff` / `graph_gc` | SHA-pinned code-graph reads (ops, budgeted dossier, revision diff, retention) — see [MCP Tools Reference](./MCP-Tools-Reference) |

The server's **`Instructions`** field carries a short guide the client
surfaces to its agent (tools, SHA-pin rule, co-located store,
pointers-not-source, budget/truncation semantics).

Typed JSON in/out — the same shapes as `harmostes … -o json`. Not-found
and other failures surface as MCP tool errors with the sentinel text
(`not found: workflow "x" in namespace "y"`), so an agent can read the
reason instead of a stack trace.

## Verify

```bash
harmostes mcp -n harmostes   # starts silently on stdio — feed it JSON-RPC
```

Smoke: send `initialize`, `notifications/initialized`, `tools/list` — you
should get every registry tool (the initialize response's `instructions`
carries the graph contract). In pi, just ask the agent to
"list harmostes workflows" — the tool call appears in the trace.

## Skills, not just tools

Tools are mechanics; the [harmostes skill](https://github.com/tibrezus/agents)
is judgment — when to trigger, how to read an attempt, when an escalate
is warranted. Install the skill alongside the server so the agent uses
the tools the way the kernel intends. Raw `kubectl` remains the
documented fallback (the skill says so explicitly).

## See also

- [How-to: Operate with the CLI](./How-to-Operate-with-the-CLI)
- [MCP Tools Reference](./MCP-Tools-Reference)
- [ADR-0024](./ADR-0024-One-Ops-Core-Three-Surfaces)
