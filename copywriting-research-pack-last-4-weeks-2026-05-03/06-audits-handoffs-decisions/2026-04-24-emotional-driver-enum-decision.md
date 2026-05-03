# Review Request: Should We Remove the 5 "Emotional Drivers" From Our AI Writer's Schema?

**Date:** 2026-04-24
**Requested by:** Stuart (Stitch)
**For:** Second opinion on a taxonomy decision for an AI content-generation pipeline
**Read time:** ~5 minutes

---

## 1. Minimal context

We're building the "contentProducer" — a single Claude Opus 4.7 call per topic that emits posts + carousels + ads in one structured response. It consumes a pre-distilled research brief and writes into strict per-slot Zod schemas.

The Writer is positioned as a *unified brain* sitting over four layers:

- **Brand Kit** — visual identity, palette, voice samples (knowledge)
- **Brief Distiller** — Exa + SERP research → structured, ranked brief (research)
- **Writer** — Fichtean narrative theory + DeBono × Schwartz audience framing + emotional register (brain)
- **Style Languages** — 4 compositor templates: brutalist / quiet / duotone / magazine (output)

The rule we've established for the Writer: **structure should emerge from material, not be selected from a menu.**

---

## 2. The principle we just applied (context for the current question)

Earlier today we ripped out a `post_style` enum of 9 "post structures":

```
paradox · story_pivot · evidence_stack · myth_killer · framework ·
quiet_confession · autopsy · how_to_breakdown · deep_dive
```

The Writer was previously required to pick one per emission. We deleted it because:

- It's template-first writing — force-fit a topic into a pre-baked mould
- The Fichtean Curve already gives narrative shape organically (hook → rising tension → climax → resolution, where the tension comes from the brief's material)
- Picking a template narrows creative variety and produces recognizably AI-shaped output

Same logic deleted the carousel `arc_type` enum (revelation / escalation / transformation / accumulation / inversion) and the ad `hook_technique` field.

Rule we locked in (in memory + spec): **if it's a "pick one of N templates" enum on the content side, it's legacy; structure emerges from the Fichtean Curve acting on the brief's tension, framed by DeBono × Schwartz + emotional register.**

---

## 3. The question under review

We also have an enforced enum for `emotional_driver` — 5 options:

```
fear · identity · curiosity · injustice · wonder
```

Currently:
- `narrative_strategy.emotional_driver` — pack-level, one of 5, required
- `post.emotional_driver` — per post, one of 5, required
- `ad.variations[i].emotional_driver` — per ad variation, one of 5, required
- Quality gate enforces the 3 ad variations use 3 DIFFERENT drivers (mechanical variety check)

**The question:** Is this the same kind of legacy template-pick pattern as the 9 structures? And if so, should we strip the enum the same way?

---

## 4. Where the 5 drivers come from

Unlike the 9 structures (which were invented in-house as writing templates), the 5 drivers are named psychology constructs:

| Driver | Source | Mechanism |
|---|---|---|
| **fear** | Kahneman & Tversky 1979, Prospect Theory | Loss aversion: losses feel ~2× heavier than equivalent gains |
| **identity** | Russell Belk 1988, *Possessions and the Extended Self* | Self-concept drives consumption + aspirational categorisation |
| **curiosity** | George Loewenstein 1994, information-gap theory | Attention is recruited by gap between what you know and want to know |
| **injustice** | Jonathan Haidt 2007, Moral Foundations Theory | Fairness/cheating foundation activates a distinct affective response |
| **wonder** | Keltner & Haidt 2003, awe research | Awe via perceived vastness + cognitive accommodation |

So the theoretical grounding is real. They aren't arbitrary buckets — they're load-bearing constructs from cognitive + moral psychology.

---

## 5. But structurally, they're still a "pick one of N" enum

Applying the same rigour that removed the 9 structures:

|  | 9 post structures (REMOVED) | 5 emotional drivers (CURRENT) |
|---|---|---|
| What it enumerates | Content shape | Reader feeling |
| Closed enum in schema? | Yes | Yes |
| Does it emerge from the brief + narrative theory anyway? | Yes (Fichtean Curve on material tension) | **Also yes** — feeling is implicit in brief's voice_of_customer.emotion tags + the DeBono hat recommendation + the material |
| Writer forced to "pick one"? | Yes | Yes |
| Richer signal exists elsewhere in the brief? | Yes — Fichtean Curve | **Yes — and it's more granular:** |

**The richer signal:** the distilled brief already contains a `voice_of_customer[].emotion` field with 7 tags sourced from actual forum/Reddit quotes the brief ingested:

```
fear · frustration · confusion · relief · anger · hope · skepticism
```

And the DeBono hat recommendation (`recommended_hat: white | red | black | yellow | green | blue`) carries emotional register — red hat = raw emotion, black = critical/fearful, yellow = optimistic/wondering, etc.

So the 5-driver enum is arguably a coarser re-statement of emotional information the brief already carries in finer grain (7 voice-of-customer tags + 6 hats = ~42 combinations, pre-computed per topic).

---

## 6. Three paths under consideration

### Path A — Remove the enum (consistent with how we treated the 9 structures)

- Delete `emotional_driver` from narrative_strategy, post, ad variation schemas
- Keep the 5-driver theory block in the cached system prompt as *reference material* (so the Writer understands how fear vs wonder operates in prose and imagery)
- Writer derives emotional register from: brief's voice_of_customer.emotion tags + hat recommendation + narrative tension
- Quality gate's "3 distinct drivers per ad" check becomes "3 distinct angles" — softer; needs a different validation (e.g., no two variations share opening 5 words + no two variations share hook mechanism keywords)

**Pros:**
- Consistent with the principle we just applied
- Forces emotional register to emerge from real brief signal rather than a forced pick
- 7-way voice_of_customer + 6-way hat = more granular than 5-way enum
- Eliminates a template-pick step at schema level

**Cons:**
- Loss of mechanical "all 3 ad variations different driver" enforcement. Ad-variation diversity becomes harder to auto-validate; relies on weaker signals or human review.
- The `emission_guide.recommended_emotional_driver` field in the Distiller's output becomes a soft hint rather than an enforced label; Distiller prompt would need slight update.

### Path B — Keep the enum as-is

- Writer continues to pick one of 5 per emission
- Ad-variation diversity gate stays mechanically enforceable
- 5 drivers remain first-class concepts in the pipeline

**Pros:**
- Mechanical enforcement of ad-variation diversity
- Field is grounded in psychology research (not arbitrary)
- Less disruptive — no cascading changes

**Cons:**
- Keeps a template-pick pattern the user just rightly rejected in its larger form
- Forces the Writer into a 5-way coarsening of a signal that already exists at finer grain in the brief
- Inconsistent with "shape emerges, it is not selected"

### Path C — Soften: remove the enum constraint, keep the field

- Change `emotional_driver: z.enum([...5 options])` → `emotional_driver: z.string()` (freeform)
- Writer can emit "skepticism," "grief," "curiosity with undertone of dread" — matches voice_of_customer tag granularity
- Ad-variation gate can still require N distinct non-empty strings

**Pros:**
- Compromise: keeps a field for ad-variation differentiation without forcing the 5-way bucket
- Minor schema change, no cascading rip-out
- Writer gains expressiveness

**Cons:**
- Less clean than A; still has a field that's arguably redundant with voice_of_customer emotion + hat
- Model may drift toward repetitive freeform values ("intense curiosity" in every slot) without the mechanical 5-way enforcement
- Feels like a half-measure if the principle is "remove template-picking"

---

## 7. My (Claude's) lean and why

**I lean Path A**, consistent-with-principle. But the strongest argument against A — loss of the mechanical ad-variation-diversity gate — is non-trivial and I want a second opinion on whether that cost is acceptable.

My reasoning for A:
1. We just ripped 9 structures using this exact logic. Not applying it to the 5 drivers is inconsistent.
2. The brief already carries richer emotional information than a 5-way enum could represent (voice_of_customer.emotion × hat = ~42 possible combinations, sourced from the topic's actual research).
3. "Emerge, don't select" is more honest — the emotional register of a piece should come from the material, not from a coarser forced choice.

My reasoning for reservations:
1. Mechanical ad-variation diversity is useful; losing it means more reliance on human review at scale.
2. The 5 drivers carry real cognitive-psychology weight (unlike the invented 9 structures), so the "legacy template" framing is less clean-cut.
3. Existing Distiller output + existing content_angles on brand_profiles both already use `emotional_driver` as an enum. Removing it cascades to those surfaces and their callers.

---

## 8. What I'm asking you to weigh in on

1. **The principle question:** Is Path A the correct consistent application of "shape emerges, it is not selected" — OR is there a meaningful category difference between structure templates (the 9) and emotional-state taxonomies (the 5) that justifies keeping the latter?

2. **If Path A is correct:** How would you replace the mechanical "3 distinct drivers per ad variation" validation? Specifically, would you:
   - (i) Drop mechanical enforcement entirely and rely on review?
   - (ii) Keep a lighter check (no two variations share opening 5 words; no two share first-sentence keywords)?
   - (iii) Something cleverer?

3. **If Path B or C is correct:** What's the strongest argument we haven't considered?

4. **Blindspots:** Anything we're not seeing in this framing?

---

## 9. Decision cost

- **Path A:** ~1-2 hours of code work. Cascades to schema, quality gate, system prompt, Distiller output. Reversible.
- **Path B:** Zero code change. We simply don't apply the 9-structures principle to this case.
- **Path C:** ~30 minutes of code work. Zod change from enum to freeform string + minor gate adjustment.

All three are reversible. We have no production traffic on the unified Writer yet.

---

## 10. What comes next

Once we decide, the next task is drafting a few-shot example for Meta ads (3 variations) that goes into the Writer's cached system prompt as part of a "hybrid prompting" strategy (prose theory → structured rules → 3 canonical examples). Example 1 (brutalist post) is drafted. Example 2 (duotone carousel) is drafted. Example 3 (meta ad, 3 variations) depends on whether `emotional_driver` is an enum or not — so this decision blocks the example.

Your verdict decides the example's shape.
