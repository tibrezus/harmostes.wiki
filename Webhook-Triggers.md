# Webhook Triggers

> **How-to** — event-driven triggers without the poll delay.

By default, workflows run on a poll interval (every 5 minutes). Webhook triggers
eliminate this delay — git hosts push events to Harmostes immediately when code
changes.

---

## How it works

```
  Git host (push) ──HTTP POST──▶ Controller (:8082)
                                  │
                                  verify HMAC signature
                                  │
                                  resolve workflow by name
                                  │
                                  set trigger-revision annotation
                                  │
                                  controller schedules worker Job immediately
```

The controller hosts a plain HTTP server (port 8082) at `POST /webhook/{workflow-name}`.
When a push event arrives:

1. The controller **verifies the HMAC signature** (GitHub, GitLab, or Forgejo
   format).
2. It **resolves the workflow** by name from the URL path.
3. It checks that the workflow is **enabled** and has **no active Job** (safety:
   no double-scheduling).
4. It sets a `harmostes.dev/trigger-revision` annotation on the Workflow CR
   with the pushed revision.
5. The controller reconciles, sees the trigger, and **schedules a worker Job
   immediately** — no 5-minute wait.

---

## Configuration

Add a `webhook` block to your workflow's `source`:

```yaml
spec:
  source:
    kind: webhook                          # or "git" with a webhook sub-block
    webhook:
      url: https://github.com/rezuscloud/platform-website.git
      secretRef:                           # production: reference a Kubernetes Secret
        name: harmostes-webhook-secrets
        key: platform-website
```

### Secret reference (recommended for production)

The HMAC secret lives in a Kubernetes Secret, referenced by name + key:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: harmostes-webhook-secrets
  namespace: harmostes
type: Opaque
stringData:
  platform-website: "your-hmac-secret-here"
```

```yaml
source:
  webhook:
    url: https://github.com/rezuscloud/platform-website.git
    secretRef:
      name: harmostes-webhook-secrets
      key: platform-website
```

### Inline secret (testing only)

```yaml
source:
  webhook:
    url: https://github.com/rezuscloud/platform-website.git
    secret: "your-hmac-secret-here"       # NOT recommended for production
```

---

## Git host setup

### GitHub

1. Go to your repo → **Settings** → **Webhooks** → **Add webhook**.
2. **Payload URL:** `https://harmostes.rezus.cloud/webhook/platform-website` (adjust
   the workflow name and your ingress URL).
3. **Content type:** `application/json`.
4. **Secret:** your HMAC secret (must match the Secret in k8s).
5. **Events:** Just the **push** event.

### GitLab

1. Go to your project → **Settings** → **Webhooks**.
2. **URL:** `https://harmostes.rezus.cloud/webhook/my-workflow`.
3. **Secret token:** your HMAC secret.
4. **Trigger:** Push events.

### Forgejo / Gitea / Codeberg

1. Go to your repo → **Settings** → **Webhooks** → **Add webhook** → **Gitea**.
2. **Target URL:** `https://harmostes.rezus.cloud/webhook/my-workflow`.
3. **HTTP method:** POST.
4. **Secret:** your HMAC secret.
5. **Trigger on:** Push events.

---

## Signature verification

The controller supports all three common signature header formats:

| Host | Header | Format |
|---|---|---|
| GitHub | `X-Hub-Signature-256` | `sha256=<hex>` |
| GitLab | `X-Gitlab-Token` | exact match |
| Forgejo/Gitea | `X-Gitea-Signature` | `sha256=<hex>` |

The controller tries each format in order. If none matches, the request is
rejected with `401 Unauthorized`.

---

## Combining with polling

A workflow can have **both** a `git` source (for polling) and a `webhook`
trigger. The webhook provides immediate runs; the poll is the safety net for
missed webhooks:

```yaml
source:
  kind: git
  repo: https://github.com/rezuscloud/platform-website.git
  branch: master
  webhook:
    url: https://github.com/rezuscloud/platform-website.git
    secretRef:
      name: harmostes-webhook-secrets
      key: platform-website
```

---

## Ingress

The webhook endpoint must be reachable from the git host. The Helm chart creates
a ClusterIP Service for the controller on port 8082. You need a Gateway API
HTTPRoute (or Ingress) to expose it:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: harmostes-webhook
  namespace: harmostes
spec:
  parentRefs:
    - name: your-gateway
  hostnames:
    - harmostes.rezus.cloud
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /webhook
      backendRefs:
        - name: harmostes-controller
          port: 8082
```

---

## Debugging

### Check if webhooks are arriving

```bash
kubectl logs deploy/harmostes-controller -n harmostes | grep webhook
```

### Verify the secret matches

The HMAC secret in the Kubernetes Secret must exactly match the secret
configured on the git host. A mismatch produces `401` responses.

### Trigger annotation loop

If the `harmostes.dev/trigger-revision` annotation is not cleared after
scheduling, the controller will reschedule in a rapid loop. This was a bug in
early versions; fixed in v0.15.0. Ensure you're running ≥ v0.15.0.

---

## See also

- [Design Note — Event-Driven Triggers](./Design-Note--Event-Driven-Triggers) — the original proposal
- [Workflow CRD Reference](./Workflow-CRD-Reference) — `source.webhook` fields
- [Architecture](./Architecture) — the controller's webhook HTTP server
- [Deployment](./Deployment) — exposing the webhook endpoint
