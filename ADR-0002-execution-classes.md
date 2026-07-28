# ADR-0002 — Execution classes

Status: accepted

## Context

Once Harmostes is a graph of nodes (ADR-0001), we must decide how each node is
actually executed against Kubernetes. Workflow engines tend to split into either
"every step is a pod" (Argo/Flyte) or "orchestrator code runs against APIs"
(Temporal activities).

## Decision

Nodes have an explicit **Execution Class**. Harmostes recognizes three:

1. **Workload Node** — runs as Kubernetes compute (Job/Pod). For code, tools,
   agents, builds, scripts, and imperative remote execution.
2. **Kubernetes API Node** — executed directly by the kernel against the
   Kubernetes API, limited to **Declarative Cluster Intent** (apply/patch/delete,
   owner refs, labels, scale via spec mutation, wait on conditions, read status).
   It may **not** exec into pods, stream logs as a control primitive, or perform
   imperative remote command execution.
3. **Pure Orchestration Node** — no external execution; only routing, policy,
   and state transitions (branch, join, retry policy, gate routing, approval
   state, event projection).

Imperative remote execution against running workloads belongs to a **Workload
Node**, never to a **Kubernetes API Node**.

## Considered options

- **Everything is a Job/Pod (rejected, Argo-style):** simple, but it pushes
  orchestration logic into shell containers. "Annotate this Flux Kustomization"
  or "wait until this Deployment is Ready" are the wrong abstraction as pods.
- **Kubernetes API Nodes may do anything deterministic, including imperative pod
  access (rejected):** turns the controller into a privileged remote shell,
  breaks RBAC/multi-tenancy, and blurs the line between manipulating objects and
  running code.

## Consequences

- Kubernetes is used as a first-class control plane, not just a place to run pods.
- RBAC and tenancy can be expressed per execution class: cluster-mutating nodes
  are declarative and auditable; code-bearing nodes are isolated workloads.
- The "deterministic kernel may do K8s API operations, may not do interpretive
  work" rule from ADR-0001 stays clean.
