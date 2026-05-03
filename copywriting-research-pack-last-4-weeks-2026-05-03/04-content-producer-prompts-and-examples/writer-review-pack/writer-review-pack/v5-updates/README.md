# v5 Updates — only the files that changed since v4

This folder is a **delta**. Every file here is a v5 change against v4.
The full pack still lives one level up at `writer-review-pack/` —
this subfolder exists so a reviewer can read the v5 deltas without
diffing against v4 to find them.

If a file is NOT in this folder, it did NOT change in v5 (e.g.
`slotContracts.js`, `batch.js`, `audienceResearchEngine.js`,
`briefDistiller.js`, `qualityGates.js`, every doc file).

The change for each file is below in the order GPT-5's brief listed
them. Read top to bottom — the carousel architecture is the headline
change; everything else is plumbing or generalization.

---

## 1. `prompts/systemPrompt.js` — kernel §6 Carousel Swipe Contract

**Was missing in v4:** the kernel had a generic "Fichtean curve across
slides" line for carousels. Nothing forced a per-slide function or
sequence-of-dependencies. Sonnet judge could see slides read like
standalone tips, but the writer had no rule to violate.

**v5:** kernel §6 now contains the **CAROUSEL SWIPE CONTRACT**:

- **Per-slide function map** for the canonical 8-slide deck:
  rupture → incident → proof → consequence → false-belief-break →
  mechanism → condition → resolution
- **Compression rules** for shorter decks (3/5/7-slide variants
  collapse functions, never delete them)
- **Hard tests** the writer must pass before emitting:
  - "Could slide N be removed without breaking N+1?" — if yes, fail.
  - "Does slide N create the need for N+1?" — if no, fail.
  - "Are slides standalone tips?" — if yes, fail.

Search for `CAROUSEL SWIPE CONTRACT` in the file to jump to it. Phantom
`MODERNIST_EDITORIAL` in §7 was already removed in v4 — kept that.

---

## 2. `prompts/userPrompt.js` — Step 3 Carousel rewrite

**Was missing in v4:** Step 3 said "Apply Fichtean curve across slides"
which Opus interprets as decorative narrative arc, not load-bearing
sequence.

**v5:** Step 3 is now a **sequence-of-dependencies** block. The writer
must:

1. **Assign a function** to each slide from the function map (the
   same one in kernel §6).
2. **Verify the swipe test**: each slide must create the need for the
   next one. Standalone tips fail.
3. **Run the hard tests** on the deck before emitting:
   "Could slide N be removed?" → "Slide N is weak."

Search for `STEP 3 — CAROUSEL` in the file.

---

## 3. `prompts/editorialJudge.js` — slot-scoped failures + tiered thresholds

**Was missing in v4:** judge returned one global pass/fail. A weak
carousel (carousel_swipe_logic = 4) killed the entire pack even when
the post and ads were strong. v4's whole-pack retry then rewrote
post + ads too, wasting Opus tokens.

**v5 changes:**

1. **JUDGE_SYSTEM_PROMPT** updated — judge is now told to return
   `failed_slots[]` (each entry: `slot_key`, `rewrite_instruction`)
   and `pack_level_failure: bool`.

2. **Re-derive logic** — after Sonnet returns, the runner re-derives
   `failed_slots[]` authoritatively from the scores. Any slot whose
   contract score (carousel_swipe_logic, ad_variation_distinct)
   misses its threshold gets added even if Sonnet forgot to include
   it. This kills judge drift — Sonnet can't "forget" a slot failed.

3. **Tiered thresholds** replace the global ≥8:
   ```
   PASS_HOOK_HARD             = 8   // hook_strength
   PASS_MATERIAL_HARD         = 8   // material_choice
   PASS_TRUTH_HARD            = 8   // truth_discipline
   HARD_FAIL_BORINGNESS       = 4   // ≤4 = pack-level fail
   SOFT_FAIL_BORINGNESS_LOW   = 5
   SOFT_FAIL_BORINGNESS_HIGH  = 7   // 5-7 = pass only if no critical_failures
   PASS_CAROUSEL_SWIPE        = 6   // slot-scoped
   PASS_AD_VARIATION          = 6   // slot-scoped
   ```

4. **`cache_control: ephemeral`** on the judge system prompt — the
   ~4KB judge prompt is identical across every pack in a run, so the
   second judge call (retry verdict) reads it from cache at ~10% of
   first-call price. Already in v4; mentioning here because if you're
   reading this file you'll see it.

---

## 4. `prompts/repairCarouselEmission.js` — NEW

**Why it exists:** when the judge fails ONLY on a carousel slot
(post + ads passed register), retrying the whole pack via
`produceContent`'s recursive call wastes ~\$1.50 of Opus tokens —
post + ad emissions get rewritten too.

**What it does:** fires a smaller Opus call that emits ONE carousel
emission via `buildSingleEmissionSchema` (a single-slot schema, not
the full pack tuple). The runner replaces only the failed carousel
emission in the original pack. Post + ads kept verbatim.

**Cost:** ~\$0.40-\$0.80 per repair vs ~\$1.50 for whole-pack retry.

**Schema handling:** same prefixItems-vs-items draft 2020-12 conversion
as `produceContent` (Anthropic enforces draft 2020-12; zod-to-json-schema
emits draft-7 array `items` for tuples — must walk + upgrade).

**Prompt structure:** reuses the full system prompt (kernel + slot
contracts + platform specs) so the cache stays warm, then appends a
**CAROUSEL REPAIR** block citing the judge feedback + the original
failed emission for diff context. Tool name: `repair_carousel_emission`.

---

## 5. `schema/packSchema.js` — `buildSingleEmissionSchema` export

**One new export** at the bottom of the file (the rest of the schema
is unchanged from v4):

```javascript
export function buildSingleEmissionSchema(outputConfigSlot) {
  const slot = { ...outputConfigSlot, style_language: outputConfigSlot.style_language };
  if (slot.format === 'post')     return buildPostEmission(slot);
  if (slot.format === 'carousel') return buildCarouselEmission(slot);
  if (slot.format === 'ad')       return buildAdEmission(slot);
  throw new Error(`buildSingleEmissionSchema: unsupported format ${slot.format}`);
}
```

Used by `repairCarouselEmission.js` so the writer emits just one
emission, not the whole pack. Same per-slot Zod constraints as the
full-pack schema — failed slots that pass the repair Zod check are
slot-for-slot replacements in `pack.outputs[]`.

---

## 6. `prompts/entry-point__produceContent.js` — carousel-only repair branch + DI hooks

Two changes:

### a) CAROUSEL-ONLY REPAIR PATH (the structural fix)

After the editorial judge fails on the first writer attempt,
`produceContent` now branches:

```javascript
const onlyCarouselFailed = !judge.pack_level_failure
  && (judge.failed_slots || []).length > 0
  && (judge.failed_slots || []).every((f) => String(f.slot_key || '').startsWith('carousel.'));

if (onlyCarouselFailed) {
  // Fire repairCarouselEmission per failed carousel slot,
  // replace the emission in pack.outputs[], re-judge.
} else {
  // Fall through to existing whole-pack retry path.
}
```

After repair, the judge re-runs on the patched pack to give a final
verdict. The result carries:

- `_carousel_repair: { logs, applied_to: [slot_keys] }`
- `_editorial_judge_first_attempt` (pre-repair judge result, for postmortem)
- `_editorial_judge_retried: true`
- `_editorial_judge` = the post-repair judge result (pass or fail)

### b) Test-only DI hooks

Three new optional underscore-prefixed params:

```javascript
_anthropicClient = null,  // bypasses new Anthropic({apiKey}) when set
_judgeFn = null,          // bypasses runEditorialJudge when set
_repairFn = null,         // bypasses repairCarouselEmission when set
```

All three are forwarded on the recursive retry call so the wiring
smoke test sees consistent mocks across both passes. **Production
callers MUST leave these null.** They exist exclusively for
`scripts/wiring-smoke-test.js`.

---

## 7. `inputs/orchestrator__workspaceRunner.js` — batch-path parity

Two small but high-impact changes:

### a) Brand handoff persisted by custom_id at submit

At batch submit time, the tracker now stashes a
`brand_handoffs_by_custom_id` map. At collect time:

```javascript
const persistedHandoff = claimed.metadata?.brand_handoffs_by_custom_id?.[expected.custom_id] || null;
```

**Was wrong in v4:** brandHandoff was being set to `null` at collect.
The judge then ran with no audience grounding context — its
`audience-grounded-rewrite-instruction` capability was effectively
disabled on every batch run. Inline path was unaffected because
inline keeps the handoff in scope.

### b) Research sufficiency guard on batch path

The batch path now mirrors the inline path's guard: if a batch item
has empty per-topic research AND empty audience-hat ammo, it is
skipped before being added to `contentItems`. Same "Refusing to
call Opus on empty evidence" behaviour.

---

## 8. `inputs/audienceResearchAgentic.js` — five planner prompts vertical-neutral

**Was wrong in v4:** the agentic engine's per-hat planner prompts
were heavily marketing/SaaS/B2B-loaded:

- BLACK had "HVAC owner paid \$22,400 for three leads", "agency churn
  rate", FTC enforcement queries, marketing-tagged objection enum
  (cant_prove_roi, already_have_agency, diy_with_tools)
- YELLOW had "ROAS improvement", "[Brand X] dropped CAC 41%",
  hardcoded Gartner/Forrester/IDC/eMarketer as the analyst stack,
  "venture capital funding"
- GREEN had agency methodology, productized-service references
- BLUE was almost entirely B2B-SaaS-loaded — "VP Marketing can
  approve \$5K-\$15K", deal cycle, hardcoded gartner / forrester /
  6sense / gong / chili-piper.com domains, RFP templates
- WHITE source hierarchy was tier-3 = emarketer/forrester/gartner/
  statista (marketing-tech default stack)

**v5:** all five planners rewritten using the same vertical-neutral
pattern from v4's `audienceResearchEngine.js`:

- Quality bars (specificity, magnitude, named source) preserved
- Diversification rubrics (4-of-7 evidence types) preserved
- Vertical-specific examples replaced with shape-only patterns:
  "[audience] paid \$X for Y units / hours / leads / outcomes
  (NamedSource)"
- Domain whitelists removed — planners use `verticalDomains` from
  the brief when supplied; otherwise pick category-appropriate
  sources (government data, peer-reviewed for clinical, trade
  associations, etc.) instead of defaulting to a marketing-tech stack
- `BlackFinding.objection_tags` enum generalized:
  `cant_prove_roi` → `cant_prove_outcome`,
  `already_have_agency` → `already_have_alternative`,
  `diy_with_tools` → `diy_with_existing_tools`,
  `dont_trust_ai` → `dont_trust`

Re-grep the file for `HVAC | ROAS | gartner | 6sense | chili-piper |
agency | RFP | venture capital` — the only remaining hits are the
neutralized regulator examples in BLACK ("FTC, FDA, CPSC, FAA, state
AGs, EU equivalents — adapt the regulator set to the brand's
category and jurisdiction"), which are wrapped in adapt-instructions.

---

## 9. `wiring-smoke-test.js` — mocked pipeline test (was wiring-test.js)

**Was thin in v4:** `scripts/wiring-test.js` did string inspection on
source files (does `index.js` contain `"runEditorialJudge"`?) but never
actually ran `produceContent`.

**v5:** renamed to `wiring-smoke-test.js`. Three real mocked pipeline
scenarios on top of the existing structural checks:

- **A) Happy path** — judge passes first call. Verifies 1 writer call,
  1 judge call, no retry / repair, `_editorial_judge.passed=true`.
- **B) Whole-pack retry** — judge fails pack-level on first call,
  passes on second. Verifies 2 writer calls, 2 judge calls,
  `_editorial_judge_retried=true`, `_editorial_judge_first_attempt`
  persisted.
- **C) Carousel-only repair** — judge fails on carousel slot only.
  Verifies 1 writer call (no whole-pack retry), 2 judge calls
  (pre + post repair), 1 repair call with the right slot_key +
  rewrite_instruction, `_carousel_repair.applied_to[]` populated.

Uses the new DI hooks (`_anthropicClient`, `_judgeFn`, `_repairFn`)
on `produceContent`. **Total 56 checks across 8 phases. \$0 spend.**

Run: `node scripts/wiring-smoke-test.js`

---

## What was NOT changed in v5

For completeness — these v4 files are unchanged in v5, so reviewing
them again is wasted effort:

- `prompts/slotContracts.js`        — 28 cells (4 styles × 7 roles)
- `prompts/batch.js`                — Anthropic Batch API path; judge already wired in v4
- `inputs/audienceResearchEngine.js`— non-agentic engine; already vertical-neutral in v4
- `inputs/briefDistiller.js`        — Sonnet brand-handoff distiller
- `schema/qualityGates.js`          — mechanical post-Zod validation rules
- All docs except this README + the parent CHANGELOG

## What was NOT done in v5 (deferred deliberately)

Real Opus tests for the other three styles (`quiet_editorial`,
`duotone_editorial`, `magazine_cover_portrait`) are still pending —
each is ~\$3-5 of real Opus spend. v5 fixed the architecture; the
next live-test pass will run those four styles in order
quiet → magazine → duotone per GPT-5's earlier guidance. **No prose
tuning is happening before that test.** Don't suggest prose changes
in this review pass — suggest them after the live test surfaces a
real failure mode.
