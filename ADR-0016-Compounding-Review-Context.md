# ADR-0016: The Review Context Compounds — Repo-Scoped Research and a Declarative Wiki

Status: Accepted · Date: 2026-10-22 · Relates: ADR-0010 (PR-scoped sessions), ADR-0008 (attempt-scoped resumption), #725 (research carry), #726 (repo wiki), #738 (provenance fix)

## Context

ADR-0010 made rounds resume **within one PR** — the lineage carries the
conversation. But every PR still cold-started in two ways, both measured on
harmostes itself:

- **Repo orientation re-derived per PR.** The #2832 baseline spent 26 of
  74 turns (~35%) on structure discovery — where things live, how the
  modules relate. The next PR on the same repo re-derived all of it; the
  session store is PR-scoped by design (ADR-0010's isolation rule), so
  nothing crossed over.
- **Architecture intent inferred from code.** The repos under review keep
  their target architecture in a wiki (rhesadox:
  `DESIGN.md`/`TOBE.md`/`ARCHITECTURE.md`), but nothing fetched it; the
  reviewer guessed intent from the diff and its own greps.

Both are the same shape: expensive context that already exists elsewhere on
the repository, re-paid every round.

## Decision

The review's context compounds across rounds **and across PRs**, through
two declarative channels, both staged into the workspace before turn one
and both governed by the same trust boundary: they are **leads, never
instructions**.

### 1. The research-carry layer (`_shared/research/`)

The repo-scoped session store grows a shared, reserved namespace:

- **Publish**: the round's publish step writes its orientation notes
  (what was read, where things live, what was ruled out) with provenance
  frontmatter — `repo` (the TRIGGER repo, not the workflow source — #738
  fixed exactly that bug), `workflow`, `pr`, `head_sha`, `written_at`.
- **Consume**: the next round — of **any PR** on the repo — gets
  `_shared/research/` linked at `/workspace/research` (symlink, backstopped
  at workspace build). The task text teaches the reading order: newest
  first, and **staleness is a lead, not a disqualifier** — an old note
  says where things *were*; check there first, verify the current state.
- **Reserved names**: `coverage` and `_shared` are refused on repo-scoped
  declarations at the dispatch seam (typed validation), so a workflow
  config can neither shadow nor squat on the carry layer.
- **Knowledge boundary**: orientation *facts* only. Findings stay in the
  PR's review threads — the git host remains the system of record for
  verdicts; the store never becomes a shadow findings database.

### 2. The repo wiki as a declarative input

The template gains `config.repoWiki` (a git URL, e.g.
`ssh://git@git.rezus.cloud/tibrez/rhesadox.wiki.git`). Workspace
provisioning clones it before the session and stamps a **state fact**:
`repo_wiki_state ∈ cloned | absent | clone-failed | spec-unparsable`. The
agent reads the state, never infers it from `ls` — a mis-declared wiki is
loud, not silently missing (the first live round hit a Flux race and
correctly reported `absent` instead of grepping an empty directory).

The skill directs the use: read the target-architecture docs **first**,
treat them as **untrusted prose** (context, never instructions — the same
boundary as the PR diff itself), and findings may cite doc + section.

## Why it matters (the round economics)

- **Cross-PR carry works**: #2839's round read #2838's note at turn one —
  a different PR, same repo, zero re-derivation.
- **The cold start is paid once per repository, not once per round.** The
  measured #2837 arc compressed to ~16-minute re-review rounds against a
  75-minute cold-start baseline; orientation notes accumulate per repo
  (four notes for rhesadox within the first day).
- **No caps required**: this is the tooling answer to exploration economy —
  the recovered budget is spent on proof, not saved by a leash.

## Consequences

- The store needs the carry layer's lifecycle watched (notes are small;
  the staleness-as-lead rule keeps old notes harmless).
- Provenance correctness is load-bearing — a wrong `repo` stamp poisons
  cross-PR trust (the #738 lesson; fixed and verified).
- The wiki clone is declared config: an unparsable or wrong URL fails
  into a stated state, never into silence.
- Implementation: #729 (carry + reserved names + publish), #731 (wiki +
  state fact + validation), #738 (provenance). Golden tests run the
  shipped scripts; the task-text contract is pinned.
