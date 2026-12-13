# ADR-0023: The Fleet Is Decode-Bound — Thinking Is a Bounded Budget

- Status: Accepted (2026-10-28)
- Deciders: tibrez (owner measurement + live-round telemetry)
- Supersedes: nothing; constrains ADR-0010's economics assumptions and the
  deployment's `agent.thinking` choices
- Implemented in: harmostes#811 (kernel wire shape), k8s-config !326
  (pr-review depth), ADR-0022 (the carry)

## Context

The pinned generic engine (`litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16`,
owner directive #776) has inverted economics versus the cloud models the
kernel was reasoned against:

| property | cloud-typical | this engine (measured 2026-10-28) |
| --- | --- | --- |
| prefill | fast, near-free | **~100 tok/s** (a 60k miss ≈ 10 min) |
| decode | fast | **~7.3 tok/s median** (spec said 10) |
| context | — | 262k (but a full-context re-prefill costs 10+ min) |
| prompt cache | explicit + reliable | **implicit only** (`cache_control` not honored — probed); evicted twice in one round (42k and 60k full-miss re-prefills ≈ 17 min wasted) |

Live telemetry from the rhesadox#2833 round (36 messages): **27,239 of
34,065 decoded tokens (~80%) were reasoning** — ~52 of 82 request-minutes
decoded reasoning nobody asked for. Single messages took 8–13 minutes.
The round hit the 2 h Job wall mid-verdict (`DeadlineExceeded`), the 4th
verdictless death on the attempt. The template's `thinking: high` was
silently dead: the kernel registered `reasoning: false`, so pi dropped
the level before the wire, and the hybrid engine reasoned UNBOUNDED by
default.

## The wire constraint (probed live, 2026-10-28)

The engine honors exactly ONE thinking control shape on the
openai-completions wire — the anthropic object:

```
{"type":"disabled"} | {"type":"enabled","budget_tokens":N}
```

Measured inert: `reasoning_effort` (barely dents it), `enable_thinking`,
`chat_template_kwargs.enable_thinking`, string `thinking`, and numeric
top-level budget fields. The object is honored by BOTH served routes
(the mtplx speed group and the zai glm-5.3-flash fallback group); a
2048 budget on a review-shaped prompt produced a correct finding at 696
reasoning tokens.

pi's `ThinkingLevelMap` values are string-typed, so the litellm-provider
extension carries the wire objects SERIALIZED in the map and a
`before_provider_request` handler parses the envelope back onto the wire
(#811). `off` maps to a hard disable.

## Decision

1. **The kernel owns the WIRE SHAPE; the deployment owns the DEPTH.**
   The extension declares `reasoning: true` + the level→object map; the
   per-workflow `agent.thinking` decision field (mandatory, ADR-0011
   Amendment) now genuinely bounds reasoning.
2. **pr-review runs `thinking: low` (2048/request)** — k8s-config !326.
   Review is verification, not exploration; revisit upward only if
   verdict depth measurably suffers.
3. **Rounds stay small** (ADR-0022): the carry caps continuity at ~6k
   tokens, and with implicit-cache eviction a smaller context also makes
   the inevitable cache miss cheaper (a 60k miss is 10 minutes).
4. **Timeouts**: the 2 h run bound (r33 P1) tolerates a bounded round
   (~45 min expected); no change.

## Amendment (2026-10-29, live A/B on rhesadox#2833 — the budget is ADVISORY on this engine)

The full matrix, one PR, one night, every configuration:

| config | measured | outcome |
| --- | --- | --- |
| unbounded (≤1.8.0) | 27k reasoning/round, 5.5k-token single messages, 82-min request wall | 2 h wall death ×4 |
| `low` (2048) | budget **advisory**: a 12,351-token burst; 37.9k reasoning/round | 2 h wall death ×2 |
| `off` | 0 reasoning ✓ — but the model degenerates: **34× re-calling an identical loop-refused `bash`**, ignoring the loop breaker's refusal AND the converge checkpoint | wall death ×1 (killed) |

Conclusions that survive measurement:

1. `off` is the only hard bound and the only configuration with fast
   per-message cadence (~10.8 tok/s effective) — but at `off` this
   engine cannot manage its own session: the turn-budget machinery
   worked exactly as designed (34 refusals issued) and the model ignored
   all of it. Thinking-off review rounds need a HARD numeric tool budget
   (PI_TOOL_BUDGET, the v2 emergency stop), not the v3 managed layers.
2. `low` bounds the common case (most messages 100–1600 reasoning) but
   the tail is unbounded — qwen3.8 treats budget_tokens as a hint.
3. **No thinking configuration completes the hardest reviews (rhesadox
   GPU-kernel PRs) within the 2 h wall at 7–10 tok/s decode.** The lever
   left is ROUTING, not a knob: deep reviews need a faster-decode engine
   (glm-5.3-flash measured 2.9 s at 23 k prefill on this proxy;
   ali flash returns from quota 2026-10-31), or an engine-side hard
   thinking truncation (serving config, owner-owned). The mtplx speed
   group remains right for the mechanical tiers.

## Consequences

- Decode wall per round drops from ~82 min to ~25–45 min at `low`.
- The provider-side `onPayload` seam means future wire quirks stay in
  the extension — never in pi.
- A `max` level exists for genuinely hard workflows; it is a deliberate
  deployment choice, not a default.
- The breaker's verdictless-death counter tolerated 5 wall deaths on one
  PR (2026-10-28) before healing — do not rely on that margin.

## Verification

- Live round on 1.9.0 + `thinking: low` (attempt
  `attempt-pr-review-rhesadox-11f72fd6800a-7jd2r`): per-message reasoning
  tokens ≤ 2048 and a posted verdict inside the wall.
- Extension tests: `extensions/litellm-provider/thinking.test.ts`
  (table round-trip, envelope parsing, foreign/malformed pass-through).


## Amendment (2026-12-13) — the measured engine is retired; what survives

The engine this ADR measured (`litellm/mtplx/anthropic/qwen38-27b-optimized-speed-fp16`)
was **retired by owner ruling** (#776 closed 2026-11-15: "mtplx will no longer
be used"); the standing primary is `litellm/strata/anthropic/q2_0` via the
AgentProfile. What survives the retirement unchanged:

- **The wire-shape decision** — the kernel owns the thinking WIRE SHAPE (the
  anthropic object via the litellm-provider extension's `before_provider_request`
  seam); the deployment owns the DEPTH (`agent.thinking`). The seam is
  engine-independent and remains the only thinking-control path.
- **The bounded-thinking posture** — pr-review still runs `thinking: low`
  (2048/request); the advisory-budget finding (the tail is unbounded on
  hint-treating engines) remains the reason depth is a per-deployment
  decision, never a default.
- **The routing lever** — the conclusion "the lever left is ROUTING, not a
  knob" is exactly what happened: deep reviews moved to a faster-decode
  engine (q2_0) rather than a bigger budget.

The decode-bound economics table above describes the RETIRED engine; do not
read it as the current fleet's profile.