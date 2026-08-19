# Web UI & Multi-Tenancy

> **How-to** — use the web interface and multi-tenancy.

Harmostes includes a self-service web interface for workflow management. It is a
Go HTTP server (`harmostes-ui`) authenticated via Authentik forward-auth, with
per-user workflow isolation.

---

## Overview

```
  User browser
       │
       ▼
  Gateway API ──▶ Authentik Proxy Outpost ──▶ harmostes-ui (:8083)
                   (forward-auth)                 │
                   injects headers:               ├── Workflow list (grouped by gate)
                   X-Authentik-Username           ├── Workflow detail (runs, logs, canvas)
                   X-Authentik-Email              ├── Token management
                   X-Authentik-Groups             └── Live events (SSE)
```

The UI reads the Authentik headers to identify the user, then filters all
queries by the `harmostes.dev/owner` label. Each user sees only their own
workflows.

---

## Features

### Workflow list

Workflows are **grouped by gate archetype** (wiki-lint, pr-review,
fork-maintenance, passthrough). Each card shows:
- Workflow name and source repo
- Enabled/disabled status
- Last run time and gate status
- Action buttons (trigger, toggle, delete)

### Workflow detail

- **Run history** — recent Job runs with status and duration.
- **Log viewer** — streaming worker logs for a selected run.
- **Canvas** — a visual graph editor (React Flow) showing the workflow's node
  graph. For declarative workflows, the canvas is read-only (shows the compiled
  graph). For graph-native workflows, the canvas is editable. New graph-native
  workflows can be created directly on the canvas via
  `/workflows/new/canvas`.
- **Action buttons** — trigger an immediate run, enable/disable, or delete.

### Token management

Each user can register per-user git tokens (write-only — the token value is
never returned to the browser). Tokens are stored as Kubernetes Secrets labeled
by owner. When a workflow's `workspaceRepo.tokenRef` points at a per-user
secret, that token overrides the shared cluster secret.

### Live events

An SSE endpoint streams lifecycle events (node started, completed, failed) in
real time during a run. Events flow: worker → Dapr pub/sub → daprd sidecar on
the UI → SSE → browser. The canvas updates live as nodes execute.

---

## Multi-tenancy model

### Owner labels

Every workflow carries a label:

```yaml
metadata:
  labels:
    harmostes.dev/owner: tibrez
```

The UI queries workflows filtered by this label. A user sees only workflows
where `harmostes.dev/owner` matches their Authentik username.

### Per-user tokens

Token secrets carry two labels:

```yaml
metadata:
  labels:
    harmostes.dev/owner: tibrez          # who owns this token
    harmostes.dev/token: "true"          # marks it as a token secret
```

Token values are **write-only** — the UI never returns the secret value to the
browser. Secret names are server-generated (random suffix) to prevent guessing.

### RBAC (node type policy)

The UI enforces per-node-type authorization based on Authentik groups. The
policy is configured in the Helm chart:

```yaml
ui:
  rbac:
    nodeTypePolicy:
      vela-app: ["ops", "admin"]           # only ops/admin can create vela-app nodes
      flux-reconcile: ["ops", "admin"]     # only ops/admin can create flux-reconcile nodes
```

An empty map (`{}`) means all node types are unrestricted. The wildcard `"*"`
matches any authenticated user.

---

## Authentik setup

### Provider

Create a **Proxy Provider** in Authentik with:
- **Authorization flow:** `default-provider-authorization-implicit-consent`
  (not `default-authentication-flow` — the latter causes redirect loops).
- **Forward auth:** enabled.
- **External host:** `https://harmostes.rezus.cloud`.

### Outpost

Use a **dedicated proxy outpost** (not the embedded outpost). The embedded
outpost runs inside gunicorn workers which can lose proxy session state across
requests. A dedicated outpost (separate Go process) provides reliable
filesystem-backed session management.

### Header names

Authentik outpost 2026.5.x sends these headers:

| Header | Content |
|---|---|
| `X-Authentik-Username` | The authenticated username |
| `X-Authentik-Email` | The user's email |
| `X-Authentik-Groups` | Pipe-separated group list (e.g. `ops\|admin`) |

The UI accepts both `X-Authentik-*` and the older `X-Forwarded-*` header sets
for compatibility.

### Kubernetes outpost integration

Authentik needs `AUTHENTIK_OUTPOSTS__KUBERNETES__NAMESPACE` to auto-deploy
outpost Deployments. Set it via Helm values:

```yaml
authentik:
  outposts:
    kubernetes:
      namespace: authentik
```

---

## Authentication flow

The UI's auth middleware:

1. Reads `X-Authentik-Username` (or `X-Forwarded-Preferred-Username`) from the
   request headers.
2. If present, creates an `Identity{Username, Email, Groups}` in the request
   context.
3. If absent (no forward-auth headers), returns `401 Unauthorized` — except for
   `/healthz` (unauthenticated, for kubelet probes).

> **Healthz:** Kubelet liveness/readiness probes must hit `/healthz`, NOT
> `/workflows` (which requires Authentik headers the kubelet doesn't send).

---

## Creating workflows from the UI

There are two ways to create a new workflow:

### Option 1: Form-based (gate-centric)

Click **"+ New Workflow"** on the workflow list page:

1. **Select a gate** — cards showing the gate's structure (prepare → agent →
   gate → deploy) and which plugins it uses.
2. **Fill in source details** — repo URL, branch, language.
3. **The gate determines the plugins automatically** — e.g. selecting "Wiki
   Lint" pre-fills `rig-emit` (prepare), `wiki-lint` (gate), `git-push` (deploy),
   and the `/skills/wiki/SKILL.md` skill.

This creates a **declarative** workflow (prepare → agent → deploy).

### Option 2: Canvas editor (graph-native)

Click **"⊞ Canvas Editor"** on the workflow list page to open the full
visual graph editor:

1. **Enter a workflow name** and **source details** (repo URL, branch,
   language) in the top bar.
2. **Drag node types** from the left palette onto the canvas (plugin, agent,
   gate, branch, dapr-state-get/set, dapr-publish, vela-app, flux-reconcile).
3. **Connect nodes** by dragging between their handles to create edges. Set
   edge conditions (green, failed, changed, always) in the right-side config
   panel.
4. **Configure each node** — click a node to edit its config (name, args,
   model, skill, gate, etc.) in the right panel.
5. **Save** — creates a new graph-native Workflow CR (`POST /api/workflows`).

This creates a **graph-native** workflow with `spec.graph` set. The canvas is
and rendered read-only (the graph-edit PUT surface is not part of the creation flow).

The canvas editor is shared with the Pipeline editor (deprecated CRD) — same
node palette, drag-and-drop, edge drawing, and config panel. See
[Graph-Native Workflows](./Graph-Native-Workflows) and
[Node Type Reference](./Node-Type-Reference) for the graph model and node types.

### Gate catalog (form-based creation)

| Gate | Prepare | Gate | Deploy | Skill |
|---|---|---|---|---|
| **wiki-lint** | rig-emit | wiki-lint | git-push | `/skills/wiki/SKILL.md` |
| **pr-review** | pr-fetch | pr-review | post-review | `/skills/pr-review/SKILL.md` |
| **fork-maintenance** | merge-sync | fork-maintenance | fork-merge-deploy | `/skills/fork-maintenance/SKILL.md` |
| **noop** (passthrough) | — | — | — | (deterministic-only) |

---

## Workflow creation (UI only)

Workflows are created on the **New Workflow** page (`/workflows/new`): pick a
WorkflowTemplate, supply name, schedule, and scope (label/repos/wiki). The
created CR is a thin `{templateRef, source, config}` instance — the UI and the
worker resolve the template's pipeline shape. The owner label is stamped from
the authenticated identity, so the instance is always visible to its creator.
There is no GitOps/YAML workflow path (dismantled); the chart, CRDs,
templates, tasks, and plugins remain Flux-managed.

## API

The UI also exposes a JSON API (used by the canvas editor and programmatic
access):

| Method | Path | Description |
|---|---|---|
| GET | `/api/workflows` | List workflows (filtered by owner) |
| POST | `/api/workflows` | Create a new graph-native workflow (canvas) |
| GET | `/api/workflows/{name}/graph` | Get the workflow's graph (compiled or native) |
| GET | `/api/gates` | List the gate catalog |
| POST | `/api/workflows/{name}/trigger` | Trigger an immediate run |
| POST | `/api/workflows/{name}/toggle` | Enable/disable |
| DELETE | `/api/workflows/{name}` | Delete a workflow |
| GET | `/api/workflows/{name}/runs` | List runs |
| GET | `/api/workflows/{name}/runs/{run}/logs` | Stream logs |
| GET | `/api/workflows/{name}/events` | SSE event stream |

All API endpoints require authentication (same Authentik forward-auth).

---

## See also

- [Getting Started](./Getting-Started) — creating workflows
- [Workflow CRD Reference](./Workflow-CRD-Reference) — the `owner` label
- [Deployment](./Deployment) — configuring the UI in the Helm chart
- [Architecture](./Architecture) — the UI component
