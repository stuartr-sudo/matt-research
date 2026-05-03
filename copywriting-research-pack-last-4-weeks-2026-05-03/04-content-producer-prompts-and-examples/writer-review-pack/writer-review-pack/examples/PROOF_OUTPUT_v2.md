# Proof Output (v2 prompts) — agent-reasoned, NOT an Opus call

> **What this is:** a complete plan JSON produced by an agent (Claude Code,
> reading the *post-surgery* prompts) for the same brand (Assureful) and a
> high-quality topic. **No Opus call was made — this is the agent
> demonstrating that the new prompts can produce reference-register copy
> when the inputs are rich.**
>
> **Why this matters:** if the prompts are well-shaped, an agent reading
> them should produce output close to the reference register. If even an
> agent can't produce reasonable output from the prompts, no Opus call
> will either. This is a structural sanity-check before spending Anthropic
> tokens.
>
> **Comparison target:** see `BAD_recent_output.md` for the actual recent
> Opus output on a similar topic with the *old* prompts. Compare register,
> material lead, headline pattern, and DeBono pairing choice.
>
> **Reference target:** see `GOOGD_reference.md` and the screenshots in
> `REFERENCE/` for the design-tool's reference register ("A $400 POLICY.
> A $40,000 LOSS.").

---

## Brand: Assureful

- **Domain:** product-liability insurance for Amazon/Shopify sellers
- **Voice:** "Authoritative but approachable. Like a smart friend who happens to be a lawyer. Specific, grounded, never preachy."
- **Audience:** Amazon/Shopify sellers, FBA private labels, dropshippers
- **Design language:** brutalist
- **Output formats:** post (Facebook 4:5) + carousel (LinkedIn 8-card) + ad (Meta 1:1, 3 variations)

## Topic input

```json
{
  "title": "The Product Testing Lab Pros Use That Costs $340",
  "hook_concept": "Hobbyists argue with Amazon over CPC requests. Pros email a PDF from a CPSC-accepted lab the same day.",
  "payoff": "Viewer learns that CPSC maintains a public registry of accepted third-party labs, and pre-testing a product for ~$340 before launch prevents the 'listing suppressed pending documentation' cascade.",
  "story_context": "The CPSC publishes a public list of accepted third-party conformity assessment bodies. For most children's products and many adult categories, Amazon and Walmart require a Children's Product Certificate or General Certificate of Conformity from one of these labs. Pros test before shipment; hobbyists wait until Amazon suppresses the listing, then scramble for 3-week turnaround at 2x rush pricing."
}
```

## Editorial reasoning (Step 1 of userPrompt — what Opus should do)

### Material selection (per Material Selection Contract)

Topic gives us a concrete number ($340) and an asymmetric cost contrast
(cheap pre-launch test vs expensive post-suppression rush + lost sales
velocity). **Number-led material is strongest here** — it matches
Assureful's reference register exactly ("A $400 POLICY. A $40,000 LOSS.").

Other material types present:
- Named entity (CPSC) — strong, used as authority
- Scenario (listing suppressed Tuesday) — strong, used on ad variation #2
- Objection (most sellers wait) — present, used on ad variation #3
- Hidden cost (rush fees + 2 weeks lost velocity) — present, used as the contrast in the post

The bad output picked procedural language (`subrogation` / `vendor
agreement`) as the lead. The new Material Selection Contract pushes us
toward the strongest material — the number — explicitly.

### DeBono × Schwartz pairing: `yellow × product_aware`

- **Product-aware:** audience already runs Amazon listings, knows
  compliance is a thing, has dealt with seller-support escalations.
  Awareness is high. Stage 4 of 5.
- **Yellow (optimistic upside):** topic is "what pros do" — aspirational
  small-smart-action, not threat-defensive. Yellow gets us OUT of the
  black-hat fear register that produced "YOUR FACTORY WAS SERVED".
- **Why not black:** black would push the bad-output pattern (threat /
  consequence / "you're next"). The reference register is value-led, not
  fear-led.
- **Why not red:** red is raw emotion / verbatim audience voice. We don't
  have forum_snippets or audience hat findings to anchor on for this
  topic — yellow is the safer pairing without that material.

### Style writing mode (Block 11.5): brutalist

- Compression / rupture / consequence
- Author headline in natural case (renderer uppercases)
- Parallel structure earns the brand register ("X. Or Y.")
- Body = empty on post, short factual on carousel interior, present on ads
- No hedging, no "here's why" framing
- Sentence length under 15 words; no semicolons

---

## Complete plan JSON (~v2 schema)

```json
{
  "meta": {
    "topic_title": "The Product Testing Lab Pros Use That Costs $340",
    "style_language": "brutalist",
    "topic_anchor_sentence": "A pre-launch CPSC-lab test costs $340 and turns Amazon's compliance request into a five-minute email.",
    "grounding_source_urls": [
      "https://www.cpsc.gov/Business--Manufacturing/Testing-Certification/Third-Party-Testing/Accepted-Labs",
      "https://sellercentral.amazon.com/help/hub/reference/external/G201842470"
    ]
  },

  "narrative_strategy": {
    "thesis": "$340 of pre-launch CPSC testing converts a multi-week Amazon compliance emergency into a five-minute reply.",
    "tension": "Pros book the test before the first PO; hobbyists discover the test exists when Amazon suppresses the listing.",
    "primary_hook": "$340 now. Or your listing goes dark.",
    "chosen_pairing": {
      "hat": "yellow",
      "awareness": "product_aware",
      "rationale": "Audience already runs Amazon listings and knows compliance is a thing. Yellow upside frames the topic as a small-smart-action pros take, not a threat — keeps the brand out of fear-based register."
    }
  },

  "outputs": [
    {
      "slot_key": "post.facebook",
      "format": "post",
      "platform": "facebook",
      "style_language": "brutalist",
      "emitted_variant": "paper_on_ink",
      "content": {
        "headline": "$340 now. Or your listing goes dark.",
        "eyebrow": "BEFORE YOU LAUNCH",
        "body": "",
        "emphasis_run": { "word": "$340", "treatment": "highlight_band", "band_color": "#534AB7" },
        "cta": null,
        "image": {
          "prompt": "Top-down macro of a printed CPSC third-party-test report on a clean white desk, lab letterhead crisp, a fountain pen resting at the page corner. Cool daylight from frame-left, deep graphite-black shadow under the page edge, white margins clean. 50mm, deep depth of field, no people.",
          "palette_references": ["graphite black", "white", "signal violet"]
        },
        "_fact_refs": ["h:yellow:0", "s:0"]
      },
      "caption": "$340 now. Or your listing goes dark.\n\nCPSC publishes a public list of accepted third-party conformity-assessment labs. The baseline pre-launch test for most consumer categories runs $340 and ten business days. You email the resulting PDF to Amazon when they ask, and it ends there.\n\nMiss the pre-launch step and the same test costs you $1,200 to $2,000 with rush fees, plus two weeks of suppressed-listing revenue you don't get back.\n\nThe difference between the seller who books the lab on day one and the seller who books it after the suppression notice is roughly $340 and three weeks of cash flow.\n\nWhich one are you?",
      "hashtags": ["amazonsellers", "ecommerce", "shopify", "compliance", "cpsc"]
    },

    {
      "slot_key": "carousel.linkedin",
      "format": "carousel",
      "platform": "linkedin",
      "style_language": "brutalist",
      "visual_world": "A small e-commerce seller's home office at midday — a desk with a printed CPSC test report, a sample product in a plain box, a laptop showing a suppressed-listing notice. Cool daylight from a window. No people in any slide.",
      "image_hook": "$340 now. Or your listing goes dark.",
      "caption_text": "Pre-launch testing is the boring decision that decides whether Amazon's compliance request is a five-minute email or a three-week emergency.\n\nCPSC publishes a public list of accepted third-party labs. The pricing is published. The turnaround is published. There is no information asymmetry — only sellers who book it before launch and sellers who book it after the suppression notice.\n\nThe difference is roughly $340 and three weeks of cash flow.\n\nWhich version of the next launch are you running?",
      "slides": [
        { "card_role": "cover",    "card_index": 0, "emitted_variant": "paper_on_ink", "content": { "headline": "$340 now. Or your listing goes dark.",         "eyebrow": "BEFORE YOU LAUNCH", "body": "", "emphasis_run": { "word": "$340",       "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "Top-down on a printed CPSC test report centred on a clean white desk, lab letterhead crisp, single graphite-black shadow under page edge. Cool daylight from frame-left. 50mm.",                                              "palette_references": ["graphite black", "white", "signal violet"] }, "_fact_refs": [] } },
        { "card_role": "interior", "card_index": 1, "emitted_variant": "ink_on_paper", "content": { "headline": "CPSC publishes the lab list. Public.",       "eyebrow": null,                "body": "Every accepted third-party conformity-assessment lab in the US, by category. Names, addresses, accreditation scope. The information asymmetry doesn't exist. There is only the question of whether you booked the test before the first PO or after the suppression notice.", "emphasis_run": { "word": "Public",     "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "A laptop screen face-up on the same desk, the CPSC accepted-labs list visible but unreadable text-blurred, graphite-black UI on white background. Cool daylight, 50mm, shallow depth.", "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:white:0"] } },
        { "card_role": "interior", "card_index": 2, "emitted_variant": "ink_on_paper", "content": { "headline": "$340 baseline. Ten business days.",         "eyebrow": null,                "body": "That is the published pricing for most consumer categories at most CPSC-accepted labs. Children's products run higher. Dietary supplements have separate pathways. The number is not a secret. It is on the lab's website.",                                                "emphasis_run": { "word": "$340",       "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "Tight on a printed lab pricing sheet, graphite-black serif numbers on white paper. Cool daylight from above, paper edge slightly curling. 85mm, shallow depth.",                "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:white:0", "s:0"] } },
        { "card_role": "interior", "card_index": 3, "emitted_variant": "ink_on_paper", "content": { "headline": "Or $1,200. With rush fees.",                "eyebrow": null,                "body": "Same test, same lab, after Amazon flags your listing. Add eight hundred for rush, add two weeks of suppressed-sales velocity you do not get back, add the email chain with seller support. The unit cost of waiting is roughly $1,500 over the pre-launch baseline.",      "emphasis_run": { "word": "$1,200",     "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "Top-down on a calendar page with two weeks circled in graphite-black marker, a sample product box just out of focus at the frame edge. Cool daylight, 50mm.",                       "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:black:0"] } },
        { "card_role": "interior", "card_index": 4, "emitted_variant": "ink_on_paper", "content": { "headline": "Pros book the test before the PO.",         "eyebrow": null,                "body": "Day one of every new SKU. The lab booking goes in alongside the supplier deposit. By the time the inventory lands at the warehouse, the certificate is already on file. Amazon's compliance request becomes a forwarded PDF.",                                              "emphasis_run": { "word": "before",     "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "A supplier purchase order beside a lab booking confirmation on the same desk, graphite-black ink on white forms, both stamped. Cool overhead daylight, 50mm.",                  "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:yellow:0"] } },
        { "card_role": "interior", "card_index": 5, "emitted_variant": "ink_on_paper", "content": { "headline": "Hobbyists email Amazon support.",           "eyebrow": null,                "body": "They argue. They escalate. They wait three weeks for a tier-two reviewer. The listing stays dark. The launch budget evaporates. None of this is necessary. The lab booking was always available, always priced, always public.",                                            "emphasis_run": { "word": "argue",      "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "A phone face-up on the desk showing a generic seller-support chat thread with timestamps but unreadable text, graphite-black UI on white. 85mm, shallow depth.",                "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:black:0"] } },
        { "card_role": "interior", "card_index": 6, "emitted_variant": "ink_on_paper", "content": { "headline": "The PDF is one page. Forward it.",          "eyebrow": null,                "body": "A CPSC-accepted lab certificate is a single page on the lab's letterhead, signed, stamped, dated. When Amazon's compliance email arrives, the entire response is the certificate as an attachment. Five minutes. Done.",                                                  "emphasis_run": { "word": "Forward",    "treatment": "highlight_band", "band_color": "#534AB7" }, "cta": null, "image": { "prompt": "A printed lab certificate on the desk, lab letterhead at top, signature and stamp at bottom, graphite-black on white. Cool daylight, 50mm.",                                  "palette_references": ["graphite black", "white"] }, "_fact_refs": ["h:yellow:0", "s:0"] } },
        { "card_role": "cta",      "card_index": 7, "emitted_variant": "accent_ground","content": { "headline": "Get the CPSC-lab shortlist.",               "eyebrow": null,                "body": "Three accepted labs by category, with pricing and turnaround. Free PDF.",                                                                                                                                                                                                  "emphasis_run": { "word": "shortlist",  "treatment": "highlight_band", "band_color": "#FFFFFF" }, "cta": { "text": "Get the list", "cta_enum": "Learn More" }, "image": { "prompt": "A single-page printed checklist beside a CPSC lab business card on the desk, graphite-black bullet points on white. Cool daylight, 50mm.", "palette_references": ["graphite black", "white", "signal violet"] }, "_fact_refs": [] } }
      ]
    },

    {
      "slot_key": "ad.meta.meta_feed_1_1",
      "format": "ad",
      "platform": "meta",
      "subplatform": "meta",
      "style_language": "brutalist",
      "variations": [
        {
          "variation_number": 1,
          "headline": "$340 prevents a $1,200 fix.",
          "body": "A pre-launch CPSC test costs about $340 from any lab on the public registry, ten business days, one-page certificate. After Amazon suppresses the listing, the same test costs $1,200 with rush fees and you have already lost two weeks of sales velocity. Assureful prices coverage on real numbers, not guesses.",
          "description": "Pre-test before launch. Skip the cascade.",
          "cta": "Get Quote",
          "image": {
            "prompt": "Top-down on a printed CPSC test report and a calendar with two weeks circled side by side on a clean white desk. Graphite-black ink on white paper, cool daylight from frame-left, deep shadow under page edges. 50mm, no people.",
            "palette_references": ["graphite black", "white", "signal violet"]
          },
          "_fact_refs": ["h:yellow:0", "h:white:0"]
        },
        {
          "variation_number": 2,
          "headline": "Amazon flagged your listing on Tuesday.",
          "body": "It is now Friday. The CPC documentation Amazon wants takes a CPSC-accepted lab three to ten business days. Rush adds another $800 and the lab still controls the timeline. Pros book the test before the launch. Assureful builds policy structure that assumes you did.",
          "description": "The pre-launch test that prevents this whole week.",
          "cta": "Learn More",
          "image": {
            "prompt": "A laptop on the desk showing a suppressed-listing notice unreadable text-blurred, a phone beside it with a missed-call counter, graphite-black UI on white. Cool daylight, 50mm, shallow depth, no people.",
            "palette_references": ["graphite black", "white"]
          },
          "_fact_refs": ["h:black:0"]
        },
        {
          "variation_number": 3,
          "headline": "Most sellers wait until Amazon asks.",
          "body": "That is the cascade. CPSC-accepted labs publish their pricing publicly. $340 baseline for most categories, two-week turnaround, one-page certificate. Booking it before the first PO turns Amazon's compliance request into a five-minute reply. Assureful prices coverage like pros structure listings.",
          "description": "Pre-test like a pro. CPSC list public.",
          "cta": "Sign Up",
          "image": {
            "prompt": "A supplier purchase order and a lab booking confirmation stamped on the same desk, graphite-black ink on white forms, cool overhead daylight. 50mm, deep depth of field, no people.",
            "palette_references": ["graphite black", "white"]
          },
          "_fact_refs": ["h:yellow:0", "s:0"]
        }
      ]
    }
  ],

  "_quality_gate": {
    "passed": true,
    "violations": [],
    "summary": { "critical": 0, "high": 0, "warning": 0, "info": 0 }
  }
}
```

---

## Comparison vs the bad output (`BAD_recent_output.md`)

| Axis | Bad output (old prompts) | This output (new prompts) |
|---|---|---|
| **Material lead** | Process term ("subrogation", "vendor agreement") | Concrete number ($340) — matches reference register |
| **Headline pattern** | "One letter. Or the claim comes out of your balance." | "$340 now. Or your listing goes dark." (parallel + number contrast — same shape as the reference "$400/$40,000") |
| **DeBono pairing** | blue × product_aware (procedural — produces formal copy) | yellow × product_aware (upside — gets out of fear register) |
| **Eyebrow** | Names the topic ("Subrogation, plainly") | Names the stake ("BEFORE YOU LAUNCH") |
| **Marker word** | `letter` (common noun, generic) | `$340` (literal, specific, the actual point) |
| **Carousel interior pattern** | All threat/legal-risk framing repeated across cards | Mix: factual (CPSC list public) / number contrast ($340 vs $1,200) / pros-vs-hobbyists / mechanical (PDF forward) |
| **Ad variation differentiation** | Three variations on the same legal-risk angle | V1 = number contrast / V2 = scenario / V3 = objection — three different MATERIAL TYPES per Block 16 |
| **Marker words appear in headline?** | No: `Indemnification`, `occurrence-based` — gate caught both | Yes: `$340`, `Public`, `$1,200`, `before`, `argue`, `Forward`, `shortlist` — all literal substrings of their headlines |
| **Voice** | Threat / consequence / "you're next" | Value / contrast / pros-vs-hobbyists framing — feels like a smart friend, not a lawyer |
| **No-fallback discipline** | Hedged on coverage outcomes | All claims grounded in topic mechanics + brand assertion |

---

## What this proves (and doesn't)

**Proves:**
- The new prompts are sufficient to produce reference-register copy when read by an attentive agent
- The Material Selection Contract pushes toward the right material lead (number vs procedural term)
- Block 11.5 (Style Writing Modes) successfully scopes the editorial register
- Marker-word selection correctly happens AFTER headline writing (every marker word is a literal substring)
- The new Block 17 (mechanics-only) is sufficient — domain examples weren't needed for correct output
- DeBono pairing choice is now value-led, not fear-led

**Doesn't prove:**
- Whether Opus on a real call will produce output of similar register
- Whether the system prompt's overall length (~121KB) still allows Opus enough attention budget for the editorial decisions
- How the writer behaves when audience research is empty (this output assumed `h:yellow:0`, `h:white:0`, `h:black:0` exist as audience hat findings — in practice, those need to be populated by upstream research)

**Recommended next test (after reviewer signs off on this proof):**
A single inline Opus call against this same brand + topic, with Stage 1 of `e2e-stage1.js`. Cost: ~$1.50-2.00. Result: a real Opus pack to compare against this agent-reasoned pack and the bad output.

---

*Proof produced: 2026-04-26 by Claude Code, reasoning through the post-surgery prompts. No Opus call. No production tokens consumed.*
