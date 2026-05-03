# DeBono Research UI + Shorts Builder Intelligent Framing — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a visible DeBono audience research trigger + results display in the Brand Kit Strategy tab, and wire the Shorts Builder to auto-apply audience framing from research data.

**Architecture:** Two new React components (`AudienceResearchPanel`, `HatCard`) mounted in the existing Brand Kit modal. One backend wiring change in `preview-script.js` to pass `_audienceFraming` to the production engine. One passive indicator pill in the Shorts Builder.

**Tech Stack:** React 18, Tailwind CSS, Radix UI (shadcn), existing Supabase client, existing `/api/brands/research` endpoint.

**Spec:** `docs/superpowers/specs/2026-04-16-debono-research-ui-shorts-framing-design.md`

---

## File Structure

| File | Action | Responsibility |
|---|---|---|
| `src/components/brand/HatCard.jsx` | CREATE | Collapsible card for one hat's findings, adapts display per hat schema |
| `src/components/brand/AudienceResearchPanel.jsx` | CREATE | Research trigger button, loading states, results display with 6 HatCards |
| `src/components/modals/BrandKitModal.jsx` | MODIFY | Import + mount AudienceResearchPanel in Strategy tab |
| `api/campaigns/preview-script.js` | MODIFY | Add extractAudienceFraming call, pass _audienceFraming to production engine |
| `src/pages/ShortsBuilderPage.jsx` | MODIFY | Add passive framing indicator pill in Step 1 brand mode |

---

### Task 1: HatCard Component

**Files:**
- Create: `src/components/brand/HatCard.jsx`

- [ ] **Step 1: Create the HatCard component**

Create `src/components/brand/HatCard.jsx`:

```jsx
import React, { useState } from 'react';
import { ChevronDown, ChevronRight, ExternalLink } from 'lucide-react';

const HAT_META = {
  white: { icon: '⚪', name: 'White Hat — Situation Facts', color: 'gray' },
  red:   { icon: '🔴', name: 'Red Hat — Feeling', color: 'red' },
  black: { icon: '⚫', name: 'Black Hat — What Has Gone Wrong', color: 'gray' },
  yellow:{ icon: '🟡', name: 'Yellow Hat — Aspiration', color: 'yellow' },
  green: { icon: '🟢', name: 'Green Hat — Non-Obvious Angle', color: 'green' },
  blue:  { icon: '🔵', name: 'Blue Hat — Decision-Making', color: 'blue' },
};

const COVERAGE_STYLES = {
  strong:       'bg-green-100 text-green-700',
  adequate:     'bg-yellow-100 text-yellow-700',
  insufficient: 'bg-red-100 text-red-700',
};

function FindingRow({ finding, hatKey }) {
  const [showRaw, setShowRaw] = useState(false);

  return (
    <div className="py-2.5 border-b border-gray-100 last:border-0">
      {/* Per-hat primary display */}
      {hatKey === 'red' && finding.verbatim_quote && (
        <p className="text-xs italic text-gray-700 mb-1">"{finding.verbatim_quote}"</p>
      )}
      {hatKey === 'green' && finding.observation && (
        <div className="text-xs space-y-0.5 mb-1">
          <p className="text-gray-600"><span className="font-medium text-gray-700">Observation:</span> {finding.observation}</p>
          <p className="text-gray-600"><span className="font-medium text-gray-700">→ Insight:</span> {finding.insight}</p>
          <p className="text-gray-600"><span className="font-medium text-gray-700">→ Implication:</span> {finding.implication}</p>
        </div>
      )}
      {hatKey !== 'red' && hatKey !== 'green' && (
        <p className="text-xs text-gray-700 mb-1">{finding.claim || finding.evidence || finding.data_point}</p>
      )}

      {/* Magnitude for Black hat */}
      {hatKey === 'black' && finding.magnitude && (
        <p className="text-[11px] font-semibold text-red-600 mb-1">{finding.magnitude}</p>
      )}

      {/* Data point for White hat */}
      {hatKey === 'white' && finding.data_point && finding.data_point !== finding.claim && (
        <p className="text-[11px] font-semibold text-gray-800 mb-1">{finding.data_point}</p>
      )}

      {/* Tags */}
      <div className="flex flex-wrap gap-1 mb-1">
        {(finding.emotion_tags || []).map(tag => (
          <span key={tag} className="text-[10px] px-1.5 py-0.5 rounded bg-red-50 text-red-600">{tag}</span>
        ))}
        {(finding.objection_tags || []).map(tag => (
          <span key={tag} className="text-[10px] px-1.5 py-0.5 rounded bg-gray-100 text-gray-600">{tag.replace(/_/g, ' ')}</span>
        ))}
        {finding.decision_stage && (
          <span className="text-[10px] px-1.5 py-0.5 rounded bg-blue-50 text-blue-600">{finding.decision_stage.replace(/_/g, ' ')}</span>
        )}
        {finding.confidence && (
          <span className={`text-[10px] px-1.5 py-0.5 rounded ${
            finding.confidence === 'high' ? 'bg-green-50 text-green-600' :
            finding.confidence === 'medium' ? 'bg-yellow-50 text-yellow-600' :
            'bg-gray-50 text-gray-500'
          }`}>{finding.confidence}</span>
        )}
      </div>

      {/* Source */}
      <div className="flex items-center gap-1 text-[10px] text-gray-400">
        <span>{finding.source || 'Unknown source'}</span>
        {finding.date && <span>· {finding.date}</span>}
        {finding.source_url && (
          <a href={finding.source_url} target="_blank" rel="noopener noreferrer" className="inline-flex items-center gap-0.5 text-blue-400 hover:text-blue-600">
            <ExternalLink className="w-2.5 h-2.5" />
          </a>
        )}
      </div>

      {/* Raw ammunition toggle */}
      {finding.raw_ammunition && (
        <div className="mt-1">
          <button onClick={() => setShowRaw(!showRaw)} className="text-[10px] text-purple-500 hover:text-purple-700">
            {showRaw ? 'Hide raw' : 'Show raw'}
          </button>
          {showRaw && (
            <p className="text-[10px] text-gray-500 mt-1 pl-2 border-l-2 border-purple-200">{finding.raw_ammunition}</p>
          )}
        </div>
      )}
    </div>
  );
}

export default function HatCard({ hatKey, hatData, defaultOpen = false }) {
  const [open, setOpen] = useState(defaultOpen);
  const meta = HAT_META[hatKey] || { icon: '⬜', name: hatKey, color: 'gray' };
  const findings = hatData?.findings || [];
  const coverage = hatData?.coverage || 'insufficient';

  return (
    <div className="border border-gray-200 rounded-lg overflow-hidden">
      {/* Header — always visible */}
      <button
        onClick={() => setOpen(!open)}
        className="w-full flex items-center justify-between px-3 py-2.5 bg-white hover:bg-gray-50 transition-colors"
      >
        <div className="flex items-center gap-2">
          <span className="text-base">{meta.icon}</span>
          <span className="text-xs font-medium text-gray-700">{meta.name}</span>
        </div>
        <div className="flex items-center gap-2">
          <span className={`text-[10px] font-medium px-2 py-0.5 rounded-full ${COVERAGE_STYLES[coverage]}`}>
            {coverage}
          </span>
          <span className="text-[10px] text-gray-400">{findings.length} findings</span>
          {open ? <ChevronDown className="w-3.5 h-3.5 text-gray-400" /> : <ChevronRight className="w-3.5 h-3.5 text-gray-400" />}
        </div>
      </button>

      {/* Expanded: findings list */}
      {open && (
        <div className="px-3 pb-3 bg-gray-50 border-t border-gray-100">
          {/* Summary */}
          {hatData?.summary && (
            <p className="text-[11px] text-gray-500 py-2 italic">{hatData.summary}</p>
          )}

          {/* Content angles from this hat */}
          {hatData?.content_angles?.length > 0 && (
            <div className="flex flex-wrap gap-1 pb-2">
              {hatData.content_angles.map((angle, i) => (
                <span key={i} className="text-[10px] px-2 py-0.5 rounded-full bg-purple-50 text-purple-600 border border-purple-100">{angle}</span>
              ))}
            </div>
          )}

          {/* Findings */}
          {findings.length === 0 ? (
            <p className="text-xs text-gray-400 py-3 text-center">No findings for this hat</p>
          ) : (
            findings.map((f, i) => <FindingRow key={i} finding={f} hatKey={hatKey} />)
          )}
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add src/components/brand/HatCard.jsx
git commit -m "feat(brand): add HatCard component for DeBono research display"
```

---

### Task 2: AudienceResearchPanel Component

**Files:**
- Create: `src/components/brand/AudienceResearchPanel.jsx`

- [ ] **Step 1: Create the AudienceResearchPanel component**

Create `src/components/brand/AudienceResearchPanel.jsx`:

```jsx
import React, { useState, useEffect, useRef } from 'react';
import { Search, RefreshCw, Loader2, ChevronDown, ChevronRight } from 'lucide-react';
import { Button } from '@/components/ui/button';
import { apiFetch } from '@/lib/api';
import HatCard from './HatCard';

const AWARENESS_COLORS = {
  unaware: 'bg-gray-100 text-gray-700',
  problem_aware: 'bg-orange-100 text-orange-700',
  solution_aware: 'bg-blue-100 text-blue-700',
  product_aware: 'bg-green-100 text-green-700',
  most_aware: 'bg-teal-100 text-teal-700',
};

const AWARENESS_LABELS = {
  unaware: 'Unaware',
  problem_aware: 'Problem-Aware',
  solution_aware: 'Solution-Aware',
  product_aware: 'Product-Aware',
  most_aware: 'Most-Aware',
};

const CROSS_HAT_TYPE_STYLES = {
  contradiction: 'bg-red-50 text-red-600 border-red-100',
  amplifier: 'bg-green-50 text-green-600 border-green-100',
  content_opportunity: 'bg-purple-50 text-purple-600 border-purple-100',
};

const HAT_ORDER = ['white', 'red', 'black', 'yellow', 'green', 'blue'];

function timeAgo(dateStr) {
  if (!dateStr) return '';
  const diff = Date.now() - new Date(dateStr).getTime();
  const hours = Math.floor(diff / (1000 * 60 * 60));
  if (hours < 1) return 'just now';
  if (hours < 24) return `${hours}h ago`;
  const days = Math.floor(hours / 24);
  return `${days}d ago`;
}

export default function AudienceResearchPanel({ brandProfileId, isReady, initialResearch, researchedAt }) {
  const [research, setResearch] = useState(initialResearch || null);
  const [lastResearchedAt, setLastResearchedAt] = useState(researchedAt || null);
  const [loading, setLoading] = useState(false);
  const [depth, setDepth] = useState('medium');
  const [phase, setPhase] = useState('');
  const [showCrossHat, setShowCrossHat] = useState(false);
  const [showPairings, setShowPairings] = useState(false);
  const phaseTimer = useRef(null);

  // Update if parent loads new data
  useEffect(() => {
    if (initialResearch) setResearch(initialResearch);
    if (researchedAt) setLastResearchedAt(researchedAt);
  }, [initialResearch, researchedAt]);

  const runResearch = async (force = false) => {
    if (!brandProfileId || !isReady) return;
    setLoading(true);
    setPhase('Searching across 60+ sources...');

    // Phase indicator cycling
    const timers = [
      setTimeout(() => setPhase('Fetching full article content...'), 30000),
      setTimeout(() => setPhase('Analyzing with Claude Opus...'), 60000),
      setTimeout(() => setPhase('Still working... this can take a few minutes for deep research'), 120000),
    ];

    try {
      const res = await apiFetch('/api/brands/research', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ brand_profile_id: brandProfileId, depth, force }),
      });
      const data = await res.json();
      if (data.error) throw new Error(data.error);
      setResearch(data.audience_research);
      setLastResearchedAt(data.researched_at);
    } catch (err) {
      // toast.error is silenced globally, use toast.warning
      const { toast } = await import('sonner');
      toast.warning(`Research failed: ${err.message}`);
    } finally {
      setLoading(false);
      setPhase('');
      timers.forEach(t => clearTimeout(t));
    }
  };

  const awareness = research?.awareness_assessment;
  const hats = research?.hats;
  const crossHat = research?.cross_hat_insights || [];
  const pairings = research?.recommended_pairings || [];
  const meta = research?._meta;

  return (
    <div className="space-y-4 pt-4 border-t border-purple-200">
      {/* Section header */}
      <div className="flex items-center justify-between">
        <div>
          <h3 className="text-sm font-semibold text-purple-700">Audience Research (DeBono × Schwartz)</h3>
          <p className="text-xs text-gray-500 mt-0.5">
            Deep audience analysis across 6 thinking hats. Auto-enriches all content with real quotes and data.
          </p>
        </div>
      </div>

      {/* Requirements check */}
      {!isReady && (
        <div className="p-3 rounded-lg bg-gray-50 border border-gray-200">
          <p className="text-xs text-gray-500">Fill in <strong>Brand Domain</strong> and <strong>Target Viewer</strong> above to enable audience research.</p>
        </div>
      )}

      {/* No research yet — show button */}
      {isReady && !research && !loading && (
        <div className="flex items-center gap-3">
          <select
            value={depth}
            onChange={e => setDepth(e.target.value)}
            className="text-xs border border-gray-300 rounded px-2 py-1.5 bg-white"
          >
            <option value="surface">Surface (fast, ~30s)</option>
            <option value="medium">Medium (default, ~90s)</option>
            <option value="deep">Deep (thorough, ~3min)</option>
          </select>
          <Button
            onClick={() => runResearch(false)}
            className="bg-[#7C3AED] hover:bg-[#6D28D9] text-white"
            size="sm"
          >
            <Search className="w-3.5 h-3.5 mr-1.5" />
            Research Audience
          </Button>
        </div>
      )}

      {/* Loading state */}
      {loading && (
        <div className="flex items-center gap-3 p-3 rounded-lg bg-purple-50 border border-purple-200">
          <Loader2 className="w-4 h-4 animate-spin text-purple-600" />
          <div>
            <p className="text-xs font-medium text-purple-700">Researching...</p>
            <p className="text-[11px] text-purple-500 mt-0.5">{phase}</p>
          </div>
        </div>
      )}

      {/* Research results */}
      {research && hats && !loading && (
        <div className="space-y-3">
          {/* Awareness stage badge */}
          {awareness && (
            <div className="flex items-center gap-2">
              <span className={`text-xs font-medium px-3 py-1 rounded-full ${AWARENESS_COLORS[awareness.primary_stage] || 'bg-gray-100 text-gray-700'}`}>
                {AWARENESS_LABELS[awareness.primary_stage] || awareness.primary_stage}
              </span>
              <span className="text-[11px] text-gray-400">
                {Math.round((awareness.confidence || 0) * 100)}% confidence
              </span>
            </div>
          )}

          {/* Hat cards grid — 2 columns */}
          <div className="grid grid-cols-2 gap-2">
            {HAT_ORDER.map(hatKey => (
              <HatCard key={hatKey} hatKey={hatKey} hatData={hats[hatKey]} />
            ))}
          </div>

          {/* Cross-hat insights */}
          {crossHat.length > 0 && (
            <div>
              <button
                onClick={() => setShowCrossHat(!showCrossHat)}
                className="flex items-center gap-1.5 text-xs font-medium text-gray-600 hover:text-gray-800"
              >
                {showCrossHat ? <ChevronDown className="w-3.5 h-3.5" /> : <ChevronRight className="w-3.5 h-3.5" />}
                Cross-Hat Insights ({crossHat.length})
              </button>
              {showCrossHat && (
                <div className="mt-2 space-y-2">
                  {crossHat.map((ch, i) => (
                    <div key={i} className="p-2.5 rounded-lg border border-gray-100 bg-white">
                      <div className="flex items-center gap-1.5 mb-1">
                        <span className={`text-[10px] px-1.5 py-0.5 rounded border ${CROSS_HAT_TYPE_STYLES[ch.type] || 'bg-gray-50 text-gray-600 border-gray-100'}`}>
                          {ch.type?.replace(/_/g, ' ')}
                        </span>
                        <span className="text-[10px] text-gray-400">
                          {(ch.hats_involved || []).join(' × ')}
                        </span>
                      </div>
                      <p className="text-xs text-gray-700">{ch.insight}</p>
                      {ch.content_angle && (
                        <p className="text-[11px] text-purple-600 mt-1">→ {ch.content_angle}</p>
                      )}
                    </div>
                  ))}
                </div>
              )}
            </div>
          )}

          {/* Recommended pairings */}
          {pairings.length > 0 && (
            <div>
              <button
                onClick={() => setShowPairings(!showPairings)}
                className="flex items-center gap-1.5 text-xs font-medium text-gray-600 hover:text-gray-800"
              >
                {showPairings ? <ChevronDown className="w-3.5 h-3.5" /> : <ChevronRight className="w-3.5 h-3.5" />}
                Recommended Pairings ({pairings.length})
              </button>
              {showPairings && (
                <div className="mt-2 space-y-1.5">
                  {pairings.map((p, i) => (
                    <div key={i} className="flex items-start gap-2 text-xs p-2 rounded bg-gray-50">
                      <span className="font-medium text-gray-700 whitespace-nowrap">{p.hat} × {p.awareness?.replace(/_/g, ' ')}</span>
                      <span className="text-gray-500">{p.rationale}</span>
                    </div>
                  ))}
                </div>
              )}
            </div>
          )}

          {/* Metadata footer + refresh */}
          <div className="flex items-center justify-between pt-2 border-t border-gray-100">
            <div className="text-[10px] text-gray-400">
              Researched {timeAgo(lastResearchedAt)}
              {research.depth && ` · ${research.depth} depth`}
              {meta?.sources_analyzed && ` · ${meta.sources_analyzed} sources`}
              {meta?.sources_searched && ` · ${meta.sources_searched} searched`}
            </div>
            <div className="flex items-center gap-2">
              <select
                value={depth}
                onChange={e => setDepth(e.target.value)}
                className="text-[10px] border border-gray-200 rounded px-1.5 py-1 bg-white"
              >
                <option value="surface">Surface</option>
                <option value="medium">Medium</option>
                <option value="deep">Deep</option>
              </select>
              <Button
                onClick={() => runResearch(true)}
                size="sm" variant="outline"
                className="text-[10px] h-6 px-2"
              >
                <RefreshCw className="w-3 h-3 mr-1" />
                Refresh
              </Button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
git add src/components/brand/AudienceResearchPanel.jsx
git commit -m "feat(brand): add AudienceResearchPanel component for DeBono research UI"
```

---

### Task 3: Mount AudienceResearchPanel in Brand Kit Strategy Tab

**Files:**
- Modify: `src/components/modals/BrandKitModal.jsx:12-13` (add import)
- Modify: `src/components/modals/BrandKitModal.jsx:1208` (mount component after Content Angles)

- [ ] **Step 1: Add the import**

At the top of `BrandKitModal.jsx`, after the existing imports (around line 16), add:

```javascript
import AudienceResearchPanel from '@/components/brand/AudienceResearchPanel';
```

- [ ] **Step 2: Mount the component in the Strategy tab**

After the Content Angles section close `</div>` at line 1208, before the `</TabsContent>` at line 1209, add:

```jsx
                {/* Audience Research (DeBono × Schwartz) */}
                <AudienceResearchPanel
                  brandProfileId={form._brand_profile_id}
                  isReady={!!form.brand_domain && !!form.target_viewer}
                  initialResearch={null}
                  researchedAt={null}
                />
```

- [ ] **Step 3: Pass research data from the brand profile load**

In the brand profile load handler (around line 282-301), where `setForm` is called with profile data, also store the research data. Modify the `setForm` call at line 287-298 to include two additional fields:

Add to the object inside `setForm(f => ({ ...f, ... }))` at line 297, after `_brand_profile_id: pd.profile.id,`:

```javascript
              _audience_research: pd.profile.audience_research || null,
              _audience_research_at: pd.profile.audience_research_at || null,
```

Then update the `AudienceResearchPanel` mount to pass these:

```jsx
                <AudienceResearchPanel
                  brandProfileId={form._brand_profile_id}
                  isReady={!!form.brand_domain && !!form.target_viewer}
                  initialResearch={form._audience_research}
                  researchedAt={form._audience_research_at}
                />
```

- [ ] **Step 4: Add the two fields to the emptyBrand() defaults**

In the `emptyBrand()` function (around line 126), add after `_brand_profile_id: null,`:

```javascript
    _audience_research: null,
    _audience_research_at: null,
```

- [ ] **Step 5: Start the dev server and verify**

Run: `npm run start`

Open `http://localhost:4390`, go to Brand Kit → Strategy tab. Verify:
1. With brand_domain + target_viewer empty → "Fill in Brand Domain and Target Viewer" message shows
2. Fill both fields, save the brand → "Research Audience" button appears
3. Click "Research Audience" → loading spinner with phase text
4. After ~90s → results display with 6 hat cards, awareness badge

- [ ] **Step 6: Commit**

```bash
git add src/components/modals/BrandKitModal.jsx
git commit -m "feat(brand): mount AudienceResearchPanel in Strategy tab"
```

---

### Task 4: Wire Shorts Builder Backend — extractAudienceFraming in preview-script.js

**Files:**
- Modify: `api/campaigns/preview-script.js:110-123`

- [ ] **Step 1: Add the audience framing extraction**

In `api/campaigns/preview-script.js`, after line 110 (after the `brandProfile` and `contentAngle` resolution block closes with `}`), and before line 112 (the `generateProductionPackage` call), insert:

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

- [ ] **Step 2: Pass _audienceFraming to generateProductionPackage**

Modify the `generateProductionPackage` call at line 112 to include the framing. Add after `targetDurationSeconds: target_duration_seconds || 65,`:

```javascript
      _audienceFraming: audienceFraming,
```

The full call becomes:

```javascript
    const pkg = await generateProductionPackage({
      niche: effectiveNiche,
      topic,
      keys: { openaiKey },
      brandUsername: brand_username,
      storyContext: story_context || undefined,
      creativeMode: creative_mode || false,
      brandProfile,
      contentAngle,
      visualMode: visual_mode || 'video',
      targetDurationSeconds: target_duration_seconds || 65,
      _audienceFraming: audienceFraming,
    });
```

- [ ] **Step 3: Commit**

```bash
git add api/campaigns/preview-script.js
git commit -m "feat(shorts): wire extractAudienceFraming into script generation pipeline"
```

---

### Task 5: Add Framing Indicator Pill in Shorts Builder

**Files:**
- Modify: `src/pages/ShortsBuilderPage.jsx:1911-1924` (after content angle selector)

- [ ] **Step 1: Add the hat affinity constants and compute auto-framing display**

Near the top of the `ShortsBuilderPage` component (inside the function, after the state declarations around line 1100), add a computed value:

```javascript
  // Compute auto-framing display for indicator pill
  const autoFramingDisplay = React.useMemo(() => {
    if (!selectedBrandProfile?.audience_research?.hats) return null;
    const driver = selectedContentAngle?.emotional_driver || null;
    const DRIVER_HAT = { fear: 'black', identity: 'red', curiosity: 'green', injustice: 'black', wonder: 'yellow' };
    const HAT_ICONS = { white: '⚪', red: '🔴', black: '⚫', yellow: '🟡', green: '🟢', blue: '🔵' };
    const HAT_NAMES = { white: 'White Hat', red: 'Red Hat', black: 'Black Hat', yellow: 'Yellow Hat', green: 'Green Hat', blue: 'Blue Hat' };
    const AWARENESS_NAMES = { unaware: 'Unaware', problem_aware: 'Problem-Aware', solution_aware: 'Solution-Aware', product_aware: 'Product-Aware', most_aware: 'Most-Aware' };

    const hatKey = driver ? (DRIVER_HAT[driver] || 'red') : 'red';
    const awarenessKey = selectedBrandProfile.audience_research.awareness_assessment?.primary_stage || 'problem_aware';

    // Check coverage fallback (mirror server-side logic for display only)
    const hatData = selectedBrandProfile.audience_research.hats[hatKey];
    let displayHat = hatKey;
    if (hatData?.coverage === 'insufficient') {
      const better = Object.entries(selectedBrandProfile.audience_research.hats)
        .filter(([, d]) => d.coverage !== 'insufficient')
        .sort((a, b) => ({ strong: 3, adequate: 2, insufficient: 1 }[b[1].coverage] || 0) - ({ strong: 3, adequate: 2, insufficient: 1 }[a[1].coverage] || 0));
      if (better.length) displayHat = better[0][0];
    }

    return {
      icon: HAT_ICONS[displayHat],
      hatName: HAT_NAMES[displayHat],
      awarenessName: AWARENESS_NAMES[awarenessKey],
    };
  }, [selectedBrandProfile, selectedContentAngle]);
```

- [ ] **Step 2: Add the indicator pill in the UI**

In the Brand Mode section, after the Content Angle Selector block (around line 1924, after the closing `</div>` of the angle selector wrapper), add:

```jsx
                {/* Auto-framing indicator */}
                {autoFramingDisplay && (
                  <div
                    style={{
                      display: 'flex', alignItems: 'center', gap: '8px',
                      marginTop: '12px', padding: '6px 14px',
                      borderRadius: '20px', width: 'fit-content',
                      backgroundColor: '#F5F3FF', border: '1px solid #DDD6FE',
                    }}
                    title="Audience framing from DeBono research will be auto-applied to script generation"
                  >
                    <span style={{ fontSize: '12px' }}>
                      {autoFramingDisplay.icon} {autoFramingDisplay.hatName} × {autoFramingDisplay.awarenessName}
                    </span>
                    <span style={{ fontSize: '10px', color: '#8B5CF6' }}>
                      Auto-framing active
                    </span>
                  </div>
                )}
```

- [ ] **Step 3: Verify in the browser**

1. Open Shorts Builder → Brand Mode ON → select a brand WITH research → pill appears showing hat × awareness
2. Change content angle → pill updates based on new emotional driver
3. Select brand WITHOUT research → no pill
4. Brand Mode OFF → no pill

- [ ] **Step 4: Commit**

```bash
git add src/pages/ShortsBuilderPage.jsx
git commit -m "feat(shorts): add passive audience framing indicator pill in Step 1"
```

---

### Task 6: End-to-End Verification

- [ ] **Step 1: Test Feature 1 — DeBono Research in Brand Kit**

1. Open Brand Kit → Strategy tab for a brand with domain + target viewer filled
2. Click "Research Audience" with Medium depth
3. Wait ~90s for results
4. Verify: awareness badge shows, 6 hat cards render, coverage badges are correct
5. Expand a Red Hat card → verify verbatim quotes with emotion tags
6. Expand a Black Hat card → verify magnitude + objection tags
7. Expand a Green Hat card → verify observation → insight → implication chain
8. Click "Cross-Hat Insights" → verify contradiction/amplifier/opportunity badges
9. Click "Refresh Research" → re-runs and updates
10. Close modal, re-open → results persist

- [ ] **Step 2: Test Feature 2 — Shorts Builder Framing**

1. Open Shorts Builder → Brand Mode ON → select the researched brand
2. Verify framing indicator pill appears with correct hat × awareness
3. Generate a script
4. Check server terminal for: `[preview-script] Auto-framing: red×problem_aware (N evidence items)`
5. Verify generated script content uses more specific, audience-grounded language

- [ ] **Step 3: Test regression — non-brand-mode unaffected**

1. Brand Mode OFF → generate a script
2. Verify no `[preview-script] Auto-framing` log line
3. Script generates normally

- [ ] **Step 4: Final commit and push**

```bash
git push origin asta/serene-noyce
```
