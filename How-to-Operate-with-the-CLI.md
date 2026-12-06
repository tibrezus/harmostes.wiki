# How-to: Operate with the CLI

> **How-to** — install the `harmostes` CLI and use it for the daily
> operations the wiki previously spelled out as kubectl incantations.

## Install

The CLI ships in every [release](./How-to-Cut-a-Stable-Release) archive:

```bash
# darwin/linux, amd64/arm64
curl -sL https://github.com/tibrezus/harmostes/releases/latest/download/harmostes_$(uname -s | tr A-Z a-z)_$(uname -m | sed s/aarch64/arm64/).tar.gz | tar xz harmostes
sudo mv harmostes /usr/local/bin/
harmostes version
```

Or from a checkout: `make build` (binary lands in `bin/`).

## Where it points

The CLI is **kubeconfig-driven**: it sees exactly what your kubeconfig
sees, nothing more. Namespace comes from your context unless you say
otherwise — pass `-n <namespace>` explicitly (fleet default below uses
`harmostes`):

```bash
harmostes -n harmostes workflow list     # -n works before or after the noun
harmostes workflow list -n harmostes     # same thing
```

Flags: `--context`, `--kubeconfig`, `-o table|json`. Exit codes: `0` ok,
`1` error, `2` usage.

## The daily loop

### 1. See what runs

```bash
harmostes -n harmostes workflow list
```

```
NAME                          TEMPLATE          MODE         GATE   TRIGGER  LAST RUN              AGE
fork-maintenance-forgejo      fork-maintenance  declarative  green  —        2026-12-02T23:15:15Z  96d
```

The **TRIGGER** column answers "did my trigger land?" — `pending` while
the controller hasn't consumed your annotation, `—` when consumed. No
more annotation-vs-status diffing by hand.

### 2. Trigger a workflow

```bash
harmostes -n harmostes workflow trigger fork-maintenance-forgejo
```

This arms the same `harmostes.dev/trigger-revision` annotation the
controller consumes — identical semantics to the manual kubectl annotate
from [Managing Workflows](./Managing-Workflows), minus the incantation.
Watch it clear:

```bash
harmostes -n harmostes workflow get fork-maintenance-forgejo   # trigger: pending → —
```

### 3. Follow the attempt

```bash
harmostes -n harmostes attempt list fork-maintenance-forgejo    # newest first
harmostes -n harmostes attempt get attempt-fork-maintenance-forgejo-<id>
```

`attempt get` is the CR ledger in one screen: phase, objective
(kind → targeted state), the recorded runs, and the node-result
envelopes (the summary tail). To wait for the end — the scripting
equivalent of watching the UI run drawer:

```bash
harmostes -n harmostes attempt wait attempt-fork-maintenance-forgejo-<id> \
  --timeout 30m --interval 3s
```

`wait` blocks until the attempt is terminal (`validated | superseded |
failed`) and prints the final state; exit 1 on timeout with the last
known phase in the message.

### 4. Read a run's logs

```bash
harmostes -n harmostes attempt logs <attempt> <run>          # tail 200 (default)
harmostes -n harmostes attempt logs <attempt> <run> --tail 0 # everything
```

A recycled pod (the normal terminal state — Job-per-attempt GC) reports
`pod recycled …` and points at the UI session drawer, where the
transcript persists. Live pod tails carry the exit code in the header
line.

## For scripts and agents

`-o json` emits exactly the structs the [MCP tools](./MCP-Tools-Reference)
serve:

```bash
harmostes -n harmostes attempt list -o json | jq -r '.[] | select(.phase=="failed") | .name'
```

Agents: prefer the CLI (or MCP) over raw kubectl; the `harmostes` skill
codifies this. JSON is contract — column layouts may change, JSON
shapes change only with a release note.

## Troubleshooting

| Symptom | Meaning |
|---|---|
| `load kubeconfig: …` | No ambient config — `export KUBECONFIG=…` or `--kubeconfig`. |
| `not found: workflow "x" in namespace "y"` | Wrong namespace (`-n`), or the name. |
| `attempt "x" still "reconciling" after …` | Timeout — the attempt is still working; check `attempt get` for the stuck node. |
| `run "r" is not recorded on attempt "a"` | Forged/typo'd run name — `attempt get` lists recorded runs. |

## See also

- [MCP: Connect Agents](./How-to-Connect-Agents-via-MCP)
- [CLI Reference](./CLI-Reference)
- [ADR-0024](./ADR-0024-One-Ops-Core-Three-Surfaces) — why one ops core
