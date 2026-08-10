# Fork Maintenance

How harmostes keeps forks of upstream projects continuously synced —
guaranteeing the release branch is always functional.

---

## The problem

You maintain a fork of an upstream project (e.g., Forgejo, Dapr, SigNoz) that
carries custom features. Every time upstream releases, you need to:

1. Merge upstream changes into your fork
2. Resolve any conflicts (your customizations vs. upstream changes)
3. Validate the fork still builds and passes tests
4. Verify your customizations (patches) are intact
5. Push, PR, merge, tag, and release

Doing this manually is tedious and error-prone. Doing it with a dumb
`git merge upstream/main` can silently break the fork.

---

## The harmostes model

Fork maintenance is a **deterministic workflow** — no LLM is needed for the
happy path. The `fork-sync` plugin (a wrapper around `sync-fork.sh`) does
everything in the **prepare** phase:

```
┌─────────────┐     ┌───────────────┐     ┌──────────────┐
│  Upstream   │────▶│   fork-sync   │────▶│  Fork repo   │
│  (monitored │     │  (prepare     │     │  (release    │
│   by schedule│     │   plugin)     │     │   branch)    │
│   or webhook)│     │               │     │              │
└─────────────┘     └───────┬───────┘     └──────────────┘
                            │
                     ┌──────▼──────┐
                     │  Conflict?  │
                     └──────┬──────┘
                       No   │   Yes
                    ┌───────┘   └────────┐
                    ▼                     ▼
              ✅ Auto-merge         ┌──────────────┐
                                   │  Conflict    │
                                   │  Resolver    │
                                   │  (pi agent)  │
                                   └──────────────┘
```

### The sync cycle

1. **Clone** the fork repo (shallow clone of the release branch)
2. **Merge** the upstream release branch into a sync branch
3. **Validate:**
   - Clean merge (no conflict markers in the tree)
   - Real build (Go build, npm ci, etc.)
   - Divergence tracking (your customizations are intact)
   - Patch signatures (key files haven't been overwritten by upstream)
4. **Push** the sync branch
5. **Open a PR** with a descriptive title
6. **Auto-merge** if `auto.merge: true` in the fork definition
7. **Post-merge hooks** (codegen, tagging, image build) run if configured

### Conflict resolution

When `sync-fork.sh` detects a conflict (merge stops with conflict markers), it:

1. Concludes the merge **with markers** on the sync branch
2. Pushes the conflict state
3. Opens a `needs-conflict-resolution` PR
4. POSTs a `fork.conflict.needs-resolution` event to the **conflict-resolver**

The conflict-resolver is a separate always-on Deployment that:
1. Recreates the conflict locally
2. Invokes `pi` with the fork-maintenance skill
3. The agent resolves each conflict region
4. Re-validates (build + divergence + patches)
5. Pushes the resolution to the sync branch

This happens **asynchronously** — outside the workflow pipeline. The workflow
returns green (conflict detected, resolver notified); the resolver handles the
rest.

---

## Fork definitions

Each fork is defined as a YAML file in the ConfigMap
(`fork-maintenance-defs`). Example (forgejo):

```yaml
name: forgejo
upstream:
  url: https://codeberg.org/forgejo/forgejo
  branch: v16.0/forgejo
fork:
  url: git@github.com:rezuscloud/forgejo.git
  release_branch: v16.0/forgejo
auto:
  merge: true
  release: false
additive_paths:
  - cmd/fj/
  - staging/src/forgejo.org/client-go/
  - staging/src/forgejo.org/fj/
  - charts/forgejo.rezuscloud/
  - distributions/
  - docs/arch/forgejo-fj.scip
```

| Field | Description |
|-------|-------------|
| `upstream.url` | The upstream repo URL |
| `upstream.branch` | The upstream release branch to merge FROM |
| `fork.release_branch` | The fork's release branch to merge INTO |
| `auto.merge` | If true, PRs are auto-merged when all safeguards pass |
| `additive_paths` | Fork-only directories (never conflict — upstream has no equivalent) |

---

## Safeguard chain

Before any code merges, the sync engine validates:

1. **Merge-clean** — no conflict markers remain in the tree
2. **Textual conflict-marker scan** — no stray `<<<<<<<` / `>>>>>>>` markers
3. **Real build** — the fork compiles (language-specific)
4. **Divergence tracking** — every file in `additive_paths` exists and is non-empty
5. **Patch signatures** — key customization files match expected patterns
6. **Post-merge codegen** (if configured) — generated files are fresh

If any safeguard fails, the PR is labelled `needs-fix` and (if auto-merge)
the merge is blocked.

---

## The Workflow CR

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: fork-maintenance-forgejo
  labels:
    harmostes.dev/owner: tibrez
spec:
  source:
    repo: fork-maintenance-forgejo
    branch: v16.0/forgejo
  prepare:
    plugin:
      name: fork-sync
      configMap: fork-maintenance-plugins
      args: ["forgejo"]
    detect: changed
  agent:
    enabled: false
    model: none
    taskTemplate:
      name: none
    gate:
      plugin:
        name: noop
  deploy:
    plugin:
      name: noop
  scaling:
    kind: keda-scaledjob
    schedule: "*/30 * * * *"
```

The fork name (`forgejo`) is passed as a plugin argument. The sync engine looks
up the fork definition from the ConfigMap and runs `sync-fork.sh forgejo`.

---

## Single execution system

Fork maintenance runs entirely through harmostes — there is no separate
CronJob, no standalone scheduler. The workflow is:

1. Visible in the harmostes UI (Workflows, Flows, Live)
2. Triggered by schedule or webhook
3. Observable via OpenTelemetry traces and metrics
4. Subject to the same lifecycle tracking as every other workflow

The conflict-resolver is a **support service** for the sync engine (it handles
async conflict resolution), not a separate execution system.
