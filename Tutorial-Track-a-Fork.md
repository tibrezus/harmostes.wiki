# Tutorial — Track a Fork

> **Tutorial** — learn the fork-maintenance model by doing. ~30 minutes,
> one throwaway repo, no cluster needed.

You will take a fork of a small upstream project from zero to a working
mapping row — and see with your own eyes the only three things that ever
happen: **no-op**, **merge**, **conflict**.

## 0. What you are building

A mapping table with one row (`theirs → ours`), walked by one workflow file.
By the end, the sentence *"ours must be a superset of theirs"* will be a thing
you have watched a machine enforce. Background: [the model](./Fork-Maintenance).

## 1. Make a playground

Fork any small repo you like on GitHub (something with a `main` branch and a
README — that's all we need). Clone your fork:

```bash
git clone https://github.com/<you>/<repo>.git && cd <repo>
```

## 2. Create your branch and first delta

```bash
git checkout -b rezus/main          # this will be "ours"
echo "# Rezus fork" >> README.md
git commit -am "RZ/feat: our first delta"
git push origin rezus/main
```

## 3. Add the sync workflow

Copy the pattern from
[`rezuscloud/forgejo/.github/workflows/sync.yml`](https://github.com/rezuscloud/forgejo/blob/rezus/forgejo-16/.github/workflows/sync.yml)
and set:

```yaml
env:
  UPSTREAM: https://github.com/<upstream-owner>/<repo>.git
  ROWS: |
    main rezus/main
```

Push, then **Actions → sync → Run workflow**.

Expected: `══ row: main → rezus/main ══` then `⊇ holds — no-op`.
You just watched the invariant hold — this is what 95% of runs look like.

## 4. Watch a merge

Add a commit on your fork's `main` (or wait for upstream — but for the
tutorial, push one yourself):

```bash
git checkout main -b throwaway
echo "upstream change" >> docs.md && git add docs.md
git commit -m "upstream: change" && git push origin main:main
```

Dispatch `sync` again. This time: `merged clean — validating`. The validation
steps here are forgejo's (SDK regen, go builds) — your playground will skip
what doesn't apply; keep the shape. Then: `pushed — invariant restored`.

Check `rezus/main` — the upstream commit is there, your delta intact.

## 5. Provoke a conflict

Edit the same line of README.md differently on both sides (like step 4, but
touching your delta). Dispatch `sync`. Now the interesting one: the workflow
concludes the merge **with conflict markers** on `conflict/main-<date>` and
opens a PR. Resolve it by hand —
[How-to Resolve a Sync Conflict](./How-to-Resolve-a-Sync-Conflict) — merge the
PR, dispatch once more: `⊇ holds — no-op`. Circle closed.

## Recap

You used the entire model: a row, the invariant, no-op / merge / conflict, and
a resolution that survives future merges. For real forks, continue with the
[registry](./Fork-Registry) and [adding a line](./How-to-Add-a-Fork-Line).
