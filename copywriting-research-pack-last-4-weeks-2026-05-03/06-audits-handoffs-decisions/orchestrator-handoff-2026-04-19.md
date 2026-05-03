# Stitch → Orchestrator Handoff (2026-04-19)

**Scope.** Everything an external orchestration tool needs to drive every content-creation tool in Stitch — endpoints, request shapes, response shapes, error contracts, what flows automatically, and what changed in the last few sessions that the orchestrator does not know about yet.

**Read order.** § What's New first (so you patch the orchestrator's known-bad assumptions). Then § Cross-Cutting Concerns (auth, quality gates, auto-flow). Then per-tool reference sections — each is self-contained, jump to the tool you need.

---

## 1. What's New since the previous knowledge base

This session and the immediately prior one shipped changes that change how the orchestrator should call several tools. **Treat this list as the migration checklist.**

### 1.1. Quality gates now BLOCK + retry (was advisory)

**Tools affected:** Shorts, Carousels, Posts, Email Sequences, Podcasts.

When `runFullGate` finds critical violations (banned phrases, brand-name leaks in brand mode, kicker CTAs, etc.), the engine now:
1. Prepends a "fix these issues" correction block to the system prompt
2. Calls Claude Opus 4.7 a second time
3. If the second attempt STILL has critical violations:
   - Throws an `Error` with `code: 'QUALITY_GATE_FAILED'` carrying `summary`, `violations[]`, `attempts`, and `package` (the failed draft)
   - HTTP route catches via shared `sendQualityGateError(res, err)` helper → returns **HTTP 422** with structured payload

**Orchestrator must:**
- Treat 422 as a content-quality failure (NOT a server error) and either retry, fall back, or surface to the human
- Pass `allowLowQuality: true` in the request body to opt out of blocking (then `_quality_bypass: true` is set on the response)

**422 response shape:**
```json
{
  "error": "Quality gate failed on shorts after 2 attempts: 1 critical violation",
  "code": "QUALITY_GATE_FAILED",
  "summary": { "critical": 1, "warning": 2, "info": 0, "total": 3 },
  "violations": [{ "type": "banned_opener", "match": "Most people don't realise", "message": "...", "severity": "critical" }],
  "attempts": 2,
  "failed_package": { /* the bad draft so UI can show what was generated */ },
  "bypass_hint": "Re-submit with allowLowQuality:true to accept this draft despite the violations."
}
```

### 1.2. Discover topic dedup (Carousels + Posts)

`/api/brands/generate-topics` previously returned the same topics every call. Now:
- Reads last 150 titles from `brand_topics_seen` for the brand → injects "AVOID these" into Claude
- SHA256-hashes returned titles, drops dupes vs seen set + within-batch
- **Persists** survivors to `brand_topics_seen` (so the next call has fresh signal to avoid)
- Response now includes `_dedup: { dropped: N, seen_pool: N }`

**Orchestrator: no API changes needed** — same request shape, fresher results. The `topics[]` items now have `id` (from `brand_topics_seen` row) when persistence succeeded.

### 1.3. Bookmarklet references → Claude vision (Carousels, Posts, Thumbnails)

Captured screenshots from the bookmarklet (stored in `brand_design_references`) are now sent as Claude vision content blocks to the AI Layout Composer ([api/lib/aiLayoutComposer.js](api/lib/aiLayoutComposer.js)) — not just text labels. Up to 3 references are attached per generation.

**Orchestrator: no API changes** — `getBrandKit()` already populates `brandKit.references[]`; everything downstream automatically uses them.

### 1.4. Posts engine has all 9 Fichtean structures (was 6)

`postsProductionEngine.js` `post_style` enum now accepts: `paradox`, `story_pivot`, `evidence_stack`, `myth_killer`, `framework`, `quiet_confession`, `autopsy`, `how_to_breakdown`, `deep_dive`. The 3 new ones come from b1bf0ae's `postStructures.js` overhaul.

**Orchestrator:** if you let the user override `postStyleHint`, expand the allowed values to all 9.

### 1.5. Posts UI: Image Layout is a visual grid (not a dropdown)

[src/components/posts/PostLayoutPreview.jsx](src/components/posts/PostLayoutPreview.jsx) renders 11 CSS mini-mocks. **No API impact** — the layout key on the wire is unchanged. Just relevant if you forward the orchestrator's UI to use the same picker.

### 1.6. Carousel modal: variety explainer

Inline copy explains how layouts vary across slides (`SLIDE_TYPE_ARCHETYPES` rotation). **No API impact.**

### 1.7. `platform_variants` defensive parse on Posts list

A legacy row had `platform_variants` stored as a JSON-stringified blob → frontend rendered "wall of numbers". Fixed in [src/pages/PostsPage.jsx](src/pages/PostsPage.jsx). **No API impact** but if the orchestrator stores posts via direct DB writes, ensure `platform_variants` is sent as a JS object (not a stringified string).

### 1.8. Email engine quality-gate text fix

Was reading `e.plain_text` (field doesn't exist; schema is `body_text`) and pushing whole subject objects into the gate. Now sees actual body + subject `.text` strings. **No API impact, just better gate accuracy.**

---

## 2. Cross-Cutting Concerns

Read these before any per-tool section. They apply to every endpoint.

### 2.1. Authentication

All `/api/*` endpoints (except OAuth callbacks, webhooks, and the bookmarklet ingest) require:
```
Authorization: Bearer <Supabase JWT>
```

The orchestrator should hold a service-role key OR generate session tokens via Supabase auth. The middleware sets `req.user.id` and `req.user.email` from the JWT.

### 2.2. Brand kit + brand profile auto-resolution

When a request includes `brand_kit_id`:
- The handler loads the kit via `getBrandKit(supabase, userId, brandKitId)` ([api/lib/getBrandKit.js](api/lib/getBrandKit.js))
- That ALSO joins the linked `brand_profiles` row + most-recent 20 `brand_design_references`
- Engines automatically receive: brand context section, brand writing principles, design system tokens, audience-research framing, captured references

**You should never have to fetch profile/references separately and pass them in.** Just pass `brand_kit_id` (and let the brand kit point at the profile via `brand_profile_id`).

### 2.3. Audience research auto-flow

Once a brand has `audience_research` populated on its `brand_profiles` row (via `POST /api/brands/research`), every Fichtean Writer call (shorts, carousel, posts, email, podcast) automatically:
- Auto-selects a DeBono hat from the content angle's `emotional_driver` (fear→black, identity→red, curiosity→green, injustice→black, wonder→yellow)
- Falls back to a hat with better coverage if auto-selected hat has `coverage: 'insufficient'`
- Injects verbatim hat evidence (real audience quotes, scars, stats) into the system prompt

**Manual overrides:** pass `audienceAwareness` (one of `unaware | problem_aware | solution_aware | product_aware | most_aware`) and/or `deBonoLens` (one of `white | red | black | yellow | green | blue`). Manual overrides take precedence over auto-selection.

### 2.4. Hat × awareness pairing validation

The Fichtean Writer adapters refuse low-signal pairings (e.g. `unaware` + `blue` hat). Returns:
```json
{ "error": "...", "code": "LOW_SIGNAL_PAIRING", "alternatives": [...] }
```
Pass `allowLowSignal: true` to override.

### 2.5. Content angle rotation

`brand_profiles.content_angles[]` is an array of objects with `weight`. `selectNextAngle()` rotates them weight-proportionally based on what's been used recently (queries `brand_topics`, `social_posts`, `email_sequences` etc. for recency).

**Orchestrator:** pass `content_angle_id` to override; omit to auto-rotate. The rotation is per-tool (Posts uses `social_posts` history, Email uses `email_sequences` history, etc.).

### 2.6. Format dispatcher

The single entry point is the Fichtean Writer dispatcher:
```js
import * as fichteanWriter from 'api/lib/fichteanWriter';
fichteanWriter.generate({ format: 'shorts'|'carousel'|'social_post'|'email_sequence'|'podcast'|'ad_linkedin'|'ad_google_rsa'|'ad_meta', ...params })
```

Most route handlers go through this. **The orchestrator should NEVER call the underlying engine modules directly** — go through HTTP routes which go through the dispatcher which routes to the right adapter (which validates pairings, runs quality gates, etc.).

### 2.7. Reference screenshots as vision

If `brand_kit.references[]` contains rows with `screenshot_url`, the AI Layout Composer (called by Carousels, Posts, Thumbnails) attaches up to 3 screenshots as Claude vision blocks. The Cohesive Prompt Builder (used by Imagineer + Storyboards) does the same with GPT-4 mini vision. **No request flag needed — automatic.**

### 2.8. Cost logging

Every Claude/OpenAI/FAL call logs to `cost_ledger` via `costLogger.js`. The orchestrator can query `/api/costs/summary` for spend breakdown.

---

## 3. Per-Tool Reference

Each section: endpoint(s), required + optional inputs, response shape, key behavior, gotchas, example call.

---

### 3.1. Brand Kit

**Purpose.** The visual identity + production defaults for one brand. Linked to a `brand_profile` (1:1) which holds the content strategy.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/brand/kit` | List user's brand kits |
| GET | `/api/brand/kit/:id` | Single kit (with profile + references joined) |
| POST | `/api/brand/kit` | Create / update |
| POST | `/api/brand/extract-url` | Auto-fill from a URL (Firecrawl + GPT-4.1-mini) |
| POST | `/api/brand/extract-pdf` | Auto-fill from an uploaded PDF (GPT-4.1-mini vision) |
| POST | `/api/brand/design-system` | Generate design tokens from URL/PDF |
| GET | `/api/brand/references` | List captured design references |
| POST | `/api/brand/references/ingest` | **No auth** — bookmarklet captures (uses `capture_token`) |
| POST | `/api/brand/capture-token` | Issue / rotate bookmarklet capture token |

#### Inputs (POST /api/brand/kit)

```json
{
  "id": "uuid?",            // omit to create, include to update
  "brand_name": "string",
  "tagline": "string?",
  "industry": "string?",
  "audience": "string?",
  "logo_url": "string?",
  "colors": [{ "hex": "#RRGGBB", "name": "string" }],
  "fonts": [{ "family": "string", "role": "headline|body|accent" }],
  "production_defaults": {
    "enabled_formats": ["shorts","carousel","posts","email","podcast","linkedin"],
    "cadence": { "topic_mix": { "trending": 0.4, "fresh": 0.2, "evergreen": 0.4 } },
    "shorts": { "visual_mode": "video|kinetic|comic", "duration_preset": 60, "niche": "string?" },
    "carousel": { "platform": "instagram|linkedin|tiktok|facebook", "slide_count": 7, "carousel_style": "string?" },
    "posts": { "platforms": ["linkedin","x","facebook","threads","instagram"], "image_layout": "hero_quote|...|brutalist", "post_style": "paradox|...|deep_dive?" },
    "design_system": { "tokens": { /* … */ }, "html": "string?" }
  },
  "brand_profile_id": "uuid?"
}
```

#### Why
Single source of truth for visual identity AND production defaults. The Studio orchestrator pulls `production_defaults.cadence.topic_mix` to decide how to allocate generated topics.

---

### 3.2. Brand Profile + Audience Research

**Purpose.** Content strategy (what the brand says + to whom + how often). Distinct from brand kit (visual identity).

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/brands/profiles` | List |
| POST | `/api/brands/profiles` | Create / update |
| GET | `/api/brands/profiles/:id` | Single |
| POST | `/api/brands/research` | Run audience research |
| GET | `/api/brands/research?brand_profile_id=X` | Fetch existing research |
| POST | `/api/brands/generate-topics` | Generate topic suggestions (used by Discover) |

#### Brand profile shape

```json
{
  "id": "uuid",
  "brand_kit_id": "uuid",
  "brand_name": "string",
  "brand_domain": "string",          // e.g. 'product liability insurance for Amazon sellers'
  "brand_expertise": "string",       // comma-separated areas of expertise
  "target_viewer": "string",         // freeform description
  "target_viewer_pain_points": ["string"],
  "emotional_endpoint": "string",    // what the viewer should FEEL after consuming
  "primary_niche": "string",         // niche key — see api/lib/nicheBlueprints.js
  "secondary_niches": ["string"],
  "tone_override": "string?",
  "voice_samples": ["string"],
  "hard_rules": ["string"],
  "content_angles": [{
    "id": "string",
    "name": "string",                // e.g. 'The Hidden Risk'
    "emotional_driver": "fear|identity|curiosity|injustice|wonder",
    "lens": "string",
    "description": "string",
    "endpoint": "string?",           // per-angle endpoint, overrides brand's
    "preferred_niche": "string?",    // overrides brand's primary_niche
    "hook_patterns": ["string"],
    "weight": 1-100                  // for selectNextAngle rotation
  }],
  "audience_research": { /* DeBono × Schwartz output, see § 3.3 */ }
}
```

#### POST /api/brands/research

```json
{
  "brand_profile_id": "uuid",     // OR pass standalone `brief`
  "depth": "surface|medium|deep", // default: medium
  "force": false                  // bypass 24h cache
}
```

Runs deep research (per-hat Exa search → full content fetch → Claude Opus 4.7 with typed Zod schemas per hat → cross-hat synthesis). Stores result on `brand_profiles.audience_research`. **Run this once per brand**; every downstream content tool then uses it automatically.

#### POST /api/brands/generate-topics

```json
{
  "brand_profile_id": "uuid",
  "count": 8,                  // default 10
  "include_news": true,        // adds Exa news + outlier YouTube search
  "content_angle_id": "string?", // omit for weight-rotation
  "hat_key": "white|red|black|yellow|green|blue?", // override
  "awareness_key": "unaware|problem_aware|solution_aware|product_aware|most_aware?"
}
```

Response:
```json
{
  "topics": [{
    "id": "uuid",                   // brand_topics_seen row id (when persisted)
    "title": "string",
    "hook_concept": "string",
    "payoff": "string",
    "emotional_endpoint": "string",
    "story_context": "string",
    "is_evergreen": true,
    "grounded_in": "string?",       // verbatim quote/scar/stat from research
    "outlier_inspiration": "string?",
    "content_angle_id": "string",
    "emotional_driver": "fear|...",
    "preferred_niche": "string"
  }],
  "angle": { "id": "...", "name": "...", "emotional_driver": "..." },
  "framing": { "hat": "...", "awareness": "...", "evidence_count": N, "insight_count": N },
  "_dedup": { "dropped": N, "seen_pool": N }   // NEW
}
```

**Why dedup matters:** without `brand_topics_seen` exclusion, repeated calls returned identical topics. Now you'll always get fresh material until you exhaust the brand's topic surface.

---

### 3.3. Audience Research output shape

Stored at `brand_profiles.audience_research`. Read-only for the orchestrator (don't try to write directly — use `POST /api/brands/research`).

```json
{
  "version": 2,
  "brief": { /* the input brief */ },
  "depth": "medium",
  "hats": {
    "white": {
      "coverage": "strong|adequate|insufficient",
      "findings": [{ "claim": "...", "data_point": "...", "source": "https://...", "date": "...", "confidence": "high|medium|low" }]
    },
    "red": {
      "coverage": "strong|adequate|insufficient",
      "findings": [{ "verbatim_quote": "...", "emotion_tags": ["fear","frustration"], "context": "...", "source": "..." }]
    },
    "black": {
      "coverage": "strong|adequate|insufficient",
      "findings": [{ "evidence": "...", "magnitude": "...", "objection_tags": ["complexity","cost"], "source": "..." }]
    },
    "yellow": { "coverage": "...", "findings": [{ "evidence": "...", "date": "...", "source": "..." }] },
    "green": { "coverage": "...", "findings": [{ "observation": "...", "insight": "...", "implication": "...", "source": "..." }] },
    "blue": { "coverage": "...", "findings": [{ "evidence": "...", "decision_stage": "...", "source": "..." }] }
  },
  "cross_hat": {
    "contradictions": [...],
    "amplifiers": [...],
    "content_opportunities": [...]
  }
}
```

---

### 3.4. Shorts Builder

**Purpose.** Multi-step video creation — 9:16 (under 3 min) or 16:9 (over 3 min).

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/shorts/preview-script` | Generate production package (script + visuals + SFX + music) |
| POST | `/api/workbench` (action: `voiceover`) | TTS — Gemini / Maya / MiniMax / ElevenLabs |
| POST | `/api/workbench` (action: `generate-clip`) | I2V or R2V per scene |
| POST | `/api/workbench` (action: `assemble`) | Final FFmpeg compose |
| POST | `/api/workbench` (action: `kinetic-animate`) | Kinetic-mode FFmpeg zoompan |
| POST | `/api/workbench` (action: `comic-composite` + `comic-animate`) | Comic-mode |
| POST | `/api/workbench/save-draft` | Persist progress |
| POST | `/api/shorts/repair-scene` | First-Last-Frame regen via Veo 3.1 |
| POST | `/api/shorts/reassemble` | Rebuild final without re-generating clips |

#### POST /api/shorts/preview-script

```json
{
  "niche": "string (required)",        // e.g. 'business_entrepreneur'
  "topic": "string?",                  // omit if brand mode + auto-rotation
  "brand_username": "string (required)",
  "story_context": "string?",
  "creative_mode": false,
  "engine": "production|legacy",       // default: production
  "advanced": false,                   // multi-pass pipeline (deep research → arc → critique → polish)
  "brand_profile_id": "uuid?",         // engages brand mode + audience framing
  "content_angle_id": "string?",
  "visual_mode": "video|kinetic|comic", // default: video
  "target_duration_seconds": 60,        // 30-300
  "voice_profile_id": "string?",
  "allowLowQuality": false,            // bypass quality gate retry
  "audienceAwareness": "unaware|...?", // override
  "deBonoLens": "white|...?"           // override
}
```

Response: `{ script, niche, production_package: { … }, reviewer: { … } }`. The production package contains 6-7 beats (or 9-12 in long mode), each with `voiceover`, `visual_prompts[]`, `sfx_cues[]`, `text_overlays[]`, `transition_out`. Plus global `music_direction`, `title`, `hashtags`, `loop_note`, `character_references`, `total_word_count`.

**Errors:** 422 `QUALITY_GATE_FAILED` (see § 1.1), 422 `LOW_SIGNAL_PAIRING` (see § 2.4).

#### Why
The production engine ([api/lib/productionEngine.js](api/lib/productionEngine.js)) uses Claude Opus 4.7 + tool_use + Zod-validated structured output. Niche blueprints inject hook formulas, visual guidance per beat, music/SFX palette, pacing, failure modes. Truth discipline directive prevents fact fabrication. Brand mode + audience framing inject when `brand_profile_id` is set.

---

### 3.5. Series

**Purpose.** Multi-episode arcs with recurring characters + visual motifs.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/series/plan` | Plan 4-act arc + characters + motifs (one call per series) |
| POST | `/api/series/generate-episode` | One episode (wraps productionEngine with arc context) |

#### POST /api/series/plan

```json
{
  "title": "string",
  "premise": "string",
  "episode_count": 4-12,
  "brand_profile_id": "uuid?",
  "primary_niche": "string",
  "voice_samples": ["string?"]
}
```

#### POST /api/series/generate-episode

```json
{
  "series_id": "uuid",
  "episode_number": 1,
  "previous_episodes": ["episode_id?"], // for context continuity
  "visual_mode": "video|kinetic|comic",
  "target_duration_seconds": 60
}
```

---

### 3.6. Carousels

**Purpose.** Multi-slide branded posts. 7-10 slides typically.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/carousel` | Create row (multi-platform supported: one row per platform) |
| POST | `/api/carousel/:id/generate-content` | Auto-trigger; generates slide copy via Fichtean dispatcher |
| POST | `/api/carousel/:id/generate-images` | Per-slide AI background + Satori text composition |
| POST | `/api/carousel/:id/regenerate-slide/:n` | One slide |
| POST | `/api/carousel/:id/generate-videos` | I2V per slide (video carousel mode) |
| POST | `/api/carousel/:id/assemble-video` | Final video |
| POST | `/api/carousel/:id/create-slideshow` | Static-image slideshow (no I2V) with optional voiceover |
| POST | `/api/carousel/:id/publish` | Multi-platform dispatcher |

#### POST /api/carousel

```json
{
  "platforms": ["linkedin","instagram","tiktok","facebook"],
  "carousel_style": "bold_editorial|minimal_center|dark_cinematic|magazine|notes_app|side_strip|split_duo|...",
  "carousel_type": "static|video",
  "aspect_ratio": "4:5|1:1|9:16",
  "slide_count": 7,
  "brand_kit_id": "uuid?",
  "visual_style": "string?",              // from StyleGrid (123 styles)
  "topic": { "title": "string", "hook_concept": "string?", "payoff": "string?" },
  "source_url": "string?",                // alternative to topic — Firecrawl scrapes
  "bullet_points": "string?"              // alternative to topic — user-provided
}
```

After creation, `/generate-content` runs automatically (Fichtean Writer dispatcher → carousel adapter → `generateCarouselContent`). Then `/generate-images` runs (per slide: Nano Banana 2 background → Satori or AI Layout Composer text overlay).

**Errors:** 422 `QUALITY_GATE_FAILED` on `/generate-content`. Slide image gen uses fallback chains (AI Layout fails → legacy template), so doesn't hard-fail.

---

### 3.7. Posts

**Purpose.** Multi-platform single-image posts. ONE Claude call → 5 platform variants (LinkedIn / X / Facebook / Threads / Instagram).

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/posts/generate` | Create + Fichtean dispatcher + per-platform Satori images |
| POST | `/api/posts/:id/regenerate` | Re-run engine, optional bg regen, optional layout/style switch |
| POST | `/api/posts/:id/recompose` | Re-render images only (free — uses existing base_image_url) |
| POST | `/api/posts/:id/publish` | Multi-platform dispatch |
| GET | `/api/posts` | List |
| GET | `/api/posts/:id` | Single |
| PATCH | `/api/posts/:id` | Edit per-platform variant content |

#### POST /api/posts/generate

```json
{
  "topic_id": "uuid?",                  // OR pass `topic`
  "topic": { "title": "string", "hook_concept": "string?", "payoff": "string?", "story_context": "string?", "source_url": "string?" },
  "brand_kit_id": "uuid?",
  "platforms": ["linkedin","x","facebook","threads","instagram"],   // default: linkedin
  "content_angle_id": "string?",
  "allowLowQuality": false              // bypass quality-gate retry
}
```

Response:
```json
{
  "success": true,
  "post": { "id": "uuid", "base_content": "...", "base_excerpt": "...", "post_style": "paradox|...|deep_dive", "platform_variants": { "linkedin": { "content": "...", "hashtags": [...], "length": N }, "x": null, ... }, "platform_images": { "linkedin": "https://..." }, "base_image_url": "...", "image_layout": "hero_quote|..." },
  "_quality_gates": { "linkedin": { "gates": {...}, "brand_violations": [...] }, ... },
  "_audience_framing_used": true,
  "_brand_mode": true
}
```

**Image layouts (11):** `hero_quote | editorial | bold_statement | quote_card | data_card | headline_strip | hero_number | magazine_cover | pinterest_pin | og_link_card | brutalist`. Configured via `brand_kit.production_defaults.posts.image_layout`.

**Post styles (9):** `paradox | story_pivot | evidence_stack | myth_killer | framework | quiet_confession | autopsy | how_to_breakdown | deep_dive`. Configured via `brand_kit.production_defaults.posts.post_style` or omitted for Claude to pick.

**Errors:** 422 `QUALITY_GATE_FAILED`, 422 `LOW_SIGNAL_PAIRING`.

---

### 3.8. Email Sequences

**Purpose.** Multi-email arcs with A/B subject variants + structured body blocks + plain text version.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/emails/sequences` | Create sequence config |
| POST | `/api/emails/sequences/:id/generate` | Run engine; insert all email items |
| POST | `/api/emails/sequences/:id/render/:item_id` | Render HTML from body_blocks (legacy) |
| GET | `/api/emails/sequences` | List |
| GET | `/api/emails/sequences/:id` | Single (with items) |

#### POST /api/emails/sequences/:id/generate

(takes only the sequence id in URL; reads config from row)

Sequence row:
```json
{
  "sequence_type": "welcome|nurture|re_engagement|post_purchase|abandoned_cart|event|launch|cold_outreach",
  "email_count": 5,                  // within type's adjustable range
  "span_days": 14,                   // optional override
  "brand_kit_id": "uuid?",
  "brand_profile_id": "uuid?",
  "content_angle_id": "string?",
  "trigger_config": { /* per-type trigger context */ }
}
```

Engine returns full sequence with arc summary, per-email subject_variants (2-3 each), preview_text, body_blocks (paragraph|callout|divider|list), body_text (plain), emotional_driver per email, send_delay_hours.

**Errors:** 422 `QUALITY_GATE_FAILED`.

---

### 3.9. Podcasts

**Purpose.** Episode briefs — 7/10/11 questions clustered + per-question interviewee directives + scripted hot-take for cold open.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/podcasts/series` | Create series |
| POST | `/api/podcasts/episodes` | Create episode |
| POST | `/api/podcasts/episodes/:id/generate-brief` | Run engine + generate thumbnail |
| GET | `/api/podcasts/series` | List |

#### POST /api/podcasts/episodes/:id/generate-brief

```json
{
  "topic": "string?",                // overrides series.seed_topic
  "paa_questions": ["string?"],      // optional question pool
  "brand_context": { /* light brand context if no profile linked */ },
  "content_angle_id": "string?"
}
```

Returns: `{ title, description, host_questions[], interviewee_directives[], hot_take: { line, setup_guidance, question_index }, clusters[], thumbnail_prompt, music_direction, thumbnail_url }`.

**Errors:** 422 `QUALITY_GATE_FAILED`.

---

### 3.10. Autopsy (Teardown)

**Purpose.** Analyze a competitor video and rewrite a better version.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/teardown/analyze` | Gemini 2.5 Pro 6-dim scorecard from a video URL |
| POST | `/api/teardown/generate-rewrite` | Production package for a fix-the-failures script |
| POST | `/api/teardown/generate-how-to` | "How to NOT do this" educational version |

#### POST /api/teardown/analyze

```json
{
  "video_url": "string",
  "brand_profile_id": "uuid?"
}
```

Returns scorecard with `fatal_mistake`, `hook_score`, `narrative_score`, `pacing_score`, `payoff_score`, `craft_score`, `audience_fit_score`, plus reviewer commentary.

#### POST /api/teardown/generate-rewrite

```json
{
  "analysis_id": "uuid",
  "brand_profile_id": "uuid?",
  "visual_mode": "video|kinetic|comic"
}
```

Returns full production package (same shape as Shorts). Reviewer Pass runs after.

---

### 3.11. Thumbnails

**Purpose.** Generate 4 thumbnail variants for a video/short.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/thumbnail/generate` | 4 variants via Nano Banana 2 |
| POST | `/api/thumbnails/recompose` | Re-render text overlay on existing background |

#### POST /api/thumbnail/generate

```json
{
  "title": "string",
  "subtitle": "string?",
  "visual_style": "string?",            // from StyleGrid
  "brand_kit_id": "uuid?",
  "character_references": [{ "role": "...", "description": "..." }],  // for consistency
  "variant_count": 4
}
```

Returns `{ variants: [{ image_url, prompt }] }`.

---

### 3.12. Imagineer (T2I + I2I)

**Purpose.** General-purpose image generation suite — Text-to-Image (4-step wizard) and Image-to-Image (edit / blend / restyle).

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/imagineer/generate` | T2I via Nano Banana 2 / Seedream / Flux 2 |
| POST | `/api/imagineer/edit` | I2I (multi-image composition supported) |
| POST | `/api/imagineer/result` | Poll async generation |
| POST | `/api/imagineer/describe-character` | GPT-4.1-mini vision: describe a character image |

#### POST /api/imagineer/generate

```json
{
  "subject": "string",
  "artistic_style": ["string"],         // multi-style → bulk create one image per style
  "model": "nano-banana-2|fal-flux|seedream",
  "lora_configs": [{ "loraUrl": "...", "triggerWord": "...", "scale": 0.8 }],
  "brand_kit_id": "uuid?",              // tokens + references flow through
  "aspect_ratio": "1:1|16:9|9:16|3:4|4:3|2:3|3:2",
  "negative_prompt": "string?",
  "mood": "string?", "lighting": "string?", "camera_angle": "string?"
}
```

Multi-style mode: `artistic_style: ["cinematic","brutalist","watercolor"]` → 3 images, one per style.

#### POST /api/imagineer/edit

```json
{
  "image_url": "string",                // single — backward compat
  "image_urls": ["string"],             // multi — composition (Nano Banana 2 / Seedream / Wavespeed Nano Ultra / Qwen Image Edit)
  "i2i_style": ["string"],
  "model": "nano-banana-2-edit|seedream-edit|wavespeed-nano-ultra|qwen-image-edit",
  "edit_prompt": "string",
  "brand_kit_id": "uuid?"
}
```

---

### 3.13. Turnaround Sheets

**Purpose.** Character turnaround sheets — multi-pose grids for animation/avatar consistency.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/imagineer/turnaround` | Generate sheet |

#### POST /api/imagineer/turnaround

```json
{
  "character_descriptions": ["string"],
  "styles": ["string"],
  "pose_set": "3d-angles|3d-action|r2v-reference|standard-24|expressions|action-heavy|fashion|creature",
  "model": "nano-banana-2|seedream|fal-flux|...",
  "background_mode": "white|gray|scene",
  "scene_environment": "string?",         // when background_mode='scene'
  "props": ["string"],
  "negative_prompt": "string?"
}
```

Pose sets define grid dimensions automatically. Edit-model results auto-upscaled 2× via Topaz.

---

### 3.14. JumpStart Studio

**Purpose.** Standalone video generation — used by the Video Ad Creator + Storyboards.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/jumpstart/generate` | T2V / I2V / R2V (FormData with image blob if I2V) |
| POST | `/api/jumpstart/result` | Poll |
| POST | `/api/jumpstart/save-video` | Download to Supabase storage |
| POST | `/api/jumpstart/edit` | Video edit (model-dependent) |
| POST | `/api/jumpstart/extend` | Extend video (Seedance / Veo 3.1 Fast / Grok) |
| POST | `/api/jumpstart/erase` | Erase region |

#### POST /api/jumpstart/generate (FormData)

```
prompt: string
model: 'veo-3.1' | 'veo-3.1-lite' | 'kling-2.0-master' | 'kling-v3-pro' | 'kling-o3-pro' | 'pixverse-c1' | 'pixverse-v6' | 'wan-2.5' | 'fal_seedance2' | 'grok-video' | ...
image: File?                          // I2V mode
image_references: JSON?               // R2V mode (Kling O3 / Veo 3.1 / Seedance 2.0)
duration_seconds: number              // model-specific format
aspect_ratio: '16:9' | '9:16' | '1:1'
generate_audio: boolean               // only Kling v3, Kling O3, Veo 3.1, Veo 3.1 Lite, Grok R2V
```

**Critical caveat (must respect):**
- **Veo 3.1** + **Veo 3.1 Lite** accept duration ONLY as `'4s'`, `'6s'`, `'8s'` (any other value → 422)
- **Veo 3.1 Lite** AND **Grok R2V** default `generate_audio: true` if omitted — pass `false` explicitly for Shorts
- **PixVerse V6** uses `generate_audio_switch` (NOT `generate_audio`)
- **PixVerse v4.5** has NO audio support
- **Veo 3.1 R2V** fails on white-background turnaround references — use scene-environment refs

The model registry handles format conversion — pass `duration_seconds` as a number, the registry maps it.

---

### 3.15. 3D Viewer

**Purpose.** Image → 3D model (GLB).

#### POST /api/viewer3d/generate

```json
{
  "front_image_url": "string (required)",
  "additional_views": ["string"]   // up to 7 optional: back, left, right, top, bottom, etc.
}
```

Hunyuan 3D Pro. ~$0.375/gen. Stored in Supabase `media/3d/{userId}/`.

---

### 3.16. Storyboards

**Purpose.** Pre-production video planning + share-with-client review.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET/POST/PUT/DELETE | `/api/storyboard/projects*` | CRUD via path-based routing |
| POST | `/api/storyboard/generate` | 2-stage script (narrative → visual director) creates frames |
| POST | `/api/storyboard/generate-preview/:frameId` | Per-frame image gen |
| POST | `/api/storyboard/share/:id` | Issue review token |
| GET | `/api/storyboard/review/:token` | Public review (no auth) |

#### Storyboard creation (settings-first)

1. `POST /api/storyboard/projects` with `name` only (no frames yet)
2. PUT settings: `duration_seconds`, `style`, `mood`, `model`, `brand_kit_id`, `character_references`
3. `POST /api/storyboard/generate` — AI decides scene count via `calculateSceneCount()`, creates frames with variable durations
4. Per-frame `/generate-preview/:frameId` for images
5. Inline edit / lock / split / delete scenes
6. `POST /api/storyboard/share/:id` → public review URL

---

### 3.17. LoRA Training

**Purpose.** Train custom image models on brand assets / characters / products.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/lora/train` | Self-hosted (RunPod) for Qwen/Flux 2; FAL for legacy models |
| POST | `/api/lora/result` | Poll |
| POST | `/api/lora/caption` | GPT-4o-mini auto-caption images |
| GET | `/api/lora/models` | List training models with stepRange + qualityNotes + optimalStrength |
| GET | `/api/lora/library` | Pre-built HuggingFace LoRAs |
| POST | `/api/lora/webhook` | RunPod completion webhook (no auth) |

#### POST /api/lora/train

```json
{
  "training_model": "qwen-2512|flux-2-klein-9b|flux-2-dev|flux-lora-fast|flux-portrait|wan|hunyuan",
  "type": "character|product|subject|style",
  "trigger_word": "string",
  "training_images": ["url"],      // up to 30
  "auto_caption": true,
  "network_dim": 4-64,             // character bumps to 32 auto
  "network_type": "lora|lokr",
  "optimizer": "adamw8bit|prodigy|came|adam",
  "use_ema": false,
  "caption_dropout": 0.1
}
```

Self-hosted models (Qwen 2512, Flux 2 Klein 9B, Flux 2 Dev) dispatch to RunPod Serverless. All others use FAL. `training_model` field is what `result.js` reads to know which polling path to use.

**Architecture-locked:** a Qwen LoRA only works with Qwen inference. See [api/lib/loraModelCompat.js](api/lib/loraModelCompat.js).

---

### 3.18. Bookmarklet (References)

**Purpose.** Capture web design elements as visual references that flow into Carousel/Post/Thumbnail/Imagineer generation as Claude/GPT vision.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/brand/capture-token` | Issue / rotate token (auth required) |
| POST | `/api/brand/references/ingest` | **NO AUTH** — bookmarklet ingest (token in body) |
| GET | `/api/brand/references` | List references |
| PATCH | `/api/brand/references/:id` | Update tag / attach to brand kit |
| DELETE | `/api/brand/references/:id` | Delete |

#### POST /api/brand/references/ingest (no auth)

```json
{
  "capture_token": "string (required)",
  "html": "string (max 64KB)",
  "screenshot_data_url": "data:image/png;base64,...",
  "source_url": "string",
  "brand_kit_id": "uuid?",
  "tag": "string?"
}
```

**Auto-flow.** Once captured: `getBrandKit()` joins last 20 references onto `brandKit.references[]`. AI Layout Composer (Carousels, Posts, Thumbnails) attaches up to 3 screenshot URLs as Claude vision content blocks. Cohesive Prompt Builder (Imagineer, Storyboards) attaches up to 3 as GPT-4 mini vision. **No request flag needed — automatic.**

---

### 3.19. Studio (orchestration tool inside Stitch)

**Note.** Stitch has its own internal orchestration tool ("Studio"). The external orchestrator the user is updating may either coexist with Studio (different use cases) OR replace it. Read the schema below to decide.

#### Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/studio/configurations` | Create launch config |
| POST | `/api/studio/configurations/:id/launch` | Launch — orchestrator worker takes over |
| POST | `/api/studio/configurations/:id/pause` | Pause |
| POST | `/api/studio/configurations/:id/resume` | Resume (shifts `scheduled_at` by paused duration) |
| POST | `/api/studio/configurations/:id/cancel` | Cancel |
| GET | `/api/studio/plans/:planId` | Get plan with items |
| PATCH | `/api/studio/plan-items/:id` | Edit / status transition |
| DELETE | `/api/studio/plan-items/:id` | Soft cancel |
| POST | `/api/studio/configurations/:id/approve-week` | Approve all items in a week |
| POST | `/api/studio/configurations/:id/approve-week-publish` | Approve + immediately publish overdue |
| GET | `/api/studio/notifications` | Header badge data |

#### Workers (internal — orchestrator should be aware)

- **`studioOrchestrationWorker`** — 2-min tick. Scans `launched` configs with a **2-week ISO buffer** (current ISO week + next ISO week). Items in week N+2 stay `planned` until week N+1 starts. Test mode (`studio_configurations.test_mode_schedule = true`) bypasses the filter so all `planned` items are eligible. Generates items `planned → generating → pending_review`.
- **`studioPublishWorker`** — 30-sec tick. Scans `scheduled` items with `scheduled_at <= now()`. Dispatches per-platform publishers. Up to 3 attempts before marking `failed` + emailing.
- **Watchdog** — top of each orchestration tick: rescues items stuck in `generating` for >10 min by resetting them to `planned` (handles deploy-time orphans).

**Item state machine:** `planned → generating → pending_review → scheduled → publishing → published` (plus `failed`/`cancelled`).

**Per-item Production overrides.** `content_plan_items.production_overrides` (JSONB, nullable, sparse) lets a single item override `brand_kit.production_defaults` for any field (mood, voice, style preset, etc.). Merge happens in the orchestrator at generation time via `deepMerge(brand_defaults, item.production_overrides)` — null/empty = inherit everything from brand. Shape mirrors `production_defaults`: `{ shorts: {...}, carousel: {...}, posts: {...} }`. Edit via `PATCH /api/studio/plan-items/:id` with body `{ production_overrides: {...} }` — endpoint enforces `status='planned'` (returns 409 otherwise).

**Review batches.** `studio_review_batches` is keyed on `(configuration_id, iso_year, iso_week)` — NOT on a plan-relative `week_number` (that column was dropped by migration `20260418_review_batches_iso_week.sql`). `approve-week` and `approve-week-publish` body shape: `{ year: YYYY, week: WW }` (both ISO; if `year` omitted, defaults to current ISO year — pass it explicitly to be safe across year boundaries). The review-week endpoint takes `?year=X&week=Y` query params.

**Quality-gate failures in the orchestrator.** When an engine throws `QUALITY_GATE_FAILED` (handoff §1.1), the worker stores the violations + failed package in `content_plan_items.metadata.quality_gate_failure`, marks the item `failed`, and writes a structured `last_error`. A subsequent manual retry (resetting status back to `planned` via `PATCH plan-items` with `{ status: 'planned' }`) automatically passes `allowLowQuality: true` to the engine on the next tick — the persisted `metadata.quality_gate_failure` flag is the signal — so the user-acknowledged retry doesn't loop on the same gate failure.

---

## 4. Error Codes the orchestrator must handle

| Code | HTTP | Where | Recovery |
|---|---|---|---|
| `QUALITY_GATE_FAILED` | 422 | Shorts, Carousels, Posts, Email, Podcast | Retry with `allowLowQuality: true`, OR show user the `failed_package` + `violations[]`, OR pick a different content angle |
| `LOW_SIGNAL_PAIRING` | 400 | Any Fichtean format | Pick from `alternatives[]` or pass `allowLowSignal: true` |
| (no code) | 401 | Any | Refresh JWT |
| (no code) | 404 | Any | Resource missing |
| (no code) | 422 | JumpStart Veo 3.1 | Use `4s|6s|8s` for `duration_seconds` |
| (no code) | 422 | JumpStart Veo 3.1 R2V | Refs need scene environments, not white backgrounds |
| (no code) | 500 | Any | Server error — check logs, treat as transient |

Always check `response.code` first. If absent, fall back to HTTP status.

---

## 5. What the orchestrator should NEVER do

1. **Don't call engine modules directly** (`generateProductionPackage`, `generateMultiPlatformPost`, etc.). Always go through HTTP routes which go through the dispatcher (validates pairings, runs gates, handles retries).

2. **Don't fetch brand profile + references separately.** Pass `brand_kit_id` and let `getBrandKit()` join everything.

3. **Don't run audience research per generation.** Run once via `POST /api/brands/research`, then every Fichtean call uses it automatically (auto-populates `_audienceFraming` from `brand_profiles.audience_research`).

4. **Don't store JSON-stringified blobs in jsonb columns.** `platform_variants` was hit by this — `Object.keys` on a string gives character indices. Pass objects.

5. **Don't deploy mid-pipeline.** Studio workers run as `setInterval` on a single Fly machine. Restarting kills in-flight ticks. Always check `content_plan_items.status='generating'` before `fly deploy`.

6. **Don't bypass the shared `sendQualityGateError(res, err)` helper** when adding new routes that go through the Fichtean dispatcher. It maps `QUALITY_GATE_FAILED` → 422 with the right structured payload — and `false` returns let the existing 500 path handle other errors.

7. **Don't hardcode AI model names.** Use the model registry ([api/lib/modelRegistry.js](api/lib/modelRegistry.js) + [trainingModelRegistry.js](api/lib/trainingModelRegistry.js)). Models change.

---

## 6. Cross-Tool Flow Map (from-to)

| From | To | How |
|---|---|---|
| Brand Kit URL extraction | Brand Profile | `POST /api/brand/extract-url` returns `suggested_content_angles` → frontend maps into `content_angles` format → saving Strategy tab updates `brand_profiles` row |
| Brand Profile | Audience Research | `POST /api/brands/research?brand_profile_id=X` writes back to `audience_research` column |
| Audience Research | Every Fichtean call | Auto-populated by dispatcher when `brand_profile_id` present |
| Discover Topic | Posts/Carousel/Shorts | Topic id stored on `brand_topics_seen`; pass `topic_id` to generation endpoint |
| Bookmarklet capture | All AI Layout / Cohesive Prompt calls | `getBrandKit()` joins references → composer attaches as vision input |
| Studio config → plan items | Per-tool engines | `studioOrchestrationWorker` ticks, calls `orchestrateItem()` which dispatches to the right tool |
| Plan item `pending_review` → `scheduled` | `studioPublishWorker` | Worker polls every 30s; dispatches when `scheduled_at <= now()` |
| Series episode | Shorts Builder | `POST /api/series/generate-episode` wraps `productionEngine` with arc context |
| Autopsy analysis | Production package | `POST /api/teardown/generate-rewrite` calls `productionEngine` with the analysis as story context |

---

## 7. Reading List for the orchestrator's Claude session

If you're handing this to an AI to update orchestrator code, also point it at:

- `api/lib/fichteanWriter/index.js` — dispatcher entry point
- `api/lib/fichteanWriter/core/gateRetry.js` — quality gate retry contract
- `api/lib/qualityGateErrorResponse.js` — 422 response shape
- `api/lib/audienceResearchEngine.js` — audience research input/output schemas
- `api/lib/getBrandKit.js` — brand kit / profile / references join
- `api/lib/modelRegistry.js` — model lookup tables
- `docs/superpowers/writer-files-map.md` — "I want to refine X, edit Y" cheat sheet
- `docs/TOOL_KNOWLEDGE_BASE.md` — older but broader audit (April 9, 2026)

---

## 8. Summary of inputs every tool accepts

For convenience — the inputs that show up across multiple tools, with their meaning:

| Field | Meaning |
|---|---|
| `brand_kit_id` | Visual identity. Pulls profile + references + production_defaults via `getBrandKit()` |
| `brand_profile_id` | Content strategy. Engages brand mode + auto-loads audience research |
| `content_angle_id` | Override the auto-rotation; pick a specific angle |
| `audienceAwareness` | Schwartz stage override (`unaware|problem_aware|solution_aware|product_aware|most_aware`) |
| `deBonoLens` | Hat override (`white|red|black|yellow|green|blue`) |
| `allowLowSignal` | Bypass hat × awareness pairing refusal |
| `allowLowQuality` | Bypass quality-gate retry block |
| `visual_mode` | Shorts: `video|kinetic|comic` |
| `target_duration_seconds` | Shorts: 30-300; affects beat structure + word count |
| `creative_mode` | Push boundaries flag (less hedging, more risk-taking) |
| `advanced` | Multi-pass pipeline (deep research → arc → critique → polish) |
| `mood_atmosphere` | Free-text tonal hint (e.g. "intimate, urgent, reflective"). Shorts/Carousel/Posts inject as a "TONAL DIRECTION" / "TONAL GUIDANCE" section in the engine's system prompt. Empty = no override. Configured per brand at `production_defaults.<format>.mood_atmosphere`; per-item override via `production_overrides`. |
| `intensity` | `subtle | balanced | intense`. Shorts only. Pairs with `mood_atmosphere` in the tonal-direction section — `balanced` is the no-op default. Configured per brand at `production_defaults.shorts.intensity`. |
| `niche_override` | Niche key (see `api/lib/nicheBlueprints.js`). Shorts only. Wins over caller-provided `niche` and `brand_profile.primary_niche` when resolving the niche blueprint. Configured per brand at `production_defaults.shorts.niche_override`; per-item override via `production_overrides`. |
| `visual_style_preset` | StyleGrid preset key (e.g. `noir-neon`, `cinematic`). Carousel + Posts inject as a "Style preset:" prefix on the per-slide / per-post background image prompt. Configured per brand at `production_defaults.<format>.visual_style_preset`; per-item override via `production_overrides`. |

---

**End of handoff.** If something is missing here, check the writer files map or grep for the specific concept in `api/lib/`. The dispatcher in `fichteanWriter/index.js` is the canonical entry point for all writing; the model registry is the canonical entry point for all media generation.
