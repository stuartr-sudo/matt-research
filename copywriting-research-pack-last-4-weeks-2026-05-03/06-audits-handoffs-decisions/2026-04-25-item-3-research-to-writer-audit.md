# Item 3 audit — does the Writer receive everything it needs from the research?

**Date:** 2026-04-25
**Auditor:** Main session (Tier 1)
**Verdict:** ❌ — three real defects that have to be fixed before generating any content.

## Method

Read end-to-end:
1. `api/lib/contentProducer/userPrompt.js` — what's in the per-call user message
2. `api/lib/contentProducer/index.js` — how the call is assembled
3. `api/lib/contentProducer/systemPrompt.js` — the cached + dynamic system blocks
4. `api/lib/contentProducer/systemPrompt.js` `buildAudienceDynamicBlock()` — bridge from audience_research → system prompt
5. `api/lib/fichteanWriter/core/deBonoSchwartz.js` `buildAudienceFramingSection()` — the actual audience-evidence rendering
6. `api/lib/briefDistiller.js` — how `recommended_hat` + `recommended_awareness_stage` are selected and what audience_research data the Distiller sees
7. Live DB inspection of `brand_profiles.audience_research` for Assureful (`a662a704-67f8-4c53-82be-2ae82c813745`)

## Data flow (intended)

```
brand_profiles.audience_research  (~100KB JSON, 6 hats × findings, 8 cross_hat_insights, 5 recommended_pairings, awareness_assessment)
        │
        ├─→ briefDistiller (Sonnet 4.6)
        │     reads truncated 2500 chars of audience_research
        │     emits distilled_brief.audience_signals.{recommended_hat, recommended_awareness_stage, ...}
        │     emits distilled_brief.grounding.{key_facts, key_numbers, key_quotes, case_law}
        │     emits distilled_brief.audience_signals.{voice_of_customer, reader_questions_ranked}
        │
        └─→ contentProducer.buildSystemBlocks()
              reads brandProfile.audience_research (full)
              calls buildAudienceDynamicBlock({ brandProfile, distilledBrief })
                hatKey = distilledBrief.audience_signals.recommended_hat
                awarenessKey = distilledBrief.audience_signals.recommended_awareness_stage
                calls buildAudienceFramingSection({ awarenessKey, hatKey, hatEvidence: brandProfile.audience_research })
```

## Findings

### ❌ FINDING 1 — `buildAudienceFramingSection` shape mismatch

**Severity: Critical. The writer is NOT seeing audience evidence right now.**

`buildAudienceFramingSection` (in `api/lib/fichteanWriter/core/deBonoSchwartz.js` line 433) expects `hatEvidence` shape:
```js
{
  raw_evidence: [{ quote, source_url, source_type, verbatim, context }, ...],
  insights: [string, ...],
}
```

But the actual `brand_profiles.audience_research` shape (from the agentic engine in `api/lib/audienceResearchAgentic.js`) is:
```js
{
  hats: {
    red:    { findings: [{ verbatim_quote, source, source_url, emotion_tags, ... }], summary, coverage, content_angles },
    black:  { findings: [{ claim, evidence, source, source_url, magnitude, objection_tags, ... }], ... },
    yellow: { ... },
    green:  { ... },
    blue:   { ... },
    white:  { ... },
  },
  cross_hat_insights: [{ insight, hats_involved, type, content_angle }, ...],
  awareness_assessment: { primary_stage, confidence, reasoning, stage_distribution },
  recommended_pairings: [{ hat, awareness, rationale }, ...],
  research_brief: { ... },
  _meta: { ... },
}
```

When the contentProducer passes `brandProfile.audience_research` AS `hatEvidence`, the function reads `hatEvidence.raw_evidence?.length` → `undefined` → entire "RAW AMMUNITION" block skipped. Same for `hatEvidence.insights`. **The writer's system prompt currently has zero audience evidence for the chosen hat.**

Verified live: DB top-level keys are `hats`, `_meta`, `depth`, `version`, `researched_at`, `research_brief`, `cross_hat_insights`, `awareness_assessment`, `recommended_pairings`. NO `raw_evidence`. NO `insights`.

**Fix:** Add an adapter inside `buildAudienceDynamicBlock` (or as a separate helper) that transforms agentic-research shape → hatEvidence shape:
- For the chosen hat, pull `hats[hatKey].findings[*].verbatim_quote` (or `claim`/`evidence` for non-Red hats) → `raw_evidence[].quote`
- Pull `findings[*].source`, `findings[*].source_url`, `findings[*].context` → corresponding fields
- Set `verbatim: true` for Red findings (they ARE verbatim per the agentic schema), `false` for others
- Filter `cross_hat_insights[]` to those whose `hats_involved` includes the chosen hat → `.insight` becomes `insights[]` strings
- Also add the `recommended_pairings[]` matching the chosen hat × awareness as additional context.

### ❌ FINDING 2 — Distiller truncates audience_research to 2500 chars

**Severity: High. The hat × awareness selection is uninformed.**

`api/lib/briefDistiller.js` line 481-485:
```js
if (brandProfile?.audience_research) {
  parts.push('═══ AUDIENCE RESEARCH ═══');
  parts.push(JSON.stringify(brandProfile.audience_research, null, 2).slice(0, 2500));
  parts.push('');
}
```

Assureful's research is ~100KB JSON. 2500 chars = ~0.025% of the data. The Distiller picks `recommended_hat` + `recommended_awareness_stage` based on a tiny truncated fragment that doesn't even include the full first hat's findings, let alone:
- `awareness_assessment` (the synthesised audience stage)
- `recommended_pairings[]` (the 3-5 strongest hat × awareness combos identified by synthesis)
- `cross_hat_insights[]` (cross-hat content opportunities)

**Fix:** Replace the slice with a structured summary the Distiller can actually use:
```
═══ AUDIENCE RESEARCH ═══
AWARENESS ASSESSMENT:
  primary_stage: <stage>
  confidence: <conf>
  reasoning: <reasoning>
  stage_distribution: <dist>

RECOMMENDED PAIRINGS (in priority order):
  1. <hat> × <awareness> — <rationale>
  2. ...

CROSS-HAT INSIGHTS:
  1. [<type>] hats=<list>: <insight>
     content_angle: <angle>
  ...

PER-HAT COVERAGE SUMMARY:
  red:    <coverage> · <findings.length> findings · summary: <summary>
  black:  ...
  yellow: ...
  green:  ...
  blue:   ...
  white:  ...
```

This is a few hundred lines of plain text, not 100KB. It gives the Distiller exactly what it needs to make a sound hat × awareness selection.

### ❌ FINDING 3 — Distiller's hat selection is topic-vibe-driven, not audience-research-driven

**Severity: Medium. The Distiller's instructions don't reference recommended_pairings.**

Current Distiller prompt for `recommended_hat` (line 213-215 of briefDistiller.js):
> "Pick the single hat that best matches the topic's emotional register + the brand's tone_override."

This says nothing about the `recommended_pairings[]` produced by audience research synthesis. So even if Finding 2 is fixed (Distiller can SEE the recommended_pairings), the prompt doesn't tell it to USE them.

**Fix:** Replace the hat selection instruction with:
> "Pick the recommended_hat from `recommended_pairings[]` whose `awareness` stage best matches where THIS specific topic lands for the brand's audience. Use the topic's primary_angle + the audience research's awareness_assessment.stage_distribution to choose. The recommended_pairings list is the SYNTHESISED audience compatibility matrix — do not invent your own pairing. Only deviate if the topic genuinely doesn't fit any of the recommended_pairings (rare; document in hat_awareness_rationale)."

## Other observations (NOT defects)

- ✅ `userPrompt.js` correctly tells the AI: "recommended_hat + recommended_awareness_stage from audience_signals — dictates register + density"
- ✅ `systemPrompt.js` Block 12 correctly explains the hat × stage matrix and tells the AI: "When the brief supplies a recommended_hat and recommended_awareness_stage, thread them through the voice, hook, and close. The headline and primary_hook carry the hat's emotional register. The body's structure carries the stage's information density."
- ✅ Block 10 correctly tells the AI shape emerges from brief tension + Fichtean Curve + emotional driver + DeBono × Schwartz framing
- ✅ The full DeBono × Schwartz theory is present in cached system block 12
- ✅ Block 17 has 3 worked examples that demonstrate the framework in action
- ✅ Block 18 prevents example-bleed
- ✅ `distilledBrief` is REQUIRED (throws if missing)
- ✅ `outputConfig` is REQUIRED (throws if missing)
- ✅ Brand palette is injected as a dynamic block per-call
- ✅ All three Anthropic call sites use prompt caching with `cache_control: ephemeral` (after commit `4157b48`)

## Plan to fix

1. **Fix Finding 1 first** (~30 min) — add adapter, update `buildAudienceDynamicBlock`. This unblocks every subsequent test. The writer immediately starts seeing verbatim Reddit quotes + cross-hat insights.
2. **Fix Finding 2** (~20 min) — replace truncated JSON with structured summary in `briefDistiller.js`. The Distiller now sees the synthesis output.
3. **Fix Finding 3** (~10 min) — update Distiller's hat-selection prompt to reference recommended_pairings.
4. **Verify** (~30 min) — generate one Assureful piece and inspect the actual system prompt that Opus sees (log `system_prompt_bytes`, then dump the dynamic blocks). Confirm the audience evidence appears.

Then move to Item 4 (multi-style × multi-platform generation).
