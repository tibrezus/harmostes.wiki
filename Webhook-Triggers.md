# Webhook Triggers

> **How-to** — native git-host events wake workflows; all logic stays in harmostes.

Two event families are understood:

1. **Push events** (git): branch push → revision trigger (the original model).
2. **Consolidated `pull_request` events** (ADR-0006): GitHub-semantics
   payloads, action-dispatched (`labeled`, `unlabeled`, `synchronize`,
   `opened`, `reopened`, `closed`, `ready_for_review`; plus the Forgejo
   granular vocabulary `label_updated`/`synchronized`). These wake the
   **Review-Ready Gate** — see [PR-Review-Workflow](PR-Review-Workflow.md).

---

## How it works

```
git host ──(signed event)──▶ POST /webhook/{workflow-name}   (controller :8082)
   handler (dumb): verify HMAC → parse → annotate
       harmostes.dev/trigger-revision   (head SHA — wakes the workflow)
       harmostes.dev/trigger-pr         (host/owner/name#N — the gate's target)
       harmostes.dev/trigger-action
   controller: publish TriggerEvent (revision, pr, action) via Dapr pub/sub
              → clears the annotations (the payload carries the wake)
   worker: consumes → gate evaluates → proceed | waiting | standdown
```

The handler holds **no business logic**: it verifies the signature (by the
header the host sent — `X-Hub-Signature-256`, `X-Forgejo-Signature`, or
`X-Gitlab-Token`; fail-closed when a secret is configured), parses the
payload, and annotates. The gate re-verifies everything against the
authenticated API, so duplicate or early events are free.

One webhook per watched repo per workflow instance — the URL *is* the
routing; the instance's `spec.config.repos` is the scope allowlist (a signed
hook from an undeclared repo stands down).

Push events are scoped to the watched **branch** as well: the handler checks
`spec.source.branch` when set, and otherwise falls back to
`spec.config.branch` (thin UI-created graph instances such as `code-graph`
leave `source.branch` empty and carry the watched branch in `config`). Pushes
to other branches are acknowledged (`202`) but never armed — without the
config fallback a feature-branch push re-armed an import of the base branch's
tip (#1129). The watched repo uses the same seam (`spec.source.repo` /
`spec.config.repos`, or `spec.config.repo` for graph instances).

## Configuration

```yaml
spec:
  source:
    webhook:
      url: https://github.com/org/repo.git   # host identity (signature scheme)
      secretRef:
        name: harmostes-webhook-secrets
        key: repo-name
```

Create the host-side webhook pointing at
`https://harmostes.rezus.cloud/webhook/{workflow-name}`, events:
`pull_request` (and/or `push`), content-type `json`, the same secret.

## Forgejo notes (learned live)

- The granular event types (`pull_request_label`, `pull_request_sync`, …)
  send their own action vocabulary (`label_updated`, `synchronized`) — the
  handler accepts both vocabularies; the gate re-verifies state.
- Commit status objects carry the field **`status`** (GitHub sends `state`);
  the gate parses both.
- Statuses are listed newest-first with superseded attempts below; per
  context, the first (newest) entry wins.
- There is no commit-status webhook — CI completion cannot ring the doorbell;
  the armed gate's poll (~5 min) is the safety net by design.
- Review events by the PR author never render in the conversation — verdicts
  are posted as issue comments (see [PR-Review-Workflow](PR-Review-Workflow.md)).

## Why events + armed poll (not pure events)

Neither host sends a "CI went green for this PR" event Forgejo-style (GitHub
`status`/`check_run` events carry no `action` and 400 on missing PR fields).
So the label event arms the gate and the controller's poll interval
re-evaluates while armed: unarmed workflows cost zero API calls; armed ones
cost one PR fetch + protection/statuses per cycle, bounded by the horizon.
