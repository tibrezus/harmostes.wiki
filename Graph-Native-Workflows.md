# Graph-Native Workflows

> **Reference** — the graph model — nodes, edges, conditions.

The declarative `prepare → agent → deploy` form (see
[Workflow CRD Reference](./Workflow-CRD-Reference)) is a shorthand for the most
common graph shape. When you need custom topology — branches, parallel paths,
conditional fan-out, deployment nodes — use the **graph-native form** by setting
`spec.graph`.

Both forms produce the same runtime: the declarative form compiles to a graph
internally. The graph-native form just lets you express arbitrary topology.

---

## When to use graph-native mode

| Use the declarative form when... | Use the graph-native form when... |
|---|---|
| Your workflow is the standard `prepare → agent → deploy` shape | You need branches, parallel paths, or conditional routing |
| You want a concise, readable YAML | You need deployment nodes (KubeVela, Flux) |
| All production workflows use this | You need Dapr state/pub/sub nodes inside the graph |
| | You want fine-grained control over edge conditions |

---

## The graph model

A graph is a set of **nodes** and **edges**:

```yaml
spec:
  graph:
    nodes:
      - id: prepare
        type: plugin
        config:
          name: rig-emit
      - id: agent
        type: agent
        config:
          model: litellm/zai/glm-4.7
          skill: /skills/wiki/SKILL.md
          task: "Update the architecture docs to match the code."
          tools: [read, bash, edit, grep]
          gate:
            plugin: { name: wiki-lint }
          maxFixes: 3
      - id: deploy
        type: plugin
        config:
          name: git-push
    edges:
      - from: prepare
        to: agent
        # when: omitted → default "green" (only traverse if prepare succeeded)
      - from: agent
        to: deploy
        # when: omitted → default "green" (only traverse if agent succeeded)
```

---

## Edge conditions

The `when` field on an edge controls traversal:

| `when` value | Traverse when... |
|---|---|
| *(omitted)* | **default: `green`** — the source node succeeded |
| `green` | The source node succeeded (status = green) |
| `failed` | The source node failed (status = failed) |
| `changed` | A branch node output `changed=true` |
| `always` | Always traverse, regardless of the source node's outcome |

> **Important:** The default (omitted `when`) means `green`, not `always`. If
> a node fails, downstream nodes with default edges will **not** execute. Use
> `when: always` explicitly only when you want unconditional traversal (e.g., a
> cleanup node that runs whether the previous node succeeded or failed).

This default was chosen because the most common intent is "only proceed on
success." The previous behavior (default = `always`) caused deploy nodes to run
even after agent failures.

---

## Node data flow

Nodes can access upstream node outputs via template expressions in their config.
The graph executor resolves `{{ nodes.<id>.outputs.<name> }}` expressions before
passing config to the node executor.

```yaml
nodes:
  - id: build
    type: plugin
    config:
      name: build-project
    outputs: [artifact-path]
  - id: deploy
    type: plugin
    config:
      name: deploy-artifact
      args: ["{{ nodes.build.outputs.artifact-path }}"]
```

The `inputs` available to each node include all outputs from upstream nodes
that have already executed (resolved by BFS traversal).

---

## Workflow context injection

Every node's environment (NodeEnv) is populated with the workflow context:

| Field | Source |
|---|---|
| `Workflow` | The Workflow CR name |
| `Namespace` | The namespace |
| `Workdir` | The shared working directory |
| `Source` | The resolved source ref/revision |
| `SourceURL` | The upstream source repo URL (`wf.spec.source.repo`) |
| `SourceBranch` | The upstream source branch (`wf.spec.source.branch`) |
| `Inputs` | Upstream node outputs (nodeID → outputs map) |

The worker injects these via the `WithWorkflowContext` option so that plugin
nodes receive `HARMOSTES_SOURCE_URL`, `HARMOSTES_WORKDIR`, and related env vars —
the same env vars the declarative worker path injects automatically.

---

## Branching example

A workflow that runs different deploy strategies based on a condition:

```yaml
spec:
  graph:
    nodes:
      - id: prepare
        type: plugin
        config: { name: rig-emit }
      - id: check-changed
        type: branch
        config:
          condition: "{{ eq (index .inputs \"prepare\").outputs.changed \"true\" }}"
      - id: agent
        type: agent
        config:
          model: litellm/zai/glm-4.7
          skill: /skills/wiki/SKILL.md
          task: "Update docs"
          gate: { plugin: { name: wiki-lint } }
      - id: deploy-full
        type: plugin
        config: { name: git-push }
      - id: deploy-skip
        type: plugin
        config: { name: noop }
    edges:
      - { from: prepare, to: check-changed }
      - { from: check-changed, to: agent, when: changed }
      - { from: check-changed, to: deploy-skip }
      - { from: agent, to: deploy-full }
```

---

## Deployment nodes example

Graph-native mode supports Kubernetes API nodes that act directly on the cluster
(no pod needed). This is useful for deployment workflows:

```yaml
spec:
  graph:
    nodes:
      - id: build
        type: plugin
        config: { name: build-image }
      - id: deploy-vela
        type: vela-app
        config:
          action: apply
          name: my-app
          namespace: production
          application:
            components:
              - name: api
                type: webservice
                properties:
                  image: "{{ nodes.build.outputs.image }}"
      - id: reconcile-flux
        type: flux-reconcile
        config:
          resource: helmrelease/my-app
          namespace: production
          wait: true
          timeout: 600s
    edges:
      - { from: build, to: deploy-vela }
      - { from: deploy-vela, to: reconcile-flux }
```

---

## Status patching

> **Known limitation:** Graph-native workflows currently do not patch
> `status.gateStatus`, `status.lastProcessedRevision`, or other Workflow status
> fields. Declarative workflows (the default) patch status via
> `worker.Run()`. Graph-native workflows execute correctly but the controller
> won't see the result in the Workflow status. This is tracked for a future
> improvement.

---

## See also

- [Node Type Reference](./Node-Type-Reference) — all node types with config schemas
- [Workflow CRD Reference](./Workflow-CRD-Reference) — the declarative form
- [ADR-0001](./ADR-0001-graph-native-orchestration-kernel) — the kernel decision
- [Architecture](./Architecture) — components and execution model
