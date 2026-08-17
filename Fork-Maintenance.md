# Fork Maintenance

How harmostes keeps forks of upstream projects continuously synced —
guaranteeing the release branch is always functional.

---

## The problem

You maintain a fork of an upstream project (e.g., Forgejo, Dapr) that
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
everything in the **prepare** phase.

### Event-driven trigger (mirror-branch + push webhook)

harmostes does **not poll** the upstream. Instead, a GitHub Action on the fork
repo keeps a **mirror branch** in sync with the upstream. When the mirror
moves, GitHub fires a native `push` webhook — harmostes listens for it and
triggers the sync. When the upstream is static, harmostes receives nothing and
dispatches zero workers.

```
Upstream project (any git host)
    │
    ▼  (GitHub Action, every 6h — runs on GitHub infrastructure, not our cluster)
GitHub fork repo: v{N}.0/forgejo  ← mirror branch (exact copy of upstream)
    │
    ▼  (GitHub push webhook — only fires if SHA actually changed)
harmostes controller (POST /webhook/fork-maintenance-forgejo)
    │  HMAC verified, branch filtered
    ▼
worker-pool → fork-sync → merges mirror into release branch → PR → auto-merge
```

**Why not a webhook on the upstream?** We don't own the upstream repo (e.g.,
`codeberg.org/forgejo/forgejo`). GitHub webhooks only fire on repos you own.
The mirror-branch pattern uses GitHub's own infrastructure (Actions) to detect
upstream changes, then fires a webhook on **our** fork repo — which we control.

**Why not poll from harmostes?** Polling the upstream from the cluster means
running the full sync (clone + merge-base) every few minutes, even when nothing
changed. This wastes compute and causes unbounded Attempt CR growth. The
mirror-branch approach offloads detection to GitHub's free-tier Actions, and
harmostes stays in a pure listening state.

### The upstream-mirror Action

The fork repo carries a `.github/workflows/upstream-mirror.yml` workflow that:

1. Runs every 6 hours (GitHub Actions cron)
2. Fetches ALL upstream release branches matching `v*/forgejo`
3. Pushes each to the corresponding mirror branch on the fork
4. If a branch is unchanged → `git push` says "Everything up-to-date" →
   GitHub fires **no push event** → harmostes receives nothing
5. If a branch changed → push succeeds → push webhook fires → harmostes triggers

The Action **auto-discovers new versions**. When upstream creates `v17.0/forgejo`,
the next Action run mirrors it automatically — no reconfiguration needed.

### Version upgrades

The Workflow CR's `source.branch` field controls which release line is actively
synced. Upgrading from v16.0 to v17.0:

1. Change `source.branch` from `v16.0/forgejo` to `v17.0/forgejo` in the
   Workflow CR (k8s-config, via Flux)
2. The upstream-mirror Action already mirrors `v17.0/forgejo` (auto-discovered)
3. The next push to `v17.0/forgejo` triggers the webhook
4. harmostes runs fork-sync, which merges `v17.0/forgejo` into the release branch

No Action changes, no code changes — just one field in the Workflow CR.
For a full major transition (new `rezus/forgejo-17` release branch, carried
customizations, flipped defaults), see the agent runbook in the
[fork-maintenance skill](https://github.com/tibrezus/harmostes/blob/main/.agents/skills/fork-maintenance/SKILL.md#agent-interventions).

---

## Release channels (continuous deployment)

Forgejo ships on **two event-driven lines, three artifact streams**. The key
to reading the flow: **harmostes is the upstream conduit** (mirror-branch
webhooks only — a push to a release branch does NOT re-trigger it), **GitHub
Actions are the builders**, **Flux is the deployer**.

```
STABLE LINE (v16) — release branch rezus/forgejo-16
  codeberg v16.0/forgejo ──(mirror action, 6h)──▶ mirror branch v16.0/forgejo
        push webhook (branch filter)
        └▶ harmostes fork-maintenance-forgejo:
             merge → hook → gates → validate → pr ─auto-merge─▶ push to -16
                                                           │
             ┌─────────────────────────────────────────────┤
             │ (Phase 3 pending) tag phase cuts            ▼
             │ v16.0.2-rezus.N on EVERY changed sync   dev-build.yml
             │         │                               (16.0.2-dev.NNNNNN,
             │         ▼                                dev-16, dev; multi-arch)
             │   release.yml ── stable artifacts              │
             │   (images/chart/CLI; consumed by anyone,       ▼
             │    prod does NOT run these)          Flux ImagePolicy forgejo-dev
             │                                    → ImageUpdateAutomation commits
             │                                      tag in git → prod HelmRelease
             │                                      rolls (git.rezus.cloud)
             └─ conflicts: merge →(failed)→ resolver agent (external, async)

DEV-NEXT LINE (v17 pre-flight) — branch rezus/forgejo-next
  codeberg forgejo (upstream MAIN) ──(same mirror action)──▶ main/forgejo
        push webhook (branch filter)
        └▶ harmostes fork-maintenance-forgejo-next:
             merge → hook → gates → validate → pr ─auto-merge─▶ push to -next
             (NO tag node — this channel never mints versions)      │
                                                                    ▼
                                                    dev-build.yml (next.NNNNNN, next)
                                                                    │
                                                    Flux ImagePolicy forgejo-next
                                                  → canary forgejo-dev-next (SQLite,
                                                    no ingress). v17 migrations land
                                                    here WEEKS before the stable runbook.
```

Same fork repo, one webhook secret, two Workflow CRs — routing is purely the
`source.branch` filter (`v16.0/forgejo` vs `main/forgejo`). Both channels
share the fork def delta shape (patches + additive_paths) and the same
post-merge hook (SDK regen); they differ in `auto.release` (true / false).

Operating notes:

- **Tag ordering**: `16.0.2-dev.NNNNNN` zero-padded run numbers — fixed-width
  lexical == numeric; ImagePolicy `alphabetical` **`order: asc`** (empirically
  selects the lexically GREATEST match in flux v2.6 — desc selects the least).
- **Multi-arch**: -16 dev images are amd64+arm64 (prod runs on the arm64 OCI
  control-plane — juicefs-valkey co-location — by design); -next canary is
  amd64 on an amd64 worker.
- **Cache-less builds**: cross-platform gha cache executes amd64 go-generate
  tools under the emulated arm64 stage (`exec format error`).
- **dev-next version identity**: derived from topology at build time
  (`17.0.0-dev.328.g<sha8>+gitea-1.22.0`, Codeberg-style) — a state
  description, never an addressable artifact name.
- **Charts**: canary pins the stable chart (18.0.2-rezus.1) from
  `oci://ghcr.io/tibrezus/charts` + BSM pull secret; app images float.

## Version identity (upstream-identity versioning)

**The fork mints no version of its own — identity is the upstream version.**
The deployed binary reports `16.0.2`, upstream tags stay reachable, and the
customization delta is plain commits — never a version suffix.

| Concept | Value | Mechanism |
|---------|-------|-----------|
| Identity | `16.0.2` | derived from the release tag (nearest upstream version) |
| Provenance | `+rezus.N` | semver *build metadata* — ignored for precedence — in `VERSION` |
| Docker tag | `16.0.2-rezus.N` | hyphen-encoded (docker forbids `+`) |
| Fingerprint | `16.0.2-rezus.N-<shortsha>` | exact build, immutable |
| Chart | `18.0.2-rezus.N` | forgejo-helm N+2 offset convention |
| Release trigger | `v16.0.2-rezus.N` | machine-cut by the sync engine's auto-release — **never hand-typed** |

There are **no hand-edited version files and no hand-bumped counters** (the old
`distributions/*.env` with `16.0.2-rezuscloud.3` is gone). "What's different vs
upstream?" is provenance, not version:

```bash
git log v16.0.2..rezus/forgejo-16 --grep '^RZ/'
```

## Commit convention (RZ/)

Every commit the maintenance system (or its agents) creates carries an `RZ/`
subject prefix:

| Prefix | Who | Meaning |
|--------|-----|---------|
| `RZ/sync:` | sync engine | upstream merge appended to the release line |
| `RZ/bp:` | `backport.sh` / agent | upstream commit cherry-picked ahead of the next release (carries `(cherry picked from …)`) |
| `RZ/resolve:` | conflict-resolver agent | conflict resolution on a sync/backport branch |
| `RZ/feat:` / `RZ/fix:` | humans | new fork customizations |

## Agent interventions (human touchpoints → the pi agent)

| Human touchpoint | Harmostes |
|------------------|-----------|
| Merge upstream regularly | Event-driven sync: mirror-branch webhook → `sync-fork.sh` (no human) |
| Resolve merge conflicts | `resolve-conflict.sh`: pi agent + skill + gate-feedback loop |
| Backports of critical fixes | `backport.sh` — deterministic cherry-picks through the full gate chain; agent on conflict |
| Start the next major's release line | Major-version transition runbook (agent): branch `rezus/forgejo-17` from `-16`, merge upstream v17, full gates, flip defs + Workflow CR + default branch |

The agent replaces the human; **the gates replace peer review** (an agent's
"I resolved it" is a claim — green gates are proof).

---

## The sync cycle

1. **Clone** the fork repo (shallow clone of the release branch)
2. **Merge** the upstream mirror branch into a sync branch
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

Each fork is defined as a YAML file. Example (forgejo):

```yaml
name: forgejo
upstream:
  url: https://codeberg.org/forgejo/forgejo
  branch: v16.0/forgejo   # upstream release branch
fork:
  url: https://github.com/rezuscloud/forgejo
  default_branch: rezus/forgejo-16 # release branch, branch-per-major (carries our patches)
  mirror_branch: v16.0/forgejo     # clean upstream mirror (kept by the Action)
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
| `upstream.url` | The upstream repo URL (any git host) |
| `upstream.branch` | The upstream release branch to merge FROM |
| `fork.default_branch` | The fork's release branch (carries customizations) |
| `fork.mirror_branch` | Clean upstream mirror — kept updated by the upstream-mirror Action |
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

The workflow is **graph-native**: the sync engine's phases are REAL nodes, and
the out-of-band systems are declared as `external` (display-only) topology —
the Map renders the whole story, the executor runs the real nodes:

```
upstream → mirror ──▶ merge ─┬─ changed ─▶ hook ─▶ gates ─▶ validate ─▶ pr ─ changed ─▶ tag
              (webhook)      │                                                        │
                             └─ failed ─▶ resolver (pi agent, async)          release pipeline
```

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: fork-maintenance-forgejo
  labels:
    harmostes.dev/owner: tibrez
spec:
  source:
    kind: webhook
    webhook:
      url: https://github.com/rezuscloud/forgejo
      secretRef: { name: webhook-secrets, key: forgejo-upstream }
    branch: v16.0/forgejo      # only this mirror branch triggers
  graph:
    nodes:
      - { id: upstream, type: external, label: Upstream,        config: { component: upstream } }
      - { id: mirror,   type: external, label: Mirror action,   config: { component: mirror-action } }
      - { id: merge,    type: plugin,   label: Merge upstream,  config: { name: fork-sync, configMap: fork-maintenance-plugins, args: [forgejo, merge] } }
      - { id: hook,     type: plugin,   label: Post-merge hook, config: { name: fork-sync, configMap: fork-maintenance-plugins, args: [forgejo, hook] } }
      - { id: gates,    type: plugin,   label: Divergence + patches, config: { … } }
      - { id: validate, type: plugin,   label: Validation,      config: { … } }
      - { id: pr,       type: plugin,   label: PR + auto-merge, config: { … } }
      - { id: tag,      type: plugin,   label: Release tag,     config: { … } }
      - { id: resolver, type: external, label: Conflict resolver,  config: { component: agent } }
      - { id: release,  type: external, label: Release pipeline,  config: { component: release-pipeline } }
    edges:
      - { from: upstream, to: mirror }
      - { from: mirror, to: merge }
      - { from: merge, to: hook, when: changed }      # no-op (changed:false) → merge skipped → done
      - { from: merge, to: resolver, when: failed }   # conflict → async agent (display-only target)
      - { from: hook, to: gates }
      - { from: gates, to: validate }
      - { from: validate, to: pr }
      - { from: pr, to: tag, when: changed }          # PR left for review → no release
      - { from: tag, to: release }
```

**External nodes** are never executed — they declare systems that act
out-of-band (the upstream, the mirror action, the async conflict resolver, the
tag-triggered release pipeline). Edges to them are routing annotations; a
failed node routed to an external target is a legitimate terminal state
(async delegation), so a conflict run completes green with an honest failed
envelope on the merge node.

### Infrastructure requirements

| Component | What | Where |
|-----------|------|-------|
| **HTTPRoute** | `/webhook/*` → controller:8082 (bypasses Authentik) | k8s-config |
| **Webhook secret** | HMAC key shared between GitHub and harmostes | BSM → ExternalSecret |
| **upstream-mirror Action** | Mirrors upstream → fork mirror branches | fork repo `.github/workflows/` |
| **Push webhook** | GitHub → harmostes webhook endpoint | fork repo settings |

---

## Single execution system

Fork maintenance runs entirely through harmostes — there is no separate
CronJob, no standalone scheduler. The workflow is:

1. Visible in the harmostes UI (Workflows, Flows, Live)
2. Triggered by push webhook (event-driven, zero polling)
3. Observable via OpenTelemetry traces and metrics
4. Subject to the same lifecycle tracking as every other workflow

The conflict-resolver is a **support service** for the sync engine (it handles
async conflict resolution), not a separate execution system.
