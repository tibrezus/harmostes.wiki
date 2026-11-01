# How to Cut a Stable Release

> **How-to** — produce stable artifacts (images, chart, CLI) for a fork.

Stable releases are **deliberate**: a daily sync never mints a version. Cut one
when you need consumables — a rollback anchor, a downstream consumer, a
security advisory with a fixed identifier.

## 1. Find the next ordinal

The tag names *our* build count on top of *their* identity:

```bash
git ls-remote --tags origin 'refs/tags/v16.0.2-rezus.*'   # → …-rezus.3
# next: v16.0.2-rezus.4
```

## 2. Choose the commit

Any merge on the release row is cuttable. Usually the current head:

```bash
git fetch origin && git rev-parse origin/rezus/forgejo-16
```

## 3. Tag and push

```bash
git tag v16.0.2-rezus.4 <sha>
git push origin v16.0.2-rezus.4
```

`release.yml` derives everything from the tag — you type nothing else:

| Artifact | Derived |
|---|---|
| identity | `16.0.2` (theirs) |
| provenance | `+rezus.4` (semver build metadata) |
| images | `16.0.2-rezus.4{,-rootless,-<sha8>…}`, multi-arch |
| chart | `18.0.2-rezus.4` (major+2 offset — upstream forgejo-helm convention) |
| CLI | `fj` tarballs, stamped `16.0.2+rezus.4` |

Watch the run, then verify the GitHub release assets.

## 4. (Optional) Pin prod to it

Prod rolls on the dev channel by default. To run the stable artifact instead:
edit `apps/forgejo/forgejo-helm-values.yaml` (`image.fullOverride`), drop the
ImagePolicy setter comment, MR. To return to the channel, restore the setter —
see [How-to Pin Prod to a Stable Image](./How-to-Pin-Prod-to-a-Stable-Image).

## Guardrails

- Tag regex is strict (`^v…-rezus.N$`): malformed tags fail the build, nothing
  leaks.
- Never move a tag; cut the next ordinal instead.
- Wrong-tag cuts are cheap to *not* publish: delete the tag before the build
  finishes, or let the regex reject it.

## Cutting a minor (milestone closure — ADR-0020 amendment 2026-11-01)

Automatic cuts are patch-only (`always-bump-patch`). A minor is minted by
the milestone-closure commit's native release-please override:

```bash
git commit --allow-empty -m "chore: close milestone <name>

Release-As: v1.12.0"
```

Land it via PR. The next release PR is exactly `v1.12.0` and the gate holds
it for `minor-approved` — add the label when the milestone should ship
(everything merged since folds into that one version).
