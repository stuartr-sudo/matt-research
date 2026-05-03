# Research → Distiller → Writer — The Full Guide

> Status: shipped 2026-04-23. Commit `ce72e60`.
>
> This guide is the operator manual for the content-pipeline upgrade. It covers
> what the three layers do, when each tool fires, what they cost, and how to
> extend them. Read this + [research_context.md](./research_context.md) together.

---

## 1. The three-tier pipeline

```
┌────────────────────┐   ┌──────────────────────┐   ┌──────────────────────┐
│  RESEARCH LAYER    │──▶│   BRIEF DISTILLER    │──▶│   WRITER (Opus 4.7)  │
│  Exa + SERP        │   │   Sonnet 4.6 + cache │   │   Fichtean Writer    │
│                    │   │                      │   │                      │
│  Fans out to 10+   │   │  Turns raw firehose  │   │  Writes platform-    │
│  streams in        │   │  into ranked, deduped│   │  native copy from a  │
│  parallel, returns │   │  DistilledBriefSchema│   │  clean, grounded     │
│  research_context  │   │  JSON object         │   │  brief               │
└────────────────────┘   └──────────────────────┘   └──────────────────────┘
    ~$0.05-0.08           ~$0.015-0.03 (cached)         ~$0.20-0.60
    per topic              per topic                    per topic × format
```

Why three tiers?

- **Research** gets the evidence. Thin, wide, cheap-per-call.
- **Distiller** compresses + ranks + dedupes. Runs Sonnet — the right tier for extraction work. Prompt-cached so the stable contract prompt reads at 10% after the first call.
- **Writer** writes. Opus only sees pre-digested signal, so it spends tokens on craft, not parsing.

Running Opus on the distillation work is lighting money on fire. Running Haiku on the writing work drops quality. This separation is the point.

---

## 2. When each tool fires

### 2.1 On every workspace run

Every workspace run iterates over `workspace_runs.items[]`. For each topic:

1. **Cache check** against `research_contexts` (keyed by `user_id + query`, 7-day TTL). Hit → reuse.
2. **Research miss** → [`researchTopic()`](../api/lib/topicResearcher.js) fans out in parallel to:
   - `exa_news` — Exa semantic news search (trusted-domain whitelist, 30-day window)
   - `exa_contents` — Exa Contents on the top 2–4 URLs → clean markdown + highlights
   - `serp_news` — Google News (locale-aware, qdr:w freshness)
   - `serp_paa` — Google "People Also Ask" (verbatim reader questions)
   - `serp_trends` — Google Trends TIMESERIES (for the trend gate)
   - `serp_youtube` — YouTube search (video_results + shorts_results, outlier patterns)
   - `serp_forums` — Google discussions_and_forums (voice-of-customer)
   - `serp_case_law` — Google Scholar case law (for legal-adjacent brands)
   - `serp_ads` — Google Ads Transparency (when `advertiser_id` is configured)
   - `paa_answers` — optional Exa `/answer` enrichment on top-K PAA questions
3. **Persist** to `research_contexts.context_json` for the TTL window.
4. **Distill** via [`distillBrief()`](../api/lib/briefDistiller.js) — Sonnet 4.6 call with cached system prompt → `DistilledBriefSchema` JSON.
5. For each configured format (`post`, `carousel`, `ad`), call `fichteanWriter.generate({ ..., research_context, distilled_brief, ... })`.

### 2.2 On a schedule (Exa Monitors)

Use Monitors for **ambient** intelligence that doesn't need to be live per run:

- Weekly scan of competitor brand mentions → seeds the topic pool
- Nightly industry-news refresh with a keyword-triggered `output.content` schema
- Monthly check on case-law updates for Assureful-style legal brands

Flow:
- `POST /api/monitors` → [`createMonitor()`](../api/lib/exaResearch.js) → stores `exa_monitors` row with one-time `webhook_secret`
- Exa runs on schedule → hits `POST /api/webhooks/exa-monitor`
- [`verifyMonitorWebhook()`](../api/lib/exaResearch.js) HMAC-verifies `Exa-Signature`
- Run output persists to `exa_monitor_runs.output` (jsonb) and updates the mirror row

### 2.3 Multi-topic runs — automatic Batch API path (SHIPPED 2026-04-23)

When a `workspace_runs.items[]` has ≥2 topics, the runner **automatically**
routes distillation through the Anthropic Batch API (flat 50% discount)
instead of running Sonnet realtime once per topic. The user doesn't have to
pick a mode — the runner decides.

**Status lifecycle** (UI reads this to render progress):

```
queued → researching → distilling → running → completed | failed
```

- `queued` — created, not picked up yet
- `researching` — runner is fetching `research_context` for every item (sequential, cached)
- `distilling` — all research done, Anthropic batch submitted; runner returns. **User can close the window here — batch results persist on Anthropic's side for 29 days**
- `running` — poller received batch completion, resumed the run, Writer is producing outputs
- `completed` — all Writer outputs done
- `failed` — batch or Writer failed; `workspace_runs.error` + `distiller_batches.error` carry the reason

**Durability guarantees**:
- A `distiller_batches` row is inserted with `anthropic_batch_id` before the runner returns.
- Even if our server crashes mid-batch, the cron poller picks it up again on next boot.
- Compare-and-swap claim (`status='in_progress'` → `status='processing'`) prevents double-fire if two poller ticks overlap.
- `results_persisted` flag ensures idempotency: a re-processed batch is a no-op.

**Operator primitives** (library-level):
- `submitDistillBriefBatch(items)` → `{ id, processing_status }` — submits a raw batch
- `collectDistillBriefBatch(batchId)` → `Map<custom_id, DistilledBrief | { error }>` — reads results

Use these directly for one-off backfills, prompt A/B tests, or non-workspace use cases.

**Compound discount when batching cached prompts**:

| Token type | Standard | Cached (read) | Batch | Batch + Cache read |
|---|---|---|---|---|
| Sonnet 4.6 input | $3.00/M | $0.30/M (90% off) | $1.50/M (50% off) | **$0.15/M (95% off)** |

Since our STRICT_CONTRACT_PROMPT is ~3-4KB and identical across every
distillation, the cached portion dominates input token count — meaning
batched multi-topic runs are roughly 20× cheaper on input than a naive
realtime Opus preprocessor.

**Single-topic runs** bypass batching (overhead not worth it). Realtime
Sonnet inline is faster on 1 item.

---

## 3. Tool reference with cost

All calls log to `cost_ledger` with `category`, `operation`, `model`, tokens, and `metadata`. The workspaceRunner emits a per-run cost summary rolled up by category.

### 3.1 SERP ([api/lib/serpResearch.js](../api/lib/serpResearch.js))

All SERP calls land under `category='serp'`, `model='serp-search'`, `per_search: $0.015` (adjust for your plan).

| Helper | Engine | Returns | Typical use |
|---|---|---|---|
| `googleSearch({query})` | `google` | organic + knowledge_graph + answer_box | General-purpose web search |
| `googleRelatedQuestions({query, expandDepth})` | `google` → `google_related_questions` | PAA tree with optional expansion | Reader questions |
| `googleNews({query, gl, tbs})` | `google_news` | Fresh dated news | Trending seeds |
| `googleTrends({query, date, geo})` | `google_trends` | TIMESERIES + rising/top queries + trajectory | Trend gate |
| `youtubeSearch({query})` | `youtube` | video_results + shorts_results + channel_results | Outlier patterns |
| `googleShortVideos({query})` | `google_short_videos` | Short-form video results | Visual reference research |
| `googleAdsTransparency({advertiser_id})` | `google_ads_transparency_center` | Competitor's running ad creatives | Competitive intel for ad runner |
| `googleScholarCaseLaw({query, case_id})` | `google_scholar_case_law` | Case opinions + citations | Assureful-style legal brands |
| `googleDiscussionsAndForums({query})` | `google` (discussions_and_forums feature) | Forum/Reddit snippets | Voice-of-customer |

### 3.2 Exa ([api/lib/exaResearch.js](../api/lib/exaResearch.js))

All Exa calls land under `category='exa'`. Model string is `exa-<operation>`.

| Helper | Endpoint | Pricing | Typical use |
|---|---|---|---|
| `exaSearch({query, type, contents})` | `/search` | $0.005/search | General semantic search |
| `exaNewsSearch({query, includeDomains})` | `/search` (news preset) | $0.005/search | Trusted-domain news with highlights |
| `exaContents({urls, text, highlights, maxAgeHours})` | `/contents` | $0.001/URL | Clean markdown extraction |
| `exaFindSimilar({url})` | `/findSimilar` | $0.005/search | Find similar pages |
| `exaAnswer({query})` | `/answer` | $0.010/search | RAG Q&A with citations (for PAA enrichment) |
| `createMonitor`, `listMonitors`, `getMonitor`, `updateMonitor`, `deleteMonitor`, `triggerMonitor`, `listMonitorRuns`, `getMonitorRun` | `/monitors/*` | Create is free; runs billed per search | Scheduled ambient research |
| `verifyMonitorWebhook(rawBody, header, secret)` | local HMAC-SHA256 | free | Webhook signature check |
| `createWebset`, `getWebset`, `listWebsetItems`, `cancelWebset` | `/websets/*` | Varies by enrichments | Curated bulk datasets |

### 3.3 Orchestrator ([api/lib/topicResearcher.js](../api/lib/topicResearcher.js))

```js
const ctx = await researchTopic({
  query,
  locale_gl,  locale_hl,  trends_geo,
  num_news, num_content_urls,
  news_include_domains, advertiser_id,
  enabled: ['exa_news','exa_contents','serp_news','serp_paa',
            'serp_trends','serp_youtube','serp_ads',
            'serp_case_law','serp_forums','paa_answers'],
  paa_answer_count: 0,   // enable 2-3 for deep PAA grounding
  case_law_query,        // override if the topic phrasing doesn't map
  location,              // US city/state for forums geo-targeting
  username,
});

if (!isTopicTrending(ctx, { minAvg: 10, minTrajectory: -0.25 })) {
  // Gate: skip Opus on flat topics
}
```

### 3.4 Distiller ([api/lib/briefDistiller.js](../api/lib/briefDistiller.js))

```js
// Realtime path — used by workspaceRunner
const brief = await distillBrief({
  topic, brandKit, brandProfile, researchContext, designLanguage, username,
});

// Batch path — for overnight pre-computation
const batch = await submitDistillBriefBatch([
  { custom_id: 'topic-1', topic, brandKit, brandProfile, researchContext, designLanguage },
  { custom_id: 'topic-2', topic, brandKit, brandProfile, researchContext, designLanguage },
]);
// ... poll/wait for batch.processing_status === 'ended' ...
const results = await collectDistillBriefBatch(batch.id);
```

**Cost per realtime call** (Sonnet 4.6):
- Input: ~3–5K tokens (brand data + research trimmed) at $3/M = ~$0.01–0.015
- Output: ~1–3K tokens at $15/M = ~$0.015–0.045
- Realtime total: ~$0.025–0.06 per topic
- With prompt caching: ~$0.01–0.02 per topic on cache hits (10% of input price on the 4K-token contract prompt)

**Cost via Batch API**: 50% of the above → ~$0.012–0.03 per topic.

---

## 4. The `DistilledBrief` schema

```ts
type DistilledBrief = {
  topic_clarity: {
    topic_restated: string;
    primary_angle: string;
    alternative_angles: string[];
    avoid: string[];
  };
  grounding: {
    key_facts:   Array<{ claim, source_url, source_title, confidence: 'high'|'medium'|'low' }>;
    key_numbers: Array<{ number, context, source_url }>;
    key_quotes:  Array<{ quote, source, context }>;
    case_law:    Array<{ case_name, jurisdiction, year, holding }>;
  };
  audience_signals: {
    reader_questions_ranked: Array<{ question, priority: 1..5, answer_gap }>;
    voice_of_customer: Array<{ quote, source, emotion }>;
    recommended_hat: 'white'|'red'|'black'|'yellow'|'green'|'blue';
    recommended_awareness_stage: 'unaware'|'problem_aware'|'solution_aware'|'product_aware'|'most_aware';
    hat_awareness_rationale: string;
  };
  market_pulse: {
    trajectory: 'rising'|'flat'|'falling'|'unknown';
    why_now: string;
    outlier_patterns: Array<{ hook_pattern, example, views }>;
    competitor_angles: Array<{ competitor, angle, format }>;
  };
  brand_alignment: {
    brand_voice_applied: string;
    fits_brand_expertise: boolean;
    design_language_fit_score: 1..5;
    design_language_rationale: string;
    brand_accent_color: string;
  };
  emission_guide: {
    recommended_emotional_driver: 'fear'|'identity'|'curiosity'|'injustice'|'wonder';
    recommended_post_style: 'paradox'|'story_pivot'|'evidence_stack'|'myth_killer'|'framework'|'quiet_confession'|'autopsy'|'how_to_breakdown'|'deep_dive';
    headline_candidates: string[];
    eyebrow_candidates: string[];
    marker_word_candidates: string[];
    image_subject_direction: string;
    platforms_to_skip: string[];
  };
  _meta: {
    distiller_model: string;
    distilled_at: string;
    research_streams_ok: number;
    input_tokens: number;
    output_tokens: number;
    cache_read_input_tokens: number;
    cache_creation_input_tokens: number;
    attempts?: number;
  };
};
```

Every string has a length cap enforced in the system prompt; every array has reasonable mins/maxes in the Zod schema. The contract prompt itself is the source of truth for field semantics — when modifying the schema, modify the prompt and vice versa.

---

## 5. Writer integration contract

The Writer (user's domain) receives both `research_context` and `distilled_brief` in every `fichteanWriter.generate()` call. Suggested integration:

```js
// In fichteanWriter/index.js:generate, before dispatching:
const distilled = params.distilled_brief;
if (distilled) {
  // Use distilled.emission_guide to pick driver + style if not overridden
  if (!params.emotionalDriver) params.emotionalDriver = distilled.emission_guide.recommended_emotional_driver;

  // Build a compact prompt section from the brief
  params._briefSection = [
    `PRIMARY ANGLE: ${distilled.topic_clarity.primary_angle}`,
    `AVOID: ${distilled.topic_clarity.avoid.join(' · ')}`,
    'GROUNDED FACTS (use these verbatim when citing):',
    ...distilled.grounding.key_facts.map(f => `  - ${f.claim} [${f.source_title}]`),
    'READER QUESTIONS (top 3 — frame content to answer these):',
    ...distilled.audience_signals.reader_questions_ranked.slice(0, 3).map(q => `  - ${q.question}`),
    `HEADLINE CANDIDATES: ${distilled.emission_guide.headline_candidates.join(' | ')}`,
    `MARKER: ${distilled.emission_guide.marker_word_candidates.join(', ')}`,
    `IMAGE: ${distilled.emission_guide.image_subject_direction}`,
  ].join('\n');
}

// Each format adapter concatenates params._briefSection into its user message.
```

Fallback: if `distilled_brief` is null (Distiller failed or disabled), fall back to `research_context` raw — or to the pre-brief behaviour if `research_context` is also null. The Writer never throws on missing distilled brief.

---

## 6. Cost ceilings and budgeting

Typical cost per topic (one full workspace run with 3 formats — post + carousel + ad on one platform each):

| Step | Calls | $ |
|------|-------|---|
| topicResearcher (all 7 default streams) | 7 | $0.06 |
| briefDistiller (Sonnet realtime, cache miss) | 1 | $0.03 |
| Writer (Opus, social_post) | 1 | $0.25 |
| FAL nano-banana-2 (post bg image) | 1 | $0.04 |
| composition planner (Opus) per post | 1 | $0.22 |
| Writer (Opus, carousel) | 1 | $0.30 |
| Planner per carousel card × ~7 | 7 | $1.50 |
| FAL per carousel base image | 1 | $0.04 |
| Writer (Opus, ad_meta) | 1 | $0.28 |
| FAL × 3 ad variations | 3 | $0.12 |
| Planner × 3 ad variations | 3 | $0.66 |
| **TOTAL per topic** | ~27 | **~$3.50** |

Levers to pull:
- **Skip carousel** when the hook doesn't need 7 slides → saves ~$2.
- **Prompt caching on Writer calls** — if a brand's writer system prompt is stable (it usually is), cache it. Matches the Distiller pattern.
- **Batch mode for pre-computing briefs** overnight → 50% off Distiller.
- **Trend gate before generation** → skip Opus entirely on flat topics: `if (!isTopicTrending(ctx)) return;`
- **Reuse `research_contexts` cache** — same topic retried within 7 days = free research.

---

## 7. Operator playbook

### 7.1 Test a live research call

```bash
node -e "
  import('dotenv').then(async (d) => {
    d.default.config({ override: true });
    const { researchTopic } = await import('./api/lib/topicResearcher.js');
    const ctx = await researchTopic({
      query: 'YOUR QUERY HERE',
      locale_gl: 'au', trends_geo: 'AU',
      num_news: 4, num_content_urls: 2,
      enabled: ['exa_news','exa_contents','serp_paa','serp_trends','serp_forums'],
      username: 'operator-check',
    });
    console.log(JSON.stringify(ctx._telemetry, null, 2));
  });
"
```

### 7.2 Create a monitor

```bash
curl -X POST https://stitchstudios.app/api/monitors \
  -H "Authorization: Bearer $USER_JWT" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Assureful competitor news",
    "search": { "query": "ecommerce parcel liability insurance startup funding", "numResults": 10,
                "contents": { "highlights": { "maxCharacters": 4000 } } },
    "trigger": { "type": "interval", "period": "7d" },
    "brand_profile_id": "a662a704-67f8-4c53-82be-2ae82c813745",
    "purpose": "competitor_watch"
  }'
```

### 7.3 Trigger a monitor manually

```bash
curl -X POST https://stitchstudios.app/api/monitors/<id>/trigger \
  -H "Authorization: Bearer $USER_JWT"
```

Monitor output lands in `exa_monitor_runs.output` (jsonb) via webhook — query that table to inspect.

### 7.4 Clear stale research

```sql
delete from research_contexts where expires_at < now();
```

Handled automatically by the table's `expires_at` default (7 days), but manual cleanup is fine.

### 7.5 Rotate API keys

When rotating EXA / SERP / ANTHROPIC keys (which you should do whenever they've been pasted in chat):
1. Generate new key at the provider dashboard
2. `fly secrets set ANTHROPIC_API_KEY=... EXA_API_KEY=... SERP_API_KEY=...`
3. `fly deploy` — restarts machines with new env
4. Update local `.env` to match for dev parity
5. Revoke old key at provider

---

## 8. Extending the pipeline

### 8.1 Add a new research stream

1. Add a helper to `api/lib/serpResearch.js` or `api/lib/exaResearch.js` with:
   - Clear typed params
   - `logSerpCost` / `logExaCost` call
   - Minimal output shape (don't forward the whole raw JSON)
2. Import into `topicResearcher.js` and add:
   - An entry in `allStreams`
   - A promise in the parallel fan-out
   - A telemetry entry
   - A field on the returned `research_context`
3. Add pricing to `costLogger.js` `PRICING`
4. Update the Distiller's user-message builder to include the new stream
5. Update the Distiller's STRICT_CONTRACT_PROMPT to describe how to use the new evidence
6. Extend `DistilledBriefSchema` if the stream surfaces a new field category
7. Update this guide's tool reference

### 8.2 Extend the DistilledBrief

Any new field needs to be:
1. Added to the Zod schema with a default that keeps the brief valid even when Sonnet skips the field
2. Described in the STRICT_CONTRACT_PROMPT under its section
3. Reflected in `research_context.md` if the Writer is expected to consume it

### 8.3 Add an auto-escalation tier (if Sonnet drops quality)

Currently the Distiller is Sonnet-only. If you start seeing sparse briefs:
1. Add an `attempts` loop like the Writer's `runWithQualityRetry`
2. Try Sonnet first; escalate to Opus if key fields are empty
3. Keep prompt caching on both tiers — the cache is shared when the system prompt is identical

### 8.4 Toggle batch for your use case

Realtime (workspace run triggered by user): keep `distillBrief()` inline.

Scheduled (overnight topic-pool refresh, cron brief backfill, bulk test runs): use `submitDistillBriefBatch` + `collectDistillBriefBatch`. Flat 50% discount, ≤24h SLA, usually minutes.

---

## 9. Testing checklist

Before calling a research-layer change done:
- [ ] Import all modified modules via `node -e "Promise.all([import(...), ...])"` — no syntax errors
- [ ] Run `researchTopic()` live with a real query → every enabled stream returns `ok: true` or a typed error in telemetry
- [ ] Run `distillBrief()` twice in a row → second call shows `cache_read_input_tokens > 0` (cache hit)
- [ ] Check `cost_ledger` — every SERP + Exa + Anthropic call produced a row under the right `username`
- [ ] If the change touches the Distiller schema: run a fresh `distillBrief()` and confirm every section is populated when research material is available, and that arrays default correctly when it isn't
- [ ] If the change touches routes: probe `/api/health` + check auth middleware didn't break anything downstream

---

## 10. Operator playbook — batch mode specifics

### 10.1 Watch a running batch

```bash
node -e "
import('dotenv').then(async (d) => {
  d.default.config({ override: true });
  const { createClient } = await import('@supabase/supabase-js');
  const s = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);
  const { data } = await s.from('distiller_batches')
    .select('id, anthropic_batch_id, status, anthropic_status, request_counts, results_persisted, submitted_at')
    .eq('status', 'in_progress')
    .order('submitted_at', { ascending: false });
  console.table(data);
});
"
```

### 10.2 Manually trigger the poller

```bash
curl -X POST https://stitchstudios.app/api/cron/process-distiller-batches \
  -H "x-cron-secret: $CRON_SECRET"
# Or for local dev:
curl -X POST http://localhost:3003/api/cron/process-distiller-batches
```

The in-process worker also runs every 45s automatically.

### 10.3 Recover a stuck 'processing' row

If a server crash leaves a batch in `status='processing'` past the point
where Anthropic has delivered results (rare — poller catches up on next
tick normally), you can force-reset it:

```sql
update distiller_batches
   set status = 'in_progress', updated_at = now()
 where status = 'processing'
   and updated_at < now() - interval '10 minutes';
```

Next poller tick will pick it up and process cleanly (the compare-and-swap
claim still prevents double-fire).

### 10.4 Force-inline even on multi-item runs (for testing)

```js
await runWorkspaceRun({
  runId, userId, username,
  options: { forceInline: true }
});
```

---

## 11. Known gaps / TODO

- **`distilled_briefs` DB cache** not yet implemented — briefs are rebuilt from `research_contexts` every run. Add a companion cache table if retry-density becomes a problem.
- **Auto-escalation to Opus** on Distiller output failure is not implemented. Sonnet is reliable in smoke tests but hasn't been stressed at scale.
- **Monitor webhook backfill** — if our server is down when Exa delivers a webhook, Exa retries for a while but eventually gives up. Consider a `listMonitorRuns` reconciliation job.
- **SERP ads_transparency** needs a per-brand `advertiser_id` map — currently callers must pass it manually. Add to `brand_profiles.competitor_advertiser_ids jsonb` when you want UI-driven configuration.
- **Local dev** can't receive Exa webhooks at `https://stitchstudios.app` — set up an ngrok tunnel and set `WEBHOOK_BASE_URL` to the tunnel URL for local testing.
- **Writer-side `_briefSection` integration** is a contract, not yet implemented — that's the user's work per the split ownership.
