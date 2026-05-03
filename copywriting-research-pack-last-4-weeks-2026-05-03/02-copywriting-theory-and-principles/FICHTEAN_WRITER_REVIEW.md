# Fichtean Writer — Code Review Package

## Review Prompt

```
You are reviewing a 4-phase centralized writing engine called the "Fichtean Writer" built for a full-stack AI content production platform called Stitch. Your job is to be thorough, critical, and constructive.

The system has ~2,760 lines across 14 files. It centralizes all content generation (shorts videos, LinkedIn posts, carousels, emails, social posts, and paid ads) through a single narrative framework: the Fichtean Curve (hook → context → escalation → climax → kicker).

Please review for:

1. **Architecture & Design**
   - Is the separation between core modules, format adapters, and the dispatcher clean?
   - Does the research brief as primitive (with brand profile extraction as convenience) make sense?
   - Are the abstractions at the right level? Too much? Too little?
   - Is the format adapter pattern (thin wrappers that add validation + framing, delegating to existing engines) sound?

2. **Data Modeling**
   - Do the per-hat Zod schemas (WhiteFinding, RedFinding, etc.) make sense for their intended purpose?
   - Is the HAT_AWARENESS_MATRIX (6×5 weight table) well-designed?
   - Are the controlled vocabularies (13 emotion_tags, 12 objection_tags, 6 decision_stages) comprehensive enough?
   - Is the coverage tracking (strong/adequate/insufficient) sufficient?

3. **Quality & Correctness**
   - Any bugs, edge cases, or error handling gaps?
   - Are the Zod schemas well-typed and validated?
   - Is the error handling in the research pipeline (Exa search → content fetch → Claude analysis) robust?
   - Are there race conditions or concurrency issues in the batch processing?

4. **System Prompt Engineering**
   - Are the system prompts for the research analysis and ad copy generation well-structured?
   - Are the per-hat quality gates in the analysis prompt specific enough to produce high-quality output?
   - Does the "raw ammunition over summaries" principle come through clearly?

5. **Integration & Coupling**
   - Does the extractAudienceFraming bridge (research output → writer input) handle all cases?
   - Is the auto-population in the dispatcher (index.js) safe? What if the schema changes?
   - Are there any circular dependencies or import issues?

6. **Cost & Performance**
   - The research engine runs 60+ Exa searches at medium depth, then a 16K-token Claude call. Is this reasonable?
   - Are the batch sizes (4 concurrent) appropriate?
   - Is the depth tier system well-calibrated?

7. **Missing Pieces**
   - What's NOT here that should be? Rate limiting? Retry logic? Caching beyond the 24-hour check?
   - Any security concerns with the API endpoint?

Be specific. Reference line numbers and file names. Don't pad with praise — focus on what could break, what's unclear, or what could be improved.
```

---

## File Map

```
api/lib/fichteanWriter/
├── index.js                    # Dispatcher — routes generate() calls to format adapters
├── core/
│   ├── deBonoSchwartz.js       # DeBono 6 Hats × Schwartz 5 Stages: definitions, matrix, validation
│   ├── emotionalDrivers.js     # 5 psychological drivers: fear, identity, curiosity, injustice, wonder
│   ├── craftRules.js           # Universal writing discipline: sentence rules, banned phrases, composition
│   ├── postStructures.js       # 6 Fichtean-compressed structures for short-form written content
│   └── qualityGates.js         # Post-generation validators: sentence, brand, banned phrases, kicker, hedging
└── formats/
    ├── shorts.js               # Shorts adapter → productionEngine.js
    ├── linkedin_post.js        # LinkedIn adapter → linkedinProductionEngine.js
    ├── carousel.js             # Carousel adapter → carouselProductionEngine.js
    ├── email_sequence.js       # Email adapter → emailProductionEngine.js
    ├── social_post.js          # Social adapter → socialProductionEngine.js
    └── ad_copy.js              # Ads — FULL rewrite (Claude Opus 4.7 + Zod, not a thin wrapper)

api/lib/audienceResearchEngine.js  # Phase 4: DeBono × Schwartz deep audience research (v2)
api/brands/research.js              # API endpoint for running/fetching research
```

---

## FILES

### 1. `api/lib/fichteanWriter/index.js` (Dispatcher)

```javascript
/**
 * Fichtean Writer — Centralized, tool-aware writing engine.
 *
 * Entry point. Dispatches to format adapters based on the `format` param.
 *
 * Supported formats (Phase 1):
 *   - 'shorts' — short-form video production packages (60-300s)
 *
 * Planned formats (Phase 2-3):
 *   - 'linkedin_post'
 *   - 'carousel'
 *   - 'email_sequence'
 *   - 'social_post'
 *   - 'ad_google_rsa' | 'ad_linkedin' | 'ad_meta'
 *
 * Each format adapter accepts the same audience framing inputs:
 *   - emotionalDriver: fear | identity | curiosity | injustice | wonder
 *   - audienceAwareness: unaware | problem_aware | solution_aware | product_aware | most_aware
 *   - deBonoLens: white | red | black | yellow | green | blue
 *   - hatEvidence: { insights: [], raw_evidence: [] }
 *
 * All formats use Claude Opus 4.7 with tool_use + Zod validation.
 */

import { generateShorts } from './formats/shorts.js';
import { generateLinkedIn } from './formats/linkedin_post.js';
import { generateCarousel } from './formats/carousel.js';
import { generateEmail } from './formats/email_sequence.js';
import { generateSocial } from './formats/social_post.js';
import { generateAdCopy } from './formats/ad_copy.js';
import { extractAudienceFraming } from '../audienceResearchEngine.js';

// Format registry — add new format adapters here as they come online.
const FORMAT_ADAPTERS = {
  shorts: generateShorts,
  linkedin_post: generateLinkedIn,
  carousel: generateCarousel,
  email_sequence: generateEmail,
  social_post: generateSocial,
  ad_linkedin: (p) => generateAdCopy({ ...p, platform: 'linkedin' }),
  ad_google_rsa: (p) => generateAdCopy({ ...p, platform: 'google' }),
  ad_meta: (p) => generateAdCopy({ ...p, platform: 'meta' }),
};

export const SUPPORTED_FORMATS = Object.keys(FORMAT_ADAPTERS);

/**
 * Generate content via the Fichtean Writer.
 *
 * If the caller provides a brandProfile with audience_research data
 * but has NOT set audienceAwareness/deBonoLens/hatEvidence, we
 * auto-populate from the research. This is the zero-config path:
 * run research once, then every generation automatically uses it.
 */
export async function generate(params) {
  const { format, ...rest } = params;

  if (!format) {
    throw new Error(`fichteanWriter.generate() requires a format. Supported: ${SUPPORTED_FORMATS.join(', ')}`);
  }

  const adapter = FORMAT_ADAPTERS[format];
  if (!adapter) {
    throw new Error(`Unknown format: ${format}. Supported: ${SUPPORTED_FORMATS.join(', ')}`);
  }

  // Auto-populate audience framing from brand research when available
  // but ONLY if the caller hasn't already specified the framing manually.
  const hasManualFraming = rest.audienceAwareness || rest.deBonoLens || rest.hatEvidence;
  const hasResearchData = rest.brandProfile?.audience_research?.hats;

  if (!hasManualFraming && hasResearchData) {
    const framing = extractAudienceFraming({
      audienceResearch: rest.brandProfile.audience_research,
      emotionalDriver: rest.contentAngle?.emotional_driver || rest.emotionalDriver || null,
      brandDomain: rest.brandProfile.brand_domain,
    });
    if (framing) {
      rest.audienceAwareness = framing.awarenessKey;
      rest.deBonoLens = framing.hatKey;
      rest.hatEvidence = framing.hatEvidence;
      console.log(`[fichteanWriter] Auto-populated audience framing from research: ${framing.hatKey}×${framing.awarenessKey} (${framing.hatEvidence?.raw_evidence?.length || 0} evidence items)`);
    }
  }

  return adapter(rest);
}

// Re-export core primitives so callers can inspect/validate before calling generate().
export * from './core/deBonoSchwartz.js';
export * from './core/emotionalDrivers.js';
export * from './core/postStructures.js';
export {
  UNIVERSAL_BANNED_PHRASES,
  BANNED_OPENERS,
  AI_CLICHES,
  CTA_PATTERNS,
  SELLING_PATTERNS,
  HEDGING_WORDS,
  SENTENCE_RULES,
  buildCraftRulesSection,
} from './core/craftRules.js';
export {
  validateBrandMode,
  validateSentenceDiscipline,
  validateBannedPhrases,
  validateKicker,
  runFullGate,
  runMicroGate,
} from './core/qualityGates.js';

// Re-export the research bridge helper
export { extractAudienceFraming } from '../audienceResearchEngine.js';

export default { generate, SUPPORTED_FORMATS };
```

### 2. `api/lib/fichteanWriter/core/deBonoSchwartz.js` (Audience Framing Primitives)

```javascript
/**
 * DeBono × Schwartz — Audience framing primitives for the Fichtean Writer.
 *
 * Two frameworks that compose:
 *
 * 1. Schwartz's 5 Awareness Stages — WHERE the audience is on the journey
 * 2. De Bono's Six Thinking Hats — WHAT LENS the writer uses
 *
 * NOT every combination produces strong content. The HAT_AWARENESS_MATRIX
 * encodes this with 0-5 weights.
 */

export const SCHWARTZ_AWARENESS_STAGES = {
  unaware: {
    key: 'unaware',
    name: 'Unaware',
    order: 1,
    description: 'Audience does not know they have the problem. They are living with symptoms they have normalised.',
    writer_instruction: 'Do NOT name the problem directly. Do NOT pitch anything. Your job is to make them FEEL the problem by describing a symptom they recognise as their own.',
    hook_approach: 'Start with an observed symptom or a scene from their life.',
    failure_mode: 'Teaching them what the problem is called.',
    example_shift: 'NOT "You might have an undiagnosed ad spend leak." BUT "You run another campaign. The leads don\'t come. You tell yourself it\'s seasonality."',
  },
  problem_aware: {
    key: 'problem_aware',
    name: 'Problem-Aware',
    order: 2,
    description: 'Audience knows the problem exists and affects them. They have NOT yet considered that a solution category exists.',
    writer_instruction: 'Crystallise their existing frustration into a sentence they wish they had written themselves.',
    hook_approach: 'Voice the exact frustration in their own language.',
    failure_mode: 'Explaining the problem they are already living.',
    example_shift: 'NOT "Many businesses overspend on paid acquisition." BUT "You have spent three months watching the CAC number climb."',
  },
  solution_aware: {
    key: 'solution_aware',
    name: 'Solution-Aware',
    order: 3,
    description: 'Audience knows solution categories exist and is actively evaluating approaches.',
    writer_instruction: 'Differentiate your category. Surface the non-obvious trade-off between approaches.',
    hook_approach: 'Challenge a common piece of category advice they are probably following.',
    failure_mode: 'Pitching your product inside category content.',
    example_shift: 'NOT "Our platform solves this." BUT "The three approaches every team tries in order — and the one they arrive at too late."',
  },
  product_aware: {
    key: 'product_aware',
    name: 'Product-Aware',
    order: 4,
    description: 'Audience knows about your product and is evaluating whether to buy.',
    writer_instruction: 'Resolve objections. Demonstrate specific proof.',
    hook_approach: 'Case-study fragment. Customer quote. A specific outcome number.',
    failure_mode: 'Repeating features they have already read on your website.',
    example_shift: 'NOT "Our customers love us." BUT "Ellie runs a four-person fitness brand. Her CAC dropped 41% in six weeks."',
  },
  most_aware: {
    key: 'most_aware',
    name: 'Most-Aware',
    order: 5,
    description: 'Audience is convinced but has not yet acted. Friction and inertia are the enemies.',
    writer_instruction: 'Reduce friction or create urgency — but NEVER fake urgency.',
    hook_approach: 'A specific offer, a specific deadline, a specific cost of inaction.',
    failure_mode: 'Classic marketing "limited time" pressure.',
    example_shift: 'NOT "Act now!" BUT "The audit takes 20 minutes. If we find nothing, you get the 20 minutes back."',
  },
};

export const DE_BONO_HATS = {
  white: { key: 'white', name: 'White Hat — Situation Facts', icon: '⚪', question: 'What is actually happening to them?', /* ... full definition ... */ },
  red:   { key: 'red', name: 'Red Hat — Feeling', icon: '🔴', question: 'What do they feel?', /* ... */ },
  black: { key: 'black', name: 'Black Hat — What Has Gone Wrong', icon: '⚫', question: 'What has gone wrong, or could go wrong?', /* ... */ },
  yellow:{ key: 'yellow', name: 'Yellow Hat — Aspiration', icon: '🟡', question: 'What do they hope for?', /* ... */ },
  green: { key: 'green', name: 'Green Hat — Non-Obvious Angle', icon: '🟢', question: 'What is the non-obvious angle?', /* ... */ },
  blue:  { key: 'blue', name: 'Blue Hat — Decision-Making', icon: '🔵', question: 'How do they make decisions?', /* ... */ },
};
// (Each hat has: description, writer_instruction, raw_evidence_type, failure_mode, content_pattern — see full file)

export const HAT_AWARENESS_MATRIX = {
  unaware:        { white: { weight: 0 }, red: { weight: 5 }, black: { weight: 2 }, yellow: { weight: 1 }, green: { weight: 3 }, blue: { weight: 0 } },
  problem_aware:  { white: { weight: 3 }, red: { weight: 5 }, black: { weight: 5 }, yellow: { weight: 2 }, green: { weight: 4 }, blue: { weight: 1 } },
  solution_aware: { white: { weight: 4 }, red: { weight: 3 }, black: { weight: 4 }, yellow: { weight: 4 }, green: { weight: 5 }, blue: { weight: 3 } },
  product_aware:  { white: { weight: 2 }, red: { weight: 2 }, black: { weight: 3 }, yellow: { weight: 5 }, green: { weight: 4 }, blue: { weight: 5 } },
  most_aware:     { white: { weight: 1 }, red: { weight: 1 }, black: { weight: 2 }, yellow: { weight: 4 }, green: { weight: 3 }, blue: { weight: 5 } },
};
// (Each cell also has a rationale string — see full file)

// Helpers: getHatAwarenessCompatibility(), suggestHatsForAwareness(), validateHatAwarenessPairing()
// buildAudienceFramingSection() — injects framing + raw evidence into system prompts
```

### 3. `api/lib/fichteanWriter/core/emotionalDrivers.js`

```javascript
// 5 drivers, each with: tension_mechanic, script_instruction, pacing_note, sentence_rhythm, failure_modes[], pairs_well_with_hat[], pairs_well_with_awareness[]
export const EMOTIONAL_DRIVERS = {
  fear:      { /* Kahneman loss aversion — deceleration rhythm */ },
  identity:  { /* Belk self-concept — pivot rhythm */ },
  curiosity: { /* Loewenstein information gap — acceleration rhythm */ },
  injustice: { /* Haidt moral foundations — accumulation rhythm */ },
  wonder:    { /* Keltner & Haidt awe — breathing rhythm */ },
};
// Helpers: getDriver(), buildDriverSection()
```

### 4. `api/lib/fichteanWriter/core/craftRules.js`

```javascript
// Universal writing constraints extracted from productionEngine.js
export const SENTENCE_RULES = { max_words_per_sentence: 15, no_semicolons: true, no_which_clauses: true, /* ... */ };
export const UNIVERSAL_BANNED_PHRASES = [ /* 7 phrases */ ];
export const BANNED_OPENERS = [ /* 6 phrases */ ];
export const AI_CLICHES = [ /* 10 words */ ];
export const CTA_PATTERNS = [ /* 27 patterns */ ];
export const SELLING_PATTERNS = [ /* 18 patterns */ ];
export const HEDGING_WORDS = [ /* 7 words */ ];
export const CONNECTOR_RULES = `/* ... */`;
export const RICHNESS_RULES = `/* ... */`;
export const SPECIFICITY_RULES = `/* ... */`;
// buildCraftRulesSection({ format, extraBannedPhrases, ... }) — composes format-specific rule sets
```

### 5. `api/lib/fichteanWriter/core/postStructures.js`

```javascript
// 6 Fichtean-compressed structures for short-form written content
export const POST_STRUCTURES = {
  paradox:          { /* Two things that shouldn't both be true */ },
  evidence_stack:   { /* Three specific facts → inevitable conclusion */ },
  story_pivot:      { /* A specific moment, then the pivot */ },
  myth_killer:      { /* The thing everyone believes — that is wrong */ },
  framework:        { /* A named pattern the reader can apply */ },
  quiet_confession: { /* An admission the reader has felt but never said */ },
};
// Each has: pattern[], works_best_for[], example_hook, failure_mode
// Helpers: getPostStructure(), suggestStructuresForDriver(), buildPostStructureSection()
```

### 6. `api/lib/fichteanWriter/core/qualityGates.js`

```javascript
// Post-generation validators — annotate, don't block
export function validateBrandMode(text, brandName) { /* scan for brand name, CTAs, selling language */ }
export function validateSentenceDiscipline(text, { maxWords = 15 }) { /* flag >15 words, semicolons, "which" clauses */ }
export function validateBannedPhrases(text) { /* check UNIVERSAL_BANNED_PHRASES + AI_CLICHES */ }
export function validateKicker(kickerText) { /* check banned openers + CTAs in closing line */ }
export function validateHedging(text) { /* flag hedging words */ }

// Composed gates
export function runFullGate({ text, kickerText, brandName, maxWords }) { /* all gates for long-form */ }
export function runMicroGate({ text, brandName }) { /* lightweight for ad copy */ }
// Returns { violations: [...], summary: { critical, warning, info, total }, passed: boolean }
```

### 7. `api/lib/fichteanWriter/formats/shorts.js` (Shorts Adapter)

```javascript
// Thin wrapper: validates hat×awareness pairing, delegates to productionEngine.js, runs quality gate
export async function generateShorts(params) {
  // 1. Extract audience framing params
  // 2. validateHatAwarenessPairing() — blocks low-signal combos unless allowLowSignal
  // 3. Delegate to generateProductionPackage() with _audienceFraming
  // 4. Optional runFullGate() on narration_full
  // Returns: { ...production_package, _format, _audience_framing, _quality_gate }
}
```

### 8. `api/lib/fichteanWriter/formats/linkedin_post.js` (LinkedIn Adapter)

```javascript
// Same thin-wrapper pattern as shorts.js
export async function generateLinkedIn(params) {
  // 1. Validate hat×awareness pairing
  // 2. Delegate to generateLinkedInPosts() with _audienceFraming
}
```

### 9. `api/lib/fichteanWriter/formats/ad_copy.js` (Ads — Full Rewrite)

```javascript
// FULL engine, not a thin wrapper. Replaced GPT-4.1 with Claude Opus 4.7 + Zod.
// 3 per-platform Zod schemas: LinkedInAdSchema, GoogleRSASchema, MetaAdSchema
// System prompt: Fichtean micro-arcs + emotional drivers + per-platform constraints
// Uses tool_use for structured output, runMicroGate for quality check
export async function generateAdCopy({ platform, campaign, brandContext, emotionalDriver, _audienceFraming, ... }) {
  // 300 lines — see full file
}
```

### 10. `api/lib/audienceResearchEngine.js` (Phase 4 — Audience Research v2)

```javascript
// ~813 lines. Full DeBono × Schwartz deep research engine.
// DEPTH_CONFIG: surface (4q/hat), medium (10q/hat), deep (20q/hat)
// MINIMUM_FINDINGS: per-hat minimums scaled by depth
// buildHatQueries(): 20 query templates per hat, different strategies per hat
//   - White: benchmarks, platform data, analyst reports, government data
//   - Red: Reddit, forums, reviews — verbatim quotes from actual people
//   - Black: failures, regulatory, objections, trust gaps
//   - Yellow: case studies, market sizes, success stories
//   - Green: cross-industry parallels, contrarian takes, emerging trends
//   - Blue: buying process, approval thresholds, discovery channels
// runExaSearch(): Exa neural search API
// runAllSearches(): Batch 4 concurrent, deduplicate by URL
// enrichTopResults(): Full content fetch (not just snippets)
// Per-hat Zod schemas: WhiteFinding, RedFinding, BlackFinding, YellowFinding, GreenFinding, BlueFinding
//   - Red has emotion_tags[] (13 controlled), verbatim_quote
//   - Black has objection_tags[] (12 controlled), magnitude
//   - Blue has decision_stage (6 stages)
//   - Green has observation→insight→implication chain
// CrossHatInsight: { insight, hats_involved, type: contradiction|amplifier|content_opportunity }
// AudienceResearchOutput: awareness_assessment + 6 hats + cross_hat_insights + recommended_pairings
// buildAnalysisSystemPrompt(): Per-hat quality gates in the Claude system prompt
// analyseWithClaude(): Claude Opus 4.7 + tool_use, max_tokens=16384
// extractBriefFromProfile(): Brand profile → research brief
// runAudienceResearch({ brief, userId, username, depth }): Full orchestrator
// extractAudienceFraming(): Bridge research output → writer input, with coverage fallback
// inferSourceType(): URL → source category
```

### 11. `api/brands/research.js` (API Endpoint)

```javascript
// POST: Accepts { brand_profile_id } OR { brief }, plus optional { depth, force }
// GET: Returns existing research for a brand_profile_id
// Dual-input: brief takes precedence if both provided
// 24-hour cache when brand_profile_id provided
// Standalone brief results returned but NOT persisted
// Brand profile results stored to audience_research JSONB column
```

---

## Commit History (6 commits)

```
86849d2 feat(writer): add centralized Fichtean Writer with DeBono × Schwartz audience framing
fe37d74 feat(writer): Phase 2 — upgrade all engines to Opus 4.7 + DeBono × Schwartz audience framing
7c60962 feat(ads): Phase 3 — rewrite Ads on Fichtean Writer with Opus 4.7
85c5d2c feat(research): Phase 4 — DeBono × Schwartz Audience Research Engine
ec623b2 docs: document Fichtean Writer architecture in CLAUDE.md
ef2122c feat(research): v2 rewrite — per-hat typed schemas, depth tiers, coverage gates
```

## Design Decisions Worth Examining

1. **Research brief as primitive, not brand profile** — The research engine accepts a standalone `{ audience, problem_space, ... }` brief. Brand profile extraction is a convenience layer via `extractBriefFromProfile()`. This decouples research from the brand system.

2. **Coverage tracking instead of padding** — Each hat has a `coverage` field (strong/adequate/insufficient). If findings are below minimum, the hat is marked insufficient rather than padded with weak findings. The writer checks coverage before pulling.

3. **Raw ammunition over summaries** — Every finding stores `raw_ammunition` — the specific quote, number, or story the writer will inject into scripts. The system prompt explicitly forbids analyst summaries.

4. **Per-hat typed schemas** — Each hat has a different Zod schema because different evidence types require different fields. Red needs `verbatim_quote` and `emotion_tags`. Black needs `magnitude` and `objection_tags`. Green needs `observation→insight→implication` chains.

5. **Thin adapters + one full rewrite** — Five format adapters are thin wrappers (validate pairing, pass framing, delegate). Ads was a full rewrite because the old system used GPT-4.1 with raw JSON — it needed Claude Opus 4.7 + Zod + Fichtean micro-arcs.

6. **Auto-population in dispatcher** — If the brand profile has research data and the caller hasn't manually specified framing, the dispatcher auto-populates from research. Zero-config path.

7. **HAT_AWARENESS_MATRIX blocks low-signal combos** — Weight ≤1 pairings are refused unless `allowLowSignal: true`. This prevents content that fundamentally mismatches the audience.
