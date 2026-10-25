# Change a Configuration Value

A configuration value (model, window, timeout, budget, …) is changed **in
k8s-config (GitLab) only** — never in the harmostes kernel, whose values are
empty by design ([Configuration Contract](./Configuration-Contract),
[ADR-0011 Amendment](./ADR-0011-Helm-Chart-Owned-Deployment)). Flux re-renders
in minutes; no kernel release, no CI round.

## Steps

1. **Look the parameter up** in the [Configuration Contract](./Configuration-Contract)
   — its path, meaning, and who sets it.
2. **Edit the prod values**: `k8s-config/platform/harmostes/gitrepository.yaml`,
   under the `workflowTemplates.<workflow>.agent` values block. Edit the **dev
   values** too (`dev/harmostes/harmostes-release.yaml`) so both channels decide.
3. **Open the MR.** The render-conformance CI job renders the chart against this
   repo's values and asserts the resolved decision values — a typo'd path fails
   visibly here instead of silently doing nothing (Helm values merge is
   deep-merge; a wrong key is a no-op).
4. **Merge.** Flux re-renders the HelmRelease within minutes.
5. **Verify**: `helmrelease` history in namespace `harmostes`, or the next
   attempt's model (`attempts` view / attempt spec).

## Example — change the primary model

```yaml
# platform/harmostes/gitrepository.yaml → values → workflowTemplates → pr-review → agent
model: litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16
models:
  - model: litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16
    start: "22:00"
    end: "08:00"
    tz: Asia/Shanghai
```

Both `model` (day) and `models[0]` (night window) — the window stays on the
same route as the day model (standing directive). The failover net for the
primary is a **kernel-owned resilience contract** (`fallbacks.ts`); if the new
primary has no chain entry there, pair the flip with a kernel chain PR
(reference it in the MR description).

## Never

- **Never** edit `chart/values.yaml` in the harmostes kernel to change fleet
  behavior — its decision fields are empty + `required` by design.
- **Never** silence a failing `required()` by adding a default to the chart —
  the kernel boundary guard fails that PR (#777 is the cautionary tale).
- **Never** change a value only in the preview ResourceSet and expect prod to
  move — previews carry deliberately-test values and validate code, not fleet
  config.
