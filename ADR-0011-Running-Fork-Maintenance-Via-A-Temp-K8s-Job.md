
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
