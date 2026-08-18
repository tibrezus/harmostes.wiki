# How to Add a Fork Line

> **How-to** — track a new upstream ref: a whole new fork, or the next major
> of an existing one.

Adding a line is **adding a mapping-table row** — never a new mechanism.
([The model](./Fork-Maintenance))

## Case A — new line on a self-hosted fork (e.g. forgejo v17)

1. **Bootstrap the `ours` branch** — branch from upstream, merge the old delta
   in with history:

   ```bash
   git fetch upstream v17.0/forgejo
   git checkout -b rezus/forgejo-17 upstream/v17.0/forgejo
   git merge --no-ff rezus/forgejo-16 -m "RZ/feat: bootstrap — carry delta onto v17"
   # resolve; bash .github/fork/sync-validate.sh <merge-base> until green
   git push origin rezus/forgejo-17
   ```

2. **Add the row** in `.github/workflows/sync.yml` `ROWS`:

   ```
   v17.0/forgejo rezus/forgejo-17
   ```

3. **Prove it**: dispatch `sync.yml` → the new row must report `⊇ holds —
   no-op` (you bootstrapped it already).

4. **Flip what serves prod** — one of:
   - dev channel: change `dev-build.yml` branch trigger + the ImagePolicy
     tagFilter prefix (coordinated PR pair in fork + k8s-config), or
   - stable: [cut a release](./How-to-Cut-a-Stable-Release) and
     [pin prod](./How-to-Pin-Prod-to-a-Stable-Image).

5. **Retire the old row** when nothing references it: delete the ROWS line and
   (optionally) the branch — history stays in the tag archives.

## Case B — fork on the engine

1. Write `forks/<name>.yaml` (legacy shape: `upstream.url/branch`,
   `fork.default_branch/mirror_branch`, `patches`, `additive_paths`,
   `validation`, `auto`). Copy the closest def in the
   [registry](./Fork-Registry) as the skeleton.
2. Run it manually from the worker (see [Managing Workflows](./Managing-Workflows)):
   `sync-fork.sh <name> all`.
3. Loop until a green no-op; then decide cadence (CronJob or Workflow CR from
   the `fork-maintenance` template).

## Choosing the transport

Self-hosted when you own the fork end-to-end and want zero platform machinery
(4 files in the fork repo). Engine when you want plugins, gates, and agent
escalation around the sync. The model is identical; only the transport differs.
