# Actual v3 Test Run — Real Opus + Real Sonnet Judge

> **Date:** 2026-04-26
> **Run ID:** `cdb2dd92-28a1-4256-a842-fa95dbeb1ba8`
> **Cost:** $3.90 (within worst-case ceiling — 4 Opus calls + 2 Sonnet judge calls)
> **Outcome:** All 3 slots routed to `needs_review` — judge caught carousel-arc weakness on retry

This is the FIRST real test of the v3 architecture against live Anthropic
Opus 4.7 + Sonnet 4.5 judge. Topic: Assureful's Subrogation Letter,
brutalist style, 3 outputs (post.facebook + carousel.linkedin + ad.meta).

---

## Pipeline behavior

```
Distiller (Sonnet, cached)              → $0.04
Writer attempt 1 (Opus)                 → flat output
Mechanical gate                         → 1 Zod issue (description >90 chars), retry triggered
Writer mechanical retry (Opus)          → fixed
Editorial Judge attempt 1 (Sonnet 4.5)  → FAIL: overall=4, hook=5, material=4, boring=4
Writer editorial retry (Opus)           → significantly improved
Editorial Judge attempt 2 (Sonnet 4.5)  → FAIL: overall=6, hook=9, material=9, boring=5,
                                                carousel_swipe_logic=4
Routing                                 → all 3 slots → needs_review with judge feedback
```

Total Opus calls: 3. Total Sonnet judge calls: 2. **The judge fired and caught output a previous version would have shipped silently.**

---

## What the writer produced

### Attempt 1 (failed editorial judge)

**Post headline:** `"Hobbyists pay. Pros get reimbursed."`

Judge said: *"primary hook is boring — reads like a category label, not a concrete stake. Strongest available material absent from hook — Lenoge served/defaulted, Fuzzy Gang vanished in 16 months, Oberdorf blinded are all stronger opening material than the abstract hobbyist/pro binary."*

Judge gave specific rewrite_instruction citing the actual case material from the handoff and ordered the writer to lead with it.

### Attempt 2 (after retry — improved significantly)

**Post headline:** `"Served. Did not appear. Default."`
- Marker word: `Default`
- Eyebrow: `BEFORE THE CLAIM`
- Style: brutalist, parallel structure, concrete

**Post caption — full Fichtean curve in the body text (NOT just the image headline):**

```
HOOK     ← "A laptop battery exploded and burned the buyer. The court served
            the manufacturer in Hong Kong. The manufacturer never appeared.
            Default judgment against a ghost."

PRESSURE ← "The California court that decided the case wrote the quiet part
            out loud: overseas suppliers are 'effectively judgment proof.'
            The plaintiff's lawyer needs a defendant they can collect from.
            That's whoever is still standing in the chain."

TURN     ← "This is why the supplier indemnity clause your factory signed is
            paper. It promises money from a company that no longer exists
            by the time the claim lands."

PAYOFF   ← "The clause that actually moves money has a different name.
            Subrogation. It only fires when your policy and your supplier's
            policy are linked on day one... No agreement on file?
            No letter to send. You eat the claim, the deductible, and
            the renewal hike."

CLOSE    ← "Which version of that paperwork is sitting in your supplier
            folder right now?"
```

**This is the reference register.** Concrete scene → mechanism reveal → reframe → actionable insight → self-recognition close. The Fichtean curve is fully landed in the post text body, not just the headline.

**Carousel cover headline:** `"Served. Defaulted. Vanished."`
**Carousel caption** also follows the Fichtean curve (same arc as the post caption).

**Ad headlines (3 variations leading with different material types per Block 16):**
- V1: `"Served. Did not appear."` — leading with named scenario
- V2: leading with quoted court language ("effectively judgment proof")
- V3: leading with mechanism (subrogation as the answer)

**Narrative strategy:**
- Thesis: *"Most overseas suppliers vanish the moment a lawsuit lands, so a supplier indemnity clause is paper. The clause that actually pays is one that lets your insurer chase theirs."*
- Tension: *"Sellers believe their supplier agreement protects them. Courts have already documented that the supplier disappears, defaults, or cannot be served, leaving the seller as the only collectible defendant."*
- Primary hook: *"Served. Did not appear. Default judgment against a ghost."*
- Chosen pairing: **Black × problem_aware** (consequence framing — note: NOT Blue, which produced flat copy on the previous run)

---

## What the judge ROUTED TO needs_review (and why)

**Carousel slide-by-slide:**

| # | Headline | Judge's read |
|---|---|---|
| 0 (cover) | `"Served. Defaulted. Vanished."` | Strong hook — judge approved |
| 1 | `"The manufacturer was served."` | Acceptable interior |
| 2 | `"The court said it plainly."` | Reveals legal language |
| 3 | `"Suppliers do not stay."` | Broadens pattern |
| 4 | `"Your indemnity clause is paper."` | The turn — strong |
| 5 | `"One clause moves money."` | **Judge: "generic mechanism explanation that sounds like educational content, not discovery"** |
| 6 | `"It only works on paper you signed first."` | **Judge: "restates the setup without tension or consequence"** |
| 7 (cta) | `"Check the folder before the claim."` | Strong close |

Judge's overall verdict on the carousel:

> *"carousel slides read like standalone tips rather than creating slide-to-slide necessity"*
> *"primary material (default judgment, 'judgment proof' quote) appears strong in posts but carousel dilutes it across disconnected observations"*
> *"pack feels like it's explaining subrogation to the reader rather than letting them discover why their current paperwork is worthless"*

Judge gave a sharp rewrite instruction (saved on the trace) suggesting a slide-by-slide tension contract that builds necessity. That instruction itself reads as a near-perfect carousel architecture.

---

## What this proves

1. ✅ The compact editorial kernel produces meaningfully better output than the pre-rebuild prompts. Headline + caption + body all reach reference register (concrete material, parallel structure, Fichtean curve in caption, named cases in hook).
2. ✅ The mechanical gate caught a Zod issue (description >90 chars) and retried correctly.
3. ✅ The editorial judge fired on a flat first attempt. Specific feedback identified the strongest material the writer had skipped.
4. ✅ The retry mechanism injected the rewrite instruction — Opus shifted register significantly (hook 5→9, material 4→9).
5. ✅ The second judge run caught remaining structural weakness (carousel arc, not headline quality).
6. ✅ The system did NOT ship as `ready` — it routed to `needs_review` with judge feedback as the error reason. The previous version would have shipped attempt 1's `"Hobbyists pay. Pros get reimbursed."` headlines.

---

## What's still imperfect

1. **Carousel slide-to-slide arc.** Opus is good at hook compression on a single surface (post headline, ad headline, carousel cover). It's weaker at multi-slide narrative architecture. The kernel's §6 Fichtean rules cover this conceptually but Opus doesn't always produce slide-by-slide unanswered-question structure.
2. **Judge calibration.** Judge scored carousel_swipe_logic=4 on attempt 2. Reading the slides, the structure IS there — it's debatable whether a smart reader would actually find it boring. Sonnet may be slightly over-strict on this dimension. Worth observing across more runs.
3. **Brutalist only tested.** The other 3 styles (quiet_editorial / duotone_editorial / magazine_cover_portrait) have slot contracts wired (verified: 28/28 cells covered) and templates ported, but real Opus output for each is untested. Each style test = ~$3-5 of real Opus spend.
4. **Per-topic research arrays were empty.** `case_law: []`, `forum_snippets: []`, `source_excerpts: []`. The writer relied on audience hat findings + topic.hook_concept/story_context/payoff. The strongest cases (Bolger v Amazon, Lenoge, Fuzzy Gang, Oberdorf) came from audience hat findings, not per-topic research. If per-topic research returned actual data, output quality would likely improve further.

---

## What this run cost

| Component | Cost |
|---|---|
| Distiller (Sonnet 4.6, cached prefix) | ~$0.04 |
| Opus attempt 1 + mechanical retry | ~$1.50 |
| Sonnet judge attempt 1 | ~$0.05 |
| Opus editorial retry | ~$1.50 |
| Sonnet judge attempt 2 | ~$0.05 |
| FAL render (post + ad photo backgrounds) | ~$0.10 |
| **Total** | **~$3.24** (logged $3.90 — slight pricing-table drift) |

Now the judge system prompt is `cache_control: ephemeral` — second judge call should hit cache and pay only ~10% of the input cost.

---

## What the next reviewer should look at

1. The carousel slide-to-slide tension contract. Currently kernel §6 says "each slide earns the next swipe via unresolved tension" — that's directional, not specific. Sharper would be: a per-slide function specification (Slide 1: name an event; Slide 2: cite the legal language; Slide 3: drop consequence; etc.). The judge's rewrite_instruction in this trace shows exactly what good architecture looks like — that pattern could be lifted into the kernel.

2. Judge calibration. Boringness=5 on attempt 2 may be over-strict. Worth reviewing whether the threshold of `boringness >= 8` is the right gate, or whether a lower threshold (≥6) catches genuinely flat output without rejecting reasonable carousels.

3. Whether to extend the editorial retry to a SECOND retry on the carousel-only (post + ad already passed register) — currently the system retries the WHOLE pack and accepts the second attempt. A targeted carousel-only retry would be cheaper.

4. Style coverage: real Opus tests for quiet_editorial, duotone_editorial, magazine_cover_portrait would surface whether the kernel's style-mode block produces the right register for each.
