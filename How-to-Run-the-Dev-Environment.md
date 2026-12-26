# How-to: Run the Dev Environment

> **How-to** — spin up, verify, use, and tear down the ephemeral
> `harmostes-dev` environment. Every ui-v3 change ([ADR-0012](./ADR-0012-UI-v3-Temporal-Chassis-Console))
> lands and is exercised here **before** production.

## What it is

A complete second harmostes stack (controller, worker pool, UI, Dapr
components, dedicated Valkey) in the `harmostes-dev` namespace, deployed as
plain Flux HelmReleases (the forgejo house pattern) and reconciled by a Flux
Kustomization that the production sync **cannot see** (the FluxInstance
watches `./clusters/production` only; the dev root lives at
`clusters/dev/harmostes-dev.yaml` in k8s-config).

> **Why not a KubeVela Application wrapper** (verified live, 2026-09-11):
> wrapping Flux HelmReleases as KubeVela raw components gives the objects two
> lifecycle owners — Flux prune/remediation and KubeVela resource-tracker GC.
> After a failed chart install they contended and teardown wedged on double
> finalizers, fatal for an environment whose defining property is clean
> destruction. KubeVela Applications remain the pattern for raw-manifest apps
> with no other controller involved.

Channel semantics ([ADR-0012](./ADR-0012-UI-v3-Temporal-Chassis-Console) §8):

| Environment | Chart version | Advances when |
|---|---|---|
| `harmostes-dev` | `>=0.0.0-0` (latest) | automatically — the kernel release pipeline publishes on every push to `main` |
| `harmostes` (prod) | pinned (e.g. `1.2.0-156`) | **only by explicit MR** bumping the pin, after the release ran green on dev |

## Spin up (once per session)

```bash
# 1. One-time: the ghcr pull secret (HelmRepository auth) is namespace-scoped
kubectl get secret ghcr-pull -n harmostes -o yaml \
  | grep -v '^\s*uid:\|resourceVersion:\|creationTimestamp:\|namespace:' \
  | kubectl apply -n harmostes-dev -f -

# 2. Apply the dev root (the ON switch)
kubectl apply -f clusters/dev/harmostes-dev.yaml   # run from a k8s-config checkout

# 3. Watch it come up (~1–2 min)
kubectl -n harmostes-dev get pods -w
# expect: harmostes-controller-*, harmostes-worker-pool-*, harmostes-ui-*,
#         harmostes-valkey-master-0 — all Ready, each workload with its daprd sidecar
```


### Per-PR preview environments (the automated path, k8s-config#40)

Label a kernel PR `preview` and k8s-config's ResourceSet provisions
`harmostes-pr<id>` automatically: plain ResourceSet-owned objects (valkey
Deployment/Service + a flux-system GitRepository pinned to the PR SHA +
the HelmRelease rendering the PR's chart, with the PR's images from the
preview-artifacts workflow) — the fleet pattern, **no KubeVela wrapper**
(harmostes#969: the vela-emitted HelmRelease sat outside the ResourceSet
inventory, so GC deleted it in the same batch as the namespace). The
chart must NOT render its Namespace either: `namespaceCreate: false` (chart
1.11.23, harmostes#975/#984) — the ResourceSet is the single lifecycle owner,
and helm never claims, prunes or waits on the namespace. Defense in depth: the
ResourceSet Namespace carries `helm.sh/resource-policy: keep`, which helm's
uninstall filters out of the delete/wait list (the #969 circular wait) and its
upgrade prune skips (live-annotation read). `uninstall.disableWait: true` stays
as a belt-and-suspenders. **External URL: `harmostes-pr<id>.dev.rezus.cloud`**
(wildcard TLS via the gateway's preview listener — production Let's Encrypt
since k8s-config#40/!186). The default posture is a **read-only view of
prod** (`ui.viewNamespace` + `ui.readOnly` + `ui.readOnlyAs`): anonymous
visitors see the owner's live fleet, every mutating route refuses; the
dev-header identity path coexists for envs that flip `devWrite` without
`readOnly`. Closing the PR GCs the whole namespace — the HelmRelease
terminates FIRST (flux-operator's staged GC), then the namespace. See
ADR-0012 §8 (ephemeral-environment amendments); the Flux root below
remains the standing manual environment.

## Verify

```bash
# The HelmRelease reports healthy (dev is a plain HelmRelease — no vela)
kubectl -n harmostes-dev get helmrelease harmostes-dev

# The UI (no public route — deliberately internal)
kubectl -n harmostes-dev port-forward svc/harmostes-ui 18083:8083 &
curl -s -H 'X-Harmostes-Dev-User: tibrez' http://127.0.0.1:18083/healthz

# Prod is untouched by a kernel release: the pin holds
kubectl -n harmostes get helmrelease harmostes \
  -o jsonpath='{.spec.chart.spec.version}'   # → the pinned version, unchanged
```

To exercise a kernel change end-to-end: merge the kernel PR → the release
pipeline publishes a new chart → dev's `>=0.0.0-0` picks it up within one
reconcile interval → verify on the dev UI. Production stays on the pin until
you promote it (below).

## Promote a release to production

Bump the pin in `platform/harmostes/gitrepository.yaml`
(`version: "1.2.0-156"` → the release that ran green on dev) via MR. That MR
**is** the promotion record.

## Tear down

```bash
kubectl delete -f clusters/dev/harmostes-dev.yaml
# prune removes everything it applied, incl. the namespace. Namespace
# termination can take a few minutes (finalizer sweep) — WAIT until
# `kubectl get ns harmostes-dev` returns NotFound before respawning:
until ! kubectl get ns harmostes-dev >/dev/null 2>&1; do sleep 10; done
# Respawning = spin up again from step 1 (ns → secret → root).
```

Teardown never affects prod: no prod object references anything in
`harmostes-dev` (separate Valkey, separate keyspace, CRDs are cluster-scoped
and shared read-only). The full cycle (teardown → termination → respawn →
green) was verified live on 2026-09-11.

## Notes

- **Run identity**: attempt Jobs run as uid 10001. The root
  `session-ownership` init chowns both persistent mounts the run writes —
  `/sessions` (the workflow lineage leaf) and `/attachments/sol-pi` (the
  repository-scoped sol-pi store leaf) — plus the per-pod HOME, so a dev
  attempt can read and write both across the uid flip. See
  [Runtime-Environment-Reference](./Runtime-Environment-Reference) § Run-identity
  HOME and mount ownership.
- **Credentials**: dev carries the minimal chart-`credentials` set (LiteLLM,
  GitHub PAT) — BSM sync via the cluster-scoped `bitwarden` store needs no
  manual step.
- **Fork-maintenance** is disabled in dev (no engine, no defs).
- **Observability**: dev pods ship OTel to the shared SigNoz (labeled by
  namespace — dev traffic is distinguishable from prod).
- **Workflow instances**: dev starts with none. Under
  [ADR-0012](./ADR-0012-UI-v3-Temporal-Chassis-Console) they will be created
  through the dev UI (`/workflows/new`) once the write path ships.
