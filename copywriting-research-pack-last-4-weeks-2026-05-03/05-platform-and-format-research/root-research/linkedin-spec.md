# LinkedIn Design Spec — 2026

> Source-of-truth reference for Stitch's LinkedIn compositors (Satori, Sharp, colour templates, font registry). All numbers are either official LinkedIn specs or calibrated from at least two reputable 2025–2026 sources. Where specs are not authoritatively documented, the recommended default is labeled as such with rationale.

---

## Platform overview

LinkedIn is a **B2B, text-first, mobile-dominant** feed. Roughly 60%+ of sessions are mobile ([Source: Stackmatix 2026 Guide, https://www.stackmatix.com/blog/linkedin-single-image-ad]), but the platform's dwell time and professional audience tolerate — and expect — more copy per post than any other social platform (intro text cap is 3000 chars vs. Instagram's 2200, Twitter's 280).

What makes LinkedIn creative distinctive:

1. **Text is the primary creative.** The 3-line intro text above the image does more work than the image itself. The image is a swipe-stopper that earns the read, not the message.
2. **Professional, restrained aesthetic.** Loud colour, meme fonts, stock-photo smile faces read as amateur. High-performing ads use tight grids, confident typography, real people from the company, and **lots of negative space** ([Source: Optmyzr B2B LinkedIn 2026, https://www.optmyzr.com/blog/b2b-linkedin-ads/]).
3. **Heavy platform chrome.** In-feed ads show: avatar circle (48px), company name/sponsored label, intro text (truncated at ~140 chars mobile / ~210 chars desktop), the image, a headline card below the image with a CTA button rendered by LinkedIn — **the headline and CTA in the LinkedIn UI are separate from anything you bake into the image**. Duplicating them in-image is the #1 amateur tell.
4. **Blue is the enemy.** LinkedIn's brand blue (#0A66C2) dominates the chrome. Ads that lean heavily on blue camouflage into the UI. High-performing ads use **orange, green, red, yellow, teal, or deep purple** for accents/CTAs ([Source: Stackmatix Design Best Practices 2026, https://www.stackmatix.com/blog/linkedin-carousel-ads]).
5. **Aspect ratio matters more than resolution.** Portrait 4:5 (1080×1350) occupies the most mobile screen real estate and is now the default "pro" ratio for document posts and carousels. Landscape 1.91:1 is the legacy default for sponsored single-image ads — newer playbooks favour 1:1 or 4:5 ([Source: Usevisuals 2026 Aspect Ratio Guide, https://usevisuals.com/blog/ideal-linkedin-carousel-aspect-ratio-for-mobile]).

---

## Universal LinkedIn conventions

### Typography

**LinkedIn brand typeface (UI + marketing): Source Sans Pro** (all caps "Source Sans 3" in current releases). Used by LinkedIn itself for headlines and display copy. Weights officially restricted to Light → Semibold ([Source: LinkedIn Brand Typography, https://brand.linkedin.com/content/brand/global/en_us/index/visual-identity/typography]).

LinkedIn's web UI renders body text via the system font stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif` — so on macOS/iOS users see SF Pro; on Android, Roboto; on Windows, Segoe UI ([Source: CSS-Tricks system font stack, https://css-tricks.com/snippets/css/system-font-stack/]).

**Fonts that read as "LinkedIn-professional" in 2026** (evidence: pro ads, Stackmatix, Usevisuals):

| Font | Use | Why it works |
|---|---|---|
| **Inter** | Headlines, body | Default modern B2B choice. Geometric, wide apertures, great hinting, free. +22% CTR on mobile vs decorative fonts ([Source: Usevisuals, https://usevisuals.com/blog/best-fonts-for-linkedin-posts]) |
| **Source Sans Pro / Source Sans 3** | Headlines | Matches LinkedIn's own brand; feels native |
| **IBM Plex Sans** | Headlines, body | Editorial, data-dense; reads as "research report" |
| **Helvetica Neue / Neue Haas Grotesk** | Headlines | Classic corporate; timeless but feels dated unless tightly tracked |
| **Söhne** | Premium display | High-end SaaS / fintech; needs paid license |
| **Playfair Display** | Pull-quote, editorial accent only | Use at 60pt+ with high contrast — thin strokes fail at small sizes ([Source: Usevisuals]) |
| **Söhne Mono, JetBrains Mono, IBM Plex Mono** | Code blocks, numbers | Only for data-heavy cards |

**Avoid:** Montserrat (overused/amateur signal in 2026), Poppins (same), Comic Sans/Papyrus/scripts (instant amateur), Impact (meme-y), thin weights below 300 at small sizes (disappears on mobile).

**Weight conventions:**
- Headline: **700 (Bold) or 800 (Extrabold)**. 900 (Black) reads as shouty unless editorial.
- Subhead: **600 (Semibold)**
- Body: **400 (Regular)** or **500 (Medium)** — never below 400 on top of photography.

**Tracking (letter-spacing):**
- Large display headlines (48pt+): **-0.01em to -0.02em** (tight, editorial)
- Mid headlines (24–48pt): **-0.005em** (neutral)
- Body copy (14–20pt): **0 to +0.005em** (open for legibility)
- All-caps labels/eyebrows (10–14pt): **+0.05em to +0.1em** (always track out all-caps)

**Line-height (leading):**
- Headline: **1.05–1.15** (tight, confident)
- Subhead: **1.2**
- Body / long text: **1.35–1.45**

**Max characters per line** (reading-flow minimum before manual break):
- Headline: **~32–45 chars/line**, targeting 2 lines max
- Subhead: **~55 chars/line**
- Body: **60–72 chars/line** — hard upper bound

**Target headline sizes by canvas** (applies to the TEXT BAKED INTO THE IMAGE, not LinkedIn's below-image headline field):

| Canvas | Headline px | Subhead px | Body px | Logo width |
|---|---|---|---|---|
| 1200×627 (1.91:1) | 72–96 | 32–40 | 22–28 | 140–180 |
| 1080×1080 (1:1) | 80–110 | 36–44 | 24–32 | 140–180 |
| 1080×1350 (4:5) | 96–130 | 40–52 | 28–36 | 160–200 |
| 1080×1920 (9:16) | 110–150 | 44–56 | 30–40 | 160–220 |

Rule of thumb: **headline px ≈ canvas height / 12**. Body px ≈ headline px / 3. These ratios hold from mobile (where the image might render at 390px) to desktop (~504px feed container width).

### Color palette norms

**LinkedIn UI colours to avoid as your dominant brand accent:**
- LinkedIn blue: #0A66C2 (primary), #004182 (dark variant)
- LinkedIn greys: #F4F2EE (feed bg), #000000E6 (primary text), #666666 (secondary text)

Using brand blue as your own primary makes the creative vanish into the chrome. Neutral grey near-LinkedIn-greys also flatten ([Source: LinkedIn Advice — Typography and Color, https://www.linkedin.com/advice/3/how-can-you-effectively-use-typography-color-ipvac]).

**High-contrast palettes that pop on LinkedIn** (validated against the feed background #F4F2EE):

- **Warm accent** (orange/red/coral CTA on dark or cream BG): #FF5A1F / #E2373D / #FFB547
- **Energetic green** (mint/emerald CTA): #00C48C / #2DB47A
- **Deep premium** (navy/charcoal BG + cream text): BG #0E1A2F or #1B1B1B, text #FFFFFF or #F5E9D4
- **Editorial cream + black**: BG #F3EBDE, text #111111 (looks like The Atlantic — reads as "serious thought leadership")
- **Chartreuse / acid yellow**: #E4FF4A — high stopping power, pairs with black text

**Max brand-colour coverage of canvas: ~30–40%.** Beyond that the ad reads as a loud banner rather than editorial content. For scene-driven ads (photography + scrim), brand colour is often confined to the CTA pill and a single accent underline.

### Logo placement

**Default:** top-left, 80–120px tall on a 1080-height canvas, with **24–48px margin** from the image edge. Avatar-circle is rendered separately by LinkedIn's UI above the image, so an in-image logo is technically redundant for brand recognition in-feed — but for off-platform saves, screenshots, and the document-carousel case, **keep the logo in the image**.

Alternative positions (all valid):
- **Top-right** (mirrors LinkedIn's chrome, balances an avatar that reads left)
- **Bottom-right** (Morningstar system default for square ads) — but this fights with the scroll-arrow / card corner UI
- **Bottom-left** (Morningstar default for rectangles)

**Sizing:** Morningstar's production system uses a **46px-tall logo in a 1080×1080 canvas** (~4.3% of height) ([Source: Morningstar Design System — LinkedIn Ads, https://design.morningstar.com/systems/marketing/linkedin-ads]). Stitch default: **60–80px tall for 1080-height canvases** (5.5–7.5% of height), bumping higher for 4:5 portrait.

**Treatment:** transparent PNG over a dark/photographic background; use the **monochrome white lockup** when the underlying scene is busy. Avoid logo chips (white rounded box behind the logo) unless the brand system specifically allows — chips read as "stock template" on LinkedIn.

**SVG fidelity:** always composite from SVG source when available (Satori supports this). PNG logos below 400px wide will fringe on retina.

### CTA conventions

**LinkedIn renders its own CTA button.** For sponsored content, it is a **solid pill button** below the image card with LinkedIn-chrome styling (blue text on white, or filled variant depending on placement). The **text is drawn from a fixed dropdown**:

> **Platform CTA options (fixed list):** Apply · Download · View Quote · Learn More · Sign Up · Subscribe · Register · Join · Attend · Request Demo
> ([Source: LinkedIn Single Image Ads Specs, https://business.linkedin.com/advertise/ads/sponsored-content/single-image-ads-specs])

Custom CTA text is **not supported** for sponsored content — only for Message Ads CTA buttons (up to 20 chars) and Lead Gen Forms (up to 20 chars) ([Source: LinkedIn Help — Message Ads, https://www.linkedin.com/help/lms/answer/a425533]).

**In-image CTA rendering (when baking your own button into the creative):**
- **Shape:** solid pill or rounded rectangle. **Border radius ≥ 999px (full pill)** for B2B-modern, or 8–12px for classic. Sharp corners / no-radius reads dated.
- **Padding:** `14–18px vertical × 28–40px horizontal` on a 1080×1080 canvas. Scale proportionally for larger canvases.
- **Minimum tap-target:** 44×44pt iOS / 48×48dp Android → at typical canvas scale, ensure the button is at least **80px tall on a 1080-height canvas** ([Source: WCAG — Success Criterion 2.5.5 Target Size]).
- **Contrast:** CTA text must meet **WCAG AA 4.5:1** against the button fill ([Source: W3C WCAG 1.4.3, https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html]). For brand-colour buttons, always check: e.g. black-on-orange (#FF5A1F) passes at 4.8:1; white-on-orange fails.
- **Relative size to headline:** CTA text ≈ **35–45% of headline font size**. Button width ≈ **content + 2× horizontal padding**; avoid full-bleed CTAs (they read as banners).
- **Colour:** brand primary. **Outlined buttons** (Morningstar convention) work when the background is already coloured — avoids "red vibration" on other colours ([Source: Morningstar Design System]).

**When NOT to bake a CTA into the image:** most sponsored content. The LinkedIn UI shows the button already; an extra in-image CTA doubles up. Bake a CTA in-image only when:
1. The creative will be reshared/saved outside LinkedIn (screenshots, slides).
2. It's a document-carousel final slide.
3. The ad format is one that doesn't render a below-image CTA (Spotlight, Follower, Text Ads).

### Scrim / contrast standards

Scrim = the dark (or light) gradient/solid laid over photography to make overlaid text readable.

**Minimum contrast (WCAG AA):**
- Body text (<18pt regular, <14pt bold): **4.5:1** against effective background ([Source: W3C WCAG 1.4.3])
- Large text (≥18pt regular, ≥14pt bold): **3:1**
- UI components (button outlines, input borders): **3:1** ([Source: W3C WCAG 1.4.11])

**Scrim conventions on LinkedIn:**

| Scrim type | When to use | Default opacity | Coverage |
|---|---|---|---|
| **Linear gradient bottom → top** (black 80% → black 0%) | Headline baked into lower third of photo | bottom 85% → top 0% | 40–55% of canvas height |
| **Linear gradient top → bottom** | Headline top-third, subject bottom | top 75% → bottom 0% | 30–40% |
| **Side-strip (vertical gradient)** | Text on one side, subject other side | 70% at text edge → 0% at midpoint | 45–55% canvas width |
| **Solid full-bleed tint** | Flat editorial / colour-block design | 100% (no photo showing through) | 100% |
| **Soft uniform overlay** (black @ 30–45%) | Busy imagery; text anywhere | 30–45% | 100% — whole image |
| **Colour overlay (duotone)** | Branded editorial | 60–80% brand-colour blend | 100% |

**Drop-shadow conventions:** only use drop-shadow when a scrim is not viable (e.g. headline over a product photo with colour too varied for a gradient). Default: `0 2px 8px rgba(0,0,0,0.5)` for body, `0 4px 16px rgba(0,0,0,0.6)` for headlines. Use sparingly — stacked drop shadows look web-1.0.

**20% text rule:** LinkedIn recommends text cover no more than ~20% of image area ([Source: AdStellar LinkedIn 2026, https://www.adstellar.ai/blog/linkedin-ad-size]). This is guidance, not enforcement (unlike Meta's old 20% rule). Heavy text images still run, but engagement drops.

**Safe zone:** keep critical elements (headline, logo, CTA) inside a **5–8% inset margin** on every side. Feed mobile crops don't apply to single-image ads the way they do to banners, but pinch-zoom preview and document-ad page flipping can clip near-edge elements. Morningstar uses **60px margin on all sides** of a 1080×1080 canvas (~5.5%) ([Source: Morningstar Design System]).

---

## Organic posts

### Single image post — 1200×627 landscape (1.91:1)

**1. Image / scene.** Desktop feed renders at ~504×264; mobile at ~390×204. At that size, faces must be mid-shot or closer, products must be isolated. Long landscape scenes (panoramas) compress to unreadable strips. Works for: data-viz, quote cards, single-subject product photography with strong negative space for a headline overlay.

**2. Text readability.** Gradient scrim bottom-left for headline placement; leave the right third clean for logo / CTA. With the image rendering at 504px wide on desktop, headline must read at an effective ~48–60px at 1200×627 native. Real test: preview at 390×204 mobile size.

**3. Text styling.** Headline: Inter Bold 700 @ **72–84px** on 1200×627 canvas, tracking -0.01em, line-height 1.1. Max 2 lines, ~32 chars/line. Body: 24px regular.

**4. CTA.** Organic post — **do not bake a CTA button into the image**; put the CTA in the post text instead. This is an organic post so no LinkedIn-rendered CTA exists.

**5. Logo.** Top-left or bottom-right, 100–140px wide. Transparent PNG/SVG. Redundant with the avatar-circle in-feed but essential for screenshot/share.

**6. Brand colour.** Scrim tint only, or a single accent line under the headline. Maximum coverage ~25%.

**7. Copy fit.**
- Post body (intro text above image): 3000 chars absolute max; truncation at **~140 chars mobile / ~210 chars desktop** with "…see more" ([Source: Authored Up 2026, https://authoredup.com/blog/linkedin-character-limit]; [Source: Charcounter, https://charactercounter.com/linkedin]).
- **First 2 lines must carry the hook.** Put whitespace + a line break before char ~140 to guarantee a clean cut on mobile.
- No below-image headline/description on organic posts (that's a sponsored-content feature).

**8. Platform chrome.** Avatar 48×48 circle, author name + headline, "• Promoted" label (NONE on organic), post text (truncated), then image, then like/comment/share bar (40–44px bar below the image). Nothing overlays the image itself; no safe-zone cropping in-feed.

**File specs.** JPG/PNG/GIF (non-animated), ≤5 MB. Min 552px wide; target 1200×627 or higher. Keep under 1 MB for fast-loading — sub-second image load correlates with dwell.

### Single image post — 1080×1080 square (1:1)

**1. Image / scene.** Highest-flexibility aspect ratio. Works for portraits (centred or rule-of-thirds right), product shots, quote cards, data cards. The most-seen organic format on LinkedIn.

**2. Text readability.** Same scrim rules. 1080×1080 gives more vertical room for headlines than 1200×627; use it for 2–4 line statements.

**3. Text styling.** Headline: Inter Bold 700 @ **88–104px**, line-height 1.08. Max 3 lines, ~30 chars/line. Body/subhead: 32–40px.

**4. CTA.** Same as 1.91:1 — organic post, no in-image CTA.

**5. Logo.** Top-left at **80×80px** with 48px inset, or bottom-right. Consistent placement across a content series matters more than position choice.

**6. Brand colour.** Can go slightly higher on square (up to ~35% coverage) since the canvas feels more "owned" than a narrow landscape.

**7. Copy fit.** Same post-text rules. 140 mobile / 210 desktop truncation.

**8. Platform chrome.** Same as landscape. Square images render at ~504×504 desktop, ~390×390 mobile — more pixels of visibility than landscape.

**File specs.** JPG/PNG/GIF, ≤5 MB. Min 360×360; target 1080×1080 or 1200×1200.

### Single image post — 1080×1350 portrait (4:5)

**1. Image / scene.** **This is the mobile-optimized format.** Fills 80%+ of the iPhone viewport. Best for: headshots / speaker-profile posts, "visual essay" style graphic posts, announcement posters, 1-up carousel slides repurposed as stand-alone posts.

**2. Text readability.** Vertical canvas fits a strong eyebrow (10–14px) + big headline (~120px) + subhead (~40px) + logo — classic poster composition.

**3. Text styling.** Headline: Inter Black 900 or Bold 700 @ **112–140px**, line-height 1.05, tracking -0.015em. Subhead: 44–56px. Poster-like hierarchy works — emulate magazine covers or Kinfolk-style editorial.

**4. CTA.** Organic — none baked in.

**5. Logo.** Top-left at 100–120px, or centered top at 120–140px for symmetric poster layouts. 48–60px margin.

**6. Brand colour.** Up to 45% canvas coverage is acceptable in portrait — the ratio invites colour-block design.

**7. Copy fit.** Same organic post char limits; the image is the hero.

**8. Platform chrome.** Same. Portrait images display at approximately 504×630 desktop, 390×488 mobile — maximum vertical pixel count in feed.

**File specs.** JPG/PNG, ≤5 MB. Target 1080×1350.

### Single image post — 1080×1920 portrait (9:16)

**LinkedIn does NOT officially support 9:16 for single image posts** — it's listed only under sponsored content (vertical mobile-only) and video. If uploaded as an image, LinkedIn will either crop to 4:5 for feed or letterbox with grey bars. **Avoid 9:16 for image posts — use 4:5 instead.**

### Document post (PDF carousel) — Organic

**File specs ([Source: LinkedIn Document Ads Specs, https://business.linkedin.com/advertise/ads/sponsored-content/document-ads/specs]):**
- Formats: **PDF (recommended), DOC, DOCX, PPT, PPTX** — PDF renders most consistently
- Max file size: **100 MB**
- Max pages: **300** (hard limit) — **recommended 5–15 slides**; engagement drops after slide 10 ([Source: Oktopost 2026, https://www.oktopost.com/blog/linkedin-carousel-pdf-best-practices/])
- Page dimensions accept any of: Letter, Tabloid, Legal, Statement, Executive, Folio, A3, A4, B4, B5 — pages **must be uniformly sized** within the file
- Aspect ratios: vertical, horizontal, or square all permitted
- PDFs must be **flattened** (no multi-layer) and contain no encrypted/secured content

**Recommended carousel dimensions (per 2026 playbooks):**
- **1080×1350 (4:5 portrait)** — BEST for mobile engagement ([Source: Usevisuals, https://usevisuals.com/blog/ideal-linkedin-carousel-aspect-ratio-for-mobile])
- 1080×1080 (1:1) — acceptable, use if you repurpose to Instagram
- 1920×1080 (16:9 landscape) — only for data-heavy content (charts, tables)

**1. Image / scene.** Hook slide (page 1) must stop scroll in <2 sec: bold claim + specific data point + swipe indicator. Body slides alternate **text-heavy ↔ visual-heavy**. Final slide: one-sentence takeaway + CTA + logo + (optional) question to prompt comments ([Source: Oktopost 2026]).

**2. Text readability.** Most amateur LinkedIn carousels fail here. **Minimum body text 24pt** in source design tool (≈32–44px at 1080×1350 render). Anything under 20pt at 1080×1350 is unreadable on mobile ([Source: Stackmatix, https://www.stackmatix.com/blog/linkedin-carousel-ads]).

**3. Text styling.**
- Hook slide headline: Inter Black 900 @ **120–160px**, 2 lines max, huge contrast against BG
- Body slide headline: Bold 700 @ **80–100px**
- Body text: Regular 400 / Medium 500 @ **32–44px**, line-height 1.4, max 60 words per slide ([Source: Oktopost])
- Page numbers: eyebrow-style, 14–18px, tracked +0.1em, in brand colour or muted grey, bottom-right

**4. CTA.** Final slide ONLY. Baked-in pill CTA: brand primary fill, white text, 14–18px vertical / 28–40px horizontal padding, min 80px tall.

**5. Logo.** Every slide, consistent position. Top-left at 80–100px OR bottom-right. Consider a thin 2–3px brand-colour border or top-edge bar for series cohesion.

**6. Brand colour.** Heavy use is appropriate here — document posts are editorial artifacts, not feed interruptions. Colour-block slides between photo slides.

**7. Copy fit.** Organic post intro text (the "caption" above the document): 3000 char max, same 140/210 truncation.

**8. Platform chrome.** Document posts render as a **swipeable preview in feed** (showing ~3 pages worth at 1080px width), with "View" button. In-feed it shows slide 1 at approximately the same dimensions as a single image — optimise slide 1 for feed impact, slides 2+ for full-screen mobile viewing.

---

## Carousel ads (Sponsored carousel — image-card format, separate from Document Ads)

### 1080×1080 square cards — THE ONLY SUPPORTED ASPECT RATIO

**Carousel ads do NOT support 4:5, only 1:1** ([Source: LinkedIn Carousel Ads Specs, https://business.linkedin.com/advertise/ads/sponsored-content/carousel-ads/specs]). This is a common source of confusion because document ads (also called "carousels" colloquially) DO support 4:5.

**File specs:**
- Aspect ratio: **1:1 only** (1080×1080 minimum, 4320×4320 max)
- Format: **JPG or PNG** (no GIF, no video — "Carousel Ads do not support video")
- Max file size per card: **10 MB**
- Cards: **2–10 per carousel**
- Display size in feed: **312×312 px**

**Character limits:**
- Introductory text (above carousel): **255 chars max, 150 recommended** to avoid truncation
- **Per-card headline: 45 chars with landing page destination, 30 chars with Lead Gen Form destination** ([Source: LinkedIn Help, https://www.linkedin.com/help/lms/answer/a423663])
- Ad name (internal): 255 chars
- Destination URL: 2000 chars, must use http:// or https://

**1. Image / scene.** Each card stands alone AND contributes to a narrative. Common patterns: (a) **problem→solution sequence** (card 1 pain point, card 2 reframe, card 3 product, card 4 outcome, card 5 CTA), (b) **numbered listicle** ("5 reasons to…"), (c) **step-by-step** ("here's how to…"). Avoid making each card visually identical — it reads as lazy.

**2. Text readability.** 1080×1080 gets compressed to 312×312 in-feed. Headline baked in-image must read at 312px wide → effective ~20–24px. This means in-image headlines should be 70–100px on the 1080×1080 source. Use full-bleed colour blocks + big type — photography with overlaid text often fails at 312×312.

**3. Text styling.** Hook card: Inter Black 900 @ **96–120px**, 2 lines. Subsequent cards: Bold 700 @ **72–88px**. Body: 32–40px.

**4. CTA.** Only the FINAL card should show an "arrow forward" or "read more" indicator; LinkedIn renders a per-card CTA button below each card automatically, drawn from the same fixed list (Learn More, Apply, etc.). **Do not bake CTAs into cards 1–9** — it doubles up with LinkedIn's UI. Card 10 can have a stronger in-image CTA because it's the terminal card.

**5. Logo.** Small, consistent placement. Cards 1 and N (first and last) may show logo at 80–100px; middle cards can omit it for breathing room, OR place at 60px bottom-right throughout for subtle brand stamp.

**6. Brand colour.** Heavy use works — carousel ads are essentially mini-documents.

**7. Copy fit.** Intro text 150 chars recommended. Per-card headline 45 chars hard (or 30 with Lead Gen). Plan headline before designing.

**8. Platform chrome.** Standard ad chrome: avatar, page name, "Promoted", intro text, then the carousel card row, then per-card headline + LinkedIn-rendered CTA below each card. In-feed card width ~312px; users swipe horizontally.

### 1080×1350 portrait cards

**NOT SUPPORTED for image-based carousel ads.** If you need 4:5, use Document Ads instead (which render as a swipeable doc). Treating carousel-ad and document-ad as interchangeable is a common implementation bug.

### Document ads (sponsored carousel, PDF-based)

All specs identical to organic document post (see above). Additional sponsored-specific:
- Introductory text: **150 chars recommended (600 max)** ([Source: Stackmatix])
- Headline (appears below document): **70 chars max**
- Ad name (internal): 255 chars
- Lead Gen Form integration supported (optional)
- CTA: drawn from same platform CTA list

**Design implication:** sponsored document ads get an in-feed headline card + CTA button (just like single image ads) rendered by LinkedIn, on top of the PDF preview. Don't duplicate that headline inside your slide 1.

---

## Paid ads (Sponsored Content)

### Single image ad — 1200×627 landscape (1.91:1)

**File specs:**
- Dimensions: min 640×360, recommended **1200×628**, max 7680×4320
- Format: **JPG, PNG, or static GIF** (no animation)
- Max size: **5 MB**

**Character limits:**
- Introductory text: **150 chars recommended (truncates to "…see more" around this point; 600 hard max)**
- Headline (below image, LinkedIn-rendered): **70 chars (200 hard max, but always truncates around 70)**
- Description (LinkedIn Audience Network ads only): **70 chars**
- Ad name (internal): 255 chars
- Destination URL: 2000 chars, http:// or https:// required

**CTA options (platform-rendered dropdown):** Apply · Download · View Quote · Learn More · Sign Up · Subscribe · Register · Join · Attend · Request Demo

**1. Image / scene.** The classic sponsored-content format. Legacy B2B default. Due to the wide aspect ratio, **subjects work best placed rule-of-thirds** with headline on the opposing side. Full-scene photography compressed at 504×264 desktop / 390×204 mobile — faces need to be mid-shot minimum.

**2. Text readability.** If baking a headline into the image: bottom-left scrim + bold headline. But: **LinkedIn renders a headline below the image already**, so duplicating in-image is usually a mistake. Best in-image text: a short value prop hook (3–5 words) + the brand logo, not the full headline.

**3. Text styling.** If baking text: Inter Bold 700 @ **56–72px** on 1200×627, max 2 lines, ~30 chars/line. Scrim opacity 80% at bottom edge fading to 0% at 50% height.

**4. CTA.** Do NOT bake a CTA pill. LinkedIn renders it below. The fixed-list CTA appears as a right-aligned button inside the headline card.

**5. Logo.** Optional. If included, 100–140px top-left with 48–60px inset. Often skipped because the page avatar-circle already brands the ad.

**6. Brand colour.** Low coverage (<25%) — subtle scrim tint, CTA pill only.

**7. Copy fit.** First 2 lines of intro text carry the hook (140 mobile / 210 desktop cutoff). Headline 70 chars. Plan both before writing anything in the image.

**8. Platform chrome.** Avatar 48×48, page name, "Promoted" label above; intro text (2 lines before "see more"); image at 504×264 desktop / 390×204 mobile; **below-image headline card with headline + (optional) description + CTA button**; like/comment/share bar. The below-image card is ~80–100px tall.

### Single image ad — 1080×1080 square (1:1)

Same spec document as 1.91:1 but with square canvas. **LinkedIn recommends 1:1 for "consistent delivery across devices"** ([Source: LinkedIn Single Image Ads Specs]). In 2026 this is arguably the default sponsored-content aspect ratio, displacing 1.91:1.

Key differences from landscape:
- More vertical room → headlines can be 3 lines instead of 2
- In-feed desktop render: 504×504 (bigger pixel area than landscape's 504×264)
- Mobile render: 390×390
- Same below-image headline/CTA card chrome

**Recommended settings:**
- Canvas 1080×1080
- Headline (if baked in-image): Inter Bold 700 @ **88–104px**, 3 lines max, tight tracking
- Logo: top-left 80×80 or bottom-right — pick one, stay consistent
- Scrim: linear gradient bottom 80% → top 0% covering 45% canvas height
- CTA in-image: only if creative will be reshared outside feed

### Single image ad — 1080×1350 portrait (4:5)

**Supported as "Vertical" under LinkedIn's spec**, but with caveats. Vertical Sponsored Content was added to capture mobile-feed dwell time. Only delivers to mobile ([Source: LinkedIn Single Image Ads Specs]).

- Min 360×640, max 2430×4320
- **Three specific recommended resolutions:**
  - 628×1200 (1:1.91 — true vertical)
  - 600×900 (2:3)
  - **720×900 (4:5)** — most commonly used
- Targeting 1080×1350 upscales the 720×900 recommendation; still renders fine

**Design implications:**
- Mobile-only delivery means you can trust iOS/Android rendering pixel-for-pixel
- Headline can be huge — same rules as portrait organic post (112–140px)
- **Most vertical space of any ad format** — use it for narrative / hero product shots
- Same below-image chrome card in mobile feed

### Video ad specs (quick reference)

Not the focus of this doc, but for completeness ([Source: LinkedIn Video Ads Specs, https://business.linkedin.com/advertise/ads/sponsored-content/video-ads/specs]):

- Aspect ratios: **9:16, 1:1, 4:5, 16:9** (0.563 min → 1.778 max ratio)
- Resolutions: 360×640 min (9:16) through 1920×1080 (16:9)
- Duration: **3 sec – 30 min** (15–30 sec optimal)
- Max file: **200 MB**, MP4, 30fps recommended
- Captions: strongly recommended — most users view without sound
- Thumbnail: optional, same aspect ratio as video

### Conversation / Message ads (image-bearing)

**Message Ads** — delivered to LinkedIn Inbox ([Source: LinkedIn Help Message Ads Specs, https://www.linkedin.com/help/lms/answer/a425533]):
- Subject line: **60 chars max**
- Body text: **1,500 chars max**
- In-message hyperlinked text: **70 chars max**
- CTA button text: **20 chars max, custom** (not from fixed list — one of the few places you control CTA wording)
- **Banner image (desktop only):** 300×250 px, JPG or PNG, 2 MB max
- Frequency cap: 1 Message Ad per advertiser per member per 45 days

**Conversation Ads** — interactive multi-branch messages:
- Up to **5 CTA buttons per message**, each ≤25 chars (different follow-up messages or URLs)
- Banner: 300×250 px JPG/PNG, 2 MB, desktop-only
- Subject: 60 chars, body 1,500 chars, same as Message Ads

**Banner design for 300×250:** IAB standard medium rectangle. Treat it like a small display ad — logo, 5–8 word headline, minimal imagery. No CTA button inside banner (CTA lives in the message body). Font ≥14pt for readability.

### Event ads

Pulls image automatically from the LinkedIn Event's cover image ([Source: LinkedIn Event Ads Specs, https://business.linkedin.com/advertise/ads/sponsored-content/event-ads/specs]).

- Event cover image: **4:1 aspect ratio, 1776×444** (from the Event page) — this is the image that will render in the ad
- Introductory text: **600 chars max, 150 recommended**
- Ad name: 255 chars
- No headline field (ad pulls event name)
- URL: LinkedIn Event URL (required)
- CTA: auto-generated "Attend" / "Register"

**Design implications:** because the cover is 4:1, treat it like a letterhead / conference-banner — logo left, event name center, date/location right. Keep critical content centered (±15% inset) because mobile feed may crop sides. Headline in-image should be ~40–60px on a 1776×444 canvas.

### Lead gen ad (image + attached form)

Same image specs as Single Image Ad (1.91:1, 1:1, or 4:5). Key differences:

- **Headline limit drops to 30 chars** (from 70) when destination is a Lead Gen Form ([Source: Veuno, https://www.veuno.com/linkedin-ad-specs-your-guide-for-2026/])
- Lead Gen Form has its own copy fields:
  - Form name (internal): 256 chars
  - Offer headline: **60 chars**
  - Offer detail: **160 chars** (optional)
  - Privacy policy text: 2000 chars (and URL required)
  - CTA button: **20 chars max, custom**
  - Confirmation message: 300 chars
  - Form fields: max 12, **recommended 3–4** for best conversion
  - Custom questions: up to 3, **100 chars each**

**Design implication:** the image advertises the *gated asset*. Make the asset visible — e.g. show a mock PDF cover, show a laptop with the report on screen, show the speaker's headshot for a webinar signup. Generic "Download our guide" with no visual hook performs worst.

### Text ads (desktop only, right-rail)

Ultra-constrained format ([Source: The Brief, https://www.thebrief.ai/blog/linkedin-ad-specifications/]):

- Headline: **25 chars**
- Description: **75 chars**
- Image: **100×100 px**, JPG/PNG, 2 MB max
- Desktop only, displays in right column

**Design implication:** 100×100 is avatar-sized. Use logo or a single graphic element — no room for a scene. High-contrast solid background + white/dark logo.

### Dynamic ads — Follower / Spotlight (desktop only)

Personalised ads that auto-pull the member's profile photo ([Source: LinkedIn Dynamic Ads Spotlight Spec, https://www.linkedin.com/help/lms/answer/a425222]):

- Headline: **50 chars**
- Description: **70 chars**
- CTA: **18 chars** (custom)
- Company logo: **100×100 px**, JPG/PNG, 2 MB
- Optional background image (Spotlight only): **300×250 px**, JPG/PNG, 2 MB
- If background image is included, the ad description and profile photo are suppressed

**Design:** tiny canvas; high-impact logo and single colour background often outperform complex imagery.

---

## Implementation checklist for Stitch

What to parameterize in the compositor, mapped one-to-one to the 8 levers.

### 1. Canvas presets

```
LINKEDIN_CANVAS = {
  organic_landscape:    { w: 1200, h: 627,  aspect: "1.91:1", bleed: 60 },
  organic_square:       { w: 1080, h: 1080, aspect: "1:1",    bleed: 60 },
  organic_portrait:     { w: 1080, h: 1350, aspect: "4:5",    bleed: 72 },
  document_portrait:    { w: 1080, h: 1350, aspect: "4:5",    bleed: 72 },  // carousel PDF
  document_square:      { w: 1080, h: 1080, aspect: "1:1",    bleed: 60 },
  carousel_ad_card:     { w: 1080, h: 1080, aspect: "1:1",    bleed: 72 },  // NOTE: 1:1 only
  sponsored_landscape:  { w: 1200, h: 628,  aspect: "1.91:1", bleed: 60 },
  sponsored_square:     { w: 1080, h: 1080, aspect: "1:1",    bleed: 60 },
  sponsored_portrait:   { w: 1080, h: 1350, aspect: "4:5",    bleed: 72 },  // mobile-only
  event_banner:         { w: 1776, h: 444,  aspect: "4:1",    bleed: 60 },
  message_banner:       { w: 300,  h: 250,  aspect: "6:5",    bleed: 16 },
  spotlight_bg:         { w: 300,  h: 250,  aspect: "6:5",    bleed: 16 },
  text_ad:              { w: 100,  h: 100,  aspect: "1:1",    bleed: 8 },
  dynamic_logo:         { w: 100,  h: 100,  aspect: "1:1",    bleed: 0 },
}
```

`bleed` = inset for safe zone. All critical content (logo, headline, CTA) must sit within `(bleed, bleed)` to `(w-bleed, h-bleed)`.

### 2. Typography tokens

```
LINKEDIN_TYPOGRAPHY = {
  font_stack: {
    primary:   ["Inter", "Source Sans Pro", "Helvetica Neue", "Arial", "sans-serif"],
    editorial: ["IBM Plex Sans", "Inter", "Helvetica Neue", "sans-serif"],
    display:   ["Inter", "Source Sans Pro", "sans-serif"],  // for Black / 900 weight
  },
  weights: {
    headline: 700,   // fallback 800 if font supports
    display:  900,   // hook / cover slides only
    subhead:  600,
    body:     400,
    eyebrow:  500,
  },
  tracking: {
    display:  -0.015,  // em units
    headline: -0.010,
    subhead:  -0.005,
    body:      0.000,
    eyebrow:   0.080,  // always track out
  },
  leading: {
    display:  1.05,
    headline: 1.10,
    subhead:  1.20,
    body:     1.40,
  },
  // Sizes are canvas-adaptive; formula = canvas_height / divisor
  size_ratio: {
    hook_display: 9,    // 1080/9  = 120px for a 4:5 carousel hook
    headline:     12,   // 1080/12 = 90px
    subhead:      28,   // 1080/28 = 38px
    body:         36,   // 1080/36 = 30px
    eyebrow:      72,   // 1080/72 = 15px
  },
}
```

Headline px = `round(canvas_h / size_ratio.headline)` with min/max clamps per canvas preset (see table in Universal Conventions).

### 3. Scrim presets

```
LINKEDIN_SCRIM = {
  gradient_bottom: {
    direction: "to top",
    stops: [{ pos: 0.0, color: "rgba(0,0,0,0.82)" }, { pos: 0.55, color: "rgba(0,0,0,0)" }],
    coverage_pct: 55,  // vertical coverage
  },
  gradient_top: {
    direction: "to bottom",
    stops: [{ pos: 0.0, color: "rgba(0,0,0,0.75)" }, { pos: 0.40, color: "rgba(0,0,0,0)" }],
    coverage_pct: 40,
  },
  side_left: {
    direction: "to right",
    stops: [{ pos: 0.0, color: "rgba(0,0,0,0.75)" }, { pos: 0.55, color: "rgba(0,0,0,0)" }],
    coverage_pct: 55,
  },
  soft_uniform: {
    fill: "rgba(0,0,0,0.35)",
    coverage_pct: 100,
  },
  duotone_brand: {
    blend_mode: "multiply",
    fill: "{brand_primary}E6",  // 90% opacity of brand color
    coverage_pct: 100,
  },
  solid_flat: {
    fill: "{brand_primary}",
    coverage_pct: 100,
  },
}
```

Validate WCAG contrast **after** scrim is applied: compute effective background colour at the headline's bbox centroid; ensure contrast ≥ 4.5:1 for body (<18pt) or ≥ 3:1 for large (≥18pt). If fail, escalate scrim opacity by +15% and retry.

### 4. CTA button parameters

```
LINKEDIN_CTA = {
  // Used only when baking CTA into image (final carousel card, reshare-optimised creative)
  shape: "pill",               // or "rounded-rect"
  border_radius: 999,          // px; or 12 for rounded-rect
  padding_v: 16,               // px on 1080 canvas, scale proportionally
  padding_h: 32,
  min_height: 80,              // tap-target proxy
  fill: "{brand_primary}",
  text_color: "auto",          // compute from brand_primary for 4.5:1 contrast
  text_weight: 600,
  text_size_ratio_to_headline: 0.40,
  text_tracking: 0.005,
  allowed_text: [
    "Learn More", "Sign Up", "Download", "Get Started", "Register",
    "Apply Now", "View Quote", "Subscribe", "Join", "Attend",
    "Request Demo", "Read Report", "Watch Now"
  ],
  // HARD RULE: never bake CTA into sponsored ad creative EXCEPT:
  //   - final document/carousel card
  //   - creative marked `reshare_optimised: true`
  //   - Spotlight / Text Ad formats (platform doesn't render a below-image CTA)
}
```

### 5. Logo placement

```
LINKEDIN_LOGO = {
  positions: ["top-left", "top-right", "bottom-left", "bottom-right", "top-center"],
  default_position: "top-left",
  size_pct_of_canvas_height: 0.065,   // 6.5% of canvas height
  min_width_px: 60,
  max_width_px: 220,
  margin_px: "{bleed}",                // uses canvas preset's bleed value
  prefer_svg: true,
  prefer_monochrome_white_on_dark_bg: true,
  never_use_logo_chip: true,           // rounded white box behind logo — amateur tell
}
```

### 6. Brand colour governance

```
LINKEDIN_BRAND_COLOR = {
  max_coverage_pct: {
    organic_landscape: 25,
    organic_square:    35,
    organic_portrait:  45,
    document_slide:    60,     // editorial license
    carousel_ad_card:  60,
    sponsored_any:     30,
    event_banner:      40,
  },
  avoid_palettes: [
    "#0A66C2",  // LinkedIn blue — camouflages into chrome
    "#004182",  // LinkedIn dark blue
    "#F4F2EE",  // LinkedIn feed background — invisible border
  ],
  recommended_accent_families: [
    "warm_orange",   // #FF5A1F, #E2373D
    "energetic_green", // #00C48C
    "deep_navy_cream", // BG #0E1A2F + text #F5E9D4
    "editorial_cream_black", // BG #F3EBDE + text #111
    "chartreuse", // #E4FF4A — high stopping power
  ],
}
```

### 7. Copy fit validators

```
LINKEDIN_COPY_LIMITS = {
  organic_post:              { intro_truncate_mobile: 140, intro_truncate_desktop: 210, intro_hard_max: 3000 },
  sponsored_intro_text:      { recommended: 150, hard_max: 600 },
  sponsored_headline:        { recommended: 70,  hard_max: 200 },   // always truncates ~70
  sponsored_description:     { max: 70 },                            // LAN only
  lead_gen_headline:         { max: 30 },                            // drops from 70 when LGF destination
  lead_gen_offer_headline:   { max: 60 },
  lead_gen_offer_detail:     { max: 160 },
  lead_gen_cta:              { max: 20 },  // custom wording
  lead_gen_confirmation:     { max: 300 },
  carousel_intro_text:       { recommended: 150, hard_max: 255 },
  carousel_card_headline:    { landing_page: 45, lead_gen: 30 },
  document_intro_text:       { recommended: 150, hard_max: 600 },
  document_headline:         { max: 70 },
  event_intro_text:          { recommended: 150, hard_max: 600 },
  message_ad_subject:        { max: 60 },
  message_ad_body:           { max: 1500 },
  message_ad_cta:            { max: 20 },  // custom
  conversation_ad_cta:       { max: 25 },  // custom, up to 5 buttons
  spotlight_headline:        { max: 50 },
  spotlight_description:     { max: 70 },
  spotlight_cta:             { max: 18 },  // custom
  text_ad_headline:          { max: 25 },
  text_ad_description:       { max: 75 },
  destination_url:           { max: 2000, require_protocol: ["http://", "https://"] },
}
```

**Validator behaviour:** soft-warn on `recommended` limits (e.g. "intro text > 150 chars will truncate"); hard-reject on `max` limits.

### 8. Platform chrome awareness

```
LINKEDIN_CHROME = {
  // Do NOT bake these elements in-image — LinkedIn's UI renders them
  avoid_baking_when_sponsored: [
    "company_name",          // rendered above image from page
    "sponsored_label",       // rendered automatically
    "profile_avatar",        // rendered above image
    "like_comment_share",    // rendered below image
    "below_image_headline",  // rendered in headline card beneath image
    "below_image_cta_button",// rendered in headline card
  ],
  // DO bake these (reshare-safe)
  safe_to_bake: ["logo", "headline_tl;dr", "data_point", "eyebrow_label"],

  feed_render_sizes: {
    desktop: { container_width: 504, sponsored_card_padding: 16 },
    mobile:  { container_width: 390, sponsored_card_padding: 12 },
  },

  // Safe areas to keep critical elements inside
  edge_inset_pct: 5.5,   // match Morningstar 60px/1080 default
}
```

### 9. Pre-flight validation pipeline

For every rendered LinkedIn creative, run these checks before export:

1. **WCAG contrast:** sample headline/body/CTA text bbox centroids against effective background (post-scrim). Fail: escalate scrim opacity or reject.
2. **Edge bleed:** assert all `[logo, headline, cta, key_subject]` bounding boxes fit inside `(bleed, bleed) → (w-bleed, h-bleed)`.
3. **Tap target:** baked CTAs must have height ≥ `canvas_h × 0.074` (≈80px on 1080-tall canvas).
4. **Text area ratio:** compute total text bbox area / canvas area; warn if > 20%.
5. **Logo fidelity:** require SVG source OR PNG width ≥ canvas_width × 0.15.
6. **Character limits:** enforce per-format caps; surface warnings on intro truncation points.
7. **Font weight floor:** reject headlines below weight 600; reject body below weight 400.
8. **Font size floor on carousels/docs:** body text must be ≥ canvas_h / 45 (24pt at 1080).
9. **Brand colour camouflage:** compute colour distance between brand_primary and LinkedIn blue #0A66C2; if ΔE < 15 in Lab, warn and suggest accent palette.
10. **Aspect ratio match:** validate final output against format spec; reject 4:5 for carousel_ad_card (must be 1:1).
11. **CTA-duplication guard:** if ad format is `sponsored_single_image` and template has `in_image_cta: true`, warn unless `reshare_optimised: true` flag is set.

### 10. Colour templates (existing `composeLinkedInSatori.js` extension)

Add named templates matching the brand-colour palettes documented above:

```
CAROUSEL_STYLE_TEMPLATES = {
  editorial_cream:   { bg: "#F3EBDE", text: "#111111", accent: "#E2373D", scrim: "none" },
  premium_navy:      { bg: "#0E1A2F", text: "#F5E9D4", accent: "#FFB547", scrim: "gradient_bottom" },
  warm_orange_block: { bg: "#FF5A1F", text: "#111111", accent: "#0E1A2F", scrim: "solid_flat" },
  energetic_green:   { bg: "#00C48C", text: "#0A1F14", accent: "#FFFFFF", scrim: "solid_flat" },
  photo_dark_scrim:  { bg: "{photo}",  text: "#FFFFFF", accent: "#FF5A1F", scrim: "gradient_bottom" },
  chartreuse_punch:  { bg: "#E4FF4A", text: "#111111", accent: "#111111", scrim: "none" },
  duotone_brand:     { bg: "{photo}",  text: "#FFFFFF", accent: "{brand}",  scrim: "duotone_brand" },
}
```

---

## Sources

Official LinkedIn:
- [Single Image Ads Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/single-image-ads-specs)
- [Carousel Ads Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/carousel-ads/specs)
- [Document Ads Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/document-ads/specs)
- [Event Ads Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/event-ads/specs)
- [Sponsored Content Ad Specs — Help](https://www.linkedin.com/help/lms/answer/a423663)
- [Message Ads Specifications](https://www.linkedin.com/help/lms/answer/a425533)
- [Spotlight Ads Specifications](https://www.linkedin.com/help/lms/answer/a425222)
- [Lead Gen Forms Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/lead-gen-ads/specs)
- [Video Ads Specifications](https://business.linkedin.com/advertise/ads/sponsored-content/video-ads/specs)
- [LinkedIn Brand Typography](https://brand.linkedin.com/content/brand/global/en_us/index/visual-identity/typography)

Third-party 2026 guides:
- [Stackmatix — Complete 2026 LinkedIn Ad Specs Guide](https://www.stackmatix.com/blog/linkedin-ad-specs-sizes)
- [Stackmatix — LinkedIn Single Image Ad Specs](https://www.stackmatix.com/blog/linkedin-single-image-ad)
- [Stackmatix — LinkedIn Carousel Ads Best Practices](https://www.stackmatix.com/blog/linkedin-carousel-ads)
- [The Brief — LinkedIn Ad Specifications 2026](https://www.thebrief.ai/blog/linkedin-ad-specifications/)
- [Veuno — LinkedIn Ad Specs 2026](https://www.veuno.com/linkedin-ad-specs-your-guide-for-2026/)
- [Oktopost — LinkedIn Carousel PDF Best Practices 2026](https://www.oktopost.com/blog/linkedin-carousel-pdf-best-practices/)
- [Usevisuals — Best Fonts for LinkedIn Posts](https://usevisuals.com/blog/best-fonts-for-linkedin-posts)
- [Usevisuals — Ideal LinkedIn Carousel Aspect Ratio for Mobile](https://usevisuals.com/blog/ideal-linkedin-carousel-aspect-ratio-for-mobile)
- [Hootsuite — Social Media Image Sizes April 2026](https://blog.hootsuite.com/social-media-image-sizes-guide/)
- [AuthoredUp — LinkedIn Character Limits 2026](https://authoredup.com/blog/linkedin-character-limit)
- [Morningstar Design System — LinkedIn Ads](https://design.morningstar.com/systems/marketing/linkedin-ads)
- [Optmyzr — High-Performing B2B LinkedIn Campaigns](https://www.optmyzr.com/blog/b2b-linkedin-ads/)
- [AdStellar — LinkedIn Ad Size Guide 2026](https://www.adstellar.ai/blog/linkedin-ad-size)
- [CreativeOS — LinkedIn Ad Specs Guide 2026](https://creativeos.com/blog/ad-specs/linkedin/)

WCAG / accessibility:
- [W3C WCAG 2.1 — Contrast (Minimum)](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)
- [W3C WCAG 2.0 G18 — 4.5:1 Contrast Technique](https://www.w3.org/TR/WCAG20-TECHS/G18.html)
- [WebAIM — Contrast Checker](https://webaim.org/resources/contrastchecker/)
