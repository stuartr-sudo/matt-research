# YouTube Design Spec — 2026

A compositor-implementation reference for every YouTube surface Stitch ships to. Numbers are hard-cited from official Google/YouTube documentation where available and flagged as "community consensus" or "no authoritative spec" otherwise. Spend disproportionate care on the 1280×720 thumbnail — it is YouTube's single highest-leverage compositional surface.

---

## Platform overview

YouTube is a **recommendation-and-search surface**, not a feed. The vast majority of YouTube's design-language decisions flow from a single fact: **the thumbnail is the ad**. The video itself is the product; the thumbnail is the entire acquisition channel. This inverts almost every convention from Instagram/LinkedIn/TikTok:

- **No scrim paradigm.** YouTube thumbnails almost never use a translucent gradient scrim behind text. The dominant paradigm is **opaque bold text with a heavy contrasting stroke + hard drop shadow** floating on top of the image — the "sticker on image" look pioneered by MrBeast and adopted by essentially every top-performing English-language creator.
- **Text is the visual.** Where Instagram photography uses sparse captions and feed ads use small 6-word headlines over scrims, YouTube thumbnails use **3-5 word headlines at 150–200px height** (at 1280×720), occupying 30–50% of the frame area. Text competes with the image, it does not overlay it politely.
- **Faces dominate.** Close-up human faces with exaggerated expressions (surprise, disgust, laughter, shock) are the strongest attention-getter. Most top thumbnails use a left-or-right-thirds face pairing with text on the opposite side.
- **Colour palette is tight.** Red, yellow, white, black, cyan are the YouTube thumbnail canon. Low-saturation brand palettes (pastels, taupes, muted tones) routinely underperform — their CTR penalty is well-documented in creator literature.
- **The title below the thumbnail is the CTA.** YouTube does not render a tap target button on thumbnails in the feed. The *video title text* below the thumbnail does that job. This means Stitch's thumbnail compositor does NOT need CTA buttons — but our title copywriter must treat the title string as the action-driver.
- **Shorts diverges.** Shorts behaves like TikTok: chrome-heavy vertical safe zones, no custom-thumbnail-in-feed (auto-plays from a video frame in the Shorts feed), and a whole second cover paradigm for *discovery outside the feed*.
- **Long-form video frames are different from thumbnails.** The first 3 seconds of a video are a *retention* surface, not a *click* surface — they should not replicate the thumbnail's text-heavy design.

Design-system implications for Stitch: thumbnail rendering is a distinct template family from every other platform. It should not inherit from the carousel/feed scrim-stack pipeline — it needs its own layer model (face cutout + bold type + stroke + shadow, no scrim).

---

## Universal YouTube conventions

### Thumbnail design philosophy (core chapter)

The "CTR-optimised thumbnail" pattern, derived from top channels in the creator-education literature, is remarkably consistent:

1. **Single subject dominance**: The primary subject (face or hero object) occupies **40–60% of the 1280×720 frame**. [Source: ThumbMagic, https://www.thumbmagic.co/blog/thumbnail-design-principles]
2. **Negative space 30–40%**: Space for the text block. Not "empty" — usually a flat high-contrast colour backdrop (a coloured blob behind the subject), not the raw photograph.
3. **Hard edge on the subject**: Faces and products are often background-removed and placed against a flat colour, not composited into the original scene. Depth-of-field or drop-shadow around the cut-out sells the separation.
4. **2–3 colour palette ceiling**: The whole thumbnail uses at most 2–3 colours outside of skin tones. [Source: ThumbMagic]
5. **Bottom 15% is unsafe**: The video-duration timestamp pill overlays the bottom-right. The progress bar overlays the bottom edge on watch-page hover-preview. Keep no critical elements in the lower 15% of the frame. [Source: ThumbMagic]
6. **Compose for 168×94**: If the thumbnail is unreadable at the sidebar suggested-video size (168×94px), it will fail. Engineers should enforce a compile-time downscale preview. [Source: Kapwing, https://www.kapwing.com/resources/youtube-thumbnail-sizes-2025-aspect-ratios-resolution-and-font/]

### Typography (the YT-thumbnail font canon)

The four-font canon (community consensus; there is no "official" Google font list):

| Font | Weight | Use | Notes |
|---|---|---|---|
| **Anton** | Regular (already very heavy) | Headline | Tall, condensed, free on Google Fonts. Modern default. |
| **Bebas Neue** | Regular/Bold | Headline | Tall, clean, legible at 168×94 downscale. Free on Google Fonts. |
| **Impact** | Regular | Headline | Classic "meme"/older-YT look. System font on Windows/macOS. |
| **Montserrat** | 900 (Black) | Headline | Rounder, brandable. Google Fonts. |
| **Oswald** | 700 (Bold) | Secondary headline | Condensed, pairs with Anton. |
| **Obelix Pro** | Regular | Numbers | The "MrBeast number font". Comic-style slab for "$10,000", "73%", "24 HRS". [Source: Touhfa, https://touhfa.art/blog/thumbnails/mrbeast-thumbnail-font-guide/] |
| **Inter** | 900 (Black) | Cleaner headline | Modern default for business/tech creators. |

**Sizes at 1280×720** [Source: NoteLM, https://www.notelm.ai/blog/youtube-thumbnail-text-tips]:
- Primary headline: **150–200 px** (≈ 20–28% of frame height)
- Secondary line / subtitle: **80–120 px**
- Tertiary details: **60–80 px**
- Absolute floor: **30 pt ≈ 40 px** [Source: SocialRails, https://socialrails.com/blog/youtube-thumbnail-size-dimensions-guide] — below this, text fails the 168×94 shrink test.

**Case**: 3–5 words total, ALL CAPS dominant. Tight kerning (≈ -20 to -40 in the optical scale). Line-height 0.9–1.0 (lines almost touching).

**Stroke (outline)** [Source: NoteLM]:
- Subtle: 2–4 px
- Standard: 4–8 px ← this is the default for Stitch
- Maximum-impact: 8–12 px
- Always choose the stroke colour to maximise L\* contrast against the background *behind the text*, not the image average. Black stroke on white fill is the canonical choice.

**Drop shadow** [Source: NoteLM]:
- Subtle: 40–60% opacity, 4–8 px distance, 8–12 px blur
- Bold (recommended for thumbnails): **80–100% opacity, 8–16 px distance, 0–4 px blur** — this is a *hard* shadow, not a soft UI shadow. It reads as a physical sticker.
- Shadow colour: `rgba(0,0,0,0.85)`, offset `(6px, 8px)`, blur `2px`. This is the "MrBeast shadow" — opaque, displaced, barely blurred. [Source: Touhfa]

**The full MrBeast text stack** (for Stitch to replicate): `fill: #FFFFFF → stroke: #000000 8–12px → drop-shadow: rgba(0,0,0,0.9) 8px 10px 2px`. No outer glow. No gradient. No bevel. [Source: Touhfa]

### Colour palette norms

YouTube thumbnails converge on a shortlist:

| Role | Hex | Use |
|---|---|---|
| Primary fill | `#FFFFFF` | Default text fill |
| Alt primary fill | `#FFFF00` | "Money / urgent / shocking" — use on 1 key word |
| Alt primary fill | `#FF0000` | "Warning / negative / dramatic" |
| Alt primary fill | `#00E5FF` (cyan) | Tech / gaming accent |
| Stroke | `#000000` | Default outline |
| Alt stroke | `#FFFFFF` | Only on dark/red backgrounds |
| Backdrop blob | `#FF0000` / `#FFCC00` / `#000000` | High-saturation solid behind face cut-out |
| MrBeast triad | `#228FDA` `#FF0000` `#FFFF00` | Canonical high-CTR palette |

[Source: Touhfa, https://touhfa.art/blog/thumbnails/mrbeast-thumbnail-font-guide/; community consensus across creator-education sources]

Brand colours from the brand kit should be **tested before use in thumbnails** — many brand palettes (muted, corporate) visibly underperform the canonical red/yellow/white palette. Stitch should offer a "brand-safe" vs "YT-native" thumbnail mode.

### Logo / watermark placement

- **Channel watermark overlay** (inside videos): YouTube renders this at a fixed position, typically **bottom-right of the video frame** during playback. Uploaded separately in YouTube Studio → Branding → Video watermark. Recommended upload: **150×150 px, transparent PNG, ≤1 MB**. [Source: YouTube Help, https://support.google.com/youtube/answer/2972003]
- **In-thumbnail logo**: Most top channels do *not* place the brand logo in the thumbnail — it competes with the subject and eats pixels. When present, it sits small (≤ 90 px tall) top-left or top-right, inside the text-safe area. Stitch default: **logo off for thumbnail, on for banner and ads**.
- **Channel avatar** (circular): 98×98 px display (mobile), 48×48 px in video comments, cropped from 800×800 upload. See "Channel avatar" below.

### CTA conventions

YouTube's CTA surface is **not** inside the thumbnail. The surface stack is:

1. **Video title text** below the thumbnail (100 char max, ~60 char visible) — this is the primary tap target / CTA copy.
2. **Subscribe button** watermark overlay during video playback (auto-shown, not designable).
3. **End screen elements** in the last 5–20 seconds (see End screen section).
4. **Info cards** pinned during playback (user-configured, not composited).
5. **For paid ads only**: the native YouTube "CTA banner" rendered below the video (≤10 chars) and the companion banner (300×60) beside it. These are NOT part of the uploaded creative — they are rendered by YouTube from Google Ads text fields.

Implication for Stitch: the thumbnail compositor produces NO button element. The copywriter must optimise the *title field* as the CTA. The ads compositor produces companion banners and CTA button copy as separate text fields, not baked into the video frame.

### Safe zones across surfaces

| Surface | Upload | Safe zone (all devices) | Notes |
|---|---|---|---|
| Long-form thumbnail | 1280×720 | Center **1100×620** (desktop), **960×540** (mobile) | Keep text inside. Duration pill bottom-right. [Source: SocialRails] |
| Shorts video | 1080×1920 | Center **900×1350** | Right ~140 px = interaction column. Bottom ~390 px = caption + handle. Top ~180 px = title/status chrome. [Source: Hopper HQ, https://www.hopperhq.com/blog/youtube-shorts-dimensions/] |
| Channel banner | 2560×1440 (or 2048×1152 min) | **1546×423** centred | Outside this zone is TV-only / desktop-only. [Source: Snappa, https://snappa.com/blog/youtube-channel-art-size/] |
| End screen | 1920×1080 | Inner 90% | Outer 10% margin for element cropping. [Source: YouTube Help] |
| Community post (16:9) | 1200×675 | Inner ~90% | Conservative margin. |
| Masthead (16:9 video) | 1920×1080 | Inner 90% | YouTube overlays headline/CTA elements — keep centre clear. |

### "First 3 seconds" video frame

Unlike the thumbnail, the first 3 seconds of a video are a **retention** surface (viewer has already clicked). It should:
- NOT replicate the thumbnail's text slab — this looks like an ad and causes drop-off.
- Open with motion (face movement, camera motion, product reveal).
- Keep any baked-in text to ≤ 1 line, ≤ 40 px height at 1920×1080.
- Reserve the bottom ~150 px for auto-captions if enabled in the rendered video.
- If Stitch auto-generates a "hook frame", treat it as a 16:9 video poster, NOT as a thumbnail — use cinematic typography (no stroke-and-shadow stack), smaller type, contextual composition.

---

## Video covers / thumbnails

### Long-form thumbnail — 16:9 (1280×720) [DEEP]

This is THE highest-leverage YouTube deliverable. Every other spec in this document is secondary.

**Technical**
- **Upload resolution**: 1280×720 standard. Up to 3840×2160 accepted; YouTube downscales for display. [Source: YouTube Help, https://support.google.com/youtube/answer/72431]
- **Aspect ratio**: **16:9 exactly**. Other ratios will be letterboxed or auto-cropped. Exception: podcast playlists accept 1:1. [Source: YouTube Help]
- **Minimum width**: 640 px.
- **File size**: **≤ 2 MB** (mobile upload path). Desktop upload accepts up to 50 MB but community guidance is to stay ≤ 2 MB for consistency. [Source: YouTube Help; SocialRails]
- **Formats accepted**: JPG, PNG, GIF, BMP. GIF is accepted but the first frame is used (no animation in feed). Stitch default: PNG for transparency-preserved face cutouts with alpha → flatten to JPG Q85 for upload.
- **Colour space**: sRGB, 24-bit. Not CMYK. [Source: SocialRails]

**Display sizes across placements** [Source: SocialRails]
| Placement | Display size |
|---|---|
| Home feed (desktop) | 210×118 to 360×202 |
| Watch-page suggested (desktop sidebar) | 168×94 |
| Search results (desktop) | 246×138 |
| Search results (mobile) | 180×101 |
| Mobile home feed | ~360–480 wide (device-dependent) |
| End-screen element | 300×300 minimum |

Rule: **if the design is unreadable at 168×94, reject it**. Stitch should auto-render a 168×94 preview tile next to every generated thumbnail.

**Platform chrome that overlays the design**
- **Duration pill**: Bottom-right corner. Approximate pixel footprint in a 1280×720 frame: roughly **120×40 px** (scales with player). It displays "10:42" on a semi-transparent black background with ~12 px inset from the right/bottom edges. Reserve an **unsafe zone of ~180×60 px at the bottom-right**.
- **"LIVE" badge** (if live): Bottom-left, ~90×32 px, red.
- **CC badge** (if captions): Varies, usually integrated into the duration pill area.
- **Hover progress bar preview** (watch page): Covers bottom ~2% of thumbnail.
- **Watched-red underline** (Home page, for rewatches): Bottom ~1% red bar showing % watched.
- **3-dot menu** (mobile feed): Top-right, ~44×44 px tap target.

Stitch's safe zone: **center 1100×620** (inner frame with ~90 px insets all round), with an additional **bottom-right ~180×60 exclusion** for the duration pill.

**Layout patterns (4 canonical templates)**
1. **Face + side-text** (most common): Face cutout 50–60% width on one side, 3–5 word headline in Anton/Bebas on the other side, coloured blob backdrop.
2. **Full-face + top/bottom banner text**: Face dominates, text in a stroke-and-shadow slab top-third or bottom-third.
3. **Object + headline**: Product/object centred, text as annotation with red circle or arrow pointing at it.
4. **Split frame**: Vertical or diagonal split with "before / after" or "vs" comparison, text in each half.

**Typography (specific for thumbnail compositor)**
- Headline: **Anton regular or Inter 900** at **170 px line-height 160 px**. Kerning -25. ALL CAPS.
- Fill: `#FFFFFF` (default), `#FFFF00` for 1 highlight word.
- Stroke: `#000000`, **8 px**. For Montserrat Black use 6 px (already chunky).
- Drop shadow: `rgba(0,0,0,0.9), offset (8px 10px), blur 2px` — hard MrBeast shadow.
- Max 3 lines. Max 5 words.
- Numbers ("$10K", "24 HRS", "73%"): **Obelix Pro at 180–220 px**, same stroke-and-shadow stack, can be rotated ±5° for energy.

**Annotations (optional layer)**
- Red/yellow arrow or circle calling out an element in the image.
- Stroke: 8–12 px, colour `#FF0000` or `#FFFF00`.
- Always drawn with the same drop shadow as text for visual consistency.

**Contrast rule (WCAG-inspired, not strict compliance)**
- Thumbnail text does not need to meet WCAG 4.5:1 for accessibility — nothing on YouTube thumbnails is a legal interactive element. BUT readability demands it anyway.
- Enforce `contrast(text-fill, stroke) ≥ 7:1` AND `contrast(stroke, nearest 40px of background) ≥ 3:1`. The stroke does the heavy lifting against variable backgrounds.

### Shorts cover — 9:16 (1080×1920)

**Technical**
- **Video upload**: 1080×1920 (9:16), H.264/AAC MP4, 30 or 60 fps, ≥ 8 Mbps bitrate. [Source: Hopper HQ]
- **Custom thumbnail upload**: Confusingly, the custom thumbnail for a Short is **1280×720 (16:9)**, not 9:16. YouTube crops a vertical slice of this to display inside the vertical player when the Short surfaces outside the Shorts feed (channel page, search, suggested). [Source: GrowthOS, https://growthos.in/blog/youtube-shorts-thumbnails-size; vidIQ, https://vidiq.com/blog/post/youtube-shorts-vertical-video/]
- Custom Shorts thumbnails currently must be uploaded via mobile (Studio app); desktop upload for Shorts thumbnails is rolling out but inconsistent as of 2026. [Source: vidIQ]
- File size: ≤ 2 MB.

**Two cover artefacts Stitch must produce**
1. **Shorts cover frame** (1080×1920, baked into the video first frame): This is what viewers see when the Short is paused / when it surfaces in the Shorts feed for ~250 ms before autoplay.
2. **Shorts thumbnail** (1280×720, custom upload): For search, suggested, channel page.

**Shorts video chrome (UI overlay zones)** [Source: Hopper HQ, https://www.hopperhq.com/blog/youtube-shorts-dimensions/]

| Zone | Pixels obscured | Content |
|---|---|---|
| Top | ≈ 180 px from top | Title, status icons |
| Bottom | ≈ 390 px from bottom | Channel handle, caption, CTA buttons |
| Right | ≈ 120–140 px from right | Like / comment / share / remix / more |
| Left | ≈ 60 px from left | Minimal (autoscroll hint) |

**Safe content area: center 900×1350** of the 1080×1920 frame. All faces, text, subtitles, brand marks must stay inside this box.

**Typography for Shorts cover frame**
- Headline: 80–120 px (smaller than long-form thumbnails because Shorts reads at larger display size).
- Position: Upper-middle or middle third of the safe zone — avoid the bottom third (caption/handle overlap).
- Same stroke-and-shadow stack as thumbnails.
- Captions burned into the video should be centred in the middle 40% vertical band (avoid top 20% and bottom 30%).

### Channel banner — 2048×1152 / 2560×1440

**Technical** [Source: Snappa, https://snappa.com/blog/youtube-channel-art-size/]
- **Upload (recommended)**: 2560×1440 px (16:9)
- **Upload (minimum)**: 2048×1152 px
- **File size**: ≤ 6 MB
- **Formats**: JPG, PNG
- **Safe zone (all devices)**: **1546×423 px** centred — ALL logos, text, faces must be inside this zone
- **Minimum-safe-zone (conservative)**: 1235×338 centred

**Device-specific crop zones** (approximate; YouTube does not publish pixel-exact crops)
| Device | Visible area of 2560×1440 |
|---|---|
| TV | Full 2560×1440 |
| Desktop browser | ~2560×423 (wide letterbox, crops top/bottom) |
| Tablet | ~1855×423 |
| Mobile | ~1546×423 (the safe zone) |

Strategy: treat the outer areas (outside 1546×423) as **decorative bleed only** — background colour, pattern continuation, or large-scale imagery. Never place critical elements there.

**Typography for banners**
- Headline (channel tagline): 60–100 px at 2560×1440 → scales to 20–30 px on mobile. Keep to 3–7 words.
- Geometric sans-serifs: Montserrat, Poppins, Lato, Inter at Bold/ExtraBold. [Source: The Inklusive, https://theinklusive.com/blog/best-youtube-fonts-guide/]
- Do NOT use Anton or Impact here — banner typography is brand-professional, not thumbnail-clickbait.
- Contrast: meet **WCAG 4.5:1** on banners — they are a brand surface, not a click surface, and viewers read them on TV at distance.

### Channel avatar — 800×800 circle

**Technical**
- **Upload**: 800×800 px minimum, 1:1 square, JPG/PNG ≤ 4 MB. [Source: Snappa]
- **Display**: Cropped to a **circle** at runtime. Critical: all composition must sit inside the inscribed circle (diameter 800 px).
- **Safe circle**: inner 720 px diameter to account for the white inner ring YouTube renders.
- **Small-size display**: 98×98 px (channel header mobile), 48×48 px (video card overlay), 24×24 px (comments). Must remain legible at 24 px.

**Design rules**
- Single mark: Logo, monogram, or tight face crop. No full wordmarks — they become unreadable at 24 px.
- Stroke: ≥ 4 px equivalent at 800 px for any symbol outline (scales to ≥ 0.12 px at 24 px — still perceptible).
- Background: Flat colour, ideally contrasting with both dark and light UI themes.

### End screen templates

**Technical** [Source: YouTube Help, https://support.google.com/youtube/answer/6388789]
- **Canvas**: 1920×1080 (16:9) — matches the video's last 5–20 seconds.
- **Duration**: End screens run in the last 5 to 20 seconds of a video ≥ 25 seconds total.
- **Max elements**: 4 interactive elements per end screen.
- **Safe area**: Inner 90% of frame (roughly 1728×972 centred). Elements too close to edges get cropped on some players.
- **Element shapes**: YouTube supports circular (subscribe, avatar) and rectangular (video / playlist) shapes. Video thumbnails shown in elements must be ≥ 300×300 px source.

**Design template guidance**
- Reserve element *slots* in the background video: do NOT render content under where the interactive squares will sit.
- Canonical 4-element layout: two video suggestions (left and centre, 16:9 rectangles), one playlist/subscribe circle (right), one channel subscribe circle (overlay or corner).
- Background: a continued scene from the video, reduced-saturation or blurred, with a clear "keep watching" cue.
- Do not place baked-in text where interactive elements will overlay — you will double-stack.

---

## Community posts

**Technical** [Source: Adobe Express, https://www.adobe.com/express/discover/sizes/youtube; ThumbnailCreator]
- **Supported types**: text, image, GIF, video, poll
- **Image dimensions (recommended)**: 1200×675 (16:9) or 1080×1080 (1:1)
- **Max image dimensions**: 1600×1600
- **Aspect ratio range supported**: 2:5 to 5:2 (allows narrow tall and wide landscape)
- **File size**: ≤ 16 MB
- **Multi-image**: Up to 5 images per post
- **GIF supported**: Yes (unlike thumbnails where the first frame is used)

**Design rules**
- Community posts appear in subscribers' home feed and on the channel Community tab. They render at roughly 500–700 px wide depending on viewport.
- Typography for baked-in text: ≥ 48 px at 1080×1080 so it's legible at feed size. Use the same 4.5:1 WCAG contrast target as banners — this is a brand surface, not a clickbait surface.
- Safe zone: inner 90%. No platform chrome overlays the image itself in community posts (unlike thumbnails), so you have the full frame.
- Polls: YouTube renders poll text from form fields, not from the image. Keep image uncluttered — the poll overlay is vertical text below the image.

---

## Paid ads

All YouTube paid ads share a few invariants:
- **YouTube renders CTA text and headlines as native UI elements** — these come from Google Ads text fields, NOT from the uploaded video/image. Do not bake them into the creative.
- **Video creative must support multiple aspect ratios** where noted (16:9 horizontal, 9:16 vertical, 1:1 square) to render across desktop/mobile/Shorts/outstream.
- **Headline ≤ 15 chars, CTA button ≤ 10 chars** is the canonical YouTube-ad copy budget for in-stream formats. [Source: AdNabu, https://blog.adnabu.com/google-ads/youtube-ad-specs/]

### YouTube Masthead — desktop + mobile + TV

Highest-reservation YouTube ad placement, home-feed hero, reservation-only via Google sales rep. [Source: Veuno, https://www.veuno.com/youtube-ad-specs-your-guide-for-2026/; Google Ads Help, https://support.google.com/google-ads/answer/9709826]

**Technical**
- **Video resolution**: 1920×1080 minimum, 16:9. 1920×1080 or higher recommended.
- **Autoplay duration**: ≤ 30 seconds (desktop); full duration mobile/TV.
- **Audio**: Muted on autoplay (desktop). User can unmute.
- **Copy limits** [Source: Veuno]:
  - Headline: **up to 23 chars**
  - Description (supporting): **up to 62 chars**
  - CTA button text: **up to 10 chars**
- **Final URL**: 1 required.
- **Channel icon** + **channel art** must be finalised ≥ 2–3 days before the masthead runs (Google requires lead time).

**Device-specific rendering** (responsive; YouTube composites the layout)
- **Desktop**: 16:9 widescreen video autoplays with headline + CTA button rendered to the right of the video in the hero slot.
- **Mobile**: Video plays in-line with headline + description below.
- **TV (YouTube on connected TV)**: Video plays full-bleed, with headline + supporting description overlaid.

**Design rules for the video asset**
- **No baked-in CTA** — YouTube renders the CTA button as UI chrome.
- **Brand logo visible by 1.5 s** — viewers scroll past the masthead in 2–4 s.
- **Safe zone**: keep key elements in inner 90% — bottom right on desktop may be crowded by CTA panel.
- Sound-off design: viewers watch muted. Use on-screen captions or text beats if audio carries key message.

### Skippable in-stream ad — first frame + video

[Source: AdNabu; Veuno; Google Ads Help, https://support.google.com/google-ads/answer/6055025]

**Technical**
- **Aspect ratios supported**: 16:9, 9:16 (Shorts/vertical inventory), 1:1 (feed inventory).
- **Resolutions**: 1920×1080 (H), 1080×1920 (V), 1080×1080 (sq). Up to 4K (3840×2160) accepted.
- **Duration**: 12 s minimum, 3 min (180 s) max; best practice 15–20 s for action, 60 s–3 min for consideration. Skippable after 5 s.
- **File formats**: MP4, MPG, MOV, AVI, WMV, FLV, WebM, 3GPP, ProRes, HEVC.
- **Max file size**: ≤ 256 GB / 12 hours — effectively unlimited.
- **Copy**: Headline ≤ 15 chars, CTA ≤ 10 chars (rendered by YouTube, not baked). Longer headline/description text also passed via Google Ads fields for companion banner.

**First-frame design rules**
- First **5 seconds are everything** (the skippable window). Brand, promise, and visual hook must land in 5 s.
- **Logo by 0–2 s**.
- Brand/product shown prominently in first 5 s.
- Don't repeat the YouTube UI — no fake skip buttons, no fake YouTube chrome.
- Safe zone: inner 90% of 1920×1080. The "Skip Ad" button sits bottom-right — reserve ~180×80 px exclusion zone there during the first 5 s.

### Bumper ad — 6-second first-frame

[Source: AdNabu; Veuno]

**Technical**
- **Duration**: ≤ 6 seconds (hard limit). Non-skippable.
- **Aspect ratios**: 16:9, 9:16, 1:1.
- **Resolution**: 1920×1080 etc.
- **Max file size**: 1 GB.
- **Copy**: Same as skippable in-stream.

**Design rules**
- Single idea. One product. One line.
- Logo in first second; last frame should be a brand lock-up hold for ≥ 1 s.
- Think "billboard on wheels" — design the creative as if it were a 6-second GIF poster.

### Non-skippable in-stream — first-frame

[Source: AdNabu; Cropink, https://cropink.com/youtube-ads-size]
- **Duration**: 7–15 s standard; up to 30 s on CTV (Connected TV).
- **Aspect ratios**: 16:9, 9:16, 1:1.
- **Resolution**: 1920×1080.
- **Copy**: Headline ≤ 15 chars, CTA ≤ 10 chars.
- Design rules: Same as skippable but with more narrative runway. Still brand by 2 s. No "skip ad" exclusion needed since there's no skip button.

### In-feed video ad (formerly Discovery) — cover image

[Source: AdNabu; Veuno]

Appears as a thumbnail + text block in search results, home feed, watch-page sidebar.

**Technical**
- **Cover image**: 1280×720 minimum (same as organic thumbnail), JPG/PNG.
- **Aspect ratios supported**: 16:9, 1:1, 4:3, 9:16, 2:3.
- **Copy**:
  - Headline: up to 100 chars (2 lines × ~50 chars visible in most placements).
  - Description: 2 lines × 35 chars.
- **Video**: Any length.

**Design rules**
- The cover image IS a thumbnail. Use full thumbnail design stack (bold headline, stroke, shadow, high-contrast colour).
- The ad copy text renders beside the thumbnail — do NOT duplicate it in the thumbnail.
- In-feed ads compete head-to-head with organic thumbnails in the same viewport. Thumbnail CTR discipline (168×94 test, 3–5 word max, MrBeast-style stack) applies here even more strictly than organic.

### Outstream ad — mobile-only, partner network

[Source: Veuno]

Appears on Google video partners (non-YouTube apps/sites). Mobile-only.

**Technical**
- **Logo**:
  - Aspect ratio: 1:1
  - Resolution: 200×200 px
  - Format: JPG / GIF / PNG
  - Max size: 200 KB
- **Copy**:
  - Headline: up to 80 chars
  - Description: up to 100 chars
  - CTA: up to 80 chars
- **Video**: plays muted, user taps to unmute.
- **Billing**: vCPM (charged for ≥ 2 s viewable).

**Design rules**
- Because this plays muted in-feed, captions must be baked into the video if audio is meaningful.
- Logo lock-up in first second.

### Companion banner — 300×60

[Source: AdNabu]

Renders beside the video on YouTube desktop watch pages when certain ad formats play. Stays visible after the video ends.

**Technical**
- **Size**: 300×60 px
- **File size**: ≤ 150 KB
- **Format**: JPG, GIF, PNG
- **GIF frame rate**: < 5 fps (no fast animation)

**Design rules**
- Primary CTA + logo + 3–6 word headline. Nothing else fits.
- Background colour must contrast with YouTube watch-page chrome (dark mode default).
- Typography: ≥ 18 px bold for headline; ≥ 14 px for supporting. No stroke-and-shadow stack here — this is a clean display ad, not a thumbnail.
- Brand logo height ≤ 40 px (leaves 20 px margin top/bottom).

### Display ad sizes (Google Display Network, served across YouTube + web)

Core sizes every Google Display campaign should support. [Source: Juiced Digital, https://juiceddigital.com/google-display-ad-sizes/; Udonis, https://www.blog.udonis.co/digital-marketing/google-ads/google-display-ad-sizes]

| Size | Name | Role | File size max | Best-use |
|---|---|---|---|---|
| **300×250** | Medium Rectangle ("MPU") | Desktop + mobile "workhorse" | 150 KB | Universal; highest inventory reach |
| **336×280** | Large Rectangle | Desktop in-article | 150 KB | Denser in-article placements |
| **728×90** | Leaderboard | Desktop header | 150 KB | Top-of-page, strong awareness |
| **300×600** | Half Page | Desktop sidebar | 150 KB | Premium sidebar, high-viewability |
| **970×250** | Billboard | Desktop hero | 150 KB | Premium brand awareness |
| **160×600** | Wide Skyscraper | Desktop sidebar | 150 KB | Legacy but still reaches |
| **320×50** | Mobile Banner | Mobile ubiquity | 150 KB | Mobile inventory workhorse |
| **320×100** | Large Mobile Banner | Mobile in-feed | 150 KB | Strong mobile CTR |

**Formats accepted**: GIF, JPG, PNG, HTML5. AMPHTML available for faster-loading variants. Animated GIFs < 150 KB allowed; HTML5 preferred for animation.

**Display ad design rules** (shared across all sizes)
- **Logo + headline + CTA button + product imagery** — four elements, no more.
- Headline ≤ 6 words, 18–28 px depending on ad size.
- CTA button: solid fill, WCAG 4.5:1 text contrast, explicit verb + noun ("Get Quote", "Shop Now"), ≥ 36 px tall on desktop, ≥ 44 px tall on mobile (tap target).
- Safe zone: 8 px inset from all edges.
- Frame rate ≤ 30 fps; animation ≤ 30 s total duration then must stop (Google policy).
- Brand colour for CTA button: high-saturation, contrasting with background.
- Do NOT imitate Google/YouTube UI chrome — policy violation.

---

## Implementation checklist for Stitch

A per-lever breakdown of what the compositor needs to parameterise. Each item is a config surface or template variant that needs to exist in code.

### 1. Image / scene
- [ ] Thumbnail template family must support **background-removed subject + flat colour blob backdrop** as a first-class layer model, not just photo-on-photo.
- [ ] Add a "face-detect + upscale" pre-processing pass — when a face is detected, crop and place it left or right thirds at 50–60% frame width.
- [ ] Shorts cover renders from the first frame of the video + an optional text overlay.
- [ ] Banner template assumes continuous-scroll imagery from center 1546×423 outward to the bleed.
- [ ] End-screen templates must reserve 4 element slots (two 16:9, two circles) with NO content under those slots.

### 2. Text readability
- [ ] Thumbnail text renderer: opaque fill + **configurable stroke (2–12 px)** + **hard drop shadow (configurable offset, blur, opacity)**. No translucent scrim layer.
- [ ] Enforce 168×94 downscale preview at render time — reject if unreadable.
- [ ] For banners and community posts: enforce WCAG 4.5:1 contrast.
- [ ] For in-ad copy (companion banner, display ads): enforce WCAG 4.5:1 on body and 3:1 on CTA button.

### 3. Text styling
- [ ] Font registry: add **Anton, Bebas Neue, Montserrat Black (900), Oswald Bold (700), Obelix Pro, Inter Black (900)** for thumbnail/Shorts surfaces.
- [ ] Font registry: add **Montserrat, Poppins, Lato, Inter (Bold/ExtraBold)** for banner/community surfaces.
- [ ] Stroke presets:
  - `subtle`: 3 px
  - `standard`: 8 px (default thumbnail)
  - `max`: 12 px
- [ ] Drop shadow presets:
  - `mrbeast`: rgba(0,0,0,0.9), offset (8,10), blur 2
  - `subtle`: rgba(0,0,0,0.5), offset (4,6), blur 10
- [ ] Default thumbnail headline size: **170 px line-height 160 px, ALL CAPS, letter-spacing -25** at 1280×720.
- [ ] Number highlight mode: swap to Obelix Pro 180–220 px for numeric words.
- [ ] Colour palette presets: `yt-canonical` (white / yellow / red + black stroke), `yt-tech` (cyan + white + black), `brand-kit` (user-defined, with "brand-safe thumbnail" warning if palette is low-saturation).

### 4. CTA buttons
- [ ] Thumbnail compositor: **no CTA button layer**. Title-field copywriter optimises the title string as CTA.
- [ ] Display ad compositor: CTA button is a separate required element with verb+noun, ≥ 36 px tall desktop / 44 px tall mobile, solid fill, 4.5:1 text contrast.
- [ ] Companion banner (300×60): CTA text baked into the banner, ≥ 18 px bold, 3–6 word headline.
- [ ] In-stream video ad: no baked CTA — pass CTA text (≤ 10 chars) via Google Ads fields only.

### 5. Logo
- [ ] Thumbnail: logo OFF by default. If user forces on, ≤ 90 px tall, top-left or top-right inside text-safe zone.
- [ ] Banner: logo prominent, inside 1546×423 safe zone.
- [ ] Channel avatar: render as inscribed-circle mark at 800×800, test legibility at 24×24.
- [ ] Display ad: logo 40–80 px tall, top-left or top-right, always inside 8 px edge inset.
- [ ] In-video watermark: separate 150×150 transparent PNG asset in the brand kit.

### 6. Brand colour application
- [ ] Thumbnail "brand-safe" mode: uses brand primary as a **backdrop blob** (not text fill) behind the subject; text stays white + black stroke.
- [ ] Thumbnail "YT-native" mode: overrides brand palette with canonical white/yellow/red — offer A/B switch.
- [ ] Banner: brand primary as background gradient base; accent for tagline text.
- [ ] Display ads: brand primary for CTA button fill.

### 7. Copy fit
Enforce per-surface limits at the text-input layer (truncate + warn):

| Surface | Field | Max chars |
|---|---|---|
| Video title | title | 100 (60 visible in feed) |
| Video description | description | 5000 (first 100–150 above the fold) |
| Video tags | tags (total) | 500 |
| Thumbnail headline text | baked text | 30 (≈ 3–5 words) |
| Shorts cover headline | baked text | 25 |
| Masthead | headline | 23 |
| Masthead | description | 62 |
| Masthead | CTA button | 10 |
| In-stream | headline | 15 |
| In-stream | CTA button | 10 |
| In-feed ad | headline | 100 (2×50 visible) |
| In-feed ad | description | 70 (2×35) |
| Outstream | headline | 80 |
| Outstream | description | 100 |
| Outstream | CTA | 80 |
| Companion banner (300×60) | baked headline | 20 |
| Community post | text | 8000 (platform-documented) |

### 8. Platform chrome / safe zones
Hard-code these exclusion zones in the compositor layout engine:

| Surface | Safe zone (content) | Exclusion zones |
|---|---|---|
| Long-form thumbnail (1280×720) | center 1100×620 | bottom-right 180×60 (duration pill) |
| Long-form thumbnail (mobile-safe) | center 960×540 | same |
| Shorts cover (1080×1920) | center 900×1350 | right 140 (buttons), bottom 390 (caption/handle), top 180 (title) |
| Banner (2560×1440) | center 1546×423 | everything outside is bleed-only |
| Banner (conservative) | center 1235×338 | — |
| End screen (1920×1080) | inner 90% | reserve element slots per chosen layout |
| Community post | inner 90% | none |
| Masthead video | inner 90% | bottom-right CTA chrome |
| Skippable in-stream first 5 s | inner 90% | bottom-right 180×80 (Skip button) |
| Companion banner (300×60) | inset 6 px all sides | — |
| Display ads | inset 8 px all sides | — |

### Rendering pipeline notes
- Thumbnails: render at 1280×720 PNG, flatten to JPG Q85, enforce ≤ 2 MB.
- Shorts: dual-render — 1280×720 custom thumbnail + 1080×1920 in-video cover frame.
- Banners: render at 2560×1440 PNG, accept ≤ 6 MB, sRGB only.
- Avatars: render at 800×800 PNG with transparent corners (YouTube masks to circle — transparency means no white ring artefact).
- Display ads: render all 8 core sizes from a single source, ≤ 150 KB each, prefer HTML5 over GIF for animation.

---

## Sources

- YouTube Help — Add a thumbnail: https://support.google.com/youtube/answer/72431
- YouTube Help — Channel specs: https://support.google.com/youtube/answer/2972003
- YouTube Help — End screens: https://support.google.com/youtube/answer/6388789
- Google Ads Help — Masthead: https://support.google.com/google-ads/answer/9709826
- Google Ads Help — Skippable in-stream: https://support.google.com/google-ads/answer/6055025
- SocialRails 2026 thumbnail guide: https://socialrails.com/blog/youtube-thumbnail-size-dimensions-guide
- Kapwing 2025 thumbnail guide: https://www.kapwing.com/resources/youtube-thumbnail-sizes-2025-aspect-ratios-resolution-and-font/
- NoteLM YouTube thumbnail text tips (2026): https://www.notelm.ai/blog/youtube-thumbnail-text-tips
- The Inklusive YouTube fonts 2025-26: https://theinklusive.com/blog/best-youtube-fonts-guide/
- ThumbMagic design principles (2026): https://www.thumbmagic.co/blog/thumbnail-design-principles
- Touhfa MrBeast thumbnail font (2026): https://touhfa.art/blog/thumbnails/mrbeast-thumbnail-font-guide/
- Snappa 2026 channel-art guide: https://snappa.com/blog/youtube-channel-art-size/
- Hopper HQ Shorts dimensions (2026): https://www.hopperhq.com/blog/youtube-shorts-dimensions/
- vidIQ Shorts specs (2026): https://vidiq.com/blog/post/youtube-shorts-vertical-video/
- vidIQ thumbnail measurements (2026): https://vidiq.com/blog/post/youtube-thumbnail-size-measurements/
- GrowthOS Shorts thumbnails: https://growthos.in/blog/youtube-shorts-thumbnails-size
- AdNabu YouTube ad specs 2026: https://blog.adnabu.com/google-ads/youtube-ad-specs/
- Cropink YouTube ad specs 2026: https://cropink.com/youtube-ads-size
- Veuno YouTube ad specs 2026: https://www.veuno.com/youtube-ad-specs-your-guide-for-2026/
- Superside YouTube ad specs 2026: https://www.superside.com/blog/youtube-ads-specs
- Juiced Digital Google Display ad sizes 2026: https://juiceddigital.com/google-display-ad-sizes/
- Udonis Google Display ad sizes 2026: https://www.blog.udonis.co/digital-marketing/google-ads/google-display-ad-sizes
- Adobe Express YouTube image sizes: https://www.adobe.com/express/discover/sizes/youtube
