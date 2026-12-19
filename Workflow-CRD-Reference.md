# Workflow CRD Reference

> **Reference** — every field of the Workflow spec.

This page documents every field of the `Workflow` custom resource.

**The normal form is a thin template instance** — `templateRef` + `source` +
`config` — created in the UI; the pipeline shape is inherited from a
[WorkflowTemplate](./Templates-and-Instances). The **declarative form**
below (embedding `prepare → agent → deploy`) exists for graph-native and
standalone workflows; for `spec.graph`, see
[Graph-Native Workflows](./Graph-Native-Workflows).

---

## Instance fields

| Field | Type | Required | Description |
|---|---|---|---|
| `spec.templateRef` | string | for instances | WorkflowTemplate whose logic this workflow runs — merged at every point of use ([Templates and Instances](./Templates-and-Instances)) |
| `spec.config` | object | no | Values for the template's declared `spec.scope` params; overlays `prepare.config` after the merge. Only declared keys are stored |

---

## Full example (declarative form)

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: platform-website
  namespace: harmostes
  labels:
    harmostes.dev/owner: tibrez          # UI multi-tenancy (see Web UI)
spec:
  source:
    kind: git
    repo: https://github.com/rezuscloud/platform-website.git
    branch: master
    language: go
  workspaceRepo:
    url: https://github.com/rezuscloud/llm-wiki.git
    branch: main
    tokenRef:
      name: harmostes-git-token
      key: GITHUB_TOKEN
  prepare:
    plugin:
      name: rig-emit
      args: ["--language=go"]
    output: raw/arch/platform-website/rig.json
    detect: changed
  agent:
    enabled: true
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/wiki/SKILL.md
    tools: [read, bash, edit, grep]
    taskTemplate:
      name: pr-review
      configMap: harmostes-tasks
      key: pr-review.txt
    gate:
      plugin:
        name: pr-review
    maxFixes: 3
    timeout: 1800
  deploy:
    plugin:
      name: git-push
      args: []
status:
  observedGeneration: 42
  lastProcessedRevision: "master@sha1:abc123"
  lastAgentCommit: "42d13c3..."
  gateStatus: green
  lastRunAt: "2026-07-29T18:11:54Z"
```

---

## `spec.source`

The source to monitor. Determines when there's work to do.

| Field | Type | Required | Description |
|---|---|---|---|
| `kind` | string | yes | `git` \| `schedule` \| `event` \| `webhook` |
| `repo` | string | `git` | The source repository URL (or Flux GitRepository name) |
| `branch` | string | `git` | Source branch to monitor |
| `revision` | string | no | Pin to a specific revision (default: branch HEAD) |
| `schedule` | string | `schedule` | Cron expression (e.g. `*/30 * * * *`) |
| `topic` | string | `event` | Inbound event topic to react to |
| `language` | string | no | Build-system language (`go`, `zig`, `cargo`, …). Passed to prepare for RIG generation. |
| `fork` | object | no | Fork-maintenance: the fork to sync into (see below) |
| `webhook` | object | `webhook` | Webhook trigger config (see [Webhook Triggers](./Webhook-Triggers)) |

### `spec.source.fork`

For fork-maintenance workflows:

```yaml
source:
  kind: git
  repo: signoz-upstream          # Flux GitRepository of the upstream
  branch: main
  fork:
    url: git@github.com:rezuscloud/signoz.git
    branch: rezus/main
```

---

## `spec.workspaceRepo`

The repository the workflow operates on. The prepare plugin populates it, the
agent edits it, and the deploy plugin pushes it. If omitted, the workflow
operates on an empty workdir.

| Field | Type | Required | Description |
|---|---|---|---|
| `url` | string | yes | Git URL (may embed a token for HTTPS) |
| `branch` | string | yes | Branch to fetch and (by default) push |
| `dir` | string | no | Checkout location under WORKDIR (default `repo`) |
| `shadow` | string | no | If set, push to this branch instead of `branch` (parallel/dry-run) |
| `tokenRef` | object | no | Per-user git token (overrides the shared cluster secret). See [Web UI](./Web-UI). |

---

## `spec.prepare`

A deterministic plugin that transforms inputs into an artifact before the agent
runs.

| Field | Type | Required | Description |
|---|---|---|---|
| `plugin` | [PluginRef](#pluginref) | yes | The plugin to run |
| `output` | string | no | Artifact path/branch/ref produced |
| `detect` | string | no | `changed` \| `conflict` \| `always`. Controls whether the agent runs. |
| `config` | raw JSON | no | Arbitrary config passed to the plugin as `HARMOSTES_SPEC` |

### `detect` behavior

| Value | Meaning |
|---|---|
| `changed` | Proceed to agent only if the prepare artifact hash changed since last run. Skip otherwise (the common, cheap, boring case). |
| `conflict` | Proceed to agent only if the prepare detected a merge conflict (fork-maintenance). |
| `always` | Always proceed to the agent. |

---

## `spec.agent`

The LLM step. This is the framework's core — it runs the harmostes RPC primitive
(`pi --mode rpc`) in a warm session with a gate feedback loop.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `enabled` | *bool | no | `true` | `false` = skip the agent entirely (deterministic-only workflow) |
| `model` | string | yes | — | LLM model identifier (e.g. `litellm/zai/anthropic/glm-5.3-flash`) |
| `skill` | string | yes | — | Path to the SKILL.md file (cloned from the skills repo by the init container) |
| `tools` | []string | no | all | Tool allowlist (e.g. `read`, `bash`, `edit`, `grep`) |
| `taskTemplate` | object | yes | — | The interpretive task prompt (see below) |
| `gate` | object | yes | — | The validation gate plugin |
| `maxFixes` | int | no | `3` | Max gate-retry iterations before failing |
| `timeout` | int | no | `1800` | Timeout in seconds |
| `scope` | string | no | — | Optional task scope override |

### `spec.agent.taskTemplate`

Names the prompt text for the agent. The text lives in a ConfigMap:

```yaml
taskTemplate:
  name: pr-review
  configMap: harmostes-tasks
  key: pr-review.txt
```

### `spec.agent.gate`

References the gate plugin. **Exit 0 = green; stderr = feedback to the agent.**

```yaml
gate:
  plugin:
    name: pr-review
```

---

## `spec.deploy`

A deterministic plugin that publishes the green result.

```yaml
deploy:
  plugin:
    name: git-push
    args: []
```

---

## `spec.graph` (graph-native mode)

When set, overrides `prepare`/`agent`/`deploy` entirely. The workflow is
defined as an explicit graph of typed nodes and edges. See
[Graph-Native Workflows](./Graph-Native-Workflows).

---

## `spec.bindings`

Declares the workflow's **External System Bindings** — the external surfaces it
may touch, with explicit capability requests. The kernel enforces capability
policy before execution. See [ADR-0003](./ADR-0003-external-system-bindings).

```yaml
bindings:
  - role: source-repository
    surface:
      kind: repository
      host: github.com
      object: rezuscloud/platform-website
    capabilities:
      - repository.read
  - role: workspace-repository
    surface:
      kind: repository
      host: github.com
      object: rezuscloud/llm-wiki
    capabilities:
      - repository.read
      - repository.push
```

When empty (the default for all current production workflows), nodes without
explicit `requires` authorize trivially — this is backward compatible.

---

## `spec.disabled`

```yaml
disabled: false
```

When `true`, the controller skips this workflow entirely (no scheduling). Toggle
from the UI or GitOps. Note: GitOps (Flux) will revert manual UI toggles on the
next reconciliation — for permanent changes, edit the YAML in your config repo.

---

## `spec.events` (optional)

Custom event topics for lifecycle hooks:

```yaml
events:
  onPrepare: wiki.rig.generated
  onResolved: wiki.docs.updated
```

---

## PluginRef

Referenced by `prepare.plugin`, `agent.gate.plugin`, and `deploy.plugin`:

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Plugin name (looked up in built-ins or ConfigMap) |
| `image` | string | no | Container image (plugin carries its own toolchain) |
| `configMap` | string | no | ConfigMap name (script mounted into the shared worker image) |
| `args` | []string | no | Positional args passed to the plugin command |

If neither `image` nor `configMap` is given, the worker looks up a **built-in**
plugin by `name` (see `plugins/`).

---

## `status`

Managed by the controller. Do not set manually.

| Field | Type | Description |
|---|---|---|
| `observedGeneration` | int64 | The generation last reconciled |
| `lastProcessedRevision` | string | The source revision last processed |
| `lastAgentCommit` | string | The commit the agent produced in the last green run |
| `gateStatus` | string | `green` \| `failed` \| empty |
| `lastRunAt` | string (RFC 3339) | When the last run started |

---

## See also

- [Node Type Reference](./Node-Type-Reference) — all node types for graph-native mode
- [Plugins](./Plugins) — the plugin contract
- [Overview](./Overview) — core concepts
- [ADRs](./Home#adrs-current-architecture) — architectural decisions
