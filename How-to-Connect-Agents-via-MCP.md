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

> **Status:** the rail is built and gated but **not yet published** — the
> publish steps sit behind `vars.NPM_PUBLISH` (unset) and npm-side trusted
> publishing for `@tibrezus/*` is not enabled, so the packages 404 today.
> Enabling it is a one-time operator action, in this order: (1) on npm,
> `npm trusted-publishing add tibrezus/harmostes tibrezus/harmostes --branch
> release` (repeat per platform package); (2) set the repo variable
> `NPM_PUBLISH=on`. No `NPM_TOKEN`/`MCP_GITHUB_TOKEN` is stored — the release
> job's OIDC identity is the only grant ([ADR-0026](./ADR-0026-MCP-Distribution-Rail)).
> Until then, use the released binary below.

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
| `template_list` | what can run |

Typed JSON in/out — the same shapes as `harmostes … -o json`. Not-found
and other failures surface as MCP tool errors with the sentinel text
(`not found: workflow "x" in namespace "y"`), so an agent can read the
reason instead of a stack trace.

## Verify

```bash
harmostes mcp -n harmostes   # starts silently on stdio — feed it JSON-RPC
```

Smoke: send `initialize`, `notifications/initialized`, `tools/list` — you
should get the eight tools. In pi, just ask the agent to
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
