# Social Post Composition Guide

> **Audience:** an LLM agent (e.g. Claude Opus / Sonnet) that produces structured
> post plans which are then handed to a deterministic compositor for rendering.
>
> **Purpose:** give the agent everything it needs — voice, anatomy, typography,
> color, content budgets, hard rules, and complete copy-paste plan JSONs — so
> that every plan it emits renders correctly in the design system defined by
> `Social Post Templates.html` and the production templates in `handoff/`.
>
> **How to use:** load this entire file as context. When asked to compose a
> post, follow the decision framework in §2, look up the relevant cell in the
> tables, and emit a plan JSON that matches the worked example for the
> closest matching (language × format) cell in §11.
>
> **Source of truth:** if this file contradicts itself, the JSON examples in
> §11 win. If a rule isn't in this file, fall back to the
> "When in doubt" rules in §12.

---

## 1. The four design languages

The system supports exactly four design languages. They are not interchangeable
and they are not blendable. Pick one per post.

| ID | Voice | Reference brands | Best for |
|---|---|---|---|
| `brutalist` | Confident, loud, no-apology | Off-White · Balenciaga · Helmut Lang · The Face | Shock claims, contrarian takes, manifestos, punch-in-the-face hooks |
| `quietEditorial` | Restrained, considered, premium | Apartamento · Cereal · Kinfolk · The New Yorker | Craft stories, slow brands, "we don't need to shout", luxury |
| `duotoneEditorial` | Cinematic, emotional, photo-led | Apple Music editorial · Aperture · Bloomberg Green | Human stories, atmosphere, brand mood, founder narratives |
| `magazineCoverPortrait` | Authoritative, curated, "this matters" | Vogue · Harper's Bazaar · The Atlantic | Industry takes, position pieces, important announcements |

Each language has a **fixed identity** — a small set of moves it always makes
and a set it never makes. Violating identity is the most common failure mode.

---

## 2. Decision framework

Work top-down. Each step uses the result of the previous one.

### Step 1 — Pick the language

If `brief.design_language_id` is set: use it. Done.

If `brief.tone` is set:
- `shock` → `brutalist`
- `authority` → `magazineCoverPortrait`
- `restraint` → `quietEditorial`
- `emotional` → `duotoneEditorial`
- `conversational` → `quietEditorial` (default), or `brutalist` if topic is contrarian

If `brief.tone === 'auto'`:
- Topic mentions a hard claim, surprise stat, or contrarian position → `brutalist`
- Topic is a story, a named person, or atmosphere/feeling → `duotoneEditorial`
- Topic is a measured opinion, industry take, or year-in-review → `magazineCoverPortrait`
- Topic is craft / quiet product reveal / "we made this" → `quietEditorial`

If `brief.variations > 1`: return DIFFERENT languages across variations.
Aim for 3–4 distinct languages across 4 variations slots, never 4 of the same
unless `design_language_id` pins one.

### Step 2 — Pick the marker word

Read the headline (or write one if not pinned). The marker word is the
**single word** in that headline that the highlight band/color sits behind.

Rules:
- Single word, never a phrase.
- The word that, if removed, would gut the headline.
- Often a number, a brand-loaded noun, or a verb-of-impact.
- Never an article (the, a), never a conjunction (and, but).
- **Must exist as a substring of `content.headline` (case-insensitive).** If
  it doesn't, the template won't render the band — silently. This is the
  single most common bug: planner emits a marker word that doesn't appear
  in the final headline copy.

### Step 3 — Pick the ground colour

See §6 (Color rules). Different languages have different legal grounds:
- `brutalist` → `colors.shadow` (default), `colors.paper`, or `colors.primary`
- `quietEditorial` → `colors.paper` (locked, no other choice)
- `duotoneEditorial` → `colors.shadow` or `colors.primary` (the duotone DARK tone)
- `magazineCoverPortrait` → `colors.paper` (locked)

The ground choice goes in `plan.image_treatment.background_flood_color`.

### Step 4 — Pick `image_treatment.style`

- If brand has no image library AND no `brief.image_url` → `image_free`.
- `brutalist` with image → `muted_documentary` (heavy desaturation; type dominates).
- `duotoneEditorial` with image → `duotone_map`.
- `quietEditorial` and `magazineCoverPortrait` → **always** `image_free`. They never carry photos.
- `duotoneEditorial` with NO image available → reroute to a different language. Duotone fails without an image.

### Step 5 — Set typography

Look up §5 (Typography table) for the (language × block × format) cell. Use
the values listed. If the headline is long (>50 chars), bias to the LOW end
of the size_canvas_ratio range. Never go above the listed max.

### Step 6 — Validate budgets

Before emitting, check §4 (Content budgets). If headline exceeds the budget
for (language × role × format), do one of:
- Shorten the headline.
- Lower size_canvas_ratio one tier (which raises the budget).
- Reroute to a different language with a higher budget for that block.

Don't emit a plan that exceeds budget hoping the compositor will fix it. The
compositor's auto-fit is a safety net; treating it as the contract is the
single biggest source of broken layouts.

### Step 7 — For carousels: theme + cards

See §10 (Carousel rules).

### Step 8 — Re-read before emitting

Final pre-flight checklist:
- [ ] Marker word actually exists in headline (case-insensitive substring)
- [ ] Headline char count ≤ §4 budget for this cell
- [ ] Body present only on quiet or magazine
- [ ] image_url present iff style ≠ image_free
- [ ] Ground color is legal for this language
- [ ] All size_canvas_ratio values within §5 ranges
- [ ] No magazine + top-right page_counter (carousels only)
- [ ] CTA only on `role: cta` cards (carousels)

---

## 3. Per-language anatomy

What every language has, in spatial order from top to bottom.

### 3.1 brutalist

```
┌──────────────────────────────────────────┐
│ [logo]                  0427 · FYI       │  ← top chrome row (~5.5% pad)
│                                          │
│                                          │
│  EYEBROW · ONE LINE                      │  ← optional eyebrow
│                                          │
│  HEADLINE WORD WORD                      │  ← centred vertical, full bleed h-pad
│  [WORD] WORD WORD                        │     ALL CAPS, weight 900
│                                          │
│                                          │
│ ─────────────────────────────────────    │  ← hairline rule above bottom chrome
│ A DISPATCH                  brand.com    │  ← bottom chrome row
└──────────────────────────────────────────┘
```

- **Top-right chip:** 4-digit serial · category code (e.g. `0427 · FYI`). Mono.
- **Bottom-left chip:** strategy slug, ALL CAPS (e.g. `A DISPATCH`).
- **Bottom-right chip:** brand domain, lowercase (e.g. `acme.com`).
- **Eyebrow:** ALL CAPS, ui_sans, very small, opacity 0.75. Optional.
- **Headline:** ALL CAPS, display_sans weight 900, letter-spacing -0.04em, line-height 0.88. Centred vertically.
- **No body copy.** Brutalist is post-mode (headline only).
- **Logo:** top-left default, white on dark grounds, black on paper.

### 3.2 quietEditorial

```
┌──────────────────────────────────────────┐
│ [logo]              FIELD NOTES · NO. 06 │  ← top chrome
│                                          │
│  Eyebrow · One line                      │
│                                          │
│  Sentence-case display serif headline    │  ← upper-third, 8% size_ratio
│  with one word in colour.                │     line-height 1.05
│                                          │
│  Optional body copy in serif, ~30–80     │  ← lower-third, smaller serif
│  words, single paragraph, no bullets.    │     max_width ~78%
│  Generous leading.                       │
│                                          │
│ ─────────────────────────────────────    │
│ A FIELD NOTE              brand.com      │
└──────────────────────────────────────────┘
```

- **Eyebrow:** ALL CAPS small, often a numbered slug (`01 / THE COUNT`).
- **Headline:** Sentence case, display_serif weight 400 (or 700 for emphasis). Sits in upper-third.
- **Body:** display_serif weight 400, generous line-height (1.4), max-width ~78% canvas. Sits below headline, separate optical block.
- **Marker:** prefer `color_only` over `highlight_band`. Band is too loud here.
- **Ground:** locked to `colors.paper`. Never rotates.
- **No image.** Always `image_free`.

### 3.3 duotoneEditorial

```
┌──────────────────────────────────────────┐
│ [logo]              FROM THE SERIES      │
│                                          │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ ░ DUOTONE PHOTO FILLS THE WHOLE CANVAS ░ │  ← image layer
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│                                          │
│ ▓▓▓▓▓ scrim from bottom up ▓▓▓▓▓▓▓▓▓    │  ← gradient_wash overlay
│  Eyebrow · One line                      │
│  Headline word [INVERT]                  │  ← bottom-anchored
│  Word word.                              │
│                                          │
│ A PORTRAIT                  brand.com    │
└──────────────────────────────────────────┘
```

- **Image:** full-bleed duotone, mapped to `colors.shadow` (or `primary`) → `colors.paper`.
- **Scrim:** gradient wash from bottom up, ~70% opacity at bottom, transparent by 50% mark.
- **Headline:** **bottom-anchored**, display_sans weight 800. Often shorter than other languages because the image carries half the message.
- **Marker:** `highlight_band` OR `duotone_invert` (the language-only treatment that flips the marker word to the opposite duotone tone).
- **Body:** rare. ≤30 words if present.
- **Required:** `image_url` MUST be set.

### 3.4 magazineCoverPortrait

```
┌──────────────────────────────────────────┐
│ Acme · Dispatch              VOL 04      │  ← masthead row
│                              NO. 12      │
│ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━     │  ← masthead rule (2px solid)
│                                          │
│                                          │
│  EYEBROW · COVER LINE                    │
│                                          │
│  COVER LINE WITH                         │  ← centred vertical
│  ONE [MARKER] WORD                       │     display_serif weight 900
│                                          │
│  Optional dek/strapline body copy in     │  ← below headline if present
│  smaller serif. 1–2 sentences.           │
│                                          │
│ ─────────────────────────────────────    │
│ APR · 2026                  brand.com    │
└──────────────────────────────────────────┘
```

- **Masthead:** wordmark (display_serif weight 900) on left, issue meta on right (mono small caps), 2px solid rule below the row.
- **Headline:** display_serif, weight 900, often ALL CAPS for cover-line style or sentence-case for editorial style.
- **Body:** common. Acts as dek/strapline. Quiet-style serif, single paragraph.
- **Marker:** `highlight_band` at editorial height (~35%, the template handles).
- **Ground:** locked to `colors.paper`. Never rotates.
- **No image.** Always `image_free`.
- **Carousel-critical rule:** `page_counter.position` MUST be `bottom-right`. Top-right collides with the masthead chip and fails validation.

---

## 4. Content budgets

These are pragmatic, conservative limits. Stay within them and the layout
won't break. Going over relies on the compositor's auto-shrink and looks bad.

Format key:
- `4x5` = 1080×1350 (Instagram feed / Facebook feed)
- `1x1` = 1080×1080 (Instagram square / LinkedIn)
- `9x16` = 1080×1920 (Stories / Reels / TikTok)
- `1.91x1` = 1200×628 (LinkedIn landscape / X / link cards)
- `carousel-cover`, `carousel-interior`, `carousel-cta` = 1080×1350 carousel cards

### 4.1 brutalist

| Block | 4x5 | 1x1 | 9x16 | 1.91x1 | car-cover | car-interior | car-cta |
|---|---|---|---|---|---|---|---|
| `eyebrow.text` (chars) | 36 | 32 | 36 | 28 | 36 | 24 | 24 |
| `headline.text` (chars) | 60 | 50 | 70 | 40 | 55 | 40 | 35 |
| `headline.text` (words) | 10 | 8 | 12 | 7 | 9 | 7 | 6 |
| `body.text` | not allowed | not allowed | not allowed | not allowed | not allowed | not allowed | not allowed |
| `cta.text` (chars) | n/a | n/a | n/a | n/a | n/a | n/a | 24 |
| `strategy` (chars) | 24 | 24 | 24 | 20 | 24 | 24 | 24 |

### 4.2 quietEditorial

| Block | 4x5 | 1x1 | 9x16 | 1.91x1 | car-cover | car-interior | car-cta |
|---|---|---|---|---|---|---|---|
| `eyebrow.text` (chars) | 32 | 28 | 32 | 28 | 32 | 28 | 24 |
| `headline.text` (chars) | 95 | 80 | 110 | 70 | 90 | 75 | 60 |
| `headline.text` (words) | 16 | 13 | 18 | 12 | 15 | 13 | 10 |
| `body.text` (chars) | 320 | 260 | 380 | 200 | 280 | 280 | 0 |
| `body.text` (words) | 60 | 48 | 70 | 38 | 52 | 52 | 0 |
| `cta.text` (chars) | n/a | n/a | n/a | n/a | n/a | n/a | 28 |

### 4.3 duotoneEditorial

| Block | 4x5 | 1x1 | 9x16 | 1.91x1 | car-cover | car-interior | car-cta |
|---|---|---|---|---|---|---|---|
| `eyebrow.text` (chars) | 32 | 28 | 32 | 24 | 32 | 24 | 24 |
| `headline.text` (chars) | 50 | 42 | 60 | 36 | 48 | 36 | 32 |
| `headline.text` (words) | 9 | 7 | 11 | 6 | 8 | 6 | 5 |
| `body.text` (chars) | 140 | 110 | 160 | 80 | 120 | 100 | 0 |
| `body.text` (words) | 28 | 22 | 30 | 16 | 24 | 20 | 0 |
| `cta.text` (chars) | n/a | n/a | n/a | n/a | n/a | n/a | 24 |

### 4.4 magazineCoverPortrait

| Block | 4x5 | 1x1 | 9x16 | 1.91x1 | car-cover | car-interior | car-cta |
|---|---|---|---|---|---|---|---|
| `eyebrow.text` (chars) | 36 | 32 | 36 | 28 | 36 | 28 | 24 |
| `headline.text` (chars) | 75 | 65 | 90 | 55 | 70 | 60 | 50 |
| `headline.text` (words) | 13 | 11 | 15 | 9 | 12 | 10 | 8 |
| `body.text` (chars) | 220 | 180 | 260 | 140 | 200 | 200 | 0 |
| `body.text` (words) | 42 | 34 | 48 | 26 | 38 | 38 | 0 |
| `cta.text` (chars) | n/a | n/a | n/a | n/a | n/a | n/a | 28 |
| `wordmark.text` (chars) | 22 | 22 | 22 | 18 | 22 | 22 | 22 |

### 4.5 Universal limits (every language)

- `emphasis_runs[].word` — 1–18 chars. Multi-word emphasis allowed but renders less cleanly; prefer single words.
- `emphasis_runs.length` — max 1 for brutalist + duotone, max 2 for quiet, max 1 for magazine. The first run is "the marker"; subsequent runs are bold/italic stress only.
- `logo.size_canvas_ratio` — 0.025–0.10. Default 0.05.

---

## 5. Typography table

Per (language × block × format), the production values. Use these as
defaults; adjust size_canvas_ratio DOWN within range when copy is long,
never up.

### 5.1 brutalist

| Block | Font family | Weight | Letter-spacing | Line-height | Transform | size_canvas_ratio (4x5/1x1/9x16/1.91x1) |
|---|---|---|---|---|---|---|
| eyebrow | ui_sans | 700 | 0.22em | 1.0 | uppercase | 0.014 / 0.014 / 0.013 / 0.020 |
| headline | display_sans | 900 | -0.04em | 0.88 | uppercase | 0.115 / 0.105 / 0.130 / 0.085 |
| chrome (mono) | mono | 400 | 0.18em | 1.0 | uppercase | 0.011 / 0.011 / 0.010 / 0.016 |

### 5.2 quietEditorial

| Block | Font family | Weight | Letter-spacing | Line-height | Transform | size_canvas_ratio (4x5/1x1/9x16/1.91x1) |
|---|---|---|---|---|---|---|
| eyebrow | ui_sans | 600 | 0.22em | 1.0 | uppercase | 0.013 / 0.013 / 0.012 / 0.018 |
| headline | display_serif | 400 | -0.02em | 1.05 | none | 0.078 / 0.072 / 0.085 / 0.060 |
| body | display_serif | 400 | 0em | 1.4 | none | 0.024 / 0.022 / 0.028 / 0.020 |
| chrome (mono) | mono | 400 | 0.14em | 1.0 | uppercase | 0.011 / 0.011 / 0.010 / 0.016 |

### 5.3 duotoneEditorial

| Block | Font family | Weight | Letter-spacing | Line-height | Transform | size_canvas_ratio (4x5/1x1/9x16/1.91x1) |
|---|---|---|---|---|---|---|
| eyebrow | ui_sans | 700 | 0.22em | 1.0 | uppercase | 0.013 / 0.013 / 0.012 / 0.018 |
| headline | display_sans | 800 | -0.03em | 0.95 | none | 0.105 / 0.095 / 0.120 / 0.080 |
| body | display_sans | 500 | -0.01em | 1.3 | none | 0.022 / 0.020 / 0.024 / 0.018 |
| chrome (mono) | mono | 400 | 0.14em | 1.0 | uppercase | 0.011 / 0.011 / 0.010 / 0.016 |

### 5.4 magazineCoverPortrait

| Block | Font family | Weight | Letter-spacing | Line-height | Transform | size_canvas_ratio (4x5/1x1/9x16/1.91x1) |
|---|---|---|---|---|---|---|
| wordmark | display_serif | 900 | -0.03em | 1.0 | none | 0.040 / 0.040 / 0.038 / 0.050 |
| issue meta (mono) | mono | 400 | 0.18em | 1.3 | uppercase | 0.011 / 0.011 / 0.010 / 0.014 |
| eyebrow | ui_sans | 600 | 0.22em | 1.0 | uppercase | 0.013 / 0.013 / 0.012 / 0.018 |
| headline | display_serif | 900 | -0.02em | 0.95 | uppercase OR none | 0.085 / 0.080 / 0.095 / 0.070 |
| body (dek) | display_serif | 400 | 0em | 1.4 | none | 0.022 / 0.020 / 0.024 / 0.018 |
| strap (mono) | mono | 400 | 0.14em | 1.0 | uppercase | 0.011 / 0.011 / 0.010 / 0.016 |

### 5.5 Family substitution

The compositor only loads two physical fonts. Map agent-emitted family names:

| Schema family | Renders as | Use for |
|---|---|---|
| `display_sans` | Inter (weights 800, 900) | Brutalist + duotone display |
| `display_serif` | Playfair Display (400, 700, 900) | Quiet + magazine display, magazine wordmark |
| `ui_sans` | Inter (600, 700) | Eyebrows |
| `mono` | system mono (`ui-monospace, SFMono-Regular, Menlo, monospace`) | All chrome rows |

Never emit `Archivo`, `Fraunces`, `Helvetica`, etc. — they won't load.

---

## 6. Color rules

### 6.1 Legal grounds per language

Set in `plan.image_treatment.background_flood_color`.

| Language | Legal grounds | Default | Notes |
|---|---|---|---|
| brutalist | `colors.shadow`, `colors.paper`, `colors.primary` | `colors.shadow` | Three variants: ink_ground (default), paper_ground, accent_ground (rare — only when brand colour is the message) |
| quietEditorial | `colors.paper` ONLY | `colors.paper` | Locked. No exceptions. |
| duotoneEditorial | `colors.shadow`, `colors.primary` | `colors.shadow` | This is the duotone DARK tone. Image maps from this to `colors.paper`. |
| magazineCoverPortrait | `colors.paper` ONLY | `colors.paper` | Locked. No exceptions. |

### 6.2 Marker color

Default to `colors.primary` on shadow grounds, `colors.primary` on paper
grounds, `colors.paper` on primary grounds. Override with `emphasis_runs[].band_color`
only if the brand has a documented marker-color preference.

### 6.3 Logo filter

The compositor applies a filter to monochrome the logo SVG.

| Ground luma | Filter | Result |
|---|---|---|
| Dark (luma < 140) | `brightness(0) invert(1)` | White logo |
| Light (luma ≥ 140) | `brightness(0)` | Black logo |
| Accent (`colors.primary`) | Pick whichever of paper/ink gives ≥4.5:1 contrast against the flood | Best-contrast |

Agents don't need to set this — compositor handles it. But know that it
happens, so don't worry that the brand logo's source colours match the post.

### 6.4 Scrim / overlay (duotone only)

`gradient_wash.enabled: true` is required for duotone. Default config:

```json
"gradient_wash": {
  "enabled": true,
  "direction": "bottom",
  "color": "<same as background_flood_color>",
  "opacity": 0.7
}
```

The scrim makes bottom-anchored type readable against any duotone photo.

---

## 7. Marker / highlight rules

The "highlight" is the visual thread across the entire family. One marker
per headline. It is the most important visual decision after language pick.

### 7.1 Treatment per language

| Treatment | brutalist | quiet | duotone | magazine |
|---|---|---|---|---|
| `highlight_band` | **default** | acceptable, but loud | **acceptable** | **default** |
| `color_only` | not used | **default** | not used | acceptable |
| `italic` | not used | acceptable for stress (run #2) | not used | acceptable for stress |
| `bold` | not used | acceptable for stress | not used | not used |
| `duotone_invert` | not used | not used | **acceptable, language-only** | not used |

### 7.2 Marker word selection

Within a headline, pick the word that:

1. Carries the most semantic weight (the noun or number that IS the message)
2. Is short (1–10 chars renders cleanest; up to 18 ok)
3. Is NOT an article, conjunction, preposition, or pronoun
4. Exists as a substring of the final headline text (verify before emitting)

Examples:
- "A $400 policy. A $40,000 surprise." → marker = `$40,000`
- "What we learned from a year of saying no." → marker = `no`
- "The case for covering the gap." → marker = `gap`
- "Maya. Day 412." → marker = `412`

### 7.3 Band height per language

The compositor sets these. Agent doesn't emit. Listed for awareness:

| Language | Band height (% of cap height) |
|---|---|
| brutalist | 45% |
| quiet | 30% |
| duotone | 45% |
| magazine | 35% |

---

## 8. Per-format placement rules

Different formats change layout discipline, not the language identity.

### 8.1 4x5 (1080×1350) — Instagram feed default

- Canvas pad: ~5.5% of min dimension = 60px.
- Safe insets: soft. Standard layout fits inside platform chrome.
- Headline lives in vertical center for brutalist/duotone (bottom-anchored), upper-third for quiet/magazine.
- This is the most-tested format. Use the §5 size_ratios as listed.

### 8.2 1x1 (1080×1080)

- Canvas pad: 60px.
- Headlines run shorter than 4x5 (less vertical room). Drop headline char budget ~15%.
- Body copy on quiet/magazine sits tighter; reduce body size_ratio to bottom of range.

### 8.3 9x16 (1080×1920) — Stories / Reels / TikTok

- Canvas pad: ~5.5% of min dim = 60px (still based on width).
- **Hard safe insets:** top 220px (camera/profile pill), bottom 380px (caption + reaction UI on TikTok). Logo and chrome stay within these. Headline can occupy the visible middle band.
- More vertical space → higher size_ratios listed in §5.
- Use the appropriate `layout.variant`:
  - `story_duotone_hook` — duotone full-bleed image, bottom-third headline+scrim
  - `story_brutalist` — flood ground, big centered headline
  - `story_tiktok` — extra-bottom-padded so the caption tray doesn't crop the headline

### 8.4 1.91x1 (1200×628) — LinkedIn / X / link cards

- Canvas pad: ~5.5% of min dim = 35px.
- **Tight format.** Headlines must be short. Drop headline char budget ~30% from 4x5.
- Use the appropriate `layout.variant`:
  - `land_editorial_50` — quiet/magazine, half-width text column, half negative space
  - `land_scrim_left` — duotone with photo, scrim on left, headline left-anchored
  - `land_brutalist_wide` — brutalist with even more aggressive type tracking

### 8.5 Carousel 4:5 × N

See §10.

---

## 9. Logo positioning

`plan.logo`:

```json
{
  "render": true,
  "position": "top-left | top-right | bottom-left | bottom-right",
  "size_canvas_ratio": 0.05
}
```

Defaults per language:

| Language | Default position |
|---|---|
| brutalist | top-left |
| quietEditorial | top-left |
| duotoneEditorial | top-left |
| magazineCoverPortrait | NOT rendered (the masthead IS the brand mark). Set `render: false` or omit. |

Move only if the image (duotone) has a face/subject in the default corner —
then move the logo to the opposite top corner.

---

## 10. Carousel rules

### 10.1 Top-level

A carousel is a **PlanSetV2**, not a PlanV2. It has a `carousel_theme`
applied to all cards plus an array of card plans.

### 10.2 Roles

| Role | Count | Job |
|---|---|---|
| `cover` | exactly 1, always index 0 | Hook. Make someone swipe. |
| `interior` | 1–8 | Substance. One idea per card. |
| `cta` | 0 or 1, always last | Ask. The conversion moment. |

Sequence rules:
- `cards[0].role === 'cover'`
- Last card is `interior` or `cta`, never `cover`
- Exactly one cover card
- At most one CTA card
- `card.index` matches array position (0-indexed)

### 10.3 Continuity mechanisms (the soul of carousel design)

Four locks that make N cards feel like one thing.

**Page counter (mandatory unless explicitly off):**
Every card renders `{index+1} / {total}` in the same position, same mono
font, same opacity. Default position `bottom-right`.

**Running footer (optional):**
When `carousel_theme.campaign_slug` is set, every card renders a hairline-
ruled mono footer with `CAMPAIGN_SLUG · BRAND.COM`.

**Palette lock:**
`carousel_theme.palette_lock.marker_color` is THE band colour for every card.
If cover marker is clay, interior 3's marker is also clay. One colour thread.

**Headline-size lock:**
`carousel_theme.headline_size_canvas_ratio` is the per-set ceiling/floor
for headline type size across ALL cards. Locks rhythm.

### 10.4 Ground rotation (brutalist + duotone only)

Quiet and magazine NEVER rotate — single ground IS the identity.

Brutalist and duotone may rotate via `palette_lock.ground_rotation: [colors...]`.
Interior card N reads `ground_rotation[(N-1) % len]`. Cover and CTA always
use `ground_primary`.

Example for brutalist 5-card:
```json
"ground_rotation": ["#1a1614", "#fafaf7", "#1a1614", "#ec4899"]
// cover: ground_primary
// interior 1: shadow (rotation[0])
// interior 2: paper (rotation[1])
// interior 3: shadow (rotation[2])
// cta: ground_primary
```

### 10.5 Hard rule: magazine + counter position

`magazineCoverPortrait` carousels **MUST** use `page_counter.position: 'bottom-right'`.
Top-right collides with the masthead. Schema rejects otherwise.

### 10.6 Card-specific anatomy

**Cover card:**
- Hook-sized headline (push to high end of range)
- No body
- Optional swipe hint glyph (`→`) bottom-right corner

**Interior card:**
- One idea per card
- Headline + body + index mark (top-right, mono)
- Brutalist may carry an image; duotone always does; quiet + magazine never

**CTA card:**
- Short prompt (≤60 chars), smaller than cover headline
- CTA text as a button shape (`colors.primary` background)
- Brand signoff row (wordmark + URL) below the button
- No swipe hint

---

## 11. Worked examples — complete plan JSONs

This section is the agent's **copy-paste pattern library.** Every cell of
(language × format) has one fully populated plan JSON. To compose a new post,
find the closest matching cell, copy the structure, and replace the content.

### 11.1 brutalist × 4x5 (1080×1350)

> Use when: shock claim, contrarian hook, single-frame Instagram feed post.

```json
{
  "language": "brutalist",
  "format": "instagram_feed_4x5",
  "strategy": "a dispatch",
  "content": {
    "headline": "A $400 policy. A $40,000 surprise.",
    "body": "",
    "eyebrow": "SOMETHING YOU SHOULD KNOW"
  },
  "typography": {
    "eyebrow": {
      "text": "SOMETHING YOU SHOULD KNOW",
      "font_family": "ui_sans", "weight": 700, "letter_spacing": "0.22em",
      "line_height": 1.0, "size_canvas_ratio": 0.014, "transform": "uppercase",
      "emphasis_runs": []
    },
    "headline": {
      "text": "A $400 policy. A $40,000 surprise.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.115, "transform": "uppercase",
      "emphasis_runs": [{ "word": "$40,000", "treatment": "highlight_band" }]
    }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.2 brutalist × 1x1 (1080×1080)

> Use when: square format, Instagram legacy / LinkedIn / X.

```json
{
  "language": "brutalist", "format": "instagram_feed_1x1", "strategy": "a dispatch",
  "content": {
    "headline": "Diversification is a confession.",
    "body": "",
    "eyebrow": "FIELD NOTE 04"
  },
  "typography": {
    "eyebrow": { "text": "FIELD NOTE 04", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.014,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Diversification is a confession.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.105, "transform": "uppercase",
      "emphasis_runs": [{ "word": "confession", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.3 brutalist × 9x16 (1080×1920) — Stories / Reels / TikTok

> Use when: vertical full-screen, stories/reels/tiktok with `layout.variant: 'story_brutalist'`.

```json
{
  "language": "brutalist", "format": "story_9x16", "strategy": "a dispatch",
  "content": {
    "headline": "Most insurance covers 80%. The other 20% is the part that bankrupts you.",
    "body": "",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Most insurance covers 80%. The other 20% is the part that bankrupts you.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.130, "transform": "uppercase",
      "emphasis_runs": [{ "word": "20%", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "story_brutalist" }
}
```

### 11.4 brutalist × 1.91x1 (1200×628) — LinkedIn / X

> Use when: tight landscape format. Headline must be short.

```json
{
  "language": "brutalist", "format": "linkedin_landscape", "strategy": "a dispatch",
  "content": {
    "headline": "The gap will bankrupt you.",
    "body": "",
    "eyebrow": "DISPATCH 04"
  },
  "typography": {
    "eyebrow": { "text": "DISPATCH 04", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.020,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The gap will bankrupt you.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.085, "transform": "uppercase",
      "emphasis_runs": [{ "word": "bankrupt", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "land_brutalist_wide" }
}
```

### 11.5 brutalist × carousel-cover

> Use when: first card of a brutalist carousel. Hook-only.

```json
{
  "role": "cover", "index": 0,
  "language": "brutalist", "format": "instagram_carousel_4x5", "strategy": "a dispatch",
  "content": {
    "headline": "Insurance is a contract written in your enemy's language.",
    "body": "",
    "eyebrow": "FIVE THINGS YOU WEREN'T TOLD"
  },
  "typography": {
    "eyebrow": { "text": "FIVE THINGS YOU WEREN'T TOLD", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.014,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Insurance is a contract written in your enemy's language.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.110, "transform": "uppercase",
      "emphasis_runs": [{ "word": "enemy's", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.6 brutalist × carousel-interior

> Use when: middle card of a brutalist carousel. One idea, one stat.

```json
{
  "role": "interior", "index": 2,
  "language": "brutalist", "format": "instagram_carousel_4x5", "strategy": "a dispatch",
  "content": {
    "headline": "1 in 4 claims are denied first try.",
    "body": "",
    "eyebrow": "02 · THE DENIAL RATE"
  },
  "typography": {
    "eyebrow": { "text": "02 · THE DENIAL RATE", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.014,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "1 in 4 claims are denied first try.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.110, "transform": "uppercase",
      "emphasis_runs": [{ "word": "denied", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.7 brutalist × carousel-cta

> Use when: last card of a brutalist carousel with a CTA.

```json
{
  "role": "cta", "index": 5,
  "language": "brutalist", "format": "instagram_carousel_4x5", "strategy": "a dispatch",
  "content": {
    "headline": "Read the fine print yourself.",
    "body": "",
    "cta": "Get the audit checklist",
    "eyebrow": "TAKE THE NEXT STEP"
  },
  "typography": {
    "eyebrow": { "text": "TAKE THE NEXT STEP", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.014,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Read the fine print yourself.",
      "font_family": "display_sans", "weight": 900, "letter_spacing": "-0.04em",
      "line_height": 0.88, "size_canvas_ratio": 0.090, "transform": "uppercase",
      "emphasis_runs": [{ "word": "yourself", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#1a1614" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.8 quietEditorial × 4x5

> Use when: craft story, slow-brand reveal, editorial voice. Body included.

```json
{
  "language": "quietEditorial", "format": "instagram_feed_4x5", "strategy": "a field note",
  "content": {
    "headline": "What we learned from a year of saying no.",
    "body": "Three were from brands we admire. One was a six-figure retainer. Each one taught us where the edges of the studio actually are — which is more than any case study could.",
    "eyebrow": "FIELD NOTES · NO. 06"
  },
  "typography": {
    "eyebrow": { "text": "FIELD NOTES · NO. 06", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "What we learned from a year of saying no.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.078, "transform": "none",
      "emphasis_runs": [{ "word": "no", "treatment": "color_only" }] },
    "body": { "text": "Three were from brands we admire. One was a six-figure retainer. Each one taught us where the edges of the studio actually are — which is more than any case study could.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.024, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.9 quietEditorial × 1x1

```json
{
  "language": "quietEditorial", "format": "instagram_feed_1x1", "strategy": "a field note",
  "content": {
    "headline": "On the value of being slow.",
    "body": "We took eleven weeks to ship a button. The button is now used a million times a day. We have no regrets about the eleven weeks.",
    "eyebrow": "ON CRAFT · NO. 02"
  },
  "typography": {
    "eyebrow": { "text": "ON CRAFT · NO. 02", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "On the value of being slow.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.072, "transform": "none",
      "emphasis_runs": [{ "word": "slow", "treatment": "color_only" }] },
    "body": { "text": "We took eleven weeks to ship a button. The button is now used a million times a day. We have no regrets about the eleven weeks.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.022, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.10 quietEditorial × 9x16

```json
{
  "language": "quietEditorial", "format": "story_9x16", "strategy": "a field note",
  "content": {
    "headline": "A small observation about how studios choose work.",
    "body": "Every brief we said yes to had one thing in common: the client could describe what we'd be making before we got on the call. The ones we said no to all started with 'we don't really know yet'. There's a lesson in there.",
    "eyebrow": "FIELD NOTES"
  },
  "typography": {
    "eyebrow": { "text": "FIELD NOTES", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.012,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "A small observation about how studios choose work.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.085, "transform": "none",
      "emphasis_runs": [{ "word": "choose", "treatment": "color_only" }] },
    "body": { "text": "Every brief we said yes to had one thing in common: the client could describe what we'd be making before we got on the call. The ones we said no to all started with 'we don't really know yet'. There's a lesson in there.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.028, "transform": "none",
      "max_width_canvas_ratio": 0.85, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.11 quietEditorial × 1.91x1

```json
{
  "language": "quietEditorial", "format": "linkedin_landscape", "strategy": "a field note",
  "content": {
    "headline": "We turned down forty-two briefs this year.",
    "body": "Each one taught us where the edges of the studio actually are.",
    "eyebrow": "FIELD NOTES · 06"
  },
  "typography": {
    "eyebrow": { "text": "FIELD NOTES · 06", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.018,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "We turned down forty-two briefs this year.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.060, "transform": "none",
      "emphasis_runs": [{ "word": "forty-two", "treatment": "color_only" }] },
    "body": { "text": "Each one taught us where the edges of the studio actually are.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.020, "transform": "none",
      "max_width_canvas_ratio": 0.6, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "land_editorial_50" }
}
```

### 11.12 quietEditorial × carousel-cover

```json
{
  "role": "cover", "index": 0,
  "language": "quietEditorial", "format": "instagram_carousel_4x5", "strategy": "a field note",
  "content": {
    "headline": "What we learned from a year of saying no.",
    "body": "",
    "eyebrow": "FIELD NOTES · NO. 06"
  },
  "typography": {
    "eyebrow": { "text": "FIELD NOTES · NO. 06", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "What we learned from a year of saying no.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.078, "transform": "none",
      "emphasis_runs": [{ "word": "no", "treatment": "color_only" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.13 quietEditorial × carousel-interior

```json
{
  "role": "interior", "index": 1,
  "language": "quietEditorial", "format": "instagram_carousel_4x5", "strategy": "a field note",
  "content": {
    "headline": "We turned down forty-two briefs.",
    "body": "Three were from brands we admire. One was a six-figure retainer. Each one taught us where the edges of the studio actually are — which is more than any case study could.",
    "eyebrow": "01 / THE COUNT"
  },
  "typography": {
    "eyebrow": { "text": "01 / THE COUNT", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "We turned down forty-two briefs.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.078, "transform": "none",
      "emphasis_runs": [{ "word": "forty-two", "treatment": "color_only" }] },
    "body": { "text": "Three were from brands we admire. One was a six-figure retainer. Each one taught us where the edges of the studio actually are — which is more than any case study could.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.024, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.14 quietEditorial × carousel-cta

```json
{
  "role": "cta", "index": 3,
  "language": "quietEditorial", "format": "instagram_carousel_4x5", "strategy": "a field note",
  "content": {
    "headline": "Have a brief that's already clear?",
    "body": "",
    "cta": "Start a conversation",
    "eyebrow": "GET IN TOUCH"
  },
  "typography": {
    "eyebrow": { "text": "GET IN TOUCH", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Have a brief that's already clear?",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "-0.02em",
      "line_height": 1.05, "size_canvas_ratio": 0.062, "transform": "none",
      "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.15 duotoneEditorial × 4x5

> Use when: photo-led emotional post. Image required.

```json
{
  "language": "duotoneEditorial", "format": "instagram_feed_4x5", "strategy": "a portrait",
  "content": {
    "headline": "Maya. Day 412.",
    "body": "",
    "eyebrow": "FROM THE FOUNDERS SERIES"
  },
  "typography": {
    "eyebrow": { "text": "FROM THE FOUNDERS SERIES", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Maya. Day 412.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.105, "transform": "none",
      "emphasis_runs": [{ "word": "412", "treatment": "duotone_invert" }] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.7 }
  },
  "image_url": "https://example.com/founders/maya-412.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.16 duotoneEditorial × 1x1

```json
{
  "language": "duotoneEditorial", "format": "instagram_feed_1x1", "strategy": "a portrait",
  "content": {
    "headline": "Quiet rooms. Loud work.",
    "body": "",
    "eyebrow": "INSIDE THE STUDIO"
  },
  "typography": {
    "eyebrow": { "text": "INSIDE THE STUDIO", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Quiet rooms. Loud work.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.095, "transform": "none",
      "emphasis_runs": [{ "word": "Loud", "treatment": "duotone_invert" }] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.7 }
  },
  "image_url": "https://example.com/studio.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.17 duotoneEditorial × 9x16

```json
{
  "language": "duotoneEditorial", "format": "story_9x16", "strategy": "a portrait",
  "content": {
    "headline": "Maya. Day 412.",
    "body": "",
    "eyebrow": "FROM THE FOUNDERS SERIES"
  },
  "typography": {
    "eyebrow": { "text": "FROM THE FOUNDERS SERIES", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.012,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Maya. Day 412.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.120, "transform": "none",
      "emphasis_runs": [{ "word": "412", "treatment": "duotone_invert" }] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.7 }
  },
  "image_url": "https://example.com/founders/maya-412.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "story_duotone_hook" }
}
```

### 11.18 duotoneEditorial × 1.91x1

```json
{
  "language": "duotoneEditorial", "format": "linkedin_landscape", "strategy": "a portrait",
  "content": {
    "headline": "Day 412.",
    "body": "",
    "eyebrow": "FOUNDERS SERIES"
  },
  "typography": {
    "eyebrow": { "text": "FOUNDERS SERIES", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.018,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Day 412.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.080, "transform": "none",
      "emphasis_runs": [{ "word": "412", "treatment": "duotone_invert" }] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "left", "color": "#1a1614", "opacity": 0.75 }
  },
  "image_url": "https://example.com/founders/maya-412.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "land_scrim_left" }
}
```

### 11.19 duotoneEditorial × carousel-cover

```json
{
  "role": "cover", "index": 0,
  "language": "duotoneEditorial", "format": "instagram_carousel_4x5", "strategy": "a portrait",
  "content": {
    "headline": "Five founders. Five rooms.",
    "body": "",
    "eyebrow": "FOUNDERS SERIES · VOL 02"
  },
  "typography": {
    "eyebrow": { "text": "FOUNDERS SERIES · VOL 02", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Five founders. Five rooms.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.105, "transform": "none",
      "emphasis_runs": [{ "word": "Five", "treatment": "duotone_invert" }] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.7 }
  },
  "image_url": "https://example.com/founders/cover.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.20 duotoneEditorial × carousel-interior

```json
{
  "role": "interior", "index": 1,
  "language": "duotoneEditorial", "format": "instagram_carousel_4x5", "strategy": "a portrait",
  "content": {
    "headline": "Maya. Day 412.",
    "body": "Twelve months in. The kitchen still doubles as a meeting room.",
    "eyebrow": "01 · THE KITCHEN"
  },
  "typography": {
    "eyebrow": { "text": "01 · THE KITCHEN", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Maya. Day 412.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.095, "transform": "none",
      "emphasis_runs": [{ "word": "412", "treatment": "duotone_invert" }] },
    "body": { "text": "Twelve months in. The kitchen still doubles as a meeting room.",
      "font_family": "display_sans", "weight": 500, "letter_spacing": "-0.01em",
      "line_height": 1.3, "size_canvas_ratio": 0.022, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.75 }
  },
  "image_url": "https://example.com/founders/maya-412.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.21 duotoneEditorial × carousel-cta

```json
{
  "role": "cta", "index": 5,
  "language": "duotoneEditorial", "format": "instagram_carousel_4x5", "strategy": "a portrait",
  "content": {
    "headline": "Read all five stories.",
    "body": "",
    "cta": "Read the series",
    "eyebrow": "FOUNDERS SERIES"
  },
  "typography": {
    "eyebrow": { "text": "FOUNDERS SERIES", "font_family": "ui_sans", "weight": 700,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Read all five stories.",
      "font_family": "display_sans", "weight": 800, "letter_spacing": "-0.03em",
      "line_height": 0.95, "size_canvas_ratio": 0.080, "transform": "none",
      "emphasis_runs": [] }
  },
  "image_treatment": {
    "style": "duotone_map", "background_flood_color": "#1a1614",
    "gradient_wash": { "enabled": true, "direction": "bottom", "color": "#1a1614", "opacity": 0.85 }
  },
  "image_url": "https://example.com/founders/cover.jpg",
  "logo": { "render": true, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.22 magazineCoverPortrait × 4x5

> Use when: authoritative position piece, "this matters" framing.

```json
{
  "language": "magazineCoverPortrait", "format": "instagram_feed_4x5", "strategy": "the dispatch",
  "content": {
    "headline": "The case for covering the gap.",
    "body": "Most policies stop at 80%. The 20% they don't cover is the part that ends careers, drains savings, and ends marriages. Here is why we built ours differently.",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The case for covering the gap.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.085, "transform": "none",
      "emphasis_runs": [{ "word": "gap", "treatment": "highlight_band" }] },
    "body": { "text": "Most policies stop at 80%. The 20% they don't cover is the part that ends careers, drains savings, and ends marriages. Here is why we built ours differently.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.022, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.23 magazineCoverPortrait × 1x1

```json
{
  "language": "magazineCoverPortrait", "format": "instagram_feed_1x1", "strategy": "the dispatch",
  "content": {
    "headline": "The end of the 80% policy.",
    "body": "An industry shift, in three observations.",
    "eyebrow": "ON INSURANCE · 04"
  },
  "typography": {
    "eyebrow": { "text": "ON INSURANCE · 04", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The end of the 80% policy.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.080, "transform": "none",
      "emphasis_runs": [{ "word": "end", "treatment": "highlight_band" }] },
    "body": { "text": "An industry shift, in three observations.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.020, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.24 magazineCoverPortrait × 9x16

```json
{
  "language": "magazineCoverPortrait", "format": "story_9x16", "strategy": "the dispatch",
  "content": {
    "headline": "The case for covering the gap.",
    "body": "Most policies stop at 80%. The 20% they don't cover is the part that ends careers, drains savings, and reshapes marriages.",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.012,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The case for covering the gap.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.095, "transform": "none",
      "emphasis_runs": [{ "word": "gap", "treatment": "highlight_band" }] },
    "body": { "text": "Most policies stop at 80%. The 20% they don't cover is the part that ends careers, drains savings, and reshapes marriages.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.024, "transform": "none",
      "max_width_canvas_ratio": 0.85, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.25 magazineCoverPortrait × 1.91x1

```json
{
  "language": "magazineCoverPortrait", "format": "linkedin_landscape", "strategy": "the dispatch",
  "content": {
    "headline": "The end of the 80% policy.",
    "body": "An industry shift, in three observations.",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.018,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The end of the 80% policy.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.070, "transform": "none",
      "emphasis_runs": [{ "word": "end", "treatment": "highlight_band" }] },
    "body": { "text": "An industry shift, in three observations.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.018, "transform": "none",
      "max_width_canvas_ratio": 0.6, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": { "variant": "land_editorial_50" }
}
```

### 11.26 magazineCoverPortrait × carousel-cover

```json
{
  "role": "cover", "index": 0,
  "language": "magazineCoverPortrait", "format": "instagram_carousel_4x5", "strategy": "the dispatch",
  "content": {
    "headline": "The case for covering the gap.",
    "body": "",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "The case for covering the gap.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.085, "transform": "none",
      "emphasis_runs": [{ "word": "gap", "treatment": "highlight_band" }] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.27 magazineCoverPortrait × carousel-interior

```json
{
  "role": "interior", "index": 2,
  "language": "magazineCoverPortrait", "format": "instagram_carousel_4x5", "strategy": "the dispatch",
  "content": {
    "headline": "What '80% coverage' actually means.",
    "body": "It means the catastrophic event is partly paid for. It does not mean the surgery, the rehab, the missed work, or the medical equipment. Those are the part that ends careers.",
    "eyebrow": "02 · THE FINE PRINT"
  },
  "typography": {
    "eyebrow": { "text": "02 · THE FINE PRINT", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "What '80% coverage' actually means.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.075, "transform": "none",
      "emphasis_runs": [{ "word": "actually", "treatment": "highlight_band" }] },
    "body": { "text": "It means the catastrophic event is partly paid for. It does not mean the surgery, the rehab, the missed work, or the medical equipment. Those are the part that ends careers.",
      "font_family": "display_serif", "weight": 400, "letter_spacing": "0em",
      "line_height": 1.4, "size_canvas_ratio": 0.022, "transform": "none",
      "max_width_canvas_ratio": 0.78, "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

### 11.28 magazineCoverPortrait × carousel-cta

```json
{
  "role": "cta", "index": 4,
  "language": "magazineCoverPortrait", "format": "instagram_carousel_4x5", "strategy": "the dispatch",
  "content": {
    "headline": "Read the full report.",
    "body": "",
    "cta": "Get the dispatch",
    "eyebrow": "VOL 04 · NO. 12"
  },
  "typography": {
    "eyebrow": { "text": "VOL 04 · NO. 12", "font_family": "ui_sans", "weight": 600,
      "letter_spacing": "0.22em", "line_height": 1.0, "size_canvas_ratio": 0.013,
      "transform": "uppercase", "emphasis_runs": [] },
    "headline": { "text": "Read the full report.",
      "font_family": "display_serif", "weight": 900, "letter_spacing": "-0.02em",
      "line_height": 0.95, "size_canvas_ratio": 0.065, "transform": "none",
      "emphasis_runs": [] }
  },
  "image_treatment": { "style": "image_free", "background_flood_color": "#fafaf7" },
  "logo": { "render": false, "position": "top-left", "size_canvas_ratio": 0.05 },
  "layout": {}
}
```

---

## 12. Hard "do not" list

Listed by the failure mode it prevents.

| Don't | Why |
|---|---|
| Emit a marker word that doesn't appear in `headline.text` | Compositor silently fails to render the band — looks unmarked |
| Use `magazineCoverPortrait` carousel with `page_counter.position: 'top-right'` | Collides with masthead; schema rejects |
| Use `quietEditorial` or `magazineCoverPortrait` with anything other than `colors.paper` ground | Breaks the locked identity of those languages |
| Use `quietEditorial` or `magazineCoverPortrait` with `image_treatment.style` other than `image_free` | These languages never carry photos |
| Add `body` to a `brutalist` or `duotoneEditorial` plan | Brutalist is post-mode; duotone is photo-led with bottom-anchored type. Body breaks both layouts. |
| Set `palette_lock.ground_rotation` on `quiet` or `magazine` carousels | Their identity IS one ground. Rotation breaks it. Schema rejects. |
| Render `duotoneEditorial` without an `image_url` | Layout depends on the photo. Falls back to dark ground with floating text — bad. |
| Emit fonts other than `display_sans / display_serif / ui_sans / mono` | Compositor only loads Inter + Playfair. Custom families won't render. |
| Use ALL CAPS for `quietEditorial` headlines | Breaks the restraint identity |
| Use lowercase for `brutalist` headlines | Breaks the impact identity |
| Use questions in headlines | Reads as advertising. The system is editorial. |
| Emit `cta.text` on a non-cta card or a non-conversion goal | CTA is reserved for conversion-goal posts and the carousel cta card |
| Move logo to bottom corner | Creates collisions with strap/footer chrome on every language |
| Exceed §4 budgets | Auto-fit will shrink type ugly or clip text — defeats the design system |
| Add more than 1 emphasis run to brutalist/duotone/magazine | Their visual signature is ONE marker. Multiple runs dilute. Quiet allows up to 2 runs (one band, one bold/italic stress). |
| Emit `transform: 'lowercase'` ever | Never used in this design system |

---

## 13. When in doubt

In order of priority:

1. **One marker word, never two** (except quiet, which allows a second stress run).
2. **One language per plan, never blended.** No "brutalist with quiet body copy" — pick one.
3. **Shorter headlines beat longer ones.** When close to the budget, cut a word.
4. **If the brand voice says don't, don't.** Brand voice always wins over language defaults.
5. **Brand colors are sacred.** Don't invent hex codes; use `colors.primary / paper / shadow / accent` references.
6. **Match the closest worked example in §11.** Copy its structure; replace its content. Don't innovate on field shape.
7. **If the language's ground is locked, don't try to unlock it.** Pick a different language instead.
8. **When the brief contains pinned content, never paraphrase it.** Place it, style it, mark it — never rewrite it.
9. **The compositor's auto-fit is a safety net, not the contract.** Always emit within budget.
10. **Output JSON only.** No prose, no markdown fences, no commentary.
