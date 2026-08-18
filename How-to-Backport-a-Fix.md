# How to Backport a Fix

> **How-to** — carry an upstream fix (e.g. a CVE patch) onto our release row.

Backports run through `backport.sh` (engine, k8s-config
`platform/harmostes/fork-maintenance/scripts/`):

```bash
backport.sh <fork> <upstream-sha>...
```

What it does, in order:

1. resolves the release row from the [registry](./Fork-Registry) def
   (`mappings[].tags == derive`, legacy fields otherwise);
2. verifies each SHA is an ancestor of `theirs` — no inventing history;
3. `cherry-pick -x` + reword to `RZ/bp: … (cherry picked from …)` — provenance
   survives the merge model;
4. runs the same validation gates as a sync (signatures, clean tree);
5. opens a PR (label `auto-merge` if the fork opts in).

Exit codes: `0` PR opened/merged · `2` conflict → manifests a needs-fix PR
(escalate to the agent or resolve by hand, then re-run) · `3` push failure.

## Notes

- Multiple SHAs → one PR, ordered as given.
- Backports are ordinary commits on `ours`: the next upstream merge sees them
  as already-ours, no double-apply.
- After merge, decide whether the fix warrants a
  [stable cut](./How-to-Cut-a-Stable-Release).
