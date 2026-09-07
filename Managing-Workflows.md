# Managing Workflows

> **How-to** — create, trigger, monitor, disable, and remove workflows.

This is the **operator's guide** to creating, deploying, triggering, monitoring,
and removing harmostes workflows. It covers the full lifecycle from "I want to
lint a repo's docs" to "the workflow is running and I can see its status."

For the field-by-field CRD reference, see [Workflow CRD Reference](./Workflow-CRD-Reference).
For the execution model, see [Architecture](./Architecture).

---

## The gate-centric model

A workflow's **gate** determines its entire structure. You don't assemble a
workflow from parts — you pick a gate, and the gate dictates which prepare
plugin, which skill, which deploy plugin, and which gate plugin are used.

### Built-in gates

| Gate | Prepare | Agent Skill | Deploy | What it does |
|------|---------|-------------|--------|--------------|
| **wiki-lint** | `rig-emit` | `/skills/wiki/SKILL.md` | `git-push` | Source → RIG extraction → agent writes C4 docs → lint validates → push to wiki repo |
| **pr-review** | `pr-fetch` | `/skills/pr-review/SKILL.md` | `post-review` | Fetch labeled PR → agent reviews → validate → post review to git host |
| **fork-maintenance** | `merge-sync` | `/skills/fork-maintenance/SKILL.md` | `fork-merge-deploy` | Upstream sync → cherry-pick → agent resolves conflicts → validate build → deploy |
| **noop** | `rig-emit` | *(none)* | `git-push` | Deterministic-only: no LLM, no validation. Prepare runs, deploy pushes. |

### Naming convention

Every workflow follows the pattern `{gate}-{targetSlug}`:

- `wiki-lint-harmostes` — wiki-lint gate, target = harmostes repo
- `pr-review-llm-wiki` — pr-review gate, target = llm-wiki repo
- `fork-maintenance-dapr` — fork-maintenance gate, target = dapr fork
- `wiki-lint-platform-website` — wiki-lint gate, target = platform-website repo

The `{targetSlug}` is derived from the repo name (lowercase, hyphens for
slashes/dots). This makes the gate visible in the name and prevents the
"mixed-up" problem where two workflows for different repos look identical.

#### Gate naming rule

**The gate name IS the workflow archetype identity.** It must match its
purpose — the label is just the display form. A gate name must never describe
a validation artifact ("resolved") when the workflow's purpose is different
("maintenance"). If you can't guess what a gate does from its name, the name
is wrong.

The name appears in four places and must be identical in all of them:
1. `spec.agent.gate.plugin.name` (Workflow YAML)
2. `{gate}-{targetSlug}` (Workflow CR name)
3. `api/v1alpha1.GateObjectiveKinds` map (Objective Kind derivation)
4. The gate catalog (UI display, creation form)

The gate→Objective Kind mapping is data-driven (a map lookup), not
switch-on-name string matching. Adding a new gate archetype means adding one
entry to each of these four locations.

---

## Creating a workflow (UI only)

> **Invariant: workflows are created in the harmostes UI and nowhere else.**
> The UI stamps the owner label from your authenticated identity, so every
> workflow you create is visible to you. There is deliberately no YAML/GitOps
> creation path — a mechanism that can produce workflows nobody can see must
> not exist. (The GitOps path was dismantled for exactly that failure.)

### Step 1: Open the creation form

In the UI: **Workflows → New Workflow** (`/workflows/new`). You'll see the
template catalog — every **WorkflowTemplate** deployed to the cluster is a
reusable pipeline shape (gate, plugins, skill, task, model).

### Step 2: Pick a template and fill the instance fields

| Field | Meaning |
|---|---|
| **Template** | the reusable pipeline shape (radio cards with gate/model/skill) |
| **Name** | `{gate}-{targetSlug}` convention (e.g. `pr-review-harmostes`) |
| **Schedule** | cron for the trigger (default `*/30 * * * *`) |

The remaining fields are the selected **template's declared scope** — each
WorkflowTemplate carries a `spec.scope` schema (name, kind `string`/`list`,
label, description, default) and the form renders exactly that: pr-review
declares `label`/`repos`/`wiki` (label defaults to `needs-review`),
fork-maintenance declares `fork`. A template and its prepare plugin own
their configuration dialect end-to-end; adding a template with new scope
keys is a YAML change with **no UI code involved**. Only declared keys are
stored in `spec.config` — stray posted keys are ignored.

What you create is a **thin instance**: the CR stores only `templateRef` +
`source` + `config`. The pipeline shape (prepare/agent/gate/deploy) lives in
the template — one place, reused by every instance. The UI resolves and
displays the merged shape everywhere (list grouping, detail pipeline, graph),
and the worker resolves it at run start.

### Step 3: Create and verify

Click **Create Workflow**. You land on the workflow detail page. Verify:

- The workflow appears in **your** workflow list (owner-scoped).
- The pipeline shows the template's real nodes (e.g. `pr-fetch → AGENT → post-review`).
- The first run happens on the schedule, or trigger it immediately
  (**Trigger** on the detail page).

### What if no template fits?

Templates are operator-maintained **in the chart**
(`values.workflowTemplates` in `chart/values.yaml`, visible in the UI under
**Templates**). Add or change a template there, release the chart, and Flux
reconciles it (ADR-0011); instances pick it up on their next run. Templates
are the reusable shapes — instances are cheap and always UI-created.

---

## Workflow spec: key fields

### `source` — what triggers the workflow

| `kind` | Description | Key fields |
|--------|-------------|------------|
| `git` | Watches a GitRepository for revisions | `repo`, `branch`, `language` |
| `schedule` | Cron-based trigger | `schedule: "*/5 * * * *"` |
| `webhook` | HTTP webhook trigger (instant) | `webhook.secretRef` (HMAC secret) |
| `event` | Dapr pub/sub event | `topic` |

For `git` source, the workflow checks if the source repo's revision has changed
since the last run. For `schedule`, it runs on the cron interval.

### `workspaceRepo` — the repo the pipeline operates on

This is the repo the prepare plugin clones, the agent edits, and the deploy
plugin pushes to. It can be the same as `source.repo` or different (e.g.,
source = code repo, workspaceRepo = wiki repo).

### `prepare` — deterministic artifact generation

The prepare plugin runs first. For `wiki-lint`, this is `rig-emit` which
extracts a RIG (repo intelligence graph) JSON from the source code.

`detect: changed` means the workflow skips if the prepare output hasn't changed
since the last run (deterministic skip — avoids unnecessary agent calls).

### `agent` — the LLM agent

| Field | Description |
|-------|-------------|
| `model` | LiteLLM model string (e.g., `litellm/zai/anthropic/glm-5.3-flash`) |
| `skill` | Path to the SKILL.md inside the pod (mounted from the agents repo) |
| `tools` | Tools available to the agent: `read`, `bash`, `edit`, `grep`, `web_search`, `fetch_content` |
| `taskTemplate` | ConfigMap reference holding the task prompt |
| `gate.plugin.name` | The gate plugin name (must match the gate archetype) |
| `maxFixes` | How many times the agent retries when the gate fails |
| `timeout` | Max run time in seconds |

### `deploy` — ship the result

The deploy plugin runs after the gate passes. For `wiki-lint`, this is
`git-push` which commits and pushes the wiki changes.

### `disabled` — pause without deleting

Set `disabled: true` to pause a workflow. The controller skips it entirely.
Flux keeps the CR in the cluster. Set `disabled: false` to resume.

---

## Triggering workflows

### Schedule trigger

```yaml
spec:
  source:
    kind: schedule
    schedule: "*/5 * * * *"
```

The controller checks every reconcile cycle whether the cron schedule is due.

### Git revision trigger (default for `kind: git`)

The controller watches the source repo's branch for new revisions. When a new
commit appears, the workflow runs.

### Webhook trigger (instant)

```yaml
spec:
  source:
    kind: webhook
    webhook:
      secretRef:
        name: harmostes-webhook-secret
        key: github-secret
```

See [Webhook Triggers](./Webhook-Triggers) for the full setup guide.

### Manual trigger (UI or kubectl)

From the UI, click **Trigger** on any workflow detail page. This sets the
`harmostes.dev/trigger-revision` annotation, which forces the controller to
schedule a run on the next reconcile cycle.

From kubectl:
```bash
kubectl annotate workflow <name> -n harmostes \
  harmostes.dev/trigger-revision="$(date +%s)" --overwrite
```

---

## Monitoring workflows

### Web UI

Visit `harmostes.rezus.cloud` (behind Authentik SSO). The **Workflows** view
shows all workflows grouped by gate. Click any workflow for details: pipeline
graph, status, run history, plugins, agent config.

The **Map** view shows the live topology graph. The **Attempts** view shows
the canonical orchestration history (ADR-0005).

### kubectl

```bash
# List all workflows
kubectl get workflows.harmostes.dev -n harmostes

# Show status (gate result, last run, revision)
kubectl get workflow <name> -n harmostes -o jsonpath='{.status}'

# Watch workflow status changes
kubectl get workflows.harmostes.dev -n harmostes -w
```

### Worker logs (pub/sub pool)

```bash
# Consumer logs (trigger events + one-shot worker output)
kubectl logs -n harmostes deploy/harmostes-worker-pool -c worker --tail=50
```

### Controller logs

```bash
kubectl logs -n harmostes deploy/harmostes-controller -c controller --tail=50
```

---

## Credentials

### Git tokens

The controller injects `HARMOSTES_GIT_TOKEN` into workers from the
`harmostes-github-token` Secret (cluster-level). All workflows share this token
by default.

For per-user tokens (multi-tenancy), set `spec.workspaceRepo.tokenRef`:

```yaml
workspaceRepo:
  url: https://github.com/user/repo.git
  tokenRef:
    name: harmostes-user-token-alice
    key: token
```

The Secret must exist in the `harmostes` namespace. ExternalSecrets Operator
syncs them from Bitwarden Secrets Manager.

### LiteLLM

The `LITELLM_URL` and `LITELLM_API_KEY` env vars are injected from the
`harmostes-litellm-token` Secret. All workflows share the same LiteLLM proxy.

### RezusCloud git host

`HARMOSTES_RZC_USERNAME` and `HARMOSTES_RZC_PASSWORD` come from the
`harmostes-rzc-token` Secret. Used for `git.rezus.cloud` (Forgejo) auth.

---

## Disabling and removing workflows

Both are UI actions on the workflow detail page. There is no YAML edit —
workflow instances are not GitOps-managed.

### Disable (pause)

**Toggle** on the detail page sets `spec.disabled: true`. The controller
skips the workflow; nothing is deleted.

### Remove (delete)

**Delete** on the detail page removes the CR (blocked while a worker is
running). Attempts history remains queryable via the Attempts view.

### Emergency disable (all workflows)

Scale the controller to 0:
```bash
kubectl scale deploy harmostes-controller -n harmostes --replicas=0
```

---

## Common patterns

### wiki-lint for a new project

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: wiki-lint-myproject
  namespace: harmostes
  labels:
    harmostes.dev/owner: tibrez
  annotations:
    app.kubernetes.io/managed-by: flux
spec:
  source:
    kind: git
    repo: https://github.com/myorg/myproject.git
    branch: main
    language: go
  workspaceRepo:
    url: https://github.com/myorg/llm-wiki.git
    branch: main
  prepare:
    plugin:
      name: rig-emit
    detect: changed
  agent:
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/wiki/SKILL.md
    tools: [read, bash, edit, grep]
    taskTemplate:
      name: arch-sync
      configMap: harmostes-tasks
      key: arch-sync.txt
    gate:
      plugin:
        name: wiki-lint
    maxFixes: 3
    timeout: 1800
  deploy:
    plugin:
      name: git-push
  disabled: false
```

### pr-review for a new project

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: pr-review-myproject
  namespace: harmostes
  labels:
    harmostes.dev/owner: tibrez
  annotations:
    app.kubernetes.io/managed-by: flux
    harmostes.dev/project: myproject
    harmostes.dev/task-type: pr-review
spec:
  source:
    kind: schedule
    schedule: "*/5 * * * *"
  prepare:
    plugin:
      name: pr-fetch
      configMap: harmostes-pr-review
    detect: changed
    config:
      label: needs-review
      repos:
        - github.com/myorg/myproject
      wiki: https://github.com/myorg/llm-wiki.git
  agent:
    model: litellm/zai/anthropic/glm-5.3-flash
    skill: /skills/pr-review/SKILL.md
    tools: [read, bash, edit, grep, web_search, fetch_content]
    taskTemplate:
      name: pr-review
      configMap: harmostes-pr-review
      key: pr-review.txt
    gate:
      plugin:
        name: pr-review
        configMap: harmostes-pr-review
    maxFixes: 3
    timeout: 1200
  deploy:
    plugin:
      name: post-review
      configMap: harmostes-pr-review
  disabled: false
```

---

## See Also

- [Workflow CRD Reference](./Workflow-CRD-Reference) — every field documented
- [Graph-Native Workflows](./Graph-Native-Workflows) — the graph form (`spec.graph`)
- [Webhook Triggers](./Webhook-Triggers) — instant event-driven triggers
- [Event-Driven Worker Pool](./Event-Driven-Worker-Pool) — how workflows are executed
- [Architecture](./Architecture) — controller, worker, UI, Dapr components
- [Plugins](./Plugins) — the plugin contract and reference plugins
