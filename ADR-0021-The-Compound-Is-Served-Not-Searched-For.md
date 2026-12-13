# ADR-0021: The Compound Is Served, Not Searched For

Status: Accepted · Date: 2026-10-25 · Relates: ADR-0016 (compounding review context), ADR-0017 (asynchronous pillar walk), #725 (research layer), #727 (pillar scan)

## Context

The #2845 lineage audit (efficiency pass, 2026-10-25) measured the
compounding promise of ADR-0016 against five rounds on one PR and found
it half-true:

- **The write side compounds.** Four orientation notes were published
  (`review_research_publish`), one per round, each "building on" the
  last.
- **The read side never happened.** Zero tool calls across all five
  rounds opened `/workspace/research/` — the store link ADR-0016/
  #725 relied on. Every fix-push generation re-derived its orientation
  from scratch; one round spent its note concluding "no new commits",
  a fact the store already carried.

The root cause is structural, not model negligence: the task text said
"start orientation there", but discovery — an `ls`, a file choice, a
staleness judgment — stood between the round and its own history, and
the diff always looked cheaper. Guidance that competes with the
workspace's default path loses.

The same audit answered the pillar-integration question with data:
WITHIN a round, the nine pillars already share one context (one
session; repeated file touches across pillar phases: ~1 path) — the
model carries what it reads. The compounding that fails is ACROSS
rounds, and it fails at the read.

## Decision

**The compound is served mechanically at assembly; it is never left to
round-start discovery.**

- `research_digest.py` (workspace plugin, invoked at assembly) folds
  the PR's prior-round notes into **`/workspace/research-prior.md`** —
  newest first, each note verbatim under a stamped header, bounded (4
  notes / 6 KB each; older notes listed as an index). The file lands
  in the workspace listing the round reads first, and pr-context.json
  carries a `research_prior` fact block so the round learns about it
  from its one environment file.
- The task text and the playbook's Pillar scan now name the concrete
  file and the one-context frame: **one reviewer, one context** — the
  pillars are not separate research projects; gather once, fan out;
  re-derive nothing the round or the digest already answers.
- Tick discipline is named as cheap: one toggle per pillar at
  post time (#2845's zero-tick round is the drift this prevents).

## Consequences

- A round on a fix-push head starts from its history for the cost of
  one file read — the cross-round re-orientation (tens of turns per
  generation in the #2845 arc) collapses to verification of served
  facts.
- Note truncation bounds prompt pollution; the full text stays one
  hop away behind the store link.
- Cold rounds (no store, no notes) are byte-identical to today: no
  file, no failure, no new failure modes.
- The in-repo store keeps its provenance path (`review_research_publish`
  stamps; the digest only reads) — the write contract is unchanged.

## Amendment (2026-12-14) — the served compound gains a recall layer

Trigger: ADR-0028 (the Knowledge System) adds a kernel-embedded store with
hybrid retrieval (FTS5 + scoped vectors) behind MCP knowledge tools.

The principle stands and extends: **the compound is served mechanically —
now also at recall time.** The auto-routing classifier picks the retrieval
strategy; an agent never discovers its own context. Two scoping rules keep
this ADR's discipline intact:

1. **Vectors never cover code symbols** — symbol navigation stays
   graph-query-first (ADR-0009); the vector tier serves page prose and
   entity descriptions only, where "searched-for" would otherwise re-enter.
2. Retrieval surfaces provenance with every claim (which source, which page
   revision, which attempt produced it) — served facts stay inspectable, per
   the store's never-delete semantics.

The `research-prior.md` mechanism above is unchanged; knowledge tools
generalize it beyond the pr-review workspace.
