# ADR-0011 — Helm-Chart-Owned Deployment

## Status

Accepted (2026-09-07). **Amended 2026-10-25**: the empty-default rule of Decision
§5 (credentials) is generalized to **every configuration value** — see the
Amendment section below.

## Context

By late 2026 the harmostes deployment surface in `k8s-config`
(`platform/harmostes/`) had grown to ~5,600 lines, ~90% of it executable code
embedded in YAML strings:

- `configmap-pr-review.yaml` — three complete bash+python programs
  (`workspace.sh`, `pr-review.sh`, `post-review.sh`) implementing the pr-review
  pipeline's deterministic phases;
- `configmap-tasks.yaml` — the full agent task prompts;
- `fork-maintenance/` — the entire fork-sync engine (sync/subtree/mapping
  scripts, checks, post-merge hooks, the resolver skill), the
  conflict-resolver Deployment, and a 26 KB TypeScript pi extension
  (`litellm-provider`) as a ConfigMap string;
- `workflow-templates.yaml` — the WorkflowTemplate CRs.

This shape failed operationally in predictable ways:

1. **Untestable.** Scripts inside YAML strings had no lint, no tests, no CI;
   every edit was a giant one-line diff of an escaped scalar.
2. **Duplication.** The ConfigMap `litellm-provider-extension` was a stale
   snapshot of the kernel's `extensions/litellm-provider/` (the #358 fallback
   chains never reached the resolver through it). `divergence-track` existed
   both in the kernel tree and vendored in k8s-config. The host abstraction
   (GitHub/Forgejo/Codeberg) was implemented three times.
3. **Wiring failures.** The chart's `pluginConfigMaps` list had to enumerate
   every plugin ConfigMap or the attempt Job died in 12 ms on a missing file,
   forever (#311). The same class struck fork-maintenance instances (#92).
4. **Chart tumors.** The chart grew `forkMaintenance.*` values purely to mount
   scripts that lived in another repository.

Meanwhile the framework already had the answer documented in
[Plugins](./Plugins): three distribution forms, of which **built-in (worker
image)** is the simplest — `rig-emit`, `wiki-lint`, `git-push`, and `noop`
already shipped that way and needed no wiring at all.

## Decision

**The chart owns everything; k8s-config keeps only values.** If a file in
k8s-config contains `bash`, `python`, or `typescript`, it is in the wrong
repository.

1. **Plugins are worker-image built-ins.** `workspace`, `pr-review`,
   `post-review`, and `fork-sync` moved verbatim into `plugins/` in the kernel
   repo, are `COPY`-ed into the worker image, and resolve by bare name via
   `BuiltinResolver`. No `configMap:` refs in templates, no
   `pluginConfigMaps` wiring (kept as a legacy escape hatch only).
2. **WorkflowTemplates ship as chart values** (`values.workflowTemplates`,
   rendered by `chart/templates/workflow-templates.yaml`). The archetype
   registry is still discovered by the UI from the cluster; changing a
   template is a chart-value change + release, reconciled by the existing
   ImagePolicy automation.
3. **Task prompts ship as chart values** (`values.tasks` → the
   `harmostes-tasks` ConfigMap).
4. **The fork-maintenance engine ships in the chart**
   (`chart/fork-maintenance/` rendered via `.Files.Get` into the same
   ConfigMap names the worker mounts at `/workspace/*`). Fork *definitions*
   are configuration and live in `values.forkMaintenance.defs`. The
   conflict-resolver Deployment + Service are gated chart templates
   (`values.forkMaintenance.resolver`). The resolver's `litellm-provider`
   extension renders from a pinned copy of the kernel's canonical
   `extensions/litellm-provider/`, with a `make test-extensions` drift gate —
   a copy without a drift check is how the stale #358-less snapshot happened.
5. **ExternalSecrets are chart values** (`values.credentials`, rendered by
   `chart/templates/externalsecrets.yaml`). The chart default is empty — the
   credential set is deployment-specific and lives in the GitOps HelmRelease,
   never in the public chart defaults.

`k8s-config/platform/harmostes/` reduces to the HelmRelease (with values),
the CRD bootstrap (`harmostes-crds`), valkey, the UI HTTPRoute, image
automation, and the workflow instances.

## Consequences

- **Plugin/prompt/template changes ride the release train** (image or chart
  version) instead of a ConfigMap push. Mitigation: releases are frequent and
  the chart already follows the latest version via Flux ImagePolicy; in
  exchange every change passes lint/tests/CI that ConfigMap edits never had.
- **The `#311` failure class is structurally gone** for built-ins: there is no
  mount wiring to forget.
- **The host abstraction is consolidated where lifecycles coincide**
  (#368 finding 7): `plugins/lib/git-host.sh` is the single bash mapping
  (API base / Forgejo-ness / token chain / clone URL) for the image builtins
  (`workspace`, `post-review`), mirroring the kernel's Go resolver
  (`internal/review/review.go`) with a CI-enforced Go↔bash mirror test. The
  engine's `chart/fork-maintenance/scripts/git-host.sh` stays a separate copy
  **by design**: it ships via the chart's engine ConfigMap, not the worker
  image — unifying it would couple image releases to chart releases.
- **The drift gate is the invariant**: `cmp` between `chart/files/` copies and
  their kernel sources runs in CI; helm renders ConfigMaps byte-identical to
  the previous kustomize output (verified during the migration).
- The harmostes agent skill and
  [Managing Workflows](./Managing-Workflows) /
  [Templates and Instances](./Templates-and-Instances) were updated to teach
  the new path; procedures describing a `k8s-config workflow-templates.yaml`
  are drift.

## Amendment 2026-10-25 — configuration is deployment-owned

Trigger: a model flip was attempted as a kernel PR (#777, withdrawn) because the
production model id sat in `chart/values.yaml` as a "default" and seven kernel
assertion surfaces (UI fixture markers, e2e specs, the fallbacks composition
pin, the golden) hard-coded it — a pure configuration flip appeared to require a
source change, full CI, and a release.

Decision §5's pattern is therefore **generalized from credentials to every
decision value**:

1. `chart/values.yaml` carries schema, one-line per-parameter documentation, and
   **empty defaults** — no production decision, no decision-history prose.
2. Decision fields (models, time windows, thinking, timeouts, budgets, caps) are
   wrapped in Helm `required` whose message carries the documentation; the
   deployment physically cannot render harmostes without deciding. Plumbing
   (storage classes, sizes) keeps documented zero-values. *Documented deviation*
   from Helm's "sane defaults" chart convention — the kernel default would be a
   phantom fleet decision.
3. The strip line is **per-field**: what the logic IS stays in the kernel (skill,
   taskTemplate, tools, gate/deploy plugins); how much / how long / which model
   is configuration and belongs to the HelmRelease values.
4. The skills pin, fallback chains, and fleet sampling policy remain **logic**
   (atomic chart=image release; ops escape hatch: `LITELLM_FALLBACKS`).
5. Preview environments carry their own inline values (obviously-test ids) in
   the k8s-config ResourceSet — they validate kernel code, never fleet config.
6. Four-layer mechanism so the operation stays boring: **L1** kernel CI boundary
   guard (config literals back into decision fields cannot merge);
   **L2** `AGENTS.md` at both repo roots (routing only); **L3** the wiki pages
   [Configuration Contract](./Configuration-Contract) and
   [Change a Configuration Value](./How-to-Change-a-Configuration-Value), one
   hop from Home; **L4** k8s-config CI render-conformance (`helm template` over
   the repo's values, assert the resolved decision values — a typo'd merge path
   fails visibly instead of silently doing nothing).

Companion: [Configuration Contract](./Configuration-Contract) ·
[Change a Configuration Value](./How-to-Change-a-Configuration-Value) ·
harmostes#778 · k8s-config#57.

## See also

- [Deployment](./Deployment) — chart structure and values
- [Plugins](./Plugins) — distribution forms
- [Fork Maintenance](./Fork-Maintenance) — engine vs. definitions
- [Credential Management](./Credential-Management) — `values.credentials`
