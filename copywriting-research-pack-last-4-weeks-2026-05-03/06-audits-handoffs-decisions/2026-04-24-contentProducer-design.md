# contentProducer — Unified Writer Rebuild

**Status:** IN PROGRESS — initial scope amended 2026-04-24 evening.
**Date:** 2026-04-24
**Author:** Opus 4.7 (main session)
**Scope:** Replace the 3-engine Writer split (posts / carousel / ad) with ONE unified call per topic. Wire distilled brief into the Writer as the single source of truth. Add Brand-Kit research-stream configuration. Relocate PAA to topic discovery. Background-safe, batched, cached.

## Amendments (2026-04-24 evening — supersedes parts of §6 and §17 below)

1. **No V1 retention / no feature flag.** The original §17 rollout plan introduced a `CONTENT_PRODUCER_V2` feature flag and retained the V1 engines as a rollback. REVERSED: V1 engines (`postsProductionEngine.js`, `carouselProductionEngine.js`, `fichteanWriter/formats/{social_post,carousel,ad_copy}.js`) are DELETED. The flag is DELETED. The `if (!V2) { ...V1... } else { ...V2... }` branch is DELETED. contentProducer IS the runner. Legacy HTTP endpoints that called deleted engines (`/api/ads/campaigns/:id/generate`, `/api/ads/variations/:id/regenerate`) are DELETED. Legacy UI hitting those paths 404s until the future orchestrator redesign replaces it.

2. **No "9 post structures" enum.** The original §6 slot contracts embedded `post_style` drawn from 9 enumerated structures (paradox / story_pivot / evidence_stack / myth_killer / framework / quiet_confession / autopsy / how_to_breakdown / deep_dive). Also removed: `arc_type` for carousels and `hook_technique` for ads. Template-picking AI writing is the old way. The Writer's shape emerges from the Fichtean Curve acting on the distilled brief's tension, framed by DeBono × Schwartz + emotional driver. See memory `feedback_no_template_structures`.

3. **No fallback defaults.** Every `||` fallback to a silent default was replaced with a `throw`. Missing `brand_profile.design_language_id`, empty `brand_profile.output_formats`, missing `brand_kit.colors` role-pins, missing `brand_kit.production_defaults.carousel.slide_count`, missing `brand_kit.research_streams.enabled` — all throw. Broken brands fail loudly.

---

## 1. Motivation (the user's mental model)

```
Brand Kit  →  knowledge    (identity, colours, voice, hard rules, enabled research streams)
Distiller  →  research     (Exa + SERP firehose distilled into a structured brief per topic)
Writer     →  brain        (one call per topic; emits every requested format × platform in one pass)
Style Lang →  output       (compositor renders what the Writer emitted into the 4 visual languages)
```

The current code violates this model in three places:
1. Writer is split into 3 engines that run independent Opus calls per format — no shared reasoning across post/carousel/ad for the same topic.
2. Distilled brief arrives at the Writer and is silently dropped by the destructure; the Writer writes from brand context + craft rules alone (grounding is bypassed).
3. Research streams are hardcoded in the runner rather than configured per-brand on the Brand Kit.

The rebuild consolidates everything into a single `contentProducer` module. The three legacy engines are left in place (dead code, removed after E2E verification).

---

## 2. High-level architecture

```
workspace_runs.items[i]  (topic)
        │
        ▼
[topicResearcher]  ← reads brand_kit.research_streams (NEW)
        │            PAA removed from this phase (moves to discovery)
        ▼
  research_context
        │
        ▼
[briefDistiller]  ← existing, unchanged apart from upstream now brand-configured
        │
        ▼
  distilled_brief  ◀── the sole Writer input (plus brand kit + output_config)
        │
        ▼
[contentProducer] ── ONE Opus 4.7 call ──▶  PackV1 (dynamic schema)
        │                                    {
        │                                      meta, narrative_strategy,
        │                                      outputs: [
        │                                        { slot_key, format, platform,
        │                                          placement, style_language,
        │                                          role, content: {...} }
        │                                      ]
        │                                    }
        ▼
[runner unpacks PackV1 into N workspace_run_outputs rows]
        │
        ▼
  per-row compositor render (generateCompositionPlan → renderComposition)
```

`workspaceRunner` loses its `runPostPlatform` / `runCarouselForPlatform` / `runAdForPlatform` loops. It gains one `runContentProducerForTopic` call that returns a PackV1, then uses existing compositor code to render each output in the pack.

---

## 3. File layout

### New module: `api/lib/contentProducer/`

| File | Purpose |
|---|---|
| `index.js` | Entry point. `produceContent({ topic, brandKit, brandProfile, distilledBrief, outputConfig, username })` → `PackV1`. |
| `outputConfig.js` | `buildOutputConfig({ brandKit, brandProfile, topic, overrides })` — dynamically constructs the output_config from brand defaults + topic context. Exports `OutputConfigSchema` (Zod). |
| `packSchema.js` | Dynamic PackV1 schema builder. `buildPackSchema(outputConfig)` returns a Zod schema with ONLY the requested slots. |
| `systemPrompt.js` | Builds the comprehensive system prompt. Splits into stable blocks (cached) + dynamic blocks (not cached). Exports `buildSystemBlocks(args)`. |
| `userPrompt.js` | Builds the user message. Embeds the full distilled brief + output_config + topic. |
| `slotContracts.js` | The exact output contract per `(style_language × format × role)`. Data, not prose — read by `packSchema.js` + `systemPrompt.js`. |
| `brandPalette.js` | Parses `brandKit.colors` into the role-tagged palette the Writer needs (marker, eyebrow, image reference). Wraps `normaliseBrandColors`. |
| `qualityGates.js` | Runs the quality gate across every emitted output slot. Aggregate report. Retry-once wrapper using existing `runWithQualityRetry` pattern. |
| `batch.js` | Anthropic Batch API path — `submitContentBatch(items)` + `collectContentBatch(batchId)`. Mirrors `briefDistiller.js` batch pattern. |
| `logging.js` | Structured trace log (what Opus saw, what it emitted) persisted to `content_producer_traces` table for postmortem. |

### Modified files

| File | Change |
|---|---|
| `api/lib/workspaceRunner.js` | Replace the 3-loop section with one `produceContent` call per topic. Unpack `PackV1.outputs` → workspace_run_outputs rows. Existing compositor/upload code reused per row. |
| `api/lib/topicResearcher.js` | Accept `enabled_streams` from brand config (already supports `enabled` param — just wire the read). PAA stays in stream registry; removed from default enabled set. |
| `api/brands/generate-topics.js` | Explicitly enable PAA for the topic-discovery research call. |
| `src/components/modals/BrandKitModal.jsx` | New "Research Streams" section under the Strategy tab. Checkboxes per stream, with descriptions. |
| `server.js` | Register the existing distiller-batch cron poller pattern for the new `content_producer_batches` table (mirror path, identical shape). |

### New DB migrations

| Migration | Purpose |
|---|---|
| `20260424a_brand_kit_research_streams.sql` | Adds `brand_kit.research_streams jsonb NOT NULL DEFAULT '{"enabled":["exa_news","exa_contents","serp_news","serp_trends","forums","case_law"]}'`. PAA deliberately excluded from the default. |
| `20260424b_content_producer_batches.sql` | Tracking table mirroring `distiller_batches` — stores Anthropic batch id, workspace_run_id, expected custom_ids, status. Used by the resume poller. |
| `20260424c_content_producer_traces.sql` | Append-only trace log — `{ run_id, topic_index, prompt_bytes, response_bytes, timing, cost }`. For postmortem when output looks wrong. |

### Deleted (after E2E verification, not in this rebuild)

- `api/lib/postsProductionEngine.js`
- `api/lib/carouselProductionEngine.js`
- `api/lib/fichteanWriter/formats/social_post.js`
- `api/lib/fichteanWriter/formats/carousel.js`
- `api/lib/fichteanWriter/formats/ad_copy.js`

Listed here so the scope is visible. Removal happens in a separate commit after the new path is proven end-to-end.

---

## 4. `output_config` — the dynamic tuple contract

### 4.1 Shape

```ts
interface OutputConfig {
  style_language: 'brutalist' | 'quiet_editorial' | 'duotone_editorial' | 'magazine_cover_portrait';
  brand_rules: {
    brand_name: string;
    brand_domain: string;        // e.g. 'product liability for amazon sellers'
    hard_rules: string[];         // verbatim from brand_kit.hard_rules — never broken
    voice_samples: string[];      // verbatim lines the Writer matches
    prohibited_phrases: string[]; // brand-specific banned list
  };
  palette: BrandPalette;          // see §8
  outputs: OutputSlot[];
}

type OutputSlot =
  | PostSlot
  | CarouselSlot
  | AdSlot;

interface PostSlot {
  slot_key: string;           // stable id, e.g. 'post.linkedin'
  format: 'post';
  platform: 'linkedin' | 'x' | 'facebook' | 'threads' | 'instagram' | 'pinterest' | 'og_card';
  placement: PlacementSpec;   // full placement object (dimensions, safe_inset, char_limits)
  role: 'single_frame';       // posts are always single_frame
}

interface CarouselSlot {
  slot_key: string;           // 'carousel.instagram'
  format: 'carousel';
  platform: 'instagram' | 'linkedin' | 'facebook' | 'tiktok';
  placement: PlacementSpec;
  slide_count: number;        // 5-10, derived from brand default
  card_roles: CardRole[];     // derived from slide_count: ['cover', 'interior', 'interior', ..., 'cta' | 'interior']
}

type CardRole = 'cover' | 'interior' | 'cta';

interface AdSlot {
  slot_key: string;           // 'ad.meta' | 'ad.linkedin' | 'ad.google_rsa'
  format: 'ad';
  platform: 'meta' | 'linkedin' | 'google_rsa';
  placement: PlacementSpec | null;   // null for google_rsa (text-only)
  variations: number;         // 3 for meta/linkedin, N/A for google_rsa
}

interface PlacementSpec {
  id: string;                 // e.g. 'linkedin_feed_4_5'
  aspect_ratio: string;
  dimensions: { width: number; height: number };
  safe_inset: { top: number; right: number; bottom: number; left: number };
  char_limits: { headline: number; body: number; cta: number };
  platform_renders_cta: boolean;
}
```

### 4.2 Construction (`buildOutputConfig`)

```ts
buildOutputConfig({
  brandKit,        // full row
  brandProfile,    // full row
  topic,           // { title, hook_concept, story_context, emotional_driver? }
  overrides = {}   // per-topic override map, future hook
}) → OutputConfig
```

Algorithm:

1. `style_language` = `overrides.style_language` ?? `brand_profile.design_language_id` ?? `suggestDesignLanguageFor(brandProfile)`.
2. `brand_rules` = pulled from `brandKit` + `brandProfile` (brand_name, brand_domain, hard_rules, voice_samples, prohibited_phrases).
3. `palette` = `buildBrandPalette(brandKit.colors)` (see §8).
4. Iterate `brand_kit.production_defaults.enabled_formats` (`['post', 'carousel', 'ad']` typical). For each:
   - `post`: for each platform in `brand_profile.format_platforms.post`, resolve placement via `POST_PLATFORM_TO_PLACEMENT` (existing map), emit one `PostSlot`.
   - `carousel`: for each platform in `brand_profile.format_platforms.carousel`, resolve placement via `CAROUSEL_PLATFORM_TO_PLACEMENT`, read `brand_kit.production_defaults.carousel.slide_count` (default 8), compute `card_roles` from count (cover first; last slide = 'cta' if `production_defaults.carousel.include_cta_card === true` else 'interior'), emit one `CarouselSlot`.
   - `ad`: for each platform in `brand_profile.format_platforms.ad`, resolve `AD_PLATFORM_CONFIG` (existing), set `variations = 3` for meta/linkedin, emit `AdSlot`.
5. Per-topic overrides (`overrides.platforms_to_skip`, `overrides.slide_count_override`) applied last.
6. `distilled_brief.emission_guide.platforms_to_skip` is read — any slot whose platform appears there is dropped.

**Dynamic means:** the shape of `outputs[]` differs per brand (different enabled formats), per topic (distiller can skip platforms for this topic), per-call (user/runner can override). The schema is built FROM this array, not from a fixed union.

### 4.3 Example (Assureful, 1 topic, full enabled set)

```json
{
  "style_language": "brutalist",
  "brand_rules": {
    "brand_name": "Assureful",
    "brand_domain": "product liability insurance for Amazon sellers",
    "hard_rules": ["never promise coverage levels", "never name competitors by brand"],
    "voice_samples": ["..."],
    "prohibited_phrases": ["turnkey", "best-in-class"]
  },
  "palette": { /* see §8 */ },
  "outputs": [
    { "slot_key":"post.linkedin",    "format":"post",     "platform":"linkedin",  "placement": { "id":"linkedin_feed_4_5", "dimensions":{"width":1080,"height":1350}, "char_limits":{"headline":70,"body":180,"cta":0} }, "role":"single_frame" },
    { "slot_key":"post.x",           "format":"post",     "platform":"x",         "placement": { "id":"x_feed_16_9",       "dimensions":{"width":1600,"height":900},  "char_limits":{"headline":70,"body":110,"cta":0} }, "role":"single_frame" },
    { "slot_key":"post.facebook",    "format":"post",     "platform":"facebook",  "placement": { "id":"meta_feed_4_5",     "dimensions":{"width":1080,"height":1350}, "char_limits":{"headline":40,"body":125,"cta":20} }, "role":"single_frame" },
    { "slot_key":"carousel.linkedin","format":"carousel", "platform":"linkedin",  "placement": { "id":"linkedin_feed_1_1",  "dimensions":{"width":1080,"height":1080}, "char_limits":{"headline":70,"body":150,"cta":0} }, "slide_count":8, "card_roles":["cover","interior","interior","interior","interior","interior","interior","cta"] },
    { "slot_key":"ad.meta",          "format":"ad",       "platform":"meta",      "placement": { "id":"meta_feed_1_1",      "dimensions":{"width":1080,"height":1080}, "char_limits":{"headline":40,"body":125,"cta":20} }, "variations":3 },
    { "slot_key":"ad.linkedin",      "format":"ad",       "platform":"linkedin",  "placement": { "id":"linkedin_feed_1_91", "dimensions":{"width":1200,"height":628},  "char_limits":{"headline":70,"body":150,"cta":0} }, "variations":3 },
    { "slot_key":"ad.google_rsa",    "format":"ad",       "platform":"google_rsa","placement": null, "variations":null }
  ]
}
```

---

## 5. PackV1 — the dynamic output schema

### 5.1 Shape (general form)

```ts
interface PackV1 {
  meta: {
    topic_title: string;            // echoed back for safety
    style_language: string;
    topic_anchor_sentence: string;  // one-sentence the Writer's output is anchored to
    grounding_source_urls: string[];// URLs from distilled_brief.grounding the Writer actually used
  };
  narrative_strategy: {
    thesis: string;                 // ONE argument threaded through all outputs
    tension: string;                // the contradiction driving the narrative
    emotional_driver: 'fear' | 'identity' | 'curiosity' | 'injustice' | 'wonder';
    primary_hook: string;           // the core hook in ≤80 chars; other outputs echo/adapt it
  };
  outputs: OutputEmission[];
  _quality_gate: AggregateQualityGate;
}

type OutputEmission =
  | PostEmission
  | CarouselEmission
  | AdMetaEmission
  | AdLinkedInEmission
  | AdGoogleRSAEmission;

interface PostEmission {
  slot_key: string;                 // must match an output_config slot
  format: 'post';
  platform: string;
  style_language: string;
  content: PostContent;             // shape depends on style_language (§6)
  image: {
    prompt: string;                 // for FAL / image gen; 30-60 words; no text, no logos
    palette_references: string[];   // natural-language palette hints e.g. ['deep indigo','warm cream']
  };
  caption: string;                  // platform-formatted full caption body
  hashtags: string[];               // without #
}

interface CarouselEmission {
  slot_key: string;
  format: 'carousel';
  platform: string;
  style_language: string;
  caption_text: string;             // expands the deck, not a summary
  visual_world: string;             // ONE physical environment described for all slides
  slides: SlideEmission[];          // length === card_roles.length
}

interface SlideEmission {
  card_role: 'cover' | 'interior' | 'cta';
  card_index: number;               // 0-indexed
  content: CardContent;             // shape depends on style_language × card_role (§6)
  image: {
    prompt: string;                 // SAME visual_world, different angle; 20-40 words
    palette_references: string[];
  };
}

interface AdMetaEmission {
  slot_key: string;
  format: 'ad';
  platform: 'meta';
  style_language: string;
  variations: AdMetaVariation[];    // exactly 3
}
// AdLinkedInEmission, AdGoogleRSAEmission follow the same pattern — schemas in §6.4.
```

### 5.2 Dynamic build (`buildPackSchema`)

```ts
buildPackSchema(outputConfig: OutputConfig): ZodSchema
```

Builds a Zod schema using `z.discriminatedUnion('slot_key', [...])` where each slot_key's variant is constructed from that slot's `(style_language × format × role)`. Slots not in `output_config.outputs` are NOT in the schema — Claude can't emit them accidentally.

This is the "dynamic = no wasted tokens, no slot drift" behaviour. If a run only needs `post.linkedin` and `ad.google_rsa`, the schema only has those two variants. Opus literally cannot produce a carousel for this topic even if its training wants to.

Caching note: the schema is NOT cacheable across topics (because output_config varies). Only the system prompt's stable blocks are cached.

---

## 6. Per-combination output contracts (the `slotContracts.js` matrix)

This is the heart of the spec. Every combination below is a hard constraint the Writer must hit. The Zod schema enforces via `.max()`, `.min()`, `.regex()`, `.literal('')`. The system prompt states each constraint in English so Claude understands intent.

### 6.1 Brutalist

**Signature moves (from `api/lib/designLanguages/brutalist.js`):** Inter 900 uppercase (CSS transforms — source is natural case), ONE `highlight_band` on one word in `palette.accent`, top + bottom mono chrome, shadow/paper/accent colour-block grounds (or heavy-overlay photo). No body text on single-frame posts. No emoji. No hedging.

| Slot                          | headline                                                        | eyebrow                     | body                                 | marker_word                                           | image                                                                                | notes |
|-------------------------------|-----------------------------------------------------------------|-----------------------------|--------------------------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------|-------|
| post / single_frame           | 5–12 words, ≤40 or 70 chars per placement `char_limits.headline`, natural case (no uppercasing in source) | optional; 2–5 words or null | **`""` (empty string enforced)**     | exactly ONE word from headline; from `emission_guide.marker_word_candidates` | required if `image_free !== true`; 30–60 words; describe scene that harmonises with shadow+accent palette; no text, no logos | Writer picks one of 5 brutalist strategies (paper_on_ink, ink_on_paper, accent_ground, photo_ground_dark, photo_ground_paper) and emits it as `emitted_variant` |
| carousel / cover              | 3–8 words, hook phrasing, information-gap, no self-contained statement | optional 2–5 words | `""` | ONE word from headline | required; 30–60 words; SAME visual_world as interior/cta; anchor shot | Sets the visual_world string (1–2 sentences) for the whole deck |
| carousel / interior           | ≤10 words per slide, beat of the narrative                     | skip for brutalist interior (internal marker glyph does the job) | 1–2 sentences, ≤180 chars; must carry ONE specific fact from `distilled_brief.grounding` (fact index cited in `_fact_refs[]`) | ONE word from headline | 20–40 words; SAME visual_world, different camera angle | `_fact_refs[]` is a side-channel — array of `distilled_brief.grounding.key_facts` indexes used |
| carousel / cta                | ≤8 words; prompt-style, not a headline                         | skip                        | optional ≤120 chars                  | ONE word from headline OR cta_text                    | 20–40 words; SAME world                                                              | `cta_text` from enum; button goes on top of palette.paper ground regardless of carousel theme |
| ad.meta variation             | ≤40 chars per Meta limit                                       | n/a                         | `primaryText` ≤600 chars, first 125 chars is the above-fold hook; `description` ≤30 chars | ONE word chosen from primaryText first sentence | `image_brief` 20–40 words matching this variation's angle | `cta` enum per Meta list; `hook_technique` one of {paradox, contradiction, information_gap, specificity_signal, confession} |
| ad.linkedin variation         | ≤200 chars per LinkedIn hardcap                                | n/a                         | `introText` ≤600 chars mini-arc; `description` ≤300 chars | ONE word from introText first paragraph | `image_brief` 20–40 words | `cta` enum per LinkedIn list |
| ad.google_rsa                 | 15 headlines, each ≤30 chars                                   | n/a                         | 4 descriptions, each ≤90 chars        | n/a (text-only ad surface)                             | `image_brief` 20–40 words (for optional display image)                               | No exclamation marks, no ALL CAPS words, each headline unique |

**Brutalist-specific image palette-reference rule:** image_prompt MUST name the shadow (ink) colour by natural-language hue, MAY name the accent colour, MUST NOT name the paper colour (paper is the overlay, not the scene).

### 6.2 Quiet Editorial

**Signature moves (from `api/lib/designLanguages/quietEditorial.js`):** Playfair Display 400 (headline) + Inter 700 (eyebrow), paper ground always, serif emphasis (italic), low-saturation palette, generous whitespace. Marker band is 30% height (margin-annotation feel), not a shout. No photo. 3 strategies: centered / masthead / signed.

| Slot                          | headline                                                        | eyebrow                         | body                                     | marker_word                                           | image                                                                                | notes |
|-------------------------------|-----------------------------------------------------------------|---------------------------------|------------------------------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------|-------|
| post / single_frame           | ≤12 words, natural case, NOT uppercase                         | optional; 2–4 words, all-caps tracked | optional; if present, 1 italic line ≤80 chars (for `signed` variant) | optional ONE word highlight_band in palette.marker (subtle) | n/a — quiet is `image_free` always | `emitted_variant` ∈ {centered, masthead, signed} |
| carousel / cover              | ≤10 words serif display, italic-capable                         | optional                        | `""`                                     | optional                                              | n/a                                                                                  | visual_world string still emitted (null-safe) so downstream compositor can ignore |
| carousel / interior           | ≤10 words                                                      | skip                            | 1–2 sentences ≤160 chars (can be longer than brutalist — Quiet breathes), italic capable | optional                                              | n/a                                                                                  | fact-ref required from distilled_brief |
| carousel / cta                | ≤8 words                                                       | skip                            | optional ≤120 chars                       | optional                                              | n/a                                                                                  | CTA button uses palette.ink outline on paper |
| ad.meta / linkedin / google   | Same per-platform char caps as Brutalist; tonally softer: no ALL CAPS, no shouts; italic possible | n/a                             | Same caps; sentences can breathe with commas | Minimal; quiet doesn't shout |                                                                                      | Google RSA still bans exclamation per Google policy (unrelated to Quiet's voice) |

**Quiet-specific palette-reference rule:** image is not emitted, but the `palette_references` field stays present at the emission level and is set to an empty array to avoid schema surprises downstream.

### 6.3 Duotone Editorial

**Signature moves:** full-bleed duotone photograph (shadow + primary mapped via screen+multiply blends), Inter 800 uppercase headline anchored bottom-left, scrim ramp for legibility. Always has an image. Three variants: full_bleed / split_horizontal / top_strip.

| Slot                          | headline                                                        | eyebrow                         | body                                     | marker_word                                           | image                                                                                | notes |
|-------------------------------|-----------------------------------------------------------------|---------------------------------|------------------------------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------|-------|
| post / single_frame           | ≤50 chars (short headlines read best against duotone), natural case | optional 2–5 words              | optional; only emitted for split_horizontal variant | ONE word via highlight_band using palette.primary (pops through dark scrim) | required; 30–60 words; palette_references MUST include both `palette.duotone_dark` and `palette.duotone_light` natural-language hues; image subject direction pulled from `distilled_brief.emission_guide.image_subject_direction` | `emitted_variant` ∈ {full_bleed, split_horizontal, top_strip} |
| carousel / cover              | ≤8 words                                                       | optional                        | `""`                                     | ONE word                                              | required; SAME visual_world across deck                                              | |
| carousel / interior           | ≤10 words                                                      | skip                            | 1–2 sentences ≤180 chars                 | ONE word                                              | required; SAME world, new angle; scrim_opacity = 0.30 (beat slides, less scrim)       | fact-ref required |
| carousel / cta                | ≤8 words                                                       | skip                            | optional ≤120 chars                      | ONE word                                              | required; scrim_opacity back to 0.70 so button reads                                  | |
| ad.meta / linkedin / google   | Same per-platform caps as Brutalist                             | n/a                             | Same caps                                | Same                                                   | image_brief MUST reference duotone palette                                            | google_rsa still text-only; image_brief is for the optional display image |

### 6.4 Magazine Cover Portrait

**Signature moves:** Playfair 900 headline, masthead rule top + bottom, two-column dropcap variant, editorial dateline mono chrome. Paper ground always. 3 variants: masthead_center / two_column / pull_quote.

| Slot                          | headline                                                        | eyebrow                         | body                                     | marker_word                                           | image                                                                                | notes |
|-------------------------------|-----------------------------------------------------------------|---------------------------------|------------------------------------------|-------------------------------------------------------|---------------------------------------------------------------------------------------|-------|
| post / single_frame           | ≤12 words, natural case, serif-friendly                         | short dateline ("Vol. 04 · No. 12" OR 2–4 words) | optional; rendered in two_column / pull_quote variants as Playfair 400 italic body ≤240 chars | optional highlight_band 35% height in palette.marker | optional (magazine is paper-led; image is rare — only when masthead variant wants a cover photograph like a magazine) | `emitted_variant` ∈ {masthead_center, two_column, pull_quote}; `_meta.issue_number` (planner-emitted random 2-digit) passed through |
| carousel / cover              | ≤8 words                                                       | dateline                        | `""`                                     | optional                                              | optional                                                                             | |
| carousel / interior           | ≤10 words                                                      | dateline                        | ≤160 chars, Playfair italic possible     | optional                                              | optional                                                                             | fact-ref required |
| carousel / cta                | ≤8 words                                                       | dateline                        | optional ≤120 chars                      | optional                                              | optional                                                                             | |
| ad variations                 | Same per-platform caps, serif-leaning voice where Meta/LinkedIn allow | n/a                             | —                                        | —                                                      | —                                                                                    | |

### 6.5 Cross-language invariants (apply to every slot)

1. Every slide/post with a `fact-ref requirement` MUST include at least one index into `distilled_brief.grounding.key_facts[]` via the `_fact_refs` side-channel on the emission. If the brief has no facts, the Writer must emit `_fact_refs: []` AND the headline/body must use hedged/abstract language (no invented specifics).
2. No em dash. No semicolons. No "which" clauses. Enforced by regex in Zod transform + banned-phrase gate.
3. Banned openers, AI clichés, hedging words — same lists as current quality gates, applied across every emitted content string.
4. `emotional_driver` is set at the PackV1.narrative_strategy level and reused across every output for the topic — ads may select per-variation drivers from the pack-level but must echo the primary.
5. `narrative_strategy.thesis` must appear, in spirit, across all outputs (not verbatim — the thesis is the through-line).

---

## 7. System prompt structure

The system prompt is assembled from BLOCKS. Stable blocks get `cache_control: { type: 'ephemeral' }`. Dynamic blocks don't.

### 7.1 Block layout (in order)

| # | Block                                       | Stability | Cached | Notes |
|---|---------------------------------------------|-----------|--------|-------|
| 1 | Identity / role                             | stable    | ✅      | "You are Stitch's unified contentProducer." |
| 2 | Truth Discipline (anti-fabrication)         | stable    | ✅      | Same wording as current engines; rewritten to reference distilled brief explicitly |
| 3 | Narrative theory (Fichtean curve, Gap, Kahneman, etc.) | stable | ✅ | Reuse `buildNarrativeTheorySection` output — baked in |
| 4 | Emotional drivers (5 drivers, compressed)   | stable    | ✅      | Reuse `buildDriverSection` — all 5 |
| 5 | Visual grammar                              | stable    | ✅      | Reuse `buildVisualGrammarSection` |
| 6 | Post structures (9 Fichtean structures)     | stable    | ✅      | Reuse existing guide |
| 7 | Craft rules (sentence discipline, banned phrases) | stable | ✅ | Existing rules, consolidated |
| 8 | The 4 style language contracts (full section 6 above, verbatim) | stable | ✅ | THE BIG ONE — every slot contract spelled out |
| 9 | Platform specs (all 5 post platforms + 3 ad platforms + carousel caption rules per platform) | stable | ✅ | Reuse `PLATFORM_SPECS` data from current engines, consolidated |
| 10 | Output contract boilerplate (tool_use, pack shape, _fact_refs convention) | stable | ✅ | Explains the `produce_content_pack` tool call |
| --- | ----- END STABLE BLOCKS (cached) ---------- | ---       | ---    | --- |
| 11 | Active output_config for this topic        | dynamic   | ❌      | The specific slots + placements + style language for THIS call |
| 12 | Brand context (name, domain, voice samples, hard rules, prohibited phrases) | dynamic | ❌ | Full brand rules |
| 13 | Brand palette (role-tagged colours with natural-language names) | dynamic | ❌ | `buildBrandPaletteSection` output |
| 14 | Audience framing (from brand_profiles.audience_research if present) | dynamic | ❌ | Reuse `buildAudienceFramingSection` |
| 15 | **The distilled brief — IN FULL** (topic_clarity, grounding, audience_signals, market_pulse, brand_alignment, emission_guide) | dynamic | ❌ | Structured sections with explicit placement rules pointing at output slots |

### 7.2 Why this ordering

- Stable blocks get cached, so on the 2nd+ call within the 5-minute window the input cost drops ~90% on those blocks.
- The distilled brief is LAST so Claude holds it freshest in attention when emitting.
- `output_config` is before brand context so Claude knows what slots exist before processing brand rules.

### 7.3 Explicit placement rules (embedded in block 15)

The distilled brief section includes prose like:

> **Use `emission_guide.marker_word_candidates`.** When a slot requires a `marker_word`, you MUST choose a word from this list. If none fits the slot's headline, pick a word from the headline itself — do not invent unrelated emphasis.
>
> **Use `emission_guide.headline_candidates` as your starting pool.** For every `post` or `ad` headline slot, you MAY pick a candidate verbatim OR adapt one to fit the slot's char cap. For `carousel.cover` slots, treat candidates as seeds. Never ignore the pool.
>
> **Use `grounding.key_facts` as your ONLY factual source.** Every emitted content string carrying a specific number / entity / quote MUST have its `_fact_refs` side-channel populated with the brief-array indexes of the facts used. Emitting a specific claim without a corresponding `_fact_refs` entry is a contract violation.
>
> **Use `audience_signals.voice_of_customer` verbatim.** Quotes in copy are quoted from this list — do not paraphrase. If a slot's voice benefits from a customer quote and the list is empty, use hedged language instead.
>
> **Use `emission_guide.image_subject_direction` as the image prompt seed.** The Writer adapts it per style language (brutalist = cropped + overlay-ready; duotone = scenic + palette-friendly; quiet/magazine may not emit image at all).

### 7.4 Brand palette placement rules (embedded in block 13)

Verbatim section the Writer receives:

> BRAND PALETTE ROLES
>
> `palette.ink` = `#XXXXXX` (natural-language hue: "deep midnight"). Used for: text on light grounds, logo on light grounds, interior ink of brutalist ink_on_paper, magazine masthead rules, quiet centered body text.
>
> `palette.paper` = `#XXXXXX` (natural-language hue: "warm cream"). Used for: light ground, text on dark grounds, brutalist paper_on_ink headline, magazine cover field, quiet ground.
>
> `palette.accent` (a.k.a. `palette.marker`) = `#XXXXXX` (natural-language hue: "electric coral"). Used for: highlight_band colour on brutalist marker word; NOT used for image palette description.
>
> `palette.primary` = `#XXXXXX` (natural-language hue: "ocean teal"). Used for: brutalist accent_ground variant; duotone's `duotone_light` mapping if role not explicit.
>
> `palette.duotone_dark` = `#XXXXXX` (natural-language hue: "graphite black"). Used for: duotone photo dark mapping + scrim colour.
>
> `palette.duotone_light` = `#XXXXXX` (natural-language hue: "faded coral"). Used for: duotone photo light mapping (multiply layer).
>
> RULES FOR IMAGE PROMPTS:
> - Describe the scene using **natural-language hue names**, never hex codes.
> - Duotone image prompts must mention both `duotone_dark` and `duotone_light` hues.
> - Brutalist image prompts must mention `ink` hue (for photo_ground_dark) OR `paper` hue (for photo_ground_paper). For image_free variants, emit `image.prompt = null`.
> - Quiet + Magazine image_free variants emit `image = { prompt: null, palette_references: [] }`.

This is what the user meant by "explicit placement, not vague." Named slot, named colour, named usage.

---

## 8. Brand Palette extraction (`brandPalette.js`)

Wraps `normaliseBrandColors(brandKit.colors)` (existing) and adds natural-language hue naming.

```ts
interface BrandPalette {
  ink:           { hex: string; hue_name: string };
  paper:         { hex: string; hue_name: string };
  accent:        { hex: string; hue_name: string };  // a.k.a. marker
  primary:       { hex: string; hue_name: string };
  shadow:        { hex: string; hue_name: string };  // alias for ink in some languages
  duotone_dark:  { hex: string; hue_name: string };
  duotone_light: { hex: string; hue_name: string };
}
```

`hue_name` generation:

1. Convert hex → HSL.
2. Match HSL against a hand-curated LUT of 40 hue names (from deep-midnight / graphite / ocean-teal / electric-coral / bone-white / faded-sand / ...).
3. The Writer receives the hue_name in the prompt; the compositor uses the hex. Both always present.

The LUT is in `brandPalette.js` — data, not logic. Easy to tune later.

---

## 9. User message structure

```
═══ TOPIC ═══
Title: ...
Hook concept: ...
Story context: ...

═══ OUTPUT CONFIG (this topic) ═══
Style language: brutalist
Outputs requested (7):
- post.linkedin  →  placement linkedin_feed_4_5  (1080×1350, headline ≤70, body ≤180)
- post.x         →  placement x_feed_16_9       (1600×900,  headline ≤70, body ≤110)
- ...
- ad.google_rsa  →  15 headlines + 4 descriptions (text-only)

═══ INSTRUCTIONS ═══
Emit the produce_content_pack tool call with one entry in `outputs[]` per slot above. Each emission MUST:
- Match its slot_key verbatim.
- Conform to the style-language × role output contract in your system prompt.
- Populate `_fact_refs` side-channel when specifics are used.
- Echo the pack-level `narrative_strategy.thesis` in spirit across every output.
- Draw from `distilled_brief.emission_guide.*` candidate pools.
```

Short and declarative. The system prompt is where the complexity lives.

---

## 10. `contentProducer.produceContent` — control flow

```ts
async function produceContent({
  topic,
  brandKit,
  brandProfile,
  distilledBrief,       // REQUIRED — no fallback path if null; throws
  outputConfig,         // REQUIRED — pre-built by runner
  username,
  allowLowQuality = false,
}) {
  if (!distilledBrief) throw new Error('produceContent: distilledBrief required; no raw-research fallback');
  if (!outputConfig?.outputs?.length) throw new Error('produceContent: outputConfig.outputs must be non-empty');

  const packSchema  = buildPackSchema(outputConfig);
  const systemBlocks = buildSystemBlocks({ outputConfig, brandKit, brandProfile, distilledBrief });
  const userMessage  = buildUserMessage({ topic, outputConfig });

  return runWithQualityRetry(
    async ({ _previousGateFailures }) => {
      const response = await client.messages.create({
        model: 'claude-opus-4-7',
        max_tokens: 16000,                   // ample headroom for full pack
        system: systemBlocks,                // array with cache_control markers
        messages: [{ role: 'user', content: userMessage }],
        tools: [{
          name: 'produce_content_pack',
          description: 'Emit the full content pack for this topic.',
          input_schema: zodToJsonSchema(packSchema, { $refStrategy: 'none' }),
        }],
        tool_choice: { type: 'tool', name: 'produce_content_pack' },
      });
      const toolUse = response.content.find((b) => b.type === 'tool_use');
      if (!toolUse) throw new Error(`produceContent: no tool_use (stop_reason=${response.stop_reason})`);

      const pack = packSchema.parse(toolUse.input);
      const gate = runPackQualityGate(pack, { brandKit });
      return { ...pack, _quality_gate: gate };
    },
    { allowLowQuality, formatLabel: 'content_pack' }
  );
}
```

Quality gate across the whole pack — a single aggregate `_quality_gate`, with per-slot violations tagged.

---

## 11. Runner changes (`workspaceRunner.js`)

Before (conceptual):
```
for each topic:
  research → distill → (post loop + carousel loop + ad loop)  // 3 Opus calls/topic
```

After:
```
for each topic:
  research → distill → contentProducer (ONE Opus call) → unpack PackV1.outputs → render+upload per emission
```

Key implementation details:

- The 3 `runPostPlatform` / `runCarouselForPlatform` / `runAdForPlatform` functions are replaced with one `renderEmission(emission, brandKit, placement, supabase, ...)` helper that dispatches on `emission.format`.
- Row inserts move AFTER the Writer returns — we know exactly which slots were emitted, no ghost rows for dropped platforms.
- `writer_output` column on `workspace_run_outputs` becomes the per-slot emission object (not the full pack) so the UI keeps working; the FULL pack is persisted to `content_producer_traces` for postmortem.

### 11.1 Batch threshold

When `run.items.length >= BATCH_THRESHOLD` (2), the runner:

1. Builds all `distilled_brief`s via the existing Distiller batch path (already shipped).
2. On resume (from `process-distiller-batches.js` cron poller), builds N `contentProducer` requests, submits as ONE Anthropic batch via `submitContentBatch(items)`.
3. Marks run status `producing`, writes a `content_producer_batches` row, returns.
4. New cron: `api/cron/process-content-producer-batches.js` (mirror of distiller poller) picks up ended batches, parses packs, writes workspace_run_outputs rows, renders + uploads images per emission, marks run `completed`.

### 11.2 Single-item path

When `run.items.length === 1` (or `forceInline`), run inline — distiller realtime, then contentProducer realtime, then render+upload in-process. Same as today, just one engine call in place of three.

---

## 12. Caching + batch discipline

### 12.1 5-minute window behaviour

Anthropic's ephemeral cache entries live 5 minutes. To maximise hit rate:

- **Stable system blocks** (§7.1 blocks 1-10) are marked with `cache_control: { type: 'ephemeral' }`. Blocks 11-15 are not.
- Batch submissions: we send ALL N topics in one batch call. They all share the cache (cache write on first; read on remaining N-1).
- Inline path: first topic pays full input; any subsequent inline topics within 5 minutes (e.g. rapid re-runs) hit the cache.

### 12.2 Cost ceiling estimate (per topic, full pack)

Assuming: 7 outputs, distilled_brief ~4k input tokens, stable system blocks ~6k input tokens (cached after first call), dynamic blocks ~3k input tokens, output pack ~9k output tokens:

- First call: 13k input @ full rate + 9k output.
- Subsequent calls within cache window: 3k input @ full + 6k input @ ~10% + 9k output.
- Batch API: flat 50% off.
- Budget per topic in practice: ~$0.70–$1.10 first call, ~$0.40–$0.60 cached-batch calls.

These are rough. `logging.js` stores per-call token counts; the estimate converges over first 5 runs.

---

## 13. Brand Kit research-stream configuration (UI + DB)

### 13.1 DB

```
ALTER TABLE brand_kit
  ADD COLUMN research_streams jsonb NOT NULL DEFAULT '{
    "enabled": ["exa_news","exa_contents","serp_news","serp_trends","forums","case_law"]
  }';
```

Shape:
```ts
interface ResearchStreams {
  enabled: StreamKey[];   // which streams run during per-topic research
  // Topic-discovery streams (PAA, outlier YouTube) are configured separately
  // under production_defaults.discovery
}

type StreamKey =
  | 'exa_news'
  | 'exa_contents'
  | 'serp_news'
  | 'serp_trends'
  | 'youtube'       // outlier YouTube — off by default for research; on for discovery
  | 'forums'
  | 'case_law'
  | 'competitor_ads';
```

### 13.2 UI (BrandKitModal.jsx, new section)

Under the Strategy tab, below the Audience Research panel:

```
┌─ RESEARCH STREAMS (PER-TOPIC) ───────────────────────────────────┐
│  Choose which sources Stitch will query for each topic this     │
│  brand produces content about. PAA and outlier YouTube are      │
│  reserved for topic discovery — not listed here.                │
│                                                                  │
│  [✔] Exa News           — recent reputable news articles         │
│  [✔] Exa Contents       — deep article extraction                │
│  [✔] SERP News          — Google News results                    │
│  [✔] Google Trends      — trajectory signal                      │
│  [ ] YouTube            — outlier videos for hook patterns       │
│  [✔] Forums             — voice of customer (Reddit, forums)     │
│  [✔] Case Law           — Google Scholar citations               │
│  [ ] Competitor Ads     — Meta Ad Library                        │
└──────────────────────────────────────────────────────────────────┘
```

Stored on save into `brand_kit.research_streams.enabled`.

### 13.3 Wire-through

`workspaceRunner.js:researchTopic` call reads `brandKit.research_streams.enabled` and passes as `enabled:` param (existing parameter of `researchTopic`). No new code in topicResearcher — it already honours `enabled`.

---

## 14. PAA relocation

### 14.1 Current state

`workspaceRunner.js` per-topic research:
```
enabled: ['exa_news', 'exa_contents', 'serp_news', 'serp_paa', 'serp_trends']
```
PAA is hit per-topic → wasteful + semantically wrong (PAA is a topic-surface signal).

### 14.2 Target state

- Per-topic research default excludes `serp_paa`. New default comes from `brand_kit.research_streams.enabled`.
- Topic discovery (`api/brands/generate-topics`) explicitly enables `serp_paa` when building topic suggestions.

### 14.3 Migration

Single file edit:
- `workspaceRunner.js` — drop hardcoded `serp_paa` from the fallback enabled list; read from brand_kit.
- `api/brands/generate-topics.js` — explicitly pass `enabled: ['serp_paa', 'youtube', ...]` for discovery-time research.

No schema change required for PAA — `topicResearcher.enabled` already supports this.

---

## 15. Background execution + resume

### 15.1 Requirements (user-stated)

- User closes the browser window — run continues in background.
- User returns later — Workspace page shows live progress.
- Deploy mid-run — run resumes, doesn't restart from scratch.

### 15.2 Pattern (reused from Distiller batch)

Three phases per run:

| Phase       | Runner state      | What's happening |
|-------------|-------------------|------------------|
| `researching` | server worker    | per-topic research calls in sequence |
| `distilling`  | Anthropic Batch  | Distiller batch submitted; runner returns; cron poller resumes |
| `producing`   | Anthropic Batch  | contentProducer batch submitted; runner returns; cron poller resumes |
| `rendering`   | server worker    | per-emission FAL + compose + upload |
| `completed`   | —                 | all rows ready |

### 15.3 Watchdog

Existing watchdog logic (resets items stuck `>10min` in `generating`) extends to the new phases. Cron poller tick frequency: 2 min (distilling) + 2 min (producing) + 30s (rendering worker).

### 15.4 Deploy safety

Existing constraint stands: `fly deploy` during `producing` status kills the in-flight render worker. The pre-deploy check (already in operator docs) looks for `workspace_runs.status IN ('researching','distilling','producing','rendering')` — extended to include `producing`. If yes, wait.

---

## 16. Quality gates + failure handling

### 16.1 Pack-level gate

After `packSchema.parse(toolUse.input)` succeeds, `runPackQualityGate(pack, { brandKit })` runs:

- Per-emission: sentence discipline, banned phrases, banned openers, em-dash check, brand-name leak check, `_fact_refs` presence where required.
- Pack-level: narrative_strategy presence, thesis echo across outputs (shared keyword check), no duplicate marker_word across posts of same topic (rule of thumb: variation > repetition).

### 16.2 Retry policy

Existing `runWithQualityRetry` wrapper: on critical violations, prepend a correction block to the system prompt, retry once. If retry still fails:
- Throw `Error` with `code='QUALITY_GATE_FAILED'`, `failed_package` = the offending pack.
- Runner marks run status `failed`, writes `_quality_gate_failure` metadata, user retries manually with `allowLowQuality: true` if they choose.

### 16.3 Slot-level failure

If a single emission within a pack has a critical violation but the rest pass: we don't drop the whole pack. The offending slot's row is inserted with `status='failed'` + error detail; other slots' rows proceed to render.

Exception: brand-name leak in brand-mode is always pack-level critical — retries the whole pack.

---

## 17. Rollout plan

### 17.1 Feature flag

New env var: `CONTENT_PRODUCER_V2=true|false` (default: `false`).

Runner check:
```
if (process.env.CONTENT_PRODUCER_V2 === 'true') {
  // new path — contentProducer
} else {
  // legacy path — 3 engines
}
```

Deployment:
1. Ship code with flag OFF. Legacy path continues.
2. Flip flag ON for local/dev. Run Assureful smoke test (§18).
3. Flip flag ON in Fly prod. One topic E2E verification.
4. After 48h of clean runs: remove flag + delete legacy engines.

### 17.2 Data migration

None. `workspace_run_outputs` rows populated by the new path have the same column shape. Old rows (from legacy path) remain unchanged; UI renders them identically.

---

## 18. Verification checklist (MUST PASS before claiming "done")

After the first E2E run (Assureful, 1 topic, full enabled set), every item below must be verified **by reading the actual DB row**, not by the agent's self-report.

### 18.1 Distillation

- [ ] `distilled_briefs` (or the equivalent in-memory trace) has `grounding.key_facts.length >= 2`.
- [ ] Each key_fact has a `source_url` that matches a URL present in the research_context.
- [ ] `emission_guide.headline_candidates.length >= 3`.
- [ ] `emission_guide.marker_word_candidates.length >= 2`.

### 18.2 Pack emission

- [ ] `content_producer_traces` row exists for the topic.
- [ ] Pack's `meta.grounding_source_urls[]` is non-empty.
- [ ] `narrative_strategy.thesis` mentions the topic's subject (e.g. "product liability" / "Amazon sellers" for Assureful) — not a generic brand thesis.

### 18.3 Per output type

For `post.linkedin` (Brutalist single-frame):
- [ ] Row inserted in `workspace_run_outputs` with `status='ready'`.
- [ ] `writer_output.content.headline` is 5-12 words, natural case.
- [ ] `writer_output.content.body === ""` (empty).
- [ ] `writer_output.content.marker_word` appears verbatim in `headline`.
- [ ] `writer_output._fact_refs` is non-empty if the headline uses a specific.
- [ ] `writer_output.image.prompt` is non-null, 30-60 words, mentions ink hue naturally.

For `carousel.linkedin`:
- [ ] 8 slides in `writer_output.slides`.
- [ ] slide[0].card_role === 'cover'.
- [ ] slide[last].card_role === 'cta' (or 'interior' per config).
- [ ] All slide `image.prompt` strings reference the SAME visual_world.
- [ ] Every interior slide has a `_fact_refs` entry.

For `ad.meta`:
- [ ] `writer_output.variations.length === 3`.
- [ ] Each variation has a distinct `emotional_driver`.
- [ ] Each `image_brief` is ≤40 words, no text/logo references.

For `ad.google_rsa`:
- [ ] 15 headlines, each ≤30 chars, no exclamation marks, no ALL CAPS words, all unique.
- [ ] 4 descriptions, each ≤90 chars.

### 18.4 Cost + timing

- [ ] `content_producer_traces.cost_usd` < $1.50 for the full 7-output pack.
- [ ] Total run duration (Distiller + Writer + Render) < 7 minutes for a 1-topic single-item path.
- [ ] Batch path (≥2 topics): runner returns in <60s after distiller batch submission (the cron poller takes over).

### 18.5 UI verification

- [ ] Assureful Brand Kit Strategy tab shows the Research Streams checkboxes.
- [ ] Toggling one off + saving is reflected in subsequent runs (research_context `_telemetry.streams` confirms the stream was not hit).
- [ ] Workspace page renders all 7 output rows with their images.
- [ ] Each row's preview matches its intended style language visually.

---

## 19. Open questions (for user redline)

1. **Carousel slide_count** — is 8 a good default for Assureful? Should slide_count be a per-brand default or per-topic? Proposal: per-brand default in `production_defaults.carousel.slide_count`, per-topic override on workspace_run_items.
2. **ad.google_rsa** — keep as a slot type alongside ad.meta/ad.linkedin? Or move to its own production layer? It's text-only and has a very different schema. Spec currently keeps it as a slot; happy to split if you prefer.
3. **pinterest** / **og_card** — currently listed as possible post platforms. Confirm in-scope for this rebuild or later?
4. **feature flag name** — `CONTENT_PRODUCER_V2` vs. something more semantic like `WRITER_UNIFIED`?
5. **Legacy engine removal timing** — my proposal: keep for 48h after first prod green run. Too conservative? Too loose?
6. **BrandPalette hue LUT** — who curates the 40 hue names? Proposal: I seed with a sensible default list; you can edit the JSON file directly.

---

## 20. Non-goals (explicit exclusions)

- Shorts / email / podcast formats stay on their existing engines. This spec is scoped to post / carousel / ad only (the three formats the workspaceRunner currently dispatches for).
- Audience Research enhancement via Exa/SERP (option A from earlier) is out of scope. Current spec uses option (b) — brand-level baseline + per-topic research_context layered in. Future work: separate spec.
- Existing compositorTemplates / renderComposition / renderCarouselComposition are unchanged. This spec only touches the Writer side and the runner glue.
- The Style Language → compositor pipeline is already spec-aligned (per the design-bundle handoff). Not re-touched here.

---

## 21. Review request

Please redline this document. Specific asks:

1. **§6 per-language contract tables** — are the constraints right per style language? I pulled them from the design-language files + handoff docs. If any is wrong, mark it.
2. **§4.2 output_config construction order** — is `brand_profile.design_language_id` the right primary signal, with `suggestDesignLanguageFor` as fallback?
3. **§7.1 prompt block ordering** — happy with blocks 1-10 cached, 11-15 dynamic?
4. **§13 research-streams default** — I included forums + case_law by default (Assureful-friendly) and excluded youtube + competitor_ads. Flip any?
5. **§18 verification checklist** — anything missing? I want this list to be the bar we hit, not a preview.
6. **§19 open questions** — answer each before code begins.

Once you approve, I'll write the implementation plan via the superpowers `writing-plans` skill — broken into small, testable, reviewable chunks — and then execute.

— end of spec —
