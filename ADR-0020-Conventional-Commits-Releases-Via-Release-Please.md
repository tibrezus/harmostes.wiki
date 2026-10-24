# ADR-0020: Conventional-Commits releases via release-please, tag-driven GoReleaser

**Status:** Accepted — 2026-10-21
**Supersedes:** the release-versioning scheme of #755/#756 (custom `internal/versioner`)

## Context

The release pipeline went through two failures in one week:

1. **GitVersion** (GitHubFlow/v1, continuous-deployment) emitted `1.2.0-<build>` for 335 consecutive releases — its own prerelease-shaped tags can never advance the version source, so the base froze at 1.2.0 forever. The config claimed conventional-commit bumping; the output never moved; nobody could see why.
2. **#756** replaced it with a custom deterministic versioner (`internal/versioner`, patch-per-merged-PR, `-N` suffixes for direct pushes). The behavior was correct and fully tested — but the *policy* was nonstandard: no off-the-shelf tool implements flat-patch-per-merge or distinguishes squash-merges from direct pushes.

Maintainer decision (2026-10-21): the deviation is not worth carrying — follow what the ecosystem does.

## Decision

1. **Conventional Commits semantics** (the industry default): `feat:` → minor, `fix:` → patch, `feat!:`/`BREAKING CHANGE:` → major. `chore`/`ci`/`docs` merge fine but release nothing — they ride along into the next releasable release.
2. **release-please** (`googleapis/release-please-action@v4`, `release-type: go`) runs on every push to main and maintains a single `chore(main): release X.Y.Z` pull request (CHANGELOG.md + version). Releasable units: `feat`, `fix`, `deps`.
3. **The release PR auto-merges** (`gh pr merge --auto --squash`; the repo already has `allow_auto_merge` enabled). Every releasable merge ships — continuous releases. Disabling the automerge step turns the release PR into a human gate (release trains) with no other change.
4. **Merging the release PR creates tag `vX.Y.Z`**, and `release.yml` fires on the tag: GoReleaser builds all artifacts and `publish-chart.sh` publishes the OCI chart at the same version — the atomic chart=images=version model is unchanged.
5. **PAT token discipline**: release-please and the automerge step run with `HARMOSTES_GITHUB_TOKEN`. Tags, merges, and PRs created with the built-in `GITHUB_TOKEN` do not trigger workflows (GitHub's recursion rule) — the PAT is what keeps the chain (release PR → merge → tag → build) fireable.
6. **Skills bumps are `fix(skills):`**, not `chore(skills):`. A skills pin bump ships runtime content to the fleet; under strict CC it must be a releasable type or the fleet's skills would silently stop rolling. Rule of thumb: *if it must ship, it's not a chore.*
7. **Previews carry PR identity only** — binaries self-report `0.0.0-pr<N>.<sha8>`, images stay `pr-<id>-<sha>`. Never a predicted next version; the PR number is the ephemeral identity (ADR-0012 §8 previews).
8. `internal/versioner` and `cmd/harmostes-version` are **deleted**. No version math lives in the repo.

## Consequences

- Versions advance minor on features (`1.3.0`, `1.4.0`, …) and major on breaking changes — majors auto-roll through the Flux ranges (`>=0.0.0-0` dev, `>=1.2.0-0` prod), so breaking changes reach prod deliberately, by the act of merging them.
- Release latency grows by one PR cycle (~5–10 min: release PR opens → CI → automerge) — acceptable for continuous deployment.
- `CHANGELOG.md` becomes bot-maintained; release notes are generated from the squash-merge subjects (which dev-workflow already keeps conventional).
- Direct pushes to main need no special handling: under CC they are just commits — releasable if typed, inert if not.
- Recovery: a release killed mid-publish is re-run via the tag event's run (`gh run rerun`); the version is never computed twice.
