# Agentic Audience Research — Architecture & Cost

New depth tier for `runAudienceResearch`: `depth: 'agentic'`. Replaces the single-pass Claude analysis with six per-hat specialist sub-agents running in parallel, each doing its own adaptive query refinement, followed by a cross-hat synthesis pass.

## Why

The pre-existing `medium`/`surface`/`deep` paths:
- Pre-bake query templates (no adaptation based on what comes back)
- Run one Claude call that handles all six hats (weaker per-hat depth)
- Use only Exa `/search` and basic URL fetch
- Under-use SERP for Reddit/Quora thread mining

The agentic variant targets situations where audience research is one-time per brand and quality matters more than speed/cost:
- Each hat has its own Claude Opus 4.7 specialist with a longer, more opinionated system prompt
- Each specialist loops planner → execute → coverage-check up to 3 iterations
- Each hat uses hat-appropriate tools (Red pulls verbatim from Reddit/Quora; White pulls benchmarks from analyst domains; Yellow uses `/findSimilar` to expand from a single strong case study)
- Synthesis gets the full per-hat bundles instead of a fixed-size evidence window, so cross-hat insights are deeper

Output shape is identical to the existing path (`AudienceResearchOutput`). Downstream Writer doesn't need to know which engine ran.

## Architecture

```
                      runAgenticAudienceResearch(brief, userId, username)
                                          │
                ┌─────────────┬───────────┼───────────┬─────────────┬──────────┐
                ▼             ▼           ▼           ▼             ▼          ▼
             WHITE          RED         BLACK       YELLOW         GREEN      BLUE
           specialist    specialist   specialist   specialist   specialist  specialist
              │             │            │           │             │           │
              │             │            │           │             │           │
       ┌──────┴──────────────────────────────────────────────────────────────────────┐
       │  Planner (Opus 4.7, hat-specific system prompt)                              │
       │    Inputs: brief + accumulated evidence + queries already used              │
       │    Tool: plan_next_actions → { coverage, stop, next_actions[], reasoning }  │
       │                                                                              │
       │  Execute next_actions (Exa + SERP, hat-appropriate)                          │
       │                                                                              │
       │  Iterate up to MAX_ITERATIONS_PER_HAT=3                                      │
       │    Stop conditions:                                                          │
       │      • planner.stop=true                                                     │
       │      • coverage=strong AND evidence >= STRONG_EVIDENCE_PER_HAT               │
       │      • no next_actions returned                                              │
       └──────────────────────────────────────────────────────────────────────────────┘
              │             │            │           │             │           │
       ┌──────┴──────────────────────────────────────────────────────────────────────┐
       │  Fetch full content for top ~12 URLs (Exa /contents + HTML fallback)        │
       │  Extractor (Opus 4.7, hat-specific extractor prompt)                         │
       │    Tool: extract_hat_findings → { findings[], summary, angles, coverage }   │
       └──────────────────────────────────────────────────────────────────────────────┘
              │             │            │           │             │           │
              └─────────────┴────────────┴───────────┴─────────────┴───────────┘
                                          │
                                          ▼
                                    Synthesis pass
                             (Opus 4.7, cross-hat system prompt)
                                          │
                    Tool: produce_synthesis → {
                             cross_hat_insights[],
                             awareness_assessment,
                             recommended_pairings[]
                           }
                                          │
                                          ▼
                                AudienceResearchOutput
                              (same shape as medium path)
```

All six specialists run via `Promise.all`. Each is fully independent — one failing doesn't kill the others (failed hats get `coverage: 'insufficient'` and the run continues).

## Per-hat tool map

| Hat | Primary tools | Rationale |
|---|---|---|
| White | `exa_search_on_domains` (analyst/platform/gov domains), `exa_contents` (deep fetch), `google_scholar` | Sourced data with methodology needs analyst domains + academic grounding |
| Red | `reddit_search`, `quora_search`, `google_discussions`, `exa_search` (reddit.com filter) | Verbatim voice requires raw forum posts, not marketer paraphrasing |
| Black | `exa_search` (case studies), `exa_contents` (dollar amounts live in article bodies), `google_news` (regulatory + scandals), `reddit_search` ("biggest mistake" threads) | Failure evidence needs magnitude — dollar amounts, churn %, penalty sizes |
| Yellow | `exa_search` (case studies), `exa_find_similar` (expand from one strong case study), `google_search` (CAGR reports), `exa_contents` | Specific outcomes with named companies; `find_similar` is the unlock here |
| Green | `exa_search` (cross-industry), `exa_answer` (synthesised reframes with citations), `reddit_search` (HN-style contrarian threads), `google_search` | Non-obvious insights benefit from Exa's LLM synthesis |
| Blue | `exa_search_on_domains` (gartner, forrester, 6sense), `exa_contents` (analyst blog bodies), `google_search` (vendor-selection guides), `reddit_search` ("what made you decide" threads) | Specific thresholds + process detail require analyst research + forum triggers |

## Cost estimate per run

**Claude Opus 4.7 pricing:** $15/M input tokens, $75/M output tokens.

Worst-case call count:
- 6 hats × 3 planner iterations = 18 planner calls
- 6 hats × 1 extractor call = 6 extractor calls
- 1 synthesis call
- **Total: 25 Claude calls**

Typical call count (specialists stop early when coverage is strong):
- ~6 hats × 2 planner avg = 12 planner calls
- 6 extractor + 1 synthesis = 7
- **Typical: ~19 Claude calls**

Per-call token estimates (brief + accumulated evidence + tool schema):
| Call type | Input tokens (avg) | Output tokens (avg) |
|---|---|---|
| Planner iter 1 | 4,500 | 1,200 |
| Planner iter 2-3 | 8,000 | 1,500 (larger — includes prior evidence) |
| Extractor | 12,000 | 2,500 (findings array is heavy) |
| Synthesis | 18,000 | 3,000 (all six hat bundles in context) |

Math for typical run (19 calls):
- Planner tokens: 6 × (4,500 + 8,000) input + 6 × (1,200 + 1,500) output = 75,000 input + 16,200 output
- Extractor tokens: 6 × 12,000 input + 6 × 2,500 output = 72,000 input + 15,000 output
- Synthesis: 18,000 input + 3,000 output
- **Total: ~165,000 input + ~34,200 output**
- **Claude cost: (165,000 × 15 + 34,200 × 75) / 1,000,000 = $2.47 + $2.57 = ~$5.04**

Plus Exa + SERP:
- ~3 tool actions × 2 avg iterations × 6 hats = ~36 searches
- Exa search $0.005 + `/contents` $0.001/url + `/findSimilar` $0.005 + `/answer` $0.010 → ~$0.20
- SERP searches $0.015 × ~15 SERP queries → ~$0.22
- **Search cost: ~$0.40**

**Typical total: ~$5.50 per agentic run.**
**Worst case (3 full iterations everywhere): ~$8-10.**

Compare with `medium`: single Claude call ~$0.80 + ~60 Exa searches ~$0.30 = ~$1.10.

The agentic path costs ~5× the medium path for meaningfully better per-hat evidence. Since audience research is one-time per brand, this is accepted.

## Timing estimate

- Specialists run in parallel: `max(hat_durations)` ≈ longest hat's 3 iterations
- Each iteration: planner call (5-10s) + tool executions in parallel (2-5s) + coverage check
- Typical specialist: 30-60s
- Extractor: 15-25s per hat (runs inside each specialist after the loop)
- Synthesis: 25-40s
- **Total wall time: 3-5 minutes typical, 5-7 min worst case.**

Compare with `medium`: 60-90s.

## How to invoke

Same entry point as existing depths — the engine routes on `depth`:

```js
import { runAudienceResearch } from './api/lib/audienceResearchEngine.js';

const research = await runAudienceResearch({
  brief: {
    audience: 'founders of 4-20 person brand agencies',
    problem_space: 'paid media underperformance',
    product_context: 'AI-powered creative production',
    geography: ['United States', 'Australia'],
    pain_points: ['wasted ad spend', 'creative fatigue'],
  },
  userId: 'user_abc123',   // for Exa key resolution
  username: 'stuart@sewo.io', // for cost logging
  depth: 'agentic',
});
```

Output matches `AudienceResearchOutput` — same shape as medium/surface/deep runs. Check `research._meta.agentic === true` and `research._meta.per_hat_iterations` to confirm the agentic path ran:

```js
console.log(research._meta);
// {
//   agentic: true,
//   model: 'claude-opus-4-7',
//   max_iterations_per_hat: 3,
//   per_hat_iterations: { white: 2, red: 3, black: 2, yellow: 1, green: 3, blue: 2 },
//   per_hat_evidence_count: { white: 18, red: 24, ... },
//   per_hat_coverage_progression: { white: [{iteration:1,coverage:'adequate',...}, ...], ... },
//   per_hat_queries_used: { white: [{tool:'exa_search_on_domains',query:'...'}, ...], ... },
//   duration_ms: 247000,
// }
// ```

## When to use agentic vs medium

| Situation | Use |
|---|---|
| First-time research for a new brand | **agentic** |
| Re-research after brand pivot | **agentic** |
| Rapid iteration during brand onboarding | `medium` |
| Testing the writer with a known audience | `surface` |
| Production content-production pipeline (per-topic) | existing brand's stored research (no re-research needed) |

Guidance: audience research is a **one-time investment per brand**. Run `agentic` once, store the output in `brand_profile.audience_research`, then the Writer reads from that storage for every piece of content produced. Don't re-run on every content generation.

## Observability

The `_meta` block exposes:
- `per_hat_iterations` — how many refinement rounds each hat actually needed
- `per_hat_coverage_progression` — coverage assessment per iteration (see WHICH hats struggled)
- `per_hat_queries_used` — exact queries each specialist ran (for debugging thin hats)

If `per_hat_iterations[hat] === 3` AND `hats[hat].coverage === 'insufficient'`, the specialist hit max iterations and still couldn't fill coverage. Usually means the audience/problem_space combination is too niche; broaden the brief.

## Files

- `/Users/stuarta/stitch/api/lib/audienceResearchAgentic.js` — the new module (specialists + synthesis orchestration)
- `/Users/stuarta/stitch/api/lib/audienceResearchEngine.js` — added `DEPTH_CONFIG.agentic` entry + routing branch
- `/Users/stuarta/stitch/api/lib/exaHelpers.js` — `exaSearch`, `exaContents`, `exaFindSimilar`, `exaAnswer`
- `/Users/stuarta/stitch/api/lib/serpResearch.js` — added `redditSearch`, `quoraSearch`, `googleScholar`
- `/Users/stuarta/stitch/scripts/smoke-audience-agentic.mjs` — smoke test

Exists as a **new depth tier only**; none of the existing paths changed shape.
