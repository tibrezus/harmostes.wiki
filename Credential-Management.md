# Credential Management

How harmostes manages secrets: Git tokens, LLM API keys, webhook secrets, and
per-user tokens.

---

## Architecture

```
Bitwarden Secrets Manager (BSM)
  ↓ ExternalSecrets Operator syncs
Kubernetes Secrets (cluster)
  ↓ Dapr secret store component reads
Daprd sidecar (worker pod)
  ↓ env vars injected
Worker process
```

Harmostes never stores credential *values* in the chart or ConfigMaps. All
secrets originate from Bitwarden Secrets Manager (BSM) and are synced to the
cluster by the ExternalSecrets Operator. Since ADR-0011 the ExternalSecret
CRs themselves are rendered by the chart from `values.credentials` in the
GitOps HelmRelease — one entry per credential, no standalone
`externalsecret-*.yaml` files in k8s-config.

---

## Shared platform secrets

These secrets are declared in `values.credentials` (k8s-config HelmRelease)
and shared across all harmostes components:

| Secret | Keys | Purpose |
|--------|------|---------|
| `harmostes-github-token` | `token` | GitHub PAT for git push/PR/merge |
| `harmostes-litellm-token` | `url`, `key` | LiteLLM proxy URL + API key |
| `harmostes-rzc-token` | `username`, `password` | Git.rezus.cloud credentials |
| `harmostes-codeberg-token` | `token` | Codeberg PAT |
| `signoz-api` | `SIGNOZ_API_KEY` | SigNoz query API key |

These are injected as environment variables into the worker pool pod by the
chart. The consumer-exec'd one-shot worker inherits them.

### Dapr secret store

The `harmostes-secret-store` Dapr Component (type:
`secretstores.kubernetes`) abstracts Kubernetes Secret access. Components that
need secrets at runtime (not env injection) read through the Dapr API:

```
GET http://localhost:3500/v1.0/secrets/harmostes-secret-store/<secret-name>
```

---

## Per-user tokens (UI)

The web UI allows each authenticated user to register personal git tokens.
These are stored as Kubernetes Secrets with:

- Label `harmostes.dev/owner: <username>` (anti-spoof — set by the server)
- Label `harmostes.dev/token-type: <platform>` (github, gitlab, forgejo, codeberg)

When a user creates a workflow with a personal token, the Workflow CR's
`spec.workspaceRepo.tokenRef` points to their secret:

```yaml
workspaceRepo:
  tokenRef:
    name: alice-github-abcd1234
    key: token
```

The controller injects this token into the worker's environment for that run.

---

## Webhook secrets

Each workflow that accepts webhook triggers has a per-workflow HMAC secret:

| Secret | Used by |
|--------|---------|
| `forgejo-webhook` | forgejo fork-maintenance workflow |
| `signoz-webhook` | signoz fork-maintenance workflow |
| `rezuscloud-webhook` | rezuscloud wiki-lint workflow |

The controller verifies webhook signatures using these secrets before
triggering a run. Secrets are synced from BSM via ExternalSecret CRs.

---

## How to add a new credential

1. **Create the secret in BSM** (Bitwarden Secrets Manager)
2. **Add an entry to `values.credentials`** in the k8s-config HelmRelease:
   ```yaml
   credentials:
     - name: harmostes-new-service
       refreshInterval: 1h
       template:
         type: Opaque
       data:
         - secretKey: token
           remoteRef:
             key: HARMOSTES_NEW_SERVICE_TOKEN
   ```

   The chart renders the ExternalSecret (ADR-0011).
   ```
3. **Reference the secret** in the chart values or Workflow CR

> See the Bitwarden skill (`.agents/skills/bitwarden/SKILL.md`) for BSM
> operations.

---

## Privacy

- Telemetry (SigNoz) emits **sizes only** — secrets in URLs, tokens in args,
  and sensitive content are redacted before logging or tracing.
- The UI session viewer shows **full agent transcripts** (owner-only, behind
  Authentik SSO) — this is the only place raw content is visible.
- Per-user tokens are isolated by the owner label — a user cannot read
  another user's token secret.

## Forgejo hosts (git.rezus.cloud) — PAT required

Forgejo rejects basic-auth **passwords** for both the API (the `token`
scheme is mandatory) and git-over-HTTPS (removed upstream —
forgejo#2809). Machine access therefore uses a PAT, stored in BSM as
`HARMOSTES_FORGEJO_TOKEN`, synced by the `harmostes-forgejo-token`
ExternalSecret, and injected into the worker as `HARMOSTES_FORGEJO_TOKEN`
(API `token`-scheme headers; clone URLs as `https://<user>:<token>@…`).
The older `harmostes-rzc-token` username/password pair remains for
transitional fallback only. Gitea allows duplicate label *definitions* on
create — always check-by-name before creating labels via the API (the
dev-workflow helpers do; raw curls must too).
