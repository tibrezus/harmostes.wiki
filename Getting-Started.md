# Getting Started

This guide walks through installing Harmostes on a Kubernetes cluster and
creating your first workflow.

---

## Prerequisites

| Requirement | Detail |
|---|---|
| **Kubernetes cluster** | ≥1.28 (tested on Talos Linux 1.10 / k8s 1.36) |
| **Dapr** | installed cluster-wide (`dapr-system` namespace). Workers use daprd sidecars for pub/sub + state. |
| **Valkey** (or Redis) | a running instance the Dapr components can point at. Harmostes uses isolated DBs (configurable). |
| **Helm** | ≥3.12 for local installs (production uses Flux GitOps) |
| **An LLM endpoint** | a LiteLLM proxy (or any OpenAI-compatible endpoint) reachable from worker pods. The agent uses it via `pi --mode rpc`. |
| **pi** | the [pi.dev](https://pi.dev) agent runtime, bundled into the worker image. |

---

## 1. Install the Helm chart

The chart installs the controller, the worker image reference, the UI, Dapr
components, and the CRDs — all in one namespace.

```bash
helm install harmostes ./chart \
  --namespace harmostes \
  --create-namespace \
  --set image.controller=ghcr.io/tibrezus/harmostes-controller:latest \
  --set image.worker=ghcr.io/tibrezus/harmostes-worker:latest \
  --set dapr.valkeyHost=valkey.llm-wiki.svc.cluster.local:6379 \
  --set dapr.valkeyDB=\"3\"
```

For production GitOps deployment via Flux, see [Deployment](./Deployment).

### Verify

```bash
kubectl get pods -n harmostes
# NAME                                    READY   STATUS    RESTARTS   AGE
# harmostes-controller-xxx-yyy            1/1     Running   0          1m
# harmostes-ui-xxx-yyy                    1/1     Running   0          1m
```

The worker doesn't run continuously — the controller launches it as an ephemeral
Job per workflow run.

---

## 2. Create a Dapr secret store (for git tokens)

The worker needs git credentials to clone source repos and push results. Create
a Kubernetes Secret and a Dapr secret store component:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: harmostes-git-token
  namespace: harmostes
type: Opaque
stringData:
  GITHUB_TOKEN: ghp_your_personal_access_token
```

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: harmostes-secret-store
  namespace: harmostes
spec:
  type: secretstores.kubernetes
  version: v1
  metadata:
    - name: namespace
      value: harmostes
```

---

## 3. Create task templates (ConfigMap)

The agent reads its task prompt from a ConfigMap. Create one with the task text:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: harmostes-tasks
  namespace: harmostes
data:
  arch-sync.txt: |
    You are working in a wiki repository. Read AGENTS.md for the page format,
    then update the architecture documentation to match the code using the
    skill at /skills/wiki/SKILL.md (the 'arch-sync' command).
```

---

## 4. Create your first Workflow

```yaml
apiVersion: harmostes.dev/v1alpha1
kind: Workflow
metadata:
  name: my-project-docs
  namespace: harmostes
  labels:
    harmostes.dev/owner: your-username    # for UI multi-tenancy
spec:
  source:
    kind: git
    repo: https://github.com/your-org/your-project.git
    branch: main
    language: go
  workspaceRepo:
    url: https://github.com/your-org/your-wiki.git
    branch: main
    tokenRef:
      name: harmostes-git-token
      key: GITHUB_TOKEN
  prepare:
    plugin:
      name: rig-emit          # generates a code-graph RIG from the source
    detect: changed           # only run the agent if the RIG changed
  agent:
    model: litellm/zai/glm-4.7
    skill: /skills/wiki/SKILL.md
    tools: [read, bash, edit, grep]
    taskTemplate:
      name: arch-sync
      configMap: harmostes-tasks
      key: arch-sync.txt
    gate:
      plugin:
        name: wiki-lint       # validates the wiki (markdownlint, RIG compliance, …)
    maxFixes: 3
    timeout: 1800
  deploy:
    plugin:
      name: git-push          # rebase + push the agent's commit
```

Apply it:

```bash
kubectl apply -f my-project-docs.yaml
```

---

## 5. Verify it runs

The controller reconciles every 5 minutes by default. You can trigger an
immediate run via the UI, or watch for the Job:

```bash
# Check the workflow status
kubectl get workflows.harmostes.dev my-project-docs -n harmostes

# Watch for the worker Job
kubectl get jobs -n harmostes -l harmostes.dev/workflow=my-project-docs --watch

# Once a Job appears, follow its logs
J=$(kubectl get jobs -n harmostes -l harmostes.dev/workflow=my-project-docs \
    --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1].metadata.name}')
kubectl logs job/$J -n harmostes -c worker -f
```

You should see:

```
workflow harmostes/my-project-docs phase=run source="abc123" workdir=/workspace
workspace repo fetched → /workspace/repo
node prepare: type=plugin executing
node prepare: status=green duration=1200ms
node agent: type=agent executing
agent: agent_end
agent: agent_end
agent: agent_end
node agent: status=green duration=450000ms
node deploy: type=plugin executing
node deploy: status=green duration=3000ms
complete: green
```

---

## 6. Check the Attempt history

Each run creates or continues an **Implementation Attempt**:

```bash
kubectl get attempts.harmostes.dev -n harmostes
```

The Attempt tracks the objective (documentation sync), the targeted state
(source revision), and the phase (`reconciling` → `validated` | `failed`).

---

## Common issues

### Worker fails: `Authentication failed for '<repo-url>'`

The git token in your Secret is stale or lacks permissions. Update the Secret
and the next run will pick it up.

### Worker fails: `HARMOSTES_SOURCE_URL required`

This happens in graph-native mode when the workflow context isn't injected.
Make sure you're running ≥ v0.23.0-33 (which fixed workflow context injection
into graph-native plugin nodes).

### Agent fails: `agent failed after N attempt(s)`

The agent couldn't satisfy the gate in `maxFixes` retries. This is usually a
model-capability or task-difficulty issue, not an infrastructure bug. Try a
stronger model, increase `maxFixes`, or simplify the task prompt.

### No Jobs are created

Check:
1. The workflow is not disabled (`spec.disabled: false`).
2. The controller is running and reconciling (check its logs).
3. `pollInterval` hasn't elapsed since the last run (default 5m).
4. No active Job is blocking scheduling.

---

## See also

- [Workflow CRD Reference](./Workflow-CRD-Reference) — every spec field
- [Plugins](./Plugins) — how plugins work, how to write your own
- [Deployment](./Deployment) — production GitOps deployment
- [Web UI & Multi-Tenancy](./Web-UI) — the web interface
