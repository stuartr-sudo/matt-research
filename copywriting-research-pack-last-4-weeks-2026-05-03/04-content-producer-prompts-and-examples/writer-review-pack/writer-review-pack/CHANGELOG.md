# Writer Review Pack — Changelog

## v6 — 2026-04-27 — judge sees actual material, repair re-runs gate, batch failed-row parity, agentic schema/prompt alignment, userPrompt contradictions cleared

GPT-5's review of v5 caught five must-fix issues + three smaller fixes.
v6 closes all of them. Detailed file-by-file mapping in
`v6-updates/README.md`.

### Summary of v6 fixes

1. **Editorial judge now sees actual source material.** v5 gave Sonnet
   only finding *counts*, not the actual `source_excerpts`,
   `case_law`, `forum_snippets`, or hat findings. Sonnet could not
   reliably score `material_choice` or
   `strongest_available_material_not_used`. v6 adds an
   `AVAILABLE SOURCE MATERIAL` block to the judge user message with
   `[s:i] / [c:i] / [f:i] / [p:i] / [h:hat:i]` references the judge can
   cite back. Capped per-section so total payload stays under 30 KB.
2. **Carousel repair re-runs `packSchema.parse` + `runPackQualityGate`**
   after replacing the failed emission. v5 only validated the single
   repaired emission via `buildSingleEmissionSchema` — a repaired
   carousel could introduce em-dashes, missing _fact_refs, or
   marker-word mismatches that the judge wouldn't catch.
3. **Batch path writes `status='failed'` rows for insufficient-research
   items** + post-batch `usable-outputs` gate before flipping run to
   completed. v5 silently skipped insufficient items, leaving the
   operator with N-1 outputs and no row explaining the missing one.
4. **Agentic audience research alignment.** BlueFinding `decision_stage`
   enum (both engines) now uses `decision`/`post_decision_review` to
   match the planner prompt (was `close`/`expansion`, B2B-SaaS-loaded).
   Red planner's hardcoded Amazon subreddits replaced with
   "drawn from brief.industry_keywords / vertical_domains." Planner
   user message now actually injects `industry_keywords` and
   `vertical_domains` into the planner LLM call (was declared in the
   prompt but never populated).
5. **userPrompt contradictions removed.** Carousel describeSlot said
   "hook on slide 1"; kernel §6 says slide 0. Step 5 told the writer
   to elaborate from `audience.hats[hat].findings[]` (chosen hat only);
   v5 kernel says the chosen hat is the editorial LENS, not the
   evidence prison. Both fixed.

### Smaller fixes

- **`normalizeJudgeResult` extracted to a pure exported helper** so
  the smoke test can unit-test threshold re-derivation without
  running Anthropic. Phase 9 of the smoke test now has 19 such
  checks. Soft-fail logic also fixed — was redundant
  (paired with hook/material/truth < 8, which are already hard
  fails); now pairs soft-boring with craft dims (specificity /
  debono_fit / fichtean_movement / style_fit).
- **Repair prompt now explicitly overrides kernel §13** ("call
  `produce_content_pack` exactly once" → "for this repair call,
  call `repair_carousel_emission` exactly once").
- **Smoke test mocks fixed:** `truth_density` (v3 name) → `truth_discipline`
  (v5 name).

### Files changed in v6

```
prompts/editorialJudge.js              ← AVAILABLE SOURCE MATERIAL block + brandHandoff arg + normalizeJudgeResult export + craft-dim soft fail
prompts/userPrompt.js                  ← slide 0 fix + hat-as-lens fix
prompts/entry-point__produceContent.js ← repair re-runs Zod + quality gate; brandHandoff threaded through 3 callJudge sites + recursive call
prompts/repairCarouselEmission.js      ← kernel §13 override block
prompts/batch.js                       ← brandHandoff threaded into runEditorialJudge
inputs/orchestrator__workspaceRunner.js ← failed-row write on batch insufficient + usable-outputs gate on batch completion
inputs/audienceResearchAgentic.js      ← BlueFinding enum alignment + Red planner Amazon subreddits removed + plannerUserMessage receives industry_keywords/vertical_domains
inputs/audienceResearchEngine.js       ← BlueFinding enum alignment (matches agentic)
wiring-smoke-test.js                   ← truth_discipline + Phase 9 normalizeJudgeResult tests (75 checks total)
```

### Smoke test result

```
═══ WIRING SMOKE TEST — 75 passed, 0 failed ═══
```

\$0 spend. Three real-mocked-pipeline scenarios (happy / whole-pack
retry / carousel-only repair) plus 19 normalizeJudgeResult unit
tests + structural integrity checks.

### Indexing-staleness note for the reviewer

GPT-5's v5 review noted the indexed `index.js` was missing
`runEditorialJudge` / `repairCarouselEmission` imports and the
indexed `systemPrompt.js` was the old block-based file. **Production
is correct.** index.js lines 26-27 import both judge + repair,
systemPrompt.js line 36 starts the editorial kernel. The files in
this pack reflect production reality — review against the pasted
text, not the indexed snapshot.

---

## v5 — 2026-04-27 — carousel architecture, slot-scoped judge, agentic research generalized, mocked smoke test

After the v4 pack went out, GPT-5's review identified the carousel arc
as the remaining gap (post + ads were strong; carousel slides read like
standalone tips even on judge retry). v5 closes that gap structurally
rather than by hoping Opus emits better prose:

### Changes in v5

#### 1. Carousel slide-by-slide tension contract — KERNEL + WORKFLOW
`prompts/systemPrompt.js` kernel §6 — added the **CAROUSEL SWIPE
CONTRACT** with a per-slide function map (rupture / incident / proof
/ consequence / false-belief-break / mechanism / condition /
resolution). Hard tests prevent standalone-tip carousels: "Could
slide N be removed without breaking the next?" "Does slide N create
the need for slide N+1?" Compression rules cover non-8-slide decks.

`prompts/userPrompt.js` Step 3 (Carousel) — replaced abstract
"Fichtean curve" line with a concrete sequence-of-dependencies block.
The writer must assign a function to each slide AND verify the swipe
test before emitting.

#### 2. Slot-scoped judge failures
`prompts/editorialJudge.js` — judge now returns `failed_slots[]` and
`pack_level_failure: bool` instead of one global pass/fail. The runner
re-derives `failed_slots[]` authoritatively from scores so Sonnet
can't drift: any slot whose contract score (carousel_swipe_logic,
ad_variation_distinct) misses its threshold is added even if the LLM
forgot to include it.

Pass thresholds are now **tiered**, not a global ≥8:
  - HARD floor (any-fail-fails-the-pack): hook_strength ≥8,
    material_choice ≥8, truth_discipline ≥8, boringness ≥4
  - SOFT band (5-7 boringness): pack passes only if no critical_failures
  - Slot-scoped: carousel_swipe_logic ≥6, ad_variation_distinct ≥6

This was GPT-5's #4: don't kill the post + ads when only the carousel
is weak.

#### 3. Carousel-only repair retry — NEW
`prompts/repairCarouselEmission.js` (NEW). When `failed_slots[]`
is non-empty and ALL failures are carousel slots (and `pack_level_failure`
is false), `produceContent` runs a smaller Opus call that emits ONE
carousel emission via `buildSingleEmissionSchema` — not the whole
pack. Cost: ~\$0.40-\$0.80 per repair vs ~\$1.50 for a whole-pack
retry. Post + ad emissions are kept verbatim from the mechanical-pass
result.

`schema/packSchema.js` — new export `buildSingleEmissionSchema(slot)`
that returns just the post / carousel / ad emission schema for one
slot. Used by the repair path; the same prefixItems-vs-items draft
2020-12 conversion applies.

`prompts/entry-point__produceContent.js` — adds the **CAROUSEL-ONLY
REPAIR PATH** branch BEFORE the whole-pack retry path. Re-judges the
repaired pack and surfaces `_carousel_repair.applied_to[]` +
`_editorial_judge_first_attempt` for postmortem.

#### 4. Batch-path evidence/judge parity (GPT-5 #6)
`inputs/orchestrator__workspaceRunner.js` — at submit time, the
batch tracker stashes `brand_handoffs_by_custom_id`. At collect time,
the persisted handoff is rehydrated (was previously set to null,
breaking judge audience grounding). The research sufficiency guard
that the inline path uses is now also enforced on the batch path —
items with empty `per_topic_research` AND empty audience-hat ammo
are skipped before being added to `contentItems`.

#### 5. Agentic audience research generalization (GPT-5 #7)
`inputs/audienceResearchAgentic.js` — the four planner prompts
(WHITE / BLACK / YELLOW / GREEN / BLUE) were heavily marketing /
SaaS / B2B-loaded ("HVAC owner paid \$22,400 for three leads",
"ROAS improvement", "VP Marketing can approve \$5K-\$15K", hardcoded
gartner/forrester/6sense/gong/chili-piper domains, marketing-tagged
objection enums). All five rewritten to be vertical-neutral, mirroring
the same pattern used for the non-agentic `audienceResearchEngine.js`
in v4: keep the structural quality bars (specificity, magnitude,
diversification rubric) but strip vertical-specific examples and
domain whitelists. Industry keywords + verticalDomains from the brief
inject when supplied; otherwise the planner stays neutral and picks
sources by category. The objection-tag enum on `BlackFinding` was
also generalized (`cant_prove_roi` → `cant_prove_outcome`,
`already_have_agency` → `already_have_alternative`,
`diy_with_tools` → `diy_with_existing_tools`).

#### 6. Wiring test upgraded to mocked pipeline (GPT-5 #8)
`scripts/wiring-smoke-test.js` (was `wiring-test.js`) now actually
runs `produceContent` end-to-end with mocked Anthropic + judge +
repair clients. Three scenarios:
  - **A) Happy path** — judge passes first call. Verifies 1 writer
    call, 1 judge call, no retry / repair, `_editorial_judge.passed=true`.
  - **B) Whole-pack retry** — judge fails pack-level on first call,
    passes on second. Verifies 2 writer calls, 2 judge calls,
    `_editorial_judge_retried=true`, `_editorial_judge_first_attempt`
    persisted.
  - **C) Carousel-only repair** — judge fails on carousel slot only.
    Verifies 1 writer call (no whole-pack retry), 2 judge calls
    (pre + post repair), 1 repair call with the right slot_key +
    rewrite_instruction, `_carousel_repair.applied_to[]` populated.

The DI hooks added to `produceContent` (`_anthropicClient`, `_judgeFn`,
`_repairFn`) are exclusively for this test — production callers
never set them. 56/56 checks pass; \$0 spend.

#### 7. What's still NOT verified (deferred)
Real Opus tests for the other three styles (quiet_editorial,
duotone_editorial, magazine_cover_portrait) are still pending —
~\$3-5 each. v5 fixes the architecture; the next live-test pass
will validate the four styles in order quiet → magazine → duotone
per GPT-5's earlier guidance.

### Files changed in v5

```
prompts/systemPrompt.js               ← v5 — Carousel Swipe Contract added to kernel §6
prompts/userPrompt.js                 ← v5 — sequence-of-dependencies + per-slide function assignment
prompts/editorialJudge.js             ← v5 — slot-scoped failures + tiered thresholds
prompts/repairCarouselEmission.js     ← NEW — single-emission repair tool
prompts/entry-point__produceContent.js ← v5 — carousel-only repair path + DI hooks
prompts/batch.js                      ← unchanged from v4
schema/packSchema.js                  ← v5 — buildSingleEmissionSchema export
inputs/orchestrator__workspaceRunner.js ← v5 — batch handoff parity + research guard
inputs/audienceResearchAgentic.js     ← v5 — five planner prompts vertical-neutral
inputs/audienceResearchEngine.js      ← v4 — unchanged
inputs/briefDistiller.js              ← unchanged
wiring-smoke-test.js                  ← RENAMED + REWRITTEN — mocked pipeline test
```

---

## v4 — 2026-04-26 — post-real-test refinements + audience research generalization + wiring fixes

After the v3 rebuild, ran the FIRST real Opus test against the live
pipeline. Then closed the deferral on audience research generalization.
Then added one cost optimization. See `examples/ACTUAL_TEST_RUN_v3.md`
for the actual run trace + Fichtean analysis.

### What the v3 real test revealed

1. **The system caught flat output.** Attempt 1 produced
   `"Hobbyists pay. Pros get reimbursed."` (a category label). Judge
   scored hook=5, material=4, boring=4. Retry instruction cited the
   exact case material (Lenoge / Fuzzy Gang / Oberdorf / Bolger) the
   writer had skipped.

2. **Retry significantly improved register.** Attempt 2 produced:
   - Post headline: `"Served. Did not appear. Default."`
   - Carousel cover: `"Served. Defaulted. Vanished."`
   - Ad V1: `"Served. Did not appear."`
   - Hook score 5→9, material score 4→9.

3. **Post caption Fichtean curve confirmed.** The full body text (not
   just the image headline) follows hook → pressure → turn → payoff →
   close. See ACTUAL_TEST_RUN_v3.md for annotated text.

4. **Carousel arc still flagged.** Judge caught that slides read like
   standalone tips on attempt 2, even though headlines were strong.
   Routed to needs_review with detailed rewrite instruction.

### Changes in v4

#### 1. Judge prompt cached
`prompts/editorialJudge.js` — the ~4KB judge system prompt now uses
Anthropic prompt cache (`cache_control: { type: 'ephemeral' }`). On
the second judge call (retry verdict), input tokens cost ~10% of
first-call price. Material when the retry path fires (which it did
on this real test).

#### 2. Phantom MODERNIST_EDITORIAL removed from kernel
The v3 kernel §7 mentioned `MODERNIST_EDITORIAL` as a 5th style mode.
slotContracts.js only has 4 styles (brutalist / quiet_editorial /
duotone_editorial / magazine_cover_portrait). If a brand had set
`design_language_id: "modernist_editorial"` the schema would've thrown.
Kernel now matches contracts: 4 styles only.

#### 3. Audience research generalization (deferred from v3)
6-hat query templates were heavily marketing/SaaS/agency-loaded.
For an insurance brand (Assureful) every Blue query produced noise.

REWRITE: vertical-neutral by default, optional vertical augmentation
via `brief.industry_keywords[]` + `brief.vertical_domains[]`. Both
default to []; engine stays vertical-neutral when unset.

  - White hat: removed CPC/CPM/ROAS/marketingweek/digiday queries.
    Generic-trust domains (reuters/apnews/wsj/ft/bloomberg) replace
    marketing-trade pubs.
  - Red hat: removed marketing-frustration queries.
  - Black hat: removed agency-churn / FTC AI / AI backlash.
  - Yellow hat: removed ROAS / video conversion / ad-spend queries.
  - Green hat: removed agency / creator-economy / attention-arbitrage.
  - **Blue hat: REWRITTEN** (was 100% B2B-SaaS-procurement).
    New version asks how THIS audience makes THE decision —
    vertical-neutral generic decision process.

#### 4. Wiring fixes (2 gaps caught in trace)
  - `batch.js` (Anthropic Batch API path) was bypassing the editorial
    judge entirely. Multi-topic runs would have shipped without
    editorial accountability. Fixed: judge runs after mechanical gate.
  - `processContentProducerBatchCompletion` (cron-resume routing)
    only inspected `_quality_gate`, ignored `_editorial_judge`.
    Fixed: same per-pack routing as inline path.

#### 5. NEW: scripts/wiring-test.js
Constructed pipeline test, $0 spend. Verifies all 8 hooks fire:
buildSystemBlocks (3 layers), buildUserMessage (7-step), produceContent,
editorialJudge, runner inline + batch routing, research sufficiency
guard, batch.js judge wiring, retry flow structure. All green.

### Coverage matrix verified

| Style | post | carousel.cover | carousel.interior | carousel.cta | ad.meta | ad.linkedin | ad.google_rsa |
|---|---|---|---|---|---|---|---|
| brutalist | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| quiet_editorial | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| duotone_editorial | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| magazine_cover_portrait | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

**28/28 cells covered in slot contracts.** Compositor templates also
cover all 4 styles × all 4 placements (4:5, 1:1, 9:16, 1.91:1).

### Real-test-only verified: brutalist

Real Opus output verified for brutalist only ($3.90 per test).
The other 3 styles have:
  - slot contracts wired ✓
  - compositor templates ported byte-perfect from Claude Code design ✓
  - kernel §7 editorial mode written ✓
  - But no real Opus output captured yet.

Each additional style test = ~$3-5 of real Opus spend.

### Files in this v4 pack

```
writer-review-pack/
├── README.md                          ← orientation (v4)
├── CHANGELOG.md                       ← v1/v2/v3/v4 history
├── COMPOSITION_GUIDE.md               ← layout-only spec
├── WRITER_REVIEW_BRIEF.md             ← original v1 reviewer brief
├── wiring-test.js                     ← NEW v4 — constructed pipeline test, $0 spend
├── prompts/
│   ├── systemPrompt.js                ← v4 — 37KB compact kernel, 4 styles only
│   ├── userPrompt.js                  ← v3 — 7-step workflow with boringness check
│   ├── slotContracts.js               ← unchanged (4 styles × 7 cells = 28 cells)
│   ├── editorialJudge.js              ← v4 — judge prompt now uses cache_control
│   ├── batch.js                       ← v4 — judge wired into batch path
│   └── entry-point__produceContent.js ← v3 — judge retry flow
├── schema/
│   ├── packSchema.js                  ← unchanged
│   └── qualityGates.js                ← unchanged
├── inputs/
│   ├── briefDistiller.js              ← unchanged
│   ├── audienceResearchEngine.js      ← v4 — vertical-neutral query templates
│   ├── audienceResearchAgentic.js     ← unchanged (next round if needed)
│   └── orchestrator__workspaceRunner.js  ← NEW v4 — entry-point + research guard + judge routing
└── examples/
    ├── GOOD_reference.md              ← what good looks like
    ├── BAD_recent_output.md           ← v1 Opus output (old prompts)
    ├── PROOF_OUTPUT_v2.md             ← v2 agent-reasoned plan (style target)
    ├── ACTUAL_TEST_RUN_v3.md          ← NEW v4 — real Opus + Sonnet judge trace + Fichtean
    └── REFERENCE/                     ← design tool screenshots
```

---

## v3 — 2026-04-26 — full architectural rebuild

The v2 review (GPT-5) confirmed v1 surgery was directionally right but
that the system was still patches on patches. v3 is a rebuild, not a patch.

### Architectural changes

1. **Compact editorial kernel replacing 16 verbose blocks.**
   `prompts/systemPrompt.js` Layer 1 (the cached stable prompt) was 110 KB
   across 16 blocks (BLOCK_1 identity / BLOCK_2 truth / BLOCK_3 no-fallback /
   BLOCK_4 narrative theory / BLOCK_6 emotional drivers / BLOCK_7 visual
   grammar / BLOCK_9 craft rules / BLOCK_10 structural / BLOCK_10B no-neutrality /
   BLOCK_11 brand principles / BLOCK_11.5 style modes / BLOCK_12 DeBono theory /
   BLOCK_15 output contract / BLOCK_16 format logic / BLOCK_17 mechanics /
   BLOCK_18 bleed guardrail). Now ~37 KB in ONE editorial kernel + slot
   contracts + platform specs. **67% reduction.** The kernel is directional,
   philosophy-committed (boring = failure), and contains: truth discipline,
   primary mission, ranked material hierarchy, DeBono lens (practical),
   Schwartz density, Fichtean shape, style modes, hook standard, eyebrow/
   marker rules, organic vs ads, surface rules, final self-edit, output
   contract.

2. **NEW Editorial Judge gate (Sonnet, mandatory).**
   `prompts/editorialJudge.js`. Runs after the mechanical quality gate
   passes. Scores the pack on 10 dimensions: hook_strength, material_choice,
   specificity, debono_fit, fichtean_movement, style_fit,
   carousel_swipe_logic, ad_variation_difference, boringness, truth_discipline.
   Pass thresholds: overall ≥8, hook ≥8, material ≥8, boringness ≥8, no
   critical_failures. On fail: returns rewrite_instruction → writer retries
   ONCE with feedback injected. On second fail: routes ALL slots to
   needs_review (existing R7 routing extended to recognize editorial fails).
   Cost: ~$0.02-0.05 per judge call (Sonnet 4.6). Worst-case Opus calls per
   topic: 4 (mechanical attempt 1 + mechanical retry + editorial retry +
   editorial retry's mechanical retry).

3. **Research sufficiency guard pre-writer.**
   `inputs/workspaceRunner.js` (the entry-point) now refuses to call Opus
   when `research.{source_excerpts, case_law, forum_snippets}` are ALL
   empty AND `audience_research.hats[*].findings[*]` lacks ammunition.
   Throws a per-slot 'failed' row with explicit reason: "insufficient
   research evidence — re-run research before content production". Stops
   Opus from being asked to make excellent content from empty inputs (which
   is how you get safe, boring filler).

4. **DeBono as reader-entry lens, not evidence prison.**
   Audience handoff wording changed:
   - Was: "AUDIENCE HAT FINDINGS — read in full for the hat you choose"
   - Now: "AUDIENCE HAT FINDINGS — read all hats before choosing. The chosen hat is the editorial lens, but evidence may come from any hat."
   - Was: "recommended_pairings (synthesis-ranked — YOU PICK ONE based on this topic)"
   - Now: "recommended_pairings (shortlist — prefer when useful, but choose the pairing that creates the strongest reader-entry point)"

5. **userPrompt.js workflow rewritten as 7 explicit steps.**
   STEP 1 INVENTORY THE MATERIAL → STEP 2 CHOOSE DEBONO × SCHWARTZ FRAME →
   STEP 3 DEFINE PACK STRATEGY → STEP 4 MAP THE FICHTEAN ARC →
   STEP 5 WRITE EVERY REQUESTED SLOT → STEP 6 BORINGNESS CHECK →
   STEP 7 FINAL MECHANICAL CHECK. The Boringness Check (step 6) is new —
   explicit rewrite trigger before emission.

### What got DELETED from systemPrompt.js

```
BLOCK_1_IDENTITY                    (verbose; folded into kernel preamble)
BLOCK_2_TRUTH_DISCIPLINE            (verbose; replaced by kernel §1)
BLOCK_3_NO_FALLBACK                 (verbose; folded into kernel §1)
buildNarrativeTheoryBlock           (Fichtean theory; replaced by kernel §6)
buildAllDriversBlock                (5 emotional drivers; replaced by kernel §4 DeBono)
buildVisualGrammarBlock             (essential rules folded into kernel §11)
buildCraftRulesBlock                (essential rules folded into kernel §11)
BLOCK_10_STRUCTURAL_DISCIPLINE      (replaced by kernel §6 + §7)
BLOCK_10B_NO_NEUTRALITY             (collapsed into kernel §2)
buildBrandPrinciplesBlock           (legacy Shorts-pipeline content)
buildStyleWritingModesBlock (11.5)  (replaced by kernel §7)
buildDeBonoSchwartzTheoryBlock (12) (replaced by kernel §4 + §5)
BLOCK_15_OUTPUT_CONTRACT            (replaced by kernel §13)
BLOCK_16_FORMAT_LOGIC               (replaced by kernel §6 + §10)
BLOCK_17_CANONICAL_EXAMPLES         (mechanics folded; no domain examples)
BLOCK_18_EXAMPLE_GUARDRAIL          (no examples to guard against)
```

Plus 8 unused imports cleaned out.

### What got KEPT (post-kernel, in stable layer)

```
buildSlotContractsBlock()    (per-style × format × role — Zod-enforced laws)
BLOCK_14_PLATFORM_SPECS      (every platform's hard rules)
```

### What got KEPT (dynamic layers — caller-provided)

```
buildOutputConfigDynamicBlock(outputConfig)
buildBrandContextDynamicBlock(brand_rules)
buildBrandPaletteSection(palette, style_language)
buildOptionalDesignSystemBlock(brandKit)
buildBrandHandoffDynamicBlock(handoff, brandProfile)  // NEW wording
```

### Retry flow (worst case 4 Opus calls)

```
Attempt 1: Writer
  → Zod parse + mechanical gate
  if mechanical fails → mechanical retry (attempt 2)
Attempt 2: Writer with mechanical correction
  if mechanical fails → mark _quality_bypass, hand to editorial judge
  if mechanical passes → editorial judge

If judge passes → return.
If judge fails:

Attempt 3: Writer with editorial rewrite_instruction injected
  → Zod parse + mechanical gate
  if mechanical fails → one mechanical repair allowed (attempt 4)
Attempt 4: Writer with mechanical correction after editorial retry
  → editorial judge (final)
  if either fails → route all slots to needs_review
```

### Sonnet judge cost calibration

Per-topic worst case if both judges fire:
- Writer attempts: 4 × $1.50 ≈ $6.00 (Opus 4.7)
- Judge attempts: 2 × $0.05 ≈ $0.10 (Sonnet 4.6)
- Total: ~$6.10

Per-topic happy path (1 writer + 1 judge pass):
- 1 × $1.50 + 1 × $0.05 ≈ $1.55

The judge cost is negligible relative to the value of catching boring
output before it ships.

### Important: PROOF_OUTPUT_v2.md is NOT mechanically valid

GPT-5's note: the v2 proof's carousel cover headline contains "$340" but
its `_fact_refs` is empty. The updated gate now checks carousel headlines
for specifics, so it would fail. PROOF_OUTPUT_v2.md is a STYLE TARGET, not
a valid test fixture.

### Files in this v3 pack

```
writer-review-pack/
├── README.md                          ← orientation (updated for v3)
├── CHANGELOG.md                       ← v1 / v2 / v3 history (this file)
├── COMPOSITION_GUIDE.md               ← layout-only spec (unchanged)
├── WRITER_REVIEW_BRIEF.md             ← original v1 reviewer brief
├── prompts/
│   ├── systemPrompt.js                ← v3 — 37 KB compact kernel
│   ├── userPrompt.js                  ← v3 — 7-step workflow
│   ├── slotContracts.js               ← unchanged (Zod-enforced laws)
│   ├── editorialJudge.js              ← NEW v3 — Sonnet judge module
│   └── entry-point__produceContent.js ← v3 — 4-call retry flow
├── schema/
│   ├── packSchema.js                  ← unchanged
│   └── qualityGates.js                ← unchanged
├── inputs/
│   ├── briefDistiller.js              ← unchanged
│   ├── audienceResearchEngine.js      ← unchanged (research generalization deferred)
│   └── audienceResearchAgentic.js     ← unchanged
└── examples/
    ├── GOOD_reference.md              ← what good looks like
    ├── BAD_recent_output.md           ← v1 Opus output (old prompts) + violations
    ├── PROOF_OUTPUT_v2.md             ← v2 agent-reasoned plan (style target only — not mechanically valid)
    └── REFERENCE/                     ← design tool screenshots
```

---

## v2 — 2026-04-26 — post-first-review surgery

The first review (full version saved as `WRITER_REVIEW_BRIEF.md` + the
external GPT-5 review reproduced in `examples/EXTERNAL_REVIEW_v1.md` if
present) identified that the writer was being trained every call on a
narrow legal/Amazon-seller risk register. This commit applies the
prioritized fixes from that review.

### What changed

| # | Fix | Files touched |
|---|---|---|
| 1 | Removed Amazon/legal worked examples from `userPrompt.js` (Fuzzy Gang / Bolger / Chinese supplier / Amazon-served-you patterns) | `prompts/userPrompt.js` |
| 2 | Replaced "Hook Quality Contract" (5 universal rules) with "Material Selection Contract" (pick strongest material for THIS audience under THIS hat × awareness, render in THIS style) | `prompts/userPrompt.js` |
| 3 | Added Block 11.5: STYLE WRITING MODES — per-language editorial mode (brutalist=compression, quiet=restraint, duotone=human moment, magazine=authority) plus per-style sentence rhythm rules | `prompts/systemPrompt.js` |
| 4 | Removed canonical-5 hook mechanism contradiction. systemPrompt previously forbade templates AND required one of 5 named hook moves AND 3 named ad mechanisms. Variations now differ by leading material type (pain / proof / scenario / objection / outcome / contrast). | `prompts/systemPrompt.js` (Block 16), `prompts/userPrompt.js` |
| 5 | **Block 17 shrunk from 434 lines → 95 lines.** Three vivid worked examples (precision stamping / bull-kelp / antique bookbinding) replaced with structure-only mechanics reference. Domain bleed removed. | `prompts/systemPrompt.js` |
| 6 | Aligned Meta description cap (was 30 in prompts, 90 in schema) → 90 across the board | `prompts/userPrompt.js`, `schema/packSchema.js`, `prompts/systemPrompt.js` |
| 7 | Pass `_fact_refs` into headline/eyebrow gate checks (headlines often carry the strongest specific claim) | `schema/qualityGates.js` |
| 10 | Style-sensitive sentence surface rules (was: universal "no semicolons / under 15 words" — flattened quiet/magazine; now defers to Block 11.5) | `prompts/userPrompt.js` |

### Out of scope (deeper work, deferred)

- **#8** — Research density visibility (small, nice-to-have)
- **#9** — Audience research generalization (research engine still has marketing/SaaS/legal-loaded query templates — separate change)
- **#11/#12** — Slot-contract facet_notes editorial behavior — Block 11.5 covers this at a higher level; facet_note enrichment would be belt-and-braces
- **Editorial quality evaluator** — reviewer's "later"

### Total system prompt size

**Before:** ~140 KB
**After:** ~121 KB

Net smaller despite adding Block 11.5 — Block 17's 340-line reduction more than offset the new content.

### What the reviewer should look at this round

1. **`examples/PROOF_OUTPUT_v2.md`** — a complete plan JSON produced by an agent (not Opus) reading the new prompts. Demonstrates the prompts CAN produce reference-register copy without an Opus call. Compare against `examples/BAD_recent_output.md` to see the editorial shift.

2. **`prompts/systemPrompt.js` Block 11.5** — the new per-style writing modes block. Verify the editorial register is correct for each language and that the style-sensitive surface rules don't contradict each other.

3. **`prompts/userPrompt.js` Step 3** — the new Material Selection Contract. Verify it's truly industry-neutral (no "Bolger", no "vendor agreement", no "ROAS"). Material types listed are abstract by intent.

4. **`prompts/systemPrompt.js` Block 17** — verify the new mechanics-only reference covers what Opus actually needs (fact_refs indexing, marker word rules, pack tuple shape, series-vs-alternative, card sequencing, palette hue names) without teaching domain.

5. **`prompts/systemPrompt.js` Block 16** — verify the hook-mechanism contradiction is fully gone. Variations now lead with different MATERIAL TYPES, not labeled mechanisms.

### Suspected remaining issues

- `inputs/audienceResearchEngine.js` and `inputs/audienceResearchAgentic.js` still contain marketing/SaaS/legal-loaded query templates and example assertions. The writer can only be as multi-industry as the research that feeds it. Reviewer's #9 — deferred to a separate pass.
- The PROOF output in `examples/PROOF_OUTPUT_v2.md` was reasoned-through by an agent reading the prompts, not by Opus. Whether Opus on actual call produces output of similar register is the next live test, not yet run (Stuart's preference: prompt structural review first, AI call last).

---

## v1 — 2026-04-26 — initial pack

First-pass bundle of writer-related code + docs + bad/good output examples for external review. See `WRITER_REVIEW_BRIEF.md` for the original reviewer brief.
