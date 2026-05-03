# Meta (Instagram + Facebook) Design Spec — 2026

Comprehensive, compositor-ready spec for every placement Stitch needs to render. Every number is cited. Where sources conflict, the most recent/most conservative number is chosen and the conflict is flagged.

---

## Platform overview

Meta = two surfaces (Instagram + Facebook) × many placements × mobile-dominant consumption. Key facts that drive design:

- **Mobile share**: ~98% of Facebook sessions are mobile; Instagram is effectively 100% mobile-consumed (desktop is marginal). Design mobile-first, full stop. [Source: Silver Spoon Agency 2026 FB Ads Best Practices, https://silverspoonagency.com/facebook-ads-best-practices/]
- **IG audience**: younger (18–34 dominant), aesthetic-literate, visually demanding. UGC-style and "native" compositions outperform obvious ads.
- **FB audience**: older (25–54 dominant), less visually picky, more tolerant of direct-response styling and dense copy.
- **Reels is the fastest-growing surface** on both apps. Reels and Stories share the 9:16 canvas but have **very different safe zones** (Reels bottom chrome is ~290px taller than Stories). Conflating them is the single most common mistake. [Source: AdsUploader Meta Safe Zones, https://adsuploader.com/blog/meta-ads-safe-zones]
- **Andromeda (2026 delivery system)** clusters visually similar ads into a single entity, so 100 look-alike creatives perform no better than 10. Creative diversity beats creative volume. [Source: ScaledOn Andromeda Creatives, https://scaledon.com/meta-andromeda-creatives-the-data-behind-the-biggest-ad-strategy-shift-in-2026/]
- **The 20% text rule is officially dead** but not functionally dead — Meta's algorithm still deprioritizes text-heavy images with reduced delivery. Treat 20% as a soft ceiling, not a hard rule. [Source: Social News Desk, https://www.socialnewsdesk.com/blog/facebooks-20-rule-is-no-more/]
- **Sound-off default**: ~85% of viewers watch with sound muted. All video content must be legible without audio (captions, visual hooks). [Source: Marpipe / FB Ad Library analysis, https://www.marpipe.com/blog/mastering-the-facebook-ad-library]
- **The hook is everything**: median scroll-past time is <1.7s. First frame / first line of copy decides reach. [Source: Silver Spoon Agency]

---

## Universal Meta conventions

### Typography

- **Minimum readable size on mobile**: 14pt (roughly 19px at 1x density). Anything smaller on a 1080×1920 canvas is effectively illegible on a 375pt-wide phone. [Source: The Brief AI Meta Ad Specs, https://www.thebrief.ai/blog/meta-ad-specs/]
- **Instagram's native system fonts**: iOS renders IG UI in SF Pro, Android in Roboto. Use UI-fonts when you want "native" feel; use Inter or Helvetica Neue as a cross-platform proxy that reads as IG-native.
- **Facebook's native UI font**: Facebook Sans (proprietary) on FB app, Segoe UI / system on web. Inter, Helvetica Neue, or Roboto are acceptable stand-ins.
- **High-performing ad typography in 2026**: the dominant pattern is **condensed, high-weight sans-serif for hooks** (Anton, Oswald, Barlow Condensed, Helvetica Neue Bold Condensed) paired with **geometric neo-grotesque sans for body** (Inter, Söhne, Neue Haas Grotesk, Helvetica Neue). Avoid generic Montserrat/Open Sans — they read as template design. [Source: Devopus Typography Trends 2026, https://devopus.com/blog/most-popular-fonts-typography-trends-for-2026/]
- **Variable fonts** are the 2026 direction — single file, responsive weight/width adjustment. Inter Variable is a strong default. [Source: DesignMonks, https://www.designmonks.co/blog/typography-trends-2026]
- **Headline weight**: 700–900 for hooks. Anything under 600 reads as body text and loses stopping power on mobile.
- **Letter-spacing**: editorial-tight (-0.02em to -0.04em) for display sizes 60px+; slightly open (+0.01em) for body <24px.
- **Line-height**: 0.95–1.05 for headlines (tight, poster-like); 1.3–1.45 for body.
- **Max characters per line at 1080px width**:
  - Headline at 96px bold: ~16 chars
  - Headline at 72px bold: ~22 chars
  - Headline at 56px bold: ~28 chars
  - Body at 32px regular: ~50 chars
  - Body at 24px regular: ~65 chars
- **Headline size recommendations per canvas** (hook headline, 1 or 2 lines max):
  - 1080×1080 (1:1): 80–100px headline, 28–36px body
  - 1080×1350 (4:5): 96–128px headline, 32–40px body
  - 1080×1920 (9:16 Stories/Reels): 120–160px headline, 36–48px body
- **Body-to-headline ratio**: 0.3–0.4 (body should be roughly a third the size of headline).

### Color palette norms

- **Instagram ad aesthetic 2026**: muted-but-saturated, high-contrast blocks. Pastels and flat color panels read "native to IG" more than gradients. Dark mode-safe palettes (designs that survive being viewed in IG's dark UI) outperform light-only designs.
- **Facebook ad aesthetic 2026**: higher saturation tolerated (older audience, wider stylistic range). Bold primary colors (reds, oranges, blues) for CTAs drive higher CTR vs muted tones. [Source: AdAmigo Color Impact, https://www.adamigo.ai/blog/how-colors-impact-meta-ad-results]
- **Contrast against feed chrome**: both platforms have white/dark-gray feed backgrounds. Pure white creative disappears into IG/FB feed; tint edges or use full-bleed imagery to create visual break. [Source: Silver Spoon Agency, https://silverspoonagency.com/facebook-ads-best-practices/]
- **Brand color budget**:
  - Primary brand color: CTA button + 1 accent element only (~10–15% of canvas area)
  - Secondary/neutral: dominant background / scene (60–70% of canvas)
  - Text: usually white or near-black (95%+ WCAG), reserve brand color for the CTA and one eyebrow element
- **Stories/Reels are MORE colorful, LESS branded** — a tighter, less corporate palette performs better. Full-saturation gradients, colored backgrounds, and meme-style color blocks outperform logo-heavy designs.
- **Avoid Facebook's UI colors** (#1877F2 FB blue, white) as dominant creative colors — the ad disappears into the chrome.

### Logo placement (and when to omit)

- **In feed ads**: the **page avatar + brand name already render above the image** (platform chrome). An in-image logo is usually redundant. When included, place it in the top-left or top-right corner at ~60–80px from edge, sized to ~6–8% of canvas width. [Source: Ryze AI FB Specs, https://www.get-ryze.ai/blog/facebook-ad-sizes-complete-specs-guide-for-2026]
- **In Stories**: the **profile avatar + username render in the top 250px** automatically. An in-image logo inside that zone will be covered. Move logo to center-top below 250px OR skip it entirely — most high-performing Stories content has no in-image logo.
- **In Reels**: profile avatar + username render at the bottom-left. An in-image logo is almost always redundant and clutters the safe zone. Recommendation: **omit logo in Reels content** unless it's the subject (e.g., an unboxing shot of the product).
- **Right Column / Marketplace**: the image is small (~254×133px on-screen for right column). An in-image logo is unreadable at that size. Use the strong headline field instead.
- **Logo contrast treatment**: when on a complex photo background, use a white pill/chip (opacity 90%, 12px radius, 16–24px padding) behind the logo rather than dropping it directly onto imagery.

### CTA conventions (in-image vs platform bar)

- **Meta renders a platform CTA bar automatically** for every paid ad — a solid button below the image in Feed, overlaid at the bottom in Stories/Reels. Do NOT duplicate this CTA inside your image in most cases. Duplicating creates CTA collision and looks amateur. [Source: Dezignz Meta CTA, https://dezignz.org/meta-cta-options/]
- **Platform-rendered CTA button text options** (complete list per objective):
  - **Awareness**: Learn More, Watch More, Apply Now, Download
  - **Traffic**: Learn More, Shop Now, Sign Up, Download, Contact Us, Get Offer, Get Directions, Book Now
  - **Engagement**: Learn More, Send Message, Watch More
  - **Leads**: Sign Up, Learn More, Download, Get Quote, Apply Now, Subscribe, Contact Us
  - **Sales**: Shop Now, Learn More, Sign Up, Subscribe, Get Offer, Book Now
  - **App Promotion**: Install Now, Use App, Learn More, Play Game
  - Additional universal options: Order Now, Book Now, Donate Now, Listen Now, See Menu, Get Showtimes, Get Quote, Send WhatsApp Message, Call Now
- **"No Button" caveat**: Facebook respects it; **Instagram still shows a default "Learn More" CTA** even when "No Button" is selected. Design around the assumption that IG will always render a CTA. [Source: Dezignz Meta CTA]
- **When to include an in-image CTA (and how)**:
  - Stories/Reels: add an in-image visual cue pointing to the platform CTA (arrow, "tap", finger emoji) — does not duplicate, just directs attention. Position at ~1500–1700px from top (just above the platform CTA zone at 1540px).
  - Feed carousels with a sequence story: yes, final card can have a pill-style CTA as part of the narrative conclusion.
  - Never add a fake clickable button in center of image — looks template-y, users learn it's not interactive.
- **In-image pill-button sizing** (when used): min 120×64px tappable box (though on a rendered ad the image itself is the tap target), ~48px text, 32px horizontal padding, 40–50% corner radius (fully rounded ends).
- **Custom offers on IG Stories** (new, late 2025 / 2026): advertisers can now attach up to 20 custom-offer CTAs per ad on Stories single-media. Not universally available. [Source: SearchEngineLand, https://searchengineland.com/meta-custom-offers-instagram-ad-cta-444143]

### Scrim / contrast standards

- **WCAG requirements the compositor must enforce**:
  - Body text: 4.5:1 contrast ratio minimum against background
  - Large text (>18pt regular or >14pt bold = ~24px+ regular / 19px+ bold): 3:1 minimum
  - Headline text ≥48px: effectively safe at 3:1, but aim 4.5:1 to be future-proof
- **Scrim conventions on high-performing Meta ads**:
  - **Bottom-anchored vertical gradient**: most common. Dark gradient from canvas bottom up, reaching 50–70% of canvas height, starting at 0% opacity top and ~75–85% opacity at bottom. Use HSL black at opacity (not a gray color) to avoid muddy composites.
  - **Full-canvas darken**: 25–40% black overlay when the background image is light and text needs to sit anywhere.
  - **Side strip** (editorial feel): 40–45% canvas width solid or gradient on left or right. Text sits on the strip. Works well for product shots where the subject is off-center.
  - **Text chip / pill**: semi-opaque rectangle behind the text only. Padding 24–32px horizontal, 16–24px vertical. Border-radius 8–16px. Opacity 75–90%.
- **Avoid**: weak 20–30% scrims that fail WCAG on real photographs. Either commit to a stronger darken (50%+) or don't use one. Halfway scrims signal "amateur template."
- **Drop shadow as a scrim substitute**: single drop shadow — offset y=4, blur=16, color #000 at 40% opacity — can rescue legibility without covering imagery. Don't stack multiple shadows.
- **Text stroke**: 2–3px black stroke around white text is the Reels/TikTok convention. Acceptable for Reels, avoid for Feed (looks cheap at static sizes).

### Mobile-first safe zone rules

- **One universal rule**: the IG/FB render the platform chrome OUTSIDE the image for Feed. Chrome is INSIDE the canvas for Stories/Reels (overlaid). Design accordingly.
- **For any 9:16 canvas**: keep all critical elements (headline, logo, CTA cue, product) inside the **center 1080×1420** working area. Top 250px and bottom 250px are "decoration only" zones.
- **For Reels specifically**: the bottom is MUCH more hostile than Stories. Keep critical elements above **1250px from top** (i.e., bottom 670px reserved) to survive the caption, audio bar, and right-rail icons.
- **For feed**: the image shows full-bleed on mobile with chrome wrapping it. Center 80% horizontally, full vertical is safe. Corners can still be cropped on ultra-tall devices — keep critical detail 60px+ from all edges.

---

## Instagram organic

### Feed single image — 1:1 (1080×1080)

- **Dimensions**: 1080×1080px, ratio 1:1. Accepts up to 1440×1440 for ad variant.
- **File**: JPG or PNG, up to 30MB. Min 600×600px. [Source: Soona, https://soona.co/image-resizer/meta-image-size-specs]
- **Display width on mobile**: full feed width ~375–430pt × 1 (scaled). On iPhone 14 mobile = 1080px downscaled.
- **Platform chrome (renders OUTSIDE image)**:
  - Above image: avatar (32px circle at 1x), username, location, 3-dot menu — roughly 56pt / 150px scaled
  - Below image: like/comment/share/save icons (~56pt / 150px), then likes count, then caption first 2 lines with "more" truncation (~125 chars)
- **Caption character limit**: 2,200 total; truncates at ~125 chars with "... more" on mobile feed. First 125 chars are the ENTIRE visible copy to 99% of scrollers. [Source: Letter Counter, https://lettercounter.org/blog/instagram-character-limit-guide/]
- **Hashtags**: up to 30 per post, counted within the 2,200 char limit.
- **Recommended typography**:
  - Headline: 80–100px, weight 700–900
  - Body: 28–36px, weight 400–500
  - Max 5–7 words in any one overlay line
- **Scrim**: bottom gradient reaching 40–50% of height is sufficient. No need for full darken on square format.
- **Logo placement**: optional. If included, top-right at 60px from corner, ~80–100px square.
- **Compositor notes**:
  - The platform shows the page avatar above the image — don't duplicate the brand identity inside the image unless you're making a designed-on-purpose statement.
  - Safe inner margin: 60px from all edges for critical elements.
- **Critical**: square posts now display SMALLER than 4:5 portraits in IG's 2026 feed — 4:5 is strictly preferred for organic. [Source: Giovanni Perilli IG Formats 2026, https://giovanniperilli.com/en/blog/instagram-formats-in-2026-a-strategic-content-guide/]

### Feed single image — 4:5 (1080×1350) — **DOMINANT RECOMMENDED**

- **Dimensions**: 1080×1350px, ratio 4:5. Ad variant accepts 1440×1800.
- **File**: JPG or PNG, up to 30MB. [Source: AdsUploader Meta Size Guide, https://adsuploader.com/blog/meta-ads-size]
- **Why dominant**: takes maximum vertical screen real estate on mobile. IG's feed algorithm favors it with full-width display. [Source: PostFast IG Post Size, https://postfa.st/sizes/instagram/feed]
- **Platform chrome**: same top/bottom chrome as 1:1 (roughly 150px above, 150px below for likes/comments/caption).
- **Caption/hashtag limits**: same as 1:1 — 2,200 chars total, 125-char truncation.
- **Recommended typography**:
  - Headline: 96–128px, weight 700–900
  - Body: 32–40px, weight 400–500
  - Composition zone: text top-anchored (250–400px from top) OR bottom-anchored with gradient scrim (text 900–1200px from top)
- **Scrim**: bottom vertical gradient is the IG-native convention. 0% → 75% black opacity across bottom 50–55% of canvas.
- **Safe inner margin**: 60–80px from all edges. Longer canvas = more breathing room for headline.

### Feed carousel — 1:1

- **Cards**: 2–10.
- **Per-card dimensions**: 1080×1080. [Source: AdManage Carousel, https://admanage.ai/blog/meta-carousel-ad-specs]
- **ALL cards must use the same aspect ratio** — Meta crops everything to the first card's ratio. Mixing 1:1 and 4:5 creates unintended crops. [Source: AdsUploader Carousel, https://adsuploader.com/blog/meta-carousel-ads]
- **File**: JPG/PNG per card, 30MB per card.
- **Sequence design**:
  - Card 1 is the hook — 100% of users see it, <50% swipe past it.
  - Swipe indicator (visual arrow, bleeding edge of card 2 suggested) increases swipe rate measurably.
  - Recommended card count: 3–5 for hook-heavy stories, 7–10 for product ranges / educational walkthroughs.
- **Typography**: same as 1:1 single image per card. Keep headline size consistent across cards — inconsistent scaling reads as amateur. [Source: Silver Spoon Agency]
- **Continuity**: carousels that continue ONE image across all cards (panoramic split) can perform well but require exact 1080-wide segment alignment and are technically fragile on re-encoding.

### Feed carousel — 4:5

- **Cards**: 2–10.
- **Per-card dimensions**: 1080×1350.
- **Availability caveat**: 4:5 carousels are primarily for Advantage+ catalog ads using product-catalog images. Manual carousels default to 1:1. [Source: AdsUploader Carousel]
- **Everything else**: identical to 1:1 carousel (character limits, file size, 2–10 cards).

### Stories — 9:16 (1080×1920)

- **Dimensions**: 1080×1920px, ratio 9:16. [Source: SellerPic IG Safe Zone, https://www.sellerpic.ai/blog/instagram-safe-zone]
- **File**: JPG/PNG image up to 30MB; video MP4/MOV up to 4GB, up to 60s per Story segment.
- **Safe zones** (CRITICAL):
  - **Top 250px**: profile avatar, username, timestamp, close (X) button. All guaranteed to be covered on every device.
  - **Bottom 250px**: reply bar ("Send message"), heart icon, DM input.
  - **Working safe area: center 1080×1420px** (x=0-1080, y=250-1670).
  - Some sources give slightly tighter buffers (155px / 158px), but 250px is the conservative production-safe value used by Meta's own Ads Manager Safe Zone Guardrail.
- **ASCII safe zone diagram (1080×1920)**:
  ```
  0    ┌─────────────────────────────┐ 
       │  CHROME (avatar, X)         │  ← 0-250px  DO NOT put critical content
  250  ├─────────────────────────────┤
       │                             │
       │                             │
       │       SAFE AREA             │  
       │    1080 × 1420              │  ← 250-1670px  all text/logo/subject here
       │                             │
       │                             │
       │                             │
  1670 ├─────────────────────────────┤
       │  CHROME (reply bar, DM)     │  ← 1670-1920px  DO NOT put critical content
  1920 └─────────────────────────────┘
  ```
- **Side margins**: ~65px (6%) each side — accounts for ultra-wide-aspect devices (20:9+) that apply smart-zoom or letterboxing. [Source: Billo Meta Safe Zones, https://billo.app/blog/meta-ads-safe-zones/]
- **Recommended typography**:
  - Headline: 120–160px, weight 700–900, centered on y=700–1100
  - Body: 36–48px
  - Text stroke: 2–3px black on white text to survive variable backgrounds (common Reels/Stories convention)
- **Caption character limits** (Stories organic):
  - Text stickers: no hard char limit but practical max ~250 chars before auto-resize makes it unreadable
  - Link stickers: full URL
- **CTA conventions**:
  - Organic Stories use native stickers (Poll, Quiz, Countdown, Link) — compositor doesn't render these; they're interactive elements.
  - Swipe-up is deprecated for small accounts; link sticker is universal.
- **Logo**: typically omitted. Username renders in top chrome. If included, center-top at y=300–380 (just below chrome).

### Reels cover — 9:16 (1080×1920)

- **Dimensions**: 1080×1920px, same as Reel video itself. [Source: Buffer IG Post Size, https://buffer.com/resources/instagram-image-size/]
- **File**: JPG/PNG up to 30MB.
- **CRITICAL — the Reels cover appears in 3 different crops**:
  - **Reels tab / full playback**: full 1080×1920
  - **Main feed**: cropped to 4:5 (center-cropped, 1080×1350 visible)
  - **Profile grid**: cropped to **1:1 or 3:4** (Instagram's newer profile grid is slightly taller than square — use 3:4 = 1080×1440 as the true safe-for-grid area from vertical center)
- **Design rule**: **center your title text + subject in the middle 1080×1080 square** to survive the profile grid crop. All text must sit within y=420–1500 approximately. [Source: MergeImages IG Reels 2026, https://mergeimages.net/blog/instagram-reels-dimensions-sizes-guide-2026]
- **Title text size**: 60px+ minimum to remain legible at ~120px grid thumbnail display. High-weight (800+) preferred.
- **Contrast**: cover images appear on dark backgrounds in the Reels tab but light in profile grid — design for both. Scrim or solid color panels beat delicate type-on-photo.
- **Logo / handle**: IG automatically shows the username overlay on Reels playback — no need for in-image handle. Profile grid does not show the overlay, so if brand identity matters for grid, a subtle logo at top-center below the title can help.

---

## Facebook organic

Facebook organic posts render differently from Instagram: the composition is LESS constrained by aesthetic expectations but MORE constrained by caption-heavy UI. FB caption renders above AND below the image in some layouts.

### Feed single image — 1:1 (1080×1080)

- **Dimensions**: 1080×1080px. [Source: Hootsuite Social Media Sizes, https://blog.hootsuite.com/social-media-image-sizes-guide/]
- **File**: JPG/PNG up to 30MB.
- **Platform chrome**: page avatar (40pt) + page name + post time above image; like/comment/share row below. Caption ~3 lines visible before truncation (FB does not truncate at a hard 125, but around 470 chars in-feed). [Source: Udonis FB Specs, https://www.blog.udonis.co/digital-marketing/facebook-ads/facebook-ad-specs]
- **Caption limit**: 63,206 chars total (effectively unlimited). Practical visibility: first ~80 chars on mobile before "See More" truncation.
- **FB desktop feed**: ~30% of total FB traffic is still desktop, and desktop shows the image wider and text more prominently. Desktop displays center-cropped if aspect is non-standard.
- **Typography**: same as IG 1:1.
- **Compositor note**: FB is more forgiving on styles — direct-response designs with headline-on-image work fine here in a way they don't on IG.

### Feed single image — 4:5 (1080×1350)

- **Dimensions**: 1080×1350px. FB's "preferred" organic ratio is sometimes listed as 3:4 (1080×1440) but 4:5 is the universal cross-platform choice. [Source: Hootsuite 2026]
- **Everything else**: same as IG 4:5.
- **Note**: FB algorithm is slightly less biased toward 4:5 than IG — 1:1 and 4:5 perform comparably on FB Feed. On IG, 4:5 wins clearly.

### Feed single image — 1.91:1 (1200×630) — landscape

- **Dimensions**: 1200×630px (or larger at same ratio, e.g., 1920×1005). [Source: The Brief AI]
- **File**: JPG/PNG up to 30MB.
- **When to use**: primarily link-preview / Open Graph card use, shared articles, desktop-dominant content. Also the legacy FB feed ad size.
- **Platform chrome**: link previews render headline + description + domain BELOW the image automatically. Do NOT duplicate the headline inside the image — redundant.
- **Recommended typography** (when text is on-image):
  - Headline: 56–72px, weight 700–900
  - Body: 24–32px
  - Composition: left-anchored text on strip, image on right is the most readable pattern
- **Discouraged for IG**: 1.91:1 displays very small on IG feed (only 566px tall). Dedicated FB ratio.

### Feed carousel (FB)

- **Cards**: 2–10.
- **Aspect ratios**: 1:1 recommended. 4:5 available via Advantage+.
- **Character limits**:
  - Primary text (ad-level): 125 chars (with ~80 char mobile truncation)
  - Headline (per card): 40–45 chars
  - Description (per card): 18–20 chars
- [Source: AdsUploader Carousel Ads, https://adsuploader.com/blog/meta-carousel-ads]
- Everything else: same as IG carousel.

### Stories — 9:16 (1080×1920)

- **Dimensions**: 1080×1920px.
- **Safe zones**: same as IG Stories (top 250px, bottom 250px, sides 65px, working 1080×1420).
- **File**: JPG/PNG up to 30MB; video MP4 up to 4GB.
- **Caption/text limits**: 125-char primary text visibility for FB Stories ads.
- **Note**: FB Stories get less organic consumption than IG Stories — most FB Stories content is cross-posted from IG. Design for IG Stories first, FB is a free bonus placement.

### Reels — 9:16 (1080×1920)

- **Dimensions**: 1080×1920px.
- **Safe zones**: DIFFERENT from Stories. Top 270px, bottom 670px (much taller than Stories), sides 65px. Working area: center 1080×980 vertically. [Source: AdsUploader Meta Safe Zones, https://adsuploader.com/blog/meta-ads-safe-zones]
- **Reels bottom chrome includes**: creator caption (variable height up to ~3 lines), audio attribution bar (enlarged late 2025), music disc icon, right rail (like/comment/share/remix/audio stack).
- **Right-side action column**: ~90–120px wide, full vertical from ~800px down to bottom. Text and subjects must keep ≥120px from right edge.
- **Recommended text placement**: hook text at y=300–600, body at y=700–1100. Never place critical element below y=1250. [Source: TryMyPost Reels 2026, https://www.trymypost.com/blog/instagram-reels-safe-zones-text-placement-2026]
- **ASCII safe zone diagram (1080×1920 Reels)**:
  ```
  0    ┌──────────────────────────┐ 
       │  TOP CHROME (270px)      │  ← status, camera
  270  ├──────────────────────────┤
       │                          │▓▓▓▓▓  ← right rail 120px
       │     REELS                │▓▓▓▓▓     (like/comment/
       │     SAFE ZONE            │▓▓▓▓▓      share/remix)
       │     ~960 × 980           │▓▓▓▓▓
       │     (center)             │▓▓▓▓▓
       │                          │▓▓▓▓▓
  1250 ├──────────────────────────┤
       │  BOTTOM CHROME (670px)   │  
       │  caption + audio bar +   │
       │  username + music icon   │
  1920 └──────────────────────────┘
  ```
- **Caption character visibility** (FB Reels): primary text truncates at ~40 chars mobile; headline shows up to 55 chars overlay. Reels Overlay headline: ~10 chars before truncation. [Source: AdsUploader Meta Copy Specs]

---

## Paid ads

Meta paid ads get the same canvas as organic but with **additional platform-rendered UI** — the CTA button bar, Sponsored label, platform-chosen headline + description displayed below/around the image. The compositor should NEVER duplicate this chrome inside the image.

### Feed image ad — 1:1 (IG + FB)

- **Dimensions**: 1080×1080px recommended; up to 1440×1440.
- **File**: JPG/PNG ≤30MB. Min 600×600.
- **Character limits**:
  - Primary text: 125 chars (Facebook Feed recommends 50–150 range; IG Feed recommends 125)
  - Headline: 27 chars (FB) / 40 chars (IG); 40 is safe-universal
  - Description: not shown in feed (saved for certain placements)
- [Source: AdsUploader Meta Copy Specs, https://adsuploader.com/blog/meta-ad-copy-specs]
- **Platform chrome rendered by Meta**:
  - Above image: page avatar, page name, "Sponsored" label
  - Below image: headline bar (platform-rendered from your headline text), description line, CTA button (Learn More/Shop Now/etc.), and on FB a visible URL
- **Safe zone**: center 80% (100px inset all sides).
- **Typography**: 80–100px headline, 28–36px body.
- **Scrim**: bottom gradient 40–50% of height, 0→70% black.

### Feed image ad — 4:5 (IG + FB) — **PRIMARY RECOMMENDED**

- **Dimensions**: 1080×1350px recommended; up to 1440×1800.
- **File**: JPG/PNG ≤30MB. Min 600×750.
- **Character limits**: same as 1:1 feed ad.
- **Why primary**: maximum mobile screen real estate, ~7% higher CTR than 1:1 on Meta internal data. [Source: Billo Meta Safe Zones]
- **Safe zone**: 250px margin top AND bottom (the ad's vertical extent is longer so margin is proportional). Critical text/subject in center band y=250–1100.
- **Typography**: 96–128px headline, 32–40px body.
- **Scrim**: bottom gradient 45–55% of canvas height; or full-canvas 25–35% darken if text is mid-canvas.

### Feed image ad — 1.91:1 (FB primarily)

- **Dimensions**: 1200×628px minimum; 1920×1005 for sharpness.
- **File**: JPG/PNG ≤30MB.
- **Character limits**: same as other feed ads.
- **Notes**: Meta's 2026 guidance deprioritizes 1.91:1 for new campaigns — 4:5 outperforms on every metric. Use 1.91:1 only when the source asset is landscape-locked (e.g., product catalog images from desktop software). [Source: Ryze AI 2026 FB Ad Specs]
- **Typography**: 56–72px headline, 24–32px body (shorter vertical = smaller type).
- **Safe zone**: 60px top/bottom, 120px side margins.

### Stories ad — 9:16 (IG + FB)

- **Dimensions**: 1080×1920px; ad variant accepts 1440×2560. [Source: Hootsuite 2026]
- **File**: JPG/PNG ≤30MB; video MP4 ≤4GB, max 60s per story card.
- **Character limits**: primary text 125 chars, headline 40 chars (displayed in platform CTA area or caption).
- **Platform chrome rendered inside canvas**:
  - Top 270px: profile avatar + username + Sponsored label + X button
  - Bottom ~380px (Stories-specific): CTA button bar (platform renders "Learn More" / chosen CTA, usually at y=1540–1680)
  - Sides: 65px gutter margins
  - **Working safe area: 1080×1420 center** (y=250–1670); but the CTA bar lives inside that safe area near the bottom — keep critical visual content above y=1500.
- **CTA bar behavior**: platform renders a swipe-up-style pill at ~1540–1680px from top. An in-image arrow / "tap here" pointing to it increases interaction.
- **Typography**: 120–160px headline, 36–48px body, ~2–3px black stroke on white text (Reels/Stories standard).
- **Safe zone rules** (Meta's unified 2026 guidance): top 14% / bottom 20% / sides 6%.

### Reels ad — 9:16 (IG + FB)

- **Dimensions**: 1080×1920px; ad variant 1440×2560.
- **File**: MP4/MOV, ≤4GB, up to 90s (Reels ads can exceed the 30s organic limit for certain objectives).
- **Character limits**:
  - Facebook Reels: Primary text 40 chars, Headline 55 chars
  - Instagram Reels (Awareness): Primary text 44 chars
  - Instagram Reels (Traffic): Primary text 72 chars
  - Reels Overlay: Primary text 60 chars, Headline **10 chars** (tight — designed for headline as micro-tag, not full title)
  - [Source: AdsUploader Meta Copy Specs]
- **Platform chrome (much more aggressive than Stories)**:
  - Top 270px: creator account + Sponsored + camera
  - Right rail 120px wide: like / comment / share / remix / audio disc (stacks vertically from mid-canvas down)
  - Bottom 670px: caption (up to 3 lines, variable), audio attribution bar, username, music icon, CTA pill
  - **Working safe area: ~960 × 980 centered** — significantly smaller than Stories
- **Typography**: 120–160px headline in safe zone; body 36–48px.
- **Critical**: do NOT just resize Stories creative for Reels. The bottom CTA + caption + audio bar overlap is ~290px TALLER than Stories. A Stories-safe design will get its CTA and final line of text obscured in Reels.
- **First frame**: Reels ads must communicate the hook in the first 1 second — Meta's system uses the opening frame as the thumbnail in scroll preview.
- **Sound**: 85% sound-off viewing; captions burned in are mandatory for spoken content.

### Carousel ad — 1:1

- **Cards**: 2–10.
- **Per-card dimensions**: 1080×1080.
- **File**: JPG/PNG ≤30MB per card, MP4 ≤4GB per card.
- **Character limits**:
  - Primary text (ad-level): 125 chars IG, 80 chars FB
  - Headline per card: 40–45 chars
  - Description per card (FB only): 18 chars
  - [Source: AdManage Carousel]
- **Aspect-match rule**: all cards MUST share identical aspect ratio. Mixed ratios → Meta crops to card-1's ratio.
- **Design for sequence**: hook on card 1, payoff on card 2–4, optional CTA-card on last. First card has ~100% view, card 4 has ~30–40% view depending on audience.

### Carousel ad — 4:5

- **Per-card dimensions**: 1080×1350.
- **Availability**: primarily Advantage+ catalog ads. Manual carousel ads default to 1:1.
- **Everything else**: same as 1:1 carousel.

### Right Column ad (FB desktop only)

- **Dimensions**: 1080×1080px recommended (1:1 required as of 2026 — the old 1.91:1 landscape is deprecated). Min display size 254×133 on screen. [Source: Veuno Meta Ad Specs, https://www.veuno.com/meta-ad-specs-your-guide-for-2026/]
- **File**: JPG/PNG ≤30MB. **No video support**.
- **Character limits**: Headline ~40 chars (the headline is the only prominent text — it renders as a clickable link title below the image).
- **Design implications**:
  - Image renders at ~254×133px on desktop sidebar — roughly the size of a postage stamp.
  - In-image text at standard sizes (24–48px) will be ILLEGIBLE at that render size.
  - Use iconic imagery (single product, single face, high-contrast silhouette) — no text on image.
  - Logo MAY be useful here (small format = limited identity cues), but keep it large (>15% canvas area).
- **Desktop-only**: FB app doesn't show right column.

### Marketplace ad

- **Dimensions**: 1080×1080px recommended (1:1). Supports 16:9 to 9:16 range. [Source: AdsUploader Meta Size]
- **File**: JPG/PNG ≤30MB; video MP4 ≤4GB.
- **Character limits**: Primary text 125, Headline 40, Description 30.
- **Design implications**:
  - Marketplace users have high purchase intent — showcase the product clearly, not brand
  - Ad renders as a tile in listing grid with price/title overlay
  - Treat like a product-catalog card: single clear product, clean background (white/gray flat), no scrim needed, text optional

### Messenger ads

- **Inbox ads (chat list placement)**: 1080×1080px (1:1). JPG/PNG ≤30MB. [Source: AdsUploader Meta Size]
- **Home Story / Carousel on Messenger Home**: 600×600 min (same 1:1 spec as Inbox).
- **Sponsored Messages** (delivered to users with existing thread): 1.91:1 (1200×628) officially, but 1:1 also works.
- **Character limits**: Primary 125, Headline 40.
- **Design implications**: Messenger inbox ads render INLINE with conversations — UGC-style, high-contrast, single focal point performs best. Heavy text designs look out of place.

### Audience Network ads

- **Native + Banner**: 1:1 recommended (1200×628 also accepted); image ratios 16:9 through 9:16 accepted. Min 398×208. [Source: AdsUploader Meta Size]
- **Interstitial (full-screen)**: 9:16 vertical (1080×1920) preferred; also supports 1920×1080 and 1080×1080.
- **Rewarded video**: 9:16 preferred.
- **Character limits**: Primary 125, Headline 40, Description 30.
- **Design implications**: Audience Network shows ads in third-party apps (games, utilities). Treat like mobile web banner — keep it BOLD, iconic, and extremely simple. Text within the image should be ≥32px to remain readable at banner sizes.
- **Meta's 2026 advice** discourages Audience Network for brand-quality campaigns — the network has less context control. Use for broad-reach performance only.

### In-Stream Video ad (FB)

- **Dimensions**: 1920×1080 (16:9) or 1080×1080 (1:1); 16:9 is most native for this placement. [Source: Meta Biz Help, https://www.facebook.com/business/help/1199881793491951]
- **File**: MP4/MOV ≤4GB, **5–15 seconds optimal** (capped at 10 seconds max for mid-roll).
- **Character limits**: Primary 125, Headline 40, Description 30.
- **Design implications**: appears during someone else's video content. 16:9 feels native; anything else is a visual break. Brand in first 3 seconds (unskippable 3s before skip button).

### Instagram In-Stream / IGTV

- **Dimensions**: 1:1 or 4:5; 16:9 not supported on IG in-stream.
- **File**: MP4 ≤4GB, up to 60s.
- Otherwise: mirrors feed video ad specs.

### Instagram Explore ad

- **Dimensions**: 1080×1080 (1:1) recommended — blends natively into the grid. 4:5 and 1.91:1 also supported. [Source: AdsUploader Meta Size]
- **File**: JPG/PNG ≤30MB; video ≤4GB.
- **Character limits**: Grid view shows only the image with no text chrome until tapped. After tap, ad displays like a feed ad with full text fields (Primary 125, Headline 40).
- **Design implications**: Users are in "show me something new" mode. Ads that LOOK like organic Explore grid content (not ad-shaped) dramatically outperform. Avoid CTAs burned into image for grid — they look too salesy.

---

## Implementation checklist for Stitch

For each lever, these are the knobs the compositor should expose.

### 1. Image / scene parameters

- [ ] `aspect_ratio`: enum of `1:1`, `4:5`, `9:16`, `1.91:1`, `3:4`
- [ ] `platform_target`: enum of `ig_feed`, `ig_stories`, `ig_reels`, `ig_explore`, `fb_feed`, `fb_stories`, `fb_reels`, `fb_right_column`, `fb_marketplace`, `fb_messenger_inbox`, `fb_audience_network`, `fb_in_stream`
- [ ] `style_profile`: enum of `ugc_native` (pixel-imperfect, phone-angle, vertical), `studio_polish` (flat-lit, composed), `editorial` (negative space, type-forward), `pattern_interrupt` (meme / notification-style / unexpected framing)
- [ ] Subject placement: rule-of-thirds grid, center-safe for 3:4-crop derivatives (Reels covers)

### 2. Text readability (scrim system)

- [ ] `scrim_type`: enum of `none`, `bottom_gradient`, `full_darken`, `side_strip_left`, `side_strip_right`, `text_chip`
- [ ] `scrim_opacity`: 0–100; defaults by type (bottom_gradient: 0→75, full_darken: 25–35, side_strip: 75–90, text_chip: 80–90)
- [ ] `scrim_coverage`: % of canvas (bottom_gradient reaches 40–55% up from bottom; side_strip is 40–45% width)
- [ ] `scrim_color`: default `#000` at HSL opacity; allow brand-color tint via `scrim_tint_hue` with `tint_amount` (0–20%)
- [ ] Contrast enforcement: compositor should calculate WCAG ratio between text color and average scrim pixel; warn if <4.5:1 body / <3:1 headline.
- [ ] Optional `text_drop_shadow`: boolean + offset/blur/opacity (default y=4, blur=16, 40% black)
- [ ] Optional `text_stroke`: for Stories/Reels only; 2–3px black on white text

### 3. Text styling

- [ ] `font_family_headline`: default Inter Variable or Helvetica Neue Bold; allow selection from Anton, Oswald, Barlow Condensed, Söhne, etc.
- [ ] `font_family_body`: default Inter Variable; same pool
- [ ] `headline_weight`: 700/800/900; default 800
- [ ] `body_weight`: 400/500; default 400
- [ ] `headline_size_px`: auto-scale by aspect ratio. Defaults:
  - 1:1 → 96px, 4:5 → 112px, 9:16 → 140px, 1.91:1 → 64px
- [ ] `body_size_px`: 0.32 × headline size (default)
- [ ] `headline_letter_spacing`: -0.03em at ≥72px, 0 at 48–72px, +0.01em <48px
- [ ] `headline_line_height`: 1.0
- [ ] `body_line_height`: 1.35
- [ ] `max_chars_per_line`: enforce per canvas width (see table in Universal)
- [ ] `headline_word_count_max`: 5–7 (hard break if exceeded)

### 4. CTA buttons

- [ ] `render_in_image_cta`: boolean; default FALSE for all feed placements (platform renders its own)
- [ ] For Stories/Reels: `in_image_cta_type`: enum of `none`, `pointer_arrow`, `tap_prompt`, `pill_button`
- [ ] `pill_button_text`: passed-through CTA text matching platform CTA; min 12 chars max 20 chars for legibility
- [ ] `pill_button_size`: min 120×64px; default 200×80px for Stories/Reels
- [ ] `pill_button_position`: y between 1250–1500 for 9:16 (above the platform CTA bar)
- [ ] `pill_button_color`: default brand primary; text color auto-selects for WCAG AA against fill
- [ ] `pill_button_radius`: 50% (pill shape) or 16px (chip shape)
- [ ] Never render fake-clickable button in mid-canvas

### 5. Logo

- [ ] `render_logo`: boolean; compositor defaults should be:
  - Feed 1:1, 4:5: TRUE (optional, small)
  - Stories: FALSE (avatar renders in chrome)
  - Reels: FALSE (avatar + handle render in chrome)
  - Right Column: TRUE (only identity cue available)
  - Explore: FALSE (should look organic)
- [ ] `logo_position`: enum of `top_left`, `top_right`, `top_center`, `bottom_left`, `bottom_right`
- [ ] `logo_size_pct`: % of canvas width; default 6–8% for feed, 12–15% for right column
- [ ] `logo_background_treatment`: enum of `none`, `white_pill`, `dark_pill`, `scrim_only`
- [ ] `logo_margin_from_edge`: min 60px (Feed), 80px for 9:16 formats (respect safe zone)

### 6. Brand color

- [ ] `brand_color_primary`: hex
- [ ] `brand_color_secondary`: hex (optional)
- [ ] `brand_color_application`: enum of `cta_only`, `cta_and_accent`, `scrim_tint`, `full_background`
- [ ] Enforce max canvas area with brand-primary color at 15% for feed, 25% for Stories/Reels (more color tolerated on vertical formats)
- [ ] Contrast auto-check: warn if brand-primary CTA text fails WCAG against button fill

### 7. Copy fit

- [ ] Character limits (enforce per placement, see full table):
  - IG Feed: primary 125, headline 40
  - FB Feed: primary ~80 before truncation, headline 27
  - Stories (both): primary 125, headline 40
  - IG Reels Awareness: primary 44
  - IG Reels Traffic: primary 72
  - FB Reels: primary 40, headline 55
  - Reels Overlay: headline 10 (!)
  - Carousel ad-level: primary 125 IG / 80 FB
  - Carousel per-card: headline 45, description 18
  - Right Column: headline 40
  - Messenger Inbox: primary 125, headline 40
  - Audience Network: primary 125, headline 40, description 30
- [ ] Truncation preview: show where "... more" will cut (125 chars on IG; 80 on FB mobile)
- [ ] Hashtag count: ≤30 per IG caption, counts against 2,200 limit
- [ ] File size: soft-warn >10MB (slower delivery), hard-fail >30MB image / >4GB video
- [ ] File format: JPG/PNG image; MP4/MOV video (H.264 + AAC); GIF supported but treat as video

### 8. Platform conventions / chrome (safe zones)

Compositor must apply these inset margins as layout constraints:

- [ ] **1:1 Feed** (1080×1080): 100px inset all sides → safe 880×880 center
- [ ] **4:5 Feed** (1080×1350): 250px top and bottom, 60px sides → safe 960×850 center
- [ ] **1.91:1 Feed** (1200×630): 60px top/bottom, 120px sides → safe 960×510
- [ ] **9:16 Stories** (1080×1920): 250px top, 250px bottom, 65px sides → safe **1080×1420 center at y=250–1670**
- [ ] **9:16 Reels** (1080×1920): 270px top, **670px bottom**, 65px sides, **120px right rail** → safe **~960×980 center at y=270–1250, x=0–960**
- [ ] **Right Column** (1080×1080 on screen at 254×133): treat as small-asset; text overlay forbidden, logo 15% canvas required
- [ ] **Marketplace tile**: no scrim, clean product shot, treat as catalog card
- [ ] **Messenger Inbox tile**: 60px inset all sides (similar to Feed 1:1)
- [ ] Ultra-tall device handling (20:9+): critical content must stay within center 80% horizontally on 9:16 canvases (Meta applies smart-zoom or letterboxing)
- [ ] CTA bar zone (paid 9:16): y=1540–1680 reserved for platform-rendered CTA — don't compose critical content here even within the "safe" 1080×1420 area

### 9. Platform chrome rendering (reference for preview)

The compositor's preview should mock the chrome that wraps the image:

- **Feed preview**: render avatar (40px), page name, "Sponsored", image, reactions row, headline line, description line, platform CTA button. Chrome adds ~300px above and ~400px below the image canvas.
- **Stories preview**: render profile avatar + username in top 250px, reply bar in bottom 250px, optional CTA pill at y=1540.
- **Reels preview**: render creator handle top-left, Sponsored tag top-right, right rail action stack (like/comment/share/remix/audio), caption at bottom ~3 lines + audio attribution bar + music disc.

---

## Source conflict notes

- **Stories top/bottom safe margin**: sources give 155px, 158px, 250px, 270px, or 14% (~270px). **Chosen value: 250px** as the Ads Manager Guardrail value and the conservative production-safe default. Billo and 1ClickReport cite 270px (14% of 1920) as the 2026 unified-creative value; either 250 or 270 is defensible, 250 is broadly cited. [Source: Billo, https://billo.app/blog/meta-ads-safe-zones/ vs SellerPic, https://www.sellerpic.ai/blog/instagram-safe-zone]

- **Reels bottom margin**: sources range from 280px (minimum to avoid caption) to 440px (caption + audio) to 670px (35% of canvas, includes right rail and full chrome). **Chosen value: 670px** as the conservative, 2026-unified safe-zone value. The 280px figure is the absolute caption-only minimum and will fail on content with a long creator caption. [Source: AdsUploader Meta Safe Zones vs TryMyPost Reels 2026]

- **Reels right rail width**: sources cite 90px, 100px, 108px, 120px. **Chosen value: 120px** (conservative) given the audio disc + interaction icons in 2026.

- **FB Feed primary text truncation**: sources conflict — some say ~80 chars on mobile, others say 125. **Finding: truncation happens around 80 chars on mobile FB, 125 on IG**. Design the hook into the first 80 chars to cover both.

- **Carousel ad-level primary text**: AdManage says IG 125 / FB 80; AdsUploader says 80 across board. **Chosen: 80 chars to be safe** as the hook-zone before "... more."

- **4:5 carousel availability**: Manual-upload carousels default to 1:1 only; 4:5 is in Advantage+ catalog ads. Conflicting guidance from some template sites. [Source: AdsUploader Carousel confirms manual-carousel constraint.]

- **Right Column aspect ratio**: 1:1 is required as of 2026 per multiple 2026 guides; the legacy 1.91:1 horizontal is deprecated. [Source: Veuno Meta Ad Specs 2026]

- **20% text rule**: officially gone, but Meta's delivery system still deprioritizes text-heavy images. Treat as performance soft-penalty, not a rejection rule. [Source: SocialNewsDesk + Adzooma]

- **Reels audio bar**: enlarged ~50px in late 2025 per multiple sources; bottom dead zone has grown. The 670px value accommodates this. [Source: MergeImages Reels 2026]

---

## Sources

- [AdsUploader Meta Ads Size Guide 2026](https://adsuploader.com/blog/meta-ads-size)
- [AdsUploader Meta Ad Copy Specs 2026](https://adsuploader.com/blog/meta-ad-copy-specs)
- [AdsUploader Meta Ads Safe Zones](https://adsuploader.com/blog/meta-ads-safe-zones)
- [AdsUploader Meta Carousel Ads Guide](https://adsuploader.com/blog/meta-carousel-ads)
- [Billo Meta Ads Safe Zones 2026](https://billo.app/blog/meta-ads-safe-zones/)
- [1ClickReport Meta Ads Creative Safe Zones 2026](https://www.1clickreport.com/blog/meta-ads-creative-safe-zones-2026-guide)
- [AdManage Meta Carousel Ad Specs 2026](https://admanage.ai/blog/meta-carousel-ad-specs)
- [SellerPic Instagram Safe Zone & Reels Guide 2026](https://www.sellerpic.ai/blog/instagram-safe-zone)
- [TryMyPost Instagram Reels Safe Zones 2026](https://www.trymypost.com/blog/instagram-reels-safe-zones-text-placement-2026)
- [MergeImages IG Reels Dimensions 2026](https://mergeimages.net/blog/instagram-reels-dimensions-sizes-guide-2026)
- [Hootsuite Social Media Image Sizes 2026](https://blog.hootsuite.com/social-media-image-sizes-guide/)
- [Soona Meta Image Sizes 2026](https://soona.co/image-resizer/meta-image-size-specs)
- [Ryze AI FB Ad Sizes 2026](https://www.get-ryze.ai/blog/facebook-ad-sizes-complete-specs-guide-for-2026)
- [The Brief AI Meta Ad Specs 2026](https://www.thebrief.ai/blog/meta-ad-specs/)
- [Buffer Instagram Post Size Guide 2026](https://buffer.com/resources/instagram-image-size/)
- [Udonis FB Ad Specs 2026](https://www.blog.udonis.co/digital-marketing/facebook-ads/facebook-ad-specs)
- [Veuno Meta Ad Specs 2026](https://www.veuno.com/meta-ad-specs-your-guide-for-2026/)
- [Dezignz Meta CTA Options](https://dezignz.org/meta-cta-options/)
- [SearchEngineLand Custom CTA Offers](https://searchengineland.com/meta-custom-offers-instagram-ad-cta-444143)
- [Silver Spoon FB Ads Best Practices 2026](https://silverspoonagency.com/facebook-ads-best-practices/)
- [ScaledOn Andromeda Creatives 2026](https://scaledon.com/meta-andromeda-creatives-the-data-behind-the-biggest-ad-strategy-shift-in-2026/)
- [AdAmigo Color Impact Meta Ads](https://www.adamigo.ai/blog/how-colors-impact-meta-ad-results)
- [SocialNewsDesk 20% Rule Gone](https://www.socialnewsdesk.com/blog/facebooks-20-rule-is-no-more/)
- [Meta Business In-Stream Help](https://www.facebook.com/business/help/1199881793491951)
- [PostFast IG Post Size](https://postfa.st/sizes/instagram/feed)
- [Letter Counter IG Character Limits 2026](https://lettercounter.org/blog/instagram-character-limit-guide/)
- [Giovanni Perilli IG Formats 2026](https://giovanniperilli.com/en/blog/instagram-formats-in-2026-a-strategic-content-guide/)
- [Marpipe FB Ad Library Benchmarks](https://www.marpipe.com/blog/mastering-the-facebook-ad-library)
- [Devopus Typography Trends 2026](https://devopus.com/blog/most-popular-fonts-typography-trends-for-2026/)
- [DesignMonks Typography Trends 2026](https://www.designmonks.co/blog/typography-trends-2026)
