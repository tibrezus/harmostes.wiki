# Architecture — harmostes

> Auto-generated from source code analysis. Regenerated on every push to `main`.
> The machine-facing graph is `rig.db` (query it — don't read it).

## Repository Structure

```mermaid
graph TB
  subgraph Harmostes["`harmostes`"]
    Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi@{ shape: rectangle, label: "github.com/Harmostes/harmostes/cmd/harmostes-ui" }
    Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker@{ shape: rectangle, label: "github.com/Harmostes/harmostes/cmd/harmostes-worker" }
    Harmostes.GithubComHarmostesHarmostesInternalK8sK8sconform@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/k8s/k8sconform" }
    Harmostes.GithubComHarmostesHarmostesCmdHarmostes@{ shape: rectangle, label: "github.com/Harmostes/harmostes/cmd/harmostes" }
    Harmostes.GithubComHarmostesHarmostesCmdHarmostesAgent@{ shape: rectangle, label: "github.com/Harmostes/harmostes/cmd/harmostes-agent" }
    Harmostes.GithubComHarmostesHarmostesCmdHarmostesController@{ shape: rectangle, label: "github.com/Harmostes/harmostes/cmd/harmostes-controller" }
    Harmostes.GithubComHarmostesHarmostesInternalPiargsGen@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/piargs/gen" }
    Harmostes.GithubComHarmostesHarmostes@{ shape: rectangle, label: "github.com/Harmostes/harmostes" }
    Harmostes.GithubComHarmostesHarmostesInternalUiFixture@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/ui/fixture" }
    Harmostes.GithubComHarmostesHarmostesInternalAgentlineage@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/agentlineage" }
    Harmostes.GithubComHarmostesHarmostesInternalOps@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/ops" }
    Harmostes.GithubComHarmostesHarmostesInternalController@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/controller" }
    Harmostes.GithubComHarmostesHarmostesInternalWebhook@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/webhook" }
    Harmostes.GithubComHarmostesHarmostesInternalPiargs@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/piargs" }
    Harmostes.GithubComHarmostesHarmostesInternalCrdwalk@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/crdwalk" }
    Harmostes.GithubComHarmostesHarmostesInternalUi@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/ui" }
    Harmostes.GithubComHarmostesHarmostesInternalGraph@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/graph" }
    Harmostes.GithubComHarmostesHarmostesVersion@{ shape: rectangle, label: "github.com/Harmostes/harmostes/version" }
    Harmostes.GithubComHarmostesHarmostesInternalCapability@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/capability" }
    Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/knowledge/store" }
    Harmostes.GithubComHarmostesHarmostesInternalWorker@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/worker" }
    Harmostes.GithubComHarmostesHarmostesInternalKnowledgeConflicts@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/knowledge/conflicts" }
    Harmostes.GithubComHarmostesHarmostesInternalAgent@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/agent" }
    Harmostes.GithubComHarmostesHarmostesInternalGate@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/gate" }
    Harmostes.GithubComHarmostesHarmostesInternalMaterialize@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/materialize" }
    Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/knowledge/model" }
    Harmostes.GithubComHarmostesHarmostesInternalPijsonl@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/pijsonl" }
    Harmostes.GithubComHarmostesHarmostesInternalAttempt@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/attempt" }
    Harmostes.GithubComHarmostesHarmostesInternalK8s@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/k8s" }
    Harmostes.GithubComHarmostesHarmostesInternalReview@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/review" }
    Harmostes.GithubComHarmostesHarmostesInternalTimeline@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/timeline" }
    Harmostes.GithubComHarmostesHarmostesInternalClaim@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/claim" }
    Harmostes.GithubComHarmostesHarmostesInternalSessionstore@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/sessionstore" }
    Harmostes.GithubComHarmostesHarmostesInternalDapr@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/dapr" }
    Harmostes.GithubComHarmostesHarmostesApiV1alpha1@{ shape: rectangle, label: "github.com/Harmostes/harmostes/api/v1alpha1" }
    Harmostes.GithubComHarmostesHarmostesInternalObservability@{ shape: rectangle, label: "github.com/Harmostes/harmostes/internal/observability" }
    Harmostes.GithubComHarmostesHarmostesTestIntegration@{ shape: rectangle, label: "github.com/Harmostes/harmostes/test/integration" }
    Harmostes.GithubComHarmostesHarmostesToolsConformance@{ shape: rectangle, label: "github.com/Harmostes/harmostes/tools/conformance" }
  end
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostes
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalAttempt -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalCapability -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalClaim -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalK8s -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalK8sK8sconform -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalOps -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalReview -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalWebhook -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesApiV1alpha1
  Harmostes.GithubComHarmostesHarmostesCmdHarmostes -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalOps
  Harmostes.GithubComHarmostesHarmostesCmdHarmostes -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgent
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalPiargs
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalController
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalWebhook
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalUi
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalUiFixture
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgent
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgentlineage
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAttempt
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalGate
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalGraph
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalPiargs
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalSessionstore
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalWorker
  Harmostes.GithubComHarmostesHarmostesCmdHarmostesWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesInternalAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalAgent -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalPijsonl
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgent
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgent
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAgent
  Harmostes.GithubComHarmostesHarmostesInternalAgentlineage -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalAgentlineage -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalSessionstore
  Harmostes.GithubComHarmostesHarmostesInternalAttempt -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalClaim
  Harmostes.GithubComHarmostesHarmostesInternalController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAttempt
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAttempt
  Harmostes.GithubComHarmostesHarmostesInternalK8sK8sconform -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAttempt
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalAttempt
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalCapability
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalClaim
  Harmostes.GithubComHarmostesHarmostesInternalController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalController -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalCrdwalk
  Harmostes.GithubComHarmostesHarmostesInternalDapr -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalTimeline -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalDapr
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalReview
  Harmostes.GithubComHarmostesHarmostesInternalGate -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalGate
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesInternalGraph -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalWorker
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalGraph
  Harmostes.GithubComHarmostesHarmostesInternalK8s -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalSessionstore
  Harmostes.GithubComHarmostesHarmostesInternalK8sK8sconform -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalOps -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalK8s
  Harmostes.GithubComHarmostesHarmostesInternalKnowledgeConflicts -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel
  Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeConflicts
  Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeModel
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalKnowledgeStore
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalMaterialize
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalObservability
  Harmostes.GithubComHarmostesHarmostesInternalPiargsGen -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalPiargs
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalReview
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalReview
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalSessionstore
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesInternalWorker -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalTimeline
  Harmostes.GithubComHarmostesHarmostesInternalUi -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesVersion
  Harmostes.GithubComHarmostesHarmostesInternalUiFixture -. "`imports`" .-> Harmostes.GithubComHarmostesHarmostesInternalUi
```

## Source Files

Every source file in the repository, grouped by build target:

```mermaid
graph TB
  subgraph comp_github_com_Harmostes_harmostes["`github.com/Harmostes/harmostes (package_library)`"]
    comp_github_com_Harmostes_harmostes_chartfs_go["`chartfs.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_api_v1alpha1["`github.com/Harmostes/harmostes/api/v1alpha1 (package_library)`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_actions_go["`actions.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_agentprofile_types_go["`agentprofile_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_attempt_types_go["`attempt_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_binding_types_go["`binding_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_connectionprofile_types_go["`connectionprofile_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_extensions_go["`extensions.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_gates_go["`gates.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_graph_types_go["`graph_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_labels_go["`labels.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_result_types_go["`result_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_reviewready_go["`reviewready.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_template_go["`template.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_workflow_config_go["`workflow_config.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_workflow_types_go["`workflow_types.go`"]
    comp_github_com_Harmostes_harmostes_api_v1alpha1_workflowtemplate_types_go["`workflowtemplate_types.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_cmd_harmostes["`github.com/Harmostes/harmostes/cmd/harmostes (executable)`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_globals_go["`globals.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_main_go["`main.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_mcp_go["`mcp.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_output_go["`output.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_parse_go["`parse.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_render_go["`render.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_resource_go["`resource.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_verbs_go["`verbs.go`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_version_go["`version.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_cmd_harmostes_agent["`github.com/Harmostes/harmostes/cmd/harmostes-agent (executable)`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_agent_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_cmd_harmostes_controller["`github.com/Harmostes/harmostes/cmd/harmostes-controller (executable)`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_controller_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_cmd_harmostes_ui["`github.com/Harmostes/harmostes/cmd/harmostes-ui (executable)`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_ui_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_cmd_harmostes_worker["`github.com/Harmostes/harmostes/cmd/harmostes-worker (executable)`"]
    comp_github_com_Harmostes_harmostes_cmd_harmostes_worker_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_agent["`github.com/Harmostes/harmostes/internal/agent (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_agent_agent_go["`agent.go`"]
    comp_github_com_Harmostes_harmostes_internal_agent_rpc_go["`rpc.go`"]
    comp_github_com_Harmostes_harmostes_internal_agent_session_go["`session.go`"]
    comp_github_com_Harmostes_harmostes_internal_agent_telemetry_go["`telemetry.go`"]
    comp_github_com_Harmostes_harmostes_internal_agent_usage_go["`usage.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_agentlineage["`github.com/Harmostes/harmostes/internal/agentlineage (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_agentlineage_actor_go["`actor.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_attempt["`github.com/Harmostes/harmostes/internal/attempt (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_attempt_attempt_go["`attempt.go`"]
    comp_github_com_Harmostes_harmostes_internal_attempt_claim_go["`claim.go`"]
    comp_github_com_Harmostes_harmostes_internal_attempt_lifecycle_go["`lifecycle.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_capability["`github.com/Harmostes/harmostes/internal/capability (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_capability_policy_go["`policy.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_claim["`github.com/Harmostes/harmostes/internal/claim (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_claim_trust_go["`trust.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_controller["`github.com/Harmostes/harmostes/internal/controller (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_controller_attempt_trigger_go["`attempt_trigger.go`"]
    comp_github_com_Harmostes_harmostes_internal_controller_janitor_go["`janitor.go`"]
    comp_github_com_Harmostes_harmostes_internal_controller_telemetry_go["`telemetry.go`"]
    comp_github_com_Harmostes_harmostes_internal_controller_template_history_go["`template_history.go`"]
    comp_github_com_Harmostes_harmostes_internal_controller_trigger_go["`trigger.go`"]
    comp_github_com_Harmostes_harmostes_internal_controller_workflow_controller_go["`workflow_controller.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_crdwalk["`github.com/Harmostes/harmostes/internal/crdwalk (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_crdwalk_crdwalk_go["`crdwalk.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_dapr["`github.com/Harmostes/harmostes/internal/dapr (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_dapr_client_go["`client.go`"]
    comp_github_com_Harmostes_harmostes_internal_dapr_sidecar_go["`sidecar.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_gate["`github.com/Harmostes/harmostes/internal/gate (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_gate_sweep_go["`sweep.go`"]
    comp_github_com_Harmostes_harmostes_internal_gate_telemetry_go["`telemetry.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_graph["`github.com/Harmostes/harmostes/internal/graph (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_graph_agent_executor_go["`agent_executor.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_branch_executor_go["`branch_executor.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_compile_go["`compile.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_config_go["`config.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_dapr_executors_go["`dapr_executors.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_deploy_executors_go["`deploy_executors.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_executor_go["`executor.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_gate_executor_go["`gate_executor.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_knowledge_executors_go["`knowledge_executors.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_node_go["`node.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_plugin_executor_go["`plugin_executor.go`"]
    comp_github_com_Harmostes_harmostes_internal_graph_template_go["`template.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_k8s["`github.com/Harmostes/harmostes/internal/k8s (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_k8s_job_go["`job.go`"]
    comp_github_com_Harmostes_harmostes_internal_k8s_k8s_go["`k8s.go`"]
    comp_github_com_Harmostes_harmostes_internal_k8s_podobs_go["`podobs.go`"]
    comp_github_com_Harmostes_harmostes_internal_k8s_selfpod_go["`selfpod.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_k8s_k8sconform["`github.com/Harmostes/harmostes/internal/k8s/k8sconform (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_k8s_k8sconform_conformance_go["`conformance.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_knowledge_conflicts["`github.com/Harmostes/harmostes/internal/knowledge/conflicts (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_knowledge_conflicts_policy_go["`policy.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_knowledge_model["`github.com/Harmostes/harmostes/internal/knowledge/model (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_knowledge_model_model_go["`model.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_knowledge_store["`github.com/Harmostes/harmostes/internal/knowledge/store (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_knowledge_store_schema_go["`schema.go`"]
    comp_github_com_Harmostes_harmostes_internal_knowledge_store_store_go["`store.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_materialize["`github.com/Harmostes/harmostes/internal/materialize (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_materialize_materialize_go["`materialize.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_observability["`github.com/Harmostes/harmostes/internal/observability (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_observability_logging_go["`logging.go`"]
    comp_github_com_Harmostes_harmostes_internal_observability_observability_go["`observability.go`"]
    comp_github_com_Harmostes_harmostes_internal_observability_propagation_go["`propagation.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_ops["`github.com/Harmostes/harmostes/internal/ops (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_ops_ops_go["`ops.go`"]
    comp_github_com_Harmostes_harmostes_internal_ops_registry_go["`registry.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_piargs["`github.com/Harmostes/harmostes/internal/piargs (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_piargs_piargs_go["`piargs.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_piargs_gen["`github.com/Harmostes/harmostes/internal/piargs/gen (executable)`"]
    comp_github_com_Harmostes_harmostes_internal_piargs_gen_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_pijsonl["`github.com/Harmostes/harmostes/internal/pijsonl (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_pijsonl_types_go["`types.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_review["`github.com/Harmostes/harmostes/internal/review (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_review_review_go["`review.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_sessionstore["`github.com/Harmostes/harmostes/internal/sessionstore (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_sessionstore_carry_go["`carry.go`"]
    comp_github_com_Harmostes_harmostes_internal_sessionstore_mountpoint_unix_go["`mountpoint_unix.go`"]
    comp_github_com_Harmostes_harmostes_internal_sessionstore_sessionstore_go["`sessionstore.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_timeline["`github.com/Harmostes/harmostes/internal/timeline (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_timeline_timeline_go["`timeline.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_ui["`github.com/Harmostes/harmostes/internal/ui (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_ui_api_helpers_go["`api_helpers.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_attempts_go["`attempts.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_auth_go["`auth.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_dapr_go["`dapr.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_event_timeline_go["`event_timeline.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_events_go["`events.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_graph_cards_go["`graph_cards.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_handlers_go["`handlers.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_inspect_go["`inspect.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_knowledge_go["`knowledge.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_lifecycle_go["`lifecycle.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_logs_go["`logs.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_metrics_go["`metrics.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_naming_go["`naming.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_pipeline_view_go["`pipeline_view.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_platforms_go["`platforms.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_progress_go["`progress.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_run_graph_go["`run_graph.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_runs_go["`runs.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_schema_go["`schema.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_server_go["`server.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_source_bridge_go["`source_bridge.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_source_files_go["`source_files.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_spec_patches_go["`spec_patches.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_sse_go["`sse.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_templates_ui_go["`templates_ui.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_topology_go["`topology.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_wall_go["`wall.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_workflow_graph_go["`workflow_graph.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_workflows_go["`workflows.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_yamldiff_go["`yamldiff.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_ui_fixture["`github.com/Harmostes/harmostes/internal/ui/fixture (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_ui_fixture_fixture_go["`fixture.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_fixture_knowledge_go["`knowledge.go`"]
    comp_github_com_Harmostes_harmostes_internal_ui_fixture_timeline_go["`timeline.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_webhook["`github.com/Harmostes/harmostes/internal/webhook (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_webhook_landing_go["`landing.go`"]
    comp_github_com_Harmostes_harmostes_internal_webhook_webhook_go["`webhook.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_internal_worker["`github.com/Harmostes/harmostes/internal/worker (package_library)`"]
    comp_github_com_Harmostes_harmostes_internal_worker_agentprofile_go["`agentprofile.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_consumer_go["`consumer.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_dispatch_go["`dispatch.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_extensions_go["`extensions.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_initruntime_go["`initruntime.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_pi_usage_go["`pi_usage.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_pipeline_go["`pipeline.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_plugin_go["`plugin.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_procgroup_unix_go["`procgroup_unix.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_research_go["`research.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_sessions_janitor_go["`sessions_janitor.go`"]
    comp_github_com_Harmostes_harmostes_internal_worker_toolchain_go["`toolchain.go`"]
  end
  comp_github_com_Harmostes_harmostes_test_integration["`github.com/Harmostes/harmostes/test/integration (package_library)`"]
  subgraph comp_github_com_Harmostes_harmostes_tools_conformance["`github.com/Harmostes/harmostes/tools/conformance (executable)`"]
    comp_github_com_Harmostes_harmostes_tools_conformance_main_go["`main.go`"]
  end
  subgraph comp_github_com_Harmostes_harmostes_version["`github.com/Harmostes/harmostes/version (package_library)`"]
    comp_github_com_Harmostes_harmostes_version_version_go["`version.go`"]
  end
  comp_github_com_Harmostes_harmostes_internal_attempt -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_claim
  comp_github_com_Harmostes_harmostes_internal_attempt -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_capability -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_claim -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_attempt
  comp_github_com_Harmostes_harmostes_internal_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_internal_dapr -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_attempt
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_review
  comp_github_com_Harmostes_harmostes_internal_gate -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_capability
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_claim
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_model
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_store
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_worker
  comp_github_com_Harmostes_harmostes_internal_graph -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agent
  comp_github_com_Harmostes_harmostes_internal_k8s -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_k8s -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_sessionstore
  comp_github_com_Harmostes_harmostes_internal_k8s_k8sconform -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_attempt
  comp_github_com_Harmostes_harmostes_internal_k8s_k8sconform -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_k8s_k8sconform -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_knowledge_conflicts -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_model
  comp_github_com_Harmostes_harmostes_internal_knowledge_store -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_conflicts
  comp_github_com_Harmostes_harmostes_internal_knowledge_store -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_model
  comp_github_com_Harmostes_harmostes_internal_ops -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_ops -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_piargs_gen -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_piargs
  comp_github_com_Harmostes_harmostes_internal_review -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_cmd_harmostes -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_ops
  comp_github_com_Harmostes_harmostes_cmd_harmostes -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_internal_timeline -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_graph
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_model
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_store
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_review
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_internal_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agent
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_crdwalk
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_model
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_knowledge_store
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_internal_ui_fixture -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_ui
  comp_github_com_Harmostes_harmostes_internal_webhook -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_attempt
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_gate
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_materialize
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_review
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_sessionstore
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_internal_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agent
  comp_github_com_Harmostes_harmostes_cmd_harmostes_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_cmd_harmostes_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_piargs
  comp_github_com_Harmostes_harmostes_cmd_harmostes_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_cmd_harmostes_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agent
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_controller
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_webhook
  comp_github_com_Harmostes_harmostes_cmd_harmostes_controller -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_ui
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_ui_fixture
  comp_github_com_Harmostes_harmostes_cmd_harmostes_ui -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_attempt
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_gate
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_graph
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_k8s
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_api_v1alpha1
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_piargs
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_sessionstore
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_timeline
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_worker
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_version
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agent
  comp_github_com_Harmostes_harmostes_cmd_harmostes_worker -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_agentlineage
  comp_github_com_Harmostes_harmostes_internal_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_observability
  comp_github_com_Harmostes_harmostes_internal_agent -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_pijsonl
  comp_github_com_Harmostes_harmostes_internal_agentlineage -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_dapr
  comp_github_com_Harmostes_harmostes_internal_agentlineage -. "`depends on`" .-> comp_github_com_Harmostes_harmostes_internal_sessionstore
```

## Component Views

### harmostes

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostes["`github.com/Harmostes/harmostes`"]
    HarmostesGithubComHarmostesHarmostes.Chartfs@{ shape: rectangle, label: "chartfs.go" }
  end
```

### v1alpha1

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesApiV1alpha1["`github.com/Harmostes/harmostes/api/v1alpha1`"]
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Actions@{ shape: rectangle, label: "actions.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.AgentprofileTypes@{ shape: rectangle, label: "agentprofile_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.AttemptTypes@{ shape: rectangle, label: "attempt_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.BindingTypes@{ shape: rectangle, label: "binding_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.ConnectionprofileTypes@{ shape: rectangle, label: "connectionprofile_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Extensions@{ shape: rectangle, label: "extensions.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Gates@{ shape: rectangle, label: "gates.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.GraphTypes@{ shape: rectangle, label: "graph_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Labels@{ shape: rectangle, label: "labels.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.ResultTypes@{ shape: rectangle, label: "result_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Reviewready@{ shape: rectangle, label: "reviewready.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.Template@{ shape: rectangle, label: "template.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.WorkflowConfig@{ shape: rectangle, label: "workflow_config.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.WorkflowTypes@{ shape: rectangle, label: "workflow_types.go" }
    HarmostesGithubComHarmostesHarmostesApiV1alpha1.WorkflowtemplateTypes@{ shape: rectangle, label: "workflowtemplate_types.go" }
  end
```

### harmostes

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesCmdHarmostes["`github.com/Harmostes/harmostes/cmd/harmostes`"]
    HarmostesGithubComHarmostesHarmostesCmdHarmostes.Main@{ shape: rectangle, label: "main.go" }
  end
```

### harmostes-agent

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesCmdHarmostesAgent["`github.com/Harmostes/harmostes/cmd/harmostes-agent`"]
    HarmostesGithubComHarmostesHarmostesCmdHarmostesAgent.Main2@{ shape: rectangle, label: "main.go" }
  end
```

### harmostes-controller

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesCmdHarmostesController["`github.com/Harmostes/harmostes/cmd/harmostes-controller`"]
    HarmostesGithubComHarmostesHarmostesCmdHarmostesController.Main3@{ shape: rectangle, label: "main.go" }
  end
```

### harmostes-ui

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesCmdHarmostesUi["`github.com/Harmostes/harmostes/cmd/harmostes-ui`"]
    HarmostesGithubComHarmostesHarmostesCmdHarmostesUi.Main4@{ shape: rectangle, label: "main.go" }
  end
```

### harmostes-worker

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesCmdHarmostesWorker["`github.com/Harmostes/harmostes/cmd/harmostes-worker`"]
    HarmostesGithubComHarmostesHarmostesCmdHarmostesWorker.Main5@{ shape: rectangle, label: "main.go" }
  end
```

### agent

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalAgent["`github.com/Harmostes/harmostes/internal/agent`"]
    HarmostesGithubComHarmostesHarmostesInternalAgent.Agent@{ shape: rectangle, label: "agent.go" }
    HarmostesGithubComHarmostesHarmostesInternalAgent.Rpc@{ shape: rectangle, label: "rpc.go" }
    HarmostesGithubComHarmostesHarmostesInternalAgent.Session@{ shape: rectangle, label: "session.go" }
    HarmostesGithubComHarmostesHarmostesInternalAgent.Telemetry@{ shape: rectangle, label: "telemetry.go" }
    HarmostesGithubComHarmostesHarmostesInternalAgent.Usage@{ shape: rectangle, label: "usage.go" }
  end
```

### agentlineage

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalAgentlineage["`github.com/Harmostes/harmostes/internal/agentlineage`"]
    HarmostesGithubComHarmostesHarmostesInternalAgentlineage.Actor@{ shape: rectangle, label: "actor.go" }
  end
```

### attempt

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalAttempt["`github.com/Harmostes/harmostes/internal/attempt`"]
    HarmostesGithubComHarmostesHarmostesInternalAttempt.Attempt@{ shape: rectangle, label: "attempt.go" }
    HarmostesGithubComHarmostesHarmostesInternalAttempt.Claim@{ shape: rectangle, label: "claim.go" }
    HarmostesGithubComHarmostesHarmostesInternalAttempt.Lifecycle@{ shape: rectangle, label: "lifecycle.go" }
  end
```

### capability

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalCapability["`github.com/Harmostes/harmostes/internal/capability`"]
    HarmostesGithubComHarmostesHarmostesInternalCapability.Policy@{ shape: rectangle, label: "policy.go" }
  end
```

### claim

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalClaim["`github.com/Harmostes/harmostes/internal/claim`"]
    HarmostesGithubComHarmostesHarmostesInternalClaim.Trust@{ shape: rectangle, label: "trust.go" }
  end
```

### controller

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalController["`github.com/Harmostes/harmostes/internal/controller`"]
    HarmostesGithubComHarmostesHarmostesInternalController.AttemptTrigger@{ shape: rectangle, label: "attempt_trigger.go" }
    HarmostesGithubComHarmostesHarmostesInternalController.Janitor@{ shape: rectangle, label: "janitor.go" }
    HarmostesGithubComHarmostesHarmostesInternalController.Telemetry2@{ shape: rectangle, label: "telemetry.go" }
    HarmostesGithubComHarmostesHarmostesInternalController.TemplateHistory@{ shape: rectangle, label: "template_history.go" }
    HarmostesGithubComHarmostesHarmostesInternalController.Trigger@{ shape: rectangle, label: "trigger.go" }
    HarmostesGithubComHarmostesHarmostesInternalController.WorkflowController@{ shape: rectangle, label: "workflow_controller.go" }
  end
```

### crdwalk

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalCrdwalk["`github.com/Harmostes/harmostes/internal/crdwalk`"]
    HarmostesGithubComHarmostesHarmostesInternalCrdwalk.Crdwalk@{ shape: rectangle, label: "crdwalk.go" }
  end
```

### dapr

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalDapr["`github.com/Harmostes/harmostes/internal/dapr`"]
    HarmostesGithubComHarmostesHarmostesInternalDapr.Client@{ shape: rectangle, label: "client.go" }
    HarmostesGithubComHarmostesHarmostesInternalDapr.Sidecar@{ shape: rectangle, label: "sidecar.go" }
  end
```

### gate

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalGate["`github.com/Harmostes/harmostes/internal/gate`"]
    HarmostesGithubComHarmostesHarmostesInternalGate.Sweep@{ shape: rectangle, label: "sweep.go" }
  end
```

### graph

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalGraph["`github.com/Harmostes/harmostes/internal/graph`"]
    HarmostesGithubComHarmostesHarmostesInternalGraph.AgentExecutor@{ shape: rectangle, label: "agent_executor.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.BranchExecutor@{ shape: rectangle, label: "branch_executor.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.Compile@{ shape: rectangle, label: "compile.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.Config@{ shape: rectangle, label: "config.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.DaprExecutors@{ shape: rectangle, label: "dapr_executors.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.DeployExecutors@{ shape: rectangle, label: "deploy_executors.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.Executor@{ shape: rectangle, label: "executor.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.GateExecutor@{ shape: rectangle, label: "gate_executor.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.KnowledgeExecutors@{ shape: rectangle, label: "knowledge_executors.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.Node@{ shape: rectangle, label: "node.go" }
    HarmostesGithubComHarmostesHarmostesInternalGraph.PluginExecutor@{ shape: rectangle, label: "plugin_executor.go" }
  end
```

### k8s

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalK8s["`github.com/Harmostes/harmostes/internal/k8s`"]
    HarmostesGithubComHarmostesHarmostesInternalK8s.Job@{ shape: rectangle, label: "job.go" }
    HarmostesGithubComHarmostesHarmostesInternalK8s.K8s@{ shape: rectangle, label: "k8s.go" }
    HarmostesGithubComHarmostesHarmostesInternalK8s.Podobs@{ shape: rectangle, label: "podobs.go" }
    HarmostesGithubComHarmostesHarmostesInternalK8s.Selfpod@{ shape: rectangle, label: "selfpod.go" }
  end
```

### k8sconform

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalK8sK8sconform["`github.com/Harmostes/harmostes/internal/k8s/k8sconform`"]
    HarmostesGithubComHarmostesHarmostesInternalK8sK8sconform.Conformance@{ shape: rectangle, label: "conformance.go" }
  end
```

### conflicts

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalKnowledgeConflicts["`github.com/Harmostes/harmostes/internal/knowledge/conflicts`"]
    HarmostesGithubComHarmostesHarmostesInternalKnowledgeConflicts.Policy2@{ shape: rectangle, label: "policy.go" }
  end
```

### model

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalKnowledgeModel["`github.com/Harmostes/harmostes/internal/knowledge/model`"]
    HarmostesGithubComHarmostesHarmostesInternalKnowledgeModel.Model@{ shape: rectangle, label: "model.go" }
  end
```

### store

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalKnowledgeStore["`github.com/Harmostes/harmostes/internal/knowledge/store`"]
    HarmostesGithubComHarmostesHarmostesInternalKnowledgeStore.Store@{ shape: rectangle, label: "store.go" }
  end
```

### materialize

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalMaterialize["`github.com/Harmostes/harmostes/internal/materialize`"]
    HarmostesGithubComHarmostesHarmostesInternalMaterialize.Materialize@{ shape: rectangle, label: "materialize.go" }
  end
```

### observability

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalObservability["`github.com/Harmostes/harmostes/internal/observability`"]
    HarmostesGithubComHarmostesHarmostesInternalObservability.Logging@{ shape: rectangle, label: "logging.go" }
    HarmostesGithubComHarmostesHarmostesInternalObservability.Observability@{ shape: rectangle, label: "observability.go" }
    HarmostesGithubComHarmostesHarmostesInternalObservability.Propagation@{ shape: rectangle, label: "propagation.go" }
  end
```

### ops

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalOps["`github.com/Harmostes/harmostes/internal/ops`"]
    HarmostesGithubComHarmostesHarmostesInternalOps.Ops@{ shape: rectangle, label: "ops.go" }
    HarmostesGithubComHarmostesHarmostesInternalOps.Registry@{ shape: rectangle, label: "registry.go" }
  end
```

### piargs

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalPiargs["`github.com/Harmostes/harmostes/internal/piargs`"]
    HarmostesGithubComHarmostesHarmostesInternalPiargs.Piargs@{ shape: rectangle, label: "piargs.go" }
  end
```

### gen

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalPiargsGen["`github.com/Harmostes/harmostes/internal/piargs/gen`"]
    HarmostesGithubComHarmostesHarmostesInternalPiargsGen.Main6@{ shape: rectangle, label: "main.go" }
  end
```

### pijsonl

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalPijsonl["`github.com/Harmostes/harmostes/internal/pijsonl`"]
    HarmostesGithubComHarmostesHarmostesInternalPijsonl.Types@{ shape: rectangle, label: "types.go" }
  end
```

### review

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalReview["`github.com/Harmostes/harmostes/internal/review`"]
    HarmostesGithubComHarmostesHarmostesInternalReview.Review@{ shape: rectangle, label: "review.go" }
  end
```

### sessionstore

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalSessionstore["`github.com/Harmostes/harmostes/internal/sessionstore`"]
    HarmostesGithubComHarmostesHarmostesInternalSessionstore.Carry@{ shape: rectangle, label: "carry.go" }
    HarmostesGithubComHarmostesHarmostesInternalSessionstore.MountpointUnix@{ shape: rectangle, label: "mountpoint_unix.go" }
    HarmostesGithubComHarmostesHarmostesInternalSessionstore.Sessionstore@{ shape: rectangle, label: "sessionstore.go" }
  end
```

### timeline

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalTimeline["`github.com/Harmostes/harmostes/internal/timeline`"]
    HarmostesGithubComHarmostesHarmostesInternalTimeline.Timeline@{ shape: rectangle, label: "timeline.go" }
  end
```

### fixture

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalUiFixture["`github.com/Harmostes/harmostes/internal/ui/fixture`"]
    HarmostesGithubComHarmostesHarmostesInternalUiFixture.Fixture@{ shape: rectangle, label: "fixture.go" }
    HarmostesGithubComHarmostesHarmostesInternalUiFixture.Knowledge@{ shape: rectangle, label: "knowledge.go" }
    HarmostesGithubComHarmostesHarmostesInternalUiFixture.Timeline2@{ shape: rectangle, label: "timeline.go" }
  end
```

### webhook

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalWebhook["`github.com/Harmostes/harmostes/internal/webhook`"]
    HarmostesGithubComHarmostesHarmostesInternalWebhook.Landing@{ shape: rectangle, label: "landing.go" }
    HarmostesGithubComHarmostesHarmostesInternalWebhook.Webhook@{ shape: rectangle, label: "webhook.go" }
  end
```

### worker

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesInternalWorker["`github.com/Harmostes/harmostes/internal/worker`"]
    HarmostesGithubComHarmostesHarmostesInternalWorker.Agentprofile@{ shape: rectangle, label: "agentprofile.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Consumer@{ shape: rectangle, label: "consumer.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Dispatch@{ shape: rectangle, label: "dispatch.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Extensions2@{ shape: rectangle, label: "extensions.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Initruntime@{ shape: rectangle, label: "initruntime.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.PiUsage@{ shape: rectangle, label: "pi_usage.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Pipeline@{ shape: rectangle, label: "pipeline.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Plugin@{ shape: rectangle, label: "plugin.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.ProcgroupUnix@{ shape: rectangle, label: "procgroup_unix.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Research@{ shape: rectangle, label: "research.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.SessionsJanitor@{ shape: rectangle, label: "sessions_janitor.go" }
    HarmostesGithubComHarmostesHarmostesInternalWorker.Toolchain@{ shape: rectangle, label: "toolchain.go" }
  end
```

### conformance

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesToolsConformance["`github.com/Harmostes/harmostes/tools/conformance`"]
    HarmostesGithubComHarmostesHarmostesToolsConformance.Main7@{ shape: rectangle, label: "main.go" }
  end
```

### version

```mermaid
graph TB
  subgraph HarmostesGithubComHarmostesHarmostesVersion["`github.com/Harmostes/harmostes/version`"]
    HarmostesGithubComHarmostesHarmostesVersion.Version@{ shape: rectangle, label: "version.go" }
  end
```

## Appendix: LikeC4 Model

The full model, generated deterministically from the RIG. Every
component description, doc comment, and export is derived from the
source code — nothing invented.

```likec4
// LikeC4 C4 model — deterministically generated from the RIG.
// Project: harmostes | Build: go-modules
// 38 components, 105 edges, 7 entrypoints, 33 test definitions.
// Every element is derived from the RIG — nothing invented.

specification {
  element softwareSystem
  element container
  element component
  relationship imports
}

model {
  harmostes = softwareSystem 'harmostes' {
    description 'harmostes. 38 build-target components (7 executables, 31 libraries). Entrypoints: github.com/Harmostes/harmostes/cmd/harmostes, github.com/Harmostes/harmostes/cmd/harmostes-agent, github.com/Harmostes/harmostes/cmd/harmostes-controller, github.com/Harmostes/harmostes/cmd/harmostes-ui, github.com/Harmostes/harmostes/cmd/harmostes-worker, github.com/Harmostes/harmostes/internal/piargs/gen, github.com/Harmostes/harmostes/tools/conformance. Test runner: go test ./.... 59 external packages. 33 test definitions covering 33/38 components.'

    // RIG comp-1: github.com/Harmostes/harmostes (package_library, go)
    githubComHarmostesHarmostes = container 'github.com/Harmostes/harmostes' {
      description 'RIG comp-1: package_library. (go). 1 source file. 1 test.'

      // chartfs.go
      // Exports: func ChartFS, func ExtractChart
      chartfs = component 'chartfs.go' {
        description 'Package harmostes carries the chart the binary was BUILT FROM. The UI
image is distroless (binary only), but fixture mode needs the charts
CRDs + values.yaml to seed its deterministic world - a review
environment (ui.fixture) runs the fixture UI in a container where no
chart directory exists. The embed is single-sourced: this is the same
chart/ directory Flux publishes; the binary carries the exact tree its
build compiled.'
      }
    }

    // RIG comp-2: github.com/Harmostes/harmostes/api/v1alpha1 (package_library, go)
    githubComHarmostesHarmostesApiV1alpha1 = container 'github.com/Harmostes/harmostes/api/v1alpha1' {
      description 'RIG comp-2: package_library. (go). 15 source files. 1 test.'

      // api/v1alpha1/actions.go
      // Exports: PullRequestWakeActions, CIWakeAction, func RequestShaped
      actions = component 'actions.go' {
        description 'No doc comment. Exports: PullRequestWakeActions, CIWakeAction, func RequestShaped'
      }

      // api/v1alpha1/agentprofile_types.go
      // Exports: type AgentProfile, type AgentProfileList, type AgentProfileSpec, type HarnessRef, type ExtensionPin, type SkillsPin, func ResolveModel, func CompatibilityCause, AgentProfileEnvVar, func AgentProfileRefFromEnv, func SortedProfileNames, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func DeepCopyInto, func DeepCopy, func DeepCopyObject
      agentprofileTypes = component 'agentprofile_types.go' {
        description 'No doc comment. Exports: type AgentProfile, type AgentProfileList, type AgentProfileSpec, type HarnessRef, type ExtensionPin, type SkillsPin, func ResolveModel, func CompatibilityCause, AgentProfileEnvVar, func AgentProfileRefFromEnv, func SortedProfileNames, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func DeepCopyInto, func DeepCopy, func DeepCopyObject'
      }

      // api/v1alpha1/attempt_types.go
      // Exports: type Attempt, type AttemptList, type AttemptSpec, type ObjectiveSpec, type Subject, type AttemptStatus, type RunProgress, type ReviewClaimStatus, type RunRecord, func RunTerminalPhase, func AttemptTerminalPhase, func TotalRuns, func TotalNodeResults, func TotalEvidence, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func DeepCopyInto, func DeepCopy, func DeepCopyObject
      attemptTypes = component 'attempt_types.go' {
        description 'Package v1alpha1 - Attempt CRD (ADR-0005).

An Attempt is the canonical unit of orchestration history. It is NOT a
Workflow Run: a run is one execution episode inside an attempt, and a single
attempt may span many runs, retries, repair loops, validations, and
publications across multiple external surfaces.

Every Attempt is anchored by an Implementation Objective with a small
canonical structure (Objective Kind, Objective Subject, Desired Outcome).
An Attempt is a Reconciliation Goal toward a Targeted State - not event
handling. Triggers (webhooks/schedules/manual) are wake-ups; runs keep
happening until the targeted state is validated, superseded by a new target
state, or terminally failed.

New triggers CONTINUE an existing Attempt while the Objective Identity
...'
      }

      // api/v1alpha1/binding_types.go
      // Exports: type ExternalSystemBinding, type BindingTarget, type CapabilityRequirement
      bindingTypes = component 'binding_types.go' {
        description 'Package v1alpha1 - External System Bindings (ADR-0003).

A Workflow interacts with external systems - GitHub, GitLab, Forgejo,
Codeberg - and with their distinct surfaces (repositories, issue trackers,
wikis, review systems, releases, webhook origins). These types model *which
external surfaces a workflow is allowed to touch, and how*.

Key invariants (ADR-0003):
- Bindings are surface-specific, not host-wide. A repo binding and an issue
tracker binding on the same host are distinct bindings.
- Each binding declares a Canonical Surface Kind from a small kernel-
recognized vocabulary, so the kernel, UI, and validators share semantics.
- The set of declared bindings is the Binding Authority Boundary and is
STATIC: runtime may create objects within a binding, never new bindings.
- Each binding references a trusted Connection Profile that defines how
...'
      }

      // api/v1alpha1/connectionprofile_types.go
      // Exports: type ConnectionProfile, type ConnectionProfileList, type ConnectionProfileSpec, type ConnectionProfileStatus, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func ConnectionProfileResource
      connectionprofileTypes = component 'connectionprofile_types.go' {
        description 'Package v1alpha1 - ConnectionProfile CRD (ADR-0003).

A ConnectionProfile is a trusted internal configuration entry that defines
HOW Harmostes speaks to a host family (GitHub / GitLab / Forgejo / Codeberg /
generic HTTP): API base URL, webhook verification mode, auth transport. It is
the per-host-family mechanics, kept out of Workflow specs (which declare only
*which surfaces* they bind to). Changed only through development or trusted
internal config - not by workflow authors or nodes at runtime.

Bindings reference a profile by name; the profile makes a host family
addressable. Multiple bindings (repo, issues, wiki) on the same host may
share one profile.'
      }

      // api/v1alpha1/extensions.go
      // Exports: func ValidateExtensionPins, func ValidateHarnessPin, func ValidateNPMSpec, func ValidateSRI, type ExtensionManifest, func RenderExtensionManifest, func ParseExtensionManifest, type HarnessManifest, func RenderHarnessManifest, func ParseHarnessManifest
      extensions = component 'extensions.go' {
        description 'No doc comment. Exports: func ValidateExtensionPins, func ValidateHarnessPin, func ValidateNPMSpec, func ValidateSRI, type ExtensionManifest, func RenderExtensionManifest, func ParseExtensionManifest, type HarnessManifest, func RenderHarnessManifest, func ParseHarnessManifest'
      }

      // api/v1alpha1/gates.go
      // Exports: GateObjectiveKinds, func ObjectiveKindForGate
      gates = component 'gates.go' {
        description 'No doc comment. Exports: GateObjectiveKinds, func ObjectiveKindForGate'
      }

      // api/v1alpha1/graph_types.go
      // Exports: type GraphSpec, type NodeSpec, func GraphHasKnowledgeNodes, func IsBackground, type RetryPolicy, type EdgeSpec
      graphTypes = component 'graph_types.go' {
        description 'Package v1alpha1 - Graph types for the graph-native workflow model (ADR-0001).

These types define the directed graph structure used by spec.graph on the
Workflow CRD. Nodes are typed units of work; edges connect them with
optional conditions. The graph executor (internal/graph) walks this
structure at runtime.

Historically these lived in pipeline_types.go alongside the Pipeline CRD.
The Pipeline CRD has been removed (superseded by Workflow.spec.graph);
these graph types survive because the Workflow CRD embeds them directly.'
      }

      // api/v1alpha1/labels.go
      // Exports: func KnowledgeTriggerRevision, func StampOwnerLabel
      labels = component 'labels.go' {
        description 'No doc comment. Exports: func KnowledgeTriggerRevision, func StampOwnerLabel'
      }

      // api/v1alpha1/result_types.go
      // Exports: type NodeResultEnvelope, type Claim, type Artifact, type EvidenceReference, type Provenance
      resultTypes = component 'result_types.go' {
        description 'Package v1alpha1 - Node Result Envelope + Claims (ADR-0004).

Every Node produces a universal Node Result Envelope consumed by the
orchestration kernel for control-flow, provenance, and policy. The envelope
has universal top-level fields; node-type-specific detail lives in the nested
Node Payload. The kernel never reads ad hoc node output - it reads this
contract.

A Claim inside an envelope is a Reference-Backed Fact: a typed statement tied
to durable identifiers and associated with a declared External System Binding.
Narrative assertions ("the docs are correct now") are NOT valid claims.

Claims carry a Trust Class. Claims from Non-Deterministic Nodes are NEVER
authoritative on their own - they must be promoted by Deterministic
Validation (incl. of claimed External Side Effects) before the kernel may
...'
      }

      // api/v1alpha1/reviewready.go
      // Exports: OneShotRunBound, func IsCancellationRelease, func HasLiveClaimEra, MaxDeadDispatchesPerHead, MaxDispatchLostReleases, MinDispatchMargin, type ReviewReadySpec, MaxRunBound, func RunBoundDuration, func EffectiveMaxConcurrent, func HorizonDuration, func DispatchTimeoutDuration, func EffectiveLabel, type ReviewReadyStatus, MaxReviewRefusals, func RecordReviewRefusal, func ReviewRefusalFor, type ReviewRefusal, func RecordRefusal, func RefusalFor
      reviewready = component 'reviewready.go' {
        description 'No doc comment. Exports: OneShotRunBound, func IsCancellationRelease, func HasLiveClaimEra, MaxDeadDispatchesPerHead, MaxDispatchLostReleases, MinDispatchMargin, type ReviewReadySpec, MaxRunBound, func RunBoundDuration, func EffectiveMaxConcurrent, func HorizonDuration, func DispatchTimeoutDuration, func EffectiveLabel, type ReviewReadyStatus, MaxReviewRefusals, func RecordReviewRefusal, func ReviewRefusalFor, type ReviewRefusal, func RecordRefusal, func RefusalFor'
      }

      // api/v1alpha1/template.go
      // Exports: func ApplyTemplateDefaults, type TemplateRevision, type TemplateRevisionLanding
      template = component 'template.go' {
        description 'No doc comment. Exports: func ApplyTemplateDefaults, type TemplateRevision, type TemplateRevisionLanding'
      }

      // api/v1alpha1/workflow_config.go
      // Exports: func WorkflowConfigRepos, func WorkflowConfigFork
      workflowConfig = component 'workflow_config.go' {
        description 'No doc comment. Exports: func WorkflowConfigRepos, func WorkflowConfigFork'
      }

      // api/v1alpha1/workflow_types.go
      // Exports: GroupName, Version, SchemeGroupVersion, SchemeBuilder, AddToScheme, func Resource, type Workflow, type WorkflowList, type WorkflowSpec, type WorkspaceRepoSpec, type SourceSpec, type ForkSource, type WebhookSpec, type SecretRef, type PrepareSpec, func EnabledOrDefault, type AgentSpec, func NoMCPOrDefault, type ModelWindow, func ResolveModel
      workflowTypes = component 'workflow_types.go' {
        description 'Package v1alpha1 contains the Go types for the harmostes.dev Workflow CRD.

These mirror config/crd/workflows.harmostes.dev.yaml. DeepCopyObject is
implemented via a JSON round-trip for now (correct for these plain public
structs at v1alpha1s low reconcile volume); swap for controller-generated
DeepCopy once controller-gen is wired into the build.'
      }

      // api/v1alpha1/workflowtemplate_types.go
      // Exports: type WorkflowTemplate, type TemplateSourceSpec, func Validate, type WorkflowTemplateList, type WorkflowTemplateSpec, type ScopeParam, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func DeepCopyInto, func DeepCopy, func DeepCopyObject, func WorkflowTemplateResource
      workflowtemplateTypes = component 'workflowtemplate_types.go' {
        description 'Package v1alpha1 - WorkflowTemplate CRD.

A WorkflowTemplate carries the common structure (prepare  agent+gate 
deploy defaults) that Workflows can inherit via spec.templateRef. Templates
are declared as YAML (GitOps) - the UI discovers them from the cluster and
renders an auto-generated graph showing what each template does.

This is the Kubernetes-native replacement for the hardcoded gateCatalog:
adding a new workflow archetype is a YAML change, not a code change.'
      }
    }

    // RIG comp-3: github.com/Harmostes/harmostes/cmd/harmostes (executable, go)
    githubComHarmostesHarmostesCmdHarmostes = container 'github.com/Harmostes/harmostes/cmd/harmostes' {
      description 'RIG comp-3: executable. (go). 9 source files. entrypoint. 1 test. depends on: github.com/Harmostes/harmostes/internal/ops, github.com/Harmostes/harmostes/version.'

      // cmd/harmostes/main.go
      main = component 'main.go' {
        description 'Command harmostes is the operator and agent CLI over the harmostes
operations core (issue #996, ADR-0024):

harmostes workflow list|get|trigger     Workflow instances (what runs)
harmostes attempt list|get|logs|wait    Attempts (the canonical history, ADR-0005)
harmostes template list                 WorkflowTemplates (what can run)
harmostes mcp                           serve the same operations as MCP tools (stdio)
harmostes version                       build metadata

Access is kubeconfig-driven - the CLI sees exactly what its kubeconfig
sees; no in-cluster identity, no decision values (AGENTS.md: logic only).
-o json gives agents and scripts the exact structs the MCP tools serve;
tables are the human projection of the same data. One ops core, no drift.

Exit codes: 0 ok  1 error  2 usage.'
      }
      // 8 file(s) without doc comments or exports: globals.go, mcp.go, output.go, parse.go, render.go, resource.go, verbs.go, version.go
    }

    // RIG comp-4: github.com/Harmostes/harmostes/cmd/harmostes-agent (executable, go)
    githubComHarmostesHarmostesCmdHarmostesAgent = container 'github.com/Harmostes/harmostes/cmd/harmostes-agent' {
      description 'RIG comp-4: executable. (go). 1 source file. entrypoint. no tests. depends on: github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/piargs, github.com/Harmostes/harmostes/version, github.com/Harmostes/harmostes/internal/agent.'

      // cmd/harmostes-agent/main.go
      main2 = component 'main.go' {
        description 'Command harmostes-agent is the Go port of the proven harmostes.py primitive:
run an agent task  run a GATE  on failure feed the gates stderr back to the
SAME warm pi session  re-run the gate, up to N fixes.

It is the standalone form of the frameworks agent step (the worker runs the
same loop from a Workflow CR). Usage mirrors harmostes.py so the two are
behaviorally interchangeable:

harmostes-agent task 
--skill /skills/wiki/SKILL.md --model litellm/zai/anthropic/glm-5.3-flash --tools read,bash,edit,grep 
--workdir /repo --task-file task.txt 
--gate "bash gate.sh /repo" 
[--max-fixes 3] [--log events.jsonl] [--timeout 1800]

Exit: 0 gate green  1 gate failed after --max-fixes  2 agent/pi error.'
      }
    }

    // RIG comp-5: github.com/Harmostes/harmostes/cmd/harmostes-controller (executable, go)
    githubComHarmostesHarmostesCmdHarmostesController = container 'github.com/Harmostes/harmostes/cmd/harmostes-controller' {
      description 'RIG comp-5: executable. (go). 1 source file. entrypoint. no tests. depends on: github.com/Harmostes/harmostes/internal/controller, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/webhook, github.com/Harmostes/harmostes/version.'

      // cmd/harmostes-controller/main.go
      // Exports: func ServeHTTP
      main3 = component 'main.go' {
        description 'Command harmostes-controller is the monitor controller: an always-on
controller-runtime manager that watches Workflow CRs and schedules worker Jobs
(prepareagentdeploy) for due runs. It owns scheduling + observedGeneration;
the worker owns the run outcome.

Flags / env configure the worker image to spawn, the poll interval, and the
in-cluster identity (service account + image pull secret).'
      }
    }

    // RIG comp-6: github.com/Harmostes/harmostes/cmd/harmostes-ui (executable, go)
    githubComHarmostesHarmostesCmdHarmostesUi = container 'github.com/Harmostes/harmostes/cmd/harmostes-ui' {
      description 'RIG comp-6: executable. (go). 1 source file. entrypoint. 1 test. depends on: github.com/Harmostes/harmostes, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/internal/ui, github.com/Harmostes/harmostes/internal/ui/fixture, github.com/Harmostes/harmostes/version.'

      // cmd/harmostes-ui/main.go
      main4 = component 'main.go' {
        description 'Command harmostes-ui is the self-service web interface for harmostes.
It serves a multi-tenant dashboard (HTMX + Go templates, RezusCloud design
system) where each user manages their own Workflow CRs and git tokens.

Authentication is via Authentik forward-auth: the proxy provider injects
identity headers (X-Authentik-Username, X-Authentik-Email, X-Authentik-Groups)
on every authenticated request. The UI extracts the username and filters all
k8s queries by the harmostes.dev/owner label.

For local development without Authentik, run with -fixture (identity is
injected as the fixture dev user) or send the X-Harmostes-Dev-User header.

Flags:

--addr          HTTP listen address (default :8083)
...'
      }
    }

    // RIG comp-7: github.com/Harmostes/harmostes/cmd/harmostes-worker (executable, go)
    githubComHarmostesHarmostesCmdHarmostesWorker = container 'github.com/Harmostes/harmostes/cmd/harmostes-worker' {
      description 'RIG comp-7: executable. (go). 1 source file. entrypoint. 1 test. depends on: github.com/Harmostes/harmostes/internal/attempt, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/gate, github.com/Harmostes/harmostes/internal/graph, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/piargs, github.com/Harmostes/harmostes/internal/sessionstore, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/internal/worker, github.com/Harmostes/harmostes/version, github.com/Harmostes/harmostes/internal/agent, github.com/Harmostes/harmostes/internal/agentlineage.'

      // cmd/harmostes-worker/main.go
      // Exports: func Get
      main5 = component 'main.go' {
        description 'Command harmostes-worker runs harmostes execution plane (ADR-0007):

harmostes-worker consumer
the long-lived pub/sub consumer + dispatcher (worker-pool pod). It
subscribes to the harmostes-triggers topic via daprd and dispatches
each trigger to a one-shot child (process isolation per run).
harmostes-worker run
one Workflow run (review-ready gate  prepare  agent  deploy):
fetches its Workflow CR by name, builds its collaborators from
in-cluster clients + the Dapr sidecar, runs worker.Run, exits by
outcome. The consumers children exec this form, and so does the
per-Attempt Job pod (internal/k8s.BuildJob) - one code path.

Env (the run form):

...'
      }
    }

    // RIG comp-8: github.com/Harmostes/harmostes/internal/agent (package_library, go)
    githubComHarmostesHarmostesInternalAgent = container 'github.com/Harmostes/harmostes/internal/agent' {
      description 'RIG comp-8: package_library. (go). 5 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/pijsonl.'

      // internal/agent/agent.go
      // Exports: type Event, type Logger, type PiSession, type Gate, type CmdGate, func Run, type Result, type TaskOption, func WithSessionWriter, func WithToolPublisher, type TurnProgress, type TurnPublisher, func WithTurnPublisher, func WithSessionMeta, func Task
      agent = component 'agent.go' {
        description 'Package agent implements harmostess core: the task  gate  feedback loop
over a warm pi.dev RPC session. This is the Go port of the proven harmostes.py
primitive - no Python runtime is involved; pi (Node) is spawned as a
subprocess and driven over its JSONL protocol.

The loop:

prompt(task)  gate  on failure, prompt(feedback) in the SAME session 
gate, up to maxFixes, then a final gate.

The agent keeps context across prompts (warm session), and the orchestrator
observes every tool call. Only a green gate counts.'
      }

      // internal/agent/rpc.go
      // Exports: type RPC, func ChildEnv, func FilterEnv, func SessionFiles, type RPCOptions, func NewRPC, func Prompt, func Abort, func Write, PiSessionMarker, func LoadPiSession
      rpc = component 'rpc.go' {
        description 'No doc comment. Exports: type RPC, func ChildEnv, func FilterEnv, func SessionFiles, type RPCOptions, func NewRPC, func Prompt, func Abort, func Write, PiSessionMarker, func LoadPiSession'
      }

      // internal/agent/session.go
      // Exports: type SessionRecord, type TurnRecord, type ToolCall, type GateResult, type BudgetStats, type TurnCapture, type SessionWriter, type ToolPublisher, type SessionMeta
      session = component 'session.go' {
        description 'session.go defines the agent session transcript types. A SessionRecord is the
full record of one agent.Task run: every prompt sent, every tool call (with
full args + results), every assistant response, and every gate outcome.

Unlike OTel metrics (which emit sizes only - decision #4), the SessionRecord
carries FULL content. It is stored via Dapr state (Valkey) for the UI session
viewer, which is owner-only behind Authentik SSO. Telemetry (SigNoz) remains
sizes-only.'
      }

      // internal/agent/telemetry.go
      telemetry = component 'telemetry.go' {
        description 'telemetry.go holds the LLM-ops metrics + size-only privacy helpers for the
agent loop (Phase 3). Instruments are fetched from the global meter on each
record so a test that sets a meter provider (manual reader) sees them; agent
runs are rare, so the per-call fetch is negligible. With telemetry disabled
(no Init) the meter is no-op and these are free.'
      }

      // internal/agent/usage.go
      // Exports: type Usage, func Total, func String
      usage = component 'usage.go' {
        description 'usage.go holds token-usage tracking for the agent loop. pi emits a
"message_end" event for each LLM response carrying message.usage with
input/output/cacheRead/cacheWrite token counts and cost. This file
extracts, accumulates, and records those as OTel metrics + structured log
output so every workflow run reports its token consumption.'
      }
    }

    // RIG comp-9: github.com/Harmostes/harmostes/internal/agentlineage (package_library, go)
    githubComHarmostesHarmostesInternalAgentlineage = container 'github.com/Harmostes/harmostes/internal/agentlineage' {
      description 'RIG comp-9: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/sessionstore.'

      // internal/agentlineage/actor.go
      // Exports: ActorType, type Session, func ActorID, type Host, func Config, func ServeHTTP
      actor = component 'actor.go' {
        description 'Package agentlineage hosts the PRLineage Dapr actor - the durable,
turn-based entity that owns one PRs agent session lineage (ADR-0010).

Why an actor (the building block choice): a workflows attempt Jobs are
ephemeral (ADR-0007), so the lineage needs an owner that outlives them.
Daprs actor model gives all three required properties by construction:
- ISOLATED: actor state is keyed per entity by the sidecar
(PRLineage||<repo>~<pr>||<key>) - no cross-PR reads are expressible;
- DURABLE: state lives in the configured state store (Valkey), not in
any pod; actor deactivation is lossless;
- CONFLICT-FREE: the sidecar serializes method calls per actor ID
(turn-based access), so concurrent reviews of one PR cannot
interleave a fetch/publish race.

Contract (dapr docs: reference/api/actors_api): the hosting app serves
...'
      }
    }

    // RIG comp-10: github.com/Harmostes/harmostes/internal/attempt (package_library, go)
    githubComHarmostesHarmostesInternalAttempt = container 'github.com/Harmostes/harmostes/internal/attempt' {
      description 'RIG comp-10: package_library. (go). 3 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/claim, github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/attempt/attempt.go
      // Exports: type TriggerContext, func DeriveObjective, func DeriveKind, func DeriveTargetedState, func DesiredOutcome, func RepoID, func Identity, func AttemptName
      attempt = component 'attempt.go' {
        description 'Package attempt implements the Canonical Orchestration History lifecycle
(ADR-0005): deriving an Implementation Objective from a Workflow + trigger,
computing its Objective Identity, resolving or creating the Attempt CR that
realizes it, and recording run outcomes into it.

The Objective is DERIVED deterministically from the Workflow spec + trigger
context - no explicit spec.objective field is required, so existing
declarative Workflows get canonical history without migration. Same (kind +
primary subject + targeted state) always yields the same Attempt name, so a
new trigger for an in-flight objective CONTINUES the same Attempt rather than
fragmenting history.'
      }

      // internal/attempt/claim.go
      // Exports: ErrDeadDispatchBreaker, ErrRecentlyDismissed, ErrChurnBudgetExhausted, func DispatchLostWindowOpen, func ArmClaim, func MarkDispatchIntent, func MarkClaimDispatched, func CompleteDispatchEdge, func ReleaseClaim, func ReleaseClaimDead, func FinalizeCancelledClaim, func LiveReviewClaims, func SetClaimHold
      claim = component 'claim.go' {
        description 'No doc comment. Exports: ErrDeadDispatchBreaker, ErrRecentlyDismissed, ErrChurnBudgetExhausted, func DispatchLostWindowOpen, func ArmClaim, func MarkDispatchIntent, func MarkClaimDispatched, func CompleteDispatchEdge, func ReleaseClaim, func ReleaseClaimDead, func FinalizeCancelledClaim, func LiveReviewClaims, func SetClaimHold'
      }

      // internal/attempt/lifecycle.go
      // Exports: type ResolveOptions, func ResolveOrCreate, func AttemptSpecFromObjective, func RecordRunStarted, type RunOutcome, func RecordRunOutcome, func RecordProgress, func UpsertNodeResult, func GCAttempts, func ReapStuckAttempts, func SupersedePriorAttempts
      lifecycle = component 'lifecycle.go' {
        description 'No doc comment. Exports: type ResolveOptions, func ResolveOrCreate, func AttemptSpecFromObjective, func RecordRunStarted, type RunOutcome, func RecordRunOutcome, func RecordProgress, func UpsertNodeResult, func GCAttempts, func ReapStuckAttempts, func SupersedePriorAttempts'
      }
    }

    // RIG comp-11: github.com/Harmostes/harmostes/internal/capability (package_library, go)
    githubComHarmostesHarmostesInternalCapability = container 'github.com/Harmostes/harmostes/internal/capability' {
      description 'RIG comp-11: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/capability/policy.go
      // Exports: type Violation, type Error, func Error, func Authorize, func AuthorizeNode, func NewError, func FormatViolations
      policy = component 'policy.go' {
        description 'Package capability implements Surface Capability Policy enforcement
(ADR-0003): a node may only execute if every Surface Capability it Requires
is granted by one of the Workflows declared External System Bindings.

The engine is pure - no I/O, no Kubernetes client. It is called from two
places:

- At runtime, by the deterministic kernel (the graph executor, ADR-0001)
before executing a node. A denied node is refused and marked failed.
- (Future) at admission/validation, to reject a Workflow whose nodes
require un-granted capabilities before it is ever run.

Capability tokens are explicit strings in OAuth-scope style
("repository.read", "repository.push", "issue-tracker.comment.write"). A
bindings Granted slice is the authority scope for that binding. A nodes
...'
      }
    }

    // RIG comp-12: github.com/Harmostes/harmostes/internal/claim (package_library, go)
    githubComHarmostesHarmostesInternalClaim = container 'github.com/Harmostes/harmostes/internal/claim' {
      description 'RIG comp-12: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/claim/trust.go
      // Exports: type ValidationScope, func IsEmpty, type Promotion, func Enforce, func Promote, func HasValidated, func MatchGlob
      trust = component 'trust.go' {
        description 'Package claim implements the ADR-0004 trust + promotion policy: a pure
engine that (a) enforces the trust boundary - non-deterministic nodes claims
are never authoritative - and (b) promotes reference-backed facts when a
deterministic validator confirms them.

Harmostes is a DETERMINISTIC FACT-PROMOTION SYSTEM. A Claim is a
reference-backed fact (ADR-0004). Claims from non-deterministic nodes (LLM
agents, external tools) carry TrustClass observed - they are proposals. Only
a deterministic validator may elevate a claim to validated, and the kernel
enforces this boundary unconditionally: a non-deterministic node that asserts
its own claim as validated is demoted back to observed before the claim is
recorded. The kernel never trusts tea leaves.'
      }
    }

    // RIG comp-13: github.com/Harmostes/harmostes/internal/controller (package_library, go)
    githubComHarmostesHarmostesInternalController = container 'github.com/Harmostes/harmostes/internal/controller' {
      description 'RIG comp-13: package_library. (go). 6 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/attempt, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/version.'

      // internal/controller/attempt_trigger.go
      // Exports: func Create, func Delete, func Generic, func Update
      attemptTrigger = component 'attempt_trigger.go' {
        description 'No doc comment. Exports: func Create, func Delete, func Generic, func Update'
      }

      // internal/controller/janitor.go
      // Exports: type Janitor, DefaultJanitorEvery, func Start
      janitor = component 'janitor.go' {
        description 'No doc comment. Exports: type Janitor, DefaultJanitorEvery, func Start'
      }

      // internal/controller/telemetry.go
      telemetry2 = component 'telemetry.go' {
        description 'telemetry.go holds the controllers OTel metrics (Phase 4): reconcile
duration, runs scheduled, and an active-jobs gauge. Instruments are fetched
from the global meter on each record (agent pattern) so a test that sets a
manual reader sees them; reconciles are cheap. With telemetry disabled (no
Init) the meter is no-op and these are free.'
      }

      // internal/controller/template_history.go
      // Exports: type TemplateHistoryReconciler, func Reconcile, func SetupWithManager
      templateHistory = component 'template_history.go' {
        description 'No doc comment. Exports: type TemplateHistoryReconciler, func Reconcile, func SetupWithManager'
      }

      // internal/controller/trigger.go
      // Exports: type TriggerEvent
      trigger = component 'trigger.go' {
        description 'No doc comment. Exports: type TriggerEvent'
      }

      // internal/controller/workflow_controller.go
      // Exports: type WorkflowReconciler, func Reconcile, func SetupWithManager
      workflowController = component 'workflow_controller.go' {
        description 'Package controller implements the harmostes Deterministic Orchestration
Kernel: a controller-runtime Reconciler that watches Workflow CRs and, when
a run is due (spec changed or schedule elapsed), publishes a TriggerEvent to
the Dapr pub/sub topic. The worker pool consumes the event and executes the
workflow. The controller owns scheduling + observedGeneration; the worker
owns the run outcome.'
      }
    }

    // RIG comp-14: github.com/Harmostes/harmostes/internal/crdwalk (package_library, go)
    githubComHarmostesHarmostesInternalCrdwalk = container 'github.com/Harmostes/harmostes/internal/crdwalk' {
      description 'RIG comp-14: package_library. (go). 1 source file. 1 test.'

      // internal/crdwalk/crdwalk.go
      // Exports: type Root, type Leaf, func LoadSchema, func Analyze, func Check, func Collect, func CheckReverse, type SchemaLeaf, func SchemaLeaves
      crdwalk = component 'crdwalk.go' {
        description 'Package crdwalk holds the CRD-conformance walk: it traverses a Go CRD root
type and the charts CRD schema together, reporting (a) every Go field the
schema cannot hold - the API server would prune it on every write, the
#277/#289 class - and (b) a deterministic PROBE instance: every schema-legal
leaf populated with a distinct, schema-derived value (enums take their first
legal value, so the probe is always writable).

Two consumers, one walk:

- the fast tier (api/v1alpha1/crd_conformance_test.go) fails on issues -
GoYAML drift is caught in seconds, no cluster;
- the integration tier (test/integration) writes the probe through the
REAL API server, reads it back, COLLECTS the stored leaf values, and
compares them against the probes - proving each field SURVIVES a
round-trip. The acceptance matrix is derived from the same walk, so new
...'
      }
    }

    // RIG comp-15: github.com/Harmostes/harmostes/internal/dapr (package_library, go)
    githubComHarmostesHarmostesInternalDapr = container 'github.com/Harmostes/harmostes/internal/dapr' {
      description 'RIG comp-15: package_library. (go). 2 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/observability.'

      // internal/dapr/client.go
      // Exports: type Client, type HTTPClient, func New, func GetState, func InvokeActor, func GetActorState, func SaveActorState, func SaveState, func SaveStateTTL, func GetBulkState, func DeleteState, func Publish, func GetSecret, func Tracing, func InvokeActor, func GetActorState, func SaveActorState, func GetState, func SaveState, func SaveStateTTL
      client = component 'client.go' {
        description 'Package dapr is a tiny client for the Dapr sidecar (state store + pub/sub) at
localhost:3500. It is the deterministic event-system application layer that
surrounds harmostes: state for skip/dedup, pub/sub for choreography +
observability. Dapr abstracts the backend (Valkey today; swap by changing the
Component CR) so this client never talks to Valkey directly.'
      }

      // internal/dapr/sidecar.go
      // Exports: ErrSidecarMissing, func Required, func Injected, func WaitForSidecar, func StartupGuard
      sidecar = component 'sidecar.go' {
        description 'No doc comment. Exports: ErrSidecarMissing, func Required, func Injected, func WaitForSidecar, func StartupGuard'
      }
    }

    // RIG comp-16: github.com/Harmostes/harmostes/internal/gate (package_library, go)
    githubComHarmostesHarmostesInternalGate = container 'github.com/Harmostes/harmostes/internal/gate' {
      description 'RIG comp-16: package_library. (go). 2 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/attempt, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/review, github.com/Harmostes/harmostes/internal/timeline.'

      // internal/gate/sweep.go
      // Exports: type StatusPatcher, type GateDeps, type GateWake, type GateDispatch, func RunReviewGateSweep, func RunReviewGateWake
      sweep = component 'sweep.go' {
        description 'No doc comment. Exports: type StatusPatcher, type GateDeps, type GateWake, type GateDispatch, func RunReviewGateSweep, func RunReviewGateWake'
      }
      // 1 file(s) without doc comments or exports: telemetry.go
    }

    // RIG comp-17: github.com/Harmostes/harmostes/internal/graph (package_library, go)
    githubComHarmostesHarmostesInternalGraph = container 'github.com/Harmostes/harmostes/internal/graph' {
      description 'RIG comp-17: package_library. (go). 12 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/capability, github.com/Harmostes/harmostes/internal/claim, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/knowledge/model, github.com/Harmostes/harmostes/internal/knowledge/store, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/internal/worker, github.com/Harmostes/harmostes/internal/agent.'

      // internal/graph/agent_executor.go
      // Exports: type AgentExecutor, func NewAgentExecutor, func Type, func Deterministic, func ExecutionClass, func Execute
      agentExecutor = component 'agent_executor.go' {
        description 'No doc comment. Exports: type AgentExecutor, func NewAgentExecutor, func Type, func Deterministic, func ExecutionClass, func Execute'
      }

      // internal/graph/branch_executor.go
      // Exports: type BranchExecutor, func NewBranchExecutor, func Type, func Deterministic, func ExecutionClass, func Execute
      branchExecutor = component 'branch_executor.go' {
        description 'No doc comment. Exports: type BranchExecutor, func NewBranchExecutor, func Type, func Deterministic, func ExecutionClass, func Execute'
      }

      // internal/graph/compile.go
      // Exports: func CompileWorkflow, func CompileTemplate
      compile = component 'compile.go' {
        description 'No doc comment. Exports: func CompileWorkflow, func CompileTemplate'
      }

      // internal/graph/config.go
      // Exports: type PluginNodeConfig, func ToPluginRef, type GateNodeConfig, type AgentNodeConfig, type BranchNodeConfig, type VelaAppConfig, type FluxReconcileConfig, type ExternalNodeConfig
      config = component 'config.go' {
        description 'No doc comment. Exports: type PluginNodeConfig, func ToPluginRef, type GateNodeConfig, type AgentNodeConfig, type BranchNodeConfig, type VelaAppConfig, type FluxReconcileConfig, type ExternalNodeConfig'
      }

      // internal/graph/dapr_executors.go
      // Exports: type DaprStateGetConfig, type DaprStateSetConfig, type DaprPublishConfig, type StateGetExecutor, func NewStateGetExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type StateSetExecutor, func NewStateSetExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type PublishExecutor, func NewPublishExecutor, func Type, func Deterministic, func ExecutionClass
      daprExecutors = component 'dapr_executors.go' {
        description 'No doc comment. Exports: type DaprStateGetConfig, type DaprStateSetConfig, type DaprPublishConfig, type StateGetExecutor, func NewStateGetExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type StateSetExecutor, func NewStateSetExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type PublishExecutor, func NewPublishExecutor, func Type, func Deterministic, func ExecutionClass'
      }

      // internal/graph/deploy_executors.go
      // Exports: type KubeClient, func NewKubeClient, func GetResource, func ApplyResource, func DeleteResource, func AnnotateResource, type VelaAppExecutor, func NewVelaAppExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type FluxReconcileExecutor, func NewFluxReconcileExecutor, func Type, func Deterministic, func ExecutionClass, func Execute
      deployExecutors = component 'deploy_executors.go' {
        description 'No doc comment. Exports: type KubeClient, func NewKubeClient, func GetResource, func ApplyResource, func DeleteResource, func AnnotateResource, type VelaAppExecutor, func NewVelaAppExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type FluxReconcileExecutor, func NewFluxReconcileExecutor, func Type, func Deterministic, func ExecutionClass, func Execute'
      }

      // internal/graph/executor.go
      // Exports: MaxIterations, DefaultStateStore, DefaultPubSub, LifecycleTopic, DeadLetterTopic, type LifecycleEvent, type DeadLetterEvent, type ExecutionResult, type GraphExecutor, type WorkflowContext, type GraphExecutorOption, func WithTimeline, func WithStateStore, func WithPubSub, func WithLogger, func WithProvenance, func WithBindings, func WithRunID, func WithAttemptName, func WithOnNodeResult
      executor = component 'executor.go' {
        description 'Package graph - graph executor: walks the pipeline graph, resolves node
inputs, executes nodes via the registry, follows conditional edges (including
loop-backs with maxRetries), checkpoints state to Dapr, and publishes
lifecycle events.'
      }

      // internal/graph/gate_executor.go
      // Exports: type GateExecutor, func NewGateExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, func AsAgentGate
      gateExecutor = component 'gate_executor.go' {
        description 'No doc comment. Exports: type GateExecutor, func NewGateExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, func AsAgentGate'
      }

      // internal/graph/knowledge_executors.go
      // Exports: type KnowledgeWriteConfig, type KnowledgeEntity, type KnowledgeRelation, type KnowledgeFact, type KnowledgeReadConfig, type KnowledgeWriteExecutor, func NewKnowledgeWriteExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type KnowledgeReadExecutor, func NewKnowledgeReadExecutor, func Type, func Deterministic, func ExecutionClass, func Execute
      knowledgeExecutors = component 'knowledge_executors.go' {
        description 'No doc comment. Exports: type KnowledgeWriteConfig, type KnowledgeEntity, type KnowledgeRelation, type KnowledgeFact, type KnowledgeReadConfig, type KnowledgeWriteExecutor, func NewKnowledgeWriteExecutor, func Type, func Deterministic, func ExecutionClass, func Execute, type KnowledgeReadExecutor, func NewKnowledgeReadExecutor, func Type, func Deterministic, func ExecutionClass, func Execute'
      }

      // internal/graph/node.go
      // Exports: type NodeStatus, type NodeEnv, type NodeOutputs, type NodeResult, type NodeExecutor, type Registry, func NewRegistry, func Register, func Get, func Types, func Has, type Dependencies, type AgentRunner, type TaskResolver, type KnowledgeStoreOpener, func KnowledgeDirOpener, func NewDefaultRegistry
      node = component 'node.go' {
        description 'Package graph implements the graph-native pipeline model: a directed graph
of nodes (deterministic + non-deterministic) connected by edges. Each node
type has a registered executor that runs it.

The node executor registry is the bridge between the Pipeline CRDs graph
model and the existing worker/agent infrastructure. A "plugin" node wraps
worker.RunPlugin; a "gate" node wraps worker.GatePlugin; an "agent" node
wraps agent.Task; a "branch" node evaluates a template condition.

New node types (dapr-state, vela-app, flux-reconcile, http-call,
human-gate) are added by implementing NodeExecutor and calling
Registry.Register.'
      }

      // internal/graph/plugin_executor.go
      // Exports: type PluginExecutor, func NewPluginExecutor, func Type, func Deterministic, func ExecutionClass, func Execute
      pluginExecutor = component 'plugin_executor.go' {
        description 'No doc comment. Exports: type PluginExecutor, func NewPluginExecutor, func Type, func Deterministic, func ExecutionClass, func Execute'
      }
      // 1 file(s) without doc comments or exports: template.go
    }

    // RIG comp-18: github.com/Harmostes/harmostes/internal/k8s (package_library, go)
    githubComHarmostesHarmostesInternalK8s = container 'github.com/Harmostes/harmostes/internal/k8s' {
      description 'RIG comp-18: package_library. (go). 4 source files. 1 test. depends on: github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/sessionstore.'

      // internal/k8s/job.go
      // Exports: DefaultSkillsRepo, func SkillsRepo, func SkillsRev, func SkillsTokenSecret, type KnowledgeMount, KnowledgeMountPath, type AttemptJobParams, func AttachmentSubPath, func ReservedAttemptMountPaths, type ConfigMapMount, func BuildJob, func ListActiveJobs, func ListLiveAgentSessionJobs, func ListAttemptJobs, func DeleteJob, func IsJobFailed
      job = component 'job.go' {
        description 'No doc comment. Exports: DefaultSkillsRepo, func SkillsRepo, func SkillsRev, func SkillsTokenSecret, type KnowledgeMount, KnowledgeMountPath, type AttemptJobParams, func AttachmentSubPath, func ReservedAttemptMountPaths, type ConfigMapMount, func BuildJob, func ListActiveJobs, func ListLiveAgentSessionJobs, func ListAttemptJobs, func DeleteJob, func IsJobFailed'
      }

      // internal/k8s/k8s.go
      // Exports: type StatusPatcher, func GetStatus, func PatchStatus, type ConfigMapTasks, func Get, func Scheme
      k8s = component 'k8s.go' {
        description 'Package k8s holds controller-runtime-backed implementations of the workers
collaborator interfaces: StatusPatcher (status-subresource patches on the
Workflow CR) and a ConfigMap-backed TaskResolver.'
      }

      // internal/k8s/podobs.go
      // Exports: func ResolveContainer, func PodExitCode, func ListAttemptPods, func AttemptPod, type PodLogClient, type ClientsetPodLogs, func Logs
      podobs = component 'podobs.go' {
        description 'No doc comment. Exports: func ResolveContainer, func PodExitCode, func ListAttemptPods, func AttemptPod, type PodLogClient, type ClientsetPodLogs, func Logs'
      }

      // internal/k8s/selfpod.go
      // Exports: ErrNoPodIdentity, func DeleteOwnPod, func DeleteOwnPodInCluster
      selfpod = component 'selfpod.go' {
        description 'No doc comment. Exports: ErrNoPodIdentity, func DeleteOwnPod, func DeleteOwnPodInCluster'
      }
    }

    // RIG comp-19: github.com/Harmostes/harmostes/internal/k8s/k8sconform (package_library, go)
    githubComHarmostesHarmostesInternalK8sK8sconform = container 'github.com/Harmostes/harmostes/internal/k8s/k8sconform' {
      description 'RIG comp-19: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/internal/attempt, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/k8s/k8sconform/conformance.go
      // Exports: type Backend, func Run
      conformance = component 'conformance.go' {
        description 'Package k8sconform is the fake-vs-real conformance suite (#669,
pi-durable lesson 4): every storage-backed wrapper behavior is written
ONCE here and runs against BOTH the fake client (unit tier, every
go test) and a real API server (envtest, make test-integration
and CIs integration tier). #277 was a fake-vs-real divergence found
by luck; this table makes the class of bug systematic - a wrapper
that works only on the fake client fails the envtest leg by
construction.

Known divergences (fake  real) are not hidden: each case asserts the
REAL-server semantic on the Envtest leg and the documented fake
semantic on the Fake leg. A wrapper that depends on a fake-only
behavior therefore fails on Envtest, never silently on Fake.'
      }
    }

    // RIG comp-20: github.com/Harmostes/harmostes/internal/knowledge/conflicts (package_library, go)
    githubComHarmostesHarmostesInternalKnowledgeConflicts = container 'github.com/Harmostes/harmostes/internal/knowledge/conflicts' {
      description 'RIG comp-20: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/internal/knowledge/model.'

      // internal/knowledge/conflicts/policy.go
      // Exports: type Resolution, type Candidate, func Evaluate, func Readjudicate, type ReconcileAction, func String, func Reconcile, func Label
      policy2 = component 'policy.go' {
        description 'Package conflicts is the machine resolution policy of the Knowledge
System (ADR-0028 5) - a pure engine with no storage of its own, the
same shape as internal/claims trust engine. The store calls it when a
fact lands; it decides winner, losers, ambiguity, and the
DecisionRecord to persist, and never deletes anything: losing facts
stay, annotated superseded (Graphitis rule, adopted via cognee).

Ported from cognees conflict machinery
(modules/graph/utils/fact_conflicts.py, review_conflicts,
resolve_conflicts) with one deliberate divergence: cognees "user
selected outranks every review" becomes origin rank - in the sealed
machine domain there is no human adjudication; human authority enters
only through wiki-origin facts (ADR-0028 1: the wiki edit is the
lever). Survival semantics port verbatim: a decision whose accepted
fact is retracted is replaced or dropped; a new competing claim is
...'
      }
    }

    // RIG comp-21: github.com/Harmostes/harmostes/internal/knowledge/model (package_library, go)
    githubComHarmostesHarmostesInternalKnowledgeModel = container 'github.com/Harmostes/harmostes/internal/knowledge/model' {
      description 'RIG comp-21: package_library. (go). 1 source file. 1 test.'

      // internal/knowledge/model/model.go
      // Exports: type Origin, func Valid, func Rank, type Status, type Provenance, func Validate, type Entity, type Relation, type Fact, type DecisionRecord, type EntityWrite, type RelationWrite, type FactWrite
      model = component 'model.go' {
        description 'Package model holds the typed entities of the Knowledge System store
(ADR-0028): entities, relations, facts, decision records, and the
provenance every mutation carries.

The store is the system of record for the MACHINE knowledge layer -
sealed from human writes; the wiki remains the record of the human
layer and is mirrored in one-way (ADR-0028 1). Types here are plain
contiguous structures on purpose: they round-trip through SQLite rows
and JSON attributes without mapping machinery, and every mutation is
attributable to a workflow attempt (ADR-0005 lineage) via Provenance.

Trust classes follow ADR-0028 5: a facts Origin ranks Wiki > Source >
Enriched. Wiki-origin carries human authority by provenance of origin
(the page is human-edited); Source outranks Enriched because an
enriched claim is derived from sources and cannot outrank what it was
...'
      }
    }

    // RIG comp-22: github.com/Harmostes/harmostes/internal/knowledge/store (package_library, go)
    githubComHarmostesHarmostesInternalKnowledgeStore = container 'github.com/Harmostes/harmostes/internal/knowledge/store' {
      description 'RIG comp-22: package_library. (go). 2 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/knowledge/conflicts, github.com/Harmostes/harmostes/internal/knowledge/model.'

      // internal/knowledge/store/store.go
      // Exports: ErrNotFound, type AddFactResult, type VectorHit, type Stats, type ScopeStore, func Open, func OpenReadOnly, func Scopes, func Close, func UpsertEntity, func Entity, func Entities, func UpsertRelation, func RelationsFrom, func RelationsTo, func AddFact, func Fact, func FactsFor, func ConflictingFacts, func DecisionRecord
      store = component 'store.go' {
        description 'Package store is the kernel-embedded Knowledge Store - the system of
record for the machine knowledge layer (ADR-0028): one SQLite file per
Knowledge Scope on PVC, typed graph tables, an FTS5 lexical tier, and
a small scoped vector tier. Pure Go (modernc.org/sqlite - the kernels
first database; no cgo, no FFI, no external engine: harmostes single
writer / kernel-API reads topology is single-writer SQLites ideal
shape, and cognees multi-process lock machinery has nothing to port).

Sealed domain: nothing here authenticates a human. Writes arrive from
workflows (attempt-scoped, ADR-0007/0008) through the ingest path; the
UI reads (ADR-0028 1). Every mutation carries model.Provenance -
attempt, node, input SHA - so a facts lineage is its attempts
evidence chain (ADR-0005/0016).

Conflict policy lives in internal/knowledge/conflicts; this package
...'
      }
      // 1 file(s) without doc comments or exports: schema.go
    }

    // RIG comp-23: github.com/Harmostes/harmostes/internal/materialize (package_library, go)
    githubComHarmostesHarmostesInternalMaterialize = container 'github.com/Harmostes/harmostes/internal/materialize' {
      description 'RIG comp-23: package_library. (go). 1 source file. 1 test.'

      // internal/materialize/materialize.go
      // Exports: type RegistryBase, DefaultRegistry, func ParseNPMSpec, func FetchExtension, func FetchHarness, func ProjectPlugins, func ProjectPluginRefs, func HTTPClient
      materialize = component 'materialize.go' {
        description 'Package materialize is the runtime-materialization engine (ADR-0011
amendment, three-tier 1b / #786): it turns DECLARED pins - exact npm
specs + SRI integrity hashes - into on-disk content inside the attempt
pod, before the run form starts. Three surfaces:

- Extension: fetch the exact npm tarball, verify sha512 against THE PIN
(never the registrys own word - the pin is the contract), extract
zip-slip-safe into /runtime/extensions/<name>.
- Harness: the same fetch+verify for the pinned runtime, plus bin
resolution - the absolute pi path lands in /runtime/harness/.pi-path
for the run forms RPCOptions.PiPath.
- Plugins: project every ConfigMap labeled harmostes.dev/plugin=<value>
in the namespace into /plugins/<cm>/<key> - the aggregated plugin
mount, template-count-agnostic.

...'
      }
    }

    // RIG comp-24: github.com/Harmostes/harmostes/internal/observability (package_library, go)
    githubComHarmostesHarmostesInternalObservability = container 'github.com/Harmostes/harmostes/internal/observability' {
      description 'RIG comp-24: package_library. (go). 3 source files. 1 test.'

      // internal/observability/logging.go
      // Exports: func Handle, func WithAttrs, func WithGroup, func NewLogger
      logging = component 'logging.go' {
        description 'No doc comment. Exports: func Handle, func WithAttrs, func WithGroup, func NewLogger'
      }

      // internal/observability/observability.go
      // Exports: ShutdownTimeout, type Config, func InsecureFromEnv, type ShutdownFunc, func Init, func Tracer, func Meter, func WithWorkflow, func WorkflowFrom, func ShutdownWithTimeout
      observability = component 'observability.go' {
        description 'Package observability owns harmostess OpenTelemetry lifecycle: OTLP exporter
setup, global tracer/meter providers, W3C traceparent propagation, resource
attributes, and a Shutdown that flushes before process exit.

Phase 1 wires this into every binary; no spans are emitted here yet. Later
phases (worker pipeline, agent, plugins) obtain tracers/meters via Tracer()/
Meter() and the lifecycle "just works" - including the critical guarantee that
a short-lived worker Job flushes its telemetry before os.Exit.'
      }

      // internal/observability/propagation.go
      // Exports: TraceparentCarrierKey, func TraceparentFromContext, func ContextWithTraceparent
      propagation = component 'propagation.go' {
        description 'No doc comment. Exports: TraceparentCarrierKey, func TraceparentFromContext, func ContextWithTraceparent'
      }
    }

    // RIG comp-25: github.com/Harmostes/harmostes/internal/ops (package_library, go)
    githubComHarmostesHarmostesInternalOps = container 'github.com/Harmostes/harmostes/internal/ops' {
      description 'RIG comp-25: package_library. (go). 2 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/ops/ops.go
      // Exports: ErrNotFound, type Config, type Core, func New, func NewWithClient, func Namespace, type WorkflowSummary, type AttemptSummary, type AttemptDetail, type RunSummary, type NodeSummary, type TemplateSummary, type LogResult, func ListWorkflows, func GetWorkflow, func TriggerWorkflow, func ListAttempts, func GetAttempt, func WaitAttempt, func AttemptLogs
      ops = component 'ops.go' {
        description 'Package ops is the harmostes operations core: typed, kubeconfig-backed
operations over Workflows, Attempts, and WorkflowTemplates (issue #996,
ADR-0024).

One implementation, three surfaces: the harmostes CLI renders these
summaries as tables or JSON; the harmostes mcp server serves them as
MCP tools; the agent skill documents both. The summaries - not the CRD
structs - are the stable surface contract: CLI and MCP schemas stay put
while the CRDs evolve.

Bounds respected (AGENTS.md): the core adds no decision values (models,
windows, budgets stay in k8s-config); it is kubeconfig-driven only -
no Dapr, no timeline store, no in-cluster identity (a laptop tool
reads what its kubeconfig can see, nothing more).'
      }

      // internal/ops/registry.go
      // Exports: type Capability, func MCPTool, func CLIPath, func Capabilities, func Nouns, func VerbsFor, func Lookup, func HelpLines, NotSurfaced
      registry = component 'registry.go' {
        description 'Registry: the tracked surface contract (issue #996 arc 2, ADR-0025).

The harmostes API surface is CRD-shaped - every resource the scheme
registers (api/v1alpha1.addKnownTypes) is an "endpoint" in the
Kubernetes-native sense, and every Capability here is its surface
operation. This table is the SINGLE SOURCE the CLI help text, the CLI
verb validation, and the MCP tool registration generate from; nothing
hand-copies it.

Hand-in-hand is enforced by tests, not hope:
- internal/ops/registry_test.go proves scheme  registry coherence:
a resource added to addKnownTypes WITHOUT a Capability here turns
the suite red (generative residue - implement the verbs or declare
the resource NotSurfaced with a reason, deliberately).
- cmd/harmostes tests prove MCP tools == registry and CLI dispatch ==
...'
      }
    }

    // RIG comp-26: github.com/Harmostes/harmostes/internal/piargs (package_library, go)
    githubComHarmostesHarmostesInternalPiargs = container 'github.com/Harmostes/harmostes/internal/piargs' {
      description 'RIG comp-26: package_library. (go). 1 source file. 1 test.'

      // internal/piargs/piargs.go
      // Exports: func RenderExtensions, Extensions, func LoadedExtensions, func ExtensionsLogLine, RigGraphPath, func PiArgs, type Loadout, func PiArgsLoadout
      piargs = component 'piargs.go' {
        description 'Package piargs owns the pi invocation shape: which extensions load
(-e), which tools they register (--tools allowlists are over tool names),
and where the SHA-exact review graph lives. It is a LEAF package - the
fleets smallest binary (cmd/harmostes-agent, a stdlib-only pi wrapper)
and the pipeline worker (internal/worker) both point AT it, so the
single source never costs a dependency edge (#338 r25 F1 / r26 ARCH-1:
PiArgs previously lived in internal/worker, putting the agent primitive
on the Dapr/k8s/otel closure - 960 packages vs 388 - to assemble four
flags). TestPiargsIsLeaf keeps it that way.'
      }
    }

    // RIG comp-27: github.com/Harmostes/harmostes/internal/piargs/gen (executable, go)
    githubComHarmostesHarmostesInternalPiargsGen = container 'github.com/Harmostes/harmostes/internal/piargs/gen' {
      description 'RIG comp-27: executable. (go). 1 source file. entrypoint. no tests. depends on: github.com/Harmostes/harmostes/internal/piargs.'

      // internal/piargs/gen/main.go
      main6 = component 'main.go' {
        description 'Command gen renders the extension single-source into its two consumed
forms (#339): the checked-in JSON artifact (extensions.json - the machine
form tests and drift checks compare against) and the generated block in
harmostes.py (the standalone primitive is fetched as ONE file, so the
artifact is materialized into it at generation time, not fetched at
runtime). Run: go generate ./internal/piargs'
      }
    }

    // RIG comp-28: github.com/Harmostes/harmostes/internal/pijsonl (package_library, go)
    githubComHarmostesHarmostesInternalPijsonl = container 'github.com/Harmostes/harmostes/internal/pijsonl' {
      description 'RIG comp-28: package_library. (go). 1 source file. no tests.'

      // internal/pijsonl/types.go
      // Exports: type Prompt, type Abort, type Event, func UnmarshalJSON
      types = component 'types.go' {
        description 'Package pijsonl defines the pi.dev RPC JSONL protocol types used by harmostes.

pi (https://pi.dev) exposes an RPC mode (pi --mode rpc) that speaks
line-delimited JSON over stdin/stdout: the client sends commands, pi streams
back events. harmostes uses a tiny slice of that protocol:

- send {"type":"prompt","message":...}    the agent does work
- receive {"type":"tool_execution_start",...} (observability)
- receive {"type":"agent_end"}            the agent finished this turn
- send {"type":"abort"}                   terminate the session

Multiple prompts to one process form a warm session (the agent retains context
across them) - that is what makes feedback a continuation rather than a cold
restart.'
      }
    }

    // RIG comp-29: github.com/Harmostes/harmostes/internal/review (package_library, go)
    githubComHarmostesHarmostesInternalReview = container 'github.com/Harmostes/harmostes/internal/review' {
      description 'RIG comp-29: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/review/review.go
      // Exports: type Decision, type Envelope, type Evaluation, type ReleaseCode, type HoldCause, func HoldCauseOf, type API, type ReviewThread, type PullRequest, func HasLabel, type HostKind, type Host, func ResolveHost, func TokenEnvNames, type RESTAPI, func Error, func PostComment, func DeleteLabel, func PostCommitStatus, func ListReviewThreads
      review = component 'review.go' {
        description 'Package review implements the Review-Ready Gate (ADR-0006): the
deterministic decision that a Pull Request may enter adversarial review.

The gate is event-armed: git hosts send consolidated pull_request events
(GitHub semantics, action-dispatched) to the per-instance webhook, which
only annotates the Workflow. This package performs the decision when the
workflow runs: the required label must be present on an open PR AND every
merge-rule required context must be green at the head SHA. The
repositorys merge rules (GitHub required_status_checks contexts, Forgejo
status_check_contexts) are the single definition of "CI green".

Outcomes:

proceed    - label present, all required contexts green at head: emit the
Trigger Envelope and let the pipeline continue (the kernel
...'
      }
    }

    // RIG comp-30: github.com/Harmostes/harmostes/internal/sessionstore (package_library, go)
    githubComHarmostesHarmostesInternalSessionstore = container 'github.com/Harmostes/harmostes/internal/sessionstore' {
      description 'RIG comp-30: package_library. (go). 3 source files. 1 test.'

      // internal/sessionstore/carry.go
      // Exports: func ExtractCarry
      carry = component 'carry.go' {
        description 'No doc comment. Exports: func ExtractCarry'
      }

      // internal/sessionstore/mountpoint_unix.go
      mountpointUnix = component 'mountpoint_unix.go' {
        description 'go:build !windows'
      }

      // internal/sessionstore/sessionstore.go
      // Exports: ErrNotAPR, func SanitizeRepo, func SanitizePR, func LineageDir, func LineageSessionPath, func FindLineageSession, func ResolveSession, func ActorID, func ValidID, type Lineage, func Advance, type ActorInvoker, ActorType, type Store, func Fetch, func Publish, func TailBytes, func TailBytesB, func ResetLineage, LinkComponent
      sessionstore = component 'sessionstore.go' {
        description 'Package sessionstore owns the durable per-PR agent lineage (ADR-0010):
identity, scoping, fetch, publish, the monotonic generation counter, and
the pi session-file mechanics.

One concept, one module. The Dapr PRLineage actor and the RWX lineage
claim are ADAPTERS at this seam - before #516 the publish contract lived
in four packages at once (identity in agent, state in agentlineage,
materialization in the worker, mount scheme in k8s), and a single
contract bug (#497s inert publish) required debugging all of them.'
      }
    }

    // RIG comp-31: github.com/Harmostes/harmostes/internal/timeline (package_library, go)
    githubComHarmostesHarmostesInternalTimeline = container 'github.com/Harmostes/harmostes/internal/timeline' {
      description 'RIG comp-31: package_library. (go). 1 source file. 1 test. depends on: github.com/Harmostes/harmostes/internal/dapr.'

      // internal/timeline/timeline.go
      // Exports: KeyPrefix, DefaultTTL, GateTTL, type Subject, type Event, type Writer, type DaprWriter, func NewWriter, func NewGateWriter, func SaveSubject, func Emit, type Filter, type Reader, type DaprReader, func NewReader, func Attempt, func GateEvents, func Subjects
      timeline = component 'timeline.go' {
        description 'Package timeline is the evidence layer of the Canonical Orchestration
History (ADR-0005): a time-ordered, per-Attempt event stream persisted in
Dapr state. The Attempt CR remains the canonical index (what happened,
authoritatively); timeline events are prunable evidence (how it happened,
in time order).

Storage shape (live-spiked against state.redis - no query API, but blind
saves + bulk reads work):

timeline/<attempt>/subject         Subject (one per Attempt; UI index)
timeline/<attempt>/<run>/<seq>     Event (seq 0,1,2 per run)
timeline/gate/<workflow>/<seq>     gate lifecycle events (transitions
only; process-local seq, short TTL)

Writes are blind appends - no index to maintain, no read-modify-write, no
...'
      }
    }

    // RIG comp-32: github.com/Harmostes/harmostes/internal/ui (package_library, go)
    githubComHarmostesHarmostesInternalUi = container 'github.com/Harmostes/harmostes/internal/ui' {
      description 'RIG comp-32: package_library. (go). 31 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/graph, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/knowledge/model, github.com/Harmostes/harmostes/internal/knowledge/store, github.com/Harmostes/harmostes/internal/review, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/version, github.com/Harmostes/harmostes/internal/agent.'

      // internal/ui/auth.go
      // Exports: type Identity
      auth = component 'auth.go' {
        description 'No doc comment. Exports: type Identity'
      }

      // internal/ui/dapr.go
      // Exports: type DaprClient, func NewDaprClient, func SaveState, func GetState, func GetStateFromStore, func DeleteState, func GetSecret, func PublishEvent
      dapr = component 'dapr.go' {
        description 'Package ui provides the Dapr client wrapper for harmostes-ui.
This wraps the existing dapr.Client interface with UI-specific helpers
for state, secrets, and pub/sub operations.'
      }

      // internal/ui/event_timeline.go
      // Exports: func TimelineStateStore
      eventTimeline = component 'event_timeline.go' {
        description 'No doc comment. Exports: func TimelineStateStore'
      }

      // internal/ui/events.go
      // Exports: type Event, type EventHub, func NewEventHub, func Subscribe, func SubscribeFilter, func Publish, func SubscriberCount
      events = component 'events.go' {
        description 'No doc comment. Exports: type Event, type EventHub, func NewEventHub, func Subscribe, func SubscribeFilter, func Publish, func SubscriberCount'
      }

      // internal/ui/pipeline_view.go
      // Exports: type PipelineNode, type PipelineNodeMeta, type PipelineView
      pipelineView = component 'pipeline_view.go' {
        description 'No doc comment. Exports: type PipelineNode, type PipelineNodeMeta, type PipelineView'
      }

      // internal/ui/platforms.go
      // Exports: type PlatformConfig, func DefaultPlatformConfigs, func LoadPlatformConfigs
      platforms = component 'platforms.go' {
        description 'No doc comment. Exports: type PlatformConfig, func DefaultPlatformConfigs, func LoadPlatformConfigs'
      }

      // internal/ui/server.go
      // Exports: type Server, func SetAdminGroups, func SetTimelineReader, func SetKnowledgeRoot, DevOwnerPrefix, func ParseAdminGroups, func SetDevWriteEnabled, func SetReadOnly, func SetReadOnlyAs, func New, func SetDaprClient, func Routes
      server = component 'server.go' {
        description 'Package ui implements the harmostes-ui HTTP server: a self-service web
interface for managing Workflow CRs. It reads user identity from Authentik
forward-auth headers and proxies to the Kubernetes API, filtering all queries
by the harmostes.dev/owner label so each user sees only their own workflows.'
      }

      // internal/ui/source_bridge.go
      // Exports: type TemplateSource, func ParseTemplateSource, func SetTemplateSource, func SetSourceToken, SourceTokenEnv
      sourceBridge = component 'source_bridge.go' {
        description 'No doc comment. Exports: type TemplateSource, func ParseTemplateSource, func SetTemplateSource, func SetSourceToken, SourceTokenEnv'
      }

      // internal/ui/source_files.go
      // Exports: func Error
      sourceFiles = component 'source_files.go' {
        description 'Payload-file drawer (ADR-0012 canvas amendment, #1077 slice 3b): the
template repos own payload files - task text, plugin scripts - surfaced
read-only on the template detail page. The three-tier model makes these
files FIRST-CLASS authoring surfaces (the CRs decision fields are the
small half; the payload is the big half), so the console shows them
instead of pretending the spec is the whole template.

Read-only by construction: two GET routes over the forge client, roots
whitelisted (tasks/, plugins/ - the repo conventions the CRs
taskTemplate/pluginsConfigMapRef point at), paths cleaned and confined.
Content swaps in via htmx on first expand - nothing is fetched until
the operator opens a drawer (no page-render latency tax, #551s rule).'
      }

      // internal/ui/topology.go
      // Exports: RevisionsAnnotation
      topology = component 'topology.go' {
        description 'No doc comment. Exports: RevisionsAnnotation'
      }
      // 21 file(s) without doc comments or exports: api_helpers.go, attempts.go, graph_cards.go, handlers.go, inspect.go, knowledge.go, lifecycle.go, logs.go, metrics.go, naming.go, progress.go, run_graph.go, runs.go, schema.go, spec_patches.go, sse.go
    }

    // RIG comp-33: github.com/Harmostes/harmostes/internal/ui/fixture (package_library, go)
    githubComHarmostesHarmostesInternalUiFixture = container 'github.com/Harmostes/harmostes/internal/ui/fixture' {
      description 'RIG comp-33: package_library. (go). 3 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/crdwalk, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/knowledge/model, github.com/Harmostes/harmostes/internal/knowledge/store, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/internal/ui.'

      // internal/ui/fixture/fixture.go
      // Exports: DevUser, func Objects, func Attempts, func Scheme, func DevIdentity, type World, func ClearTemplateSource, func Server, func Routes, func NewWorld
      fixture = component 'fixture.go' {
        description 'Package fixture seeds a deterministic synthetic world through the same
construction path production uses (ui.New over a controller-runtime
client.Client). It powers three consumers at once - harmostes-ui -fixture
local development, the goquery component tests, and (later) the Playwright
E2E target - so all three exercise identical data. Milestone  of #290.
The world is deliberately synthetic: nothing here copies a real
repositorys workflow spec.'
      }

      // internal/ui/fixture/knowledge.go
      // Exports: KnowledgeScope
      knowledge = component 'knowledge.go' {
        description 'No doc comment. Exports: KnowledgeScope'
      }

      // internal/ui/fixture/timeline.go
      // Exports: type FixTimeline, func Ingest, func NewTimelineReader, func Attempt, func GateEvents, func Subjects
      timeline2 = component 'timeline.go' {
        description 'No doc comment. Exports: type FixTimeline, func Ingest, func NewTimelineReader, func Attempt, func GateEvents, func Subjects'
      }
    }

    // RIG comp-34: github.com/Harmostes/harmostes/internal/webhook (package_library, go)
    githubComHarmostesHarmostesInternalWebhook = container 'github.com/Harmostes/harmostes/internal/webhook' {
      description 'RIG comp-34: package_library. (go). 2 source files. 1 test. depends on: github.com/Harmostes/harmostes/api/v1alpha1.'

      // internal/webhook/landing.go
      // Exports: func ServeTemplateLanding
      landing = component 'landing.go' {
        description 'landing.go - template landing events (three-tier 1c, ADR-0011 amendment):
a signed push to a templates OWN repo correlates the git delivery with
the on-cluster revision history. The webhook handler proves the push
(HMAC via the templates source.secretRef - absent secretRef = the
template accepts NO landings, fail closed), matches repo + branch against
spec.source, and stashes the commit identity as a PENDING annotation on
the template CR; the history recorder consumes it when it appends the
revision the push delivered (the webhook races Flux and usually wins -
the annotation bridges the gap durably, replica-safe).'
      }

      // internal/webhook/webhook.go
      // Exports: type Handler, func NewHandler, type PushEvent, type PullRequestEvent, type CIEvent, func ServeHTTP
      webhook = component 'webhook.go' {
        description 'Package webhook provides HTTP handlers for git push events (GitHub/GitLab/Forgejo)
that trigger workflow runs immediately instead of waiting for the poll interval.'
      }
    }

    // RIG comp-35: github.com/Harmostes/harmostes/internal/worker (package_library, go)
    githubComHarmostesHarmostesInternalWorker = container 'github.com/Harmostes/harmostes/internal/worker' {
      description 'RIG comp-35: package_library. (go). 12 source files. 1 test. depends on: github.com/Harmostes/harmostes/internal/attempt, github.com/Harmostes/harmostes/internal/dapr, github.com/Harmostes/harmostes/internal/gate, github.com/Harmostes/harmostes/internal/k8s, github.com/Harmostes/harmostes/api/v1alpha1, github.com/Harmostes/harmostes/internal/materialize, github.com/Harmostes/harmostes/internal/observability, github.com/Harmostes/harmostes/internal/review, github.com/Harmostes/harmostes/internal/sessionstore, github.com/Harmostes/harmostes/internal/timeline, github.com/Harmostes/harmostes/internal/agent.'

      // internal/worker/agentprofile.go
      // Exports: func FetchAgentProfile, func ResolveModelWithProfile
      agentprofile = component 'agentprofile.go' {
        description 'No doc comment. Exports: func FetchAgentProfile, func ResolveModelWithProfile'
      }

      // internal/worker/consumer.go
      // Exports: type ConsumerConfig, type RunFunc, type RunRequest, type Consumer, func NewConsumer, func Start, type TriggerEvent, func RunConsumer
      consumer = component 'consumer.go' {
        description 'No doc comment. Exports: type ConsumerConfig, type RunFunc, type RunRequest, type Consumer, func NewConsumer, func Start, type TriggerEvent, func RunConsumer'
      }

      // internal/worker/dispatch.go
      // Exports: type Dispatcher, type DispatchConfig, func CancelOnSupersedeFromEnv, func DispatchConfigFromEnv, func Validate, func JobParams, func NewDispatcher, func Namespace, func ArmedWaitingWorkflows, func DispatcherFromEnv, func ValidateRepoWikiConfig, func ValidateAttachments, func Dispatch, func SpawnSafeEnv, func EnvAllowlistNames, func EnvelopeEnv, func FetchWorkflow
      dispatch = component 'dispatch.go' {
        description 'No doc comment. Exports: type Dispatcher, type DispatchConfig, func CancelOnSupersedeFromEnv, func DispatchConfigFromEnv, func Validate, func JobParams, func NewDispatcher, func Namespace, func ArmedWaitingWorkflows, func DispatcherFromEnv, func ValidateRepoWikiConfig, func ValidateAttachments, func Dispatch, func SpawnSafeEnv, func EnvAllowlistNames, func EnvelopeEnv, func FetchWorkflow'
      }

      // internal/worker/extensions.go
      // Exports: func ComposeExtensions, func ComposeRuntime
      extensions2 = component 'extensions.go' {
        description 'No doc comment. Exports: func ComposeExtensions, func ComposeRuntime'
      }

      // internal/worker/initruntime.go
      // Exports: type RuntimeMaterialization, func RunInitRuntime, func ConsumeMaterializedRuntime
      initruntime = component 'initruntime.go' {
        description 'No doc comment. Exports: type RuntimeMaterialization, func RunInitRuntime, func ConsumeMaterializedRuntime'
      }

      // internal/worker/pi_usage.go
      // Exports: type ToolUsage
      piUsage = component 'pi_usage.go' {
        description 'No doc comment. Exports: type ToolUsage'
      }

      // internal/worker/pipeline.go
      // Exports: type Outcome, func String, type Result, type StatusPatcher, type Deps, type Options, func Run
      pipeline = component 'pipeline.go' {
        description 'No doc comment. Exports: type Outcome, func String, type Result, type StatusPatcher, type Deps, type Options, func Run'
      }

      // internal/worker/plugin.go
      // Exports: type PluginResult, type PluginEnv, func EnvSlice, func RunPlugin, type GatePlugin, func Run, type PluginResolver, type BuiltinResolver, func Resolve, type AgentRunner, type RPCAgentRunner, func Run, type PiSessionMeta, func SavePiSession, type TaskResolver, func Redact
      plugin = component 'plugin.go' {
        description 'Package worker runs a Workflows pipeline: prepare  agent  deploy, emitting
Dapr events at each boundary and reconciling the Workflow status.

The deterministic phases (prepare, deploy, gate) invoke PLUGINS - scripts or
images - under a fixed contract (see the wiki Plugin Interface page). The agent
phase is framework-native: it runs internal/agent (the Go harmostes primitive)
with the Workflows spec.agent.'
      }

      // internal/worker/procgroup_unix.go
      procgroupUnix = component 'procgroup_unix.go' {
        description 'go:build !windows'
      }

      // internal/worker/research.go
      // Exports: type ResearchEntry, func AppendResearchJournal, func RenderResearchJournal
      research = component 'research.go' {
        description 'No doc comment. Exports: type ResearchEntry, func AppendResearchJournal, func RenderResearchJournal'
      }

      // internal/worker/sessions_janitor.go
      // Exports: func JanitorSessions
      sessionsJanitor = component 'sessions_janitor.go' {
        description 'No doc comment. Exports: func JanitorSessions'
      }

      // internal/worker/toolchain.go
      // Exports: ToolchainBaseline
      toolchain = component 'toolchain.go' {
        description 'No doc comment. Exports: ToolchainBaseline'
      }
    }

    // RIG comp-36: github.com/Harmostes/harmostes/test/integration (package_library, go)
    githubComHarmostesHarmostesTestIntegration = container 'github.com/Harmostes/harmostes/test/integration' {
      description 'RIG comp-36: package_library. (go). 0 source files. 1 test.'
    }

    // RIG comp-37: github.com/Harmostes/harmostes/tools/conformance (executable, go)
    githubComHarmostesHarmostesToolsConformance = container 'github.com/Harmostes/harmostes/tools/conformance' {
      description 'RIG comp-37: executable. (go). 1 source file. entrypoint. 1 test.'

      // tools/conformance/main.go
      main7 = component 'main.go' {
        description 'conformance.go - the kernels CR conformance tool: every rendered
object directory applies cleanly to an envtest apiserver carrying the
CRDs of a PINNED kernel release (the apiserver is the conformance
surface - ADR-0011 amendment).

The kernel owns this tool because the kernel owns the CRDs it validates
against. Consumers (all clone the kernel at a pin and go run it):
- k8s-configs config-conformance job (the config overlays,
platform/harmostes/config)
- every template repos CI (its template.yaml + engine ConfigMaps)

Provenance: born in harmostes-config/hack (retired 2026-11), carried
through k8s-configs test/ during the consolidation, re-homed HERE so
the public consumers have a public, tag-pinnable source.

...'
      }
    }

    // RIG comp-38: github.com/Harmostes/harmostes/version (package_library, go)
    githubComHarmostesHarmostesVersion = container 'github.com/Harmostes/harmostes/version' {
      description 'RIG comp-38: package_library. (go). 1 source file. no tests.'

      // version/version.go
      // Exports: func String
      version = component 'version.go' {
        description 'Package version holds build-time metadata injected via -ldflags.
GoReleaser populates these from GitVersion output (see .github/goreleaser.yaml).'
      }
    }

  }

  // Relationships — from RIG depends_on_ids
  githubComHarmostesHarmostesCmdHarmostes -> githubComHarmostesHarmostesInternalOps 'imports'
  githubComHarmostesHarmostesCmdHarmostes -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesCmdHarmostesAgent -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesCmdHarmostesAgent -> githubComHarmostesHarmostesInternalPiargs 'imports'
  githubComHarmostesHarmostesCmdHarmostesAgent -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesCmdHarmostesAgent -> githubComHarmostesHarmostesInternalAgent 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesInternalController 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesInternalWebhook 'imports'
  githubComHarmostesHarmostesCmdHarmostesController -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostes 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesInternalUi 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesInternalUiFixture 'imports'
  githubComHarmostesHarmostesCmdHarmostesUi -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalAttempt 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalGate 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalGraph 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalPiargs 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalSessionstore 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalWorker 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalAgent 'imports'
  githubComHarmostesHarmostesCmdHarmostesWorker -> githubComHarmostesHarmostesInternalAgentlineage 'imports'
  githubComHarmostesHarmostesInternalAgent -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalAgent -> githubComHarmostesHarmostesInternalPijsonl 'imports'
  githubComHarmostesHarmostesInternalAgentlineage -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalAgentlineage -> githubComHarmostesHarmostesInternalSessionstore 'imports'
  githubComHarmostesHarmostesInternalAttempt -> githubComHarmostesHarmostesInternalClaim 'imports'
  githubComHarmostesHarmostesInternalAttempt -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalCapability -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalClaim -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalController -> githubComHarmostesHarmostesInternalAttempt 'imports'
  githubComHarmostesHarmostesInternalController -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalController -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalController -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalController -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesInternalDapr -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesInternalAttempt 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesInternalReview 'imports'
  githubComHarmostesHarmostesInternalGate -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalCapability 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalClaim 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalKnowledgeModel 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalKnowledgeStore 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalWorker 'imports'
  githubComHarmostesHarmostesInternalGraph -> githubComHarmostesHarmostesInternalAgent 'imports'
  githubComHarmostesHarmostesInternalK8s -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalK8s -> githubComHarmostesHarmostesInternalSessionstore 'imports'
  githubComHarmostesHarmostesInternalK8sK8sconform -> githubComHarmostesHarmostesInternalAttempt 'imports'
  githubComHarmostesHarmostesInternalK8sK8sconform -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalK8sK8sconform -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalKnowledgeConflicts -> githubComHarmostesHarmostesInternalKnowledgeModel 'imports'
  githubComHarmostesHarmostesInternalKnowledgeStore -> githubComHarmostesHarmostesInternalKnowledgeConflicts 'imports'
  githubComHarmostesHarmostesInternalKnowledgeStore -> githubComHarmostesHarmostesInternalKnowledgeModel 'imports'
  githubComHarmostesHarmostesInternalOps -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalOps -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalPiargsGen -> githubComHarmostesHarmostesInternalPiargs 'imports'
  githubComHarmostesHarmostesInternalReview -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalTimeline -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalGraph 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalKnowledgeModel 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalKnowledgeStore 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalReview 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesVersion 'imports'
  githubComHarmostesHarmostesInternalUi -> githubComHarmostesHarmostesInternalAgent 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalCrdwalk 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalKnowledgeModel 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalKnowledgeStore 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesInternalUiFixture -> githubComHarmostesHarmostesInternalUi 'imports'
  githubComHarmostesHarmostesInternalWebhook -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalAttempt 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalDapr 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalGate 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalK8s 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesApiV1alpha1 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalMaterialize 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalObservability 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalReview 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalSessionstore 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalTimeline 'imports'
  githubComHarmostesHarmostesInternalWorker -> githubComHarmostesHarmostesInternalAgent 'imports'
}

views {
  view structure of harmostes {
    title 'harmostes — Repository Structure'
    include *
  }

  view viewGithubcomharmostesharmostes of githubComHarmostesHarmostes {
    title 'github.com/Harmostes/harmostes — Components'
    include *
  }

  view viewGithubcomharmostesharmostesapiv1alpha1 of githubComHarmostesHarmostesApiV1alpha1 {
    title 'github.com/Harmostes/harmostes/api/v1alpha1 — Components'
    include *
  }

  view viewGithubcomharmostesharmostescmdharmostes of githubComHarmostesHarmostesCmdHarmostes {
    title 'github.com/Harmostes/harmostes/cmd/harmostes — Components'
    include *
  }

  view viewGithubcomharmostesharmostescmdharmostesagent of githubComHarmostesHarmostesCmdHarmostesAgent {
    title 'github.com/Harmostes/harmostes/cmd/harmostes-agent — Components'
    include *
  }

  view viewGithubcomharmostesharmostescmdharmostescontroller of githubComHarmostesHarmostesCmdHarmostesController {
    title 'github.com/Harmostes/harmostes/cmd/harmostes-controller — Components'
    include *
  }

  view viewGithubcomharmostesharmostescmdharmostesui of githubComHarmostesHarmostesCmdHarmostesUi {
    title 'github.com/Harmostes/harmostes/cmd/harmostes-ui — Components'
    include *
  }

  view viewGithubcomharmostesharmostescmdharmostesworker of githubComHarmostesHarmostesCmdHarmostesWorker {
    title 'github.com/Harmostes/harmostes/cmd/harmostes-worker — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalagent of githubComHarmostesHarmostesInternalAgent {
    title 'github.com/Harmostes/harmostes/internal/agent — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalagentlineage of githubComHarmostesHarmostesInternalAgentlineage {
    title 'github.com/Harmostes/harmostes/internal/agentlineage — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalattempt of githubComHarmostesHarmostesInternalAttempt {
    title 'github.com/Harmostes/harmostes/internal/attempt — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalcapability of githubComHarmostesHarmostesInternalCapability {
    title 'github.com/Harmostes/harmostes/internal/capability — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalclaim of githubComHarmostesHarmostesInternalClaim {
    title 'github.com/Harmostes/harmostes/internal/claim — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalcontroller of githubComHarmostesHarmostesInternalController {
    title 'github.com/Harmostes/harmostes/internal/controller — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalcrdwalk of githubComHarmostesHarmostesInternalCrdwalk {
    title 'github.com/Harmostes/harmostes/internal/crdwalk — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternaldapr of githubComHarmostesHarmostesInternalDapr {
    title 'github.com/Harmostes/harmostes/internal/dapr — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalgate of githubComHarmostesHarmostesInternalGate {
    title 'github.com/Harmostes/harmostes/internal/gate — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalgraph of githubComHarmostesHarmostesInternalGraph {
    title 'github.com/Harmostes/harmostes/internal/graph — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalk8s of githubComHarmostesHarmostesInternalK8s {
    title 'github.com/Harmostes/harmostes/internal/k8s — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalk8sk8sconform of githubComHarmostesHarmostesInternalK8sK8sconform {
    title 'github.com/Harmostes/harmostes/internal/k8s/k8sconform — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalknowledgeconflicts of githubComHarmostesHarmostesInternalKnowledgeConflicts {
    title 'github.com/Harmostes/harmostes/internal/knowledge/conflicts — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalknowledgemodel of githubComHarmostesHarmostesInternalKnowledgeModel {
    title 'github.com/Harmostes/harmostes/internal/knowledge/model — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalknowledgestore of githubComHarmostesHarmostesInternalKnowledgeStore {
    title 'github.com/Harmostes/harmostes/internal/knowledge/store — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalmaterialize of githubComHarmostesHarmostesInternalMaterialize {
    title 'github.com/Harmostes/harmostes/internal/materialize — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalobservability of githubComHarmostesHarmostesInternalObservability {
    title 'github.com/Harmostes/harmostes/internal/observability — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalops of githubComHarmostesHarmostesInternalOps {
    title 'github.com/Harmostes/harmostes/internal/ops — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalpiargs of githubComHarmostesHarmostesInternalPiargs {
    title 'github.com/Harmostes/harmostes/internal/piargs — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalpiargsgen of githubComHarmostesHarmostesInternalPiargsGen {
    title 'github.com/Harmostes/harmostes/internal/piargs/gen — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalpijsonl of githubComHarmostesHarmostesInternalPijsonl {
    title 'github.com/Harmostes/harmostes/internal/pijsonl — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalreview of githubComHarmostesHarmostesInternalReview {
    title 'github.com/Harmostes/harmostes/internal/review — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalsessionstore of githubComHarmostesHarmostesInternalSessionstore {
    title 'github.com/Harmostes/harmostes/internal/sessionstore — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternaltimeline of githubComHarmostesHarmostesInternalTimeline {
    title 'github.com/Harmostes/harmostes/internal/timeline — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternaluifixture of githubComHarmostesHarmostesInternalUiFixture {
    title 'github.com/Harmostes/harmostes/internal/ui/fixture — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalwebhook of githubComHarmostesHarmostesInternalWebhook {
    title 'github.com/Harmostes/harmostes/internal/webhook — Components'
    include *
  }

  view viewGithubcomharmostesharmostesinternalworker of githubComHarmostesHarmostesInternalWorker {
    title 'github.com/Harmostes/harmostes/internal/worker — Components'
    include *
  }

  view viewGithubcomharmostesharmostestoolsconformance of githubComHarmostesHarmostesToolsConformance {
    title 'github.com/Harmostes/harmostes/tools/conformance — Components'
    include *
  }

  view viewGithubcomharmostesharmostesversion of githubComHarmostesHarmostesVersion {
    title 'github.com/Harmostes/harmostes/version — Components'
    include *
  }

}

```

