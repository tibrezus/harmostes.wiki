# Hard requirements — pr-review workflow

**Status: IMMUTABLE** — these requirements change only by explicit owner
statement (tibrez). This page is the CANONICAL statement of what the
workflow must do; the enforcing machinery lives in the harmostes repo at
`requirements/pr-review.yaml` and is verified on every CI run
(`requirements/conformance.py`).

The two sides are joined by requirement ID, and both directions are
checked:

- a requirement stated here WITHOUT an enforcement entry REDS CI — an
  unenforced hard requirement is not hard;
- an enforcement entry WITHOUT a requirement here REDS CI — the
  machinery cannot keep enforcing a requirement the owner retired;
- an enforcement pointer that no longer holds (a deleted test, a
  reworded-away marker) REDS CI — the workflows cannot drift from this
  page.

Changing a requirement = editing this page (owner only). The machinery
side then gets an enforcement PR, which the owner reviews.

## PR-REVIEW-1 — Findings post as anchored threads at proof time

Every finding is posted as a **native anchored thread on the exact code
snippet it concerns, the moment the finding is confirmed** (the proof
bar is met). Aggregating findings into one long comment, or holding
them for a round-end batch, violates this requirement even if the
content is identical.

*Ruling (2026-10-24, after rhesadox#2843 landed as a single 11KB
comment):* "Using review on code snippets, and posting them as soon as
they are confirmed are a hard requirements for the workflow and you
skipped them, this should not happend."

## PR-REVIEW-2 — One credential

The reviewer posts with `HARMOSTES_FORGEJO_TOKEN` — the one fleet-wide
credential (owner ruling 2026-10-24). No per-channel tokens, no bot
credential in the agent path. If the token is absent the tools report
unarmed and the round degrades to the ledger path; it never 403-fights
a channel.

## PR-REVIEW-3 — Refs only from the host; a re-round never double-posts

A `thread_ref` is accepted only from a host 2xx response. A failed post
is terminal for that call: no fabricated refs, no retry storms. Dedup on
a re-round is host-authoritative — `review_findings_list` reads the
landed threads from the forge, so it holds regardless of session state
(rounds start fresh since ADR-0022).

## PR-REVIEW-4 — The agent never emits a binding verdict event

The agent-side verdict is the trailer comment
(`<!-- pr-review: DECISION @ sha -->`, exact form). Review events and
label consumption belong to the gate sweep alone.

## PR-REVIEW-5 — The ledger is the extension-written export

While the tools are armed, the ledger (`/workspace/review.json`) is
tool-maintained for `findings[]`, `decision`, and `reviewed_sha`; the
agent hand-writes only `todos[]` and the `coverage` block. Unarmed
rounds hand-write the whole ledger — the supported inert mode.

## PR-REVIEW-6 — Carried findings never block silently

A carried finding is closed out by a reply on its thread and a resolve.
Unresolved threads — this round's or any prior round's — count against
the verdict.

## PR-REVIEW-7 — The review starts only when CI is green

A review round is armed only at a head whose CI is green. Deterministic
checks are the DEVELOPER's job before the review ever runs — a round
that starts on red or running CI is a violation even if its findings
are good.

*Ruling (2026-10-24, after rhesadox#2845's round dispatched on red
CI):* "a hard prerequisite is that the review only starts when the CI
is green, before that is the job of the developer to ensure the
deterministic checks are ok."

Mechanics: the merge rules' required contexts are the primary
definition of green; a repo whose merge rules declare none derives its
required set from every status context OBSERVED at the head (the
gate's own `pr-review/*` statuses excluded) — red holds, running
holds, skipped is deliberate and green.
