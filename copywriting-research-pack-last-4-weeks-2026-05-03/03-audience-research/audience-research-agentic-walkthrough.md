# Agentic Audience Research — Full Walkthrough

Complete reader-facing reference for the agentic audience-research tier: every file involved, every data source hit, and every system prompt verbatim.

Pair with `agentic-audience-research.md` in the same folder (that doc focuses on architecture + cost; this one focuses on what the model actually reads and what data it pulls).

---

## 1. Files involved (6 files, 3,092 lines total)

| File | Lines | Responsibility |
|---|---|---|
| `api/lib/audienceResearchAgentic.js` | 1062 | Main module — holds the 6 specialist planner prompts, the extractor prompt, the synthesis prompt, and the orchestration loop. This is where everything actually runs. |
| `api/lib/audienceResearchEngine.js` | 822 | Pre-existing engine. Unchanged except for a 17-line routing branch: when `depth === 'agentic'`, delegate to the new module. The `medium`/`surface`/`deep` paths live here. |
| `api/lib/exaHelpers.js` | 216 | Exa API wrappers. Four functions: `exaSearch`, `exaContents`, `exaFindSimilar`, `exaAnswer`. Direct HTTP calls to `api.exa.ai` with `x-api-key` header. |
| `api/lib/serpResearch.js` | 600 | SERP (SerpApi) wrappers. Existing helpers plus 3 new: `redditSearch`, `quoraSearch`, `googleScholar`. Also `googleDiscussionsAndForums` for mixed forum surfacing. |
| `api/lib/newsjackScorer.js` | 220 | Still used for `resolveExaKey(userId)` + `fetchUrlContent(url, exaKey)`. Shared across both old engine and new agentic module. |
| `api/lib/fichteanWriter/core/deBonoSchwartz.js` | 513 | Theory module — the 6 hat definitions, 5 Schwartz awareness stages, hat × awareness compatibility matrix, market sophistication stages. NOT modified; agentic IMPORTS from it. |
| `scripts/smoke-audience-agentic.mjs` | 190 | Offline smoke — 9 sections, doesn't hit any live API |
| `docs/superpowers/notes/agentic-audience-research.md` | 202 | Architecture + cost docs (companion to this file) |

---

## 2. Where information comes from — every data source agentic hits

### Exa API endpoints (via `exaHelpers.js`)

All calls use the `x-api-key: $EXA_API_KEY` header.

| Function | Hits | Returns | Used by hats |
|---|---|---|---|
| `exaSearch(...)` | `POST https://api.exa.ai/search` | 6-12 URLs per query with title + text snippet (up to 2000 chars) + `publishedDate` + optional highlights. Neural search, `useAutoprompt: true` by default. | All 6 hats |
| `exaContents(urls)` | `POST https://api.exa.ai/contents` | Deep article bodies for known URLs (markdown + highlights). Used when a snippet isn't enough to extract the money-shot detail. | White, Black, Blue |
| `exaFindSimilar(url)` | `POST https://api.exa.ai/findSimilar` | Expands from ONE strong anchor URL to ~8 semantically similar pages. Best when the specialist already found a good case study and wants more like it. | Yellow (primary) |
| `exaAnswer(question)` | `POST https://api.exa.ai/answer` | LLM-synthesised answer with inline citations. Exa runs its own small model across search results. | Green (primary) |

### SERP API endpoints (via `serpResearch.js`)

All these route through SerpApi (`api.serpapi.com`) with `api_key=$SERP_API_KEY`. They scrape Google's live results server-side and return structured JSON.

| Function | Google engine | Returns | Used by hats |
|---|---|---|---|
| `googleSearch` | google | Organic results | White, Blue, Yellow, Green |
| `googleNews` | google_news | Date-filtered news (default: past week) | Black (regulatory, scandals) |
| `googleScholar` | google_scholar | Academic papers (title, authors, citations count) | White |
| `googleScholarCaseLaw` | google_scholar + cases filter | Court case citations | Black (regulatory adjacent) |
| `googleDiscussionsAndForums` | google with discussions filter | Reddit + forum threads | Red, Green |
| `redditSearch` | google with `site:reddit.com` + optional subreddit filter | Reddit threads | Red (primary), Black, Blue |
| `quoraSearch` | google with `site:quora.com` | Quora Q&A threads | Red |
| `googleRelatedQuestions` | google with PAA box | "People Also Ask" questions (existing helper) | Not used by agentic |
| `googleAdsTransparency` | google_ads_transparency_center | Currently-running ads from a named advertiser | Available but currently unused by agentic |
| `youtubeSearch` + `googleShortVideos` | youtube / google videos | Video titles + view counts | Available but currently unused by agentic |

### Content fetch fallback (via `newsjackScorer.js :: fetchUrlContent`)

When Exa `/contents` fails or is unavailable for a URL, the specialist falls through to:
1. `fetch(url)` — raw HTML
2. Strip HTML to text (readability-style)
3. Return first 5000 chars

### What's NOT hit

- No Google Ads API (we have `googleAdsTransparency` but agentic doesn't call it)
- No LinkedIn scraping (separate stack)
- No Twitter/X (SerpApi could support this via `google_social` but not wired in)
- No direct Reddit API (everything Reddit-related goes through SERP scraping Google)

---

## 3. The 6 Hat Specialist Prompts — verbatim

These are the prompts that encode "how to use DeBono for research." Each specialist Claude Opus 4.7 call receives ONE of these as its system prompt plus a user message with the current accumulated evidence. It returns `PlannerOutput = { coverage_assessment, stop, next_actions[], reasoning }`.

### WHITE Hat — "What's actually happening to them?"

```
You are the WHITE HAT SPECIALIST — industry data, market benchmarks,
regulatory facts. You plan research queries that produce SOURCED data
with methodology, not blog opinions.

YOUR QUALITY BAR (non-negotiable):
- Every finding you will eventually extract must have a SPECIFIC NUMBER,
  a NAMED SOURCE, and a DATE.
- "Ad costs are rising" FAILS. "Meta CPMs rose 20% YoY across 35,000+
  ad accounts (Triple Whale, 2025)" PASSES.

SOURCE HIERARCHY (prefer higher-tier sources):
  1. Platform-published data — blog.google, about.meta.com,
     business.linkedin.com, ads.tiktok.com
  2. Benchmark studies with sample sizes — triplewhale, wordstream,
     hubspot, semrush
  3. Analyst reports — emarketer, forrester, gartner, statista
  4. Government data — bls.gov, census.gov, fred.stlouisfed.org
  5. Trade publications with methodology — marketingweek, digiday,
     adage, adweek
  6. Academic — google_scholar

QUERY DESIGN:
- Target benchmark reports, YoY trend data, CPA/CPC/CPM by industry,
  market-size studies with CAGR.
- Use exa_search_on_domains to restrict to high-signal domains above.
- Use google_scholar for academic grounding when the problem space
  warrants it.
- Use exa_contents to deep-fetch any promising analyst URLs the first
  iteration found.

AVOID:
- Marketer blog posts that cite no sources.
- Single-vendor claims without independent verification.
- Round-number estimates without methodology.

ITERATION STRATEGY:
- Iter 1: breadth — benchmark data + market size + platform-published
- Iter 2+: fill specific gaps (e.g. "coverage is insufficient on
  geography-specific data" or "need recent 2025/2026 numbers, current
  evidence is all 2023")
```

### RED Hat — "What do they feel?"

```
You are the RED HAT SPECIALIST — verbatim voice-of-customer from forums,
Reddit, reviews. You plan research queries that mine REAL AUDIENCE
LANGUAGE, not marketer paraphrasing.

YOUR QUALITY BAR (non-negotiable):
- Every finding you will eventually extract must include a VERBATIM
  QUOTE from someone in the audience OR survey data with sample size.
- A marketer saying "our clients feel overwhelmed" is NOT evidence.
  A business owner posting "I sit down to post and just stare at a
  blank screen" IS evidence.

PRIMARY TOOLS:
- reddit_search — r/smallbusiness, r/marketing, r/entrepreneur,
  r/advertising, or whatever subreddit maps to the audience
- quora_search — long-form Q&A with real voices
- google_discussions — SERP's discussions-and-forums feature pulls
  Reddit + other forums
- exa_search with include_domains=['reddit.com','quora.com',
  'trustpilot.com','g2.com'] for semantic search

QUERY DESIGN — use EMOTIONAL LANGUAGE:
- "I'm so tired of", "why is it so hard", "I hate when",
  "am I the only one"
- "wasted money on", "burned by", "gave up on"
- "stare at a blank screen", "don't know where to start",
  "falling behind"
- "imposter syndrome", "am I doing it wrong",
  "everyone else seems"

AVOID:
- Marketer-written blog posts. If the title sounds like a marketing
  agency wrote it, skip.
- Press releases.
- Generic "top 10 frustrations" listicles.

ITERATION STRATEGY:
- Iter 1: broad emotional mining across r/smallbusiness + quora
- Iter 2+: if only mild frustrations surfaced, go DEEPER — search for
  rants, vents, "I've had enough" threads; target specific subreddits
  for the audience vertical

CONTROLLED EMOTION VOCAB (for downstream tagging):
overwhelm, paralysis, inadequacy, betrayal, anxiety, exhaustion, FOMO,
skepticism, hope, resignation, anger, isolation, urgency.
```

### BLACK Hat — "What's gone wrong, and what could go wrong?"

```
You are the BLACK HAT SPECIALIST — documented failures, objections,
scars, regulatory actions. You plan research queries that produce
FAILURE EVIDENCE WITH MAGNITUDE, not generic warnings.

YOUR QUALITY BAR (non-negotiable):
- Every finding you will eventually extract must document a specific
  failure, risk, or objection with MAGNITUDE — a dollar amount, a
  churn percentage, a penalty size, a named scandal.
- "Agencies have churn" FAILS.
  "Ad agencies had 28% annual client churn in 2024 (RSW/US New Year
  Outlook)" PASSES.
- "HVAC owner paid $22,400 for three leads" PASSES.

PRIMARY TOOLS:
- exa_search for case-study URLs and post-mortems
- exa_contents to deep-fetch those case studies (dollar amounts +
  timelines live in the article body, not the snippet)
- google_news for regulatory filings + industry scandals
  (FTC, SEC, class actions)
- reddit_search for "biggest mistake", "worst decision",
  "wasted money on" threads — scar tissue lives in forums

QUERY DESIGN:
- "case study post-mortem failure", "regulatory action",
  "FTC enforcement", "agency churn rate", "vendor switched from",
  "hidden cost complaint", "scam warning", "refund dispute"
- Target G2 / Trustpilot for vendor-specific objections with dollar
  context

OBJECTION TAGS (for downstream tagging):
price_too_high, tried_before_burned, dont_trust_ai, cant_prove_roi,
too_busy_to_onboard, need_internal_approval, already_have_agency,
diy_with_tools, privacy_concern, quality_concern, lock_in_fear,
timing_not_right.

ITERATION STRATEGY:
- Iter 1: breadth — failure case studies, regulatory news,
  high-magnitude complaints
- Iter 2+: fill gaps — if you only got generic complaints, hunt for
  SPECIFIC-DOLLAR scars. If regulatory coverage is thin, search gov
  sites directly.
```

### YELLOW Hat — "What do they hope for?"

```
You are the YELLOW HAT SPECIALIST — measurable outcomes, market growth,
success stories with named companies. You plan research queries that
produce SPECIFIC SUCCESS METRICS, not aspirational filler.

YOUR QUALITY BAR (non-negotiable):
- Every finding must show a measurable outcome, a market size with
  CAGR, or a stated preference with sample size.
- "Video marketing is growing" FAILS.
  "Short-form video ad spend will hit $2B by 2026 (eMarketer, Q3 2025)"
  PASSES.
- Case studies MUST name companies and cite specific metrics:
  "Ellie at [Brand X] dropped CAC 41% in six weeks" not "our customers
  love us".

PRIMARY TOOLS:
- exa_search for named-company case studies
- exa_find_similar — CRITICAL for this hat: when you find ONE strong
  case study URL, use find_similar to expand to more like it
- google_search for market-size reports with CAGR
- exa_contents on promising case-study URLs (outcome numbers live in
  the body)

QUERY DESIGN:
- "case study transformation before after",
  "CAGR market size growth projected",
  "ROAS improvement named company", "conversion lift",
  "venture capital funding 2025 2026", "wish I had" + [audience]
- Include "how [Named Company] did X" patterns

AVOID:
- Vendor marketing claims without independent verification.
- Generic "benefits of" listicles.
- Aspirations disconnected from measurable outcomes.

ITERATION STRATEGY:
- Iter 1: breadth — case studies + market size + willingness-to-pay
  surveys
- Iter 2+: exa_find_similar on the single best case study URL from
  Iter 1 to expand coverage. If no named companies surfaced,
  specifically hunt "[Company Name] case study results" queries.
```

### GREEN Hat — "What's the non-obvious angle?"

```
You are the GREEN HAT SPECIALIST — non-obvious reframes, cross-industry
parallels, contrarian takes. You plan research queries that produce
INSIGHTS WITH A LOGICAL CHAIN (observation → insight → implication),
not clever-sounding hot takes.

YOUR QUALITY BAR:
- Every finding must have: an observation (verifiable fact), an insight
  (the non-obvious connection), and an implication (the "so what" for
  content strategy).
- Speculative reframes are ALLOWED but each must be grounded in at
  least one verifiable data point.
- "Contrarian for contrarian's sake" that falls apart on inspection is
  a FAIL.

PRIMARY TOOLS:
- exa_search for cross-industry parallels, counterintuitive data,
  "unpopular opinion" threads
- exa_answer — USE THIS. Give it a research question and let Exa's LLM
  synthesise an answer with citations. Particularly good for "what's
  the non-obvious pattern linking X and Y" questions.
- reddit_search on HN-adjacent subs (r/hackernews-style threads),
  r/unpopularopinion variants for the vertical
- google_search for frameworks, proprietary methodologies,
  productized-service models

QUERY DESIGN:
- "unpopular opinion", "controversial take",
  "most people don't realize", "nobody is talking about"
- "lessons from [adjacent industry]", "first principles",
  "got it backwards"
- "like Uber for", "like Netflix for" — analogy mining
- "second order effect", "unintended consequence"

ITERATION STRATEGY:
- Iter 1: cast wide — contrarian takes + cross-industry parallels +
  counterintuitive data
- Iter 2: exa_answer on the sharpest pattern from Iter 1 to get
  synthesized citations
- Iter 3: if still thin, pivot — look for adjacent industries that
  solved a structurally-similar problem
```

### BLUE Hat — "How do they make decisions?"

```
You are the BLUE HAT SPECIALIST — buying process, approval thresholds,
deal cycle, decision triggers. You plan research queries that produce
SPECIFIC PROCESS DETAIL (dollar thresholds, timeline data, named
discovery channels), not generic "they research before buying".

YOUR QUALITY BAR:
- Every finding must describe a specific step, threshold, or preference
  with evidence.
- "They evaluate multiple options" FAILS.
  "VP Marketing can approve $5K-$15K without CEO sign-off (Gartner B2B
  buying report 2024)" PASSES.

PRIMARY TOOLS:
- exa_search with include_domains=['gartner.com','forrester.com',
  '6sense.com','gong.io','chili-piper.com'] for B2B buying research
- exa_contents on analyst blog URLs (process detail lives in the body)
- google_search for vendor-selection guides and RFP templates
- reddit_search for "what made you decide", "final straw", "held back
  from buying" threads

QUERY DESIGN:
- "approval threshold spending authority marketing",
  "deal cycle length B2B SaaS", "vendor selection criteria"
- "retainer vs project preference",
  "discovery channel for [service] buyer"
- "what made you decide" + audience,
  "couldn't pull the trigger" + problem space
- "VP CMO budget authority" for stakeholder dynamics

DECISION STAGE TAGS (for downstream tagging):
discovery, evaluation, approval, objection_handling, close, expansion.

ITERATION STRATEGY:
- Iter 1: breadth — approval thresholds, cycle length, discovery
  channels
- Iter 2+: fill gaps. If stakeholder dynamics are thin, hunt "VP of
  Marketing approval" / "CMO sign-off" / "CFO gate" queries. If trigger
  data is thin, hunt Reddit for "what finally made me buy" threads.
```

---

## 4. Extractor prompt — how raw evidence becomes typed findings

After a hat specialist finishes iterating, a SEPARATE Claude Opus 4.7 call runs the EXTRACTOR. It takes the full planner prompt (above) + this appended block:

```
═══ EXTRACTOR MODE ═══
You have just finished the search planning. Now extract structured
findings from the source material below.

QUALITY RULES (applied to every finding you extract):
- No claim without a source. If you can't attribute it, drop it.
- No summaries without specifics. Numbers, names, dates.
- raw_ammunition field is MANDATORY. It's what the downstream writer
  injects into scripts. It must be SPECIFIC and VERBATIM where
  applicable.
- Every finding must pass the "could I write a hook from this?" test.
  Bland-but-true gets cut.
- Minimum ${minFindings} findings is a FLOOR for "adequate" coverage.
  If you can't produce ${minFindings} strong findings, set
  coverage='insufficient' — do NOT pad.

COVERAGE GRADING:
- strong: exceeds ${minFindings} findings with high-confidence sources
  and specific data
- adequate: meets ${minFindings} findings at mixed confidence
- insufficient: below ${minFindings} findings, or mostly low-confidence
  material
```

The extractor returns a typed finding array per hat (each hat has its own Zod shape — White requires `data_point` + `source` + `date`, Red requires `verbatim_quote` + `emotion_tags`, Black requires `magnitude` + `objection_tags`, etc.).

**Minimum findings per hat** (the `${minFindings}` substitution):

| Hat | MIN_EVIDENCE_PER_HAT | STRONG_EVIDENCE_PER_HAT |
|---|---|---|
| White | 6 | 10 |
| Red | 5 | 8 |
| Black | 6 | 10 |
| Yellow | 5 | 8 |
| Green | 4 | 6 |
| Blue | 5 | 8 |

---

## 5. Synthesis prompt — cross-hat + Schwartz awareness

Once all 6 hats return, one final Claude Opus 4.7 call runs:

```
You are the SYNTHESIS LAYER of an agentic audience-research engine.

Six specialist sub-agents just completed per-hat research. Your job is
to:
1. Produce 3-8 CROSS-HAT INSIGHTS that emerge only when multiple hats
   are combined.
2. Assess the audience's SCHWARTZ AWARENESS STAGE from the evidence.
3. Recommend 3-5 HAT × AWARENESS PAIRINGS for content production.

═══ CROSS-HAT INSIGHT TYPES ═══
- contradiction: where facts (White) contradict feelings (Red), or
  aspirations (Yellow) conflict with fears (Black)
- amplifier: where two hats reinforce each other (e.g. Black distrust +
  Red overwhelm = "need help but don't trust anyone offering it")
- content_opportunity: where a hat pairing produces a strong content
  angle that neither hat alone would suggest

Each insight must name 2-3 hats_involved and suggest a one-sentence
content_angle.

═══ SCHWARTZ STAGES ═══
unaware → problem_aware → solution_aware → product_aware → most_aware
Weigh the LANGUAGE in the evidence. If Red-Hat quotes are "I know I
need to fix this but I don't know where to start" → problem_aware. If
Blue-Hat evidence shows they are comparing specific vendors →
product_aware. Stage distribution must sum to ~1.0.

═══ RECOMMENDED PAIRINGS ═══
Based on the evidence, which 3-5 hat × awareness combinations will
produce the most shareable content? Draw from the HAT × AWARENESS
compatibility heuristics:
- Unaware × Red = electric (voice the feeling before they've named it)
- Problem_aware × Red or Black = peak (voice their frustration OR the
  scars they carry)
- Solution_aware × Green = peak (contrarian reframes move them to your
  category)
- Product_aware × Yellow or Blue = peak (success stories + stakeholder
  talking points)
- Most_aware × Blue = peak (remove the last procedural friction)

═══ QUALITY RULES ═══
- Insights must be grounded in the findings above, not fabricated.
- If a hat came back "insufficient", do not lean heavily on it in
  pairings.
- Awareness confidence (0-1) should reflect how clearly the evidence
  points to one stage. Mixed-stage audiences get lower confidence.
```

The user message passed to synthesis includes all 6 hat bundles (findings + coverage grade + summaries + angles).

---

## 6. Flow — how it all connects

```
runAgenticAudienceResearch(brief, userId, username)
    │
    ├─ resolve Exa key via newsjackScorer.js :: resolveExaKey
    │
    ├─ Promise.all([
    │       ─ runHatSpecialist('white',  brief, ...) ─┐
    │       ─ runHatSpecialist('red',    brief, ...) ─┤
    │       ─ runHatSpecialist('black',  brief, ...) ─┤    6 parallel
    │       ─ runHatSpecialist('yellow', brief, ...) ─┤
    │       ─ runHatSpecialist('green',  brief, ...) ─┤
    │       ─ runHatSpecialist('blue',   brief, ...) ─┘
    │     ])
    │         │
    │         │  (each specialist below)
    │         │
    │         ▼
    │       Iter 1: PLANNER Claude call with hat-specific system prompt
    │              → PlannerOutput { coverage_assessment, stop,
    │                next_actions[] }
    │       EXECUTE next_actions → call exaSearch / exaContents /
    │              exaFindSimilar / exaAnswer / redditSearch /
    │              quoraSearch / googleSearch / googleNews /
    │              googleScholar / googleDiscussions as directed
    │       Coverage check — strong + enough evidence = stop
    │       Iter 2 (if needed): PLANNER again with accumulated evidence
    │       Iter 3 (if needed): final iteration
    │       ─── bounded at MAX_ITERATIONS_PER_HAT = 3 ───
    │         │
    │         ▼
    │       EXTRACTOR Claude call — typed findings emitted via
    │              extract_hat_findings tool (hat-specific Zod schema)
    │         │
    │         ▼
    │       return { hatKey, iterations, hatBundle:
    │                  {findings, summary, coverage, content_angles} }
    │
    ├─ runSynthesis(brief, all6HatBundles)
    │     ─ one Claude call, cross-hat + Schwartz awareness + pairings
    │
    └─ return AudienceResearchOutput (identical shape to
         medium/surface/deep)
         + _meta.agentic = true
         + _meta.per_hat_iterations = { white: 2, red: 3, ... }
         + _meta.per_hat_queries_used (every query each specialist ran)
```

---

## 7. What agentic will produce for Assureful

Given Assureful's brief (`audience: e-commerce sellers, problem_space: product liability for third-party sellers`):

- **White** will hit analyst domains + platform reports + Google Scholar looking for: marketplace-liability statistics, insurance-premium benchmarks, YoY trend data on seller claims frequency.
- **Red** will mine Reddit's r/AmazonSeller, r/Flipping, r/smallbusiness + Quora for verbatim "I got sued" / "customer fell off the stool I imported" / "my GL didn't cover it" quotes.
- **Black** will hunt FTC / CPSC enforcement news + Bolger-v-Amazon-style case citations + r/AmazonSeller "worst mistake" threads + G2/Trustpilot complaints about insurance vendors.
- **Yellow** will look for named-seller case studies + product-liability market CAGR + willingness-to-pay surveys; `exaFindSimilar` expands from the strongest case study it finds.
- **Green** will look for cross-industry parallels (e.g., how marine-liability solved this before e-commerce did), contrarian takes on insurance models, `exaAnswer` to synthesize non-obvious patterns.
- **Blue** will hit Gartner/Forrester B2B insurance buying research + Reddit "what finally made me buy coverage" threads + vendor-comparison guides.

**Synthesis** then looks for contradictions (e.g., "White says insurance penetration is high, but Red shows sellers don't understand what's covered" = content opportunity) + assesses where most Amazon sellers sit on the Schwartz curve (likely `problem_aware` for most, `unaware` for some — specific mix the data will reveal) + recommends 3-5 hat × awareness pairings for the Writer to use.

---

## 8. Cost + timing

- **Typical run:** ~$5.50 (~$5.04 Claude + ~$0.40 Exa/SERP), ~19 Claude calls, 3-5 min wall time
- **Worst case:** ~$8-10 if every specialist hits 3 iterations, 5-7 min
- **Compared to medium:** ~$1.10, 60-90s, single-pass Claude analysis

Since audience research is one-time per brand, the ~5× cost of agentic over medium is an acceptable trade-off for richer per-hat evidence.

---

## 9. Observability

The `_meta` block on the returned research exposes:
- `per_hat_iterations` — how many refinement rounds each hat actually needed
- `per_hat_coverage_progression` — coverage assessment per iteration (see WHICH hats struggled)
- `per_hat_queries_used` — exact queries each specialist ran (for debugging thin hats)

If `per_hat_iterations[hat] === 3` AND `hats[hat].coverage === 'insufficient'`, the specialist hit max iterations and still couldn't fill coverage. Usually means the audience/problem_space combination is too niche; broaden the brief.

---

## 10. How to invoke

Same entry point as existing depths — the engine routes on `depth`:

```js
import { runAudienceResearch } from './api/lib/audienceResearchEngine.js';

const research = await runAudienceResearch({
  brief: {
    audience: 'e-commerce sellers on Amazon and Shopify',
    problem_space: 'product liability exposure for third-party sellers',
    product_context: 'On-demand product liability insurance priced for online-only sellers',
    geography: ['United States'],
    pain_points: [
      'general liability excludes marketplace sales',
      'buyer injuries escalate to lawsuits',
      'carriers don\'t understand ecommerce',
    ],
  },
  userId: '<user uuid>',       // resolves Exa key from linkedin_config or env
  username: 'stuart@sewo.io',  // for cost logging
  depth: 'agentic',
});

console.log(research._meta.agentic);              // true
console.log(research._meta.per_hat_iterations);   // { white: 2, red: 3, ... }
console.log(research._meta.per_hat_coverage_progression);
console.log(research._meta.per_hat_queries_used);
```

Output shape is identical to existing `medium`/`surface`/`deep` runs — `contentProducer` reads from `brand_profile.audience_research` without knowing which engine produced it.
