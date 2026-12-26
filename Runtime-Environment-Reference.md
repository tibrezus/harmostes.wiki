# Runtime Environment Reference

> **Reference** — how environment variables (credentials included) reach a
> harmostes runtime: the full chain from Bitwarden Secrets Manager to a pi
> extension's `process.env`, and the invariants code may rely on.

*Diátaxis: this page is the reference; [Credential-Management](Credential-Management.md) is the how-to (minting, rotating, adding a credential); [ADR-0011](ADR-0011-Helm-Chart-Owned-Deployment) owns the chart-rendering decision.*

## The chain

```
Bitwarden Secrets Manager (BSM project secrets)
  ↓  External Secrets Operator — ClusterSecretStore "bitwarden"
  │  (bitwarden-sdk-server; refreshInterval 1h per ExternalSecret)
Kubernetes Secret (same name as the ExternalSecret)
  ↓  chart worker-pool template — container env via secretKeyRef
Worker pool container env (the dispatcher's own environment)
  ↓  dispatcher: jobEnvAllowlist → jobCredentialEnv()
  │  (review-scoped names forwarded to review attempts ONLY)
Attempt Job env
  ↓  spawn filter: spawnSafeEnv() — FAIL-CLOSED allowlist for armed sessions
Agent process env
  ↓  pi extensions read process.env directly (same process)
Extension code (e.g. review-post, pillar-todo)
```

## The credential names that reach review sessions

| Env var | Source secret | Scope | Purpose |
|---|---|---|---|
| `HARMOSTES_FORGEJO_TOKEN` | `harmostes-forgejo-token` (BSM) | all sessions (spawnSafeEnv-justified, #749) | **THE one credential (owner ruling 2026-10-24)** — fleet-wide Forgejo token, tibrez identity, deliberately broad; safe because review-post's extension has no verdict-event path on any host (#680 by code, ADR-0019). The reviewer's posting credential and the pipeline's write path |
| `HARMOSTES_REVIEW_POST_TOKEN` | `harmostes-review-post-token` (BSM) | review attempts only | github.com posting half (the tools resolve it for github.com hosts) |
| ~~`HARMOSTES_FORGEJO_BOT_TOKEN`~~ / ~~`HARMOSTES_REVIEW_POST_TOKEN_FJ`~~ | — | — | **RETIRED (owner ruling 2026-10-24)**: BSM item removed; the worker's bot env is optional and stays absent; native review events on author-owned PRs 422 (forge self-review rule, #480) — the trailer COMMENT is the binding verdict the gate consumes |
| `LITELLM_URL` / `LITELLM_API_KEY` / `LITELLM_FALLBACKS` | `harmostes-litellm-token` + values | all sessions | model endpoint + key + fallback chains (#358/#359) |
| `HARMOSTES_AGENT_MODEL` | values (not a secret) | attempt Jobs (allowlisted forward) | the deployment's generic model default — the THIRD tier of the run-model chain (AgentProfile windows → template windows/model → this); forwarded so an inactive profile window resolves to the default instead of an empty model (#1142). The worker pins the resolved value into the run's spec once: pi args, node config, session metadata and the agent label all carry it |
| `PI_TOOL_BUDGET` / `_ALLOW` / `_NUDGE` | values (not secrets) | all sessions | turn-budget extension knobs (#484/#487); absent = inert |
| `HARMOSTES_SKILLS_REPO` / `_REV` | values | all sessions | served-skills git pin |

The approval-capable bot credential (`harmostes-forgejo-bot-token`) is
**stripped** by `agent.ChildEnv` — it never reaches an agent session; it
serves deterministic infrastructure only (gate sweep, converge step).

## Invariants (what code may rely on)

1. **Fail-closed forwarding.** `spawnSafeEnv` is the ONLY route into an
   armed review session: an env name not on the allowlist is dropped, not
   leaked. A new name requires an allowlist entry **with a written
   justification** — forgetting means the var is absent downstream, which
   is the safe direction. Prefer zero new names: an extension that needs
   "one more env var" should first fit inside the existing ones.
2. **Review-scoped by objective kind.** The post tokens are forwarded to
   review attempts only (`isReviewAttempt`); **presence in env IS the
   arming signal** — an extension can use it to detect "I am a review
   round" without a separate flag.
3. **Optional per deployment.** The chart default is `credentials: []`;
   the credential set lives in the GitOps values (k8s-config HelmRelease),
   never in public chart defaults. Every credential consumer must treat
   absence as a supported mode (the extension is inert for that function;
   the round degrades to the ledger path — it never fails because a
   deployment chose not to wire a token).
4. **Env is frozen at pod start.** ESO refresh (1h) updates the Kubernetes
   Secret; it does NOT update a running container's environment. A BSM
   rotation therefore lands on the **next** pod: a running round keeps its
   token to the end. Consumers should probe credentials once at
   `session_start`, stamp the result as a fact (the `repo_wiki_state`
   pattern), and treat a mid-round 401/403 as terminal for that channel —
   retrying with the same frozen value is waste (observed: #2833's
   nine-minute 403 fight).
5. **Scope is enforced by the forge, not by this codebase.** The code
   forwards the token; the forge rejects out-of-scope calls. A tool layer
   must still know the channel map (what the scoped credential can and
   cannot touch per host) so it never offers a 403-able path (#742).

## Run-identity HOME and mount ownership

Attempt Jobs run as uid 10001. The root `session-ownership` init creates the
per-pod emptyDir HOME at `/home/<uid>` and must leave the **directory itself**
owned by the run uid (`chown -R "$uid:$uid" "$home"`), not only the seeded
`.gitconfig`: pi mkdirs `~/.pi/agent` at startup (trust lock, credential
store, model catalog), and a root-owned 0755 home turns that mkdir into
`EACCES` — pi then reports an empty model completion and every dispatch dies
before turn one (#1142, fixed in the same init).

The same ownership rule covers every persistent mount the run must write;
chown the directory, not just files inside it. Both persistent mounts carry
the run uid:

- `/sessions` — the workflow lineage leaf (`SubPath` = the workflow name),
  chowned whenever the workflow has a sessions claim.
- `/attachments/sol-pi` — the repository-scoped sol-pi store leaf (`SubPath` =
  `<sanitized-repo>-<hash>`; or the attachment's effective `mountPath`), mounted
  into the init only when the workflow declares the repository-scoped
  attachment and chowned before the run starts. Without this, a store created by
  root before the uid flip makes uid 10001 log `scan INCOMPLETE:
  /attachments/sol-pi/...: permission denied` and degrades research/coverage
  writes (#1147).

Both chowns are conditional on the mount existing, so plugin-only workflows
with neither mount stay green. The init mounts only the SubPath **leaves**,
never the claim root, so it cannot migrate another workflow's or repository's
tree on the shared claim.

## Rotation

1. Update the value in BSM (the bitwarden skill wraps the CLI).
2. ESO syncs within the entry's `refreshInterval` (1h).
3. New pods pick it up at their next start; anything long-running holds
   the previous value until it ends (invariant 4). There is no hot-reload
   path — rounds are short-lived by design, so "next round" is the
   rotation boundary.
