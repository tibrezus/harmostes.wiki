# Plugins

> **Reference** — the plugin contract and the reference plugins.

A plugin is the unit of deterministic logic in a workflow. Plugins do the
repeatable, non-interpretive work: generate artifacts, validate output, publish
results. The agent step is **not** a plugin — it is the framework's core.

This page documents the current plugin contract and the reference plugins shipped
with Harmostes.

> The original phase-based contract is preserved on
> [Plugin Interface (legacy)](./Plugins). The invocation
> contract there (env vars, exit codes, stdout JSON) remains accurate; this page
> reframes it in the current architecture.

---

## The three plugin roles

| Role | When it runs | Contract |
|---|---|---|
| `prepare` | Before the agent | Produce an artifact; report `changed` |
| `gate` | Inside the agent loop | **Exit 0 = green**; stderr = feedback to the agent |
| `deploy` | After a green gate | Publish the result; record what shipped |

---

## Distribution

A plugin is referenced from a Workflow CR in one of three ways:

### 1. Built-in (by name)

```yaml
prepare:
  plugin:
    name: rig-emit          # resolved from the worker image's built-in plugins
```

The worker image ships reference plugins at `/usr/local/lib/harmostes/plugins/`.
This is the simplest form — no extra setup needed.

### 2. ConfigMap script (legacy exception)

```yaml
prepare:
  plugin:
    name: my-prepare
    configMap: harmostes-plugins    # script mounted into the worker image
```

The worker resolves the plugin from a ConfigMap mounted at `/plugins`. Since
ADR-0011 this form is a **legacy exception** for out-of-tree plugins that
cannot ship in the image — every production plugin (`workspace`, `pr-review`,
`post-review`, `fork-sync`) is a built-in. The chart's `pluginConfigMaps`
value is the escape hatch; an unlisted ConfigMap plugin fails instantly with
a missing file (#311), which is exactly why built-ins are the default.

### 3. Container image

```yaml
prepare:
  plugin:
    name: heavy-build
    image: ghcr.io/myorg/harmostes-plugin-heavy:latest
```

The plugin runs in its own container image with its own toolchain (Go, Zig,
Chromium, …). Most isolatable. Recommended for heavy or stateful plugins.

---

## Invocation contract

The worker invokes the plugin command with this environment:

| Variable | Meaning |
|---|---|
| `HARMOSTES_WORKFLOW` | The Workflow CR name |
| `HARMOSTES_NAMESPACE` | The namespace |
| `HARMOSTES_SOURCE` | The resolved source (artifact path / git ref / revision) |
| `HARMOSTES_SOURCE_URL` | The upstream source repo URL |
| `HARMOSTES_WORKDIR` | Shared working directory (PVC-cached across runs) |
| `HARMOSTES_STATE` | Dapr state key prefix for this workflow |
| `HARMOSTES_OUTPUT` | (prepare) Where to write the artifact the next phase reads |
| `HARMOSTES_SPEC` | JSON: this phase's config from the CR (including `args`) |

Positional args come from `spec.<phase>.plugin.args`.

---

## Result contract

The **last line of stdout** MUST be a JSON object:

```json
{
  "artifact": "raw/arch/platform-website/rig.json",
  "changed": true,
  "event": { "components": 11 },
  "status": "ok"
}
```

| Field | Type | Description |
|---|---|---|
| `artifact` | string | Path/branch/ref produced (prepare) or published (deploy) |
| `changed` | bool | (prepare) Whether the agent should run. `false` → skip. |
| `event` | object | Optional payload merged into the next Dapr event |
| `status` | string | `ok` \| `skipped` \| `failed` |

### Exit codes

| Code | Meaning |
|---|---|
| `0` | Success. For **gate**, this specifically means **green**. |
| non-zero | Failure. For **gate**, this means **failed** — and **stderr is captured verbatim and fed back to the agent** as the next loop turn's prompt. |

A prepare plugin MAY exit `0` with `changed: false` to say "I looked, nothing to
do" (the framework records state and stops).

---

## State (skip/dedup)

Plugins read/write Dapr state through the sidecar to avoid redoing work:

```bash
# Read the last artifact hash
LAST_HASH=$(curl -sf "http://localhost:3500/v1.0/state/${DAPR_STATE_STORE}/${HARMOSTES_STATE}:hash" 2>/dev/null || echo "")

# Compute the current hash
CURRENT_HASH=$(sha256sum "$HARMOSTES_OUTPUT" | cut -d' ' -f1)

# Skip if unchanged
if [ "$LAST_HASH" = "$CURRENT_HASH" ]; then
    echo "{\"changed\":false, \"status\":\"skipped\"}"
    exit 0
fi

# Record the new hash
curl -sf -X POST "http://localhost:3500/v1.0/state/${DAPR_STATE_STORE}" \
  -H "Content-Type: application/json" \
  -d "[{\"key\":\"${HARMOSTES_STATE}:hash\",\"value\":\"$CURRENT_HASH\"}]"
```

Dapr is the abstraction — swap Valkey for PostgreSQL by changing the Component
CR; plugins are unchanged.

---

## Writing a plugin

### Minimal gate plugin

```bash
#!/usr/bin/env bash
set -euo pipefail

cd "$HARMOSTES_WORKDIR"

# 1. No conflict markers
if git grep -l -E '^(<<<<<<<|>>>>>>>|=======) ' -- .; then
    echo "conflict markers remain" >&2
    exit 1
fi

# 2. Lint passes
if ! npx markdownlint-cli2 '**/*.md' 2>&1; then
    echo "markdownlint failed" >&2
    exit 1
fi

# 3. Green
echo '{"status":"ok"}'
exit 0
```

If the lint fails, the agent receives "markdownlint failed" (+ the lint output)
as its next prompt, in the same warm session, and fixes it. That is the whole
loop.

### Minimal prepare plugin

```bash
#!/usr/bin/env bash
set -euo pipefail

# Generate the artifact
python3 generate-rig.py --source "$HARMOSTES_SOURCE_URL" --output "$HARMOSTES_OUTPUT"

# Check if it changed
CURRENT_HASH=$(sha256sum "$HARMOSTES_OUTPUT" | cut -d' ' -f1)
LAST_HASH=$(curl -sf "http://localhost:3500/v1.0/state/${DAPR_STATE_STORE}/${HARMOSTES_STATE}:hash" 2>/dev/null || echo "")

CHANGED="false"
if [ "$LAST_HASH" != "$CURRENT_HASH" ]; then
    CHANGED="true"
    curl -sf -X POST "http://localhost:3500/v1.0/state/${DAPR_STATE_STORE}" \
        -H "Content-Type: application/json" \
        -d "[{\"key\":\"${HARMOSTES_STATE}:hash\",\"value\":\"$CURRENT_HASH\"}]"
fi

echo "{\"artifact\":\"$HARMOSTES_OUTPUT\", \"changed\":$CHANGED, \"status\":\"ok\"}"
exit 0
```

---

## Reference plugins

Shipped in the worker image (`plugins/`):

| Plugin | Role | Used by | Description |
|---|---|---|---|
| `rig-emit` | prepare | documentation-sync workflows | Universal multi-language RIG (Repo Intelligence Graph) generator. Clones the source repo, generates a structured code graph. |
| `workspace` | prepare | pr-review workflows | Provisions the review workspace: PR context (metadata, diff, files, CI), clone at the reviewed head SHA, wiki + RIG when configured (ADR-0006/0009), research carry (`_shared/research` → `/workspace/research`), repo wiki clone + `repo_wiki_state` fact (`config.repoWiki`, ADR-0016), pillar manifest from the served playbook (`/workspace/pillar-todos.json`, ADR-0018). |
| `pr-review` | gate | pr-review workflows | Enforces the review.json output contract: decision, reviewed_sha == PR head, body ends with the verdict trailer. |
| `post-review` | deploy | pr-review workflows | Posts the verdict comment, removes the trigger label; moved-head guard refuses to post a stale verdict (ADR-0006). |
| `fork-sync` | prepare | fork-maintenance workflows | The sync engine entry point: merge/subtree/mapping modes over the fork definition. |
| `wiki-lint` | gate | documentation-sync workflows | Full validation: markdownlint, RIG compliance, mermaid, likec4, health checks. |
| `fork-maintenance` | gate | fork-maintenance workflows | Validates conflict markers, patch signatures, build. |
| `git-push` | deploy | documentation-sync workflows | Rebases onto `FETCH_HEAD`, union-merges changelog, pushes `HEAD:main`. |
| `fork-merge-deploy` | deploy | fork-maintenance workflows | Merges the sync branch into the release branch, tags `v…-rezus.N`. |
| `noop` | any | testing | Does nothing, returns `{"status":"ok"}`. |

`workspace`, `pr-review`, `post-review`, and `fork-sync` moved into the
kernel's `plugins/` tree and ship as worker-image built-ins (ADR-0011) —
resolved by bare name, no ConfigMap wiring. The kernel repo is their home;
the GitOps repo carries no plugin scripts.

---

## Plugin layout (image form)

```
my-plugin/
  Dockerfile
  entrypoint.sh         # the plugin command
  src/
    ...
```

```dockerfile
FROM python:3.12-slim
COPY entrypoint.sh /entrypoint.sh
COPY src/ /src/
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
```

```bash
# Publish
docker build -t ghcr.io/myorg/harmostes-plugin-my-plugin:latest .
docker push ghcr.io/myorg/harmostes-plugin-my-plugin:latest
```

Reference it from the Workflow CR:

```yaml
prepare:
  plugin:
    name: my-plugin
    image: ghcr.io/myorg/harmostes-plugin-my-plugin:latest
```

---

## See also

- [Workflow CRD Reference](./Workflow-CRD-Reference) — how to reference plugins
- [Node Type Reference](./Node-Type-Reference) — the `plugin` and `gate` node types
- [Plugin Interface (legacy)](./Plugins) — original phase-based contract
- [Getting Started](./Getting-Started) — creating your first workflow
