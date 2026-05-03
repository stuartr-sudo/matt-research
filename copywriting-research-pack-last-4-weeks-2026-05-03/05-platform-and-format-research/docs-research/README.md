# Stitch Compositor Research — 2026

Platform-specific design specs for Stitch's post / carousel / paid-ad compositors. Each doc covers all 8 lever categories (image, scrim, type, CTA, logo, brand colour, copy fit, platform chrome) for every aspect ratio that platform supports.

## Files

| Platform | Spec | Words | Focus |
|---|---|---|---|
| LinkedIn | [linkedin-spec.md](./linkedin-spec.md) | 6,480 | B2B feed, document carousels, sponsored content |
| Meta (IG + FB) | [meta-spec.md](./meta-spec.md) | 6,617 | Most placements (10+), Stories/Reels safe zones |
| TikTok | [tiktok-spec.md](./tiktok-spec.md) | 5,400 | "Make TikToks not Ads", aggressive chrome insets |
| YouTube | [youtube-spec.md](./youtube-spec.md) | 5,810 | Thumbnail-as-CTA, no scrim paradigm |

Each doc ends with an **Implementation checklist** section — that's where to start when updating Stitch's compositors.

## Cross-platform takeaways

**1. Font canon is narrower than the current Stitch font registry.** Three fonts cover ~80% of professional use across all four platforms: Inter (universal body + UI), a condensed display (Anton / Bebas Neue / TikTok Sans for hooks), and a thumbnail-headline display (Anton / Inter Black / Obelix Pro for YouTube numbers). Montserrat and Poppins now read as amateur on LinkedIn and Meta — should be deprioritised in the registry.

**2. The scrim paradigm splits in two.** LinkedIn and Meta want scrim+text overlays; TikTok wants local pills not full-frame gradients; YouTube thumbnails use NO scrim — they use big text with heavy stroke (8px) plus hard drop shadow. This is a different layer model and should probably be a separate compositor template family in code.

**3. CTA duplication is the #1 amateur tell on every platform.** All four platforms render their own CTA button below the image (LinkedIn Sponsored Content, Meta ads, TikTok In-Feed, YouTube TrueView). In-image CTAs should fire ONLY for organic posts and final carousel cards — never sponsored single-image ads. Worth a dedicated config flag.

**4. Logo placement should be context-aware.** Where the platform renders the page avatar in chrome (Meta Stories/Reels, TikTok, YouTube Shorts), the in-image logo is redundant and reads cluttered. Default rule: omit in-image logo when avatar appears in chrome; keep for thumbnails, document posts, and right-column ads where no avatar shows.

**5. Safe zones are the most-violated rule.** TikTok eats up to 520px bottom (Video Shopping Ads). Meta Reels eats 670px bottom (290px more than Stories — the most common mistake). YouTube Shorts leaves only 900×1350 of usable frame. The compositor needs a per-placement `safe_inset = { top, right, bottom, left }` config and should refuse to render text outside it.

**6. Character limits vary wildly by placement, not just by platform.**
- Meta Reels Overlay headline: 10 chars
- YouTube ad CTA: 10 chars
- LinkedIn Lead Gen headline: 30 chars (drops from 70)
- TikTok carousel title: 40 chars
- IG Reels Awareness primary: 44 chars

Hard-coded character limits per format need to be enforced at brief-generation, not at layout — current Stitch likely catches these at compose time, which forces silent truncation.

**7. WCAG 4.5:1 should be a render-blocking validator, not a recommendation.** All four spec docs flag contrast as the single highest-leverage readability lever. Refusing to render below 4.5:1 (body) / 3:1 (headlines >18pt) prevents the "text disappears into image" failure mode entirely.

## Suggested implementation order

The user proposed optimising one format at a time in this order: image prompt → scrim/text → headline sizing → CTA → logo → focal-point → platform conventions. Recommend starting with **Meta 4:5 Feed** (highest paid-ad volume, dominant format) using meta-spec.md → "Feed image ad — 4:5" section as the source of truth.

Then either:
- **Breadth-first**: ship the 8-lever upgrade for Meta 4:5, then clone the pattern to LinkedIn 1:1, TikTok 9:16, YouTube thumbnail.
- **Depth-first**: complete every Meta placement before moving platforms (10+ placements, faster iteration since the compositor stays loaded in your head).

Breadth-first probably wins — it gets all four platforms to a baseline before any one is polished, which derisks the work.

## Source quality notes

- All specs are dated 2025/2026 where possible.
- Source conflicts are flagged inline in each doc with the conservative value chosen.
- Official platform help pages cited where available; third-party guides used where official docs are missing or vague (especially for safe zones, which platforms rarely publish exact pixels for).
- Each doc has an "Ambiguity flags" section — read those before treating any number as canonical.
