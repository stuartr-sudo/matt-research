# Single-Image Post Design — Research & Template Reference

**For Stitch's LinkedIn posting tool + future post image builder (Instagram, X, Facebook, Pinterest, Threads).**
Compiled April 2026. Companion to `carousel-design-research.md`.

---

## Executive Summary

Single-image posts live or die by the first 0.3 seconds of scroll. Unlike carousels, there's no second chance — no swipe, no "read on," no "1/7." The image either stops the scroll or it doesn't. That constraint makes post-image design fundamentally different from carousel design: **one frame, one hook, one payoff.**

The 2025→2026 shift is clear across every platform researched:

- **4:5 portrait (1080×1350) is the new universal default** on LinkedIn AND Instagram. Takes ~35% more vertical feed real estate than 1:1. Square 1:1 is now the safe fallback, not the hero.
- **Pastel-minimalist Canva era is over.** Centered Montserrat on mint gradient now actively signals low trust. Winning aesthetic is editorial (magazine-adjacent), brutalist (all-caps tight-tracked sans on saturated fields), or raw (Notes-app screenshots).
- **Display serif + grotesque sans is the dominant font pairing.** Tiempos/Fraunces/GT Super paired with Inter/Söhne. Pure-sans maximalism is fading.
- **One saturated accent on neutrals** beats gradient-mesh or all-pastel. Oxblood, cobalt, chartreuse, butter yellow have replaced the 2022-2024 pink/mint era.
- **Notes-app aesthetic still wins** on X, Threads, and Instagram for text-first posts — but the bar for copy quality is now high. Bad copy in Notes-app dress looks lazy.

This doc distills 12 template archetypes spanning all five platforms, maps them to Stitch's existing Satori compositor, and recommends schema extensions to support them.

---

## Platform Specs Matrix

| Platform | Feed Hero Ratio | Feed Size | Grid/Crop | Link Preview | Cap |
|---|---|---|---|---|---|
| LinkedIn feed | **4:5 portrait** | 1080×1350 | — | 1.91:1 (1200×628) | 9000 char |
| LinkedIn 1:1 | 1:1 | 1080×1080 | — | — | — |
| Instagram feed | **4:5 portrait** | 1080×1350 | Grid crops to 1:1 (safe zone!) | — | 2200 char |
| Instagram 1:1 | 1:1 | 1080×1080 | Native grid | — | — |
| X / Twitter | **16:9 landscape** | 1600×900 | — | 1.91:1 summary card | 280 char |
| X Notes-card | 4:5 or 3:4 | 1080×1350 or 1080×1440 | — | — | — |
| Facebook feed | 4:5 or 1:1 | 1080×1350 / 1080×1080 | — | 1.91:1 (1200×630) | — |
| Pinterest standard | **2:3 vertical** | 1000×1500 | — | — | 500 char desc |
| Pinterest square | 1:1 | 1000×1000 | — | — | Underperforms 2:3 by ~30% on saves |
| Threads | 1:1 preferred | 1080×1080 | 4:5 gets cropped in-feed | — | 500 char |

**Key takeaway for Stitch:** the current LinkedIn posting tool generates 1080×1080, which is the *safe* default but underperforms 4:5. Adding 1080×1350 as a first-class option would align with 2026 best practice. For multi-platform posting, design at 4:5 and auto-crop to 1:1 for grid view.

### Instagram 4:5 Safe Zone

IG profile grid crops 4:5 posts to center 1:1. Design rule: all critical text and subjects must fit inside the centered 1080×1080 "safe zone" — decorative bleed can live in the outer 135px top/bottom strips. Stitch's compositor should expose a `safe_zone_guides: true` toggle in the editor.

---

## Design Principles (2025-2026)

**1. One hook, one frame.** A single-image post has no narrative runway. The whole point lives in one image. If the image needs explanation, it's a carousel first slide, not a post.

**2. 4:5 over 1:1.** Extra vertical space = more time on screen before the next post. Use 1:1 only for grid coherence or X.

**3. Editorial discipline.** Magazine-adjacent feels premium. Canva-default feels cheap. The move: display serif headline, restrained palette, single saturated accent, corner metadata, no cruft.

**4. Face above the fold.** When using portraits, eyes belong in the upper third. Eye contact = dwell time.

**5. Copy-on-image is 8–20 words.** Under 8 feels vacuous. Over 25 reads as a slide deck. The caption carries the narrative; the image carries the hook.

**6. Logos shrink.** 2–4% of canvas area, bottom corner, muted. Consistent color/type as brand signal beats big wordmarks.

**7. Single accent color.** 95% neutral + one saturated pop beats multicolor systems. If you must use multiple brand colors, one dominates and others are whispers.

**8. Type at extreme scale ratios.** The winning move is not "heading 48pt, body 18pt" — it's 400pt numeral, 28pt label. 15:1 contrast tells the reader which thing matters.

**9. Pattern-interrupt with color.** On image-heavy feeds, a solid color field stops the scroll harder than another photo. Used sparingly, a saturated block (chartreuse, cobalt, oxblood) beats any stock image.

**10. Native before polished.** On Threads and X especially, "looks like a screenshot" beats "looks designed." Notes-app aesthetic, raw iPhone photo + overlay, monospace data — authenticity wins over production value.

---

## Typography Playbook

### Dominant pairings (2025-2026)

- **Editorial Authority** — Display serif (Tiempos, Canela, GT Super, Fraunces, Editorial New) for headlines + grotesque sans (Inter, Söhne, Neue Haas Grotesk) for body/labels. 15:1 size ratio for hero numbers.
- **Brutalist Impact** — Single typeface, all-caps, tight tracking (0 to -1.5%), grotesque sans (Söhne, ABC Diatype, Neue Haas) at 64-96pt. Mixed weights within same typeface.
- **Notes-App Native** — SF Pro Text at 17pt body, 22pt bold title on #FFFEF4 cream. Zero styling. X, IG, Threads.
- **Data / Terminal** — Monospace (JetBrains Mono, IBM Plex Mono, Söhne Mono) for labels and metadata, grotesque for chart titles. X finance/analyst aesthetic.
- **Pinterest Editorial** — Display serif (Playfair, Fraunces, DM Serif Display) + script accent (La Belle Aurore, Caveat, Dancing Script) for ONE word only + all-caps sans tracked wide for URL/category.
- **Magazine Masthead** — Condensed display (Druk, Canela Deck, Anton) at 72-120pt for mastheads. Used sparingly — one word or short phrase.

### Size ratios that work

- Hero numeral : label = **15:1** (e.g. 400pt : 26pt)
- Headline : body = **4-6:1** (e.g. 72pt : 16pt)
- Masthead : kicker = **8:1** (e.g. 96pt : 12pt)
- Brutalist all-caps : support = **2:1** only (e.g. 56pt : 28pt — both big)

### What's dying

Script/handwritten for full sentences. Center-aligned Montserrat. Thin weights below 18pt (illegible on mobile after compression). Emoji bullets. Rainbow gradient text. All-caps italic.

---

## Color Archetypes

### 1. Editorial Cream & Ink
Base `#F5EFE6` or `#FAFAF7`, text `#1A1614` or `#0E0E0E`, one accent `#8B2A3A` oxblood. Feels like Monocle / The Economist. Strongest on LinkedIn and editorial IG.

### 2. High-Contrast Dark
Base `#0E0E0E`, text `#F5EFE6`, accent `#C6F432` chartreuse or `#0055FF` cobalt. Feels native to X and dark-mode IG. Screenshots beautifully.

### 3. Warm Earthy (Pinterest / IG lifestyle)
Base `#F5EDE0` oatmeal, photo tones of sage `#A8B5A0`, clay `#C9704F`, butter `#F4D7A8`, forest `#2D4A3E`. Owns Pinterest and wellness/lifestyle IG. Butter yellow is the 2026 peak.

### 4. Brutalist Single-Field
Pure saturated field — `#C6F432` acid chartreuse, `#0055FF` Klein blue, `#D4351C` signal red, `#F5C518` IMDb yellow — with black or cream text. No secondary colors. Very high pattern-interrupt.

### 5. Muted Digital / Quiet Luxury
Stone `#D4CFC2`, bone `#E8E1D0`, slate `#6B7280`, ink `#1C1D21`. Zero saturation. Reads as "design system." Winning for B2B thought leadership and minimalist personal brands.

### 6. Notes App Authentic
`#FFFEF4` yellow-white background, `#1C1C1E` iOS text, `#FFE45C` @ 60% highlighter yellow. Exact palette matters — pure white reads as fake.

### What's dying

Gradient mesh backgrounds. Pastel-on-pastel (pink + mint). Corporate blue-and-white. Neon-on-black "tech bro" (synth-wave purple/pink). Duotone photography.

---

## 12 Template Archetypes

Each template below lists: **Name, Aspect, Platform fit, Layout, Typography, Color, When to use, Stitch mapping**.

### 1. Hero Number

- **Aspect:** 4:5 (LI/IG) or 1:1 (X)
- **Platform fit:** LinkedIn ★★★, Instagram ★★★, X ★★★, FB ★★, Pinterest ★
- **Layout:** One massive numeral or stat fills 60-75% of canvas height, centered or left-aligned. 6-10 word label beneath. No decoration. Corner logo 2% scale.
- **Typography:** Display serif (GT Super, Tiempos, Fraunces) at 360-500pt for number. Grotesque sans (Inter, Söhne) at 28-36pt for label. 15:1 ratio.
- **Color:** Editorial cream `#F5EFE6` with ink `#1A1614` number and single accent `#8B2A3A` oxblood underline — OR — `#0E0E0E` with chartreuse number.
- **When to use:** Benchmark reveal, contrarian stat, research finding. Hook IS the number.
- **Stitch mapping:** NEW template `hero_number`. Needs schema additions: `numeralSize` (ratio 0.4-0.7 of canvas height), `numeralColor`, `numeralFont` (serif override).

### 2. Editorial Pull Quote

- **Aspect:** 4:5
- **Platform fit:** LinkedIn ★★★, Instagram ★★★, X ★★, FB ★, Pinterest ★★
- **Layout:** Sentence fragment set like a magazine callout — left-aligned hanging indent, generous leading (1.05-1.15), no attribution stripe, no curly quote marks, author in small caps bottom corner.
- **Typography:** Display serif (GT Super, Canela, Editorial New, Fraunces) at 64-88pt. Author credit 12pt all-caps, tracked +120, bottom-left.
- **Color:** Warm neutral `#F2EEE5` on `#1A1614` text — or inverse. Single 1px hairline rule under quote. No color accents.
- **When to use:** Thought-leadership money line. The sentence must be publishable on its own.
- **Stitch mapping:** Extends existing `magazine` template. Add `attributionStyle: 'smallcaps_corner'` and disable default scrim.

### 3. Full-Bleed Portrait + Takeaway

- **Aspect:** 4:5 (LI/IG) or 1:1 (X)
- **Platform fit:** LinkedIn ★★★, Instagram ★★★, X ★★, FB ★★★, Pinterest ★★
- **Layout:** Face-front portrait crops to upper 2/3 of frame, eyes above the fold line. Bottom 1/3 is a solid color or 90%-opacity scrim with 2-line takeaway.
- **Typography:** Bold sans (Inter Tight, GT Walsheim, Söhne Halbfett) at 40-56pt. Two-line max. Not a quote — a statement.
- **Color:** Photo with slight warm grade. Text band in near-black `#0E0E0E` or brand color, 90% opacity.
- **When to use:** Personal brand POV, contrarian takes, authority building (Justin Welsh / Dickie Bush / Sahil Bloom school).
- **Stitch mapping:** Extends `clean_bottom` + `bold_editorial`. Add `subjectPositionHint: 'upper_third'` for AI image gen prompt.

### 4. Split Frame (60/40)

- **Aspect:** 1:1 or 4:5
- **Platform fit:** LinkedIn ★★★, Instagram ★★★, X ★★, FB ★★, Pinterest ★★
- **Layout:** Vertical 60/40 or 50/50. Left = headline + brand mark on solid color panel. Right = product shot, headshot, or abstract visual. Treats the frame like a magazine spread.
- **Typography:** Tight headline sans (Söhne, Neue Haas Grotesk Heavy) at 48-64pt, with 16pt support line in Regular.
- **Color:** One color-blocked panel (deep forest, aubergine, terracotta, oxblood) against cream or white. Product breaks the block.
- **When to use:** Product launches, case study headers, guest/speaker announcements.
- **Stitch mapping:** NEW template `split_frame`. Needs `scrimType: 'split_vertical'`, `splitRatio: 0.6`, `splitSide: 'left'`, `panelColor` in style_overrides. (Same pattern as the carousel `Split Duo` recommendation — shared primitive.)

### 5. Magazine Cover

- **Aspect:** 4:5
- **Platform fit:** LinkedIn ★★★, Instagram ★★, X ★, FB ★, Pinterest ★★
- **Layout:** Masthead-style headline top 40%, subhead line, supporting photograph, issue-number-style metadata at corners ("Vol. 07 / Essay / April 2026").
- **Typography:** Condensed display serif (Druk, Canela Deck) at 72-96pt for masthead. Grotesque sub at 18pt. All-caps metadata at 10pt tracked +100.
- **Color:** High-contrast cream + ink, or one saturated field (viridian, oxblood) with cream type.
- **When to use:** Essay launches, newsletter promos, framework reveals, content series markers.
- **Stitch mapping:** NEW template `magazine_cover`. Adds `metadataCorners` (array of {position, text} for Vol./date/category stamps) and `mastheadFont: 'condensed_display'`.

### 6. Notes Card (iOS aesthetic)

- **Aspect:** 4:5 or 3:4
- **Platform fit:** LinkedIn ★★, Instagram ★★★, X ★★★, Threads ★★★, FB ★, Pinterest ★
- **Layout:** Looks like an iOS Notes or Pages screenshot. Single cream panel, 80-150 words of body text, optional bold first line, optional yellow highlighter bar on one phrase. No branding visible (or tiny monogram bottom).
- **Typography:** SF Pro Text 17pt body / 22pt bold title — OR Söhne / Inter regular as a stand-in.
- **Color:** `#FFFEF4` yellow-white background (NOT pure white), `#1C1C1E` text, optional `#FFE45C` highlighter @ 60% opacity extending 4-8px past the last character.
- **When to use:** Long-form thought compressed. "The tweet that wouldn't fit." Quotable aphorisms.
- **Stitch mapping:** Already recommended in carousel doc. Same primitive — single template serves both. Schema: `appUiVariant: 'ios_notes'`, `highlighterColor`, `highlighterPhrase` (which text to highlight).

### 7. Data Snapshot

- **Aspect:** 16:9 (X) or 1:1 (LI)
- **Platform fit:** LinkedIn ★★, X ★★★, Instagram ★, FB ★, Pinterest ★
- **Layout:** One chart, one title, one annotation on the inflection point. Looks like it was ripped from Bloomberg/FT. No legend cruft, no 3D effects, no drop shadows.
- **Typography:** Grotesque or monospace labels (Söhne Mono, JetBrains Mono) at 12-14pt. Title in Söhne at 32pt. Single annotation callout in italic 14pt.
- **Color:** Monochrome with ONE highlight color for the data point that matters. Gridlines at 10% opacity max.
- **When to use:** Research findings, market commentary, "I ran the numbers" posts. Finance/analyst Twitter.
- **Stitch mapping:** NEW template `data_snapshot`. Needs chart primitive — for Satori that means pre-rendered SVG chart as image layer + text overlays. Lean on Recharts server render OR accept user-uploaded chart image.

### 8. Before / After Contrast

- **Aspect:** 1:1 (vertical split) or 16:9 (horizontal)
- **Platform fit:** LinkedIn ★★★, Instagram ★★★, X ★★, FB ★★★, Pinterest ★★
- **Layout:** Two-panel split. Labeled "Before / After" or "Then / Now" in small caps. Optional bridge line ("this changed everything") in italic serif at the seam.
- **Typography:** Sans-serif label at 24pt caps. Bridge line in italic serif (Fraunces Italic) at 32pt.
- **Color:** Desaturated "before" panel, fully saturated "after." Color itself tells the story.
- **When to use:** Case studies, transformations, framework-application proofs, portfolio.
- **Stitch mapping:** NEW template `before_after`. Needs `scrimType: 'split_half'`, `splitOrientation: 'vertical'|'horizontal'`, dual `image_url_left`/`image_url_right`, optional `bridgeText` in italic serif.

### 9. Pinterest Blog-Title Pin

- **Aspect:** 2:3 (1000×1500)
- **Platform fit:** Pinterest ★★★, Instagram (as 4:5 crop) ★★, FB ★, LinkedIn ★, X ★
- **Layout:** Top 40% = large serif title on color block or gradient overlay. Middle 50% = photograph. Bottom 10% = URL strip or category tag.
- **Typography:** Bold serif (Playfair, Fraunces, DM Serif Display) 60-80px for title. One script accent word (Caveat, La Belle Aurore). All-caps sans at bottom for URL.
- **Color:** Muted earth — sage `#A8B89E`, butter `#F4D7A8`, terracotta `#C67B5C`, forest `#2D4A3E`, navy `#1B2951`. Cream `#F5EFE6` backgrounds.
- **When to use:** Blog content, listicles, how-to guides, recipes, roundups. Pinterest's highest-performing archetype for publishers.
- **Stitch mapping:** NEW template `pinterest_pin`. Needs 2:3 aspect primitive (currently Stitch carousel templates assume 4:5 or 9:16). Add `scriptAccentFont`, `urlStripText` (bottom bar content).

### 10. Brutalist Typography Panel

- **Aspect:** 1:1 or 4:5
- **Platform fit:** LinkedIn ★★, Instagram ★★★, X ★★, Threads ★★, FB ★, Pinterest ★
- **Layout:** All-caps, tightly tracked, lines may overlap or set at an angle. 70-80% of canvas is type. No photo, no decoration.
- **Typography:** Single brutalist sans (Neue Haas Grotesk Heavy, ABC Diatype, Söhne) at 72-120pt. Tracking -1 to -1.5%. Sometimes mixed weights within a word.
- **Color:** Single saturated field — chartreuse `#C6F432`, Klein blue `#0055FF`, signal red `#D4351C` — with black or cream type.
- **When to use:** Quotes, manifestos, declarations, punchy statements. Requires real substance in the copy — the form demands it.
- **Stitch mapping:** Extends existing `text_only` template. Add `letterSpacing: 'tight'`, `backgroundSolidColor` override (not just dark), and `lineBreakMode: 'dramatic'` (forces line breaks at specific words).

### 11. Product Flatlay + Caption Bar

- **Aspect:** 4:5 (IG/FB) or 2:3 (Pinterest) or 1:1 (grid-safe)
- **Platform fit:** Instagram ★★★, Pinterest ★★★, FB ★★, LinkedIn ★, X ★
- **Layout:** Clean product shot on cream/oatmeal textured background occupies 80%. Lower 20% is a thin caption bar with serif descriptor or product name. Small wordmark top-left.
- **Typography:** Restrained — one serif wordmark (Fraunces, Canela), thin sans descriptor (Inter Light). No stacked effects.
- **Color:** Neutral stage (`#F5EDE0` oatmeal, `#E8E1D0` bone) so product carries the color. Avoid pure white.
- **When to use:** E-commerce, handmade goods, product launches, craft businesses.
- **Stitch mapping:** Extends existing `clean_bottom`. Add `backgroundTexture: 'oatmeal_paper'|'linen'|'none'` option.

### 12. OG Link Preview Card

- **Aspect:** 1.91:1 (1200×630)
- **Platform fit:** Facebook ★★★, LinkedIn ★★★, X ★★★, Pinterest ★, Instagram (n/a — not used)
- **Layout:** Left 40% = bold headline + logo on color block or photo-with-scrim. Right 60% = photograph, product shot, or abstract visual. Logo bottom-left at 3-4% scale.
- **Typography:** Single bold headline, 60-80px, sans-serif or modern serif. 8-10 words max. No thin weights — they shred under platform compression.
- **Color:** Brand-led. High-contrast headline side, desaturated photo side so text wins focus.
- **When to use:** Blog posts, article shares, landing pages. The most-reused image in any content program.
- **Stitch mapping:** NEW aspect ratio primitive. Add `aspect: '1.91:1'` as a top-level option. Template `og_link_card`. Add safe-zone guide: center 1080×566 (mobile-safe); outer edges crop.

---

## Implementation Notes for Stitch

### Stitch's current LinkedIn posting tool

Existing flow in `src/pages/LinkedInPage.jsx` + `api/linkedin/`:
- Generates 1080×1080 (1:1) branded compositions
- Satori compositor (`api/lib/composeLinkedInSatori.js`) reuses carousel style templates + font registry
- Fallback to `sharp` via `composeImage.js` + `colorTemplates.js`
- `base_image_url` stored for zero-cost recomposition via `/api/linkedin/posts/:id/recompose`

### Recommended schema additions

Mapping the 12 template archetypes back to the existing `carouselStyleTemplates.js` schema:

```js
// Extensions to layout schema (additive — existing templates keep working)
{
  layout: {
    // EXISTING fields: textAlign, textPosition, scrimType, scrimOpacity,
    //                  scrimCoverage, headlineSizeRatio, bodySizeRatio,
    //                  headlineWeight, bodyWeight, headlineStyle, margin

    // NEW fields
    aspectRatio: '1:1' | '4:5' | '16:9' | '2:3' | '1.91:1' | '9:16',

    // For Hero Number template
    numeralSize: 0.4,              // ratio of canvas height (0.3-0.7)
    numeralColor: '#1A1614',
    numeralFont: 'display_serif',

    // For Split Frame / Before-After
    splitOrientation: 'vertical' | 'horizontal',
    splitRatio: 0.6,               // 0.5, 0.6, 0.7
    splitSide: 'left' | 'right' | 'top' | 'bottom',
    panelColor: '#2D4A3E',

    // For Magazine Cover
    metadataCorners: [
      { position: 'top-left', text: 'VOL. 07' },
      { position: 'top-right', text: 'APR 2026' },
    ],
    mastheadFont: 'condensed_display',

    // For Notes Card
    appUiVariant: 'ios_notes' | 'pages' | 'typewriter',
    appUiColorScheme: 'cream' | 'white' | 'dark',
    highlighterColor: '#FFE45C',
    highlighterPhrase: 'the one sentence to highlight',

    // For Pinterest Pin
    scriptAccentFont: 'caveat' | 'la_belle' | 'dancing',
    urlStripText: 'yourdomain.com',

    // For Brutalist Typography
    letterSpacing: 'tight' | 'normal' | 'wide',
    lineBreakMode: 'dramatic' | 'natural',

    // For Product Flatlay
    backgroundTexture: 'none' | 'oatmeal_paper' | 'linen' | 'kraft',

    // For Full-Bleed Portrait
    subjectPositionHint: 'upper_third' | 'center' | 'full',
  }
}
```

### New `scrimType` values

Add: `split_half`, `split_vertical`, `split_horizontal`, `app_ui`, `color_field`, `none`.

### Font registry additions

Current Satori font registry reuses carousel fonts. Add for post tool:

| Font | Purpose | Weights needed |
|---|---|---|
| Fraunces | Display serif, Pinterest/IG editorial | 400, 600 italic, 800 |
| GT Super (or Editorial New as OSS alt) | Editorial pull quotes | 500, 700 |
| Druk Condensed (or Anton as OSS alt) | Magazine masthead | 900 |
| Söhne (or Inter Tight as alt) | Brutalist typography | 600, 700, 900 |
| SF Pro Text (system fallback to Inter) | Notes card | 400, 600 |
| JetBrains Mono | Data snapshot labels | 400, 500 |
| La Belle Aurore or Caveat | Pinterest script accent | 400 |

### Aspect ratio primitive

Stitch currently assumes 4:5 or 9:16 for carousels. Post tool needs **6 aspect ratios**:

```js
export const POST_ASPECT_RATIOS = {
  '1:1':     { width: 1080, height: 1080, label: 'Square',            platforms: ['linkedin', 'ig', 'fb', 'threads'] },
  '4:5':     { width: 1080, height: 1350, label: 'Portrait',          platforms: ['linkedin', 'ig', 'fb'] },
  '16:9':    { width: 1600, height: 900,  label: 'Landscape',         platforms: ['x', 'linkedin', 'yt-thumb'] },
  '2:3':     { width: 1000, height: 1500, label: 'Pinterest Pin',     platforms: ['pinterest'] },
  '1.91:1':  { width: 1200, height: 630,  label: 'OG Link Preview',   platforms: ['fb', 'linkedin', 'x'] },
  '9:16':    { width: 1080, height: 1920, label: 'Story / Vertical',  platforms: ['ig-story', 'tiktok', 'reels'] },
};
```

### Platform-aware auto-crop

When a user selects multiple target platforms in the post builder, the tool should:
1. Design at the strictest aspect (probably 4:5)
2. Derive 1:1 center crop for Threads and grid view
3. Derive 1.91:1 landscape crop for link previews (keep center 1080×566 safe zone)
4. Optionally generate 2:3 for Pinterest syndication (re-compose with same elements)

Same pattern as the Shorts Builder's landscape-to-vertical derivation.

### Safe zone guides

For 4:5 IG posts, the compositor should render optional guide overlays (dev-mode):
- 1:1 grid safe zone: centered 1080×1080 region
- Pinterest OCR zone: top 75% of 2:3 pin
- Mobile OG safe zone: center 1080×566 of 1200×630 link card

### Content → template recommendation

The existing `LinkedInCreateModal` asks for topic/angle. Extend with template recommender:

```js
// recommendTemplate(postIntent) → templateValue
intent === 'hot_take'     → 'editorial_pull_quote' or 'notes_card'
intent === 'stat_reveal'  → 'hero_number'
intent === 'case_study'   → 'before_after' or 'magazine_cover'
intent === 'product_launch' → 'split_frame' or 'product_flatlay'
intent === 'data_insight' → 'data_snapshot'
intent === 'personal_pov' → 'full_bleed_portrait'
intent === 'manifesto'    → 'brutalist_typography'
intent === 'blog_teaser'  → 'pinterest_pin' (if Pinterest) or 'magazine_cover'
intent === 'link_share'   → 'og_link_card'
intent === 'quote'        → 'editorial_pull_quote' or 'notes_card'
```

---

## Quick-Reference Cheat Sheet

| Template | Aspect | Best Platform | Key Ingredient |
|---|---|---|---|
| Hero Number | 4:5 | LI, IG, X | Giant numeral 15:1 scale |
| Editorial Pull Quote | 4:5 | LI, IG | Display serif, no attribution stripe |
| Full-Bleed Portrait | 4:5 | LI, FB | Eyes above fold, 1/3 text band |
| Split Frame | 1:1 or 4:5 | LI, IG | 60/40 color block + photo |
| Magazine Cover | 4:5 | LI, IG | Masthead + metadata corners |
| Notes Card | 4:5 | X, Threads, IG | SF Pro + cream + optional highlighter |
| Data Snapshot | 16:9 | X, LI | One chart, one annotation |
| Before / After | 1:1 or 16:9 | LI, IG, FB | Desaturated → saturated |
| Pinterest Pin | 2:3 | Pinterest | Serif title top + photo + URL strip |
| Brutalist Typography | 1:1 or 4:5 | IG, Threads | All-caps tight on saturated field |
| Product Flatlay | 4:5 or 2:3 | IG, Pinterest | Oatmeal bg, serif caption bar |
| OG Link Card | 1.91:1 | FB, LI, X | 40/60 split, 8-10 word headline |

---

## What's Dying vs What's Winning (2026 Summary)

**Dying:**
- Centered pastel squares with Montserrat
- Gradient mesh backgrounds
- Emoji bullets and rainbow text
- Corporate blue-and-white
- Script fonts for full sentences
- Thin weights under 18pt
- 1:1 as default for LinkedIn
- Over-designed 2019-era minimalism
- Duotone photography

**Winning:**
- 4:5 portrait on LinkedIn and IG
- Editorial serif + grotesque sans pairings
- Single saturated accent on neutrals
- Notes-app aesthetic (on authentic copy)
- Brutalist all-caps on solid color fields
- Face portraits with eyes above fold
- Corner metadata + small muted logos
- Magazine-cover composition with mastheads
- Warm earthy palettes on Pinterest/IG lifestyle
- Hero numerals at 15:1 scale ratio

---

## Sources

Research compiled from Later, Metricool, Buffer, and Sprout Social 2025 annual social media reports; Pinterest Business blog trend forecasts for 2026; observed top-performing accounts across LinkedIn (Justin Welsh, Sahil Bloom, Dickie Bush, Katelyn Bourgoin), Instagram (Visual Voyage, Matt D'Avella, Ali Abdaal, The Futur), X/Threads (Naval, Shaan Puri, Packy McCormick, Nikita Bier), Pinterest (A Beautiful Mess, The Everygirl, Cup of Jo); editorial design references from Monocle, The Economist, Apple Newsroom, FT Weekend.
