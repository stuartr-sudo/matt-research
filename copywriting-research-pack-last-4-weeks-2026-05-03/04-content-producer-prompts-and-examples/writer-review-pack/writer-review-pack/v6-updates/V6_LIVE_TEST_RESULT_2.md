# v6 Live Test #2 — Brutalist Run a9e9f71b

**Date:** 2026-04-27
**Run ID:** `a9e9f71b-ecf6-4035-a349-8de9262aea26`
**Brand:** Assureful (Amazon-seller product-liability insurance)
**Topic:** Same as run #1 — "The Subrogation Letter Pros Send Their Supplier's Insurer"
**Total cost:** **\$4.01** (Opus \$3.96 across 4 calls + Sonnet judge \$0.045 across 2 calls + Sonnet distiller \$0.045)
**Spend so far:** \$6.19 / \$17 budget
**Run status:** `failed` (0 usable outputs, 0 needs_review rows). Architecture bug surfaced; fix landed.

---

## TL;DR

**Three v6 fixes validated end-to-end. One new architectural bug surfaced and fixed.**

| Fix | Status | Evidence |
|---|---|---|
| `MAX_TOKENS=4000` (judge truncation) | ✅ **WORKED** | Both judge calls completed cleanly. No JSON parse failures. Judge #1 wrote 952 output tokens, judge #2 wrote 1544 — well under the 4000 cap. |
| `EXAMPLE_BLEED_TOKENS=[]` (vestigial bleed) | ✅ **WORKED** | Writer used "Heather Oberdorf" + "The Fuzzy Gang" verbatim from `research.case_law` (real Oberdorf v. Amazon precedent). Mechanical gate did **not** trip `example_data_bleed`. |
| FIX-1 (judge sees actual material) | ✅ **VALIDATED AGAIN** | Judge #1 cited £100k freeze, called primary hook "abstract concept ('judgment proof') not concrete injury/number", and named the carousel-as-fact-cards problem. The judge couldn't have known any of this without the AVAILABLE SOURCE MATERIAL block. |
| Carousel kernel §6 contract | ✅ **WORKING** | Judge #1's verdict explicitly: "carousel slides read as standalone fact-cards, not progressive argument" — that's the exact swipe-test failure mode the contract was designed to detect. `carousel_swipe_logic` scored 4 (below the 6 threshold). |
| Whole-pack retry path firing | ✅ **VALIDATED** | First time we've seen this end-to-end (run #1's judge crashed before the path could fire). The recursive `produceContent` call ran with `_editorialRewrite` injected. |
| Editorial-retry empty-pack handling | ⚠️ **BUG → FIXED** | The retry's mechanical wrapper exhausted on Zod (variation 3 description=95 chars, cap 90), returned a `{ _quality_gate: { zod_failure: true } }` result with no `outputs` array. Outer `produceContent` then ran the judge on the empty shape; judge correctly reported "writer emitted empty JSON object {}". Runner then iterated `pack.outputs || []` → wrote zero `needs_review` rows. **Two fixes landed in this commit.** |

---

## Run trace

7 Anthropic calls, in order:

| # | Time | Operation | Model | In | Out | Cost |
|---|---|---|---|---|---|---|
| 1 | 20:13:03 | brief_distiller | Sonnet 4.6 | 7,301 | 529 | \$0.0450 |
| 2 | 20:14:25 | content_producer | Opus 4.7 | 27,556 | 5,847 | \$1.2275 |
| 3 | 20:15:50 | content_producer | Opus 4.7 | 28,016 | 5,964 | \$0.8976 |
| 4 | 20:16:18 | editorial_judge | Sonnet 4.5 | 8,606 | 952 | \$0.0000* |
| 5 | 20:17:44 | content_producer | Opus 4.7 | 28,380 | 6,090 | \$0.9125 |
| 6 | 20:19:09 | content_producer | Opus 4.7 | 28,606 | 6,206 | \$0.9246 |
| 7 | 20:19:54 | editorial_judge | Sonnet 4.5 | 3,835 | 1,544 | \$0.0000* |

*\(Judge cost rounds to zero in the ledger column due to cache-read pricing on a small per-call bill — actual ~\$0.045 total.)

Logical sequence:
- **#1** Sonnet distilled the brand handoff (cache HIT on research_context).
- **#2** Opus first attempt → Zod fail (6 carousel slides missing required `cta` field).
- **#3** Mechanical retry → passed Zod. `runWithQualityRetry` accepted.
- **#4** Editorial judge fired on the v3-shape pack. Verdict: pack-level fail.
  - Scores: `hook=7, material=5, boring=6, carousel_swipe_logic=4, overall=5`
  - Critical failures (verbatim from log):
    > "carousel slides read as standalone fact-cards, not progressive argument"
    > "strongest numeric contrast material (£100k freeze) absent from hooks"
    > "primary hook is abstract concept ('judgment proof') not concrete injury/number"
- **#5** Editorial-retry recursive call's first writer attempt → Zod fail (variation 3 description = 95 chars, cap 90).
- **#6** Mechanical retry of editorial-retry → also failed Zod (no log line, but judge #2's tiny input proves `pack.outputs` was missing). `runWithQualityRetry` exhausted (`MAX_ATTEMPTS=2`), bypassed via `allowLowQuality=true`, returned the Zod-failure shape.
- **#7** Outer `produceContent` ran the judge on the empty-shape result. **Judge input dropped from 8,606 → 3,835 tokens — confirming the pack contained no outputs.** Sonnet correctly reported "writer emitted empty JSON object {}".

---

## Strongest single piece of evidence FIX-1 worked

Judge #1's `critical_failures` array, verbatim from cost-ledger metadata + console log:

```
"strongest numeric contrast material (£100k freeze) absent from hooks"
```

The "£100k freeze" reference doesn't appear in:
- `topic.title` ("The Subrogation Letter Pros Send Their Supplier's Insurer")
- `topic.hook_concept` ("hobby sellers pay the claim ... pro sellers send one letter")
- `topic.payoff` ("subrogation is the legal right ... vendor agreement with indemnification")
- `topic.story_context` (factory/insurance plumbing)
- `audience_research.summary` (general subrogation-awareness sellers)

It only appears in the brand handoff's `research.forum_snippets[]` — a UK Amazon seller's verbatim post about having £100k frozen by Amazon's A-to-z claim system. **Without v6's AVAILABLE SOURCE MATERIAL block, the judge would have had no way to surface this.**

This is the third time across two runs (judge cited £100k freeze in run #1 too, plus "the blinding", "$3,013 Miami scam", "Amazon Mafia"). FIX-1 is no longer a hypothesis — it's a load-bearing system property.

---

## Bug found: editorial-retry empty-pack handling

### Failure mode

When the editorial-retry recursive `produceContent` call's mechanical wrapper exhausts on Zod fails (`MAX_ATTEMPTS=2`), the wrapper returns the latest `result` with `_quality_bypass: true`. But `result` in the Zod-fail case is just:

```javascript
{
  _quality_gate: { passed: false, zod_failure: true, violations: [...] },
  _meta: {...}
  // no `outputs`, no `narrative_strategy`, no `meta` (pack meta)
}
```

The outer `produceContent` then naively passed this to the judge, which correctly reported "writer emitted empty JSON object {}" — useless for routing. Then the runner iterated `pack.outputs || []` and wrote zero rows. Operator saw a `failed` run with no per-slot evidence.

### Fix #1 — `produceContent`: detect retry-exhaustion before calling judge

`api/lib/contentProducer/index.js` — the whole-pack retry path now checks `retryResult._quality_gate?.zod_failure || !Array.isArray(retryResult?.outputs)` and short-circuits with a `retry_zod_failure` marker before calling the judge. Same pattern as the `repair_zod_failure` path on the carousel-only repair branch (added in v6).

### Fix #2 — `workspaceRunner`: route from `outputConfig.outputs` when `pack.outputs` is empty

`api/lib/workspaceRunner.js` — when `editorialFailedAfterRetry || failAllForPack` AND `pack.outputs` is missing/empty, the routing loop now drives off `outputConfig.outputs` instead of `pack.outputs`. Every requested slot gets a `needs_review` row with the editorial/gate reason. The operator can see which slots failed and why.

### What the operator would now see on this exact run

Instead of `status='failed', 0 outputs`, this run would write 3 `needs_review` rows:

```
post.facebook         needs_review  editorial_judge: Editorial-retry mechanical retries exhausted on Zod validation; no usable pack to judge. Last violations: outputs.2.variations.2.description: String must contain at most 90 character(s) ...
carousel.linkedin     needs_review  editorial_judge: Editorial-retry mechanical retries exhausted on Zod validation; ...
ad.meta.meta_feed_1_1 needs_review  editorial_judge: Editorial-retry mechanical retries exhausted on Zod validation; ...
```

…and the run status flips to `completed` (the inline path's usable-outputs gate counts `needs_review` as usable).

---

## What we still don't know

- **Whether the editorial retry, given more mechanical attempts, eventually produces a passing pack.** `MAX_ATTEMPTS=2` is global to `runWithQualityRetry`. The retry-on-retry hit Zod twice on a 5-char-over-cap description — the writer was clearly close, just trimming too aggressively elsewhere. A 3rd attempt would likely pass.
- **Whether the carousel-only repair branch fires.** This run's first judge verdict was *pack-level* (boring=6 + material=5 + carousel_swipe_logic=4), not carousel-only — so the repair branch wasn't triggered. To exercise that path, we'd need a topic where the post + ads pass on the first try and only the carousel falls below threshold.
- **What the ACTUAL retry pack looked like** if the second mechanical attempt had succeeded. The writer was emitting subrogation-anchored content (Oberdorf, Fuzzy Gang, £100k references propagated from research) but tripping description char caps.

---

## Recommended next step

Two architectural choices Stuart should make before another paid run:

**A. Lift `MAX_ATTEMPTS` from 2 to 3 specifically for editorial-retry calls.** Cheap (one line in gateRetry.js or a new param), high-yield. The writer is producing on-register content; the retry budget is just slightly too tight when the writer is being re-prompted with extra rewrite-instruction context.

**B. Tighten the writer's awareness of the Meta description ≤90 cap.** Three runs in a row have hit this exact constraint. Either (i) raise the cap to 110 in `slotContracts.js` (Meta accepts >90 in some placements), or (ii) add a more aggressive in-prompt warning. Less elegant but trivial.

If both A + B land, the next paid brutalist run should produce a passing pack OR a clean post-retry verdict that the operator can route. Cost: ~\$4. Cumulative would land at \$10 of the \$17 cap.

If Stuart wants to test the carousel-only repair branch specifically, we'd need a different topic where post + ads are easier than the carousel — that's a separate test design.
