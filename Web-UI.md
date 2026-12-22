# Web UI

> **Reference + How-to + Explanation + Tutorial** for the harmostes web
> interface (`harmostes-ui`) — v2 operations console (milestones ①–⑤ of
> #290) plus the ADR-0012 write path (milestone `ui-v3`).

The UI is a Go HTTP server (HTMX + server-side templates, no JavaScript
build) that renders the Canonical Orchestration History (ADR-0005): the
wall, the runs spine, and the workflow catalog. Creation is a sanctioned
surface (ADR-0012 §5): thin, owner-stamped, inert-by-default template
instances via `/workflows/new`; templates themselves are chart values and
are never mutated in-cluster. Its visual language is the v2 operations
cosole — see [UI Design System](./UI-Design-System).

---

## Explanation — the rendering principles

**The ledger is the truth; SSE is the speed.** Every page renders from the
Attempt CR's status ledger (`status.nodeResults`, `status.runs`). The SSE
streams (`/api/wall/events`, `/runs/{name}/graph/events`) wake the browser
when events arrive so re-renders are instant, but a re-render always
re-reads the ledger — the stream never determines state. A reload must
always show exactly what the live view shows (modulo milliseconds).

**The live position is derived, not reported.** On a run's graph, the node
that is running *right now* is computed: the first envelope-less,
non-external node in topological order while a RunRecord is `running`. It
pulses (`rg-pulse`). When the attempt settles, the ticker behind the stream
stops — an idle open tab costs nothing.

**Multi-tenancy is a label filter with an admin bypass.** Authentik's
proxy injects `X-Authentik-Username` on every request; the UI scopes all
queries by the `harmostes.dev/owner` label. No identity header ⇒ 401
(rendered as a sign-in page for browsers). Members of
`HARMOSTES_UI_ADMIN_GROUPS` (chart `ui.adminGroups`, default
`harmostes-admins`, Authentik-authoritative headers only) see across all
owner labels — the bypass exists because the label has churned
historically and ownerless automation CRs would otherwise be invisible to
everyone (#325). There are no write surfaces to authorize.

**Duration is measured once, at the source.** Each envelope carries
`durationMs` (executor-measured); the run-detail timing waterfall renders
wall-clock share from it. The field is part of the CRD schema and guarded
by the CRD-conformance test (a fake client cannot see CRD pruning; the API
server would zero unlisted fields in production).

---

## Reference — the surface

| Route | What it shows |
|---|---|
| `GET /` | **The wall** — live state read template → workflow → subject (#554): sections by owning template (`templateRef`; graph-native instances fall under "other workflows"), each workflow block carrying its compiled shape as a step-timing strip (widths ∝ the latest attempt's wall clock; pending nodes as slots; the run-detail waterfall's own state palette), subject rows (⟡ marks review-class) in a rowspan cell beside it, with latest-run link and agent usage metadata. SSE-rendered on every lifecycle event.  **Live selection (live is not history):** superseded never renders; verdicts linger 1h past last activity then Runs owns them; in-flight/queued/failed always show. The **Now** column names the executing node + elapsed on in-flight rows; Tokens are per-subject (the subject's own latest attempt envelope — queued rows show a dash).  **Header state tally** (kestra-style): `in flight N · queued N · failed N · verdict N` chips over the whole live selection, pre-budget. **Live tokens**: in-flight rows stream the executing run's usage (`↻ ↑in ↓out`, turns on hover) from the Attempt's Progress window (per-turn samples the agent harness publishes; 15m staleness bound — a crashed run shows a dash, not a lie).  |
| `GET /runs` | **Runs list** — attempts grouped by subject, all phases including `superseded`. (`/attempts` deep links redirect here.) |
| `GET /runs/{name}` | **Run detail** — the centerpiece: metadata, compiled graph with live position + pulse, per-step timing waterfall, hover panel per node (state, duration, attempts, summary, run, evidence), per-run logs (live pod stream while running; durable pi-session when terminal). Nodes whose kernel retried a transient failure (ADR-0012 §9: plugin exit 75/69 under the node's `retry` policy) surface the count in the panel's Attempts row and the waterfall's `retry ×N` title; the Event Timeline carries the `node.retry` backoff story. Layout: at ≥1100px the panel sits beside the graph (pinned 300px); below 1100px it stacks under the graph+waterfall and the waterfall takes the full width — the same stack point as the Workflow Code / Event Timeline duo. |
| `GET /runs/{name}/graph/events` | Run-graph SSE stream (`event: rungraph`, fragment swaps into the page; 15s convergence ticker, stops on settle). |
| `GET /workflows`, `GET /workflows/{name}` | **Workflow catalog + detail** — owner-scoped; the detail page carries the topology projection (#417) and the run controls (#418): Arm/Pause, Trigger run, Delete, state-appropriate to the instance. |
| `GET /workflows/new` | **Creation form** — the template catalog + the selected template's `spec.scope` fields + cadence (schedule/webhook). Created instances are thin, owner-stamped, and paused. |
| `POST /workflows`, `POST /workflows/{name}/enable|disable|trigger|delete` | The write surface (ADR-0012 §5/§7). Every route walks the same guard chain — write-capable identity, owner isolation (foreign = 404, existence not leaked) — and every outcome lands in `harmostes_ui_writes_total`. A trigger sets the `manual-`-prefixed wake annotation; the controller publishes the run and records triggerType `manual`. |
| `GET /templates`, `GET /templates/{name}` | WorkflowTemplate catalog; the detail page renders the topology projection + revision history. |
| `GET /templates/{name}/revisions` | **Revision graph diff** (#417) — two aligned panes over one union layout (added/removed/changed + ghosts) and a YAML diff pane. History is recorded by the controller's template-history recorder (#420) whenever Flux delivers a spec change — git lands, the CR records it. |
| `POST /templates/{name}/propose` | **MR bridge** (#420) — the island's current document becomes branch + commit + MR against the template's git source (byte-range splice: only the edited entry changes). Guard chain, typed validation, spec compile-check, semantic no-op rejection; forge token is server-env only. |
| `POST /api/inspect` | **Node inspector transform** (#419) — whitelisted typed paths applied to the caller's document (YAML in, YAML out, no text diffs). Stateless: the working document lives in the Workflow Code island; the version switcher (`?rev=`) drives every template-detail projection from the selected revision. Persistence is the MR-bridge's (#420). |
| `GET /architecture` | **Code-graph landing** — one row per ingested revision (scope, identity stamp, revision, entity/edge counts) with the **staleness chip**: served `<sha12>` · latest ingested `<sha12>` (+ age) · the watching code-graph workflow's state (`pending trigger <rev>`, `last attempt failed`, disabled, watching, or `no workflow watches this repo`; `workflow state unavailable …` when the cluster half is unreachable). A corrupt/unreadable scope degrades per row (`unreadable`) — never a healthy-looking legacy row. Wiki scopes never appear here (they live on `/knowledge`). |
| `GET /architecture/{scope}` | **One code graph** — identity stamp, revision, the same staleness chip, the kind censuses (entity kinds + edge kinds, plus the `unresolved (parked)` row when the scope holds parked edges), the matched-route map, the **path entry** (from/to form) and entity search over the shared search DSL (`kind:` `path:` `language:` `generated:`; malformed filters state the error on the page). |
| `GET /architecture/{scope}/path?from=&to=` | **Path view** — the shortest directed path between two entities over the stored relations (the ops `path` op, no client-side graph library): an ordered step list with each hop's edge kind and both endpoints as `file:line` pointers linking the dossiers. No path renders the honest empty state carrying the ops note that names the kinds searched. The entity dossier carries the same form with `from` pre-filled. |
| `GET /metrics` | Prometheus endpoint (unauthenticated — in-cluster scraper): `harmostes_ui_writes_total{action,result}` among others. |
| `GET /healthz` | Liveness (unauthenticated — kubelet probes). |
| `GET /dapr/subscribe`, `POST /dapr/events` | DAPR ingress (unauthenticated — daprd is a trusted in-pod sidecar). Events wake the SSE streams. |

Phases you will see on attempts: `reconciling` (in progress) → `validated`
/ `failed` / `superseded`.

The DOM carries a test contract: `data-testid` hooks (`wall-card`,
`wall-card-title`, `run-link`, `graph-node`, `timing-lane`) are load-bearing
— both test tiers assert through them, so renaming a hook is a code change,
not a style tweak.

---

## Read vs write identity (the asymmetry is deliberate)

Identity flows in two tiers, and privilege flows only in one. **Authentik
headers** (`X-Authentik-*`, set by the outpost after real authentication) are
authoritative: they may read AND write. The **`X-Forwarded-*` fallbacks**
(oauth2-proxy-style, and any direct client) are client-suppliable: they may
read — browsing is harmless, every list is owner-filtered anyway — but they
can never write. `mayWrite` fails them closed, dev identities write only on
servers explicitly started with dev writes enabled (never in production
values), and the owner label is stamped server-side from the session, never
from a form field. Net: a forged header can look, but cannot touch. Writes
are additionally CSRF-guarded (same-origin check) and counted
(`harmostes_ui_writes_total`), so rejections are visible in aggregate, not
just in logs.

---

## How-to — run and test the UI

**Local development, zero setup** (no cluster, no Authentik):

```bash
go run ./cmd/harmostes-ui -fixture
# → http://localhost:8083 — a deterministic synthetic world, identity
#   injected as the fixture dev user. Everything a real session shows:
#   wall, runs incl. a mid-flight attempt with live position, waterfall,
#   workflows. See internal/ui/fixture/world.yaml for the world (it doubles
#   as Workflow CR tutorial material).
```

**Against a real cluster:** deploy the chart (the UI deployment exists) or
point `--kubeconfig` at a cluster; identity comes from Authentik headers —
for a bare local run you can send `X-Harmostes-Dev-User: <owner>` yourself.

**Test tiers** (`make test-ui`):

```bash
# Tier 1 — goquery component tests (fast tier, runs in go test ./...):
#   the fixture world through the real Routes(), structural assertions on
#   the data-testid contract.
go test ./internal/ui/... -run 'TestComponent|TestFixture'

# Tier 2 — Playwright E2E (blocking; needs node + one-time browser install):
cd e2e && npx playwright install chromium
npx playwright test
```

The E2E suite boots the fixture UI itself and covers the wall answer, the
runs spine, the waterfall proportions, the live position, and — the spine —
a lifecycle event injected through `/dapr/events` reaching an open wall
over SSE without reload.

---

## Tutorial — five minutes with the fixture world

1. `go run ./cmd/harmostes-ui -fixture` and open the wall. Four subject
   rows under two sections: **pr-review** (the template-backed instance)
   and **other workflows** (the graph-native ones). Each workflow block
   shows its step-timing strip — the demo review's strip paints the live
   attempt (prepare green, agent in flight, gate/deploy pending). Three
   review subjects (⟡) and one deterministic subject; one review card is
   mid-flight.
2. Click into the mid-flight run (`attempt-pr-review-demo-43c2`). The
   graph shows `prepare` settled, `agent` pulsing (the live position),
   `gate`/`deploy` pending. The waterfall — if present — only shows
   settled work.
3. Open the terminal run (`attempt-pr-review-demo-42a1`). All four nodes
   settled; the waterfall shows five lanes (queue+pod + four nodes) with
   the 13-minute agent bar visibly dominant. Hover a node: the panel
   shows its state, duration, and run.
4. Without reloading, from another terminal inject an event exactly the
   way daprd would:

   ```bash
   curl -s -X POST localhost:8083/dapr/events -H 'Content-Type: application/json' -d '{
     "specversion": "1.0", "id": "t1", "source": "tutorial",
     "type": "harmostes.lifecycle",
     "data": {"event": "node.completed", "pipeline": "pr-review-demo",
              "attempt": "attempt-pr-review-demo-43c2", "node": "agent",
              "outputs": {"model": "demo-model", "attempts": 1, "turns": 42,
                          "usage": {"input_tokens": 123, "output_tokens": 456}}}
   }'
   ```

   The wall re-renders with `demo-model` and the turn count — no reload.
   That is ADR-0006 observed end-to-end: the browser is told, it never
   asks.
5. Trace what you just saw: the event ingress published to the hub, the
   hub woke the wall's SSE stream, the stream re-rendered the fragment
   from the ledger (plus the event-sourced usage cache). Same one-template
   truth the page used on first paint.
