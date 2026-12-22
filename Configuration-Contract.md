# Configuration Contract

**What is configuration, where it lives, and who decides.** The doctrine is
[ADR-0011 (Amendment 2026-10-25)](./ADR-0011-Helm-Chart-Owned-Deployment);
this page is the reference. To *change* a value, follow
[Change a Configuration Value](./How-to-Change-a-Configuration-Value).

## The layering rule

> **harmostes (GitHub) ships logic and documentation only. Every configuration
> decision lives in k8s-config (GitLab).**

- **Configuration** = any value ops may change without a kernel release: model
  ids, time windows, thinking depth, timeouts, budgets, caps, feature flags,
  storage knobs. Set per environment in the HelmRelease values; Flux re-renders
  in minutes.
- **Logic** = behavior and contracts: workflow shapes, plugins, gates, skills,
  extensions, task prompts, resilience policies (fallback chains, sampling),
  the skills pin. Versioned, tested, released atomically as chart=images.

The merge chain: **HelmRelease values → chart render → WorkflowTemplate →
Workflow instance (field-wise merge — empty instance fields inherit the
template)**. The chart's own defaults are **empty**: decision fields are
`required` and the render fails without a deployment decision (the error text
is the parameter's documentation). This deliberately inverts Helm's
"sane defaults" convention — recorded in ADR-0011.

## Mandatory parameters (seeded; CI extracts the authoritative set)

| Path (under `workflowTemplates.pr-review.agent`) | Meaning | Type | Consequence of unset |
|---|---|---|---|
| `model` | The primary execution model, `litellm/`-prefixed | string | render fails |
| `models` | Time-windowed model overrides (night window); `[]` = day model always | list | render fails if key absent |
| `thinking` | Reasoning-depth declaration + sampling-intent signal | string | render fails |
| `timeout` | Attempt wall clock (seconds) | int | render fails |
| `toolBudget` | Per-attempt tool-call cap; `0` = uncapped (managed conceptually) | int | render fails |
| `maxFixes` | Fix-round bound for the gate loop | int | render fails |

The same pattern applies to every workflow's agent block and to any future
decision field. The authoritative list is what `required()` appears in the
rendered templates; the kernel CI boundary guard fails a PR that reintroduces
config literals into these fields.

## Knowledge scope retention (decision value)

Code-graph scopes are one immutable SQLite file per ingested revision
(`codegraph-<slug>-<sha12>.db`). Retention is a **decision value** (invariant 3):
the keep count lives in k8s-config's scheduled GC manifest (a periodic
workflow/CronJob invoking `harmostes graph gc --keep N`, or the env form
`HARMOSTES_KNOWLEDGE_RETENTION_KEEP`) — the kernel ships **no default that
could silently delete**, only a safe ceiling (`keep` ≤ 500) and the refusal
when neither flag nor env is given. Run `--dry-run` first; scopes whose
revision has an active attempt are protected and an unreadable scope refuses
the pass. Kernel mechanism: #1137.

## Not configuration (kernel-owned logic)

- **Skills pin** (`values.skills.rev`) — supply-chain-verified code riding the
  atomic chart=image release.
- **Fallback chains** (`fallbacks.ts`) and **fleet sampling policy** —
  resilience contracts; ops escape hatch: `LITELLM_FALLBACKS` whole-map env.
- **Plugins, gates, task prompts, tools lists** — what the logic *is*.

## Decision log

- **2026-12-21** — **knowledge scope retention** (kernel #1137; the k8s-config
  scheduled manifest is the decision carrier): `harmostes graph gc --keep N`
  keeps the newest N code-graph scopes per repo (import time = scope file
  mtime), dry-run first, refuses a missing keep, protects mid-attempt
  revisions, never touches wiki scopes. The kernel holds the ceiling (500),
  not the number.
- **2026-12-22** — retention decision landed in k8s-config MR !426 (issue #69):
  prod + dev CronJob `knowledge-gc` runs daily 03:30 UTC with
  `HARMOSTES_KNOWLEDGE_RETENTION_KEEP=20` on the worker image's
  `/usr/local/bin/harmostes graph gc` as `harmostes-controller` over the
  `harmostes-knowledge` PVC; `render-conformance (2g)` fails on a missing,
  zero, or >500 keep, a lost PVC mount, or the wrong service account.

- **2026-09-16/17** — deepseek-v4.1-flash (night window) failed to finalize;
  #536 pinned flash.
- **2026-09-20** — qwen3.8-max night-window experiment (#542/#543, Token Plan
  Night Plan clock) failed its first live round (empty 0-token completion, no
  proxy chain can catch an empty 200); window reverted to the day model.
- **2026-10-25** — **primary switched to `litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16`** (day + night, owner directive #776; landed via k8s-config !315). The anthropic-routed id initially ran with **no wired fallback** — chains are keyed by EXACT primary id, and the #363-era key lacks the `anthropic/` segment; the 2026-10-25 outage (every review round died at turn 1 on an upstream hiccup) was this gap, live. #781 wired the routed key. **Net = `zai/anthropic/glm-5.3-flash`** (verified live 2026-10-25: healthy at 23k-token contexts, 2.9s) — NOT flash: `ali/anthropic/qwen3.8-flash` is quota-dead until 2026-10-31 (429 Throttling.AllocationQuota, verified) and must not be a production net until that reset. The discount clock (Asia/Shanghai 22:00–08:00) stays.
- **2026-11-03** — primary switched to `litellm/ali/anthropic/deepseek-v4.1-flash` (day + night, owner directive; k8s-config): probed live (native reasoning, thinking wire accepted), the baked table already netted it to glm-5.3-flash, so no override was needed.
- **2026-11-04** — **primary switched to `litellm/strata/anthropic/q2_0`** (day + night, owner directive; k8s-config !365). The `LITELLM_FALLBACKS` override now pins the FULL fleet chain — `q2_0 → ali/anthropic/qwen3.8-flash → zai/anthropic/glm-5.3-flash` — in both envs (the override replaces the baked table wholesale; the baked belt entry shipped in 1.11.7, harmostes#880). Probed live: all three groups serve the fleet key; in-pool wiring log shows `fallbacks wired: strata/anthropic/q2_0 → …` on worker 1.11.7. render-conformance (2c) enforces the chain. The resolver's glm-4.7 pin is unchanged (its Deployment does not receive the env). Dev's AgentProfile window flipped off the retired mtplx speed group.
- **2026-11-04** — the fleet-wide AGENT SESSION cap: **2 concurrent agent sessions namespace-wide** (owner directive; k8s-config !367, kernel #887 released 1.11.9). This is a SESSION bound, not ADR-0007's per-workflow claim bound: `worker.job.maxConcurrent` stays per class (chart default 5), `worker.job.agentSessionCap` is the fleet ceiling. A plugin-only run (`agent.enabled: false`) holds no slot; `harmostes.dev/agent-session` labels the Jobs counted. Enforced twice — the gate's sweep (before arming) and the dispatcher (at spawn) — and fail-closed when the count is unavailable. Saturation names the binding dimension (#889 fix: the status/log had said "capacity full (0/5 dispatched)" while the fleet cap was the blocker). k8s-config CI (render-conformance 2d) asserts the decided value in both envs.
- **2026-12-14** — **knowledge store volume** (KS-3, ADR-0028; k8s-config !423 values-first, kernel #1088 inert-default block): `worker.knowledge: {enabled: true, size: 10Gi, storageClass: juicefs-sc}` prod+dev — one RWX claim (`harmostes-knowledge`), one SQLite file per Knowledge Scope (WAL mode). **RWX is required, not stylistic**: attempt Jobs schedule across all 4 nodes; an RWO class crash-mounts everywhere but the claim's node. juicefs-sc is the proven precedent (`worker.sessions` carries SQLite session state for the same Jobs). Preview carries no persistence (same as sessions). No embedder value — no WP before KS-12 consumes one. The chart default is inert (disabled renders no PVC, no env — the KS-2 byte-identical-Jobs contract); k8s-config render-conformance 2f asserts the values in both envs.
- **2026-12-14** — **primary switched to `litellm/zai/anthropic/glm-5.4`** (day + night, owner directive; k8s-config !422). Root cause: the **2026-12-13 catalog rebuild** 404'd `strata/anthropic/q2_0` on EVERY route — the pr-review fleet died 3× with kernel #504 EMPTY-completion messages while the rebuild raced production (the 404 shape also eats the fallback net: a 200-empty turn is not a proxy error, so glm chains never fired). Fleet key verified intact through the incident (BSM ↔ cluster byte-identical). Probed live on the fleet key before the MR: glm-5.4 1.7s correct, qwen4-max-preview 2.1s correct, deepseek-v4.1-flash-1017 1.7s correct (owner-directed -1017 snapshot id). **Chain = `glm-5.4 → ali/anthropic/qwen4-max-preview → ali/anthropic/deepseek-v4.1-flash-1017`** — family/model split so one upstream's per-model quota cannot kill the chain; the LITELLM_FALLBACKS override replaces the baked kernel table wholesale, so no kernel chain PR was needed. Gotchas recorded for the next flip: the bare `ali/deepseek-v4.1-flash` id **403s** for the fleet key since the rebuild — only the dated -1017 snapshot serves; render-conformance 2c pins the chain in CI and its assertion must ride the same MR as the values. Verified live post-merge: attempt Jobs carry the new chain, and the fleet's first review under glm-5.4 completed green (KS-2's PR, Harmostes/harmostes#1084).
- **2026-11-14** — the FAILOVER DEADLINE: **100s** (`worker.litellmPrimaryTimeoutS`, prod+dev, k8s-config !372). Reactiveness directive: the local strata primary is attempted FIRST, but a busy local box is a SILENT primary — the deadline is what shifts the request to the ali fallback. Kernel 1.11.13 (#896) attaches LiteLLM request-level `timeout` + `num_retries: 0` to every chained model: a silent primary dies at 100s and the proxy fails over immediately (default retries would re-queue the same busy box once per retry — deadline × (1+retries) before the shift; live-proven both directions: with the lever, a 1s deadline shifted strata→ali in 3.3s; without it, the proxy retried strata and strata served). Composite contract: pi's HTTP wall is 2 min (`httpIdleTimeoutMs` 120000 in the worker image settings.json — idle/TTFB semantics, a healthy stream never trips it; the pi-side wall is the BACKSTOP, not the shift: pi aborting its own request cannot move the proxy), and pi retries the whole request exactly ONCE (`retry.provider.maxRetries` 1) — that attempt restarts at the primary. Invariant (enforced by kernel CI AND k8s-config render-conformance 2e): deadline < 120s, or the shift could never land inside the wall. `"0"` = off.
