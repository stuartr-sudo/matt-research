# v6 Updates — only the files that changed since v5

This folder is a **delta**, same pattern as `v5-updates/`. Every file here
is a v6 change against v5. The full pack still lives one level up at
`writer-review-pack/`.

If a file is NOT in this folder, it did NOT change in v6:

- `prompts/systemPrompt.js`           — kernel §6 Carousel Swipe Contract was added in v5; unchanged in v6
- `prompts/slotContracts.js`          — unchanged since v3
- `schema/packSchema.js`              — `buildSingleEmissionSchema` was added in v5; unchanged in v6
- `schema/qualityGates.js`            — unchanged
- `inputs/briefDistiller.js`          — unchanged

> **Note on the indexing-staleness GPT-5 flagged:** the indexed snapshot
> for `index.js` was missing `runEditorialJudge` / `repairCarouselEmission`
> imports, and the indexed `systemPrompt.js` was the old block-based file.
> Production (and the files in this pack) are correct — `index.js` lines
> 26-27 import both judge + repair, and `systemPrompt.js` line 36
> begins the editorial kernel. v6 sources here reflect production reality.

---

## v6 closes the 5 must-fix issues GPT-5 raised on v5

Every change below is traceable to a numbered point in GPT-5's v5 review.
Read top to bottom; the judge-blindness fix (#1) is the highest-impact.

---

## 1. `prompts/editorialJudge.js` — judge gets the actual material

**v5 regression GPT-5 caught:** `buildJudgeUserMessage` gave Sonnet only
the topic, brand context, audience summary, recommended pairings, and
hat finding _counts_ — but not the actual `source_excerpts`,
`case_law`, `forum_snippets`, or hat findings the writer had access
to. Result: Sonnet could not reliably score `material_choice` or
`strongest_available_material_not_used`. Sonnet would have to guess
what was available, and silently downgraded both scores to "OK" any
time the writer's chosen material sounded plausible — even when a
much stronger named-court verdict or dollar-magnitude forum quote
was sitting one slot away. The v3 real test happened to land on a
case where the audience summary itself was rich enough for Sonnet
to cite Lenoge / Fuzzy Gang / Oberdorf; on a thinner summary it
would have passed material_choice and never asked.

**v6 fix:**

1. `runEditorialJudge` accepts a new `brandHandoff` arg.
2. `buildJudgeUserMessage` accepts the same and inserts an
   **AVAILABLE SOURCE MATERIAL** block right before the chosen
   pairing block. Layout:

   ```
   [s:0] {title}
   {full_text_cleaned ≤ 900 chars}
   [s:1] ...
   [c:0] {case_name} — verdict: {verdict}
   {snippet ≤ 900 chars}
   [f:0] ({source_url}) {snippet}
   [p:0] {paa question}
   [h:white:0] {raw_ammunition or verbatim_quote or magnitude or ...}
   [h:red:0] ...
   ```

   Capped per-section (6 source_excerpts, 8 case_law, 8 forum,
   6 paa, 5 hat findings per hat, 900 chars each) so total payload
   stays well under 30 KB and Sonnet's attention isn't diluted.

3. The block tells Sonnet explicitly: "score material_choice
   against THIS evidence set. If the pack reaches for weaker
   material when stronger material was available here, that is a
   material_choice fail. Cite the specific [s:i] / [c:i] / [f:i] /
   [p:i] / [h:hat:i] reference in `strongest_available_material_not_used`
   so the rewrite instruction can name it."

4. When research arrays are empty AND there are no per-hat findings,
   the block is replaced with a brief "(none — score
   material_choice against audience summary only; flag
   `strongest_available_material_not_used` as N/A)" note. The
   judge isn't asked to flag missing material when there is none.

Also in this file:

5. **`normalizeJudgeResult(result, outputConfig)` extracted to a
   pure exported helper.** Was previously inline inside
   `runEditorialJudge`. The DI judge mocks in the smoke test
   bypass `runEditorialJudge` entirely, so they never exercised
   the threshold re-derivation. Now the smoke test imports the
   helper directly and runs 19 unit tests against it (Phase 9 in
   the smoke test output).

6. **Soft-boring fail logic now uses craft dimensions, not a
   redundant hard-fail check.** The v5 logic paired `boringSoftZone`
   (5-7) with `hook<8 || material<8 || truth<8`, which was redundant
   because hook/material/truth below 8 are already pack-level hard
   fails. The new pairing uses `specificity<7 || debono<6 ||
   fichtean<7 || styleFit<7` so a pack with strong hook/material/truth
   but weak craft and lukewarm boringness still triggers a rewrite.

---

## 2. `prompts/entry-point__produceContent.js` — repair re-runs mechanical gate

**v5 gap GPT-5 caught:** the repair path validated each repaired
emission via `buildSingleEmissionSchema` (single-slot Zod), but never
re-ran:

- `packSchema.parse(repairedPack)` — full-pack tuple positional check
- `runPackQualityGate(repairedPack, ...)` — em-dash detection, fact-ref
  grounding, marker-word presence, forbidden-term sweep, etc.

A repaired carousel could therefore introduce a critical violation
(em-dash, missing _fact_refs, marker-word mismatch, etc.) that the
editorial judge would not catch — judge isn't a mechanical-quality
gate.

**v6 fix:** after replacing the repaired emission(s) in
`pack.outputs[]`, the path now:

1. Re-parses through the full `packSchema`. If Zod fails, returns
   immediately with `_editorial_judge.repair_zod_failure: true` for
   needs_review routing.
2. Re-runs `runPackQualityGate(reparsedPack, { brandKit, brandHandoff,
   topic, outputConfig })`. If any critical violation, returns with
   `_editorial_judge.repair_mechanical_failure: true` + the gate's
   `critical_failures` summary, again for needs_review.
3. Only on a clean re-parse + clean gate does it re-run the editorial
   judge for the final verdict.

The result also now carries `_quality_gate: repairedGate` on the
happy path, so postmortem can audit the post-repair gate verdict the
same way the inline path can.

Also: this file's three `callJudge` sites all pass `brandHandoff: handoff`
(see fix #1 above) and the recursive `produceContent` retry call
forwards `brandHandoff` through too — so the post-retry judge sees the
material on the second pass even when DI hooks are in play.

---

## 3. `inputs/orchestrator__workspaceRunner.js` — batch path writes failed rows + usable-outputs gate

**v5 gap GPT-5 caught:** when the batch path's research-sufficiency
guard fired, the code did `continue;` and trusted "the runner's
existing per-item failure path will write failed rows." That comment
was wrong — the existing failure path only triggers when
`brand_handoff` is **missing**. In the insufficient-research case
`brand_handoff` IS present (just empty), so the item silently
disappeared from the run. Operator saw a run with N-1 outputs and no
explanation for the missing one.

**v6 fix:**

1. The batch-path sufficiency guard now mirrors the inline path
   exactly — writes a `status='failed'` row to `workspace_run_outputs`
   per slot per platform for that item BEFORE continuing.
2. **`processContentProducerBatchCompletion` now applies the same
   usable-outputs gate as the inline path** before flipping run
   status to 'completed'. A batch where every row failed now gets
   `status='failed'` instead of "completed with no usable outputs"
   (which was a contradictory UI signal).

---

## 4. `inputs/audienceResearchAgentic.js` + `inputs/audienceResearchEngine.js` — schema/prompt alignment + remaining vertical-specific text

**Three changes:**

### 4A. BlueFinding `decision_stage` enum aligned with planner prompt

Planner prompt declared tags `discovery / evaluation / approval /
objection_handling / decision / post_decision_review`. Schema enum
still had `close / expansion` (B2B-SaaS-procurement-loaded). Extractor
Zod would fail on any planner-tagged finding using `decision` /
`post_decision_review`.

**v6:** both `audienceResearchAgentic.BlueFinding` and
`audienceResearchEngine.BlueFinding` now use the universal six:
`discovery / evaluation / approval / objection_handling / decision /
post_decision_review`. Identical across both engines.

### 4B. Red planner — Amazon subreddits removed

The Iter 2+ guidance still hardcoded `r/AmazonSeller, r/FulfillmentByAmazon,
r/shopify` as "narrow-vertical subreddit paths." For an insurance
brand or healthcare practice these are noise.

**v6:** replaced with "narrow-vertical subreddit paths drawn from the
brief's industry_keywords / vertical_domains, OR discovered from
iter-1 evidence (the strongest scar-bearing thread usually links into
a tight community subreddit)." Do NOT hardcode subreddits — pick them
from the audience the brief describes.

### 4C. Planner user message receives industry_keywords + vertical_domains

The planner prompts told planners to use `verticalDomains` from the
brief when supplied, but `plannerUserMessage` did NOT include those
fields. So the planner couldn't see them and couldn't act on them.

**v6:** plannerUserMessage now injects:

```
INDUSTRY KEYWORDS: {brief.industry_keywords.join(', ')}
VERTICAL DOMAINS (use as include_domains for vertical-specific queries): {brief.vertical_domains.join(', ')}
```

when those fields are non-empty. Planner can now actually use them.

(`audienceResearchEngine.js` already received them via brand-profile
brief construction in v4 — no further change needed there beyond the
enum alignment in 4A.)

---

## 5. `prompts/userPrompt.js` — two contradictions removed

### 5A. Carousel describeSlot: "hook on slide 1" → "rupture/hook on slide 0 (cover)"

The describeSlot block still said "hook on slide 1" while kernel §6
correctly says slide 0 is the cover/rupture. Direct contradiction —
Opus reading both would oscillate.

**v6:** "The deck carries the Fichtean Curve across slides — rupture/hook
on slide 0 (cover), pressure through interior slides, resolution on
the last slide. See kernel §6 Carousel Swipe Contract for the per-slide
function map and hard tests."

### 5B. Step 5: "audience.hats[hat].findings[]" → ANY hat (lens not prison)

v5 kernel correctly says the chosen DeBono hat is the editorial **lens**,
not the evidence prison. But Step 5 still told the writer to
"ELABORATE from ... audience.hats[hat].findings[].raw_ammunition" —
implying the chosen hat's findings only.

**v6:** "...body copy ELABORATES from research.source_excerpts[].full_text_cleaned,
research.case_law[], research.forum_snippets[], and audience-research
hat findings from ANY hat (the chosen hat is the editorial LENS, not
the evidence prison — pull the strongest verbatim ammunition from
whichever hat carries it). DO NOT paraphrase summaries. Quote VERBATIM
where impactful, then unpack the implication."

---

## 6. `prompts/repairCarouselEmission.js` — kernel §13 override

The system kernel says "call `produce_content_pack` exactly once." The
repair call expects `repair_carousel_emission` instead. Without an
explicit override, Opus could try to call both or call the wrong one.

**v6:** the appended REPAIR block now ends with:

```
═══ KERNEL §13 OUTPUT CONTRACT — SUPERSEDED FOR THIS CALL ═══
The kernel says "call produce_content_pack exactly once". For this
repair call, that contract is SUPERSEDED. Do NOT call
produce_content_pack. Call repair_carousel_emission exactly once.
No prose. No explanation. The tool input is the rewritten emission.
```

---

## 7. `wiring-smoke-test.js` — Phase 9 normalizeJudgeResult unit tests + truth_discipline mock fix

**Two changes:**

1. The mocked judge results in Scenarios A/B/C used `truth_density`
   (the v3 name) instead of `truth_discipline` (the v5 name). Sonnet
   itself emits `truth_discipline`; the mocks now match.
2. New **Phase 9** runs `normalizeJudgeResult()` directly with 7
   scripted inputs (a-g) covering: strong scores, hook hard-fail,
   boringness=4 hard fail, soft-boring + craft below, soft-boring
   + strong craft (passes), carousel-only swipe fail, and defensive
   shape coercion (string scores, non-array fields, missing
   fields). 19 individual checks — proves the threshold contract
   on its own without any Anthropic spend.

**Total smoke test now: 75 checks across 9 phases. 0 spend.**

Run: `node scripts/wiring-smoke-test.js`

---

## What's still NOT done in v6

Per GPT-5's verdict: **do not spend on live Opus tests yet**. The order
when we do spend is:

1. **Run one paid brutalist test against v6** to confirm the judge
   now cites specific [s:i]/[c:i]/[f:i]/[h:hat:i] references in
   `strongest_available_material_not_used`. That's the single
   highest-signal indicator that fix #1 worked.
2. **If brutalist passes**, then quiet → magazine → duotone in that
   order, ~\$3-5 each.

No other prose tuning before that test surfaces a real failure mode.

---

## v6 follow-up commits (after the live test)

### Commit 8a5eac5 — judge `MAX_TOKENS` 1500 → 4000

The live brutalist test (run `f0fecdef`, $2.18) confirmed FIX-1 strongly
— the judge cited four specific research items the writer skipped
(£100k freeze, blinding, $3,013 Miami scam, "Amazon Mafia" language).
But Sonnet's response truncated mid-string at output position ~5220
chars / line 54 → JSON parse failed → judge crashed. v5+v6 expanded
the judge to also output failed_slots[] + per-slot rewrite_instruction
+ material citations; 1500 was no longer enough headroom. 4000 fixes
this with ~3-4× margin over the longest realistic verdict.

Full trace + scoring + recommended next step in
`V6_LIVE_TEST_RESULT.md` (this folder).

### Bleed-gate scoping fix — `qualityGates.js` + smoke-test drift detector

The same live test exposed a second issue: `EXAMPLE_BLEED_TOKENS` was
flagging real research material (`bolger`, `amazon didn't get sued`,
`button battery`, etc.) as if they were the kernel's old fictional
worked examples. The kernel hasn't shipped worked examples since v3 —
the list was 100% vestigial.

**Audit:** every token in the list grepped against systemPrompt.js,
userPrompt.js, brandPalette.js, slotContracts.js, and designSystem.js
(the only modules that contribute to the v6 Opus prompt). **Zero hits.**
Confirmed: defending against a threat the v3 rebuild eliminated.

**Fix:**

1. **`schema/qualityGates.js`** — `EXAMPLE_BLEED_TOKENS` emptied. Loop
   becomes a no-op against `[]`. Severity downgraded from `critical`
   to `warning` so even if a future regression re-adds tokens, the
   gate logs in postmortem instead of killing packs. Comment explains
   the v6 audit decision so a future engineer who re-introduces worked
   examples knows to re-populate the list.
2. **`wiring-smoke-test.js`** — new drift detector at Phase 1: greps
   the live system prompt + user prompt for the 13 most-historically-bled
   tokens (`fuzzy gang`, `bolger lawsuit`, `kelp canopy`, `precision
   stamping`, `kitchen table`, `guangzhou`, `crimson cascade`,
   `$22,400 over eight months`, etc.). If any of them appear in the
   prompt, the smoke test fails with a message pointing at qualityGates.js
   to re-populate. **Catches drift at $0** before the next paid run.

The editorial judge (Sonnet) is the right gate for "this looks like
example bleed" judgments — it can read the brief AND the pack and
make a contextual call. The mechanical gate's job is hard hygiene
only (em-dashes, fact-ref shape, marker-word presence). Conflating
the two was the v6 false-positive's root cause.

Smoke test now: **76/76 pass, $0 spend.**

### Recommended next step

With both follow-up fixes in:
1. Re-run the brutalist test (~$2-4). Expected: judge completes
   without truncation, surfaces a clean `failed_slots[]` with
   `[s:i]/[c:i]/[f:i]/[h:hat:i]` citations, the writer's pack survives
   the mechanical gate (no more vestigial bleed false-positives), and
   either the whole-pack retry or carousel-only repair branch fires
   end-to-end.
2. If the run produces ready outputs OR routes to needs_review with
   detailed actionable judge feedback, FIX-1 + FIX-2 + the carousel
   contract are validated end-to-end. Move to quiet → magazine →
   duotone.

Cumulative cost so far: $2.18 of the $17 E2E budget.
