# Reference output — what "good" looks like

> **What this is:** screenshots from the Claude Code design tool's
> `Social Post Templates.html` — the canonical visual + content reference
> the project was built against. The reviewer can compare these to the bad
> output to understand the gap.

## Files in `examples/REFERENCE/`

Three full-canvas screenshots from the design tool showing the four design
languages (brutalist / quietEditorial / duotoneEditorial / magazineCoverPortrait)
across multiple format placements (4:5 / 1:1 / 9:16 / 1.91:1 / carousels).

## What makes the reference output "good" (a sample)

The brutalist 4:5 frame in the reference shows:

```
SOMETHING YOU SHOULD KNOW             ← eyebrow

A $400 POLICY.                        ← headline line 1
A $40,000 LOSS.                       ← headline line 2 ($40,000 highlight band)

THE INSURANCE GAP · 01    BRAND.COM   ← bottom chrome
```

What makes it work:

1. **Concrete numbers with extreme delta.** $400 vs $40,000 is a 100×
   contrast. Instant gut-punch. The reader feels the asymmetry before they
   parse the words.

2. **Parallel structure.** "A $X policy. A $Y loss." — same syntactic
   shape, same word count, semantic mirror. Easy to scan, hard to forget.

3. **Functional eyebrow.** "Something you should know" sets stake without
   editorializing. Not "DISPATCH" or "FYI" — just plainly stating that
   what follows is informational, not promotional.

4. **Single-word marker.** `$40,000` — short, dense, the actual point.
   Not a phrase. Not the abstract noun. The literal financial outcome.

5. **Footer is brand-relevant.** "THE INSURANCE GAP · 01" — names the
   editorial series this post belongs to. Not "A DISPATCH" (generic) or
   "FYI" (chrome-debug).

## The contrast against the recent bad output

The bad output produced (for the SAME brand and a topic with similar
research density):

```
Subrogation, plainly                  ← eyebrow (mentions the LEGAL TERM not the stake)

One letter. Or the claim              ← headline line 1
comes out of your balance.            ← headline line 2 (letter highlight)
```

What's missing vs the reference:

- **No numerical contrast.** The research had Bolger v Amazon (named case),
  default judgements (specific outcomes), strict-liability mechanics.
  None of it converted to a dollar figure or a percentage in the headline.
- **Eyebrow names the topic, not the stake.** "Subrogation, plainly" tells
  you what's being discussed; it doesn't tell you what's at risk if you
  don't know it.
- **Marker word is generic.** `letter` is a common noun. The reference's
  `$40,000` is THE point.
- **Parallel structure absent.** The two lines don't mirror; the second
  is a continuation of the first sentence.

## Why the writer didn't reach the reference register

See suspected failure modes in `examples/BAD_recent_output.md`. Short
version: the system prompt's hook block doesn't push hard enough toward
numeric contrast, the upstream research streams returned empty so there
were no verbatim dollar figures to pull from, and the chosen
DeBono pairing was `blue × product_aware` (procedural, high-context) —
which produces formal copy. Red × problem_aware would have produced more
visceral copy.

This is the reviewer's main diagnostic question.
