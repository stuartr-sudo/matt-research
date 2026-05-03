# `research_context` — Writer-Side Contract

> Status: shipped 2026-04-23. Built by the research layer (Exa + SERP), consumed by the Writer.
>
> Owner of this shape: research team. Owner of Writer integration: Writer team.

## What it is

`research_context` is an evidence bundle attached to every call into
`fichteanWriter.generate({...})`. It carries everything the Writer needs to
ground a topic in real facts — replacing the old "here's a headline, make
something up" pattern.

The workspaceRunner fetches it ONCE per topic (cached in `research_contexts`
with a 7-day TTL) and passes the same bundle to every format call
(post / carousel / ad) for that topic. This keeps formats consistent:
the carousel body and the post caption both cite the same Bloomberg article.

## Where it comes from

```
Exa News     ┐
Exa Contents ├─── researchTopic() ── research_context ──▶ fichteanWriter.generate({ ..., research_context })
SERP News    │                               │
SERP PAA     │                               ├─▶ research_contexts (DB cache, 7d TTL)
SERP Trends  │                               └─▶ cost_ledger (per-stream rows)
SERP YouTube │
SERP Ads     ┘
```

Source code: [api/lib/topicResearcher.js](../api/lib/topicResearcher.js).
Runner wiring: [api/lib/workspaceRunner.js](../api/lib/workspaceRunner.js) — search for `researchTopic`.

## Shape (TypeScript-esque)

```ts
type ResearchContext = {
  query: string;                     // the topic we researched (verbatim)
  locale: { gl: string; hl: string; trends_geo: string };

  // Exa News — titles + URLs + highlights from trusted news domains
  exa_news: null | Array<{
    title: string;
    url: string;
    publishedDate: string;           // ISO 8601
    highlights: string[];            // key-excerpt snippets
    domain: string;                  // hostname for citation
  }>;

  // Exa Contents — clean markdown + highlights from the top N URLs
  extracted_content: null | Array<{
    url: string;
    title: string;
    text: string | null;             // full markdown, up to 8000 chars
    highlights: string[];            // up to ~3000 chars total
    publishedDate: string;
  }>;

  // SERP Google News — complementary fresh index, locale-aware
  serp_news: null | Array<{
    title: string;
    link: string;
    snippet: string;
    date: string;                    // "MM/DD/YYYY, HH:MM AM, +0000 UTC"
    source: string;                  // publication name
  }>;

  // SERP "People Also Ask" — real Google reader questions
  related_questions: null | Array<{
    question: string;
    snippet: string;                 // Google's own answer snippet
    title: string;
    link: string;
  }>;

  // SERP Google Trends — used as a go/no-go gate
  trends: null | {
    trajectory: number | null;       // >0.2 rising, <-0.2 falling, null unknown
    average_interest: number | null; // 0-100 scale
    latest_interest: number | null;
    rising_queries: Array<{ query: string; value: number }>;
    top_queries:    Array<{ query: string; value: number }>;
  };

  // SERP YouTube — outlier patterns (the proven hooks/titles)
  youtube: null | {
    videos: Array<{
      title: string;
      link: string;
      channel: string;
      published_time: string;
      views: string | null;          // "4.2M views", "127K views", etc.
      duration: string;
      description: string;
      thumbnail: string | null;
    }>;
    shorts: Array<{ /* same shape as videos */ }>;
  };

  // SERP Google Ads Transparency — optional; populated when an advertiser_id
  // is passed (for competitor intelligence). Typically null for organic posts.
  competitor_ads: null | Array<{
    creative_id: string;
    format: string;                  // 'video' | 'image' | 'text'
    first_shown: string;
    last_shown: string;
    preview_url: string;
    text: string;                    // ad headline/description
    video_url: string | null;
    image_url: string | null;
    landing_url: string | null;
  }>;

  // Telemetry — which streams succeeded, failure reasons, duration
  _telemetry: {
    started_at: string;
    completed_at: string;
    duration_ms: number;
    streams: Record<string, { ok?: boolean; error?: string; skipped?: boolean; result_count?: number; question_count?: number; video_count?: number; shorts_count?: number; ad_count?: number; trajectory?: number; avg?: number }>;
  };
};
```

## Stream semantics — when to trust each field

| Stream | Confidence | Use for |
|--------|-----------|---------|
| `extracted_content[].highlights` | **Highest** | Verbatim quotes, stats, named parties — direct citation. The headline of the containing article is the citation target. |
| `extracted_content[].text` | High | Broader context, historical detail. Paraphrase OK. |
| `exa_news[].highlights` + `serp_news[].snippet` | Medium | Context, trend-of-coverage. Avoid verbatim stats without cross-checking against `extracted_content`. |
| `related_questions[].question` | **Highest for framing** | These are real reader queries. Great for hooks and for structuring the body around "Here's what you actually want to know". |
| `trends.trajectory` / `trends.average_interest` | High | Relevance/timeliness signal. Don't cite in copy — just use to decide whether the topic is worth writing up. |
| `trends.rising_queries` | High | Alternative angles + long-tail variations for eyebrow text and follow-up post ideas. |
| `youtube.videos[].title` + `.views` | Medium | Outlier pattern study — steal the title hook structure, NOT the claims. High-view count = proven emotional resonance. |
| `youtube.videos[].description` | Low | Often scraped/truncated. Don't quote. |
| `competitor_ads[].text` | High | What's working in the market. Use for angle diversity and for the Ad runner's image briefs. Never plagiarise — differentiate. |

## Grounding rules (already in Writer prompts — reinforce these)

1. **"Specific number or named entity → must come from `extracted_content` or `related_questions`."** If a headline wants to say "73% of sellers..." and there's no 73% in the bundle, the Writer must hedge to "Most sellers..." or pick a real number from the extracts.
2. **Prefer highlights over text.** Highlights are already-curated salient excerpts; full text may include boilerplate.
3. **Paraphrase `extracted_content.text` — but quote `related_questions[].question` verbatim.** Reader questions ARE the reader's mental model; re-wording them loses the specificity that makes the post feel recognised.
4. **`_telemetry.streams.<stream>.ok: false` means that stream is missing.** Degrade gracefully — never mention the missing stream to the reader.
5. **Null `research_context` is valid.** Writer falls back to zero-grounding mode (current behaviour before this wiring). Don't throw.

## Suggested Writer integration

```js
// In fichteanWriter/index.js:generate — before dispatching to the format adapter:
if (params.research_context) {
  // Attach as a prompt-section on the params so every format sees it.
  params._research_section = buildResearchSection(params.research_context);
}

// In each format adapter (postsProductionEngine.js, carouselProductionEngine.js,
// ad_copy.js), concatenate params._research_section into the user message:
const userMessage = [
  '═══ RESEARCH CONTEXT (ground your output in this) ═══',
  params._research_section || '(no research available — hedge numeric claims)',
  '',
  '═══ CONTENT BRIEF ═══',
  briefSection,
  ...
].join('\n');
```

You can lift the formatter from `topicResearcher.researchContextToPrompt()` or
write a richer Writer-flavoured one.

## Cost profile (typical topic)

~$0.05–0.10 per research pass depending on number of Contents URLs and
whether Ads Transparency is invoked. Per-stream cost rows are logged to
`cost_ledger` under `category='exa'` and `category='serp'` with `username`
matching the workspace run. The workspaceRunner's end-of-run cost summary
rolls them up with the Anthropic + FAL totals.

## How to add a new stream

1. Add the helper to `api/lib/serpResearch.js` or `api/lib/exaResearch.js`.
2. Include it in the parallel fan-out inside `researchTopic()`.
3. Add a field to `ResearchContext` and the `_telemetry.streams` breakdown.
4. Add pricing to `costLogger.js` PRICING.
5. Update this doc.

## Monitors (longer-running companion)

`research_context` is live-per-run. For brand-level ambient intelligence
(competitor ads changing, your niche's news cycle), use Exa Monitors via
`POST /api/monitors` with a webhook pointing at `/api/webhooks/exa-monitor`.
Runs land in `exa_monitor_runs.output` (jsonb) and can seed future
`workspace_runs.items[]` automatically.
