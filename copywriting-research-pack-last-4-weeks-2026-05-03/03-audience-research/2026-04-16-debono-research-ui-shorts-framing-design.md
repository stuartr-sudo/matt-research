# DeBono Research UI + Shorts Builder Intelligent Framing

**Date:** 2026-04-16
**Status:** Approved
**Scope:** Two tightly coupled features delivered together

---

## Problem

The Fichtean Writer's DeBono × Schwartz audience research engine (Phase 4) is fully built but has zero frontend visibility. There is:
- No button to trigger audience research
- No way to view research results (6 hats, coverage, findings, cross-hat insights)
- No way for the Shorts Builder to use research data when generating scripts

The backend auto-population path works (`extractAudienceFraming()` → `_audienceFraming` → system prompt injection), but no data ever flows into it because nothing triggers research and nothing passes the framing downstream.

## Solution

Two features shipped together:

1. **DeBono Research section in Brand Kit Strategy tab** — a "Research Audience" button that triggers `POST /api/brands/research`, stores results on the brand profile, and displays structured findings inline with coverage indicators.

2. **Shorts Builder intelligent audience framing** — when a brand profile has research data and the user generates a script, `preview-script.js` auto-extracts the right hat + awareness stage based on the content angle's emotional driver and passes `_audienceFraming` to the production engine. A passive indicator pill in Step 1 shows what framing is active.

---

## Feature 1: DeBono Research in Brand Kit Strategy Tab

### Placement

Bottom of the Strategy tab in `BrandKitModal.jsx`, after the Content Angles section (after line 1208), before the `</TabsContent>` close. Purple accent bar matching the Strategy tab theme.

### Component: `AudienceResearchPanel.jsx`

New component at `src/components/brand/AudienceResearchPanel.jsx`. Self-contained — handles its own API calls. The Brand Kit modal mounts it and passes:

```jsx
<AudienceResearchPanel
  brandProfileId={linkedBrandProfileId}
  isReady={!!form.brand_domain && !!form.target_viewer}
  initialResearch={brandProfile?.audience_research}
  researchedAt={brandProfile?.audience_research_at}
/>
```

### Three visual states

**State 1: No research yet**
- Section header: "Audience Research (DeBono × Schwartz)"
- Info text: "Run deep audience research to automatically enrich all content with real quotes, data points, and psychological insights."
- Requirements check: if `brand_domain` or `target_viewer` are empty, show a muted message: "Fill in Brand Domain and Target Viewer above to enable research."
- Depth selector: small dropdown (Surface / Medium / Deep), default Medium
- Button: "Research Audience" — purple (`bg-[#7C3AED] hover:bg-[#6D28D9]`), with `Search` icon. Disabled when requirements not met.

**State 2: Researching**
- Button disabled, shows `Loader2` spinner + "Researching..."
- Below button: phase indicator text cycling through:
  - "Searching across 60+ sources..." (first 30s)
  - "Fetching full article content..." (30-60s)
  - "Analyzing with Claude Opus..." (60-90s)
- No progress bar (we don't have real progress events from the API).

**State 3: Research complete**
- **Awareness stage badge** — colored pill at top. E.g. "Problem-Aware · 78% confidence". Colors: unaware=gray, problem_aware=orange, solution_aware=blue, product_aware=green, most_aware=teal.
- **Hat cards grid** — 2×3 grid of collapsible cards, one per hat.
- **Cross-hat insights** — collapsible section showing 3-8 synthesis insights.
- **Recommended pairings** — top 3-5 hat×awareness combos.
- **Metadata footer** — "Researched 2h ago · Medium depth · 47 sources · 120 queries"
- **Actions row** — "Refresh Research" button (secondary style, small) + depth dropdown.

### Component: `HatCard.jsx`

New component at `src/components/brand/HatCard.jsx`. Renders one hat's findings.

Props:
```jsx
<HatCard
  hatKey="red"           // white | red | black | yellow | green | blue
  hatData={research.hats.red}  // { findings, summary, content_angles, coverage }
  defaultOpen={false}
/>
```

**Collapsed state:** Hat icon (emoji) + hat name + coverage badge (green/yellow/red pill) + findings count.

**Expanded state:** Per-hat finding display varies by schema:

| Hat | Primary display field | Secondary fields |
|---|---|---|
| White | `data_point` + `claim` | `source`, `date`, `confidence` badge |
| Red | `verbatim_quote` (italic, in quotes) | `emotion_tags` as small pills, `context`, `source` |
| Black | `evidence` + `magnitude` (bold) | `objection_tags` as pills, `source`, `date` |
| Yellow | `evidence` | `source`, `date`, `confidence` badge |
| Green | `observation` → `insight` → `implication` (3-step chain) | `source`, `confidence` badge |
| Blue | `claim` + `evidence` | `decision_stage` as pill, `source` |

Each finding also shows `raw_ammunition` in a muted expandable block (click "Show raw" to expand). Source URLs are clickable links.

### Coverage badge colors

- `strong` → `bg-green-100 text-green-700`
- `adequate` → `bg-yellow-100 text-yellow-700`
- `insufficient` → `bg-red-100 text-red-700`

### Data flow

- Research state loaded from `brandProfile.audience_research` (already fetched when the modal loads the brand profile via `GET /api/brands/profiles/:id`)
- "Research Audience" calls `POST /api/brands/research` with `{ brand_profile_id, depth }`
- On success, response updates local `research` state — no modal re-open needed
- "Refresh Research" calls the same endpoint with `force: true`
- Research runs independently of the "Save Brand" button — it writes directly to the brand profile via its own API endpoint

### Error handling

- API error → `toast.error()` with the error message, button re-enables
- Timeout (research takes >3 minutes) → show "Still working... this can take a few minutes for deep research" after 120s
- No special retry logic — the user can click the button again

---

## Feature 2: Shorts Builder Intelligent Audience Framing

### Backend wiring: `api/campaigns/preview-script.js`

After the brand profile and content angle are resolved (after line 110), before the `generateProductionPackage()` call (line 112):

```javascript
// Auto-populate audience framing from brand research
let audienceFraming = null;
if (brandProfile?.audience_research?.hats) {
  const { extractAudienceFraming } = await import('../lib/audienceResearchEngine.js');
  audienceFraming = extractAudienceFraming({
    audienceResearch: brandProfile.audience_research,
    emotionalDriver: contentAngle?.emotional_driver || null,
    brandDomain: brandProfile.brand_domain,
  });
  if (audienceFraming) {
    console.log(`[preview-script] Auto-framing: ${audienceFraming.hatKey}×${audienceFraming.awarenessKey} (${audienceFraming.hatEvidence?.raw_evidence?.length || 0} evidence items)`);
  }
}
```

Then add `_audienceFraming: audienceFraming` to the `generateProductionPackage()` call at line 112.

### Selection intelligence

`extractAudienceFraming()` already handles all the intelligence:

1. **Hat selection:** Maps content angle's `emotional_driver` → hat via affinity table:
   - fear → black, identity → red, curiosity → green, injustice → black, wonder → yellow
2. **Awareness selection:** Uses the research's `awareness_assessment.primary_stage`
3. **Coverage fallback:** If the auto-selected hat has `coverage: 'insufficient'`, it falls back to the hat with best coverage (sorted by strong > adequate > insufficient)
4. **Evidence bridging:** Maps per-hat typed findings back to the generic `raw_evidence` format the system prompt expects

No new logic needed — the existing function handles all cases.

### Frontend indicator: `ShortsBuilderPage.jsx`

In Step 1, within the brand mode section (after the content angle selector), add a passive indicator pill:

```jsx
{selectedBrandProfile?.audience_research?.hats && (
  <div className="flex items-center gap-2 mt-2 px-3 py-1.5 rounded-full bg-purple-50 border border-purple-200 w-fit">
    <span className="text-xs text-purple-600">
      {HAT_ICONS[autoFraming.hatKey]} {HAT_NAMES[autoFraming.hatKey]} × {AWARENESS_NAMES[autoFraming.awarenessKey]}
    </span>
    <span className="text-[10px] text-purple-400" title="Audience framing from DeBono research will be auto-applied to script generation">
      Auto-framing active
    </span>
  </div>
)}
```

The `autoFraming` values are computed client-side using the same affinity logic (emotional_driver → hat, research awareness → awareness stage). This is display-only — the actual framing is computed server-side in `preview-script.js`.

**When no research exists:** Nothing renders. Zero visual change. Zero regression.

### What changes in generated scripts

When `_audienceFraming` is populated, `buildAudienceFramingSection()` appends to the production engine's system prompt:

1. Awareness stage instruction (e.g. "Do NOT name the problem directly. Make them FEEL it.")
2. Hat lens instruction (e.g. "Write in their voice, using their words.")
3. Compatibility note with signal weight
4. Verbatim quotes from research as raw ammunition under "═══ RAW AMMUNITION — USE VERBATIM ═══"

The script structure is unchanged (same beats, same visual prompts, same Fichtean Curve). The content becomes more specific, grounded in real audience data.

---

## File Change Summary

| File | Change | Lines |
|---|---|---|
| `src/components/brand/AudienceResearchPanel.jsx` | **NEW** — research trigger + results display | ~250 |
| `src/components/brand/HatCard.jsx` | **NEW** — collapsible hat findings card | ~120 |
| `src/components/modals/BrandKitModal.jsx` | **MODIFY** — import + mount AudienceResearchPanel in Strategy tab | ~5 |
| `api/campaigns/preview-script.js` | **MODIFY** — add extractAudienceFraming + pass _audienceFraming | ~12 |
| `src/pages/ShortsBuilderPage.jsx` | **MODIFY** — add passive framing indicator pill in Step 1 | ~20 |

**Total:** 2 new files (~370 lines), 3 modified files (~37 lines changed).

### No new API endpoints

Uses existing:
- `POST /api/brands/research` — run research
- `GET /api/brands/research?brand_profile_id=x` — fetch existing research
- `GET /api/brands/profiles/:id` — already fetches `audience_research` via `select('*')`

### No new dependencies

All UI uses existing Radix/shadcn primitives and Tailwind. No new npm packages.

### No new DB migrations

The `audience_research`, `audience_research_at`, and `audience_research_version` columns already exist on `brand_profiles` (migration: `supabase/migrations/20260417_audience_research.sql`).

---

## Testing

### Feature 1 — DeBono Research Button

1. Open Brand Kit → Strategy tab
2. With brand_domain + target_viewer empty → "Research Audience" button disabled
3. Fill both fields → button enables
4. Click "Research Audience" → loading state with phase indicators
5. After ~90s → results display with 6 hat cards, awareness badge, cross-hat insights
6. Click a hat card → expands to show findings with correct per-hat fields
7. Coverage badges match actual finding counts (strong ≥ min, adequate = meets min, insufficient < min)
8. Click "Refresh Research" → re-runs with force=true, updates results
9. Close and re-open modal → results persist (loaded from brand profile)

### Feature 2 — Shorts Builder Framing

1. Open Shorts Builder → Brand Mode ON → select brand WITH research
2. Indicator pill shows correct hat × awareness for the selected content angle
3. Change content angle (different emotional driver) → pill updates
4. Generate Script → check server logs for `[preview-script] Auto-framing: X×Y`
5. Inspect generated script — should contain more specific language, real quotes
6. Select brand WITHOUT research → no pill shows, scripts generate as before
7. Brand Mode OFF → no pill, no framing, exact same behavior as before
