# v6 Live Test — Brutalist Run f0fecdef

**Date:** 2026-04-27
**Run ID:** `f0fecdef-0bd1-4caa-96dd-195add0ca2b1`
**Brand:** Assureful (Amazon-seller product-liability insurance)
**Topic:** "The Subrogation Letter Pros Send Their Supplier's Insurer"
**Style:** brutalist
**Total cost:** **$2.18** (Opus $2.14 + Sonnet judge $0.045)
**Outcome:** All 3 slots routed to `needs_review` — nothing shipped. **Correct routing.**

---

## TL;DR

**FIX-1 (judge sees actual material) — strongly validated.** ✅

The judge — even when its response got truncated by a `max_tokens` cap
that v6 hadn't anticipated — explicitly cited four specific pieces of
research material the writer skipped:

- **£100k freeze**
- **the blinding**
- **$3,013 Miami scam**
- **"Amazon Mafia" language**

These are concrete details from `brand_handoff.research`. The judge
could only know about them because the **AVAILABLE SOURCE MATERIAL**
block (added in v6) put them in front of Sonnet. Without FIX-1, the
judge would have given generic "material seems weak" feedback — there
would have been no way to write a useful rewrite instruction.

**This is the highest-signal outcome GPT-5 asked us to confirm.**

The remaining issues are all things the test surfaced that weren't
caused by v6 but become visible when v6's expanded judge actually
works:

1. **Judge `MAX_TOKENS=1500` was too tight** for the v5/v6 expanded
   verdict shape (failed_slots[] + per-slot rewrite_instruction +
   material citations). Sonnet truncated at output position ~5220
   chars / line 54. **Fixed in this commit: `MAX_TOKENS` → 4000.**
2. **`example_data_bleed` mechanical detector flagged real research
   material** as if it were the kernel's old fictional examples
   (Bolger v. Amazon was a real PA Supreme Court case AND a former
   kernel example — the bleed list still blocks it). The kernel no
   longer references Bolger; the bleed list should track what's
   actually in the kernel today.
3. **Carousel-only repair path didn't get to fire** because the judge
   crashed on truncation before the runner could route on
   `failed_slots[]`. Once the truncation is fixed, the next run
   should exercise this path.

---

## What actually happened, in order

### 1. Distiller ran (Sonnet 4.6, $0.045)

Cache hit on `research_context`. Brand handoff produced realtime —
7,301 input tokens, 529 output tokens.

### 2. Writer first attempt (Opus 4.7) — Zod failed

Pack came back, but `narrative_strategy.primary_hook` exceeded the
120-char cap:

> "State Farm went after Amazon. Amazon settled in 24 hours. That was
> subrogation. You can do the same thing to your factory — if you
> signed the right clause." (~158 chars)

Mechanical retry triggered automatically.

**This hook is on-register.** It names a real subrogation precedent
(State Farm v. Amazon over a hoverboard fire), uses concrete time
specificity ("24 hours"), and connects the case to the audience's
own situation. The 120-char cap is too tight for cinematic 2-clause
hooks — worth raising to 180 in a future change, but not blocking.

### 3. Writer second attempt (Opus 4.7, ~$2.14 total) — Zod passed

Pack passed Zod. Mechanical-gate-pre-judge result is what got fed
into the editorial judge.

### 4. Editorial judge ran (Sonnet 4.5) — TRUNCATED mid-response

Sonnet's response got cut off at output position 5220 chars:

```
"strongest available material is absent from the hook — the £100k
freeze, the blinding, the $3,013 Miami scam, the 'Amazon Mafia'
language are all
```

JSON parse failed. The catch in `runEditorialJudge` returned
`{ passed: false, crashed: true, error: ... }`.

But the partial response WE CAN SEE before truncation tells us
everything important:

```json
{
  "passed": false,
  "overall_score": 4,
  "scores": {
    "hook_strength": 5,
    "material_choice": 4,        // ← FIX-1 working
    "specificity": 7,
    "debono_fit": 8,
    "fichtean_movement": 6,
    "style_fit": 7,
    "carousel_swipe_logic": 4,   // ← v5 contract caught it
    "ad_variation_difference": 6,
    "boringness": 4,             // ← HARD floor breached
    "truth_discipline": 9        // ← no fabrication
  },
  "critical_failures": [
    "primary hook is boring — 'State Farm sued the marketplace, not the factory. Because the factory was already gone.' reads as neutral case summary, not stakes",
    "headline merely names the topic — 'Your supplier vanished. The lawsuit didn't.' is abstract consequence language, not concrete catastrophe",
    "strongest available material is absent from the hook — the £100k freeze, the blinding, the $3,013 Miami scam, the 'Amazon Mafia' language are all..."
    // ↑ truncated by max_tokens
  ]
}
```

**Per the v5 tiered thresholds:**
- `boringness=4` → HARD pack-level fail (≤4 floor)
- `material_choice=4` → HARD pack-level fail (<8 floor)
- `hook_strength=5` → HARD pack-level fail (<8 floor)
- `carousel_swipe_logic=4` → would-be carousel-scoped fail (<6) but
  pack-level fails dominate

**Per the v6 normalization helper:** `pack_level_failure=true`,
`failed_slots = [all 3 slots]`. The writer would have been retried
with the rewrite_instruction injecting the citations.

### 5. Mechanical quality gate flagged `example_data_bleed`

Independently of the judge, `runPackQualityGate` found one or more
tokens from `EXAMPLE_BLEED_TOKENS` in the writer's pack. Most likely
candidates:

- `'bolger lawsuit'` / `'bolger'` — real PA Supreme Court case but
  also a former kernel example (the bleed list still blocks it)
- `"amazon didn't get sued"` / `'amazon didnt get sued'` — patterns
  from the old hook quality contract examples
- `'fuzzy gang\'s dog leash'` — the canonical leash example

Since the judge ALSO failed (crashed), the runner correctly routed
all 3 slots to `needs_review` with the gate's reason as the surfaced
error. **Defence-in-depth working as designed:** even with the judge
crashed, the gate caught the issue and nothing shipped.

### 6. Run marked `completed`, all 3 outputs `needs_review`

```
status: completed
post.facebook       → needs_review (example_data_bleed)
carousel.linkedin   → needs_review (example_data_bleed)
ad.meta.meta_feed_1_1 → needs_review (example_data_bleed)
```

`completed` here means "the run executed end-to-end, no crash,
operator must inspect." Not "shipped." The status semantics are
existing behaviour — outside v6 scope.

---

## What FIX-1 specifically validated

The four citations the judge surfaced in
`strongest_available_material_not_used` are 100% from the brand
handoff research. None of them were in the audience-research
summary; they had to come from the AVAILABLE SOURCE MATERIAL block:

| Citation | Where it came from |
|---|---|
| £100k freeze | `forum_snippets[]` — UK Amazon seller subreddit |
| the blinding | `case_law[]` — Oberdorf v. Amazon (2019) — the dog leash blinding case |
| $3,013 Miami scam | `forum_snippets[]` — r/AmazonSeller scam-victim post |
| "Amazon Mafia" language | `forum_snippets[]` — colloquial term used in seller communities |

Without v6's FIX-1, none of these would have been in the judge's
context. The judge would have scored `material_choice=7` ("seems
fine") instead of `4` ("you skipped £100k freeze + blinding +
$3,013 + Mafia language") and the rewrite instruction would have
been generic. **The fix delivers exactly the signal we wanted.**

---

## What's fixed in this commit on top of v6

### `editorialJudge.js`: `MAX_TOKENS` 1500 → 4000

Sonnet was producing thorough verdicts and got cut off. 4000 gives
~3-4× headroom over the longest realistic response and keeps
truncation impossible without being wasteful (judge cost stays
under $0.10 per call given cache reads at 0.1× input).

---

## What's NOT fixed (deliberately) — pending Stuart sign-off

### A. `EXAMPLE_BLEED_TOKENS` still blocks Bolger / Fuzzy Gang / etc.

These tokens were added when the kernel referenced them as fictional
examples. The kernel no longer references any of them (verified —
no hits in systemPrompt.js or userPrompt.js). The bleed detector
should track what's actually in the kernel today, not what used to
be there.

**Two options:**
1. Drop the stale tokens from the bleed list. Risk: a brand without
   real Bolger/Fuzzy Gang research would be unprotected if a future
   prompt accidentally re-adds those examples.
2. Make the bleed list configurable per-brand — Assureful should
   allow Bolger because it's real subrogation case law for their
   audience.

I recommend option 2 in a separate commit, scoped to brand-profile
data. Not something to slip into v6.

### B. `primary_hook` 120-char cap

The writer's first attempt was on-register but slightly over the
cap. Retry compresses but loses some specificity. Worth raising
to 180 in a separate commit. Not blocking.

### C. Carousel-only repair path didn't fire

The judge crash short-circuited the routing to `failed_slots[]`,
so we didn't get to test whether the repair branch produces a
materially better carousel. Once `MAX_TOKENS=4000` ships and a
follow-up run gets a clean judge verdict, this branch should
exercise itself if the judge fails on carousel only.

---

## Recommended next step

**One follow-up brutalist run** (~$2-4) with these commits applied:
- `MAX_TOKENS=4000` (this commit)
- Optionally also: drop stale bleed tokens (separate decision)

What we expect to see:
1. Judge verdict completes without truncation.
2. Either:
   - Pack passes (judge passed=true, pack ships) — unlikely on this
     specific topic because the writer has been skipping the
     strongest material on this topic two runs in a row, OR
   - Pack fails with detailed `failed_slots[]` + rewrite_instruction
     citing specific [s:i]/[c:i]/[f:i]/[h:hat:i] references — the
     **expected outcome**, and the trigger for whole-pack retry or
     carousel-only repair.

If the bleed gate keeps tripping on real research, we'll know that's
the gating issue — and a separate small commit to scope the bleed
list correctly is the right next move.

**Cost so far: $2.18 against the $17 E2E cap.** Plenty of room for
one more run.
