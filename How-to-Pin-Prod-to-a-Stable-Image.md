# How to Pin Prod to a Stable Image

> **How-to** — take git.rezus.cloud off the rolling dev channel, or put it back.

Prod runs `ghcr.io/rezuscloud/forgejo:16.0.2-dev.NNNNNN`, advanced by Flux
`ImagePolicy forgejo-dev` + ImageUpdateAutomation. Pinning = replacing the
setter-managed line with a literal tag.

## Pin (stable or any dev build)

`apps/forgejo/forgejo-helm-values.yaml`:

```yaml
image:
  # literal tag, NO {"$imagepolicy"} marker — automation stops touching the line
  fullOverride: ghcr.io/rezuscloud/forgejo:16.0.2-rezus.4
```

MR → Flux rolls the deployment. Rollback between pinned versions is another
one-line MR.

## Return to the channel

```yaml
image:
  fullOverride: ghcr.io/rezuscloud/forgejo:16.0.2-dev.000019 # {"$imagepolicy": "flux-system:forgejo-dev"}
```

Any syntactically-valid value works as the placeholder — ImageUpdateAutomation
rewrites it to the newest matching tag on its next pass.

## Verify

```bash
kubectl get imagepolicy forgejo-dev -n flux-system -o jsonpath='{.status.latestRef.tag}'
kubectl get deploy -n forgejo forgejo -o jsonpath='{.spec.template.spec.containers[0].image}'
```

See [Fork Registry](./Fork-Registry) for the full channel layout.
