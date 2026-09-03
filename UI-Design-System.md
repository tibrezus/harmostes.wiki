# UI Design System

> **Explanation + Reference** — the harmostes UI v2 "operations console": the
> design principles, where they come from, and the rules every future UI
> surface follows. Introduced by #326/#327 after the v1 data views scored
> 18/40 in a design critique ("bloated text, no organization").

The UI's visual language is **deliberately copied, not invented**. The
operator pinned the direction: *copy what works from the orchestration
canon, keep it k8s-native, make every view scannable.* The repo-root
[DESIGN.md](https://github.com/tibrezus/harmostes/blob/main/DESIGN.md) is
the authoritative token + component spec; this page records the **why** and
the **rules of engagement** for future work.

---

## Provenance — the orchestration canon

The pattern set is a synthesis of four proven systems, verified against
their real UIs before building:

| System | What was taken |
|---|---|
| **Temporal** | List schema: Status · ID · Type · Start time columns; filter tabs with counts; typed state vocabulary |
| **Argo Workflows** | Status chip leading every row; PROGRESS/AGE-style numeric columns; dense fixed-row tables |
| **Conductor** | Executions table: workflowId/type/status/start/end; search-by-identity filter bar |
| **GitHub Actions** | Failed-first scanning; status glyph + title + meta + right-aligned relative time |

The synthesis every harmostes list follows: **one row per execution, status
chip first, mono IDs truncated, relative timestamps, filter tabs + window
selector, failed-first ordering, ~32px rows, zero decoration.**

---

## The principles

1. **The table is the product.** Every list is a real table (`.tbl`) with
   column headers. A text wall is a defect, not a style.
2. **One row per execution; the chip leads.** State is the first column,
   rendered as a chip — color *and* label, never color alone.
3. **Failed first.** Rank order on every list: failed → in flight →
   verdict → history, recency breaking ties inside a rank.
4. **Humans read labels, machines read hashes.** Subjects render as PR
   numbers and targets; attempt hashes render short (`workflow · hash8`)
   and the full CR name is one click away.
5. **Repetition is a defect.** Identical rows collapse into counts;
   recurring failures collapse into one alert line (`.alertline`) with a
   link into the filtered list.
6. **One state vocabulary.** Every view speaks the same chips —
   `failed · dispatch lost · in flight · reconciling · queued · verdict ·
   validated · superseded` — produced by typed Go constants
   (`claimState` → `groupState`/`wallState`/`chipState`), matched exactly,
   with a parity test proving wall and runs list never diverge. Unknown
   phases render verbatim; unknown claims fall to `queued` deliberately.
7. **Status color is the only decoration.** One blue accent for
   interactivity; every other hue is semantic. No display fonts — system
   UI stack + monospace identifiers.
8. **k8s-native density.** Console rows, tabular numerals, sticky headers
   in a bounded scroll region, `?window=` and `?status=` as URL state.
   Density is respect — *organized* density.
9. **Tokens are a contract.** `tokens.css` variable names are never
   renamed (values evolve in place) — page stylesheets re-skin without
   migration. New CSS joins `components.css`; the design-system extraction
   path is retired.
10. **Observe-only; SSE accelerates, never determines.** The v1 rendering
    principles in [Web UI](./Web-UI) are preserved unchanged: the ledger is
    the truth, streams wake re-renders, reload equals live.

---

## How to follow them (implementation contract)

- **New list view** → `.tbl` + `.chip` + filter tabs with counts. Never
  hand-roll a text list. Columns: State · Subject · … · time (right,
  mono). Failed-first via `stateRank`.
- **New state** → extend the typed vocabulary in `internal/ui/attempts.go`
  (`claimState` → `groupState`/`wallState`), add the chip arm to the
  `state-chip` template, and extend the parity + fall-through tests in
  `console_state_test.go`. Three places, always together.
- **New interaction** → data-testid contract first (goquery component
  test), then Playwright e2e; no behavior without a pinned selector.
- **Visual token** → change `tokens.css` values, never names; document the
  intent in [DESIGN.md](https://github.com/tibrezus/harmostes/blob/main/DESIGN.md).
- **Gate every redesign** through a design critique (scored heuristics,
  screenshots against real data) before and after — v2 exists because the
  critique made the failure measurable.

## See Also

- [Web UI](./Web-UI) — architecture, multi-tenancy, testing tiers of the UI
- [Design Principles](./Design-Principles) — the product principles the UI serves
- [DESIGN.md](https://github.com/tibrezus/harmostes/blob/main/DESIGN.md) — authoritative tokens and component spec (repo)
- [Managing Workflows](./Managing-Workflows) — what the UI displays
