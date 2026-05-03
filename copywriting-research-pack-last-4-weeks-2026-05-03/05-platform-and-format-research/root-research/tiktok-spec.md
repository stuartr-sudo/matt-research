# TikTok Design Spec — 2026

> Research compiled April 2026. TikTok spec pages evolve faster than any other platform — re-verify against `ads.tiktok.com/help` quarterly.

## Platform overview

TikTok is fundamentally a **vertical-first, sound-on, creator-first, music-driven** environment. Three things distinguish it from Meta/LinkedIn at the composition layer:

1. **The chrome is heavier than any other platform.** The right-side interaction column and the bottom caption/handle/music block together eat roughly **40% of a 1080×1920 canvas** in an ad placement (right ~120–164px wide running full height, bottom ~320–440px tall). Design as if the effective canvas is closer to 876×1520 — not 1080×1920.
2. **The native aesthetic is "polished raw," not polished ad.** TikTok's own creative guidance is explicit: creative should be indistinguishable from organic content. Static posters, glossy product shots with vignettes, sans-serif headlines over gradient scrims, and corporate logo lockups read as "out of place ad" and are punished by the algorithm and by completion rate (ad-like creative has 30–142% lower engagement than creator-native creative). [Source: Sovran, https://sovran.ai/blog/tiktok-creative-best-practices]
3. **Sound-on is default, but 50%+ watch muted.** Text overlay is effectively mandatory — it is the silent narrator. Recommended reading rate: 5–10 words per second, visible long enough to read at arm's length. [Source: TikTok for Business Creative Best Practices, https://ads.tiktok.com/help/article/creative-best-practices]

The platform's unofficial but widely-repeated creative maxim — **"Don't Make Ads, Make TikToks"** — means Stitch's compositor should lean toward native text styling (white text + black pill or stroke, native font weight, casual composition) over branded poster styling (scrim gradients, lockup type, big logo).

---

## Universal TikTok conventions

### Typography (native vs branded)

**Native-TikTok fonts (what the platform's own text tool uses):**
- **TikTok Sans** — TikTok's own open-source font family released July 2025 (SIL OFL 1.1). Variable font with weight/width/slant/optical size axes. Designed and engineered by Grilli Type + Contrast Foundry + Type Network. This is now the canonical "TikTok look" font. [Source: TikTok Developers Blog, https://developers.tiktok.com/blog/tiktok-sans-open-source] [Source: Google Fonts, https://fonts.google.com/specimen/TikTok+Sans] [Source: GitHub, https://github.com/tiktok/TikTokSans]
- In-app text tool presets: **Classic** (rounded sans, default — historically Proxima Nova Semibold, now TikTok Sans), **Bold**, **Oblique**, **Serif**, **Typewriter**, **Handwriting**, **Neon**. [Source: Kapwing, https://www.kapwing.com/resources/what-fonts-does-tiktok-use-and-how-to-get-them/]

**High-performing branded ad fonts (what top Spark Ads use):**
- Heavy geometric sans for hooks: **Anton, Bebas Neue, Inter Black (800/900), Archivo Black, Druk, TikTok Sans Bold**.
- Body text: TikTok Sans Regular/Medium, Inter Medium, SF Pro. Never Georgia/Times/Cambria — serifs read as "article ad."
- Trend fonts 2026 (from observation): bold blocky Y2K, small caps, vaporwave wide-spaced, kawaii decorative — used sparingly for meme overlays, not for primary messaging. [Source: AestheticFonts trend report, https://aestheticfonts.id/blog/top-font-trends-for-tiktok-creators-in-2026]

**Recommended headline sizes for 1080×1920 canvas:**
- Hook / stacked all-caps headline: **96–140px** (rendered size). Weight 800–900.
- Sub-hook / line 2: **64–80px**, weight 700.
- Body / caption overlay: **48–56px**, weight 500–600.
- Sticker-style callouts: **40–52px**, weight 700, inside a pill.
- No authoritative spec from TikTok for in-image font sizes — these are derived from measuring high-performing creative. Default: headline should be readable at ~5% of phone screen height minimum.

**Native text-on-video aesthetic (the white-pill / stroke style):**
Two canonical patterns:
1. **White text + black stroke (2–4px) + subtle drop shadow (offset 2px, 40% opacity)** — TikTok's default Classic preset look.
2. **White text on solid rounded-rectangle pill** — pill colors: white / black / yellow / red / green. Pill padding: 12–16px horizontal, 6–10px vertical. Corner radius: half of pill height (fully rounded). This is the dominant style for creator explainer content and performs very well for branded ads.

### Color palette norms

TikTok's own brand colors — **cyan `#25F4EE` and magenta/red `#FE2C55` on black `#010101`** — are recognizable but should not be used in brand creative (reads as "TikTok ad about TikTok"). Neutral high-contrast palettes (white on black, black on white, single-accent brand color) outperform. TikTok as a platform de-emphasizes brand color vs LinkedIn/Meta — content comes first, brand hue is subordinate.

Safe-for-ads accent colors that don't clash with TikTok chrome: warm yellows, pure reds (not TikTok-red), any cool tone except cyan.

### Logo / watermark placement

**In-image logos read as "ad" on TikTok.** The platform-native convention is:
- **No lockup.** The brand handle appears automatically in the ad chrome (`@brandhandle` + "Sponsored" tag + CTA button) — duplicating it in the image is redundant and ad-coded.
- If a logo is included, place it as a **subtle wordmark in the top 140–200px** (above the safe zone, accepting it may be partially obscured by the top chrome fade-in) OR as a small watermark inside the right-column-safe zone (left half of canvas, vertically centered). **Never** a full lockup in the bottom-left corner — that's Instagram/Meta style and reads as transplant.
- Max logo height: ~80–100px. Low contrast / 60–80% opacity preferred. Treat it like a watermark, not a stamp.
- **Exception: Spark Ads.** The creator's handle is what matters — brand logo in-image is doubly redundant.

### CTA conventions (in-image vs platform bar)

TikTok renders a platform CTA button inside the ad chrome, positioned inside the bottom caption area (above the handle row). CTA button text is selected from a fixed list:

**Supported CTA text options (2026):** Shop Now, Learn More, Sign Up, Download, Contact Us, Apply Now, Book Now, Watch More, Order Now, Get Offer, Get Quote, Install Now, Play Game, Get Showtimes, Try It, View Now, Read More, Follow, Get Tickets, Subscribe. Dynamic CTA (TikTok auto-rotates between Shop Now / Learn More / Order Now) is opt-in per ad. [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/dynamic-recommended-cta-tiktok-ads-manager] [Source: TikAdTools, https://tikadtools.com/blog/tiktok-ads-cta/]

**In-image CTA rules:**
- **Don't duplicate the platform CTA as a button.** Putting "Shop Now" as a drawn button inside the video while the platform renders an identical button 100px below looks amateur.
- **Do use a "nudge" arrow.** Animated down-arrow + text like "↓ tap below" or "swipe up" pointing at the platform CTA consistently lifts CTR. Arrow should sit ~500px above the bottom edge (clear of CTA chrome but visually linked to it).
- **Do use in-image text CTAs that AREN'T the platform CTA** — e.g., "comment 'link' below", "follow for part 2" — these drive engagement signals that boost the placement.
- Tap target minimum for any drawn button: **88×88px** (Apple HIG) / **96×96px recommended**. Don't waste screen real estate on a button that competes with the real one.

### Scrim / contrast standards

TikTok-native content rarely uses a full gradient scrim — scrims read as "thumbnail / ad." Native patterns:

- **No scrim + native text style:** White text with 3–4px black stroke + 30–40% drop shadow. Works on ~85% of backgrounds.
- **Local pill scrim:** Only the text gets a background (black 70–85% opacity rounded pill, 12px padding). This is the dominant professional TikTok-native approach.
- **Horizontal band scrim (Image Ads only):** 40–60% opacity black band covering only the specific text line, not the whole frame.
- **Full-frame gradient scrim:** Reserved for Photo Mode posters / Image Ads where text is the primary content. Opacity 50–70%, vertical gradient from 0% (opposite edge) to 60–70% (text edge). Never uniform — always directional.
- Dark zones should never go in the top 140px (gets hidden under TikTok chrome) or bottom 320–440px (gets hidden under caption/CTA chrome) — scrims in those zones compound with platform chrome and create a "two-scrim" look.

### Safe zone — the BIG ONE

This is the single most-violated spec. The 1080×1920 canvas has **three zones of UI interference** plus a small top chrome zone.

**Zone 1 — Top chrome** (For You / Following tabs, status bar, search icon):
- Height: **120–200px** depending on device and whether the top bar is faded in.
- Stitch-safe inset: **140px top**. Anything in the top 140px will be at least partially obscured on iPhone Dynamic Island devices.
- [Source: TikAdSuite safe zones, https://tikadsuite.com/blog/tiktok-ad-safe-zones/] [Source: Zeely, https://zeely.ai/blog/tiktok-safe-zones/]

**Zone 2 — Right-side interaction column** (profile avatar, like, comment, share, bookmark, music disc):
- Width: **120–164px** depending on device (iPhone 14 Pro ~140px, Android typical ~120–130px, wider phones ~164px).
- Runs from ~400px from top (below top chrome) down to ~700px from bottom (above caption area) — effectively **full central height**.
- Stitch-safe inset: **180px right**. This is the most commonly underestimated dimension. Content placed at x > 900 will be covered or compete with interaction icons.
- **Note:** On ad placements, the interaction column still renders, even though users are less likely to engage. It still covers your pixels.

**Zone 3 — Bottom caption / handle / CTA / music ticker block:**
This is the most variable zone because it scales with:
- Caption length (1 line = ~80px contribution; 3 lines = 250px+)
- Ad chrome (CTA button adds ~80px, "Sponsored" label adds ~30px)
- Music ticker (~50px)
- Handle + follow button (~60px)

Measurements by placement:
| Placement | Bottom reserve | Source |
|---|---|---|
| Organic video, short caption | ~250–300px | [Zeely](https://zeely.ai/blog/tiktok-safe-zones/) |
| Organic video, long caption (3 lines + hashtags) | ~324–370px | [TikAdSuite](https://tikadsuite.com/blog/tiktok-ad-safe-zones/) |
| In-Feed Ad / Spark Ad (CTA + Sponsored + handle) | **~370–440px** | [Multiple 2026 guides] |
| Video Shopping Ad (product card + CTA) | **~480–570px** (25–30% of canvas) | [TikAdSuite](https://tikadsuite.com/blog/tiktok-ad-safe-zones/) |
| TopView takeover phase (first 3s, no CTA yet) | ~120px | [TikTok help, https://ads.tiktok.com/help/article/tiktok-reservation-topview] |
| TopView in-feed phase (after 3s transition) | ~370px | Same as In-Feed |

**Zone 4 — Left edge:**
- Width: **60px** left margin reserve (minor — caption text and handle start at ~60px from left, no hard UI).
- Stitch-safe inset: **60px left**. Rarely a problem.

**The master safe zone for Stitch's compositor:**

For 1080×1920 (9:16) In-Feed Ad placement:
- Top: **140px**
- Right: **180px**
- Bottom: **400px** (assume worst-case caption + CTA)
- Left: **60px**
- **Resulting usable area: 840×1380px, offset (60, 140).**

For Video Shopping Ads: **bottom 500px** (840×1280 usable).

For organic video / Spark-style (no CTA chrome added by platform but caption may be longer): **bottom 320px** (840×1460 usable).

For Photo Mode carousels (pagination dots render at bottom, no CTA): **bottom 280px**, **right 140px** (Photo Mode has slightly lighter right-column chrome). Usable **880×1500px**.

**Golden rectangle rule of thumb:** Anchor all hook text and critical visual elements inside a **900×1200 box centered horizontally at y=200 to y=1400**. Everything outside that is decorative / accepts risk of being cropped. [Source: TikAdSuite, https://tikadsuite.com/blog/tiktok-ad-safe-zones/]

### "Make TikToks not Ads" principle

Concrete implications for the compositor:
- Default to portrait orientation + full-bleed image (no letterbox, no framed poster).
- Avoid: corporate gradient scrims, drop-shadow glassmorphism, sans-serif-over-blur hero text, bottom-left logo lockup, brand color flooding the frame, stock-photo people with hands-on-hips.
- Prefer: hand-held/phone-grain aesthetic, single central subject with eye-line in upper third, text that looks hand-typed (TikTok Sans Classic with white + stroke), one accent color used once.
- First-frame rule: the composition must make sense as a still. 25% of users scroll past within 5 seconds and 90% of ad recall is decided in the first 6 seconds. [Source: TikTok Creative Best Practices, https://ads.tiktok.com/help/article/creative-best-practices]

---

## Organic posts

### Video post cover frame — 9:16

The cover is the still shown on the profile grid and (briefly) as the first frame in-feed. TikTok generates one automatically but creators increasingly upload custom covers.

- **Dimensions:** 1080×1920 (9:16). Profile grid thumbnail: cropped to ~3:4 (center crop). [Source: TacticSocial, https://tacticsocial.com/social-media-sizes/tiktok/]
- **File format:** JPG/PNG. No explicit size cap documented — keep ≤5MB.
- **Safe zone for profile-grid display:** Critical text/face must sit in the **center horizontal 1080×1440 band** (15% top + 10% bottom clipped by grid thumbnail).
- **Typography recommendation:** Stacked all-caps hook, 96–140px, TikTok Sans Bold / Anton / Druk, centered horizontally at roughly y=700–1000. Leave bottom 320px clear (caption area in-feed).
- **Chrome in-feed:** Same as video post — right column (180px), bottom (300–370px with caption), top (140px).
- **Caption:** 4,000 char limit (expanded from 2,200 in 2023/2024). Visible in feed: **~125 characters before "more" truncation**. [Source: Lettercounter, https://lettercounter.org/blog/tiktok-character-limit-guide/] [Source: TypeCount, https://typecount.com/blog/tiktok-caption-character-limit] Front-load hook + CTA in first 100 chars.
- **Hashtags:** Included in the 4,000 char count. No hard limit on count; 3–5 focused hashtags outperform hashtag stuffing.

### Photo Mode carousel — 9:16

TikTok's Photo Mode (also called "slideshow" or "Cards") is distinct from ads' Carousel Ads — it's the organic swipeable photo post feature.

- **Photo count:** 1–35 photos. [Source: WaveGen, https://wavegen.ai/tiktok-slideshow-size] High-performers: 5–10 slides.
- **Dimensions:** **1080×1920 (9:16 vertical) — strongly recommended** for feed fit. [Source: PostFast, https://postfa.st/sizes/tiktok/carousel]
- **File format:** JPG/PNG. TikTok recommends ~100KB per image for load speed but accepts larger. Hard cap: 500MB total carousel. [Source: PostFast, https://postfa.st/sizes/tiktok/carousel]
- **Caption (post-level):** 4,000 chars shared across the whole carousel. No per-slide caption field — any per-slide text must be rendered into the image.
- **Pagination dots:** Render at bottom-center, ~y=1800 in the 1920 frame (~120px from bottom). Avoid placing text/critical content in the bottom 140px to avoid dot overlap.
- **Chrome:** Lighter than video. Right interaction column renders (~140px), but no music disc animation. Bottom caption area ~260–300px.
- **Stitch safe zone (Photo Mode 9:16):** top 140px, right 160px, bottom 280px, left 60px → **usable 860×1500px**.
- **Mixed aspect ratios in one carousel = bad UX** — viewers see inconsistent letterbox/pillarbox as they swipe. Keep every slide at the same aspect ratio. [Source: PostFast, https://postfa.st/sizes/tiktok/carousel]

### Photo Mode carousel — 1:1

- **Dimensions:** 1080×1080. Supported but not optimal — produces horizontal letterbox top and bottom in a 9:16 feed viewport, giving up ~28% of vertical real estate.
- **Use case:** Only if the photos were shot 1:1 (Instagram crosspost) and recomposing to 9:16 would wreck composition.
- **Chrome:** Same right column (~140px), but since the image is letterboxed the effective usable area is **1080×1080 minus right column** ≈ 920×1080. Bottom caption/handle area renders on black letterbox below the image — so no bottom safe zone inset needed *within* the image itself.
- **Stitch safe zone (Photo Mode 1:1):** top 40px, right 160px (still covered by right column even on 1:1), bottom 40px, left 40px → **usable 880×1000px**.

### Photo Mode carousel — 4:5

- **Dimensions:** 1080×1350. Supported. [Source: PostFast, https://postfa.st/sizes/tiktok/carousel]
- Gives up ~18% of vertical canvas vs 9:16. Compromise between 1:1 and 9:16.
- Same right-column concern — **safe zone: top 80px, right 160px, bottom 220px, left 60px → usable 860×1050px**.

### TikTok Stories — 9:16

Yes, still supported as of April 2026. [Source: Shopify, https://www.shopify.com/blog/tiktok-stories] [Source: SocialChamp, https://www.socialchamp.com/blog/tiktok-stories/] Less prominent than Instagram Stories but active — can appear on FYP with recent updates.

- **Dimensions:** 1080×1920 (9:16).
- **Duration:** 15 seconds max for video, 5s default for photo stories.
- **Retention:** 24 hours.
- **Chrome:** Story bar at top (progress dots at y ~40px, height ~6px + padding), user handle top-left, close button top-right. Bottom: reaction bar (~120px).
- **Stitch safe zone (Stories):** top 180px, right 120px (lighter right column on Stories — just a "more" menu), bottom 180px, left 60px → **usable 900×1560px**.
- **Typography:** Can be more native/casual than video posts — Story aesthetic tolerates Handwriting / Typewriter fonts that would look amateur in a video post.

---

## Paid ads

### In-Feed Ad / Non-Spark — 9:16

The workhorse format. Renders between organic posts in the FYP/Following feeds.

- **Dimensions:** 1080×1920 (9:16 vertical, recommended). Also accepts 1:1 (1080×1080) and 16:9 (1920×1080), but 9:16 is the only format without letterboxing and is what TikTok's algorithm favors. Minimum: 540×960 (9:16), 640×640 (1:1), 960×540 (16:9). [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads]
- **Duration:** 5 seconds to 10 minutes (July 2025 update removed the 60s ceiling for Non-Spark). Optimal engagement: **9–15 seconds**. [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads] [Source: QuickFrame, https://quickframe.mountain.com/blog/tiktok-video-ad-specs/]
- **File format:** .mp4, .mov, .mpeg, .3gp, .avi. Max file size: **500MB**. Bitrate minimum: 516kbps.
- **Ad caption / description:** **12–100 Latin characters** (6–50 CJK). No emojis. No `{`, `}`, `#`. Rendered in uniform white font, NOT customizable. [Source: Blog Adnabu, https://blog.adnabu.com/tiktok/tiktok-ad-specs/]
- **Ad display name (brand/app name):** **2–20 Asian / 4–40 Latin characters**. No emojis. Rendered as `@handle` style.
- **Profile image:** 98×98px, ≤50KB, JPG/PNG, must be square.
- **CTA button:** Platform-rendered. Text from the fixed CTA list. Dynamic CTA optional.
- **Safe zone:** Top **140px**, right **180px**, bottom **400px** (CTA + caption + Sponsored + handle), left **60px**. **Usable: 840×1380px, offset (60, 140).** [Source: AdManage 2026, https://admanage.ai/blog/tiktok-ad-specs]
- **Typography for this placement:** Hook 96–120px inside usable area. Eye-line / subject-face around y=600 (upper third of usable zone). Avoid putting critical content below y=1420 — it's gone.

### Spark Ad — 9:16

Spark Ads boost an existing organic post (yours or a creator's, with permission). They inherit all properties of the original post. Performance: **157% higher 6-second view rate, 142% higher engagement** vs Non-Spark. [Source: Sovran, https://sovran.ai/blog/tiktok-creative-best-practices]

- **Dimensions / duration / file specs:** Whatever the original post has. No platform restrictions.
- **Caption:** Locked to original post caption. Up to 4 lines shown in feed.
- **Display name:** Creator's handle (not advertiser's brand name). The advertiser's brand appears as a "Sponsored by @brand" line below.
- **Design implications if you're creating FOR a Spark Ad (i.e. briefing a creator):**
  - Post must look organic. Full in-platform editing aesthetic (TikTok Sans text, native filters, captions typed in app).
  - Avoid clean lockups, brand ID cards, "ad" framing devices.
  - First frame still matters — creator post first frame determines hook.
  - Caption: creator writes it organically, but product/offer should be mentioned within first 80 chars (before truncation).
- **Safe zone:** Same as In-Feed Ad but **"Sponsored" label adds ~30px** to bottom chrome. Assume **bottom 430px** reserve on critical text.

### Image Ad / In-Feed Image — 9:16, 1:1, 16:9

Static image ad. Available in select markets as a budget-test alternative to video. [Source: Soona, https://soona.co/image-resizer/tiktok-image-size-specs]

- **Dimensions:** 1080×1920 (9:16 recommended), 1080×1080 (1:1), 1920×1080 (16:9). Minimums: 540×960 / 640×640 / 960×540.
- **File format:** JPG/JPEG/PNG. Max file size **100MB**. (Much higher than carousel's 100KB-per-image — single image.)
- **Ad display image (thumbnail for the ad card):** 1:1 aspect, ≤50KB. This is a separate asset from the main image.
- **Caption:** 12–100 chars. No emojis. No `{` `}` `#`.
- **Display name:** 2–20 / 4–40 chars.
- **CTA:** Platform-rendered from the fixed list.
- **Safe zone:** Same as In-Feed Ad — top 140, right 180, bottom 400, left 60. Because static images linger longer than video frames, text legibility matters more here — size up hook to 120–140px.
- **Scrim approach for Image Ads:** Full-frame is acceptable here (unlike video) — text is the primary content. Vertical gradient 0–70%, positioned so darkest edge is opposite the CTA chrome.

### Carousel Ad — 1:1, 9:16, 16:9

Swipeable image carousel ad with required background music. Distinct from organic Photo Mode (different flow, different ad chrome).

- **Image count:** 2–35 images. Commerce (VSA) carousels cap at 20. [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/specifications-for-carousel-ads]
- **Dimensions:**
  - Horizontal: 1200×628px (1.91:1)
  - Square: 640×640px minimum (1080×1080 recommended)
  - Vertical: 720×1280px minimum (1080×1920 recommended)
- **File format:** JPG/JPEG/PNG. **Per-image file size ≤100KB** (strict — this is a hard constraint for Stitch's compositor, requires aggressive compression). [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/specifications-for-carousel-ads]
- **Audio:** **Required.** Loops across the carousel. MP3/WAV/M4A/FLAC. ≥2s duration. ≤10MB.
- **Caption:** 100 chars max. Shared across all slides.
- **Ad title:** 40 chars max. [Source: AdManage, https://admanage.ai/blog/tiktok-ad-specs]
- **CTA:** One platform CTA for the whole carousel (Standard). VSA variant supports per-slide URLs with one shared CTA label.
- **No emojis in any text field. No clickable hashtags.**
- **Safe zone (9:16 carousel):** top 140px, right 180px, bottom 400px, left 60px (same as In-Feed Ad — CTA chrome renders identically). **Usable: 840×1380px.**
- **Safe zone (1:1 carousel):** top 40px, right 180px (right column still renders over letterbox-adjacent area), bottom 40px, left 40px within the 1:1 frame. The CTA chrome renders below the letterboxed image, so doesn't eat in-image pixels. **Usable: 860×1000px.**
- **Safe zone (1.91:1 horizontal):** top 20px, right 180px, bottom 20px, left 20px within the frame itself. **Usable: 1000×588px from a 1200×628 source.** This is the tightest format — reserve center 900×540 for critical content.

### TopView Ad — 9:16

Full-screen takeover shown to first-time daily app opens. Premium placement.

- **Dimensions:** 1080×1920 (9:16 only — horizontal/square not allowed). Minimum 540×960.
- **Duration:** 5–60 seconds. 9–15s optimal. First 3 seconds: full-screen takeover with no UI chrome. After 3s: transitions into standard In-Feed layout with caption/CTA/right column all fading in.
- **File format:** MP4/MOV. Max 500MB. Bitrate ≥2,500kbps (higher than In-Feed — video is front-and-center).
- **Caption:** 100 chars max (LTR); 50 chars (CJK). [Source: TikTok Ads Manager, https://ads.tiktok.com/help/article/tiktok-reservation-topview]
- **Two-stage safe zone requirement:**
  - **Stage 1 (first 3s takeover):** Only top 120px and bottom 120px reserved (system status bar + home indicator). **Usable: 1080×1680.** Can use full horizontal width.
  - **Stage 2 (after 3s):** Same as In-Feed Ad. Top 140, right 180, bottom 400, left 60. **Usable: 840×1380.**
- **Design approach:** Critical branded payoff / CTA nudge must sit inside the Stage-2 safe zone from second 0 — that way it survives the transition. Use Stage 1's wide canvas for atmosphere / impact shot, not for hero text.

### Top Feed (aka Top Feed In-Feed) — 9:16

Similar to TopView but doesn't include the 3-second takeover stage. First In-Feed ad the user sees. Treat as standard In-Feed Ad with identical specs.

### Video Shopping Ad / Catalog Ad — 9:16

Video + product card overlays for TikTok Shop. Replaced Collection Ads in 2023.

- **Video specs:** Same as In-Feed Ad (9:16 primary, up to 10 min, ≤500MB).
- **Product cards:** Display up to 20 products across bottom of the video. Each card shows up to 3 product details (price, brand, discount badge). [Source: TikTok for Business, https://ads.tiktok.com/help/article/about-interactive-add-ons-for-video-shopping-ads]
- **Product image:** 1:1 or 3:4, ≥720px, JPG/PNG.
- **Product name:** ≤34 characters recommended (truncates beyond that).
- **Safe zone:** **Bottom 480–570px reserved** — product card occupies 25–30% of the screen. This is the tightest safe zone of any TikTok format. [Source: TikAdSuite, https://tikadsuite.com/blog/tiktok-ad-safe-zones/]
- **Stitch implication:** For VSA creatives, design as if canvas is 840×1220 offset (60, 140). Any bottom-anchored text/hook will be obliterated. Lead with face / product shot in the top half. Place hook text at y=200–400 not y=1400.

### Shopping Center ads / Catalog Dynamic Showcase — 9:16, 1:1, 16:9

Automated creative generated from your product catalog. Template-driven.

- **Dimensions:** 720×1280 / 640×640 / 1280×720 minimum.
- **Duration:** 5–16s auto-generated.
- **Stitch rarely composites these** — TikTok's Ads Manager generates them from your catalog. Product image specs (1:1, 720+px) are the Stitch-relevant piece.

### Brand Takeover Ad — 9:16, 1:1, 16:9 (video, image, or GIF)

Short 3–5 second full-screen ad before any other content. Legacy format — being phased into TopView.

- **Dimensions:** 1080×1920 / 1080×1080 / 1920×1080.
- **Duration:** 3–5s.
- **File:** Static images ≤50KB (extreme compression — keep assets simple). Videos ≤500MB. GIF supported.
- **No caption text** supported (important — "Text descriptions are not supported" per platform). [Source: Udonis, https://www.blog.udonis.co/advertising/tiktok-ad-specs] — all text must be rendered into the image.
- **Safe zone:** Top 120px, bottom 120px. No right column, no caption — it's a true takeover. **Usable: 1080×1680.**

### Branded Hashtag Challenge, Branded Effects, Playable Ads

**Branded Hashtag Challenge intro video** — 9–60s, 21–34s optimal, 9:16. Hashtag ≤70 chars (18 recommended). [Source: AdManage, https://admanage.ai/blog/tiktok-ad-specs]

**Branded Effect assets** (for custom AR filter marketing):
- Effect icon 162×162 canvas / 144×144 safe area, PNG <60KB
- Logo ≤150×130px, slogan ≤300×130, character ≤480×270, clickable zones 200×200 or 250×540
- Effect name ≤30 chars (≤18 recommended), no emojis/hashtags
- Pop-up icons 64×64 PNG <100KB

**Playable Ads** — HTML5 bundle ≤5MB, 1280×720 or 720×1280. Interactive preview.

Stitch is unlikely to composite Branded Effects / Playable Ads directly — these are specialized flows through TikTok's creative studio. Mentioned for completeness.

### Pangle / Audience Network ads

Off-TikTok display placements served into partner apps.

- Video: 1280×720 / 720×1280 / 720×720
- Banner: 600×500, 640×200, 640×100
- Native: 1200×628 / 640×640 / 720×1280
- Playable: 1280×720 or 720×1280, HTML5 ≤5MB

Different safe-zone logic — these render in third-party app contexts, not TikTok feed chrome. Treat as generic mobile display ads.

---

## Implementation checklist for Stitch

Below: what the Satori/Sharp compositor, font registry, and color-template system need to parameterize per placement.

### Safe zone constants (single source of truth)

Add a `TIKTOK_SAFE_ZONES` map keyed by placement:

```js
{
  'video_post_9_16':        { top: 140, right: 180, bottom: 300, left: 60 }, // organic
  'photo_mode_9_16':        { top: 140, right: 160, bottom: 280, left: 60 },
  'photo_mode_1_1':         { top: 40,  right: 160, bottom: 40,  left: 40 },
  'photo_mode_4_5':         { top: 80,  right: 160, bottom: 220, left: 60 },
  'stories_9_16':           { top: 180, right: 120, bottom: 180, left: 60 },
  'in_feed_ad_9_16':        { top: 140, right: 180, bottom: 400, left: 60 },
  'spark_ad_9_16':          { top: 140, right: 180, bottom: 430, left: 60 }, // +Sponsored label
  'image_ad_9_16':          { top: 140, right: 180, bottom: 400, left: 60 },
  'image_ad_1_1':           { top: 40,  right: 180, bottom: 40,  left: 40 },
  'image_ad_16_9':          { top: 20,  right: 180, bottom: 20,  left: 20 },
  'carousel_ad_9_16':       { top: 140, right: 180, bottom: 400, left: 60 },
  'carousel_ad_1_1':        { top: 40,  right: 180, bottom: 40,  left: 40 },
  'carousel_ad_1_91':       { top: 20,  right: 180, bottom: 20,  left: 20 },
  'topview_stage1':         { top: 120, right: 0,   bottom: 120, left: 0   },
  'topview_stage2':         { top: 140, right: 180, bottom: 400, left: 60 },
  'video_shopping_ad_9_16': { top: 140, right: 180, bottom: 520, left: 60 }, // VSA product card
  'brand_takeover_9_16':    { top: 120, right: 0,   bottom: 120, left: 0   },
}
```

Hook / hero text MUST fit inside `{ width: W - left - right, height: H - top - bottom }` at the specified offset. If text overflow → shrink headline, don't push outside the safe zone.

### Typography rules

- **Font stack:** Primary `TikTok Sans` (load from Google Fonts or bundle the open-source OTF). Fallback `Inter`, `SF Pro Display`, `Helvetica Neue`, `Arial`. Never default to serif for TikTok output.
- **Hook font size:** `clamp(96px, 7% of canvas height, 140px)`. Weight 800 (TikTok Sans Bold) or use Anton / Bebas Neue / Druk for extra punch.
- **Body font size:** `clamp(48px, 3.5% of canvas height, 72px)`. Weight 500–600.
- **Max characters per line:** ~18 for headline (at 120px on 1080 width). Wrap aggressively — stacked all-caps 3-4 lines is the TikTok aesthetic.
- **Line height:** 0.95–1.05 for headlines (tight), 1.15–1.25 for body.
- **Letter spacing:** -0.02em on headlines (TikTok Sans is designed for tight setting), 0 on body.

### Text treatment / scrim

- **Default:** white text, **3px black stroke**, **drop shadow 2px offset / 8px blur / 40% opacity black**. No background scrim.
- **Pill mode:** when brand guide requests styled callouts → render text on solid pill (black 90% / white / brand accent), padding 14×8px, border-radius = pill height / 2.
- **Local band scrim mode (Image Ads):** 50% black horizontal band, only covering the text line, with 20px vertical padding.
- **Avoid:** full-frame vertical gradient scrims (reads as Instagram Story transplant), glassmorphism blur, soft vignettes — these are not native-TikTok treatments.

### Logo / watermark

- **Default: NO in-image logo for ads.** Platform chrome already renders `@handle`.
- **If brand insists:** top edge, ~24px inset from top-safe-zone (so at y=164), horizontally centered or left-aligned, max 100px tall, 60–80% opacity.
- **Never place in bottom-left corner** (Instagram convention, reads as wrong-platform).

### CTA rendering

- **Do not render a fake button that duplicates the platform CTA.** Instead render an animated arrow + text nudge at y ≈ canvas_height - safe_bottom - 120, pointing down.
- If the user disables the platform CTA (organic post), then in-image button is OK: min 96×96px tap area, min 48px text, rounded-rectangle, high-contrast fill.

### Color / brand

- Accept brand accent color but cap its surface area at ~15% of canvas. TikTok rewards image-first not color-first.
- Block `#25F4EE` (TikTok cyan) and `#FE2C55` (TikTok red) from being used as primary brand color overlays — reads as TikTok-about-TikTok.

### Character limit enforcement (input validators)

Before sending to TikTok Ads API or burning into images:
- `ad_caption`: 12–100 Latin / 6–50 CJK. Strip emoji, `{`, `}`, `#`.
- `display_name`: 4–40 Latin / 2–20 CJK. Strip emoji.
- `carousel_title`: ≤40 chars.
- `product_name` (VSA): ≤34 chars.
- `branded_hashtag`: ≤70 chars / ≤18 recommended.
- Show **hard truncation preview** in UI at 100 chars (caption) and at 125 chars (organic caption visible-before-more).

### File size enforcement

- `carousel_ad_image`: ≤100KB per image. **This is the strictest TikTok constraint.** Requires mozJPEG or AVIF re-encode. Resolution can be reduced to 1080×1920 @ quality 65 and still pass.
- `brand_takeover_image`: ≤50KB. Even stricter.
- `profile_image` / `display_image`: 1:1, ≤50KB, 98×98px.
- Video: ≤500MB (effectively never an issue for Stitch output).
- Music file for carousel: ≤10MB MP3.

### Aspect ratio routing

If Stitch receives a request for a TikTok asset but doesn't know the placement:
- Default to **1080×1920 (9:16)** — universal, non-letterboxed.
- Offer 1:1 only if the user explicitly picks "square" (Instagram crosspost).
- Never default to 1.91:1 — only used in Carousel Ads' horizontal variant and Pangle display.

### First-frame obligation

For any video output: the **first frame must be hook-readable as a still**. In Stitch's pipeline:
- Run the cohesive-prompt builder with `firstFrameHookText: true` so the opening image contains the hook words burned in.
- The still cover frame should match the Photo Mode 9:16 spec (same safe zones).

### Testing checklist per generated asset

Before ship:
- [ ] Critical text inside safe zone for the placement
- [ ] Hook readable at 375×667 preview (iPhone SE size) without zoom
- [ ] No text in top 140px or bottom 400px (In-Feed) / 520px (VSA)
- [ ] No logo in bottom-left corner
- [ ] No scrim extending into top/bottom chrome zones (double-scrim effect)
- [ ] Font is TikTok Sans or approved fallback, not a serif
- [ ] File size under placement-specific cap
- [ ] Caption/display name passes character validator
- [ ] For ads: no emoji / `{ }` / `#` in ad copy fields
- [ ] CTA button not duplicated in-image

---

## Open questions / ambiguity flags

- **Exact iPhone vs Android right-column pixel width:** Not publicly documented by TikTok. Community reports range 120–164px. Stitch should use **180px reserve** to cover the worst case (rec: iPhone 15 Pro Max with Dynamic Island).
- **Caption truncation point in feed:** Widely cited as ~125 chars, but TikTok has never published an authoritative figure and it varies with font size settings. Treat 100 chars as the hard "front-load hook" target to be safe.
- **TikTok Sponsored label pixel dimensions:** No public spec. Observed as a ~30px tall grey bar above the handle row in In-Feed and Spark Ads. Included in the +30px bottom-safe adjustment for Spark.
- **Photo Mode's exact right-column width:** Observed as slightly narrower than Video Post (no music disc animation). Recommend 160px vs 180px.
- **VSA product card height:** Ranges 25–30% of screen per [TikAdSuite](https://tikadsuite.com/blog/tiktok-ad-safe-zones/). Using 520px (27%) as the Stitch default — represents a middle estimate.
- **4,000 vs 2,200 caption limit:** Sources conflict. Most recent 2026 guides cite 4,000; some older ones still cite 2,200. TikTok has not issued an authoritative statement. Stitch should validate against **2,200** (conservative) but accept up to **4,000** if the user insists — the API will return the hard limit.

---

## Sources

- [TikTok Ads Manager — In-Feed Ads](https://ads.tiktok.com/help/article/tiktok-auction-in-feed-ads)
- [TikTok Ads Manager — Carousel Ads Specs](https://ads.tiktok.com/help/article/specifications-for-carousel-ads)
- [TikTok Ads Manager — TopView Ad Specs](https://ads.tiktok.com/help/article/tiktok-reservation-topview)
- [TikTok Ads Manager — Dynamic/Recommended CTA](https://ads.tiktok.com/help/article/dynamic-recommended-cta-tiktok-ads-manager)
- [TikTok Ads Manager — Creative Best Practices](https://ads.tiktok.com/help/article/creative-best-practices)
- [TikTok for Business — Interactive Add-ons for VSA](https://ads.tiktok.com/help/article/about-interactive-add-ons-for-video-shopping-ads)
- [TikTok for Business — Image Ads/Carousel Ads Playbook PDF](https://ads.tiktok.com/business/library/Image_Ads_Carousel_Ads_Playbook.pdf)
- [TikTok Developers — TikTok Sans Open Source](https://developers.tiktok.com/blog/tiktok-sans-open-source)
- [TikTok Sans on GitHub](https://github.com/tiktok/TikTokSans)
- [TikTok Sans on Google Fonts](https://fonts.google.com/specimen/TikTok+Sans)
- [AdManage 2026 TikTok Ad Specs](https://admanage.ai/blog/tiktok-ad-specs)
- [Udonis — TikTok Ad Specs 2026](https://www.blog.udonis.co/advertising/tiktok-ad-specs)
- [TikAdSuite — TikTok Safe Zones 2026](https://tikadsuite.com/blog/tiktok-ad-safe-zones/)
- [Zeely — TikTok Safe Zones 2026](https://zeely.ai/blog/tiktok-safe-zones/)
- [QuickFrame — TikTok Video Ad Specs 2026](https://quickframe.mountain.com/blog/tiktok-video-ad-specs/)
- [Sovran — TikTok Creative Best Practices](https://sovran.ai/blog/tiktok-creative-best-practices)
- [Soona — TikTok Image Size & Ad Specs](https://soona.co/image-resizer/tiktok-image-size-specs)
- [PostFast — TikTok Photo Carousel Size Guide](https://postfa.st/sizes/tiktok/carousel)
- [WaveGen — TikTok Slideshow Size 2026](https://wavegen.ai/tiktok-slideshow-size)
- [LetterCounter — TikTok Character Limits 2026](https://lettercounter.org/blog/tiktok-character-limit-guide/)
- [TypeCount — TikTok Caption Character Limit](https://typecount.com/blog/tiktok-caption-character-limit)
- [TikAdTools — TikTok CTA Ranking 2026](https://tikadtools.com/blog/tiktok-ads-cta/)
- [Kapwing — Fonts TikTok Uses](https://www.kapwing.com/resources/what-fonts-does-tiktok-use-and-how-to-get-them/)
- [AestheticFonts — TikTok Font Trends 2026](https://aestheticfonts.id/blog/top-font-trends-for-tiktok-creators-in-2026)
- [Adnabu — TikTok Ad Specs 2026](https://blog.adnabu.com/tiktok/tiktok-ad-specs/)
- [Ignite Social Media — Safe Zones for TikToks and Reels](https://www.ignitesocialmedia.com/content-creation/what-are-the-safe-zones-for-tiktoks-and-instagram-reels/)
- [TacticSocial — TikTok Video Sizes 2026](https://tacticsocial.com/social-media-sizes/tiktok/)
- [Shopify — TikTok Stories](https://www.shopify.com/blog/tiktok-stories)
- [SocialChamp — TikTok Stories 2026](https://www.socialchamp.com/blog/tiktok-stories/)
