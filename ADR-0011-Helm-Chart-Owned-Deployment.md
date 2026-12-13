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

**Relationship to the 2026-10-25 amendment** (configuration is
deployment-owned): that amendment governs the *current* topology and its
principle survives this one intact — the kernel ships schema and empty
defaults, the deployment decides, the four-layer guard stands. What changes
is the decision *surface*: decision values migrate from HelmRelease values
to the per-env `AgentProfile` overlays in `harmostes-config` (dev decides
for dev, prod for prod — deployment-ownership preserved, mechanism
re-homed). The 10-25 strip line re-expresses in the target topology as:
*shape* lives in template repositories, *decision values* live in the
configuration tier. The L1 kernel boundary guard retargets with the fields
it guards; previews continue to validate kernel code with inline values
(10-25 §5) while config PRs gain their own live-preview posture. Until a
surface migrates, the 10-25 contract remains operative for it.

---

## Amendment (2026-10-26) — the three-tier split

Owner ruling after a full design review (the grilling session of 2026-10-21;
donor evidence: kestra's blueprints repo, windmill's sync model, temporal's
read/operate console). The kernel carries **Go orchestration logic and the
harness integration seam — nothing else**. Content moves to where it is
*owned*, by a simple test: **if the answer changes when you move the cluster
to a different domain, it belongs to the infrastructure repo (k8s-config);
if it changes when you change how the agent thinks or what it runs, it
belongs to the configuration tier.**

### The three tiers

1. **Kernel (`harmostes`, Go, minimal).** Controller/worker/gate/graph,
   Attempt ledger, UI, CRDs, the reduced chart (deployment-only: binaries,
   Dapr attach, RBAC, CRDs, toolchain baseline), and `internal/piargs` —
   the *seam* that configures a harness, not any harness content. Zero
   TypeScript. The vendored `extensions/` tree (sol-pi checkout included)
   and all extensions leave; the worker image keeps only the deterministic
   plugin trio (`noop`, `git-push`, `rig-emit`) plus the documented
   **toolchain baseline** (git, jq, yq, `fj`, python3) that template plugins
   may depend on.
2. **Configuration (`harmostes-config`, new, GitHub).** The agentic
   configuration, Flux-git delivered, base + `overlays/{dev,prod}`:
   `AgentProfile` CRs (per env), workflow **instances**, fork *definitions*
   (per-project data), the canonical `plugins/lib`, fleet-level agentic
   policy. ConnectionProfiles and ExternalSecrets stay in k8s-config —
   they are environment plumbing, not agent intent.
3. **Template repositories, one per archetype**
   (`harmostes-template-{fork-maintenance,pr-review,wiki-lint,noop}`).
   Fully self-contained: the WorkflowTemplate CR, its task text, its
   template-private plugin payload, its tests (existing Go test harnesses
   move as test-only `go.mod` — harness is not product), and its
   template-authored TypeScript extensions (npm-published from the same
   repo). The kernel chart ends carrying **zero** templates.

### Supersessions

- **Decision 1** (plugins as built-ins): holds for the deterministic trio
  only. Domain plugins (`workspace`, `pr-review`, `post-review`,
  `fork-sync`) move into their template repos; the ConfigMap mount — the
  legacy escape hatch — becomes the primary delivery for template-owned
  plugins via a namespace-wide aggregated `/plugins` mount.
- **Decisions 2–3** (templates and task prompts as chart values):
  superseded — they live in template repos.
- **Decision 4** (fork engine in chart): superseded — the engine, checks,
  hooks, and skill move to `harmostes-template-fork-maintenance`; the defs
  move to `harmostes-config`. The 2026-10-21 skill-sync ruling (chart as
  canonical for the agents-repo copy) is superseded with it: canonical
  becomes the template repo.
- **Decision 5** (credentials as deployment values): unchanged — and now
  reads as an instance of the tier test above.

### The contracts

- **Delivery.** Structure (CRs, instances, shell plugins, task text) moves
  by Flux-git manifests — one GitRepository per config/template repo,
  promotion = git ref pins; TS moves by **npm packages** (the sol-pi
  ecosystem's own model), exact versions + integrity hashes, no ranges.
  CRDs stay kernel-owned, installed by the deployment tier (unchanged
  best practice).
- **AgentProfile CRD** (namespaced, one per env): `harness.runtime` (pi@
  version + integrity — sol-pi is an *extension*, not the runtime),
  universal `extensions[]`, `models` (time windows moved here — template
  pins must serve dev and prod alike, and #502 fixed windows as
  per-deployment), `skills: {repo, rev}` (content stays in `tibrezus/agents`;
  the pin moves here), `compatibility: kernel >=X`.
- **Materialization.** Per-attempt, **universal ⊕ template-delta**: the
  worker composes the extension set at run start, stamps it into the
  attempt Job, whose init container materializes it into the attempt's
  volume; piargs consumes paths. Installs **fail loud** with a named cause
  (the #504 rule); a template whose `compatibility` excludes the running
  kernel is refused loudly at reconcile.
- **Write path.** The #420 MR-bridge retargets at the template's own repo
  (`spec.source: {forge, repo, path}` on the Template CR — templates are
  self-describing); landings reach the history recorder via the existing
  webhook fabric (Flux GitRepository events → `/webhook`, HMAC), capturing
  bridge-mediated and human edits alike. The splice's losslessness re-pins
  against the template CR file.
- **Conformance.** The kernel publishes releases only. Each consumer repo
  pins a kernel release and validates against the real apiserver
  (envtest/kind dry-run); config CI gates kustomize-build, multi-doc YAML
  parses, pin resolvability, instance↔template coherence. The apiserver is
  the conformance suite.
- **Previews.** The ephemeral-before-merge doctrine extends to every repo
  class: one RSIP per repo, namespace-collation-safe env names
  (`harmostes-tpl-<name>-pr<id>`, `harmostes-cfg-pr<id>`); template PRs
  preview via the fixture world with their own template loaded; config PRs
  preview as a live namespace (real runs against the PR's AgentProfile).
- **Skills.** Content stays in `tibrezus/agents` (an agent-generic asset);
  the sync contract survives with the pin relocated into AgentProfile.

### Migration

Phased, **inert-by-default all the way down** — every kernel enabler lands
dormant, content moves only after its consuming machinery is live, the
kernel honors both config modes (values-carried and CR-carried) until the
last content leaves, and **every phase is verified on the harmostes-dev
environment before its prod overlay flips**. Order: kernel enablers →
`harmostes-config` bootstrap → template repos (fork-maintenance first —
most self-contained; pr-review second — hottest traffic; wiki-lint, noop
last) → k8s-config shrink → decommission (vendored sol-pi, `extensions/`,
chart content, old bridge target) → doc-layer reconciliation in the same
PRs (CONTEXT.md vocabulary, How-Harmostes-Works, skills). The work is
tracked as the `three-tier-migration` issue series on Harmostes/harmostes.

---

## Amendment (2026-10-29) — phase 4 complete: the chart ships platform only

The migration's terminal state, landed and live on both environments:

- **Every WorkflowTemplate ships from its own repo** (`Harmostes/harmostes-template-{fork-maintenance,pr-review,wiki-lint,noop}`), wired by per-env Flux Kustomizations. The chart renders ZERO templates by construction (`workflow-templates.yaml` and the task-text ConfigMap deleted, v1.9.4) — not by null keys, which remain only as documented ≤1.9.3 transition compatibility.
- **The fork-maintenance engine** (scripts/checks/hooks/skill) ships from its template repo; the fork DEFS (per-env data) from the config tier (`harmostes-config/overlays/{dev,prod}`). The chart renders only the consumer side (pool mounts, `HARMOSTES_EXTRA_CONFIGMAP_MOUNTS`, the resolver). `forkMaintenance.payload: chart` fails the render naming the removal and the new home (#504).
- **Decisions live in the three-tier surfaces**: the AgentProfile (model windows, config tier) resolves models; per-env tuning rides delivery patches (the k8s-config strategic merge — the owner's `tune/thinking-low` directive landed through it 30 minutes after the flip); decision-field presence is the DELIVERY's contract, not the chart's (the bare render succeeds with zero templates).
- **Contract guards moved with their subjects**: the task-text↔kernel-contract suite + pillar/skill parity run in the pr-review repo's CI (`task-contract` job, kernel at `KERNEL_TAG`); the engine suites + the go_test gate fixture in the fork-maintenance repo's `engine-contracts`; the chart's render assertions now pin ABSENCE (zero templates, zero task texts, zero engine ConfigMaps — a leftover render is the two-writer thrash class).
- **Known residual (deliberate)**: the Workflow INSTANCES stay in k8s-config. Moving them to the config tier would delete/recreate schedule-bearing CRs — the "fresh schedule workflow fires immediately" trap — for zero behavioral gain; the move needs a designed takeover (patch-apply before prune, or controller-side adoption) if ever wanted.

The 2026-10-25 configuration-contract amendment's PRINCIPLE (deployment decides) is retained; its MECHANISM (HelmRelease values deciding template fields) retired with the chart's template rendering.

## Amendment (2026-11-01) — the config tier consolidates into k8s-config

**The separate `harmostes-config` GitHub repo is retired; the config tier is a directory in k8s-config** (`platform/harmostes/config/overlays/{dev,prod}`). The 2026-10-26 split created a repo sized for a tier that never materialized — the migration's outcome was two AgentProfiles, four fork-def files, and one canary instance: deployment data, not product. The owner ruled (2026-10-31) on three grounds: configs are private (k8s-config already carries the prod model ids — nothing in the config tier is agent-read-from-repo; the rendered ConfigMaps are the runtime surface); the blast-radius objection is an engineering parameter, not a law (the config Kustomizations ARE the isolation boundary — a build failure fails harmostes' own reconciliation, nothing else); and kernel coupling is carried fine by Flux (CRDs single-source from the kernel at 2m; SSA validates every object; the envtest gate runs in k8s-config's own CI against pinned kernel CRDs).

**Mechanics — source swap, not content move.** The two Flux Kustomizations (`harmostes-config-dev`/`-prod`) kept their identity; only `sourceRef` (`harmostes-config` → `flux-system`) and `path` changed. Same manager, same prune set → zero object churn: all five managed objects carried identical uids across the swap (!349, live-verified), inventories byte-equal, content sha-verified against the retired repo's last applied revision (`8f99d91`). The retired GitRepository was deleted in a separate MR after both Kustomizations verified green on the new source — deleting it in the same MR would have opened a source-not-found window on the prod Kustomization while the 1h platform root caught up, and flux-health watches Kustomizations.

**Guard migration**: the envtest conformance harness re-homed to the KERNEL (
`tools/conformance`, v1.10.0) — the CRD owner owns its conformance prober,
and every consumer (k8s-config's `config-conformance` job over the config
overlays; each template repo's CI over its template.yaml + engine
ConfigMaps) already clones the kernel at a tag-pinned ref and `go run`s it
from that checkout. One home, no copies. The `render-conformance` job
retargeted in the same MR as the swap: its old assertions read
`values.workflowTemplates.pr-review.*`, dead keys since the phase-3 flips
(a loaded gun — the next `platform/harmostes/**` MR would have run it
red); it now asserts the decision surfaces the three-tier topology
actually uses. Re-homing the harness surfaced two latent defects in its
YAML parse gate (decode errors masquerading as EOF silently dropped
malformed trailing documents; comment-only docs never skipped) — both
now unit-pinned in the kernel.

**Residuals resolved**: the instances residual EVAPORATES — the Workflow instances were already in k8s-config, so config content and its instances now co-locate with no CR move and no fresh-schedule trap; the config-RSIP preview follow-up dies with the repo (k8s-config MR pipelines + the conformance job are the gate).

The tier table now reads: kernel (`Harmostes/harmostes`) · templates (one repo each) · **config + delivery (k8s-config)**.

### Amendment 2026-12-14 — templates: ONE repo (`Harmostes/templates`), one directory each (Harmostes#1073)

Owner ruling: `harmostes-template-` is redundant inside the Harmostes org — the four standalone template repos consolidate into **`Harmostes/templates`**, one directory each (`templates/{fork-maintenance,pr-review,wiki-lint,noop}`). The one-repo-each STRUCTURE survives at directory granularity: each dir carries its own `kustomization.yaml`, its own CI job set, its own kernel pins (per-template state — bump in the sync that makes the copy match), and its own `spec.source` (`path: templates/<name>/template.yaml` — the kernel's TemplateSource.path was designed for exactly this; the propose bridge reads/writes that file; the landing webhook annotates per-template and the recorders no-op for templates a push didn't touch).

Delivery: ONE Flux GitRepository (`harmostes-templates`) → four Kustomizations with **unchanged names** (the prune/ownership identity), `sourceRef` + `path` repointed — zero object churn (the harmostes-config source-swap playbook, verified live: ConfigMaps kept their creationTimestamps, the resolver's content-hash suffixes didn't move, decision patches intact). Four webhooks on the monorepo (one per template endpoint, same HMAC secret) armed the landing correlation for the first time on the production template home — the standalone repos never carried hooks.

Also purged: two junk paths a `git add -A` sweep had committed to the old fork-maintenance repo (`f`, `file:/`) — inert, not ported. The old repos are archived after soak; `tibrezus/agents`' skill prose retargeted (PR #157).

## See also

- [Deployment](./Deployment) — chart structure and values
- [Plugins](./Plugins) — distribution forms
- [Fork Maintenance](./Fork-Maintenance) — engine vs. definitions
- [Credential Management](./Credential-Management) — `values.credentials`
