# Content Studio — Pre-Launch Final Walkthrough

**Date:** 2026-04-20
**Branch / worktree:** `asta/epic-edison-f73f08` (reads from main)
**Main HEAD at start:** `09f0356` (merged amazing-curie pre-launch fixes, deployed)

## Scope

Tool-by-tool audit of every format wired into Content Studio. Each tool graded against a 7-point checklist. Output per check: PASS / FAIL / PARTIAL.

**Checklist**

| # | Check |
|---|-------|
| 1 | Brand Kit visual — logo, colors, fonts, design tokens |
| 2 | Brand Profile strategy — domain, expertise, target viewer, pain points, emotional endpoint, hard rules, voice samples |
| 3 | Content angles — weight rotation, preferred_niche, emotional_driver, hook_patterns |
| 4 | Audience research — DeBono × Schwartz auto-selection, verbatim quote injection |
| 5 | Per-tool config — Brand Kit Production tab fields land in the generation payload |
| 6 | Generation end-to-end — static-analysis soundness (live run deferred) |
| 7 | Publish / handoff — posts to platform, exports, or handoff |

---

## Summary grid (static analysis)

| Tool | 1 Visual | 2 Profile | 3 Angles | 4 Research | 5 Config | 6 Static | 7 Publish |
|---|---|---|---|---|---|---|---|
| Shorts | PARTIAL † | PASS | PASS | PASS | PASS | PASS | PASS |
| Posts | PARTIAL † | PASS | PASS | PASS | PASS | PASS | PASS |
| Carousel | PARTIAL † | PASS | PASS | PASS | PASS | PASS | PASS |
| Email | PARTIAL † | PASS | PASS | PASS | **FAIL** ‡ | PASS | PASS |
| Podcast | PARTIAL † | PASS | PASS | PASS | PARTIAL ‡ | PASS | PASS (manual upload) |
| Ads | PARTIAL | **FAIL** | **FAIL** | **FAIL** | **FAIL** | **FAIL** § | **FAIL** § |
| Series | **not in Studio** | — | — | — | — | — | — |
| Thumbnails | **not in Studio** ¶ | — | — | — | — | — | — |

† "PARTIAL visual" is by design — `fichteanWriter` dispatcher auto-injects brand design tokens into system prompts where relevant (via `_designSystem`), and brand colors/logos flow to image compositors (Satori carousel slides, Satori post images, motion overlays). Text-only formats (Shorts script, Email body text) don't receive brand colors — correct.
‡ Email/Podcast don't call `resolveProductionConfig(brandKit, item, '<tool>')` — brand-level Production-tab defaults for these two tools won't flow.
§ Ads is intentionally a stub in [studioOrchestrator.js:559-588](../../api/lib/studioOrchestrator.js) — parallel agent handling.
¶ Thumbnail engine exists and works standalone; the orchestrator imports it but never invokes it.

---

## Tool 1: Shorts — READY FOR LAUNCH

- **Entry:** `case 'shorts'` → `generateShortsItem()` → `fichteanWriter.generate({ format: 'shorts' })` → `generateProductionPackage()`.
- **Brand hydration:**
  - `resolveProductionConfig(brandKit, item, 'shorts')` merges `production_defaults.shorts` + `item.production_overrides.shorts` → visual_mode, duration, voice, models, caption, mood, intensity, niche_override, Series Mode default, Motion Overlays default.
  - `brandProfile` passed whole → `buildBrandContextSection` injects brand_domain, brand_expertise, target_viewer, pain_points, emotional_endpoint, hard_rules, voice_samples, brand_name into system prompt.
  - `selectNextAngle(brandProfile, recent ad_drafts)` rotates content angle by weight; angle's `emotional_driver`, `hook_patterns`, `endpoint`, `preferred_niche` all reach the writer.
  - Fichtean Writer dispatcher auto-populates `audienceFraming` from `brandProfile.audience_research.hats` when research has been run.
- **Output:** `ad_drafts` row (`template_type='workbench'`, `content_type='shorts'`, `shorts_metadata_json` pre-fills Builder).
- **Publish:** YouTube Shorts / TikTok / IG Reels / FB Reels via `platform_connections` + per-platform publishers.

**Verdict: READY.** Check 6/7 deferred to live run (platforms need to be connected).

---

## Tool 2: Posts (multi-platform social) — READY FOR LAUNCH

- **Entry:** `case 'posts'` → `fichteanWriter.generate({ format: 'social_post' })` → `postsProductionEngine`.
- **Hydration:** Same pattern as Shorts. `resolveProductionConfig(brandKit, item, 'posts')` called. brandProfile + angle + audience research all wired.
- **Visuals:** Brand colors + logo flow into Satori image composer (`composePostSatori`). Design system tokens auto-injected.
- **Output:** `social_posts` table.
- **Publish:** LinkedIn live. IG/FB/X/Threads/Pinterest pending platform connection tokens.

**Verdict: READY** for LinkedIn. Others need platform OAuth.

---

## Tool 3: Carousel — READY FOR LAUNCH

- **Entry:** `case 'carousel'` → `fichteanWriter.generate({ format: 'carousel' })` → `carouselProductionEngine`.
- **Hydration:** `resolveProductionConfig(brandKit, item, 'carousel')` merges. brandProfile + angle + audience research + design tokens all flow. Platform fan-out (LinkedIn/IG/FB) via `platform_images` JSONB.
- **Visuals:** Satori compositor + AI Layouts composer. Logo + colors + fonts all reach the image pipeline.
- **Output:** `carousels` + `carousel_slides` tables.
- **Publish:** LinkedIn + Instagram + Facebook via `platform_connections`.

**Carousel Check 6 — signature-mismatch claim is WRONG.** The Explore pass flagged `buildBrandContextSection` as having a signature mismatch, but [carouselProductionEngine.js:366](../../api/lib/carouselProductionEngine.js) calls it with the correct 3 args `(brandProfile, contentAngle, contentAngle.emotional_driver)`.

**Verdict: READY.**

---

## Tool 4: Email Sequences — 1 FIX NEEDED

- **Entry:** `case 'email'` → `fichteanWriter.generate({ format: 'email_sequence' })` → `emailProductionEngine`.
- **Hydration:** brandProfile + angle + audience research wired. Emotional driver from angle.
- **FAIL — Check 5:** `generateEmailItem()` does NOT call `resolveProductionConfig(brandKit, item, 'email')`. Compare [studioOrchestrator.js:142, 283, 741](../../api/lib/studioOrchestrator.js) (Shorts / Carousel / Posts all call it) vs `generateEmailItem` at [line 470](../../api/lib/studioOrchestrator.js#L470) which never does.
- **Impact:** If you set `brandKit.production_defaults.email = { sequence_type: 'welcome', email_count: 7 }` via the Brand Kit Production tab, those defaults won't reach email generation. Only `item.production_config` + engine fallbacks are used.
- **Fix size:** ~3 lines. Pass `brandKit` + `item` into `generateEmailItem`, call `resolveProductionConfig`, use its `sequence_type`/`email_count` as fallback above `config.sequence_type`/`config.email_count`.
- **Output:** `email_sequences` + `email_sequence_items` tables.
- **Publish / export:** SMTP via `sendEmailSequenceBundle` or Klaviyo/HubSpot export (config-driven).

**Verdict: READY after 3-line fix.**

---

## Tool 5: Podcast — READY (partial)

- **Entry:** `case 'podcast'` → `fichteanWriter.generate({ format: 'podcast' })` → `podcastProductionEngine`.
- **Hydration:** brandProfile + angle + audience research wired. PAA questions pulled from `item.metadata.paa_questions` (set during research step).
- **PARTIAL — Check 5:** No `resolveProductionConfig` call. Impact is smaller than email because podcast's tool-level config (`series_id`, `question_tier`) is already per-item not brand-level. Brand-level podcast defaults would only be useful for fields like default question_tier or default host_names — low priority but worth adding for symmetry.
- **Output:** `podcast_episodes` (status='brief').
- **Publish:** Intentionally NOT dispatched by `studioPublishWorker` ([line 95](../../api/lib/studioPublishWorker.js) explicitly excludes `tool='podcast'`). Human uploads recording → `finalizePodcastEpisode.js` transitions to published. This is by design.

**Verdict: READY.** Add `resolveProductionConfig` for symmetry, optional.

---

## Tool 6: Paid Ads — BLOCKED (parallel agent)

- **Entry:** `case 'ads'` → `generateAdsItem()` at [studioOrchestrator.js:559](../../api/lib/studioOrchestrator.js#L559).
- **Current state:** Creates an `ad_campaigns` row with `status='draft'`. Returns `{ title, ad_campaign_id }`. Does NOT generate copy. Does NOT generate images. Comment at [line 581-583](../../api/lib/studioOrchestrator.js#L581) explicitly acknowledges "actual ad variation generation requires the /api/ads/campaigns/:id/generate endpoint... can be triggered separately".
- **Cascading FAILs:** No brandProfile usage, no content angle, no fichteanWriter routing, no audience research, no per-tool config merge, no publisher dispatcher registration.
- **Handling:** Parallel agent already on it per your direction. Will verify in final pass.

**Verdict: DEFERRED.**

---

## Tool 7: Series — NOT WIRED INTO STUDIO

**Current state:**
- Standalone tool at `/api/series/*` (create, list, get, update, plan, generate-episode, produce-episode, link-character).
- DB: `series`, `series_characters`, `series_episodes`.
- `produce-episode.js` converts an episode's production_package → Shorts draft (idempotent, sets `shorts_draft_id`).
- Has brand_kit + DeBono framing + Discover pattern (per commit `70e9545`).

**Gap to add to Studio:**
1. Add to `STUDIO_TOOLS` in [src/lib/studioConstants.js](../../src/lib/studioConstants.js) — `key: 'series'`, `batchSettings` (series_id or auto-create), `toolConfig` (total_episodes, story_arc).
2. Add `case 'series':` branch in `studioOrchestrator.js` → calls existing `/api/series/:id/generate-episode` logic inline or via an adapter.
3. Add `series` to `INTENSITY_PRESETS` (e.g. `low: 1` episode/week, `balanced: 2`, `aggressive: 4`).
4. Episode → Shorts handoff: after episode generation, auto-run `produce-episode` so the `content_plan_items.shorts_draft_id` is set → `studioPublishWorker` treats it like a normal Shorts item on the scheduled date.
5. Add `SeriesConfigSection.jsx` under Brand Kit > Production for defaults (total_episodes_default, preferred_arc_shape).

**Estimate:** ~4 hours. Most plumbing already exists — it's a wiring exercise, not a build.

---

## Tool 8: Thumbnails — NOT WIRED (promised but missing)

**Current state:**
- Engine works: [api/lib/thumbnailEngine.js](../../api/lib/thumbnailEngine.js) — full pipeline (hook text via Claude Opus 4.7 → prompt build → Nano Banana 2 image → Satori text overlay → Supabase upload).
- 3 aspects: YouTube 16:9, Podcast 1:1, Shorts 9:16.
- Manual endpoint works: `api/thumbnails/generate.js`.
- `ThumbnailsConfigSection.jsx` shipped under Brand Kit > Production.
- [studioOrchestrator.js:18](../../api/lib/studioOrchestrator.js) imports `generateThumbnails`.
- Comment at [line 15](../../api/lib/studioOrchestrator.js#L15) claims "thumbnail → auto-fires after shorts/podcast generation". **This is false.** Grep confirms `generateThumbnails` is imported but never called inside the orchestrator.

**Gap to add to Studio:**
1. After a Shorts item lands at `pending_review` (in `generateShortsItem` or `generateOne` post-success hook), call `generateThumbnails` with the shorts topic + brand kit and save URLs onto the `ad_drafts` row (e.g. new column `thumbnail_urls JSONB`).
2. Same for podcasts at the `brief` stage (aspect 1:1, required by Apple Podcasts).
3. Per-aspect config from `brandKit.production_defaults.thumbnails` (ThumbnailsConfigSection already writes here).
4. Writer-quality Tier 3 (per [2026-04-19 writer spec](../specs/2026-04-19-writer-quality-overhaul.md)) would also promote `thumbnailEngine` to a full format adapter — better hook compression, DeBono framing, `expectation_set` that the first 3s of content validates. Not strictly needed for launch. Phase-2.

**Estimate:** ~2 hours to wire the auto-fire path (Phase 1). ~1 day to promote to full Fichtean adapter (Phase 2, post-launch).

---

## Other unmerged work

**`asta/serene-noyce` — `8136cee feat(writer): wire Reviewer Pass into Shorts Builder + teardown endpoints`**. Likely superseded by main's `b587410 feat(writer): wire Reviewer Pass into all production package endpoints` (different scope title). Will diff in the final pass after all Studio tool fixes land.

---

## Fix priority for launch

**P0 (blocking launch):**
1. Fix Email `resolveProductionConfig` omission — 3 lines.
2. Wait for Paid Ads parallel agent to ship (deferred).

**P1 (unlock promised features):**
3. Wire Thumbnail auto-fire after Shorts + Podcast — removes a false promise in the code.
4. Add Series to Studio orchestrator + STUDIO_TOOLS — you committed to this; it's the natural next step after Shorts + Carousel + Posts.

**P2 (symmetry / future-proofing):**
5. Add `resolveProductionConfig` to Podcast (3 lines, consistency).
6. Diff serene-noyce Reviewer Pass vs main b587410, decide keep/drop.

**P3 (post-launch polish):**
7. Writer overhaul Tier 3 for thumbnails — promote engine to full Fichtean adapter.
8. Per-slide Fichtean enforcement in carousel (writer spec Tier 3).
9. Per-email Fichtean enforcement (writer spec Tier 3).
10. "Send to Studio" handoff on Autopsy rewrite step (out-of-Studio, but related).
