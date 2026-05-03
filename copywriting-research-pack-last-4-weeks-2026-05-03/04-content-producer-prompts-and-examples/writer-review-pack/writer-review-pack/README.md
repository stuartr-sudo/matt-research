# Writer Review Pack — v6

> **PACK VERSION: v6 (judge sees actual material + repair re-runs gate +
> batch failed-row parity + agentic schema/prompt alignment + userPrompt
> contradictions cleared).**
>
> v3 = architectural rebuild. v4 = post-real-test refinement. v5 = carousel
> architecture + slot-scoped judge + agentic research generalized + mocked
> smoke test. v6 closes the 5 must-fix issues GPT-5 raised against v5.
>
> **The v6 headline change:** the editorial judge now sees the actual
> `source_excerpts` / `case_law` / `forum_snippets` / hat findings the
> writer had access to, not just finding counts. Without this, v5's
> judge couldn't reliably score `material_choice` or
> `strongest_available_material_not_used` — a regression from the v3
> real test that would have silently passed mediocre material on the
> next live test.
>
> ### Reviewing JUST the v6 changes? Read `v6-updates/` only.
>
> Same delta-folder pattern as `v5-updates/`: 9 files + a focused README
> mapping each file to its v6 change with full GPT-5 issue references.
> Files NOT in `v6-updates/` did NOT change in v6.
>
> **See `CHANGELOG.md` for the v1 → v2 → v3 → v4 → v5 → v6 history.**
>
> **What v5 changed (still applies — not regressed in v6):**
>
> 1. **Kernel §6 — Carousel Swipe Contract.** Per-slide function map
>    (rupture / incident / proof / consequence / false-belief-break /
>    mechanism / condition / resolution). Hard tests prevent
>    standalone-tip carousels.
> 2. **Slot-scoped judge failures.** Judge now returns
>    `failed_slots[] + pack_level_failure`; runner re-derives `failed_slots`
>    authoritatively from scores. Tiered thresholds replace global ≥8
>    (HARD floor for hook/material/truth, SOFT band for boringness,
>    slot-scoped for carousel_swipe_logic + ad_variation_distinct).
> 3. **Carousel-only repair retry — NEW.** When only the carousel slot
>    fails, a ~\$0.40-\$0.80 single-emission repair fires instead of a
>    ~\$1.50 whole-pack retry. Post + ads kept verbatim.
> 4. **Batch-path evidence/judge parity.** brandHandoff is now persisted
>    by custom_id at submit and rehydrated at collect. Research
>    sufficiency guard now applies to the batch path too.
> 5. **Agentic audience research generalized.** All five planner prompts
>    (WHITE / BLACK / YELLOW / GREEN / BLUE) are vertical-neutral, mirroring
>    the v4 non-agentic engine.
> 6. **Wiring smoke test runs the actual pipeline.** `wiring-smoke-test.js`
>    exercises `produceContent` end-to-end with mocked Anthropic + judge
>    + repair clients across three scenarios (happy / whole-pack retry /
>    carousel-only repair). 56/56 checks pass. \$0 spend.
>
> **See `CHANGELOG.md` for the v1 → v2 → v3 → v4 → v5 history.**
>
> ### Reviewing JUST the v5 changes? Read `v5-updates/` only.
>
> The `v5-updates/` subfolder is a **delta** — only the 9 files that
> changed since v4, with a focused README mapping each file to its
> v5 change. If you want to audit v5 without diffing against v4 to
> find what's new, start there. Files NOT in `v5-updates/` did NOT
> change in v5.
>
> **What this is:** every file the writer (`produceContent`) reads, writes,
> or depends on — bundled in one folder so an external reviewer can audit
> the writing-quality problem without chasing imports across the codebase.
>
> **What this isn't:** the compositor / template / layout code. The visual
> rendering is working correctly. The writing quality is not.
>
> **Reviewer's job:** read the prompts, the input shapes, and the bad-vs-
> reference output examples. Identify why the writer produces flat copy
> when the inputs are rich. Recommend prompt changes (or prompt rebuild).

---

## Quick orientation

The writer is a single Claude Opus 4.7 call that emits a structured plan
JSON. It receives:

- **A topic** (title + hook concept + payoff + story context)
- **A brand kit** (name, colors, voice, taglines, blurb, forbidden/preferred terms)
- **A brand profile** (audience research with 6 DeBono hats × Schwartz awareness pairings)
- **A brand handoff** (Sonnet-distilled per-topic context with research excerpts)
- **An output config** (which formats × platforms × placements to produce)

It emits:

- A `produce_content_pack` tool call with one entry per requested slot
- Each entry contains: headline, eyebrow, body, marker word, image brief, fact-refs

A separate quality gate then checks for em-dashes, example bleed, fact-ref
shape, marker-word presence in headline, etc. Critical violations trigger
one retry.

---

## Folder layout

```
writer-review-pack/
├── README.md                          ← you are here
├── COMPOSITION_GUIDE.md               ← LAYOUT-only spec (NOT content guidance)
├── WRITER_REVIEW_BRIEF.md             ← original reviewer brief; broader narrative on suspected failure modes
│
├── prompts/                           ← THE WRITER'S BRAIN — read this first
│   ├── systemPrompt.js                ← ~1200 lines, BLOCK_1 to BLOCK_22, the editorial framework
│   ├── userPrompt.js                  ← per-topic dynamic message (slot list, dimensions, format hints)
│   ├── slotContracts.js               ← per-style-language × format × role rules (caps, weights, etc.)
│   └── entry-point__produceContent.js ← orchestration: assembles system + user prompts, calls Opus,
│                                        runs Zod parse, runs quality gate, retries on critical violations
│
├── schema/                            ← OUTPUT CONTRACT — what the writer must emit
│   ├── packSchema.js                  ← Zod schema; defines every field per slot per format
│   └── qualityGates.js                ← post-Zod validation rules (em-dash, example bleed, fact-refs, etc.)
│
├── inputs/                            ← UPSTREAM SHAPES — what the writer receives
│   ├── briefDistiller.js              ← Sonnet 4.6 call that produces the BrandHandoff
│   ├── audienceResearchEngine.js      ← non-agentic audience research (6 hats × awareness)
│   └── audienceResearchAgentic.js     ← agentic per-hat research with sub-engine specialists
│
└── examples/                          ← CONCRETE BEFORE/AFTER
    ├── GOOD_reference.md              ← what "good" looks like (the design tool's reference frames)
    ├── BAD_recent_output.md           ← actual recent Opus output WITH OLD PROMPTS + violations
    ├── PROOF_OUTPUT_v2.md             ← (NEW v2) agent-reasoned plan produced from POST-SURGERY prompts.
    │                                    Demonstrates new prompts CAN produce reference register without an Opus call.
    ├── ACTUAL_TEST_RUN_v3.md          ← v3 real Opus + Sonnet judge trace + Fichtean confirmation
    └── REFERENCE/                     ← screenshots from the design tool's Social Post Templates.html

prompts/repairCarouselEmission.js     ← NEW v5 — single-emission repair tool
wiring-smoke-test.js                  ← v5 — mocked pipeline test (replaces v4 wiring-test.js)
```

---

## What's in COMPOSITION_GUIDE.md (and what it is NOT)

**It IS:** a layout spec. Tells the writer which design language to pick
for which tone, what plan JSON shape to emit, typography ratios, color
rules, char/word budgets per cell, marker treatment per language, hard
do-nots like "magazine + top-right counter". 28 worked plan JSON
examples covering every (language × format) cell.

**It is NOT:** content guidance. It does not tell the writer how to
write a hook, what voice/tone to use, how to choose a DeBono hat, how
to use audience research, what makes copy visceral vs flat. Those
questions live in `prompts/systemPrompt.js`.

Said another way: COMPOSITION_GUIDE is "where do letters go on the
canvas." systemPrompt is "what should the letters say."

The writing-quality problem is the second one. The first one is solved.

---

## Recommended reading order (for the reviewer)

1. **`examples/GOOD_reference.md`** — start here. Look at the screenshots
   in `examples/REFERENCE/`. Internalize the register the project is
   aiming at: concrete numbers, parallel structure, single-word markers.

2. **`examples/BAD_recent_output.md`** — what the writer actually emitted
   for a topic with comparable research density. Read the suspected
   failure modes section at the bottom.

3. **`prompts/systemPrompt.js`** — ~1200 lines. The editorial framework.
   Read top to bottom. Pay particular attention to:
   - Block 4–6: hook craft + the DeBono × Schwartz framework
   - Block 14: per-style emission rules (when does brutalist allow body? etc.)
   - Block 17: 3 fictional worked examples that teach voice (might be
     polluting the model toward those domains' register)

4. **`prompts/userPrompt.js`** — ~200 lines. The per-topic dynamic
   message. Notice how it lists slots + caps but doesn't directly push
   the writer toward concrete-number framing.

5. **`prompts/slotContracts.js`** — ~250 lines. Per-cell content rules
   (min_words, max_chars, marker requirements). These are partly
   duplicated in COMPOSITION_GUIDE.md §4–5 — note any divergences.

6. **`schema/packSchema.js`** — Zod output contract. What the writer
   MUST emit. The `_fact_refs` system requires every specific claim
   to be tagged with a reference to upstream source material.

7. **`schema/qualityGates.js`** — post-validation rules. Most of the
   "anti-AI-tells" enforcement (em-dash detection, example-bleed
   detection) lives here.

8. **`inputs/briefDistiller.js`** — what Sonnet 4.6 produces and hands
   to the writer. Note: research arrays often arrive empty (see
   `BAD_recent_output.md` — case_law/forum_snippets/source_excerpts
   were all `[]` for the bad-output run).

9. **`inputs/audienceResearchAgentic.js`** — the agentic audience
   research. This produces the 6 DeBono hat × 5 Schwartz awareness
   matrix the writer reads from `brandProfile.audience_research`.

---

## Suspected failure modes (short list)

From `examples/BAD_recent_output.md`:

1. **No numeric-contrast hook discipline.** Research has dollar figures,
   case names, default judgements. Writer doesn't reach for them. Hook
   block in systemPrompt may need explicit "PREFER NUMERIC CONTRAST"
   instruction.

2. **Marker-word mismatch.** Writer picks the IDEA word (`Indemnification`)
   for the marker, then writes a headline that doesn't contain that word.
   Quality gate catches it on retry, but the cycle wastes retries.

3. **Empty research streams.** When briefDistiller's research arrays come
   back empty (Exa/SERP didn't return), the writer falls back to audience
   hats only. This may be a research-engine issue, not a writer issue —
   but the writer should fail more visibly when inputs are thin.

4. **DeBono pairing bias.** Writer picked `blue × product_aware`
   (procedural, high-context). For more visceral copy, `red × problem_aware`
   would have worked better. Worth checking pairing-selection logic in
   the system prompt.

5. **Eyebrow names topic, not stake.** Writer emits "Subrogation, plainly"
   when reference register is "SOMETHING YOU SHOULD KNOW" — same length,
   different intent. Worth checking eyebrow-craft rules.

6. **Block 17 worked examples may be off-register.** systemPrompt teaches
   voice via 3 fictional brand examples. If those examples don't hit
   the punchy-number register, Opus pattern-matches the wrong cadence.

---

## Out of scope for the reviewer

- Compositor / template / rendering code (working — the canonical Claude
  Code design templates are byte-perfect ports + correct fonts loaded)
- Schema strictness (R8/R9 audits already tightened these)
- Cost attribution / idempotency / cron resume (verified)
- Pipeline plumbing (verified — every input is wired, no silent skips)

---

## Files referenced

All paths in this folder are self-contained — no imports outside the
folder are required to read the prompt logic. Module references like
`from './utils.js'` in the JS files are PRODUCTION paths (won't resolve
inside this review folder); the reviewer is reading prose-as-code, not
trying to execute it.
