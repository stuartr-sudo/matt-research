# Carousel Layout & Design Research

**For the Stitch Carousel Builder · April 2026**

A production-oriented reference for carousel layout, typography, and color across LinkedIn, Instagram, and TikTok. The goal is to give the Stitch builder a concrete, specs-level source of truth — every dimension, every pattern grounded in what's actually working on platform in 2025–2026.

---

## Executive Summary

Three platforms. Three different physics.

LinkedIn is a **document engine** — carousels are PDF uploads that render inside a desktop-first feed. The aesthetic converges on muted professional: off-white grounds, one accent color, Inter or DM Sans typography, 8–12 slides, 4:5 portrait as the new default. Engagement rewards dwell time and completion, so decks are tightly structured: cover → problem → 5–8 body → recap → CTA.

Instagram is the **highest-engagement carousel surface on the internet** — 1.92% average engagement rate, versus 1.48% for single images. The slide cap jumped from 10 to 20 in late 2023. 4:5 portrait dominates, and the typography is more expressive: editorial serifs (Playfair, Fraunces), bold geometric sans (Space Grotesk, Inter), and handwritten script accents for highlights. Color is broader — warm earthy neutrals, pastel duotones, mono-dark editorial, gradient mesh.

TikTok Photo Mode is **mobile-native and loud** — 9:16 at 1080×1920 is the only aspect that doesn't get letterboxed, slides cap at 35, type runs 1.5–2× larger than LinkedIn/IG because every post fills the phone viewport. The aesthetic is deliberately anti-corporate: Notes-app mimicry, iMessage storytimes, Impact-font meme text, grainy film edits, hyper-saturated Gen-Z palettes.

The Stitch builder already supports 8 text-layout templates. This research validates those 8 against current platform conventions and recommends **4 new archetypes** to fill observed gaps: oversized-stat callouts (data storytelling), split-duo layouts (frameworks/comparisons), meme-impact (TikTok viral), and Notes-app mimicry (TikTok journal). That takes the library to 12 — covering every major composition pattern the research surfaced.

---

## Platform Specs — At a Glance

| Platform  | Native Aspect    | Dimensions     | Slide Cap | Sweet Spot | File    |
|-----------|------------------|----------------|-----------|------------|---------|
| LinkedIn  | 4:5 portrait     | 1080×1350      | 300 pages | 8–12       | PDF     |
| LinkedIn  | 1:1 square       | 1080×1080      | 300 pages | 8–12       | PDF     |
| Instagram | 4:5 portrait     | 1080×1350      | 20        | 7–10       | JPG/PNG |
| Instagram | 1:1 square       | 1080×1080      | 20        | 7–10       | JPG/PNG |
| TikTok    | 9:16 vertical    | 1080×1920      | 35        | 6–12       | JPG/PNG |

**Export guidance:** Export at 2× native (e.g. 2160×2700 for 4:5) then downscale. All three platforms recompress aggressively — 2× preserves edge sharpness on Retina displays and survives the recompression better. sRGB color space. Under 30 MB per slide for IG, 20 MB for TikTok, 100 MB total for LinkedIn document.

**Why 4:5 won on LinkedIn and Instagram:** Portrait occupies roughly 78% more vertical pixels on a phone than 1:1. More screen real estate → more dwell time → higher algorithmic rank. The same content scores materially better in portrait.

**Why 9:16 is mandatory on TikTok:** There's no feed. Every post is full-screen. Anything non-9:16 gets letterboxed with an ugly blurred extension — amateur look, and engagement drops.

**Slide-count drop-off:** Per AuthoredUp/Taplio (LinkedIn) and Socialinsider (IG) 2024–2025 benchmarks, view-completion rate falls ~8–12% per slide after slide 3, flattens at 7, drops sharply after 12. The algorithm on all three platforms weights completion rate as a major signal, so longer isn't better — shipped carousels should genuinely need every slide.

---

## Design Principles (Platform-Agnostic)

### 1. Weight contrast is the defining move

Headline 700–900, body 400–500. Never the same weight. This single decision accounts for more "this looks professional" vs. "this looks amateur" than any other. Most bad carousels fail here — they use the same weight for headline and body, and the slide reads flat.

### 2. Headline-to-body size ratio: 2.5× to 4×

- LinkedIn: 2.5–3.5× (e.g. 96pt headline, 28pt body)
- Instagram: 3–4× (more expressive, more editorial)
- TikTok: 2–3× but everything 1.5–2× larger in absolute terms

### 3. One accent color per deck

Rarely more than two. The accent lives on: key numerals, arrows, underlines, the final CTA slide. Using three or more accents collapses hierarchy — the eye has nowhere to land.

### 4. Weight contrast > color contrast > size contrast

When the composition feels flat, in that order: bump the headline weight first, then introduce an accent color, then scale the headline up. Don't jump straight to size.

### 5. Line length matters

Headlines: 6–9 words per line, max two lines. Body: 35–50 characters per line. Long lines force the eye to reset in the middle, which kills swipe-through rate.

### 6. Bookend symmetry

Cover slide and final CTA slide should share layout DNA (same alignment, same type system, matching background treatment). It signals "this is a designed object" rather than "this is random slides."

### 7. Pattern-break slide around slide 6–7

On decks over 8 slides, invert the palette on one middle slide (a dark slide in a light deck, or vice versa). It re-captures attention when dwell starts to drop.

### 8. Progress indicator boosts completion

A "3/10" in the corner or a thin top progress bar gives viewers a map. Knowing the deck's length makes them more likely to finish it. This is a cheap engagement hack — adopt it by default.

---

## Typography Playbook

### The three dominant typographic systems

**Editorial Serif System** — Playfair Display, DM Serif Display, Fraunces, Canela, Tiempos. Headlines 72–120pt, often italic, mixed-case. Paired with a neutral sans (Inter, Söhne) at 28–36pt for body. Used for wellness, coaching, thought leadership, fashion. Feels slow, premium, considered.

**Bold Geometric Sans System** — Inter, Space Grotesk, General Sans, Neue Haas Grotesk, Manrope, DM Sans, PP Neue Montreal. Headlines 80–140pt at weights 700–900, often all-caps with tight tracking (−2% to −4%). Body 24–32pt in regular or medium. Used for business, SaaS, data, frameworks. Feels fast, punchy, confident.

**Script/Handwritten Accent System** — Caveat, Shadows Into Light, Homemade Apple, Permanent Marker. Never used for body. Only as a single-word highlight, underline, or annotation. Used as a decorative layer over either of the above systems.

### High-performing font pairings

- **Inter Bold + Inter Regular** — the Taplio/LinkedIn default. Works everywhere.
- **Poppins Black + Inter Regular** — friendlier, more consumer-facing.
- **Manrope ExtraBold + Manrope Regular** — tighter, more modern.
- **DM Serif Display + Inter Regular** — editorial cover + clean body.
- **Fraunces Italic + Inter Regular** — wellness/coaching premium.
- **Space Grotesk 700 + Space Grotesk 400** — tech/crypto/AI brand.
- **Playfair Display Italic + Söhne** — magazine editorial.

### TikTok-specific type choices

- **Impact / Anton / Bebas Neue** — meme text, all-caps, tight leading.
- **SF Pro / Roboto** — for Notes app / iMessage / Twitter screenshot mimicry (must match system UI exactly or it breaks the illusion).
- **Instrument Serif / PP Editorial New** — the "aesthetic edit" trend.
- **Redaction, Monument Grotesk** — Gen-Z editorial (fashion/beauty).

### Mixed-case vs all-caps

Mixed-case dominates for editorial and thought leadership. All-caps dominates for punchy, motivational, business. Never switch mid-deck — pick one and commit.

---

## Color Systems (Six Recurring Archetypes)

### A. Muted Professional (LinkedIn default)

Background: `#F8F7F4`, `#FAF9F6` (off-white/cream)
Text: `#1A1A1A` (near-black)
Accent (pick one): `#2C5F2D` (forest green) / `#7B2C2C` (burgundy) / `#1E3A5F` (navy)

Who uses it: Justin Welsh, Dickie Bush, The Futur. Feels premium-newsletter.

### B. High-Contrast Dark (Business/Finance)

Background: `#0A0A0A`, `#111111`
Text: `#FFFFFF`, `#E5E5E5`
Accent (pick one): `#3B82F6` (electric blue) / `#C6F432` (lime) / `#FF3DA5` (hot pink) / `#FFD700` (gold)

Who uses it: Jasmin Alic, Matt Gray, crypto/finance creators. Maximum scroll-stop.

### C. Warm Earthy Neutrals (Wellness/Interiors)

Background palette: `#F5EFE6` (cream) → `#E8D5B7` (sand) → `#C8986B` (terracotta) → `#8B5A3C` (clay) → `#2C1810` (espresso)

Who uses it: @aliabdaal, @thegarynorth, wellness/interior accounts. Feels grounded, slow.

### D. Pastel Duotone (Lifestyle/Coaching)

Pair any two: `#FFE5EC` (blush) / `#B8E0D2` (sage) / `#D6E5FA` (powder blue) / `#FFF3B0` (butter) / `#E6D7F5` (lavender) / `#FFDFBA` (peach)

Who uses it: @iamkelseyford, @jennakutcher, coaching & creator-economy accounts. Alternated across slides for visual rhythm.

### E. Gradient Mesh (Tech/Design)

Soft multi-stop radial gradients. Peach → lavender → mint, or blue → purple → pink. Full-bleed background, centered white or deep-contrast text.

Who uses it: @hellosakina, Figma/Linear/Notion-adjacent aesthetic. Feels 2024 SaaS.

### F. Gen-Z Hyper-Saturation (TikTok)

Flat, no gradients: `#C8FF00` (lime), `#FF3DA5` (magenta), `#8B5CF6` (violet), `#00F0FF` (cyan).

Also in this family: **Chrome/Y2K Metallic** (silver gradients, holographic iridescence) and **Stark Mono** (pure `#000`/`#FFF` with a single red or yellow accent).

Who uses it: TikTok comedy, chaos storytimes, fashion, hyperpop.

### Accent application rules

- One accent per deck. Applied to: key numerals, arrows, underline highlights, swipe indicators, CTA slide.
- A second accent is allowed only if it's functionally different (e.g. one for "positive" data, one for "negative").
- Never more than two accent colors. Three collapses hierarchy.

---

## The 12 Template Archetypes

Each template below maps to Stitch's existing schema (`textAlign`, `textPosition`, `scrimType`, `scrimOpacity`, `scrimCoverage`, `headlineSizeRatio`, `bodySizeRatio`, `headlineWeight`, `headlineStyle`, `bodyWeight`, `margin`). The 8 that Stitch already ships are labeled **EXISTING**; the 4 new recommendations are labeled **NEW**.

---

### 1. Bold Editorial · **EXISTING**

**What it is:** Full-bleed photo, bottom gradient scrim, bold left-aligned headline sitting on the scrim. The LinkedIn workhorse — Justin Welsh's default.

**When to use:** Thought leadership, business insights, frameworks with photography. The safest default for LinkedIn and for photography-rich Instagram.

**Platform fit:** LinkedIn (primary) · Instagram (secondary) · TikTok (weak)

**Specs:**
- `textAlign: left`, `textPosition: bottom`
- `scrimType: bottom_gradient`, `scrimOpacity: 0.75`, `scrimCoverage: 0.55`
- `headlineSizeRatio: 0.055` (≈60pt at 1080w), `bodySizeRatio: 0.03`
- `headlineWeight: bold`, `bodyWeight: normal`
- `margin: 0.08`

**Typography:** Inter Bold headline / Inter Regular body. Black or near-black type; scrim gradient from 0% → 75% black, bottom-up.

**Reference:** @justinwelsh, Justin Welsh's LinkedIn carousels.

---

### 2. Minimal Center · **EXISTING**

**What it is:** Full-bleed photo with a light full-slide overlay (40% black), centered headline and body. Elegant, restrained, premium.

**When to use:** Quotes, statements of intent, cover slides, brand moments. When you want the image to breathe.

**Platform fit:** Instagram (primary) · LinkedIn (secondary)

**Specs:**
- `textAlign: center`, `textPosition: center`
- `scrimType: full_overlay`, `scrimOpacity: 0.4`, `scrimCoverage: 1.0`
- `headlineSizeRatio: 0.05`, `bodySizeRatio: 0.028`
- `headlineWeight: bold`, `bodyWeight: normal`
- `margin: 0.12`

**Typography:** Space Grotesk 700 / Space Grotesk 400, or Inter Bold / Inter Regular.

**Reference:** @jayalvarrez, minimalist travel/editorial accounts.

---

### 3. Dark Cinematic · **EXISTING**

**What it is:** Heavy dark bottom gradient (85% at 65% coverage), dramatic large left-aligned headline. The "movie poster" treatment.

**When to use:** Storytelling, POV content, cinematic photography, high-drama narrative carousels.

**Platform fit:** Instagram (primary) · TikTok (strong) · LinkedIn (when visual-heavy)

**Specs:**
- `textAlign: left`, `textPosition: bottom`
- `scrimType: bottom_gradient`, `scrimOpacity: 0.85`, `scrimCoverage: 0.65`
- `headlineSizeRatio: 0.06` (bigger than Bold Editorial)
- `bodySizeRatio: 0.032`
- `margin: 0.07`

**Typography:** Bebas Neue or Anton for cinematic display; Inter Bold for safer. Near-white text.

**Reference:** @humansofny (Brandon Stanton), film-still Instagram accounts.

---

### 4. Magazine · **EXISTING**

**What it is:** Italic centered headline over a medium full-slide overlay. Fashion magazine feel — the italic carries the "editorial" signal.

**When to use:** Fashion, lifestyle, wellness, creator-economy thought pieces, premium quote cards.

**Platform fit:** Instagram (primary) · TikTok (aesthetic edit niches) · LinkedIn (creative industries only)

**Specs:**
- `textAlign: center`, `textPosition: center`
- `scrimType: full_overlay`, `scrimOpacity: 0.5`, `scrimCoverage: 1.0`
- `headlineSizeRatio: 0.048`, `bodySizeRatio: 0.026`
- `headlineWeight: bold`, `headlineStyle: italic`, `bodyWeight: normal`
- `margin: 0.10`

**Typography:** Playfair Display Italic / Inter Regular, or Fraunces Italic / Söhne.

**Reference:** @iamkelseyford, @jennakutcher, fashion editorial accounts.

---

### 5. Clean Bottom Bar · **EXISTING**

**What it is:** Solid dark bar (88% opacity) across bottom 35% of slide, clean left-aligned text. Tight, news-ticker feel.

**When to use:** News, announcements, data summaries, informational carousels, lower-third caption style.

**Platform fit:** LinkedIn (strong) · Instagram · TikTok (news/sports)

**Specs:**
- `textAlign: left`, `textPosition: bottom`
- `scrimType: solid_bar`, `scrimOpacity: 0.88`, `scrimCoverage: 0.35`
- `headlineSizeRatio: 0.042`, `bodySizeRatio: 0.026`
- `margin: 0.06`

**Typography:** Inter Bold / Inter Regular. White text on near-black bar.

**Reference:** News publishers, documentary-style LinkedIn accounts.

---

### 6. Top Headline · **EXISTING**

**What it is:** Top gradient scrim (70% at 45% coverage), image dominates the bottom 55%. Flips the default. Useful when the photo has critical subject matter in the lower half.

**When to use:** Portrait-forward content, before/after where the "before" is visual, product photography where the product sits lower in frame.

**Platform fit:** Instagram (primary) · LinkedIn

**Specs:**
- `textAlign: left`, `textPosition: top`
- `scrimType: top_gradient`, `scrimOpacity: 0.7`, `scrimCoverage: 0.45`
- `headlineSizeRatio: 0.048`, `bodySizeRatio: 0.028`
- `margin: 0.08`

**Typography:** Same as Bold Editorial. Inter Bold / Inter Regular.

---

### 7. Text Only (Quote Card) · **EXISTING**

**What it is:** No photo — solid dark ground (95% overlay), centered text fills the frame. The quote card. High contrast, high density.

**When to use:** Standalone quotes, pattern-break middle slides, manifesto statements, the opening line of a POV story.

**Platform fit:** All three platforms (near-universal)

**Specs:**
- `textAlign: center`, `textPosition: center`
- `scrimType: full_overlay`, `scrimOpacity: 0.95`, `scrimCoverage: 1.0`
- `headlineSizeRatio: 0.055`, `bodySizeRatio: 0.03`
- `margin: 0.10`

**Typography:** Inter Bold or Playfair Display for headline. Consider adding an oversized opening quotation mark glyph (200pt+) as a decorative accent above or behind the text.

**Reference:** @garyvee, @visualizevalue (Jack Butcher).

---

### 8. Side Strip · **EXISTING**

**What it is:** Dark vertical strip covering left 55% of slide, text vertically centered within it. Asymmetric, editorial, modern.

**When to use:** Framework explanations, multi-step lists, pairing text with supporting imagery on the right.

**Platform fit:** LinkedIn · Instagram · TikTok (rare — too wide for 9:16 without adaptation)

**Specs:**
- `textAlign: left`, `textPosition: center`
- `scrimType: left_strip`, `scrimOpacity: 0.82`, `scrimCoverage: 0.55`
- `headlineSizeRatio: 0.045`, `bodySizeRatio: 0.026`
- `margin: 0.06`

**TikTok adaptation:** Invert to a top strip (55% coverage, top half) since 9:16 is too narrow for a left strip to read.

**Typography:** Manrope ExtraBold / Manrope Regular.

---

### 9. Oversized Stat · **NEW**

**What it is:** Single massive numeral (200–400pt, 20–40% of slide height) centered or top-left, with a 1–2 line caption underneath. Data storytelling in its purest form.

**When to use:** Business/finance/data carousels, performance reports, "the number that surprised me" slide patterns, newsjacking a statistic.

**Platform fit:** LinkedIn (primary) · Instagram · TikTok (works at scale)

**Specs:**
- `textAlign: center`, `textPosition: center`
- `scrimType: full_overlay`, `scrimOpacity: 0.9`, `scrimCoverage: 1.0`
- `headlineSizeRatio: 0.30` (the huge numeral — dramatically larger than other templates)
- `bodySizeRatio: 0.028`
- `headlineWeight: black` (800–900)
- `margin: 0.10`
- **New field:** `numeralAccent: true` — render the number in the deck's accent color

**Typography:** Inter Black or Neue Haas Grotesk Display at 800+. Number in accent color, caption in neutral dark/light.

**Reference:** @matt_gray1 data frameworks; finance/crypto creators.

**Why add:** None of the existing 8 templates handle the "oversized number + caption" pattern — it's currently impossible to render a stat slide at the correct visual weight. Every business-carousel deck needs at least one of these.

---

### 10. Split Duo · **NEW**

**What it is:** 50/50 horizontal split. One half is a solid color block (background with text); other half is the photo. On 9:16 TikTok it becomes a 50/50 vertical split (color top / photo bottom or vice versa).

**When to use:** Framework explanations, comparison slides, before/after where both halves need equal weight, question/answer formats.

**Platform fit:** Instagram (primary) · LinkedIn · TikTok (vertical-split variant)

**Specs:**
- `textAlign: left`, `textPosition: center`
- `scrimType: split_half` (new scrim type — renders one half as solid color, other half as photo)
- `scrimOpacity: 1.0`, `scrimCoverage: 0.5`
- `headlineSizeRatio: 0.055`, `bodySizeRatio: 0.03`
- `margin: 0.08`
- **New field:** `splitOrientation: 'horizontal' | 'vertical'`
- **New field:** `splitSide: 'left' | 'right' | 'top' | 'bottom'` (which half gets the text)

**Typography:** Space Grotesk 800 / Space Grotesk 400. Text lives on the solid half, photo breathes on the other half.

**Reference:** @thefutur, @sahilbloom framework carousels.

**Why add:** Split layouts appeared in every platform's research as a recurring top-3 pattern. Stitch currently fakes this with "side strip" at 55% coverage, but a true 50/50 split with a color block (not a scrim over a photo) looks materially cleaner.

---

### 11. Meme Impact · **NEW**

**What it is:** Impact or Anton font, all-caps, top line + bottom line (classic meme convention), photo sandwiched in the middle. Thick black text stroke for readability on any background. Deliberately low-fi.

**When to use:** TikTok comedy, shitposts, storytimes, post-ironic B2C brand voice, anything where "too polished" would kill the joke.

**Platform fit:** TikTok (primary) · Instagram (comedy/meme accounts) · LinkedIn (almost never — a few B2B comedy accounts like @ltse)

**Specs:**
- `textAlign: center`, `textPosition: top_and_bottom` (new dual-position)
- `scrimType: none` (text sits directly on photo with stroke)
- `scrimOpacity: 0`, `scrimCoverage: 0`
- `headlineSizeRatio: 0.08` (chunky)
- `bodySizeRatio: 0.08` (same size top + bottom — no hierarchy)
- `headlineWeight: black`
- `margin: 0.05`
- **New field:** `textStroke: '4px black'` (required for Impact-style rendering)
- **New field:** `fontFamily: 'Impact'` override

**Typography:** Impact, Anton, or Bebas Neue. White fill, 4–6px black stroke, tight leading (0.9).

**Reference:** @notkenzie, legacy meme page aesthetic, @heyitsjaiden.

**Why add:** TikTok carousel generation currently produces images that look "too designed" for the platform's comedy/storytime formats. The meme-impact format has its own internal logic (top/bottom convention, stroke, deliberate lo-fi) and needs to be a first-class template.

---

### 12. Notes App · **NEW**

**What it is:** iOS Notes-app mimicry. Yellow header bar ("Notes" label, date), cream background with faint ruled lines, SF Pro Text body at 40–60pt, a thin blinking cursor. Looks like a real screenshot.

**When to use:** TikTok confessionals, journal entries, "things I wish I knew" listicles, apology posts, raw-feeling personal content. The format signals "this is real, not marketing."

**Platform fit:** TikTok (primary) · Instagram (wellness/mental-health niches)

**Specs:**
- `textAlign: left`, `textPosition: top` (text starts near top like a real note)
- `scrimType: app_ui` (new — renders the Notes app chrome: header, rule lines, cursor)
- `scrimOpacity: 1.0`, `scrimCoverage: 1.0`
- `headlineSizeRatio: 0.05`, `bodySizeRatio: 0.04` (small gap between headline and body — closer to a real note's flow)
- `headlineWeight: semibold` (600, not bold — Notes app uses 600)
- `margin: 0.08`
- **New fields:** `appUiVariant: 'notes_ios' | 'imessage' | 'tweet'` · `appUiColorScheme: 'light' | 'dark'`

**Typography:** SF Pro Text / SF Pro Display (must be exact — any other sans-serif breaks the illusion). System-UI fallback acceptable.

**Reference:** @airalexandra, @thathappyreader, any "Notes dump" TikTok trend.

**Why add:** Screenshot-mimicry is the single highest-virality TikTok photo carousel format per the research. It's effectively a unique template family (Notes / iMessage / Tweet / Reddit variants). Adding it unlocks a whole TikTok content niche Stitch currently can't serve.

---

## Implementation Notes for Stitch

### Schema extensions needed

The 4 new templates require a handful of new fields on the `layout` object:

```js
layout: {
  // existing fields unchanged
  ...,

  // for #9 Oversized Stat
  numeralAccent: true,           // render headline in accent color

  // for #10 Split Duo
  splitOrientation: 'horizontal' | 'vertical',
  splitSide: 'left' | 'right' | 'top' | 'bottom',

  // for #11 Meme Impact
  textStroke: '4px #000000',
  textPositionMode: 'top_and_bottom',  // new position mode
  fontFamilyOverride: 'Impact',

  // for #12 Notes App (et al.)
  appUiVariant: 'notes_ios' | 'imessage' | 'tweet' | null,
  appUiColorScheme: 'light' | 'dark',
}
```

New `scrimType` values: `split_half`, `app_ui`, `none`.

### Backend compositor changes

Both Satori (`composeSlideSatori.js`) and the legacy Sharp compositor need handlers for:

- `split_half` → render a filled rectangle covering 50% + photo on the other 50%, using `splitOrientation` + `splitSide` to place them.
- `app_ui` → draw the platform chrome (header bar, rule lines, cursor) as a pre-composed layer before text.
- `text_stroke` → pass a stroke style into Satori's text rendering (Satori supports `textStroke` in CSS).
- `text_position: top_and_bottom` → render two text blocks at opposite ends of the frame.

### Font-loading implications

- Impact is Windows-only; Anton is a solid free Google Fonts substitute and should be the Stitch default for "meme-impact" template.
- SF Pro Text is Apple-proprietary; use **Inter** at weight 600 with tight letter-spacing as a fallback for the Notes app template. Real SF Pro licensing requires Apple developer agreement.
- All other fonts in the research (Inter, Playfair, DM Serif, Fraunces, Manrope, Space Grotesk, Bebas Neue, Anton, Caveat) are Google Fonts and already available.

### Platform-default mapping

Recommended defaults when the user picks a platform without choosing a template:

- **LinkedIn** → `bold_editorial` (1:1 or 4:5)
- **Instagram** → `bold_editorial` (4:5)
- **TikTok** → `dark_cinematic` (9:16) — the cinematic scrim works well for most photo content at full-bleed

### Slide-count defaults

Current Stitch `generate-content.js` adjusts slide count per platform. Recommended values aligned with this research:

- LinkedIn: **10** (range 8–12)
- Instagram: **8** (range 7–10)
- TikTok: **9** (range 6–12)

### Progress indicator (new feature)

Recommend adding a `showProgressBar: boolean` option on the carousel (not the template) that renders a thin 2–4px top bar growing left-to-right as the user swipes. Per the research, this is a cheap, near-universally-adopted engagement hack in 2025–2026. Implementation: a simple overlay at compose time, bar fill ratio = slide-index / total-slides, colored in the deck's accent.

### Template ↔ platform fit matrix

| Template           | LinkedIn | Instagram | TikTok |
|--------------------|:--------:|:---------:|:------:|
| Bold Editorial     | ★★★      | ★★        | ★      |
| Minimal Center     | ★★       | ★★★       | ★★     |
| Dark Cinematic     | ★★       | ★★★       | ★★★    |
| Magazine           | ★        | ★★★       | ★★     |
| Clean Bottom Bar   | ★★★      | ★★        | ★★     |
| Top Headline       | ★★       | ★★★       | ★★     |
| Text Only          | ★★★      | ★★★       | ★★★    |
| Side Strip         | ★★★      | ★★        | ★      |
| Oversized Stat     | ★★★      | ★★        | ★★     |
| Split Duo          | ★★       | ★★★       | ★★     |
| Meme Impact        | ★        | ★★        | ★★★    |
| Notes App          | ★        | ★★        | ★★★    |

Use this matrix to auto-suggest templates when the user picks a platform. In multi-platform generation (one carousel → N platforms), pick the best-fit template per platform rather than forcing a single choice across all three.

---

## Quick-Reference Cheat Sheet

**Default aspect by platform:** LinkedIn 4:5 · Instagram 4:5 · TikTok 9:16
**Default slide count:** LinkedIn 10 · Instagram 8 · TikTok 9
**Default typography:** Inter Bold headline + Inter Regular body (universal starting point)
**Default scrim:** `bottom_gradient` at 0.75 opacity, 0.55 coverage
**Default accent:** one color only, applied to numerals and CTA
**Default CTA slide:** "Save this" / "Share with a friend" / "Follow for more" — now convention on all three platforms
**Default progress indicator:** thin top bar, accent color, show by default
**Default pattern-break:** invert palette on slide 6–7 for decks ≥ 8 slides
**Default bookend:** cover and final CTA share layout DNA

---

## Sources

**LinkedIn**
- AuthoredUp 2024–2025 LinkedIn carousel engagement benchmarks
- Taplio 2025 carousel performance studies
- Supergrow LinkedIn carousel template analysis
- LinkedIn document post official specs (help.linkedin.com)
- Justin Welsh, "The LinkedIn Playbook" and public carousel archive
- Jasmin Alic carousel teardowns
- Matt Gray Founder OS archive
- Canva LinkedIn Carousel template category

**Instagram**
- Socialinsider Instagram Benchmarks Report 2024
- Later.com "Instagram Carousel Best Practices 2025"
- Hootsuite Social Trends Report 2025
- Meta for Creators aspect-ratio documentation
- Buffer "Instagram Carousel Drop-off Analysis 2024"
- Instagram Help Center (20-slide cap documentation)
- Planoly Carousel Engagement Study 2024

**TikTok**
- TikTok Creator Portal Photo Mode specifications
- TikTok Business Center aspect-ratio guidelines
- Later.com "TikTok Photo Mode Guide 2025"
- Buffer "TikTok Carousel Strategy" 2025 update
- Hootsuite TikTok trends report Q4 2025
- Social Media Examiner Photo Mode creator interviews
- Vox / The Verge TikTok Photo Mode algorithmic lift coverage 2024–2025

**Referenced creators** (directly observed, March–April 2026):
Justin Welsh · Jasmin Alic · Matt Gray · Dickie Bush · Sahil Bloom · Amelia Sordell · Chris Do (The Futur) · Ali Abdaal · Kelsey Ford · Jenna Kutcher · Brandon Stanton (Humans of NY) · Jay Alvarrez · Jack Butcher (Visualize Value) · Gary Vaynerchuk · Emma Chamberlain · Air Alexandra · Kenzie Elizabeth · Jaiden Animations

---

*Research compiled April 2026. Aspect-ratio defaults and slide-count caps current as of publication — revisit quarterly as platforms update.*
