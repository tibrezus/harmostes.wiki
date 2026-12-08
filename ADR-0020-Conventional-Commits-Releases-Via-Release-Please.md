# ADR-0020: Conventional-Commits releases via release-please, tag-driven GoReleaser

**Status:** Accepted — 2026-10-21 · **Amended 2026-10-26** — patch-only automation, owner-gated minors (see Amendment below)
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

## Amendment 2026-10-26 — patch-only automation, owner-gated minors

The original decision conflated two policies: *what the robot computes*
(conventional commits) and *who decides a version bump* (anyone who typed
the commit). Three failures in two days made the gap visible:

- **Agent-chosen minors.** `feat:` merges by agents shipped 1.4.0 (#779)
  and 1.5.0 (#794) — legitimate conventional commits, but the owner's
  policy is that minors are a human decision, and nothing in the pipeline
  represented that decision anywhere.
- **Hand-rolled release PRs.** The automerge could not tell the bot's
  release PR from a forged one: #782 ("Manual release PR") shipped a
  `feat:` as **patch** 1.4.1 and #781 **lost its changelog entry**
  entirely; earlier, #771 rescued #770 — whose title was unparseable
  (`feat(#725) …`, no colon) and therefore *invisible* to release-please,
  stranding the change on main — the same way.
- **Milestones explode into minors.** Ten `feat:` merges in a milestone
  became ten minor releases, because the automerge ships each release PR
  minutes after it opens — release-please's batching (ONE pending release
  PR, updated in place) never got a chance to act.

**Amended decision — three mechanical rules (no policy survives as
convention only):**

1. **The release gate** (`scripts/release-gate.sh`, wired into the
   *Release Please* workflow in place of the bare auto-merge step):
   - *Provenance:* the pending release PR must carry release-please's
     body marker. Anything else is commented on and the run fails —
     hand-rolled release PRs cannot merge. If the bot is stuck, fix the
     cause and re-run the workflow; never substitute a manual PR.
   - *Patch-only automerge:* `X.Y.Z → X.Y.Z+1` ships continuously,
     unchanged from the original decision.
   - *Owner-gated minors/majors:* any larger bump is **held** until the
     owner adds the `minor-approved` label. A held PR keeps absorbing
     later merges — the milestone batching rule: land issues as `fix:`,
     one capstone `feat:` per milestone, label once, get **one** minor
     with everything in one changelog block and one fleet rollout.
2. **Title lint** (`title-lint.yml`): PR titles must be conventional
   commits. The PR title *is* the squash-merge subject; an unparseable
   title merges green but **never ships**. The lint makes the invisible
   visible before merge.
3. **Agent commit-type discipline** (AGENTS.md): `fix:`/`refactor:`/
   `docs:`/`test:`/`ci:`/`chore:` for agent work; `feat:` is
   owner-directed; one capstone `feat:` per milestone; hand-rolled
   release PRs are forbidden.

**Consequences.** Patches remain continuous; features wait for a human
label (latency is the owner's choice, not the machine's); a milestone
costs exactly one version and one rollout. While a minor is held, `fix:`
merges batch into it too — release an interim cut by labeling early. The
`#781` changelog entry was restored manually into the v1.4.1 release
notes; `CHANGELOG.md` itself stays bot-owned.

## Amendment 2026-11-01 — patch-only automatic cuts, minors are milestone-driven

Live finding (v1.11.0): a single small wrapper fix labeled `feat:` rode the
default `feat → minor` mapping straight into a minor release the same night.
The default mapping overweighted the change; the policy below makes the
version number follow the RELEASE's weight, not one commit's prefix.

**Policy** (native release-please, zero custom code — `release-please-config.json`):

1. **Automatic cuts are patch-only.** The package pins the native versioning
   strategy `always-bump-patch`: `feat:`/`fix:`/`deps:` all bump `X.Y.Z →
   X.Y.Z+1` and ship continuously through the patch path of the release
   gate. The CHANGELOG still groups entries under Features/Bug Fixes — the
   strategy changes the bump, not the sections. No minor or major can arise
   from commit types anymore (even `feat!:`/BREAKING CHANGE — the strategy
   ignores commit types entirely).
2. **Minors are milestone-driven.** The versioning-strategy base
   (`strategies/base.ts::buildNewVersion`) honors a commit's
   `Release-As: vX.Y.0` trailer ABOVE any versioning strategy. Closing a
   milestone that should cut a minor ships a closure commit carrying that
   trailer:
   ```bash
   git commit --allow-empty -m "chore: close milestone <name>

   Release-As: v1.12.0"
   ```
   (via PR, as always). The next release PR is exactly `v1.12.0`; the gate
   holds it until `minor-approved` — the existing batching ceremony — so
   post-milestone fixes fold into the same version and it ships on the
   owner's word.
3. **The action moves to manifest mode** (`config-file` +
   `.release-please-manifest.json`, seeded at the then-current version):
   required because the legacy single-package path never reads config
   files — the strategy key would have been a silent no-op.

**Migration note.** v1.11.0 itself stays (already tagged and deployed); the
next automatic cut is `1.11.1` regardless of commit types.

## Amendment 2026-12-08 — the gate is push/dispatch-driven; label events are gone

Live finding (#1016): every *Release Please* run on the `pull_request_target`
/`labeled` trigger concluded `startup_failure` with **zero jobs, no logs**.
Root cause is a GitHub platform change, not the workflow: since **2026-12-02**
GitHub **blocks `pull_request_target` by default in public repositories**
(changelog 2026-11-02; Nov 9 / Nov 16 test windows, permanent Dec 2) —
blocked runs fail before any job starts and **cannot be re-run**. The fleet
PAT cannot manage Actions event policies either (`administration:write`
required; the token carries repo/workflow/packages scopes).

**Decision.** Remove the label trigger entirely rather than re-allow it:
the gate was already **idempotent on every push to main** and *reads* the
release PR's labels itself — the `labeled` event was redundancy, never a
requirement. The unlock procedure for a held minor is therefore:

```bash
# 1. owner adds the label (the decision, unchanged)
gh pr edit <release-pr> --add-label minor-approved   # or the API labels route
# 2. fire the gate now (optional — the next merge to main carries it too)
gh workflow run release-please.yml --ref main
```

`workflow_dispatch` is promoted from "manual re-run hook" to a first-class
part of the release ceremony; the gate's HOLD comment posts these commands
so the next owner doesn't have to know them from memory (v1.12.0 shipped
only because the operator remembered the dispatch hook while the primary
path was silently dead).

**Consequences.** Minors gain a two-step unlock instead of one (label +
fire) — the extra step is a `gh` invocation, and any release-adjacent merge
to main unlocks anyway. Blocked `pull_request_target` machinery must NOT be
re-added to any harmostes workflow: the fleet's repos are public, and
no workflow here needs fork-code-with-secrets execution (the pwn-request
pattern GitHub's change protects against). If GitHub ever re-allows the
event by default, the dispatch path stays — one mechanism, already proven
on a real minor (v1.12.0).
