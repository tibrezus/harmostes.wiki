# ADR-0027 — Running Fork Maintenance Via a Temp K8s Job (and the component-localization hard requirement)

Status: accepted (introduced 2026-09-14 as part of the fork-maintenance design; renumbered from the conflicting ADR-0011 slot, 2026-12-13 — two documents had carried the ADR-0011 number; the deployment-tier ADR keeps it)
Relates: ADR-0011 (Helm-chart-owned deployment → three-tier), ADR-0016-era fork-maintenance arcs, #573 (the temp-job decision), #627 (engine ownership), #1073 (the templates monorepo)

## Context

Fork conflicts (upstream refusals to merge) need an asynchronous resolution
service: an agent-driven reconciler that picks up `fork.conflict.needs-resolution`
events, resolves the conflict through the safeguard chain, and merges. The
original decision ran it as a temp-K8s-Job spawned per conflict; it then became
a chart-owned Deployment, and the localization amendment below is its final
shape. The three numbered rules in the amendment are the load-bearing
requirement every later workflow has been held to.

---


## Amendment 2026-11-03 — the component-localization hard requirement

The fork-conflict-resolver (the async conflict-resolution service this ADR
introduced as a chart-owned Deployment) is **a component of the
fork-maintenance workflow**, not a standalone deployment. Tonight it moved:
its workload shape (Deployment + Service + the litellm-provider extension
ConfigMap) is delivered by **Harmostes/templates** (`templates/fork-maintenance`)
(`resolver.yaml` + resolver-scoped generated ConfigMaps whose hashed names
roll the pod on any engine/skill/extension edit); the kernel chart no longer
renders it.

**THE HARD REQUIREMENT** (applies to every workflow, current and future):

> 1. **Logic and workload shape live in the workflow's template directory.** Any
>    code, script, agent, or Kubernetes workload belonging to a workflow is
>    delivered by that workflow's directory in the templates monorepo
>    (`Harmostes/templates`, `templates/<name>` — #1073). The kernel
>    chart renders ONLY the workflow-core unifier (controller, worker pool,
>    UI, generic shared machinery) — never a workflow-specific component.
> 2. **Configurations live in the config tier** (k8s-config), as patches on
>    the repo-delivered resources (the pr-review patch pattern). Decisions
>    are enforced by render-conformance, never by template-repo defaults.
> 3. **The kernel repository is the workflow core unifier**: the CRDs, the
>    controller, the graph executor, the built-in plugin resolver — shared
>    machinery only.

**Consequences.** A workflow's whole story — pipeline, engine, components —
is readable and editable in ONE repo; the kernel chart cannot grow
workflow-specific special cases; ownership is unambiguous (Flux's
kustomization owns repo-delivered workloads; Helm must release ownership
BEFORE a repo-delivered copy with the same name applies — the handover
order used here: values flip → template delivery → decision patches).
The resolver's model stays a deliberate config-tier decision (currently
`glm-4.7` — git surgery over untrusted upstream; the deepseek switch did
NOT change it).
