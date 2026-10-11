---
status: accepted
quadrant: Reference
date: 2026-10-10
---

# pi Runtime Version Pinning: baked npm pin, bot-bumped (ADR-0015)

The fleet's pi runtime (`@earendil-works/pi-coding-agent`) is a **pinned npm version baked into the worker/controller images** (`ARG PI_VERSION` in both `Dockerfile.worker` and `.github/Dockerfile.worker.release`, byte-identical span guarded by `TestSolPiProfileSingleSource`), refreshed **exclusively** by the pi-bump bot pipeline (#663): daily 04:00 UTC, npm-latest check, PR bumping both Dockerfile pins + the shipped extensions' dev pins, **auto-merge on green — the image-build gates are the only merger** — Release cuts the chart, Flux rolls the fleet. The pi.dev managed installer is **rejected** for the fleet, and "npm latest at each run" is rejected with it (#663 analysis).

## Considered Options

- **pi.dev managed installer** (self-updating pi inside or beside the image) — rejected: the runtime floats outside every gate. A new pi lands in running pods without ever meeting the acceptance tests; a bad pi release rolls itself out. Version drift becomes per-pod and invisible.
- **`npm install @earendil-works/pi-coding-agent@latest` at image build / run time** — rejected (#338 r20 reaffirmed): bypasses the gates the same way, breaks per-image reproducibility (a rerun is not comparable to the run it retries), and pi **dropped shrinkwrap in 1.0.0** — unpinned npm transitives float underneath; the committed lockfile (`npm install --package-lock-only`) is the only reproducible shape.
- **Daily gated bot bump** (#663, chosen) — freshness is owned, not sacrificed: the fleet stays ≤ ~1 day behind upstream while every version passes the full gate suite before a single pod runs it.

## Consequences

- **The gates are the pi version's acceptance test**: image-build trust probe (two-arm `sol_pi_trust_probe`), rig-query load gate, sol-pi upstream suite run against exactly `PI_VERSION`, full Go suite. A pi that breaks any of them never merges.
- **Reproducible per image**: one chart version = one pi version for every run; a retried node reruns the same runtime that produced the intent it retries (#666).
- **Rollback = revert**: reverting the bump PR returns the previous pin on the next chart roll — no fleet surgery.
- **Single source**: both Dockerfiles share the pin span byte-identically (dev = release); sol-pi's `@earendil-works/*` devDeps ride the same version line (#655 coherence) so typecheck/test pins match what the fleet runs.
- **Fleet lag ≤ ~1 day** by construction — accepted deliberately; the pipeline's `workflow_dispatch` covers an out-of-band release worth shipping immediately.
- The turn-budget extension's standalone dev pin is cosmetic (dev-only, Dependabot territory); it does not participate in the fleet line.
- Token caveat: bot PRs need a PAT (`HARMOSTES_GITHUB_TOKEN` fallback) — GITHUB_TOKEN PRs carry no CI (recursion guard) and cannot auto-merge on gates that never run.
