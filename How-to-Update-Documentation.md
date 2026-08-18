# How to Update Documentation

> **How-to** — change this wiki and the surrounding documentation set.

## Where things live (and why)

| Artifact | Home | Rule |
|---|---|---|
| This wiki | `tibrezus/harmostes.wiki` (git) | product-facing docs, [Diátaxis](https://diataxis.fr) |
| Platform KB | `rezuscloud/llm-wiki` (`wiki/`) | operations knowledge base (cluster, observability, forks) |
| Glossary | `CONTEXT.md` in the repo | the authoritative domain language |
| ADRs | this wiki, `ADR-*` | decisions, immutable once accepted |
| In-repo docs | `README.md`, `ARCHITECTURE.md` only | no `docs/` directory |

## Editing this wiki

```bash
git clone https://github.com/tibrezus/harmostes.wiki
# edit; check links (page names must match exactly)
git add -A && git commit -m "docs: <what and why>" && git push
```

### Diátaxis rules of thumb

- **Tutorial** — one guaranteed-successful path, no options, learning-oriented.
- **How-to** — starts with the goal, assumes competence, no theory. If you
  explain *why*, that paragraph belongs in Explanation.
- **Reference** — facts about the machinery, noun-structured, no steps.
- **Explanation** — why it is this way; discursive, links to ADRs.

Every page states its mode in the first blockquote. New pages: pick the
quadrant first, then write to it — and add it to [Home](./Home) and the
matching per-workflow doc set.

### Per-workflow doc sets

Each workflow documents into all applicable quadrants:

| Workflow | Tutorial | How-to | Reference | Explanation |
|---|---|---|---|---|
| fork-maintenance (self-hosted) | [Track a Fork](./Tutorial-Track-a-Fork) | [Cut](./How-to-Cut-a-Stable-Release) · [Backport](./How-to-Backport-a-Fix) · [Add line](./How-to-Add-a-Fork-Line) · [Conflicts](./How-to-Resolve-a-Sync-Conflict) · [Pin prod](./How-to-Pin-Prod-to-a-Stable-Image) | [Registry](./Fork-Registry) | [Model](./Fork-Maintenance) |
| pr-review | — | [Run](./How-to-Run-PR-Review) | [Gate Catalog](./Gate-Catalog) | [Design](./PR-Review-Workflow) |
| wiki-lint | — | [Update docs](./How-to-Update-Documentation) | [Gate Catalog](./Gate-Catalog) | — |
| catalog | — | — | [Catalog](./Workflow-Catalog) | — |

## The llm-wiki KB

Platform-level knowledge (cluster layout, fork history, observability runbooks)
belongs in the llm-wiki KB (`rezuscloud/llm-wiki`), maintained by the llm-wiki
skill and its controller workflow. Keep this wiki product-scoped: how to
operate harmostes, not how to operate the cluster.
