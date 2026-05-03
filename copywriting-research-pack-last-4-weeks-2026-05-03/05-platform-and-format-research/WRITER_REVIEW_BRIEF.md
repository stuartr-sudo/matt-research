# contentProducer (Writer) — External Review Brief

> **Context:** The writer (Claude Opus 4.7 single call) produces content packs
> for a brand-locked AI content tool. Input quality is high (research is
> grounded, brand context is rich, all inputs are wired). Output quality is
> below the bar — copy reads as factual but flat, not the punchy 100×-contrast
> editorial register the design system was built for.
>
> **Reviewer goal:** identify why the prompts produce flat copy and recommend
> specific changes. You're auditing prompt quality, not infrastructure.
> Plumbing has been verified.

---

## What "good" looks like (target output)

Reference design (built earlier by the same author, when the writer was working):

```
SOMETHING YOU SHOULD KNOW

A $400 POLICY.
A $40,000 LOSS.

THE INSURANCE GAP · 01           BRAND.COM
```

What makes this good:
- Two concrete numbers with a 100× delta — instant gut-punch
- Parallel structure ("A $___ X. A $___ Y.")
- Eyebrow is functional ("SOMETHING YOU SHOULD KNOW") not editorial chrome
- Emphasis on a single specific number ($40,000 highlight band)
- Footer is brand-relevant ("THE INSURANCE GAP · 01")

## What "bad" looks like (recent output)

Topic: "The Subrogation Letter Pros Send Their Supplier's Insurer"
(rich research available — Bolger v Amazon case, Lenoge default judgement,
indemnification clause mechanics)

Recent writer output for the same brand (Assureful, brutalist):

```
VENDOR AGREEMENT

YOUR FACTORY WAS SERVED.
THEY DIDN'T APPEAR.

A DISPATCH                       ASSUREFUL.COM
```

What's wrong:
- Topic-domain language ("VENDOR AGREEMENT" / "FACTORY WAS SERVED") not
  *visceral* like "$400 POLICY / $40,000 LOSS"
- No concrete numbers despite the research having them (loss-run reports,
  $250K inventory lines, default judgement amounts, Bolger v Amazon case)
- The structure is parallel but the contrast is abstract (legal procedure)
  not financial (dollar amounts the reader can FEEL)
- "A DISPATCH" footer chrome — generic, not brand-relevant

The output is grounded and not wrong, but it's not the editorial register
the brand voice + research could support.

---

## Files to read (in order)

1. **`api/lib/contentProducer/systemPrompt.js`** — ~1200 lines.
   Built from a sequence of `BLOCK_*` constants. Most of the editorial
   instruction lives here. Cached as Anthropic prompt cache layers.

2. **`api/lib/contentProducer/userPrompt.js`** — ~200 lines.
   Per-topic dynamic message. Lists slots, dimensions, format-specific
   constraints. Concatenated after the cached system blocks.

3. **`api/lib/contentProducer/slotContracts.js`** — ~250 lines.
   Per-style-language × format × role contracts: min/max words, char caps,
   marker rules, eyebrow rules, body rules. Five styles (brutalist /
   quietEditorial / duotoneEditorial / magazineCoverPortrait /
   modernistEditorial), three carousel roles (cover / interior / cta),
   four formats (post / carousel / ad / google_rsa).

4. **`api/lib/contentProducer/packSchema.js`** — ~330 lines.
   Zod schema the writer's tool_use must conform to. Defines what fields
   the writer emits per slot. (Zod-failures retry once via gate-retry.)

5. **`api/lib/briefDistiller.js`** lines 80–160 — `BrandHandoffSchema`.
   This is the SHAPE OF DATA the writer receives from the upstream
   distiller. Knowing what's available informs what the prompt can ASK
   the writer to use.

---

## Inputs the writer has access to (all wired, all verified)

The writer is called via `produceContent({ topic, brandKit, brandProfile,
brandHandoff, outputConfig, ... })`. All five are dereferenced by the
prompts; none are silently skipped.

### `topic`
```
{ title, hook_concept, story_context, payoff, source_url? }
```
Verbatim into the user message. Hook concept and payoff are author-stated
intent — the writer doesn't have to invent the angle.

### `brandKit` (full row)
- `brand_name`, `brand_username`, `colors[]` (role-tagged hexes), `voice_style`
- `taglines[]`, `blurb`, `prohibited_elements[]`, `preferred_elements[]`
- `forbidden_terms[]`, `preferred_terms[]`
- `production_defaults` (carousel slide_count, etc.)

### `brandProfile` (full row) — KEY INPUT
- `audience_research.hats.{white|red|black|yellow|green|blue}.findings[]`
  Each finding: `{ insight, evidence, source_url }`. The agentic engine
  surfaces verbatim quotes, named cases, dollar figures, statistics.
- `audience_research.recommended_pairings[]`
  ```
  [{ hat: 'red', awareness: 'problem_aware', rationale: '...', weight: 8 }, ...]
  ```
  These are PRE-RANKED hat × awareness combinations the writer should
  PICK ONE OF and thread through the entire piece.
- `target_viewer`, `audience_framing`, `geography`
- `output_formats[]`, `format_platforms{}`

### `brandHandoff` (Sonnet-distilled per-topic context)
- `brand_context.{voice_style, audience_description, forbidden_terms,
  preferred_terms, brand_voice_blurb}` — verbatim from upstream
- `research.source_excerpts[]` — top 5–12 articles, full cleaned text up
  to 4000 chars each. Has `source_url` for citation.
- `research.forum_snippets[]` — verbatim Reddit/Quora/forum voice (Red
  hat raw audience material)
- `research.paa_questions[]` — verbatim Google PAA questions
- `research.case_law[]` — named cases with verbatim holdings
- `research.market_signals.outlier_titles[]` — high-view content the
  audience rewards (pattern-mine, don't copy)
- `research.market_signals.competitor_ad_texts[]` — verbatim competitor
  ads (study angles, ensure differentiation)
- `topic` — verbatim passthrough

### `outputConfig`
- `style_language` — drives slot contracts
- `brand_rules.{brand_name, brand_domain, hard_rules[], voice_samples[],
  prohibited_phrases[]}`
- `palette` — typed BrandPalette { ink, paper, accent, primary, shadow,
  duotone_dark, duotone_light } each `{ hex, hue_name }`
- `outputs[]` — per-slot specs (slot_key, format, platform, placement
  with dimensions, role, slide_count for carousels, variations for ads)

---

## Output contract

The writer emits a `produce_content_pack` tool call with this shape (Zod):

```
{
  meta: { topic_title, style_language, topic_anchor_sentence, grounding_source_urls[] },
  narrative_strategy: {
    thesis, tension, primary_hook,
    chosen_pairing: { hat, awareness, rationale }
  },
  outputs: [
    // tuple — one entry per slot in outputConfig.outputs[], in order
    // post: { slot_key, format, platform, style_language, emitted_variant, content, caption, hashtags }
    // carousel: { slot_key, format, platform, style_language, visual_world, slides[], caption_text, image_hook }
    // ad: { slot_key, format, platform, subplatform, style_language, variations[] }
  ]
}
```

Per-slot `content` (post + carousel slide):
```
{
  headline, eyebrow, body, emphasis_run, cta, image, _fact_refs[]
}
```

`_fact_refs[]` — every specific claim must be tagged with a prefix string
referring to the upstream source:
- `s:i` → research.source_excerpts[i]
- `f:i` → research.forum_snippets[i]
- `p:i` → research.paa_questions[i]
- `c:i` → research.case_law[i]
- `h:<hat>:i` → audience_research.hats[hat].findings[i]

---

## Quality gate (post-Zod)

Runs in `qualityGates.js`. Critical violations cause a single retry with
violations injected into the prompt. Checks include:
- Em-dash detection (forbidden — primary AI tell)
- Example-bleed detection (the system prompt has 3 fictional example
  domains — bull-kelp, antique bookbinding, precision stamping — any
  bleed-through is rejected)
- `_fact_refs` shape validation (prefix-only)
- Required `_fact_refs` non-empty when content has specific claims
- Forbidden term check (against brand_kit.forbidden_terms)
- Headline emphasis word must appear in headline
- Variation diversity (no two ad variations share opening 5 words)

---

## Suspected failure modes (reviewer should confirm or refute)

1. **Hook prompt doesn't push toward concrete numbers.**
   The reference output works because of $400 vs $40,000. The writer is
   producing structurally parallel headlines but not reaching for dollar
   figures even when the research has them. systemPrompt.js Block 4–6
   may need explicit "PREFER NUMERIC CONTRAST" instruction.

2. **DeBono × Schwartz framework may be over-indexing on register
   rather than concreteness.** When the chosen pairing is "red /
   problem_aware", the prompt nudges raw emotion — but emotion at
   abstraction-level reads as flat. The pairing should still demand
   concrete-detail anchoring.

3. **Caption length is fine, headline isn't punchy enough.** The model
   spends its concrete-detail budget in caption/body. Headline gets
   parallel structure but not the gut-punch.

4. **Possible regression vs an earlier working version.**
   Check `git log --all --oneline -- api/lib/contentProducer/systemPrompt.js`
   for the commit that produced the reference. If there's an earlier
   version with stronger hook discipline, diff against current.

5. **Block 17 fictional examples may be polluting style.**
   The system prompt teaches voice via 3 fictional brand examples.
   If those examples don't hit the punchy-number register, the model
   trains on the wrong cadence.

---

## Out of scope for the reviewer

- Pipeline plumbing (verified working)
- Compositor templates (just ported from the canonical Claude Code design
  bundle — visual layer is fine)
- Schema strictness (R8/R9 audits already tightened these)
- Cost attribution (verified)
- Idempotency / cron resume (verified)

---

## Test bench

To rerun the writer cheaply against a known input:

```bash
cd /Users/stuarta/stitch
node scripts/e2e-stage1.js
```

This costs ~$1–4 of Anthropic spend per attempt. Topic, brand, and full
research context are pre-set (Assureful, "Subrogation Letter" topic).
Reads `.env` for keys. Writes outputs to Supabase + downloads PNGs to
`/tmp/e2e-outputs/`.

To inspect what Opus actually emitted (last successful run):

```sql
SELECT response_pack -> 'outputs'
FROM content_producer_traces
WHERE workspace_run_id = '<run_id>';
```

---

## Recommended review process

1. Read `systemPrompt.js` Block 1 → Block 22 in order. ~30 min.
2. Read `slotContracts.js` for the brutalist style. ~10 min.
3. Run `node scripts/e2e-stage1.js` once. Look at the trace pack JSON +
   the rendered PNGs. ~5 min.
4. Diagnose: is the gap in the prompt's hook discipline, the framework
   selection, the slot contract, or the schema?
5. Recommend: minimal changes (prompt edits) → moderate (slot contract
   tightening) → severe (rebuild from a working git-history version).

---

## Author's note

The reviewer should know: this codebase has had ~9 audit rounds in the
last week, all on the schema + plumbing layers. The writer prompts
themselves received less direct rework than they probably needed. If
the prompts were authored against a different (earlier) compositor +
schema, they may be subtly out of register with the current contracts.
A diff against an earlier working commit would surface this fast.
