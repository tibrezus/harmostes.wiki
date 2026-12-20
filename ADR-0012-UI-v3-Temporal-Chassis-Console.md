# ADR-0012 — UI v3: Temporal-Chassis Console with Schema-Driven Projections

## Status

Accepted (2026-09-12).

Supersedes: the **observe-only UI contract** (#290/#291, recorded in
`PRODUCT.md` principle 5 and [Web UI](./Web-UI)) and the **stale
UI-creation-invariant documentation** (the `harmostes` skill, the creation
section of [How Harmostes Works](./How-Harmostes-Works), and the
`platform/harmostes/kustomization.yaml` comment — all of which described UI
creation routes that #291 deleted). Amends none of ADR-0001–0011; builds on
ADR-0001 (graph-native CRs), ADR-0005 (canonical history), ADR-0011
(templates as chart values).

Implementation is gated on the ephemeral dev environment (milestone
`ui-v3`); every change lands and is exercised there before production.

**Execution-state & retry amendment (2026-09-20, harmostes#556):**
Decision 9 adds the execution-side contracts this ADR's projections rest
on: the Attempt ledger as the per-node ended/interrupted oracle, a
declarative transient-fault retry policy on nodes, and attempt surfacing
in the run graph's panel and waterfall.

**Ephemeral-environment amendment (2026-09-13, k8s-config#40/!179-183 +
harmostes#474):** preview environments are now **per-PR and automated** —
the rezus.cloud pattern from k8s-config
(`platform/harmostes/preview/`): a ResourceSetInputProvider watches
kernel PRs, and every PR labeled **`preview`** (not `preview-ready` —
that label is the Review-Ready Gate's trigger on the kernel repo)
provisions `harmostes-pr<id>`: one **KubeVela Application containing all
the elements** (valkey + the platform chart via the vendored fluxcd-addon
`helm` component, rendering the PR's chart from the repo at the PR SHA
with the PR's images from the kernel's preview-artifacts workflow). The
2026-09-11 finding stands and is now scoped precisely: a vela RAW
component wrapping a Flux HelmRelease is forbidden (two lifecycle owners;
teardown wedge, verified live) — the sanctioned form is the first-class
`helm` component, where vela's resource tracker owns the emitted Flux
objects and helm-controller renders; the failed-install teardown path is
a pinned acceptance probe (deleting the app mid-failure unwinds in under
a second). helm installs `chart/crds` on install only, so previews never
clobber the cluster's CRDs; CRD-changing PRs reach full fidelity after
they land on main. `harmostes-dev` remains the standing manual
environment (Flux root) alongside the preview fleet.

**Preview teardown amendment (2026-11-29, harmostes#969 + k8s-config
!384/!390):** the sanctioned preview form is the **fleet pattern — plain
ResourceSet-owned objects, no KubeVela wrapper** (valkey
Deployment/Service + a flux-system GitRepository pinned to the PR SHA +
the HelmRelease). The 2026-09-13 amendment's first-class `helm` component
is retired: its emitted HelmRelease sat OUTSIDE the ResourceSet
inventory, so GC deleted Application + Namespace in one native batch and
the teardown depended on vela's tracker racing the namespace controller.
The vendored fluxcd-addon ComponentDefinition is deleted (no other
cluster consumer).

**The actual wedge (proven by goroutine dump, same issue):** the fleet
flip alone did not fix teardown — every close still burned exactly
`spec.timeout` (10m) before self-healing. The chart renders its own
Namespace unconditionally, so helm v4's uninstall (StatusWatcherStrategy)
waited for EVERY manifest object to be deleted — including the namespace
the HelmRelease lives in. Circular wait: the ns cannot terminate until
the HR inside it is gone; the HR's finalizer is only removed after the
uninstall returns; the uninstall waits on the ns. Three live
reproductions, each exiting at deletion+10m01s with the namespace as the
only surviving manifest object. Fix, in two layers: (1) the kernel chart's
Namespace carries `helm.sh/resource-policy: keep` (#975 → PR #984, chart
1.11.23), which helm's uninstall filters out of the delete/wait list and its
upgrade prune skips (the prune reads the LIVE annotation); (2) the preview
ResourceSet renders the Namespace and the chart does NOT (`namespaceCreate:
false`) — one lifecycle owner. `spec.uninstall.disableWait: true` remains as a
belt-and-suspenders. Live acceptance: helm-owned preview GC 289s; single-owner
preview GC 157s with uninstall completing 1s after the HR deletion (RSIP poll
dominates the rest). The fleet charts (rezuscloud/rhesadox) never rendered a
namespace; the harmostes chart now gates it (#975). A second audit finding:
the same-name chart Namespace also overwrote the ResourceSet's labels
(`managed-by: Helm`, `instance: harmostes`) — proof of the double writer,
fixed by the gate. The earlier "helm-controller never reconciles
an HR in a Terminating namespace" reading was WRONG (the deletion
reconcile runs; it blocks inside the uninstall wait), as was "the
finalizer is never cleared" (it clears at the timeout). The
2026-09-11 double-lifecycle-owner finding still stands for the wrapper
question: for previews, ANY vela wrapper around Flux objects is
forbidden — the ResourceSet inventory is the single lifecycle owner.

## Context

The v2 console observes well — wall, runs spine, run detail with live
position, waterfall, sessions — but three gaps remain, verified against the
tree on 2026-09-11:

1. **Workflow authoring does not live in the product.** The original GitOps
   creation path was dismantled (owner-less workflows invisible in the UI),
   then #291 pruned all UI write surfaces — leaving no creation path at all.
   The interim answer re-adopted thin instances into GitOps (owner-labeled
   Workflow CRs in k8s-config, after the #348 live-drift incident): creation
   works again, but through MRs — workflows are not authorable, editable, or
   operable in the UI itself, and stale doc layers (the skill, the
   creation-invariant texts) describe UI routes that no longer exist.
2. **Workflows are not properly represented.** Thin instances render the
   merged template shape read-only; there is no definition view, no
   revision history, no diffing, no editing surface for the graph.
3. **Execution history is ledger-shaped, not timeline-shaped.** The Attempt
   CR is canonical (ADR-0005) but the UI renders derived aggregates
   (waterfall, cards), not the append-only event stream a debugger wants.

Four orchestrators were analyzed as pattern donors (operator comparison
workspace, 2026-09-10 checkouts):

| Donor | Pattern taken | Provenance |
|---|---|---|
| Temporal | Console chassis: list schema, filter tabs, typed states; **Event History** as the execution debugger; input/output display | `temporalio/temporal` (UI patterns; history service event model) |
| Kestra | **Workflow Code view**: Monaco + monaco-yaml editor with schema completion; topology as projection of the YAML; flow revisions | `kestra/ui` (`monaco-yaml`, `components/executions/Topology.vue`, `flows/FlowRevisions.vue`) |
| Windmill | Typed node-inspector **forms**; **graph diff between revisions**; git-sync bridge for definitions; approvals | `windmill/frontend` (`FlowGraphDiffViewer.svelte`, step settings, `wmill sync`) |
| Conductor | Definition **version switcher**; **run-with-inputs** form | `conductor/ui-next` (version switching, execution input forms) |

## Decision

**One document, one schema, many projections — no canvas.**

1. **Chassis stays Temporal-style.** The v2 operations console
   ([UI Design System](./UI-Design-System), `DESIGN.md` tokens) remains the
   shell: tables, chips, failed-first, one state vocabulary, density. Every
   new list view follows the existing implementation contract. The retro
   RezusCloud aesthetic is unchanged.

2. **The WorkflowTemplate CR YAML is the canonical authoring document; the
   CRD OpenAPI schema is the single schema.** One schema drives three
   projections: (a) `monaco-yaml` completion/validation in the Workflow
   Code view, (b) the topology projection's node palette and edge rules,
   (c) typed forms (instance scope from `spec.scope`, node params in the
   inspector). The schema is served to the browser from the cluster's CRDs
   (`GET /api/schema`), never hand-written in the frontend.

3. **Template authoring is the Workflow Code view (Kestra pattern), not a
   canvas.** Monaco + monaco-yaml island; the YAML is the review artifact.
   The topology projection is **read-only and auto-layouted** — it renders
   `internal/graph` output, which already exists for the run graph.
   Revision diffs render as graph diffs (Windmill pattern: two auto-layouts
   with diff classes) plus YAML diffs. A drag-drop canvas island
   (svelte-flow) is explicitly deferred: it becomes warranted only if
   template graphs grow past ~8 nodes with real fan-out — the projection
   architecture makes it an addable island, not a rewrite.

   *Mechanism amendment (#417, implemented):* this ADR named "dagre over the
   existing Cytoscape asset" on the assumption the SPA's vendored Cytoscape
   carried over — the console rewrite (#413) removed it. The topology
   instead **extends the run graph's own server-side SVG renderer** (one
   layered-layout engine, two paint jobs); the revision diff projects both
   revisions onto one union layout with delta classes. Same intent, one
   fewer renderer, zero client JS. Cytoscape is deferred together with the
   canvas.
   not a rewrite.

   *Card amendment (#541, implemented):* the projections carry workflow
   semantics ON the canvas as **identity cards** (224×92: type chip,
   headline, up to two fact lines — the model/skill/fix-loop of the agent,
   the gate plugin, the prepare's detect mode). Facts derive from the
   compiled `NodeSpec` itself (with the resolved spec as fallback for
   hand-written explicit graphs) so the run graph and topology can never
   disagree about what a node IS. Full config stays behind the click —
   the run graph's panel gains definition rows (plus the run's
   window-resolved model from session metadata), the topology keeps its
   inspector. The workflow's source joins the canvas as a **virtual
   trigger node** (UI projection only — cause, not step; the kernel never
   sees it) with a dashed cause-edge. Still no canvas library: the
   deferral clause stands — this is paint, not layout.

4. **Execution gets an Event Timeline view (Temporal pattern).** Per
   Attempt: an append-only event stream projected from the canonical
   ledger — trigger, dispatch, node started/completed (envelope summary),
   gate evaluation with stderr feedback, claim trust transitions, evidence
   references, supersede/cancel. No new storage: the ledger (ADR-0005)
   stays the truth; SSE wakes re-renders; reload equals live (design
   principle 10 preserved).

   *Amended (#533, 2026-09-19): the tabs are gone. The run detail composes
   Temporal's reading lesson — **Workflow Code and Event Timeline side by
   side** in a dual-pane band under the header: the code pane mounts the
   Monaco island read-only with the run's RESOLVED workflow document
   (instance overlaid on template defaults — the exact shape the worker
   compiled, `workflowYAMLOf`), the timeline pane is server-rendered on
   first paint and converges by SSE with scroll preserved across swaps.
   The graph (harmostes' native live-position projection — Temporal has no
   analogue) follows as its own section below. The tab hooks
   (`graph-tab`, `event-timeline-tab`) died with the tabs; the registry
   carries the band hooks.*

5. **The creation/change model is restored — deliberately.** The UI writes
   **thin Workflow CRs** with server-set owner stamping (the
   `StampOwnerLabel` pattern; the four load-bearing pieces from the skill's
   contract: creation routes, owner stamping, template resolution, read-path
   resolution + RBAC). The #291-deleted `internal/rbac` and
   `ui-rbac-configmap.yaml` are design input, not code to resurrect
   blindly. **Templates are never mutated in-cluster**: post-ADR-0011 they
   are chart values; the UI composes the MR against their git source
   (Windmill git-sync pattern) and Flux/chart reconciliation remains the
   shape's source of truth. The GitOps instance files
   (`k8s-config/platform/harmostes/workflow-instances-*.yaml`) are retired
   by the run-with-inputs issue when UI creation ships. Instances: UI-only
   creation, owner-scoped visibility — the ownership coupling invariant
   returns.

   **MR bridge amendments (with #446/#448/#451, live-verified):** the bridge
   (`POST /templates/{name}/propose`) resolves the per-environment source as
   "the values file this HelmRelease draws `workflowTemplates` from" (dev =
   kernel `chart/values.yaml`). The commit is a **byte-range splice**: the
   parse tree only LOCATES the entry (yaml.v3 nodes carry `Line`); the file
   is edited as text because a tree re-marshal is lossy (it drops blank
   lines, squeezes comment padding, collapses block scalars — caught live).
   Everything outside the edited entry survives byte-for-byte; the entry
   itself is rewritten in the editor's canonical sparse form, so entry-
   internal YAML comments do not survive a UI edit (they are not part of the
   document model — the loss is visible in the git diff for review). New
   specs prune zero-value leaves (`enabled: false` survives — the tri-state
   is meaningful); old/new sides canonicalize identically, so semantic
   no-ops are named 400s. Revisions are no longer hand-stamped: the
   **controller history recorder** appends a revision whenever Flux delivers
   a spec change (bounded window of 5, spec-compare loop guard), and the UI
   reader applies the same head-check (a reconciled annotation already ends
   with the live spec — appending unconditionally duplicates the head).
   The UI SA's `workflowtemplates` verbs stay exactly `{get, list}` — the
   rendered-RBAC gate audits that shape.

   **Test-tier amendment (with #451/#453, closing #421):** the two tiers
   stay coherent through one registry — every hook the E2E tier uses is a
   `data-testid` defined in a template (the template is the source of
   truth; the registry lives in DESIGN.md and hook renames are code
   changes), plus the island's two extra surfaces (`data-island-state`,
   the `window.harmostesCodeIsland` handle). The fixture world has no Dapr
   sidecar and no store writer, so its `POST /dapr/events` ingress — the
   same cloud-event route production's daprd posts — also **grows the
   fake timeline store** (ingest before the hub wake, so the SSE
   re-render sees the row). This is fixture-only middleware: production
   mounts bare `Routes()` and the fixture world's data never exists
   there. It is what let the E2E tier prove real SSE convergence on the
   Event Timeline: inject through the production ingress → row lands →
   pane updates in place, sentinel intact. The fixture world also loads
   the REAL chart artifacts — CRDs via `crdwalk.LoadSchema` and the
   `pr-review` template straight from `chart/values.yaml` — so the e2e
   tier validates against exactly what dev runs, by construction rather
   than by a lockstep helper (#436).

6. **Frontend architecture: HTMX console + islands.** The server-rendered
   console is unchanged; interactivity arrives as isolated islands —
   Monaco (Workflow Code), Alpine.js for local glue state. Islands are
   vendored as committed artifacts (Monaco: one small esbuild bundle,
   decided per implementation issue — see DESIGN.md "Third-party Assets");
   the topology projection needs no island at all (server-side SVG, #417).
   No SPA rewrite. The `data-testid` contract, the fixture world (extended
   with multi-revision templates and lifecycle events), and both test
   tiers (goquery + Playwright) govern the islands like any DOM.

7. **Run-with-inputs (Conductor pattern) is the instance surface.** The
   creation form renders from the template's declared `spec.scope`;
   submission creates the thin CR, stamps the owner, and offers Trigger.
   A version switcher on templates selects which revision the form and
   topology render.

8. **Dev-first rollout.** Every change in this ADR deploys to and is
   exercised on the ephemeral dev environment (KubeVela Application +
   Flux, `harmostes-dev` namespace, isolated Valkey) before production;
   production remains pinned per
   [How-to-Pin-Prod-to-a-Stable-Image](./How-to-Pin-Prod-to-a-Stable-Image)
   until promoted.

9. **Execution-state validation and transient-fault retry are kernel
   contracts surfaced through the projections (#556).** The Attempt
   ledger already validates step completion: each node's envelope is
   upserted onto the Attempt as it completes (`WithOnNodeResult` →
   `attempt.UpsertNodeResult`), `ok | skipped | failed` is the terminal
   vocabulary, and a crashed run leaves an honest `running` record with
   envelopes that stop at the last completed node — **absence of a
   terminal envelope IS the interrupted signal**, and the live-position,
   waterfall, and Event Timeline projections render it with no new
   storage. What was missing is the retry half: a transient external
   fault (git-host 502, registry hiccup) failed the node and the run,
   and recovery waited for the next external event. The answer is
   declarative, mechanical, and bounded:

   - **Policy is CRD data**: `spec.graph.nodes[].retry` (`maxAttempts`,
     `initialDelay`, `maxDelay`) — inert by default (no field, no
     retry), carried by templates and inherited through `templateRef`
     resolution like every other spec field. Failure handling remains
     graph topology (`when: failed` edges, ADR-0001); retry is a
     scheduling wrapper that runs BEFORE failure routing and folds into
     it on budget exhaustion.
   - **Classification is the plugin exit-code contract, never
     interpretation**: sysexits `EX_TEMPFAIL` (75) and `EX_UNAVAILABLE`
     (69) mark a plugin failure transient; everything else — including
     node timeouts and executor errors — is terminal. The kernel maps
     exit codes to a flag mechanically; it never parses stderr text.
     LLM failures stay governed by the #504 loud-failure contract; a
     declared retry on an agent node is the template author's explicit,
     bounded bet, not a kernel heuristic.
   - **The projections surface attempts, not mechanics**: the envelope
     carries `attempt` (>1 = the kernel retried a transient failure);
     the run graph's panel gains an Attempts row and the waterfall's
     segment titles name retries. Each retry emits a `node.retry`
     timeline event, so the Event Timeline tells the backoff story.
     The manual retry path is unchanged: trigger-run (the dead-letter
     event was designed for that button).

   Pattern donor: Temporal's server-side RetryPolicy (`temporal/server`
   `service/history/workflow/retry.go` — exponential backoff, max
   attempts, retryability classification), with three deliberate
   differences: retry state lives in the RUN (one Job, single writer —
   no server timers at this scale); classification is a script contract
   rather than an error-type taxonomy; and budgets are seconds-capped
   because long waits belong to the cross-run re-arm (claims,
   schedules) — not to a sleeping pod holding its claim slot.

## Consequences

**Positive.** Authoring without a second editing grammar; schema
single-sourced from CRDs (completion, palette, and forms cannot diverge);
the Event Timeline is a projection of existing storage; the creation
invariant is restorable with known load-bearing pieces; the no-JS-build
property survives except for one vendored island; all donors are cited so
reviewers can trace provenance.

**Costs and risks.** Monaco's weight (vendor or single bundle — bounded,
one island); write-path RBAC must be rebuilt deliberately with tests at
both tiers; YAML⇄form round-trips need CI diff-tests (structured edits
server-side, never text diffs); the stale doc layers (skill,
`PRODUCT.md`, k8s-config comment) must be reconciled in the same PRs that
make them true, not before.

**Rejected alternatives.** Windmill's canvas-first builder (second editing
grammar, lossy bidirectional-transform risk, shapes too shallow to pay for
it); a Svelte/React SPA rewrite (abandons the HTMX console and its test
tiers); Temporal's workflow-as-code execution model (contradicts ADR-0001
CRD model, GitOps, and template/instance separation — the YAML *is* the
"workflow code" experience in a declarative platform); fat instances and
Go-side archetype catalogs (previously rejected, remain rejected).

**Milestone.** Implemented as milestone `ui-v3` (GitHub,
`Harmostes/harmostes`): dev environment first, then doc reconciliation,
schema endpoint + write-path foundations, Event Timeline (read-only value
first), Workflow Code editor, topology + graph diff, run-with-inputs,
inspector + versioning, MR round-trip bridge, test-tier extension.


## Amendment (2026-12-13) — canvas template authoring (grilling session, owner-confirmed)

Template authoring gains a **visual canvas** — and this amendment fixes its
relationship to the chassis so the §3/§6 deferral is not misread. The donor
study (kestra `e2e3400275`, windmill `77575c878b`, conductor `fb3504f3b` —
read at current upstream) found a 3/3 convergent pattern: **no donor converts
diagrams to definitions.** The YAML/JSON document is the source of truth; the
canvas is a view + edit-affordance layer that is always *derived from* the
document; edits write back through the document's own machinery.

**Decision (six branches, each owner-confirmed):**

1. **Visual editor** (React Flow-class), not a text-diagram DSL compile;
   LikeC4 ruled out (architecture semantics, not control flow). The YAML
   editor stays — the canvas is an alternative surface, not a replacement.
2. **The Canvas is a projection that edits the canonical Document**
   (`template.yaml` in the templates monorepo), with **per-field Ownership
   Boundaries** (CONTEXT.md): it writes only what it models; everything else
   round-trips verbatim (the #459/#810 splice discipline). **No sidecar, no
   persisted layout** — the CR stores nothing for the canvas's benefit. Saving
   rides the existing propose flow; there is no compiler.
3. **The splice evolves to per-path goyaml.Node patches** (kestra-style
   minimal diffs) replacing the whole-spec splice whose reorder noise was
   observed live (templates#3). The document-mode round-trip guard (#1074)
   is the correctness baseline.
4. **Payload files are first-class authoring surfaces** — the canvas edits the
   repo's plugin payload files (Python included). **No inline-code node kind**:
   payloads stay named, referenced, CI-gated files (ADR-0011's
   payload-out-of-CR discipline). Requires the MR bridge to grow a multi-file
   commit (one tree-commit per proposal).
5. **Full-fidelity panels**: every spec field is modeled in exactly one
   inspector surface, schema-driven from `/api/schema` (the #419 machinery).
   Monaco remains the raw view. Draw-time validation = schema diagnostics;
   save-gate = `CompileTemplate`.
6. **Embedded console island** — `@xyflow/react` + dagre as a third committed
   esbuild bundle (the #416 precedent; pinned regen path in `tools/`).
   **v1 = edit-existing**; new-template creation is a follow-up arc
   preconditioned on collapsing the per-template Flux Kustomizations into one
   root (the blocker is two-repo delivery wiring, not the canvas).

**Relationship to the deferral (§3/§6):** the run graph STAYS the custom SVG
renderer — one layout engine, two paint jobs; that deferral stands. The editor
canvas is an AUTHORING surface (ports, dragging, connection validation,
inspector wiring) — a different component with different requirements. Terms:
**Canvas** and **Ownership Boundary** (CONTEXT.md).

**Rejected:** one-way diagram→CR compile (a second, immediately-stale source
of truth); inline code in the CR (breaks payload-out-of-CR and CI gating of
payload code — the #504 class in a new hat); a standalone authoring tool
(fragments the surface; all donors embed); bpmn-js as the primary model
(BPMN semantics ≠ typed pipeline); hand-curated panel subsets (duplicates the
form generator, leaves Monaco-only fields the canvas can silently clobber).

## Amendment (2026-12-14) — the fast loop: test via throwaway CR, save via the MR bridge (owner ruling)

The 2026-12-13 amendment's branch 6 precondition (root Flux delivery) shipped
(slices 5a, k8s-config !420/!421), so new-template authoring is unblocked.
The owner then fixed the **latency question** that a git-loop save raises for
an interactive editor:

- **Test = instant throwaway Workflow CR on the running cluster.** The edited
  document (LOCAL editor state — not the saved template) becomes a
  owner-stamped, inert-by-default Workflow via the existing UI creation routes
  (#413) + lifecycle verbs trigger/delete (#418); the run streams onto the
  canvas via the existing SSE overlay; the CR is deleted after. No kernel
  change required — the ruling wires existing seams.
- **Save = the existing MR-bridge git loop, minutes-latency ACCEPTED**, because
  that loop is the deployment. The editor's dirty state is local; nothing
  auto-saves.
- Donor cross-check: n8n always executes the SERVER copy (saves first if
  dirty, `useRunWorkflow.ts:130`); sim POSTs the live store snapshot without
  saving. Ours is strictly stronger than both — we test the local document
  without any implicit or required save.

**Donor recon (2026-12-14, four additional repos cloned shallow at HEAD:
n8n `cdce6304`, activepieces `dc9d3ac9`, node-red `1921877`, sim `e5d924cf`;
paths recorded in the thread's AGENTS.md donor matrix):**

- **Confirmed existing decisions**: ADR-0027 (canvas = projection) independently
  reached by n8n (Vue Flow holds zero domain state; document store is the sole
  truth; execution overlay is separate render data) and sim (three-store split:
  structure / param-values / execution — per-keystroke param edits never
  re-render the graph; document materializes only at save/run). Branch 2's
  ownership boundaries are the validated shape.
- **Pattern supply for the editing arc** (cite paths when borrowing): editing
  operations as serializable typed operations applied by one pure reducer
  (activepieces `flowOperations.apply`); cycle prevention by reachability
  living in the shared shape so client and compile gate cannot disagree (sim
  `wouldCreateCycle`) — CompileTemplate stays authority; delete with
  downstream re-link (n8n `connectAdjacentNodes`, activepieces splice);
  splice-on-wire insert, ghost quick-add, click-to-complete-wire (node-red
  `view.js`); undo as document snapshot-stack (our simplification of n8n's
  command pattern — our documents are small and specDiff already does the
  diffing).
- **New scope identified**: save-conflict handling. node-red's deploy model
  (content-hash rev echoed on save, 409 on mismatch, client-side three-way
  diff against an original baseline, merge-vs-overwrite,
  `runtime/lib/storage/index.js`, `runtime/lib/api/flows.js`,
  `ui/diff.js`, `ui/deploy.js`) maps 1:1 onto "template CR changed under the
  editor" — resourceVersion/landing-sha ↔ rev; `internal/ui/yamldiff.go` is
  the diff-engine seed. This lands with the save slice of the editing arc.
- **ANTI-PATTERNS on record** (do not adopt): connections keyed on mutable
  display names forcing transactional renames (n8n — ours re-keys deps via
  spec patches; do not grow expression cross-refs); regex reference remapping
  (activepieces, their own TODO admits breakage); parallel hand-synced edge
  indexes + an 8k-line canvas module (node-red); a 4k-line god component
  (sim) — extract interaction hooks from day one.
- **Explicitly still open** (not ruled, not decided): position persistence.
  Branch 2 says no persisted layout. sim persists positions in the document
  with auto-layout as a user-invoked action; the alternative here is a layout
  annotation (keeping the CR spec clean). The owner rules when the editing
  arc reaches it.

## Amendment (2026-12-16) — editing-arc scope + save-conflict contract (grilling session, owner-confirmed)

### Editing arc targets the Template shape only; wire authoring is rejected

The owner's model recap settles the scope: kernel = primitives; Template =
one problem's functional anatomy (fixed-shape prepare → agent → deploy);
Workflow = thin configuration carrying where it runs. Under that model the
user never authors raw kernel topology — arbitrary-edge drawing would bypass
the Template layer and break problem isolation. Therefore:

- **Wire-completion and cycle prevention are rejected scope** (node-red
  splice-on-wire, sim `wouldCreateCycle`), not deferred: without free-form
  topology there is nothing to wire and edges cannot cycle. Revisit only if
  explicit-graph (`spec.graph`) authoring ever becomes a product surface.
- The island never becomes an editor: no handles, no drag, no connect.
  CONTEXT.md's Canvas entry sharpened accordingly ("edges are derived,
  never drawn") and gained **Template** / **Template Document** entries.
- Editing = document mutations in the glue, through the Ownership Boundary.

### Save-conflict: stale-base detection, splice-as-merge, no manual three-way UI

Today's propose splices the user's edits into the file **fetched at propose
time** — a silent semantic merge with two hazards: upstream edits to the
same path lose silently; upstream deletions/renames of a patched path get
silently resurrected. The contract:

1. **Base Revision** — at editor load, the page records the forge blob SHA
   of each file it renders (template document + every payload file). The
   editor's document is a function of that base; the term enters
   CONTEXT.md.
2. Propose carries the base SHAs. Branch head unchanged → proceed as
   today. Any file moved → **409** naming the stale files, with a
   structured document diff (existing `yamldiff.go`) of current-vs-base.
3. The resolution offer is **Re-apply** (recompute the splice against the
   new file — the default and usually correct answer, since edits are
   path-addressed and semantic) and **Force** (apply anyway, accepting the
   silent merge). No manual merge mode: the Document is small, the splice
   is the merge engine, and a human-differs-three-ways UI would duplicate
   it badly.
4. Multi-file payload edits carry per-file bases; a conflict in any file
   fails the whole propose with per-file status — partial template commits
   are worse than a retry.
5. New-file propose inherits the check through its existing
   file-exists uniqueness leg.

Deliberate difference from the node-red donor: no client-side three-way
diff/merge — the per-path splice is our merge engine; we add detection and
transparency around it instead of a second, weaker one.

### Position persistence: the documented rule stands

The Canvas glossary entry (2026-12-13 session) already rules the canvas
"persists nothing of its own (no sidecar, no layout positions)" — the
2026-12-14 "explicitly still open" note above is rescinded as a
misreading. With a deterministic layout (dagre) over a fixed shape,
positions are stable across opens without persistence; persistence would
buy something only for free-form topology, which this amendment rejects.
Auto-layout remains engine-owned and automatic.

### Amendment addendum (2026-12-16, later same session) — provenance classes are AUDIENCES (owner-confirmed)

The cluster-native/repo-delivered split is not a delivery detail; it is an
authoring-audience split:

- **Cluster-native templates are human-driven.** Humans author through the
  UI (canvas, inspector, raw YAML); Save = CR write — instant, revisioned
  by the history recorder, functional immediately. Export to the template
  repository is the explicit promotion step; when Flux first delivers the
  exported file it ADOPTS the same-named CR (SSA — the !334 lesson, here
  intentional), flipping its class to repo-delivered with no hand-off
  migration.
- **Repo-delivered templates are agentic-driven.** Agents author and
  maintain these as code — they read `template.yaml`, payloads, and task
  texts natively and reason over them better than over a rendered graph.
  The live CR is Flux-owned; in-cluster CR edits are refused loudly,
  naming the owner. The MR-bridge propose (slices 1–4) stays as the human
  escape hatch for deployed templates; agents are the expected change
  driver.

The fast-loop ruling of 2026-12-14 ("save = the MR-bridge git loop, its
minutes-latency accepted") is **revoked for the human class**: the human
save path is the cluster write. The MR bridge remains exactly where it
belongs — export/promotion for humans, the change substrate for agents.

Undo resolves through the same split: the unsaved working document keeps
the client snapshot-stack (Q3); saved cluster-native state undoes by
reverting to a recorded revision — the `?rev=N` switcher machinery, no
new store. CONTEXT.md gained **Cluster-Native Template** /
**Repo-Delivered Template** and the Template entry now names both classes.

### Grill conclusion (2026-12-16, owner-confirmed) — the human/repo boundary

1. **Escape hatch retained.** Repo-delivered templates render as a view for
   humans; the slices-1–4 MR-bridge propose stays as the human escape hatch
   for deployed templates (precedent: the owner's own decision patches on
   deployed pr-review). Agents are the expected change driver; humans keep
   a tested path when they must act directly.
2. **Cluster-native-first creation.** New-file authoring always lands a
   cluster-native CR first — Save = CR write, test-loop available
   immediately, revisions recording from the first save. **Export is the
   sole UI path into the repository**, promoting a template that has
   actually run; the 5b propose route survives verbatim as Export's
   engine (same splice, uniqueness legs, bridge) and stops being a
   creation shortcut.
3. Cluster-native saves need no extra conflict machinery: the apiserver's
   resourceVersion optimistic concurrency rejects interleaved writes with
   a 409 the UI surfaces as reload-and-merge. Base Revision detection
   (Q2) governs the repo half only — export and escape-hatch proposes.
