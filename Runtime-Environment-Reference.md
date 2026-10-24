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
| `HARMOSTES_FORGEJO_TOKEN` | `harmostes-forgejo-token` (BSM) | all sessions (spawnSafeEnv-justified, #749) | fleet-wide Forgejo credential, owner-designated (#749). Deliberately broad — safe because review-post's extension has no verdict-event path on any host (#680 by code+identity, ADR-0019); the reviewer's posting credential |
| `HARMOSTES_REVIEW_POST_TOKEN` | `harmostes-review-post-token` (BSM) | review attempts only | comment-scoped posting credential, github.com half (#680) |
| `HARMOSTES_REVIEW_POST_TOKEN_FJ` | `harmostes-review-post-token-forgejo` (BSM) | review attempts only | comment-scoped posting credential, Forgejo half (#687); superseded by `HARMOSTES_FORGEJO_TOKEN` for Forgejo posting (#749); issue-comments only — the reviews API 403s by forge design (#742) |
| `LITELLM_URL` / `LITELLM_API_KEY` / `LITELLM_FALLBACKS` | `harmostes-litellm-token` + values | all sessions | model endpoint + key + fallback chains (#358/#359) |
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

## Rotation

1. Update the value in BSM (the bitwarden skill wraps the CLI).
2. ESO syncs within the entry's `refreshInterval` (1h).
3. New pods pick it up at their next start; anything long-running holds
   the previous value until it ends (invariant 4). There is no hot-reload
   path — rounds are short-lived by design, so "next round" is the
   rotation boundary.
