# Writer Quality Overhaul — Spec

**Date:** 2026-04-19
**Author:** Stuart (via Claude audit)
**Status:** Draft — ready for review
**Goal:** Stop average content from shipping. Make the Fichtean Writer enforce, not suggest.

---

## Problem

The Fichtean Writer has world-class architecture (Claude Opus 4.7 everywhere, DeBono × Schwartz research, Zod tool_use, 5 emotional drivers, 6 post structures, Reviewer Pass, niche blueprints, brand mode). But the enforcement layer is passive. Generic content still ships because:

1. **Quality gates are advisory, not blocking.** Every engine runs `runFullGate()`, attaches a `_quality_gate` object to the output, and ships regardless.
2. **Fichtean structure is declared but unchecked post-gen.** Social posts pick a `post_style` enum ("paradox", "myth_killer") but there's no validator that the copy actually follows the pattern.
3. **Email sequences have no per-email Fichtean.** The arc across the sequence is described in the system prompt, but individual emails can be generic setup with no hook/escalation/kicker discipline.
4. **Carousels have no per-slide Fichtean.** Only a macro `arc_type`. Slides can land as bullet-point lists.
5. **Thumbnail engine ignores Fichtean.** It's an image-prompt generator. No hook compression, no DeBono framing, no check that the thumbnail sets an expectation the first 3s of content validates.
6. **No Autopsy / How-To structures.** Autopsy is a format (teardown of competitor ads via `productionEngine.js`) but neither Autopsy nor How-To exists as a *post structure* that Social / Carousel / Thumbnail writers can adopt.
7. **Platform tone rules are injected but never validated.** LinkedIn specs differ from X specs in the system prompt — no check that the generated copy actually sits in the declared register.
8. **Banned-phrase list is incomplete.** Common AI slop openers ("The truth is…", "Here's the reality…", "What if I told you…", "Turns out…", "The secret to…", "In today's world…") slip through.
9. **Carousel adapter is incomplete.** `fichteanWriter/formats/carousel.js` passes audience framing through but skips `runFullGate`, brand validation, and `_quality_gate` annotation — unlike `shorts.js` which does all three. Production carousel endpoints call the engine direct, bypassing the adapter.

## Non-goals

- Rewriting the Shorts engine. It's the gold standard.
- Migrating Series / Episode generation into the fichteanWriter dispatcher. (Separate spec.)
- Adding new emotional drivers or new awareness stages. The 5×6 framing is right.
- Changing the model (Opus 4.7 stays).

---

## Scope

Seven changes, grouped into three risk tiers.

### Tier 1 — Ship now (low risk, pure additions)

1. **Expand banned phrases and generic openers** in `craftRules.js`. Pure data. No runtime change.
2. **Add three post structures** to `postStructures.js`: `autopsy`, `how_to_breakdown`, `deep_dive`. Pure data. Any engine that consumes `POST_STRUCTURES` gets them automatically.
3. **Upgrade the carousel adapter** to parity with the shorts adapter (add `runFullGate`, brand validation, `_quality_gate` metadata, `_format` annotation). Safe because the adapter is currently unused — enhancing it doesn't affect production until Tier 2 wires it in.

### Tier 2 — Needs careful migration (ship after Tier 1 is verified)

4. **Make gates blocking with retry.** Refactor `runFullGate` contract to return critical/warning/info buckets. Add `enforceGate()` wrapper around every format adapter. Critical violation → retry up to 2x with violation feedback appended to the system prompt. Ship metadata showing retry count.
5. **Route `api/carousel/generate-content.js` through the adapter.** Currently calls `carouselProductionEngine` direct. Switch to `fichtean.generate({ format: 'carousel', ... })` so auto-framing + blocking gates apply.
6. **Platform-tone validator for social posts.** Post-gen check that LinkedIn variant reads more formal than X variant (sentence length distribution, formality lexicon, presence/absence of emojis, opener type).

### Tier 3 — Bigger surface changes (separate follow-up specs)

7. **Per-slide Fichtean enforcement in carousels.** Refactor `carouselProductionEngine`'s slide schema so each slide has a `beat_role` enum (hook / context / escalation / payoff / kicker) and the writer is instructed to produce beat-structured slides, not arbitrary chunks. Validator checks slides cover the curve.
8. **Per-email Fichtean enforcement in email sequences.** Each email gets its own beat schema (hook / context / climax / kicker). Sequence-level arc remains, but email-level structure is now first-class.
9. **Thumbnail writer overhaul.** Promote `thumbnailEngine.js` from image-prompt generator to a full format adapter. Input: topic + emotional driver + DeBono hat. Output: thumbnail text (≤6 words, paradox/information-gap/specificity), image prompt, and an `expectation_set` string that the first 3s of content MUST validate. Tied to platform: YouTube vs Shorts vs LinkedIn vs Carousel cover have different ratios, text limits, readability rules.

---

## Detailed designs

### 1. Expanded banned phrases — `core/craftRules.js`

Append to `UNIVERSAL_BANNED_PHRASES`:

```
"The truth is",
"Here's the reality",
"Here's the thing",
"What if I told you",
"The secret to",
"In today's world",
"At the end of the day",
"Let's be real",
"Let's be honest",
"Believe it or not",
"Plot twist",
"Spoiler alert",
"The reality is",
"What most people don't realize",
"Nobody talks about this",
"This is going to blow your mind",
"I'll never look at X the same way",
"Wait for it",
```

Append to `BANNED_OPENERS`:

```
"The truth is",
"Here's the thing",
"What if I told you",
"Ever wondered",
"Have you ever",
"Did you know",
"Picture this",
"Imagine",
"Let me paint a picture",
"Story time",
"Quick story",
"Real talk",
"PSA",
"Hot take",
"Unpopular opinion",
"Hear me out",
```

Append to `AI_CLICHES`:

```
"game-changer",
"game changing",
"revolutionary",
"cutting-edge",
"state-of-the-art",
"paradigm shift",
"seamless",
"robust",
"holistic",
"synergy",
"streamline",
"optimize for",
"drill down",
"deep dive into",
"at scale",
"world-class",
"next-level",
"thought leader",
```

No code changes needed — these all flow through `buildCraftRulesSection()` automatically.

### 2. Three new post structures — `core/postStructures.js`

```js
autopsy: {
  key: 'autopsy',
  name: 'Autopsy',
  one_liner: 'Take something that failed — or succeeded — and cut it open on the table.',
  pattern: [
    'HOOK: Name the thing by its result. One line. No hedge. "This ad spent $400k and converted nothing."',
    'SETUP: The single most visible surface detail. What the audience saw.',
    'INCISION 1: The first mechanism that failed / worked. Specific, not vague.',
    'INCISION 2: The second mechanism. Reveals a pattern, not an isolated flaw.',
    'DIAGNOSIS: The root cause, stated as a principle the reader can apply.',
    'CLOSE: The mirror — where is the reader doing the same thing right now?',
  ],
  works_best_for: ['injustice', 'curiosity', 'fear'],
  example_hook: 'This was the most-liked LinkedIn post of the quarter. It drove zero leads.',
  failure_mode: 'Autopsy without evidence is just opinion. Every incision must cite a specific mechanism — not "the copy was weak" but "the hook pointed inward (\'we built\'), not outward (\'you can\')". If you\'re using adjectives instead of mechanisms, you haven\'t cut deep enough.',
},

how_to_breakdown: {
  key: 'how_to_breakdown',
  name: 'How-To Breakdown',
  one_liner: 'A process the reader can do — with the non-obvious step that actually matters.',
  pattern: [
    'HOOK: Name the outcome + the specific threshold. Not "write better hooks" but "write hooks that hold viewers past second 3".',
    'CONTEXT: Why the generic advice fails. One sentence that reframes the problem.',
    'STEP 1: The first move. With a TELL — how the reader knows they did it right.',
    'STEP 2: The second move. With the transition from step 1.',
    'STEP 3 (THE NON-OBVIOUS ONE): The step nobody names. This is the payoff of the post — weight it.',
    'STEP 4 (optional): The consolidation that locks it in.',
    'CLOSE: Which step the reader almost certainly skipped. Named.',
  ],
  works_best_for: ['identity', 'curiosity', 'injustice'],
  example_hook: 'How to write a cold email that gets a reply from a CEO (not a gatekeeper).',
  failure_mode: 'Steps that sound interchangeable. If Step 2 could swap places with Step 3, the sequence doesn\'t carry information. Each step must be the thing that unlocks the next. Also: if Step 3 is "follow up" or "iterate", it\'s not a step — it\'s filler.',
},

deep_dive: {
  key: 'deep_dive',
  name: 'Deep Dive',
  one_liner: 'Start with the surface, then descend one layer at a time until the reader sees the system behind it.',
  pattern: [
    'HOOK: The visible surface. What everyone sees.',
    'LAYER 1: The first thing beneath the surface. Adds one new variable.',
    'LAYER 2: The second layer. Connects variables. Shows the first pattern.',
    'LAYER 3: The system. Why all the surface phenomena are actually one thing.',
    'CLOSE: The reframe that makes the surface look different next time the reader sees it.',
  ],
  works_best_for: ['curiosity', 'wonder', 'identity'],
  example_hook: 'TikTok\'s algorithm doesn\'t care about your follower count.',
  failure_mode: 'Descending without adding information. Every layer must introduce a variable the previous layer didn\'t name. If Layer 2 is "and also there\'s more of this" — cut it. Readers descend for revelation, not repetition.',
},
```

### 3. Carousel adapter upgrade — `formats/carousel.js`

Add parity with `shorts.js`:

```js
import { generateCarouselContent } from '../../carouselProductionEngine.js';
import { runFullGate } from '../core/qualityGates.js';
import { validateHatAwarenessPairing } from '../core/deBonoSchwartz.js';

export async function generateCarousel(params) {
  const {
    audienceAwareness, deBonoLens, hatEvidence,
    allowLowSignal = false, runQualityGate = true,
    brandProfile, ...rest
  } = params;

  let pairingInfo = null;
  if (audienceAwareness && deBonoLens) {
    pairingInfo = validateHatAwarenessPairing(deBonoLens, audienceAwareness, { allowLowSignal });
    if (!pairingInfo.ok) {
      const err = new Error(pairingInfo.refusal_message);
      err.code = 'LOW_SIGNAL_PAIRING';
      err.alternatives = pairingInfo.alternatives;
      throw err;
    }
  }

  const pkg = await generateCarouselContent({
    ...rest,
    brandProfile,
    _audienceFraming: { awarenessKey: audienceAwareness, hatKey: deBonoLens, hatEvidence, brandDomain: brandProfile?.brand_domain },
    _designSystem: rest.designSystem || null,
  });

  // Concatenate slide text for gate analysis
  let gateResult = null;
  if (runQualityGate && pkg.slides?.length) {
    const fullText = pkg.slides.map(s => [s.headline, s.body].filter(Boolean).join(' ')).join('\n\n');
    const lastSlide = pkg.slides[pkg.slides.length - 1];
    const kickerText = lastSlide?.body || lastSlide?.headline || null;
    gateResult = runFullGate({
      text: fullText,
      kickerText,
      brandName: brandProfile?.brand_name || null,
      maxWords: 15,
    });
  }

  return {
    ...pkg,
    _format: 'carousel',
    _audience_framing: pairingInfo ? {
      awareness: audienceAwareness, hat: deBonoLens,
      pairing_weight: pairingInfo.weight, pairing_rationale: pairingInfo.rationale,
    } : null,
    _quality_gate: gateResult,
  };
}
```

### 4. Blocking gates with retry — Tier 2

New contract for `runFullGate`:

```js
// qualityGates.js
export function runFullGate({ text, kickerText, brandName, maxWords = 15 }) {
  // ... existing validation ...
  return {
    violations,
    summary: { critical, warning, info, total },
    passed: critical === 0,
    blocking: critical > 0, // NEW: explicit blocking flag
    feedback: buildGateFeedback(violations), // NEW: human-readable message for retry prompt
  };
}
```

New wrapper in `fichteanWriter/core/enforceGate.js`:

```js
// Retry loop — calls generator up to maxRetries + 1 times.
// On each retry, appends the previous gate feedback to the system prompt
// so the writer sees what failed and fixes it.
export async function enforceGate({
  generator,     // async fn that returns { pkg, gateInput }
  maxRetries = 2,
  onRetry = null,
}) {
  let lastResult = null;
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    const { pkg, gateInput } = await generator({ attempt, previousGate: lastResult });
    const gate = runFullGate(gateInput);
    if (!gate.blocking) {
      return { pkg, gate, attempts: attempt + 1 };
    }
    lastResult = gate;
    if (onRetry) onRetry({ attempt, gate });
  }
  // Exhausted retries — ship with gate attached (last resort)
  return { pkg: lastResult.pkg, gate: lastResult, attempts: maxRetries + 1, exhausted: true };
}
```

Each format adapter wraps its engine call in `enforceGate`. The system prompt gets a conditional suffix when `attempt > 0`:

```
═══ REVISION REQUEST (attempt {n}) ═══
The previous draft failed {critical} critical quality gate(s). Fix these:
{feedback_bullets}
Generate a new version that resolves all of the above.
```

### 5. Route carousel production through adapter — Tier 2

In `api/carousel/generate-content.js`, replace:

```js
import { generateCarouselContent } from '../lib/carouselProductionEngine.js';
// ...
const pkg = await generateCarouselContent({ ... });
```

with:

```js
import { generate } from '../lib/fichteanWriter/index.js';
// ...
const pkg = await generate({ format: 'carousel', ... });
```

Requires that every current `generateCarouselContent` input shape is accepted by the adapter. Add a compatibility shim in the adapter for any params that don't map cleanly.

### 6. Platform-tone validator — Tier 2

New module `core/platformToneValidator.js`. Input: generated variants keyed by platform. Output: per-platform pass/warn/fail with specific mechanistic reasons.

Signals:
- LinkedIn: avg sentence length ≥ 10 words; ≤ 1 emoji; no "/", ":)", "/s"; no "POV" openers.
- X: avg sentence length ≤ 12 words; fragments allowed; one-word lines allowed; hashtag discipline.
- Threads: conversational fragments; second-person OK; can open with a reply-bait question.
- Instagram: first line is the hook (fold at char 125); emoji ≤ 3 in first 125 chars.
- Facebook: plainest register; avoid jargon; link-clickable readable hook.

If LinkedIn's avg sentence length ≤ X's, one of them is wrong — raise a warning.

### 7, 8, 9 — Tier 3 (deferred, separate specs)

Covered in the Scope section above. Needs its own spec per item because each involves schema migration.

---

## Migration sequence

```
Day 0  (this session):  Tier 1 (1, 2, 3) shipped.
Day 1:                  Tier 2 #4 in a feature branch with gate-retry telemetry.
Day 2:                  Tier 2 #5 after #4 is verified in prod.
Day 3:                  Tier 2 #6.
Week 2:                 Tier 3 specs written.
Week 3-4:               Tier 3 shipped item by item.
```

Each Tier 2 item ships behind a feature flag (`STITCH_BLOCKING_GATES`, `STITCH_CAROUSEL_ADAPTER`, `STITCH_PLATFORM_VALIDATOR`) so they can be rolled back fast.

---

## Verification plan

- **Tier 1**: `npm run build`, lint the new phrases (no duplicates, no typos), confirm `POST_STRUCTURES` keys are unique, confirm the carousel adapter still validates against existing `api/carousel/generate-content.js` expectations.
- **Tier 2 #4**: Generate 20 Shorts + 20 Posts + 20 Carousels with blocking gates on. Log retry rate. Target: <15% retry rate, <1% exhausted. If retry rate >30%, the gates are too strict — soften banned-phrase list before shipping.
- **Tier 2 #5**: Run existing carousel regression tests (if any). Otherwise: generate 10 carousels before + after the switch, spot-check for regression.
- **Tier 2 #6**: Generate 20 cross-platform posts. Run validator. Target: >80% of LinkedIn variants read as distinct from X variants on at least two signals.

---

## Open questions

1. Where should gate-retry telemetry log? `cost_ledger`? A new `content_quality_events` table? (Needed to measure Tier 2 rollout.)
2. When a retry fails gates twice and ships anyway, should the UI mark it? A chip saying "⚠ This draft exceeded the quality threshold on 2 retries"?
3. For the platform-tone validator — should it only run in multi-platform mode, or also when a single platform is requested? Single-platform single-variant has nothing to compare against.
4. For the thumbnail writer overhaul (Tier 3): should it share the fichteanWriter dispatcher (`format: 'thumbnail'`) or stay separate? Recommendation: share — so DeBono framing auto-populates from brand research.

---

## Out of scope for this spec

- Series/Episode generation moving into the dispatcher.
- Adding new emotional drivers.
- Reviewer Pass changes (currently runs post-gen on some formats — separate audit needed).
- DeBono × Schwartz matrix weight tuning.
