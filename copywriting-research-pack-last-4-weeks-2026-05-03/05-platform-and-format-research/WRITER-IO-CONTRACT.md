# Writer I/O Contract — Exhaustive

> Status: authoritative as of commit `8350efd` + the per-platform-call refactor in the same session.
>
> This document is the exact contract between the workspace runner and
> `fichteanWriter.generate({...})`. Every field is grep-verified against the
> current source — no invented names, no inferred shapes. Source lines are
> cited after every claim.

---

## 0. Terminology clarity — facebook, instagram, meta, threads

These are NOT interchangeable terms in this codebase:

| Token | What it is | Where it appears |
|---|---|---|
| `facebook` | The Facebook consumer platform (Feed). Post key. | `PLATFORM_SPECS.facebook` ([postsProductionEngine.js:73](../api/lib/postsProductionEngine.js#L73)) · `PostSchema.platform_variants.facebook` ([postsProductionEngine.js:134](../api/lib/postsProductionEngine.js#L134)) · `POST_PLATFORM_TO_PLACEMENT.facebook` ([workspaceRunner.js:31](../api/lib/workspaceRunner.js#L31)) |
| `instagram` | The Instagram consumer platform (Feed). Post key. | `PLATFORM_SPECS.instagram` · `PostSchema.platform_variants.instagram` |
| `threads` | The Threads consumer platform. Post key. | `PLATFORM_SPECS.threads` |
| `x` | X / Twitter. Post key. | `PLATFORM_SPECS.x` |
| `linkedin` | LinkedIn. Post key. | `PLATFORM_SPECS.linkedin` |
| `meta` | Meta Ads Manager — the unified ad buying/placement platform that targets FB + IG. **AD-ONLY term.** | `AD_PLATFORM_CONFIG.meta` ([workspaceRunner.js:51](../api/lib/workspaceRunner.js#L51)) · `ad_meta` Writer format ([fichteanWriter/index.js:49](../api/lib/fichteanWriter/index.js#L49)) · `meta_feed_4_5` / `meta_feed_1_1` placement IDs |

**`meta` is NEVER a post platform.** If you pass `post:["meta"]` in
`brand_profiles.format_platforms`, the runner will drop it silently
(`POST_PLATFORM_TO_PLACEMENT[meta]` is undefined). If you want to publish
one post to both FB and IG, configure both: `post:["facebook","instagram"]`
— the runner will emit two rows.

---

## 1. What the runner passes TO the Writer

### 1.1 Every format receives

Every `fichteanWriter.generate({...})` call has these keys at minimum:

| Key | Type | Source | Notes |
|---|---|---|---|
| `format` | `'social_post' \| 'carousel' \| 'ad_meta' \| 'ad_linkedin' \| 'ad_google_rsa' \| 'ad_brief' \| 'shorts' \| 'email_sequence' \| 'podcast'` | required | Dispatcher keys in `fichteanWriter/index.js:41-51` |
| `topic` | `{ title, hook_concept, story_context }` | `workspace_runs.items[i]` | `topic.title` = the queue item's `.title`. `hook_concept` = `.hook`. `story_context` = `.story_context`. Built in [workspaceRunner.js:116-120](../api/lib/workspaceRunner.js#L116). |
| `brandKit` | full `brand_kit` row | Supabase | All columns; notable keys: `brand_name`, `colors` (array of strings or `{hex, role}` objects), `logo_url`, `voice_style`, `taglines` (array), `blurb`, `target_market`, `brand_personality`, `voice_style_detail`, `content_style_rules`, `preferred_elements`, `prohibited_elements`, `visual_style_notes`, `mood_atmosphere`, `lighting_prefs`, `composition_style`, `ai_prompt_rules`, `production_defaults`, `font_preference` |
| `brandProfile` | full `brand_profiles` row | Supabase | Notable: `brand_domain`, `brand_expertise`, `target_viewer`, `target_viewer_pain_points` (array), `content_angles` (array), `emotional_endpoint`, `primary_niche`, `tone_override`, `voice_samples`, `audience_research` (jsonb — DeBono×Schwartz matrix when populated; currently `null` for Assureful), `design_language_id`, `output_formats`, `format_platforms` |
| `research_context` | `ResearchContext` object OR null | `topicResearcher.researchTopic()` → cached in `research_contexts` 7 days | Full shape: [docs/research_context.md](research_context.md). Threaded in at [workspaceRunner.js:316, 432, 650](../api/lib/workspaceRunner.js#L316). |
| `distilled_brief` | `DistilledBrief` object OR null | `briefDistiller.distillBrief()` | Full shape: [docs/research_distiller_writer_guide.md §4](research_distiller_writer_guide.md). Threaded in at [workspaceRunner.js:317, 432, 651](../api/lib/workspaceRunner.js#L317). |
| `emotionalDriver` | `'fear' \| 'identity' \| 'curiosity' \| 'injustice' \| 'wonder'` OR null | `distilled_brief.emission_guide.recommended_emotional_driver` → else `item.emotional_driver` → else null | [workspaceRunner.js:314](../api/lib/workspaceRunner.js#L314) |
| `username` | string | `req.user.email` OR `user_id` | Used for cost-ledger attribution |
| `contentAngle` | object OR null | currently always null | Room for a future UI toggle |

The Writer's dispatcher (`fichteanWriter/index.js`) also auto-populates these
when the brand has the data, BEFORE calling the format adapter:

- `audienceAwareness`, `deBonoLens`, `hatEvidence` — injected from `brandProfile.audience_research.hats` via `extractAudienceFraming` ([fichteanWriter/index.js:86-101](../api/lib/fichteanWriter/index.js#L86))
- `designSystem` — injected from `brandKit.production_defaults.design_system.tokens` via `getDesignSystemTokens` ([fichteanWriter/index.js:106-115](../api/lib/fichteanWriter/index.js#L106))

### 1.2 Format-specific additions

| Format | Additional keys | Notes |
|---|---|---|
| `social_post` | `platforms: [<one-of-5>]` | Runner calls Writer ONCE PER PLATFORM with `platforms:[p]` — a single-element array. This is deterministic (no dropout). Valid keys: `linkedin`, `x`, `facebook`, `threads`, `instagram`. |
| `carousel` | `platform: <string>` | Singular. Valid keys: `instagram`, `linkedin`, `facebook`, `tiktok`. [workspaceRunner.js:432](../api/lib/workspaceRunner.js#L432) |
| `ad_meta \| ad_linkedin \| ad_google_rsa` | `campaign: { name, product_description, landing_url, target_audience, objective, writing_style }`, `hookText: string` | `campaign` is synthesized from brand + topic in [workspaceRunner.js:636-649](../api/lib/workspaceRunner.js#L636). `hookText` = `distilled_brief.emission_guide.headline_candidates[0]` or `topic.title`. Writer runs through `ad_copy.js` per-platform schema. |
| `shorts`, `email_sequence`, `podcast`, `ad_brief` | Format-specific (not triggered by workspace runner today) | See per-format adapter in `fichteanWriter/formats/` |

---

## 2. What the Writer returns — OUTPUT PER FORMAT

Every shape below is the **exact Zod schema** the Writer validates against
before returning. Any field absent in the output is a contract violation.

### 2.1 `social_post` — [`PostSchema`](../api/lib/postsProductionEngine.js#L125)

```ts
{
  base_content:   string;   // ~200 words. The shared 80% — angle + story + payoff. Every platform variant adapts from this.
  base_excerpt:   string;   // <80 chars. Most shareable hook. Used as text overlay on the image.
  image_prompt:   string;   // 30-60 words. Cinematic editorial photograph. Subject + lighting + composition + colour grade. NO TEXT, NO LOGOS, NO BRAND NAMES.
  post_style:     'paradox' | 'story_pivot' | 'evidence_stack' | 'myth_killer' | 'framework' | 'quiet_confession' | 'autopsy' | 'how_to_breakdown' | 'deep_dive';
  emotional_driver: 'fear' | 'identity' | 'curiosity' | 'injustice' | 'wonder';

  platform_variants: {
    linkedin:  PlatformVariant | null;   // <3000 chars, 3-5 hashtags
    x:         PlatformVariant | null;   // <280  chars, 0-2 hashtags
    facebook:  PlatformVariant | null;   // <5000 chars, 0-3 hashtags
    threads:   PlatformVariant | null;   // <500  chars, 0-2 hashtags
    instagram: PlatformVariant | null;   // <2200 chars, 8-15 hashtags
  };
}

type PlatformVariant = {
  content:   string;       // Post body per platform rules (excludes hashtags). Platform-specific formatting rules in PLATFORM_SPECS (postsProductionEngine.js:44-115).
  hashtags:  string[];     // Without '#' prefix. Empty array if the platform discourages them.
  length:    number;       // Character count of content (excluding hashtags).
};
```

**Per-platform WRITING RULES** (from [`PLATFORM_SPECS`](../api/lib/postsProductionEngine.js#L44)):

| Platform | Image shape | Char target | Hard cap | Hashtag count | Voice |
|---|---|---|---|---|---|
| `linkedin` | 1200×627 landscape link card | 150-300 words (~1000-2000 chars) | 3000 | 3-5 | Sharp, expert, approachable — smartest person who's also the most approachable |
| `x` | 1600×900 landscape card | <278 chars, single post | 280 | 0-2 | Punchy, opinionated, contrarian. Earn the retweet |
| `facebook` | 1200×630 landscape link card | 100-250 words (~600-1500 chars) | 5000 | 0-3 | Warm, accessible. Write for the share button |
| `threads` | 1080×1080 square | 200-500 chars per post | 500 | 0-2 | Smart, casual, opinionated. Smart friend texting their take |
| `instagram` | 1080×1080 square | 200-400 words (~1200-2500 chars) | 2200 | 8-15 | Conversational, every sentence earns the next. Not brand-account |

**Runner behaviour on this schema** (after the per-platform refactor):
- Runner calls Writer with `platforms:[ONE_PLATFORM]`.
- Writer returns a PostSchema object with that one key populated under `platform_variants` and the other 4 null.
- Runner reads `platform_variants[platform].content` and `.hashtags`.
- If `content` is empty/null for the REQUESTED platform → honest failure: row status='failed' with a clear message showing which keys the Writer DID fill. No retries.
- Runner uses the FIRST call's `image_prompt` to generate one FAL hero image shared across all platforms for this topic (brand aesthetics should match).

### 2.2 `carousel` — [`CarouselPackageSchema`](../api/lib/carouselProductionEngine.js#L40)

```ts
{
  narrative_strategy: {
    thesis:   string;                                    // ONE core argument (1 sentence)
    tension:  string;                                    // The contradiction / gap / stakes (1 sentence)
    arc_type: 'revelation' | 'escalation' | 'transformation' | 'accumulation' | 'inversion';
    driver:   'fear' | 'identity' | 'curiosity' | 'injustice' | 'wonder';
  };

  visual_world: string;   // ONE physical environment for every slide. Concrete objects + lighting + atmosphere. 1-2 sentences. NOT artistic style.

  slides: Slide[];        // 5-12 slides. First is always 'hook', last is always 'conclusion'.

  caption_text: string;   // Social media caption. EXPANDS slides. Platform-appropriate length + tone.

  image_hook:   string;   // 3-8 word curiosity line for the HOOK slide overlay. Creates an info gap. Reader thinks "WHAT?" or "HOW?"
}

type Slide = {
  slide_type:   'hook' | 'story' | 'conclusion';
  headline:     string;   // Hook: 3-8 words. Story: ≤10 words. Conclusion: ≤8 words.
  body_text:    string;   // Hook: empty ''. Story: 1-2 sentences of specific evidence. Conclusion: 1 sentence reframe/CTA.
  image_prompt: string;   // 20-40 words. SAME physical environment, different camera angle. Physical only — no style, no text, no abstracts.
  tension_note: string;   // Internal — what tension drives the reader to swipe next?
};
```

**Arc types** describe the pacing/structure:
- `revelation` — slow build → accelerating reveals → perspective-shifting close
- `escalation` — start surprising → get more surprising → peak slide n-1 → quiet close
- `transformation` — before → turning point → mechanism → after → meaning
- `accumulation` — claim → proof × N → so-what
- `inversion` — common belief → cracks → turn → reality → new lens

**Runner behaviour:**
- ONE Writer call per configured carousel platform.
- Runner's `runCarouselForPlatform` ([workspaceRunner.js:396](../api/lib/workspaceRunner.js#L396)) builds a PlanSetV2 by calling `generateCompositionPlan` per slide, renders via `renderCarouselComposition`, uploads frames to Supabase storage.
- One row in `workspace_run_outputs` per platform, carrying `image_url = first frame` + `plan = full PlanSetV2` + `writer_output = full carousel package + frame_urls[]`.
- Carousel platform → placement: `linkedin → linkedin_feed_1_1`, `instagram/facebook/tiktok → meta_feed_4_5` (`CAROUSEL_PLATFORM_TO_PLACEMENT`, [workspaceRunner.js:42](../api/lib/workspaceRunner.js#L42)).

### 2.3 `ad_meta` / `ad_linkedin` — [schemas in `ad_copy.js`](../api/lib/fichteanWriter/formats/ad_copy.js#L28)

```ts
// ad_meta
{
  variations: MetaVariation[];   // EXACTLY 3, enforced by z.array(...).min(3).max(3)
}
type MetaVariation = {
  primaryText:      string;   // First 125 chars = hook (above fold). Can be longer. '\n\n' between paragraphs.
  headline:         string;   // Below image. ≤40 chars. Action-oriented.
  description:      string;   // Below headline. ≤30 chars. Supporting info.
  cta:              'Book Now' | 'Contact Us' | 'Download' | 'Get Offer' | 'Get Quote' | 'Learn More' | 'Shop Now' | 'Sign Up' | 'Watch More';
  image_brief:      string;   // 1-sentence visual. Subject + setting + mood. Matches THIS variation's angle.
  emotional_driver: 'fear' | 'identity' | 'curiosity' | 'injustice' | 'wonder';
  hook_technique:   string;   // Fichtean technique used in first 5 words.
};

// ad_linkedin
{
  variations: LinkedInVariation[];   // EXACTLY 3
}
type LinkedInVariation = {
  introText:        string;   // ≤600 chars. Hook → context → payoff → CTA line. '\n\n' between paragraphs.
  headline:         string;   // Below-image text. ≤200 chars. Punchy, benefit-focused. KICKER that reframes the introText.
  description:      string;   // Supporting text below headline. ≤300 chars. Different angle on value prop.
  cta:              'Apply Now' | 'Download' | 'Get Quote' | 'Learn More' | 'Sign Up' | 'Subscribe' | 'Register' | 'Request Demo' | 'Contact Us';
  image_brief:      string;
  emotional_driver: 'fear' | 'identity' | 'curiosity' | 'injustice' | 'wonder';
  hook_technique:   'paradox' | 'contradiction' | 'information_gap' | 'specificity_signal' | 'confession';
};
```

### 2.4 `ad_google_rsa` — [`GoogleRSASchema`](../api/lib/fichteanWriter/formats/ad_copy.js#L42)

```ts
{
  headlines:          string[15];   // EXACTLY 15. MAX 30 chars EACH. Diverse: brand, benefits, features, CTAs, numbers, questions.
  descriptions:       string[4];    // EXACTLY 4. MAX 90 chars EACH.
  image_brief:        string;        // 1-sentence visual for the display image.
  headline_strategy:  string;        // Note on which Fichtean techniques are used in which headlines.
}
```

Constraints enforced by Google:
- NO exclamation marks (Google policy)
- NO ALL CAPS words
- Each headline must be unique — no restatements
- Google combines headlines + descriptions randomly → every combination must work

**Runner behaviour for ads:**
- One Writer call per configured ad platform.
- For `ad_meta` / `ad_linkedin`: for each of the 3 variations → FAL image (from `image_brief`) → `generateCompositionPlan` → `renderComposition` → upload. One `workspace_run_outputs` row per platform with `writer_output.variation_results[]` holding each variation's composed_image_url.
- For `ad_google_rsa` (text-only, no image): one row with all 15 headlines + 4 descriptions in `copy` + `writer_output`. No FAL call.
- Ad platform → config: `AD_PLATFORM_CONFIG` at [workspaceRunner.js:51](../api/lib/workspaceRunner.js#L51).

---

## 3. Brand Kit colour contract

The BrandKit UI offers 5 role-tagged colour slots in the "Color Roles" section
([BrandKitModal.jsx Visual tab](../src/components/modals/BrandKitModal.jsx)).
Stored as `{hex, role}` objects in `brand_kit.colors`, alongside unroled hex
strings.

| UI label | Role key | Compositor consumption |
|---|---|---|
| Ink | `ink` | `normaliseBrandColors().ink` → dark text on light grounds |
| Paper | `paper` | `normaliseBrandColors().paper` → light ground colour |
| Marker | `marker` (alias for `accent`) | Highlight_band behind emphasised words, accent_ground in Brutalist |
| Duotone dark | `duotone_dark` | Dark colour mapped onto duotone photos |
| Duotone light | `duotone_light` | Light colour mapped onto duotone photos |

Extraction logic lives in [`normaliseBrandColors`](../api/lib/compositorTemplates/utils.js#L34).
Precedence:
1. Role-tagged `{hex, role}` entries (user-pinned via UI) win.
2. Unroled hex strings (palette) fall back to heuristic extraction:
   - `primary` = most saturated non-neutral
   - `shadow` / `ink` = darkest
   - `paper` = lightest
   - `accent` = second-most-saturated
   - `duotone_dark` = shadow, `duotone_light` = paper

Writer does NOT read colours directly. The compositor (renderer + planner)
consumes them after the Writer's copy is produced. The Writer only reads
`brandKit.colors` via the auto-populated `designSystem` tokens injected by
the dispatcher if `brand_kit.production_defaults.design_system.tokens` exists.

---

## 4. Runtime flow — inputs become outputs

For a single topic with format_platforms `{post:["facebook"], carousel:["linkedin"], ad:["meta"]}`:

```
topic (from workspace_runs.items[i])
  ↓
[topicResearcher.researchTopic] → research_context cached 7d
  ↓
[briefDistiller.distillBrief] → distilled_brief (Sonnet 4.6, cached prompt)
  ↓
Three parallel format paths:

┌─ runPostPlatform('facebook') ─────────────────────┐
│ fichteanWriter.generate({format:'social_post', platforms:['facebook'], ...})
│   → PostSchema
│ (first call) FAL(image_prompt) → baseImageUrl
│ generateCompositionPlan({designLanguageId, placementId:'meta_feed_4_5', content, imageUrl, ...})
│ renderComposition(...) → PNG
│ Supabase upload → image_url
│ INSERT/UPDATE workspace_run_outputs row (format='post', platform='facebook', status='ready')
└───────────────────────────────────────────────────┘

┌─ runCarouselForPlatform('linkedin') ──────────────┐
│ fichteanWriter.generate({format:'carousel', platform:'linkedin', ...})
│   → CarouselPackageSchema (9 slides typical)
│ FAL(slides[0].image_prompt) → baseImageUrl (shared across cards)
│ For each slide: generateCompositionPlan(...) → card plan
│ renderCarouselComposition({planSet, ...}) → N frames
│ Upload each → frame_urls[]
│ UPDATE row (format='carousel', platform='linkedin', status='ready')
└───────────────────────────────────────────────────┘

┌─ runAdForPlatform('meta') ────────────────────────┐
│ fichteanWriter.generate({format:'ad_meta', campaign, ...})
│   → MetaAdSchema (3 variations)
│ For each variation:
│   FAL(variation.image_brief) → imgUrl
│   generateCompositionPlan(..., placementId:'meta_feed_1_1') → plan
│   renderComposition(...) → PNG
│   Upload → composed_image_url
│ UPDATE row with variation_results[] (status='ready')
└───────────────────────────────────────────────────┘
```

---

## 5. Failure modes — where each call CAN fail and how the runner reports it

| Failure | Row status | `error` field |
|---|---|---|
| `ANTHROPIC_API_KEY` missing | failed | `Writer failed: ANTHROPIC_API_KEY required` |
| Writer throws (rate limit, quota) | failed | `Writer failed: <anthropic error>` |
| Writer returns a PostSchema but `platform_variants[<requested>].content` is empty | failed | `Writer returned no content for platform='<x>'. platform_variants it did fill: [<list>]. Writer schema + runner must agree on platform key names.` |
| FAL key missing | failed | `FAL_KEY not configured on server — needed for background image generation.` |
| FAL returns null | failed | `FAL returned no image (null result).` |
| FAL throws | failed | `FAL image generation failed: <msg>` |
| Placement unknown | failed | `No placement registered for <platform>` |
| Composition planner throws | failed | `<anthropic error>` (from generateCompositionPlan) |
| Render throws | failed | Playwright / template error |
| Supabase storage upload throws | failed | `upload: <msg>` |

All failures populate `error` on the specific row. Other platforms/formats for
the same topic continue independently.

---

## 6. What's NOT wired to the Writer YET

The Writer files (`api/lib/fichteanWriter/**`, `postsProductionEngine.js`,
`carouselProductionEngine.js`, `ad_copy.js`) DO NOT currently read
`research_context` or `distilled_brief` from the params. They're received
and ignored. Wiring them is the Writer-team work.

Suggested integration (your call):
- Dispatcher (`fichteanWriter/index.js`) builds a `_briefSection` string from `distilled_brief` via a formatter and passes it to every adapter.
- Each adapter concatenates `_briefSection` into its Anthropic user message before the brief section.

Pattern exists in [`researchContextToPrompt`](../api/lib/topicResearcher.js) for
the raw research case; writing a `distilledBriefToPrompt` helper in
`briefDistiller.js` would be the parallel for the distilled case.
