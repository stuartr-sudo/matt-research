# Bad output example — recent production trace

> **What this is:** an actual trace from the writer (`produceContent`) running
> against a real brand (Assureful) and a high-quality topic (subrogation
> mechanics in product-liability insurance for e-commerce sellers).
>
> **Why it's "bad":** the copy is structurally sound but flat. Compared to the
> reference output (`/examples/GOOD_reference.md`), it lacks visceral
> concreteness — no $400 vs $40,000-style number contrasts, no gut-punch
> framing. The hook concept ("One letter. Or the claim comes out of your
> balance.") is on-strategy but doesn't reach the reference's quality bar.
>
> **What you're looking for:** why the writer produces THIS instead of the
> reference register, given that the input research clearly supports more
> visceral framing (Bolger v Amazon, default judgements, $250K inventory
> lines, plaintiff-bar strategy, etc.).

---

## Brand: Assureful

- **Domain:** product-liability insurance for Amazon/Shopify sellers
- **Voice style:** "Authoritative but approachable. Like a smart friend who happens to be a lawyer. Specific, grounded, never preachy."
- **Audience:** Amazon/Shopify sellers, FBA, private label brands

## Topic input

```json
{
  "title": "The Subrogation Letter Pros Send Their Supplier's Insurer",
  "hook_concept": "When a product hurts a customer, hobby sellers pay the claim and move on. Pro sellers send one letter to the factory's insurer — and get reimbursed.",
  "story_context": "Subrogation is the standard insurance mechanism where your insurer, after paying your claim, steps into your shoes and pursues the upstream at-fault party. For e-commerce, that means the overseas factory. It only works when the seller has a signed supplier agreement with an indemnification and insurance clause naming the seller as additional insured on the factory's product liability policy. Pros structure this on day one; hobbyists have a WhatsApp thread.",
  "payoff": "Viewer learns that 'subrogation' is the legal right their insurer uses to recover payouts from the actually-at-fault supplier, and a vendor agreement with an indemnification clause is what makes it possible."
}
```

## Brand handoff (what the writer received from the distiller)

**KEY OBSERVATION:** the per-topic research streams returned EMPTY. The
writer's only fact-grounding source was `brand_profile.audience_research.hats`
(referenced via `_fact_refs: ["h:white:3", "h:black:3"]` etc.). This may be
a contributing factor to the flat output — without source_excerpts /
forum_snippets / case_law, the writer has no verbatim audience voice or
specific dollar-amount excerpts to anchor on.

```json
{
  "research": {
    "case_law": [],
    "paa_questions": [],
    "forum_snippets": [],
    "market_signals": {
      "trajectory": "unknown",
      "outlier_titles": [],
      "competitor_ad_texts": []
    },
    "source_excerpts": []
  },
  "brand_context": {
    "voice_style": "professional",
    "tone_override": "Authoritative but approachable. Like a smart friend who happens to be a lawyer. Specific, grounded, never preachy.",
    "forbidden_terms": [],
    "preferred_terms": [],
    "brand_voice_blurb": "Assureful provides easy, AI-driven product liability insurance tailored for Amazon and Shopify sellers, offering real-time pricing based on actual sales data and saving customers up to 42%.",
    "audience_description": "Amazon/Shopify sellers, dropshippers, small e-commerce businesses, FBA sellers, private label brands"
  },
  "topic": "<as above>"
}
```

## Narrative strategy (writer's chosen frame)

```json
{
  "thesis": "When a defective product hurts a customer, the seller who signed an indemnification clause naming themselves as additional insured gets reimbursed. The seller with a WhatsApp thread eats the claim.",
  "tension": "Subrogation only works backwards through paperwork that has to exist BEFORE the injury. Most sellers find out about that paperwork the day they need it.",
  "primary_hook": "One letter to the factory's insurer. Or the claim comes out of your account.",
  "chosen_pairing": {
    "hat": "blue",
    "awareness": "product_aware",
    "rationale": "Subrogation is procedural mechanics for sellers who already know they need insurance — the friction is the supplier-agreement clause, not the awareness of risk."
  }
}
```

## What the writer emitted

### Post (Facebook 4:5)

- **Headline:** "One letter. Or the claim comes out of your balance."
- **Marker word:** `letter`
- **Eyebrow:** "Subrogation, plainly"
- **Caption:** "A customer is injured. Your insurer pays them. Then your insurer writes one letter to the factory's product liability carrier and recovers the full payout..." (full caption ~750 chars)

### Carousel (LinkedIn, 8 cards)

| # | Role | Headline | Marker | Body? |
|---|---|---|---|---|
| 0 | cover | "One letter. Or the claim eats your balance." | letter | no |
| 1 | interior | "Subrogation is the recovery letter" | subrogation | yes (210 chars) |
| 2 | interior | "Strict liability hits everyone in the chain" | — | yes (210 chars) |
| 3 | interior | "The factory in China is judgment-proof" | — | yes (180 chars) |
| 4 | interior | "Subrogation needs paperwork that already exists" | Indemnification | yes (240 chars) |
| 5 | interior | "Without those clauses, your insurer eats the loss" | — | yes (200 chars) |
| 6 | interior | "The COI must name you, exactly" | occurrence-based | yes (240 chars) |
| 7 | cta | "Get the supplier clause checklist" | checklist | no |

### Ad (Meta 1:1, 3 variations)

| # | Headline | CTA | Description |
|---|---|---|---|
| 1 | "Your premium pays. Then who?" | Get Quote | "The clause that recovers claims" |
| 2 | "Strict liability has three steps" | Learn More | "Coverage built for sellers" |
| 3 | "The WhatsApp thread is not a contract" | Sign Up | "Real-time pricing, real cover" |

## Quality gate verdict

**`passed: false`, 2 critical violations:**

```json
[
  {
    "type": "emphasis_not_in_headline",
    "slot_key": "carousel.linkedin#s4",
    "match": "Indemnification",
    "message": "emphasis_run.word \"Indemnification\" does not appear in headline \"Subrogation needs paperwork that already exists\""
  },
  {
    "type": "emphasis_not_in_headline",
    "slot_key": "carousel.linkedin#s6",
    "match": "occurrence-based",
    "message": "emphasis_run.word \"occurrence-based\" does not appear in headline \"The COI must name you, exactly\""
  }
]
```

The writer chose marker words that don't appear in the headline text. The
gate caught it; the run completed via `_quality_bypass: true` after 2 retry
attempts couldn't fix it. This is a recurring pattern — Opus picks a
semantically-strong word (`Indemnification`) that fits the IDEA but isn't
literally in the headline copy.

## Cost + timing

- Sonnet brief distiller: ~$0.04 (cached)
- Opus content producer: ~$3.79 (3 attempts including retries)
- Total: ~$3.83 / 519s end-to-end (with rendering)

## Suspected failure modes (for the reviewer)

1. **Research streams empty.** The Exa/SERP/forums/case_law arrays are all
   `[]`, so the writer has no verbatim source-material to anchor on. Only
   audience-hat findings provide grounding. This may be why the copy lacks
   the specific numbers/cases that make the reference output ($400 vs
   $40,000) so visceral. Worth checking: is the upstream research engine
   actually returning data and the Distiller filtering it out, or is the
   research engine failing silently?

2. **Hook discipline.** The system prompt's hook block doesn't push hard
   toward numerical contrast. Opus produces "One letter. Or the claim
   comes out of your balance." — structurally parallel but abstract. The
   reference works because of $400/$40,000. The prompt should explicitly
   demand "PREFER NUMERIC CONTRAST" when the research has dollars/dates/
   percentages to draw on.

3. **Marker-word mismatch.** Opus picks the IDEA word (`Indemnification`)
   for the marker, then writes a headline that doesn't contain that word.
   The system prompt should require: "headline first, marker LAST — pick
   the marker word from words that already appear in the final headline
   text."

4. **DeBono pairing chosen: blue × product_aware.** Blue = meta/procedural,
   product_aware = high-context. This pairing produces FORMAL register
   (which we got). For more visceral framing, RED (raw emotion) ×
   problem_aware would have been a better choice. Why did Opus pick blue?
   Worth checking which pairings the prompt biases toward.

5. **Lengths.** The carousel interior bodies are 180-240 chars. The
   handoff brief encourages short cards. Could be tightened.
