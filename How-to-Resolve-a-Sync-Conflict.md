# How to Resolve a Sync Conflict

> **How-to** — handle the `needs-conflict-resolution` PR a sync opened.

A conflict means upstream moved into files our delta touches — the only
interesting case in the [model](./Fork-Maintenance). The sync did **not**
guess: it concluded the merge *with markers* on `conflict/<theirs>-<date>`
and opened one PR against the release row.

## 1. Read the conflict as a question

Each marker region asks: upstream changed X; our side changed X differently;
what is the merged truth? Resolution rules of thumb:

- **Ours = intent, theirs = evolution.** Keep our *purpose*, take their
  *mechanism*. If upstream renamed what we hook into, follow the rename.
- **If our change went upstream** (check `git log --grep 'RZ/'` and the PR
  history), take theirs and delete ours.
- **When in doubt**, prefer theirs and re-add our delta as a fresh commit —
  a small re-added delta beats a stale preserved one.

## 2. Resolve and prove

```bash
git checkout conflict/v16.0-forgejo-2026-08-19
# resolve markers, then re-run the exact validation the sync ran:
bash .github/fork/sync-validate.sh $(git merge-base HEAD~1 rezus/forgejo-16)
git commit -am "RZ/resolve: <what and why>"
git push
```

Green validation + your review *is* the merge case — push to the PR branch.

## 3. Merge restores the invariant

Merging the PR makes `ours ⊇ theirs` true again; the next sync run reports
no-op. The `RZ/resolve:` commit records the judgment for future merges.

## Engine forks

Same flow, but the resolution PR is opened by `sync-fork.sh` and the
`fork-conflict-resolver` (pi agent) may already be working it — it re-creates
the merge, resolves each region from the patch's declared intent, and re-runs
the gates as proof. Human review still lands the merge.
