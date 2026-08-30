---
status: accepted
quadrant: Reference
---

# Job-per-Attempt: Concurrent, Isolated Workflow Runs (ADR-0007)

harmostes is an event-driven system, but execution was serialized at the core: a single worker-pod `sync.Mutex` (single-flight, `consumer.go`) rejected any trigger arriving while a run was active — globally, across all workflow classes — and the Review-Ready Gate's single armed slot dispatched one PR per cycle. Live cost (2026-08-29): PR #264's third review round starved ~85 minutes behind #124's cycles, with cross-workflow single-flight rejections burning every wake in between. We decided to make concurrency structural: **every workflow-class run — review, fork-maintenance, wiki-lint, noop, all of them — executes as its own Kubernetes Job (one pod per Attempt), spawned by a thin dispatcher that never runs graphs itself.** Isolation is per-request by construction: pod-local `emptyDir /workspace` (a repo's agent-driven bash can no longer contaminate the next run), per-pod Dapr sidecar, per-run state keys, per-claim tokens. The dispatcher stays in the worker-pool (least churn: it already owns the trigger topic subscription); it validates, applies capacity, creates the Attempt + Job, and returns in milliseconds.

## Decisions (locked)

- **`maxConcurrent = 3`, fleet-wide default** (chart value; `spec.reviewReady.maxConcurrent` overrides per Workflow). Capacity bounds live claims per workflow class; the namespace ResourceQuota is the hard ceiling. 3 keeps the shared LiteLLM/GitHub budgets honest while making two simultaneous PR reviews + one background class unremarkable.
- **FIFO, oldest-first**, for beyond-capacity demand: labeled-unclaimed PRs queue; each freed slot (consume, horizon, failure) arms the oldest waiter on the next sweep. The #249 backlog pass generalizes from depth-1 to drain-to-capacity — **one sweep fills every free slot** (dispatch is an Attempt + Job create, ~ms), not one per tick.
- **Dispatcher lives in the worker-pool** — same deployment, same Dapr subscription, same RBAC; it stops holding the graph mutex because it stops running graphs. `replicas: 1` is correct for a dispatcher (no long-lived state; Jobs carry the workload).
- **Every workflow class goes Job-per-run** — no per-class executor modes. One code path (`harmostes-worker run`, the graph executor in one-shot form, already proven by the consumer-exec path), one failure model, one UI model. Class differences are Job-spec inputs (resources, TTL, service account), not architecture.

## Consequences

- **The Attempt CR is the claim.** Each accepted request creates an Attempt (workflow, PR, head SHA, phase queued→running→done/failed); the Job carries an ownerReference to it. The gate's armed slot, dispatched marker, horizon clock, and consume state move onto claims — all the r4–r6 semantics (verdict-window consume, liveness-bounded dispatch, retarget-on-head-move, label-absent verdict-aware waiting) re-index by claim, unchanged in substance. Per-PR dedupe: a PR with a live Attempt gets its lease refreshed, never duplicated — one claim per PR is the invariant that makes parallel reviews safe (parallel reviews are always *different* PRs; verdict posting never contends).
- **Workflow status stops being a hot field.** `status.reviewReady` keeps aggregates only (counts by phase, lastDecision for the UI header); per-claim state lives on Attempts. This retires the controller↔one-shot-worker lost-update class (#257) rather than amplifying it — the prerequisite ordering in the migration exists because of this.
- **Fleet-wide no-wasted-work bound:** a review killed mid-run (OOM, node loss, DNS — the 2026-08-29 outage class) fails its own Job; other in-flight reviews are untouched, and the sweep re-arms the failed claim with bounded retries. A wedged review can no longer starve the fleet — the failure this ADR exists to delete.
- **Dapr sidecars per Job pod** (annotation): state/pubsub/secrets at localhost with per-run key namespaces, exactly as the consumer-exec path uses today. TTL-cleanup (`ttlSecondsAfterFinished`) plus Attempt GC keep etcd and the pod list bounded; scheduler pending-queue is the only backlog buffer beyond the labeled set.
- **UI discipline (anti-bloat contract):** Kubernetes Jobs are **never** a UI object — the UI speaks Attempts, full stop. With every class spawning an Attempt, the Attempts views aggregate by default: review attempts **group per PR** (one rollup row — PR, review count, latest verdict — expandable to individual runs); scheduled classes (fork-maintenance, wiki-lint, noop) collapse to a **single "last run" line per workflow**, not one row per run; the workflows page gains a one-number **capacity strip** (`reviews 2/3 in flight`, per class) instead of any run listing; default window stays 24h with explicit filters. Job logs remain a `kubectl`/debug-link concern reachable from an Attempt's detail page, never a list the UI renders. The session/timeline pages are per-Attempt detail (opened on demand) and unchanged.
- **Throughput honesty:** capacity bounds *live* concurrency; dispatch throughput per workflow class remains gate-cadence (a sweep can fill capacity, but new demand waits for the next wake or sweep — event-armed semantics are unchanged, deliberately). Latency for N simultaneous PRs ≈ one review's wall-clock instead of N× serial.
- **Not pursued:** in-pod thread pools (no security boundary for agent-driven bash; one OOM takes out the fleet's reviews); static N replicas + internal queue (pod reuse crosses run contamination; still no per-request ceiling); controller-side dispatch (moves the topic subscription, buys nothing — the worker-pool already owns it). KEDA on topic depth remains a phase-2 option, now measuring Attempt backlog instead of raw envelopes.

## Implementation (2026-08-30)

Landed through the full gate chain, in migration order:

- **Phase 1** — #257 status write discipline: PR #266 → `6808b6c` (APPROVE).
- **Phase 2** — `harmostes-worker run` + Job template: PR #271 → `e5072ff`.
- **Phase 3** — dispatcher mode: PR #273 → `5ce9628`.
- **Phase 4** — multi-arm gate: PR #275 → `791c1d3`.
- **Phase 5** — UI aggregation: PR #276 → `3d3b78a`.

Phases 2-5 merged on green CI with the adversarial-review step skipped by
owner instruction (the review pipeline itself was being restructured);
review debt tracked on #265 for the post-deployment pr-review pass.

## Migration

1. **#257** — status write discipline (prerequisite; Attempt-as-claim inherits clean semantics).
2. **`harmostes-worker run`** — extract the one-shot graph runner; chart gains the Job template (sidecar annotations, TTL, resources).
3. **Dispatcher mode** — consumer validates + creates Attempt/Job; single-flight mutex retained only for Job-create dedupe; `maxConcurrent: 3` ships as the chart default.
4. **Multi-arm gate** — claims on Attempts, drain-to-capacity sweeps, per-claim horizon/consume; all r4–r6 regression tests re-indexed by claim.
5. **UI aggregation** — grouped attempts, last-run collapse, capacity strip; ships with (4) so the attempt volume never hits an unaggregated UI.
