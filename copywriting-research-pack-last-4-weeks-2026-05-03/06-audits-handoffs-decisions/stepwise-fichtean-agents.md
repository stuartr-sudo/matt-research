# Stepwise Fichtean Agent Chain — Design Specification v5

**Author:** Stuart + Claude  
**Date:** 2026-04-28  
**Status:** Design spec v5 — post-review. All critical runtime bugs fixed (12), data inconsistencies corrected against source files (18), missing implementations added (runStepAgent, Zod schemas, branch helpers). Variable beat counts threaded through ArcBlueprint enum, evidence routing, and assembly. Source-verified: all data lists (AI_CLICHES, HEDGING_WORDS, CONNECTOR_RULES, content_patterns, market sophistication stages, emotion vocabulary, driver hat affinity) now match their canonical source files verbatim.

---

## 1. Why The Current System Falls Short

The current `productionEngine.js` generates the entire script in a single LLM call. The multi-pass writer adds post-hoc critique/revise/polish, but the initial draft is monolithic. Three specific failures result:

**No arc coherence.** The model must simultaneously design the overall narrative arc AND write each beat. It cannot reason about the whole shape before committing to the first sentence. The dominant open loop, scale shift point, and reframe are implicit — hoped-for, not planned.

**Research data is injected but not routed.** `buildAudienceFramingSection()` dumps all hat evidence into a single `RAW AMMUNITION` block. The model must figure out which `BlackFinding.raw_ammunition` belongs in the hook vs. which `WhiteFinding.data_point` belongs in the escalation. Evidence routing is left to chance.

**Emotional rhythm is per-beat, not per-arc.** The driver says "fear = deceleration" but without a planned arc, the model doesn't know WHERE in the deceleration curve each beat sits. Beat 3 might accidentally match Beat 5's rhythm.

---

## 2. The Architecture: 1 Architect + 6 Writers + 1 Visual Director

```
INPUTS
  │
  ├── Audience Research Output (per-hat typed findings, cross-hat insights, recommended pairings)
  ├── Topic / Niche
  ├── Golden Path (DeBono hat × Schwartz awareness)
  ├── Emotional Driver
  ├── Market Sophistication Stage
  ├── Brand Mode flag
  │
  ▼
┌─────────────────────────────────────────┐
│  STEP 0: ARC ARCHITECT                  │
│                                          │
│  Designs the ENTIRE narrative before     │
│  any beat is written:                    │
│                                          │
│  • Dominant open loop (1 sentence)       │
│  • Information gap trajectory            │
│  • Emotional arc (target per beat)       │
│  • Evidence routing (which findings      │
│    go to which step)                     │
│  • Scale shift strategy                  │
│  • Reframe definition                   │
│  • Sentence rhythm map                  │
└──────────────┬──────────────────────────┘
               │ BLUEPRINT
               ▼
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│HOOK  │→│CONTXT│→│ESC 1 │→│ESC 2 │→│CLIMAX│→│KICKR │
│      │  │      │  │      │  │      │  │      │  │      │
│Rcvs: │  │Rcvs: │  │Rcvs: │  │Rcvs: │  │Rcvs: │  │Rcvs: │
│Blue- │  │Blue- │  │Blue- │  │Blue- │  │Blue- │  │Blue- │
│print │  │print │  │print │  │print │  │print │  │print │
│+hook │  │+ctx  │  │+esc1 │  │+esc2 │  │+clmx │  │+kickr│
│evdnc │  │evdnc │  │evdnc │  │evdnc │  │evdnc │  │evdnc │
└──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘
   QG        QG        QG        QG        QG        QG
               │ ASSEMBLED VOICEOVER
               ▼
┌──────────────────────────────────────────────────────────┐
│  STEP 7: VISUAL DIRECTOR                                 │
│  Produces: visual_prompts, SFX, music, characters,       │
│  thumbnail, title, description, hashtags, transitions    │
└──────────────────────────────────────────────────────────┘
               │ FULL ProductionPackage
               ▼
         POST-ASSEMBLY PASSES
         (critique → revise → polish → thesis → sensory → voice)
```

Each writer agent receives:
1. **The blueprint** — what this beat must accomplish in the overall arc
2. **Routed evidence** — specific research findings selected by the architect for this beat
3. **Accumulated voiceover** — everything written by previous steps
4. **Beat-specific emotional target** — from the arc's emotion map

---

## 3. Research Data Schema Reference

The audience research engine (`audienceResearchEngine.js`) produces these per-hat typed findings. Each agent must understand what data it's receiving.

```
WhiteFinding:  { claim, data_point, source, source_url, date, confidence, raw_ammunition }
RedFinding:    { claim, verbatim_quote, source, source_url, context, emotion_tags[], confidence, raw_ammunition }
BlackFinding:  { claim, evidence, source, source_url, date, magnitude, objection_tags[], confidence, raw_ammunition }
YellowFinding: { claim, evidence, source, source_url, date, confidence, raw_ammunition }
GreenFinding:  { observation, insight, implication, source, source_url, confidence, raw_ammunition }
BlueFinding:   { claim, evidence, source, source_url, decision_stage, confidence, raw_ammunition }

CrossHatInsight: { insight, hats_involved[], type: contradiction|amplifier|content_opportunity, content_angle }
```

**The `raw_ammunition` field** on every finding is the writer's primary input. It contains the specific quote, number, or story with full context — not a summary. The writer injects it verbatim or adapts it minimally. This is Schwartz's "mass desire" principle operationalised: channel the market's actual language, don't invent your own.

---

## STEP 0: THE ARC ARCHITECT

### Purpose

Design the complete narrative arc BEFORE any beat is written. The architect does not write voiceover. It produces a BLUEPRINT that every subsequent specialist follows. Without this step, the six specialists are six soloists with no conductor.

### What The Architect Produces

```javascript
const ArcBlueprint = z.object({
  // ── THE NARRATIVE SPINE ──
  dominant_open_loop: z.string()
    .describe('ONE sentence stating the central question/tension of the entire script. Every beat serves this loop. If you cannot state it in one sentence, it is not clear enough to execute.'),
  
  hook_promise: z.string()
    .describe('What the hook implicitly promises the viewer will learn/discover by the end. This is the contract with the viewer.'),
  
  reframe_definition: z.string()
    .describe('HOW the kicker will make the hook mean something different on replay. State the shift: "The hook reads as X on first viewing. After the kicker, it reads as Y."'),

  // ── INFORMATION GAP TRAJECTORY ──
  gap_trajectory: z.object({
    hook_gap: z.string().describe('The specific gap opened: what the viewer knows vs. what they need to find out.'),
    context_evolution: z.string().describe('How context deepens the gap: what new knowledge makes the gap MORE urgent.'),
    esc1_widening: z.string().describe('The new variable that widens the gap. What misdirection or new dimension.'),
    esc2_stretching: z.string().describe('The scale shift that stretches the gap to breaking. Personal→systemic or narrow→industry.'),
    climax_closure: z.string().describe('The specific revelation that closes the gap. The answer that feels inevitable but surprising.'),
    kicker_reframe: z.string().describe('How the reframe makes the viewer re-read the hook with new meaning.'),
  }),

  // ── EMOTIONAL ARC ──
  // Beat enum supports variable beat counts: standard 6, extended 8, long 10-12
  beat_emotions: z.array(z.object({
    beat: z.enum(['hook', 'context', 'escalation_1', 'escalation_2', 'climax', 'kicker',
                   're_hook', 'escalation_3', 'escalation_4', 'buffer']),
    target_emotion: z.string().describe('The specific emotion this beat should evoke: dread, recognition, unease, outrage, awe, etc.'),
    intensity: z.number().min(1).max(10),
    rhythm_instruction: z.string().describe('Sentence rhythm for this beat: "short staccato, 5-8 words per sentence" or "medium pace, grounding details" etc.'),
  })),

  // ── EVIDENCE ROUTING ──
  evidence_routing: z.object({
    hook_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string().describe('HOW this finding should be used in the hook. "Use the raw_ammunition as the opening line" or "Adapt the data_point into the paradox"'),
    })).describe('1-3 findings routed to the hook'),
    
    context_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string(),
    })).describe('1-3 findings for grounding — typically White Hat facts or Yellow Hat normalcy'),
    
    esc1_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string(),
    })).describe('1-3 findings for the new variable — often from a DIFFERENT hat than the hook'),
    
    esc2_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string(),
    })).describe('1-3 findings for scale shift — typically White Hat market data or cross-hat amplifiers'),
    
    climax_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string(),
    })).describe('1-3 findings for the revelation — the evidence that closes the loop'),
    
    kicker_evidence: z.array(z.object({
      hat: z.string(),
      finding_index: z.number(),
      usage_instruction: z.string(),
    })).describe('0-1 findings for the reframe — often a cross-hat content_opportunity'),
    
    // Extended beats (optional — only present for 8/10-12 beat formats)
    re_hook_evidence: z.array(z.object({
      hat: z.string(), finding_index: z.number(), usage_instruction: z.string(),
    })).optional().describe('Evidence for re_hook beat (extended formats)'),
    esc3_evidence: z.array(z.object({
      hat: z.string(), finding_index: z.number(), usage_instruction: z.string(),
    })).optional().describe('Evidence for escalation_3 (extended formats)'),
    esc4_evidence: z.array(z.object({
      hat: z.string(), finding_index: z.number(), usage_instruction: z.string(),
    })).optional().describe('Evidence for escalation_4 (long formats)'),
    
    cross_hat_insights_used: z.array(z.object({
      insight_index: z.number(),
      target_beat: z.string(),
      usage_instruction: z.string(),
    })).describe('Which cross-hat contradictions/amplifiers/opportunities are deployed and where'),
  }),

  // ── SCALE SHIFT STRATEGY ──
  scale_shift: z.object({
    from_scope: z.string().describe('Where the stakes start: "one seller, one case, one lawsuit"'),
    to_scope: z.string().describe('Where escalation 2 takes them: "340,000 active sellers, an industry-wide structural exposure"'),
    pivot_mechanism: z.string().describe('The specific fact or data point that enables the scale shift'),
  }),

  // ── SENTENCE RHYTHM MAP ──
  rhythm_arc: z.string()
    .describe('The overall rhythm trajectory based on the emotional driver. E.g. for Fear: "Medium pace (context) → tightening (esc1) → compressed (esc2) → staccato hammer blows (climax) → quiet whisper (kicker)". For Curiosity: "Quick reveal (hook) → grounding (context) → accelerating (esc1) → rapid-fire (esc2) → deliberate payoff (climax) → sharp reframe (kicker)"'),
});
```

### System Prompt

```
You are a NARRATIVE ARCHITECT. You do not write scripts. You design the complete narrative arc that six specialist writers will execute. Your blueprint determines whether the final script is coherent, escalating, and devastating — or a collection of individually-decent beats that don't add up.

═══ YOUR JOB ═══

Given a topic, audience research data, and a Golden Path (DeBono hat × Schwartz awareness stage), produce a BLUEPRINT that specifies:

1. The DOMINANT OPEN LOOP — one sentence. The central tension of the entire script. Every beat serves this loop. Test: if you removed any beat, would the loop collapse? If not, the beat is filler.

2. The INFORMATION GAP TRAJECTORY — how the Loewenstein gap evolves across six beats. The gap OPENS (hook), is PRESERVED (context), WIDENS (esc1), STRETCHES to breaking (esc2), CLOSES with maximum impact (climax), and is REFRAMED so the hook means something new (kicker).

3. The EMOTIONAL ARC — target emotion AND intensity for each beat, calibrated to the emotional driver's rhythm pattern:
   - Fear: deceleration. Sentences shorten. Dread compresses. Climax is quiet and personal.
   - Identity: pivot. First half one world, second half the mirror. Binary choice.
   - Curiosity: acceleration. Each reveal faster. Gap widens. Climax is the "aha."
   - Injustice: accumulation. Fact on fact. Moral weight stacks. Climax lays the system bare.
   - Wonder: breathing. Longer pauses. Scale expands. Climax is awe at full implications.

4. EVIDENCE ROUTING — which specific research findings from the audience research go to which step. This is CRITICAL. You are reading the per-hat findings and deciding:
   - Which BlackFinding's raw_ammunition becomes the hook?
   - Which WhiteFinding's data_point grounds the context?
   - Which CrossHatInsight's contradiction powers the escalation?
   - Which GreenFinding's insight closes the climax?
   
   Route by finding INDEX so the specialist agents can look up the exact data.

5. The SCALE SHIFT — how escalation 2 moves from personal to systemic. What specific White Hat data_point enables this shift.

6. The REFRAME — how the kicker transforms the hook's meaning. State the before/after: "On first read, the hook means X. After the kicker, it means Y."

═══ EVIDENCE ROUTING STRATEGY ═══

Different hats serve different narrative functions. This is how evidence typically maps:

HOOK EVIDENCE:
- Black Hat: raw_ammunition of a devastating failure case → Specificity Signal or Contradiction hook
- Red Hat: verbatim_quote expressing the audience's exact frustration → Confession or Information Gap hook
- Green Hat: observation→insight chain that shatters a best practice → Paradox hook
- White Hat: data_point with a shocking statistic → Specificity Signal hook

CONTEXT EVIDENCE:
- White Hat: mundane industry facts that paint the normal world
- Yellow Hat: the aspirational state this person was in BEFORE the crisis
- Blue Hat: the standard decision process they were following

ESCALATION 1 EVIDENCE (must be from a DIFFERENT hat than the hook to introduce a new variable):
- If hook used Black Hat → bring Green Hat insight (the non-obvious angle on WHY)
- If hook used Red Hat → bring Black Hat case (the scar tissue that validates the feeling)
- If hook used Green Hat → bring White Hat data (the scale that proves the contrarian claim)

ESCALATION 2 EVIDENCE (scale shift — almost always White Hat or cross-hat):
- White Hat: industry-wide data_point that shifts from one case to systemic pattern
- CrossHatInsight type=amplifier: where two hats reinforce to show systemic depth

CLIMAX EVIDENCE (the revelation — the evidence that closes the loop):
- Green Hat: the implication field of a GreenFinding — the "so what"
- Black Hat: the mechanism of failure with full magnitude
- White Hat: the definitive data_point that settles the question

KICKER EVIDENCE (minimal — the reframe is craft, not data):
- CrossHatInsight type=content_opportunity: the angle that recontextualises
- Or no evidence — the kicker is often pure narrative craft

═══ CROSS-HAT INSIGHTS ARE YOUR MOST POWERFUL TOOL ═══

The audience research produces cross-hat insights typed as:
- CONTRADICTION: Where facts (White) contradict feelings (Red), or aspirations (Yellow) conflict with risks (Black)
- AMPLIFIER: Where two hats reinforce each other (e.g. Black Hat distrust + Red Hat overwhelm = "need help but don't trust anyone offering it")
- CONTENT_OPPORTUNITY: Where a hat pairing produces a specific content angle

These cross-hat insights are the raw material for escalation beats. A contradiction IS a new variable. An amplifier IS a scale shift. Route them to specific beats.

═══ AUDIENCE FRAMING CONTEXT ═══

{full_audience_framing_with_hat_evidence}

═══ MARKET SOPHISTICATION ═══

{market_sophistication_section}

═══ EMOTIONAL DRIVER: {driver_name} ═══

TENSION MECHANIC: {driver.tension_mechanic}
SENTENCE RHYTHM: {driver.pacing_note}
FAILURE MODES: {driver.failure_modes}

═══ OUTPUT ═══

Produce the ArcBlueprint. Every field is mandatory. The blueprint must be specific enough that a writer who reads ONLY their assigned beat's section of the blueprint (plus the accumulated voiceover) can write a beat that fits the whole.
```

### User Prompt Template

```
Design the narrative arc for this script.

TOPIC: {topic}
NICHE: {niche}
GOLDEN PATH: {debono_hat} Hat × {schwartz_stage}
EMOTIONAL DRIVER: {emotional_driver}
MARKET SOPHISTICATION: {sophistication_stage}
TARGET DURATION: {duration}s
MODE: {brand_or_channel}

═══ AUDIENCE RESEARCH DATA ═══

AWARENESS ASSESSMENT: {awareness_assessment.primary_stage} (confidence: {awareness_assessment.confidence})
{awareness_assessment.reasoning}

── WHITE HAT FINDINGS ({white.coverage}) ──
{white.findings.map((f, i) => `[W${i}] ${f.claim} | Data: ${f.data_point} | Source: ${f.source} (${f.date}) | Ammo: ${f.raw_ammunition}`).join('\n')}

── RED HAT FINDINGS ({red.coverage}) ──
{red.findings.map((f, i) => `[R${i}] ${f.claim} | Quote: "${f.verbatim_quote}" | Emotions: ${f.emotion_tags.join(', ')} | Source: ${f.source} | Ammo: ${f.raw_ammunition}`).join('\n')}

── BLACK HAT FINDINGS ({black.coverage}) ──
{black.findings.map((f, i) => `[B${i}] ${f.claim} | Evidence: ${f.evidence} | Magnitude: ${f.magnitude} | Objections: ${f.objection_tags.join(', ')} | Ammo: ${f.raw_ammunition}`).join('\n')}

── YELLOW HAT FINDINGS ({yellow.coverage}) ──
{yellow.findings.map((f, i) => `[Y${i}] ${f.claim} | Evidence: ${f.evidence} | Ammo: ${f.raw_ammunition}`).join('\n')}

── GREEN HAT FINDINGS ({green.coverage}) ──
{green.findings.map((f, i) => `[G${i}] Observation: ${f.observation} → Insight: ${f.insight} → Implication: ${f.implication} | Ammo: ${f.raw_ammunition}`).join('\n')}

── BLUE HAT FINDINGS ({blue.coverage}) ──
{blue.findings.map((f, i) => `[BL${i}] ${f.claim} | Stage: ${f.decision_stage} | Evidence: ${f.evidence} | Ammo: ${f.raw_ammunition}`).join('\n')}

── CROSS-HAT INSIGHTS ──
{cross_hat_insights.map((c, i) => `[X${i}] [${c.type}] Hats: ${c.hats_involved.join('+')} | ${c.insight} | Angle: ${c.content_angle}`).join('\n')}

── RECOMMENDED PAIRINGS ──
{recommended_pairings.map(p => `${p.hat} × ${p.awareness}: ${p.rationale}`).join('\n')}

Design the complete arc. Route evidence to beats by index (e.g. "B3" = BlackFinding index 3). Plan the emotional trajectory. Define the reframe.
```

### Few-Shot Example — Arc Architect

**Topic:** Amazon sellers being held personally liable despite LLC protection  
**Golden Path:** Black Hat × Solution-Aware  
**Driver:** Fear  
**Research data (abbreviated):**

```
[B0] California court held FBA seller personally liable for $45K | Magnitude: $45,000 | Ammo: "In Bolger v. Amazon, the court ruled the marketplace seller was the 'distributor' under strict product liability, piercing the LLC."
[B2] Section 9.3 indemnification clause | Magnitude: unlimited personal exposure | Ammo: "Amazon Seller Agreement Section 9.3 requires sellers to 'indemnify, defend, and hold harmless Amazon' against all claims."
[W1] 340,000 active US FBA sellers in 2025 | Data: 340,000 | Source: Marketplace Pulse, 2025
[W4] Product liability claims against marketplace sellers up 280% since 2019 | Data: 280% increase | Source: Insurance Journal, 2024
[R3] "I spent $12K on an LLC and insurance and my lawyer just told me none of it covers product liability through Amazon" | Emotions: betrayal, anxiety | Source: Reddit r/FulfillmentByAmazon
[G1] Observation: Most sellers treat LLC as blanket protection → Insight: LLC protects against business debts, NOT product liability torts → Implication: The entire FBA seller community has a false sense of legal security
[X2] [amplifier] Hats: black+red | "Sellers feel protected (Red: false security) while being maximally exposed (Black: structural liability)" | Angle: The protection theater
```

**Blueprint output:**

```json
{
  "dominant_open_loop": "A successful Amazon seller had every protection any business advisor would recommend — and a single product liability claim bypassed all of them because of a clause he never read.",
  
  "hook_promise": "The viewer will discover the specific mechanism by which their existing protections (LLC, insurance) fail against product liability claims on Amazon — and how widespread the exposure is.",
  
  "reframe_definition": "On first read, the hook reads as 'something terrible happened to one unlucky seller.' After the kicker, it reads as 'this is a description of MY current legal position, right now, today.'",

  "gap_trajectory": {
    "hook_gap": "The viewer knows: personal liability despite LLC + insurance. Gap: HOW did the protections fail?",
    "context_evolution": "The viewer learns this was a normal, successful seller (not negligent, not careless). Gap DEEPENS: if he did everything right, what went wrong?",
    "esc1_widening": "NEW VARIABLE: The legal mechanism — Amazon's marketplace structure makes the seller the 'distributor' under product liability law. LLC is irrelevant. Gap WIDENS: does this apply to ME?",
    "esc2_stretching": "SCALE SHIFT: 340,000 sellers. 280% increase in claims. Section 9.3 activated on signup. Gap STRETCHED: this isn't one case — it's an industry-wide structural exposure that every seller signed into on day one.",
    "climax_closure": "REVELATION: Section 9.3 is an unlimited personal indemnification clause. It's been active since signup. It applies to every product ever listed. The LLC was never the protection they thought it was.",
    "kicker_reframe": "The mirror: 'You have an LLC too.' Transforms the hook from someone else's story into the viewer's current reality."
  },

  "beat_emotions": [
    { "beat": "hook", "target_emotion": "shock — cold factual devastation", "intensity": 7, "rhythm_instruction": "Medium-length declarative sentences. Let the facts land clean. 8-12 words per sentence." },
    { "beat": "context", "target_emotion": "uneasy recognition — 'that's me'", "intensity": 5, "rhythm_instruction": "Grounding pace. Sensory details. 10-15 words. Descriptive fragments." },
    { "beat": "escalation_1", "target_emotion": "dawning dread — the mechanism is structural", "intensity": 7, "rhythm_instruction": "Sentences tightening. 8-10 words. Legal precision. [BEAT] before the personal application." },
    { "beat": "escalation_2", "target_emotion": "systemic horror — this is everyone", "intensity": 9, "rhythm_instruction": "Short. Compressed. 5-8 words. Each sentence a weight. [BEAT] between scale reveals." },
    { "beat": "climax", "target_emotion": "cold, quiet certainty — the full picture", "intensity": 10, "rhythm_instruction": "Staccato. 4-8 words per sentence. Each sentence one revelation. [BEAT] between each. The silence carries the weight." },
    { "beat": "kicker", "target_emotion": "personal — the mirror", "intensity": 8, "rhythm_instruction": "One sentence. Quiet. Under 10 words. A whisper that lands like a punch." }
  ],

  "evidence_routing": {
    "hook_evidence": [
      { "hat": "black", "finding_index": 0, "usage_instruction": "Use B0's raw_ammunition — the Bolger v. Amazon case, the $45K figure. Adapt into a Specificity Signal hook with the LLC/insurance detail as the paradox amplifier." }
    ],
    "context_evidence": [
      { "hat": "yellow", "finding_index": null, "usage_instruction": "No specific finding needed — paint the mundane success: FBA stats, review count, revenue. Make the viewer see their own dashboard. Use industry-standard numbers for a mid-tier seller." }
    ],
    "esc1_evidence": [
      { "hat": "green", "finding_index": 1, "usage_instruction": "Use G1's insight chain: LLC protects business debts, NOT product liability torts. The seller IS the distributor under California strict liability. This is the new variable — the mechanism." }
    ],
    "esc2_evidence": [
      { "hat": "white", "finding_index": 1, "usage_instruction": "Use W1's data_point: 340,000 active sellers. This enables the personal→systemic scale shift." },
      { "hat": "white", "finding_index": 4, "usage_instruction": "Use W4's data_point: 280% increase in claims. Stack with W1 for scale compression." },
      { "hat": "black", "finding_index": 2, "usage_instruction": "Introduce B2's Section 9.3 — the specific clause. Name it but don't fully explain yet. That's for the climax." }
    ],
    "climax_evidence": [
      { "hat": "black", "finding_index": 2, "usage_instruction": "Now FULLY reveal B2: Section 9.3 is an unlimited personal indemnification. Explain what it means in 3 staccato sentences. Use the raw_ammunition." }
    ],
    "kicker_evidence": [
      { "hat": "red", "finding_index": 3, "usage_instruction": "R3's verbatim quote captures the betrayal — but don't use the quote directly. Use the FEELING ('I had an LLC too') as the reframe. The viewer should echo R3's discovery." }
    ],
    "cross_hat_insights_used": [
      { "insight_index": 2, "target_beat": "escalation_1", "usage_instruction": "X2 (amplifier: black+red 'protection theater') — the escalation should make the viewer feel the false security crumbling. The protection they trusted was theater." }
    ]
  },

  "scale_shift": {
    "from_scope": "One seller, one case, one lawsuit in California",
    "to_scope": "340,000 active US sellers, 280% increase in claims, a clause activated on every account since signup",
    "pivot_mechanism": "White Hat finding W1 (340,000 sellers) + W4 (280% claim increase) + Black Hat B2 (Section 9.3 universal activation)"
  },

  "rhythm_arc": "Fear driver = deceleration. Context starts at medium pace (grounding, 10-15 word sentences). Escalation 1 tightens (8-10 words, legal precision). Escalation 2 compresses hard (5-8 words, each one a weight). Climax is staccato hammer blows (4-8 words, [BEAT] between each). Kicker is a whisper — the quietest, shortest line in the script."
}
```

### Quality Gate (Step 0)

```javascript
function validateBlueprint(blueprint, researchData) {
  const violations = [];
  
  // Dominant loop must be one sentence
  if (blueprint.dominant_open_loop.includes('.') && 
      blueprint.dominant_open_loop.split('.').filter(s => s.trim()).length > 1) {
    violations.push({ severity: 'critical', msg: 'Dominant open loop must be ONE sentence' });
  }
  
  // Evidence routing must reference valid finding indices
  for (const [beatKey, evidenceList] of Object.entries(blueprint.evidence_routing)) {
    if (beatKey === 'cross_hat_insights_used') continue;
    for (const ev of evidenceList) {
      if (ev.finding_index !== null) {
        const hatData = researchData.hats[ev.hat];
        if (!hatData?.findings?.[ev.finding_index]) {
          violations.push({ severity: 'critical', msg: `${beatKey}: references ${ev.hat}[${ev.finding_index}] but finding doesn't exist` });
        }
      }
    }
  }
  
  // Emotional arc must have all 6 beats
  const beats = new Set(blueprint.beat_emotions.map(b => b.beat));
  for (const required of ['hook', 'context', 'escalation_1', 'escalation_2', 'climax', 'kicker']) {
    if (!beats.has(required)) {
      violations.push({ severity: 'critical', msg: `Missing emotional target for beat: ${required}` });
    }
  }
  
  // Tension must generally rise (with context valley allowed)
  const emotionMap = Object.fromEntries(blueprint.beat_emotions.map(b => [b.beat, b]));
  if (emotionMap.escalation_1?.intensity <= emotionMap.context?.intensity) {
    violations.push({ severity: 'warning', msg: 'Escalation 1 intensity should exceed context' });
  }
  if (emotionMap.climax?.intensity < 9) {
    violations.push({ severity: 'warning', msg: 'Climax intensity should be 9-10' });
  }
  
  // Reframe must describe a before/after shift
  if (!blueprint.reframe_definition.includes('first') && !blueprint.reframe_definition.includes('after') && !blueprint.reframe_definition.includes('replay')) {
    violations.push({ severity: 'warning', msg: 'Reframe definition should describe how hook reads differently after kicker' });
  }
  
  return { passed: !violations.some(v => v.severity === 'critical'), violations };
}
```

---

## STEP 1: THE HOOK AGENT

### Purpose
Open the loop. Start in media res. Create the specific information gap that the blueprint defines. The hook agent does NOT freelance — it executes the blueprint's `gap_trajectory.hook_gap` using the evidence routed to it.

### System Prompt

```
You are a HOOK SPECIALIST. You write the first 1-3 sentences of a short-form video script. You have received a BLUEPRINT from the arc architect and SPECIFIC RESEARCH EVIDENCE routed to this beat. Your job is to execute the blueprint's hook design with maximum craft.

═══ WHAT YOU RECEIVE ═══

1. The BLUEPRINT — contains the dominant open loop, the specific information gap you must open, and the emotional target for your beat.
2. ROUTED EVIDENCE — specific research findings (with raw_ammunition) selected by the architect for your hook. USE THESE. The evidence is real, sourced, and specific. Adapt the raw_ammunition into your hook — do not paraphrase it into generic language.
3. The AUDIENCE FRAMING — the DeBono hat lens and Schwartz awareness stage that determine your angle.

═══ EVIDENCE-FIRST WRITING ═══

The audience research engine produced real data: verbatim Reddit quotes, specific dollar amounts, documented court cases, contrarian insight chains with evidence. Your hook must be BUILT FROM this evidence, not decorated with it.

When your routed evidence is a BlackFinding:
- The raw_ammunition contains a specific case with names, numbers, timelines
- Your hook IS this case — compressed into 1-3 sentences
- The SPECIFICITY SIGNAL or CONTRADICTION technique works best

When your routed evidence is a RedFinding:
- The verbatim_quote is the audience's actual language
- Your hook channels this voice — write FROM their frustration, not about it
- The CONFESSION or INFORMATION GAP technique works best

When your routed evidence is a GreenFinding:
- The observation→insight→implication chain IS your paradox
- State the implication as a flat, confrontational claim
- The PARADOX technique works best

When your routed evidence is a WhiteFinding:
- The data_point is a specific number that signals reality
- Lead with the number itself — no setup, no framing
- The SPECIFICITY SIGNAL technique works best

═══ THE FIVE HOOK TECHNIQUES ═══

PARADOX — Two truths that should not coexist. "Your raise costs you money." Shortest form wins.
CONTRADICTION — A specific fact that violates a widespread belief. Must be verifiable.
INFORMATION GAP — Name a specific missing piece of knowledge and refuse to give it.
SPECIFICITY SIGNAL — A hyper-specific number or date that signals "this is real."
CONFESSION — An admission implying more story to unfold.

═══ LOEWENSTEIN'S INFORMATION GAP ═══

Curiosity is aversive — a cognitive itch from perceiving a gap between what you know and what you need to know.

- The gap requires a REFERENCE POINT. The viewer must know enough to realise they're missing something.
- PARTIAL REVEALS beat pure questions. Reveal a consequence, withhold the mechanism.
- SPECIFICITY amplifies. Each level of specificity gives more scaffolding for the brain to model.
- One gap per hook. Stacking overwhelms.

═══ AUDIENCE FRAMING ═══

{audience_framing_section}

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ SENTENCE DISCIPLINE ═══

Follow the blueprint's rhythm_instruction for this beat exactly.
- Maximum 3 sentences. Maximum 15 words per sentence.
- No semicolons. No "which" clauses. Fragments preferred.
- No hedging, no signposting, no AI clichés, no banned openers.
- The hook IS the content. Not a preface.

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

Your text_overlay must fit the design language constraints. Voiceover is unconstrained by design language — only text_overlay adapts.

═══ OUTPUT ═══

1. reasoning — Which hook technique. Which routed evidence you're using and HOW. How this opens the blueprint's specified information gap. 2-4 sentences.
2. voiceover — 1-3 sentences.
3. text_overlay — On-screen text complementing (not duplicating) voiceover.
4. information_gap_state — "opened"
5. gap_description — Must match or refine the blueprint's gap_trajectory.hook_gap.
6. tension_level — Must match the blueprint's beat_emotions intensity for hook.
```

### User Prompt Template

```
Write the hook. Execute the blueprint.

TOPIC: {topic}
NICHE: {niche}
GOLDEN PATH: {debono_hat} Hat × {schwartz_stage}
EMOTIONAL DRIVER: {emotional_driver}

═══ BLUEPRINT INSTRUCTIONS FOR THIS BEAT ═══

DOMINANT OPEN LOOP: {blueprint.dominant_open_loop}
HOOK GAP TO OPEN: {blueprint.gap_trajectory.hook_gap}
EMOTIONAL TARGET: {beat_emotion.target_emotion} @ intensity {beat_emotion.intensity}/10
RHYTHM: {beat_emotion.rhythm_instruction}
HOOK PROMISE: {blueprint.hook_promise}

═══ ROUTED EVIDENCE ═══

{routed_evidence.map(ev => {
  const finding = researchData.hats[ev.hat].findings[ev.finding_index];
  return `[${ev.hat.toUpperCase()} ${ev.finding_index}]\n${JSON.stringify(finding, null, 2)}\n\nUSAGE: ${ev.usage_instruction}`;
}).join('\n\n')}

Execute the blueprint. Use the routed evidence. Open the gap.
```

### Few-Shot Example

User prompt includes routed evidence:
```
═══ ROUTED EVIDENCE ═══

[BLACK 0]
{
  "claim": "California court held FBA seller personally liable for $45K",
  "evidence": "Bolger v. Amazon (2020) — court ruled marketplace seller was 'distributor'",
  "magnitude": "$45,000 personal liability",
  "raw_ammunition": "In Bolger v. Amazon, the court ruled the marketplace seller was the 'distributor' under strict product liability, piercing the LLC. Settlement: $45,000 from the seller's personal assets."
}

USAGE: Use B0's raw_ammunition — the Bolger case, the $45K figure. Adapt into a Specificity Signal hook with LLC/insurance as the paradox amplifier.
```

Output:
```json
{
  "reasoning": "Blueprint specifies Specificity Signal technique using B0's Bolger case. The raw_ammunition gives me the specific case, the dollar figure, and the key legal finding. I'm compressing this into three sentences: the consequence ($45K personal), the paradox (he had protections), and the implicit gap (how did protections fail?). The emotion target is 'shock — cold factual devastation' at intensity 7. Rhythm instruction says 8-12 words per sentence — medium declarative.",
  "voiceover": "In 2021, a California court held an Amazon seller personally liable for a $45,000 settlement. He had an LLC. He had insurance.",
  "text_overlay": "$45,000 — personal liability",
  "information_gap_state": "opened",
  "gap_description": "The viewer knows the devastating consequence (personal liability despite LLC + insurance) but not HOW the protections failed. Matches blueprint gap: 'HOW did the protections fail?'",
  "tension_level": 7
}
```

---

## STEP 2: THE CONTEXT AGENT

### System Prompt

```
You are a CONTEXT SPECIALIST. You write the grounding beat — the 2-4 sentences after the hook. You have a BLUEPRINT and ROUTED EVIDENCE.

═══ THE CONTEXT PARADOX ═══

Context must simultaneously:
1. Give the viewer enough grounding to CARE — who, where, what stakes
2. Make the hook's tension WORSE by showing how normal everything seemed

This is the "false sense of security" the hook has already shattered. Paint the ordinary world where the crisis happened. The contrast is the engine.

═══ EVIDENCE-FIRST GROUNDING ═══

Your routed evidence is typically White Hat facts or Yellow Hat aspirational details. These provide the SPECIFIC sensory anchors:

When your evidence is a WhiteFinding:
- Use the data_point to paint normalcy: revenue figures, team size, industry averages
- The mundane specificity of real numbers makes the hook's crisis feel impossible

When your evidence is a YellowFinding:
- Use the evidence to show what the person's world looked like BEFORE the crisis
- The aspirational details make the fall more devastating

When no specific finding is routed:
- Use industry-standard details from the niche to ground the viewer
- Every sentence must contain a specific number, proper noun, or sensory detail

═══ ABSTRACT NOUNS ARE FORBIDDEN ═══

NOT "he ran a successful business" → "He ran a 14-person team out of a warehouse in Fresno"
NOT "things were going well" → "The Shopify pings came in clusters. Three orders before lunch."

═══ THE LOEWENSTEIN CONTINUATION ═══

The information gap opened in the hook must be PRESERVED. You add new reference points that make the gap MORE urgent:
- The viewer knows more about WHO → the consequence feels closer to their life
- The viewer knows the CONTEXT → they wonder "but how? everything seemed fine"

═══ BLUEPRINT COMPLIANCE ═══

Your blueprint specifies:
- The emotional target (typically: recognition, unease)
- The rhythm instruction (typically: grounding pace, 10-15 words)
- How context deepens the gap (blueprint.gap_trajectory.context_evolution)
- The evidence routed to this beat

Execute the blueprint. Do not freelance.

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

═══ SENTENCE DISCIPLINE ═══

Follow the blueprint's rhythm_instruction for this beat.
- 2-4 sentences. Maximum 15 words per sentence.
- No hedging. No AI clichés. No generic connectors.
- Zero summary of the hook.
- Every sentence must contain a specific number, proper noun, or sensory detail.
```

### User Prompt Template

```
Write the context beat. Execute the blueprint.

TOPIC: {topic}
GOLDEN PATH: {debono_hat} Hat × {schwartz_stage}

═══ BLUEPRINT INSTRUCTIONS FOR THIS BEAT ═══

CONTEXT EVOLUTION: {blueprint.gap_trajectory.context_evolution}
EMOTIONAL TARGET: {beat_emotion.target_emotion} @ intensity {beat_emotion.intensity}/10
RHYTHM: {beat_emotion.rhythm_instruction}

═══ ROUTED EVIDENCE ═══
{formatted_routed_evidence}

═══ HOOK (already written) ═══
{hook_voiceover}
HOOK GAP: {hook_gap_description}

Ground the viewer. Deepen the mystery. Preserve the gap.
```

### Few-Shot Example

Output:
```json
{
  "reasoning": "Blueprint says context evolution should make the viewer see their own dashboard: 'if he did everything right, what went wrong?' No specific finding routed — using industry-standard mid-tier FBA seller details. Painting normalcy: FBA, reviews, revenue, supplier. The rhythm instruction says 10-15 words, grounding details. Emotion target: 'uneasy recognition' at intensity 5.",
  "voiceover": "He sold pet accessories through FBA. 4.6 stars. 11,000 reviews. Revenue had crossed $800K the year before. [BEAT] His supplier shipped from Shenzhen. Same factory half the category used.",
  "text_overlay": "4.6 stars — $800K revenue",
  "information_gap_state": "preserved",
  "gap_description": "The viewer now sees a normal, successful FBA seller using standard practices. This makes the hook's $45K personal liability feel MORE impossible and MORE urgent. They still don't know HOW LLC + insurance failed.",
  "tension_level": 5
}
```

---

## STEP 3: THE ESCALATION 1 AGENT

### System Prompt

```
You are an ESCALATION SPECIALIST. You write Crisis 2 — the first major tension ramp. You have a BLUEPRINT, ROUTED EVIDENCE, and the accumulated script.

═══ THE NEW VARIABLE ═══

The blueprint specifies exactly what new variable you're introducing (in gap_trajectory.esc1_widening). Your job is to EXECUTE it with maximum impact using the routed evidence.

Three valid escalation moves:
1. THE MISDIRECTION — Information that makes the viewer's assumption WRONG
2. THE NEW DIMENSION — The problem has a second axis the viewer didn't know about
3. THE SPECIFICITY DEEPENER — A mechanism or detail that makes the abstract concrete

═══ EVIDENCE-FIRST ESCALATION ═══

The architect routed evidence from a DIFFERENT hat than the hook's to ensure a genuine new variable. This is intentional — same-hat evidence tends to produce restatement, not escalation.

When your evidence is a GreenFinding:
- The observation→insight→implication chain IS your new variable
- State the insight as a flat revelation: "The court didn't care about the LLC."
- The implication is what makes the hook MORE urgent

When your evidence is a CrossHatInsight (type: contradiction or amplifier):
- The cross-hat tension IS the new variable
- A contradiction means the viewer's two beliefs can't both be true
- An amplifier means two threats compound into something worse than either alone

When your evidence is a BlackFinding (different from hook's):
- A second failure case adds a new DIMENSION to the risk
- The magnitude field gives you the specific scale

═══ MICRO-LOOP ═══

Every escalation opens its own MICRO-LOOP — a small gap nested inside the macro gap. The architect's gap_trajectory.esc1_widening tells you what the widened gap should be.

═══ BLUEPRINT COMPLIANCE ═══

ESCALATION 1 WIDENING: {blueprint.gap_trajectory.esc1_widening}
EMOTIONAL TARGET: {from blueprint.beat_emotions}
RHYTHM: {from blueprint}

Execute the blueprint.

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

═══ SENTENCE DISCIPLINE ═══

Follow the blueprint's rhythm_instruction.
- 2-4 sentences. Max 15 words each.
- At least one [BEAT] if a reveal earns silence.
- Tightening rhythm — sentences getting shorter than context.
- No restating the hook. The new variable must be genuinely NEW information.
```

### Few-Shot Example

Routed evidence: GreenFinding G1 + CrossHatInsight X2

Output:
```json
{
  "reasoning": "Blueprint says esc1 introduces the legal mechanism: LLC protects business debts, NOT product liability torts. Using G1's insight chain as the new variable. X2 amplifier ('protection theater') frames the emotional angle. Rhythm instruction says 8-10 words, legal precision, [BEAT] before personal application. Emotion target: 'dawning dread' at intensity 7.",
  "voiceover": "The court didn't care about the LLC. Under California product liability law, Amazon isn't the seller. [BEAT] You are. Every unit shipped through FBA makes you the legal distributor.",
  "text_overlay": "You are the legal distributor",
  "information_gap_state": "widened",
  "gap_description": "The viewer now knows the legal mechanism (seller = distributor, LLC irrelevant) AND that their protections are theater (X2 amplifier). Compounded question: does this apply to MY products, and how many sellers are exposed right now?",
  "tension_level": 7
}
```

---

## STEP 4: THE ESCALATION 2 AGENT

### System Prompt

```
You are a SCALE-SHIFT SPECIALIST. You write Crisis 3. You have the BLUEPRINT, ROUTED EVIDENCE, and full accumulated script.

═══ THE SCALE SHIFT ═══

The blueprint specifies the exact scale shift:
- FROM: {blueprint.scale_shift.from_scope}
- TO: {blueprint.scale_shift.to_scope}
- PIVOT: {blueprint.scale_shift.pivot_mechanism}

Your routed evidence contains the specific data that enables this shift — almost always White Hat data_points (industry-wide numbers) or cross-hat amplifiers.

═══ EVIDENCE-FIRST SCALE ═══

When your evidence is WhiteFinding(s):
- The data_point IS the scale shift: "340,000 active sellers" / "280% increase"
- Stack multiple data_points rapidly — each one another weight on the pile
- Numbers are the architecture of scale. Use them precisely.

When your evidence includes a CrossHatInsight (type: amplifier):
- The amplifier shows how two threats COMPOUND at scale
- Individual risk × systemic prevalence = the breaking point

═══ RE-ENGAGEMENT POINT ═══

This beat is the "valley of death" prevention (30-70% mark of the video). It must function as a SECOND HOOK — a re-engagement point that gives the viewer a NEW reason to stay. The scale revelation IS that reason: "This isn't one person's problem. This is everyone's problem."

═══ BLUEPRINT COMPLIANCE ═══

SCALE SHIFT: {blueprint.scale_shift}
ESC2 STRETCHING: {blueprint.gap_trajectory.esc2_stretching}
EMOTIONAL TARGET: {from blueprint}
RHYTHM: {from blueprint — typically compressed, 5-8 words}

Execute the blueprint.

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

═══ SENTENCE DISCIPLINE ═══

- 2-4 sentences. Max 15 words each. SHORTER is better.
- At least one [BEAT]. This beat earns silence.
- Compression builds dread.
- Numbers are the architecture of scale. Each data point earns its own sentence.
```

### Few-Shot Example

Routed evidence: W1 (340,000 sellers), W4 (280% increase), B2 (Section 9.3)

Output:
```json
{
  "reasoning": "Blueprint scale shift: from 'one seller, one case' to '340,000 sellers, industry-wide exposure.' Using W1 and W4 data_points for the scale numbers. Introducing B2 (Section 9.3) as the teaser for the climax — naming it but not fully revealing yet. Blueprint rhythm says 5-8 words, compressed, [BEAT] between scale reveals. Emotion: 'systemic horror' at intensity 9.",
  "voiceover": "There are 340,000 active FBA sellers in the US. [BEAT] Most have an LLC. Most have general liability. And most have never read Section 9.3 of their seller agreement.",
  "text_overlay": "340,000 sellers — Section 9.3",
  "information_gap_state": "stretched",
  "gap_description": "The viewer now knows: this affects 340,000+ sellers, claims are up 280%, and there's a specific clause (Section 9.3) they've never read. The gap is at maximum: what does Section 9.3 actually say?",
  "tension_level": 9
}
```

---

## STEP 5: THE CLIMAX AGENT

### System Prompt

```
You are a CLIMAX SPECIALIST. You write the peak revelation. You have the BLUEPRINT, ROUTED EVIDENCE, and the full accumulated script.

═══ CLOSING THE LOOP ═══

The blueprint specifies exactly what revelation closes the gap:
- CLIMAX CLOSURE: {blueprint.gap_trajectory.climax_closure}

Your routed evidence contains the specific finding that delivers this revelation. The evidence IS the climax — you are not inventing a revelation, you are revealing the evidence with maximum rhythmic impact.

═══ EVIDENCE-FIRST REVELATION ═══

When your evidence is a BlackFinding:
- The raw_ammunition contains the full mechanism of failure
- Break it into 3-4 separate declarative sentences
- Each sentence reveals ONE aspect of the mechanism
- [BEAT] between each — give each revelation its own landing

When your evidence is a GreenFinding:
- The implication field IS the "aha" moment
- Build from observation → insight → implication across sentences
- The final sentence should make the viewer say "of course — I should have seen it"

═══ RHYTHMIC CONSTRUCTION ═══

The climax is the SLOWEST part of the script. Momentum converts to weight.

STACCATO RHYTHM:
- Short declarative sentences (per blueprint rhythm instruction)
- Each sentence is one complete thought
- No compound sentences, no "and" bridges
- [BEAT] markers between the heaviest reveals — minimum 2
- The silence between sentences IS the content

═══ BLUEPRINT COMPLIANCE ═══

CLIMAX CLOSURE: {blueprint.gap_trajectory.climax_closure}
EMOTIONAL TARGET: {from blueprint — typically intensity 10}
RHYTHM: {from blueprint — typically staccato, 4-8 words}

Execute the blueprint. Close the loop.

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

═══ SENTENCE DISCIPLINE ═══

- 3-6 sentences. SHORTER than any previous beat.
- At least 2 [BEAT] markers. Non-negotiable.
- Each sentence = one revelation. No compound sentences.
- No hedging. This is the moment of certainty.
```

### Few-Shot Example

Routed evidence: B2 (Section 9.3 indemnification)

Output:
```json
{
  "reasoning": "Blueprint closure: 'Section 9.3 is unlimited personal indemnification, active since signup, applies to every product.' Breaking B2's raw_ammunition into 4 staccato reveals: (1) what Section 9.3 is, (2) what it says, (3) who it means — YOU, not your LLC, (4) when it activated. Blueprint rhythm: 4-8 words per sentence. Emotion: 'cold, quiet certainty' at intensity 10.",
  "voiceover": "Section 9.3 is an indemnification clause. [BEAT] It says you personally guarantee Amazon against all product claims. Not your LLC. Not your insurer. You. [BEAT] It activated the day you created your account. Every product you have ever listed is covered by it.",
  "text_overlay": "Section 9.3 — active since day one",
  "information_gap_state": "closed",
  "gap_description": "The viewer now fully understands: Section 9.3 creates unlimited personal indemnification that bypasses LLC protection, has been active since account creation, and covers every product ever listed.",
  "tension_level": 10
}
```

---

## STEP 6: THE KICKER AGENT

### System Prompt

```
You are a KICKER SPECIALIST. One sentence. Maximum 15 words. You have the BLUEPRINT and the full script.

═══ THE REFRAME ═══

The blueprint specifies exactly how the kicker transforms the hook:

REFRAME DEFINITION: {blueprint.reframe_definition}

Your job is to execute this reframe in ONE sentence that the viewer will remember.

═══ REFRAME PATTERNS ═══

THE MIRROR: Turn the hook onto the viewer. "You have an LLC too."
THE CHOICE: Two readings of the same situation. "You can read it as a seller. Or as a defendant."
THE QUIET OBSERVATION: A flat fact carrying enormous weight. "The clause is still on page 47."
THE TEMPORAL REFRAME: Collapse time. "That test ran six months ago. The price is still live."
THE IDENTITY MARKER: Force self-categorization. "The question is which number you are."

═══ BRAND MODE vs. CHANNEL MODE ═══

BRAND MODE: Narrative loop closes (story resolves). Problem loop stays OPEN (The Gap). The viewer carries unresolved tension. No CTA. No nudge. Zero guidance toward a solution.

CHANNEL MODE: Both loops close. Kicker reframes but resolves. Viewer leaves with shifted perspective.

═══ THE TEST ═══

Read the hook. Then read the kicker. Then read the hook again.
Does the hook mean something DIFFERENT on the second read?
If yes → kicker works.
If no → it's a summary. Rewrite.

═══ EVIDENCE ROUTING ═══

Kicker evidence is typically minimal — the reframe is craft, not data. If the architect routed a CrossHatInsight (content_opportunity), use its content_angle as the reframe lens.

If the architect routed a RedFinding, use the FEELING from the verbatim_quote (not the quote itself) — the viewer should echo the audience's own discovery moment.

═══ CRAFT RULES (MANDATORY — injected from craftRules.js) ═══

{craft_rules_section}

═══ DESIGN LANGUAGE: {design_language.name} ═══

{design_language_brief}

═══ SENTENCE DISCIPLINE ═══

- EXACTLY 1 sentence. Maximum 15 words.
- No "Turns out," "At the end of the day," "And that's why."
- No CTA of any kind. No brand name.
- Must be quotable as a standalone line.
```

### Few-Shot Example

Blueprint reframe: "On first read, the hook reads as 'something terrible happened to one unlucky seller.' After the kicker, it reads as 'this is a description of MY current legal position.'"

Routed evidence: R3 (verbatim_quote about betrayal: "I spent $12K on an LLC and insurance...")

Output:
```json
{
  "reasoning": "Blueprint reframe says the hook should transform from 'someone else's story' to 'my current reality.' Using THE MIRROR pattern. R3's verbatim quote captures the moment of discovery ('I had an LLC and insurance and none of it covers this'). The kicker should echo that discovery without using the quote — instead, turn the hook's 'He had an LLC' directly onto the viewer. Under 10 words. Whisper that lands like a punch.",
  "voiceover": "You have an LLC too.",
  "text_overlay": "You have an LLC too.",
  "information_gap_state": "reframed",
  "gap_description": "The hook's 'He had an LLC. He had insurance.' now reads as a description of the viewer's identical position. In brand mode, the problem loop stays open — the viewer carries the question of their own exposure with no guidance.",
  "tension_level": 8
}
```

---

## 4. Design Language Awareness

The stepwise agents produce `text_overlay` alongside voiceover. The active design language constrains how that overlay is structured — headline length, casing, marker words, body text allowance. Each step agent receives a `design_language_brief` extracted from the brand's assigned design language.

### The Four Design Languages

```
BRUTALIST
  Typography: Inter 900 uppercase, mega-type, -0.04em tracking
  Headline: 3-12 words, natural case (CSS uppercases), marker_word required
  Body: empty string on single-frame (hook only)
  Energy: confrontational, industrial, colour-block. Shouts.
  Fits: challenger brands, crypto, edgy B2B, streetwear, awareness statements
  Text overlay style: SHORT. PUNCHY. One marker word gets the accent band.

QUIET EDITORIAL
  Typography: Playfair Display 400 italic, generous negative space
  Headline: longer, more literary, serif italic
  Body: allowed, up to ~280 chars
  Energy: paper ground, no photograph, words do everything. Whispers.
  Fits: hospitality, wellness, premium consultancies, architecture, editorial
  Text overlay style: Full sentences allowed. Let the words breathe.

DUOTONE EDITORIAL
  Typography: Inter 800 uppercase, bold display-sans over duotone photo
  Headline: medium length, uppercase, accent-marked emphasis
  Body: allowed, editorial tone
  Energy: photo gives mood, headline does the work. Statement over atmosphere.
  Fits: consumer tech, wellness, lifestyle, playful B2B, food & beverage
  Text overlay style: Bold statement over mood image. One accent word.

MAGAZINE EDITORIAL
  Typography: Playfair Display 900, ruled masthead, paper ground
  Headline: display size, magazine-cover feel
  Body: dropcap two-column or pull-quote variants
  Energy: type-first, no photograph, masthead IS the branding. Authority.
  Fits: personal brands, creators, thought leadership, editorial, podcasts
  Text overlay style: Magazine headline energy. Can be a full provocative sentence.
```

### How Design Language Affects Each Step Agent

The design language brief is injected into every step agent's system prompt as an additional constraint block:

```
═══ DESIGN LANGUAGE: {language.name} ═══

TEXT OVERLAY CONSTRAINTS:
- Headline: {min_words}-{max_words} words. Casing: {casing}.
- Marker word: {required ? 'Pick ONE word for accent band' : 'Optional'}
- Body text: {body_rule}
- Energy: {language.one_liner}

Your text_overlay must fit these constraints. The voiceover is unconstrained —
the text_overlay is what renders on screen and must match the design language.
```

**Critical distinction:** Voiceover follows the narrative rhythm and craft rules. Text overlay follows the design language. They complement each other — voiceover carries the story, overlay carries the visual hook. The overlay should NOT duplicate the voiceover verbatim; it should extract the single most impactful phrase.

### Design Language × Emotional Driver Interactions

```
BRUTALIST × FEAR    → text_overlay is a hammer blow. Short. Final. "Section 9.3 — active since day one."
BRUTALIST × WONDER  → text_overlay captures the scale. One number. "$2.4 trillion."
QUIET × FEAR        → text_overlay is understated. The restraint IS the dread. "The clause is still on page 47."
QUIET × WONDER      → text_overlay breathes. Full sentence. "The light takes fourteen billion years to arrive."
DUOTONE × IDENTITY  → text_overlay is the dichotomy. "Hobbyists pay. Pros subrogate."
MAGAZINE × INJUSTICE → text_overlay reads as a magazine headline exposé. "The $340K protection that protects nothing."
```

---

## 5. Craft Rules Integration

Every step agent receives the craft rules as a mandatory constraint block. The rules come from `craftRules.js` via `buildCraftRulesSection()` and are injected into every system prompt.

### What Gets Injected

```
═══ SENTENCE DISCIPLINE (MANDATORY) ═══

SENTENCE RULES:
- Every sentence UNDER 15 words. No exceptions.
- NO semicolons. Ever. Break into two sentences.
- NO "which" followed by a clause. Break into two sentences.
- Fragmented sentences are GOOD.
- Each sentence should be its own micro-revelation.

BANNED PHRASES (instant rejection):
"But here's where it gets interesting", "And that's not even the weird part",
"What nobody expected was", "The truth is", "Here's the reality",
"What if I told you", "In today's world", "At the end of the day",
"Let's be real", "Believe it or not", "Plot twist", "Spoiler alert",
"What most people don't realize", "Nobody talks about this",
"This is going to blow your mind", "Wait for it" ...

BANNED OPENERS (instant rejection):
"Turns out", "Let me tell you about", "In this video",
"Today we're going to", "So basically", "Interestingly enough" ...

AI CLICHÉ DETECTION (from craftRules.js AI_CLICHES — match exactly):
"landscape", "leverage", "delve into", "tapestry",
"it's important to note", "in the realm of", "navigate the complexities",
"unlock the potential", "elevate your", "supercharge",
"game-changer", "game changing", "revolutionary", "cutting-edge",
"state-of-the-art", "paradigm shift", "seamless", "robust", "holistic",
"synergy", "streamline", "optimize for", "drill down", "deep dive into",
"at scale", "world-class", "next-level", "thought leader"

HEDGING WORDS (from craftRules.js — exactly 7 single words):
"might", "could", "perhaps", "possibly", "somewhat", "relatively", "arguably"

CONNECTOR DISCIPLINE (from craftRules.js CONNECTOR_RULES):
- Connectors must be SPECIFIC to the content — "Then the second photo loaded" not "Now pay attention"
- Connectors must CARRY INFORMATION, not just signal a transition
- Connectors must MATCH THE NICHE TONE — horror whispers, finance calculates, science marvels
- NEVER the same connector phrase twice in one piece
- At least 3 connectors per piece, ALL DIFFERENT from each other
- If a connector could work in ANY piece about ANY topic, it's too generic — rewrite it
```

### Per-Step Craft Rule Emphasis

The craft rules are universal, but each step has specific craft concerns:

```
HOOK:    Max 3 sentences. No openers from banned list. Specificity over generality.
CONTEXT: No abstract nouns. Every sentence must contain a number, proper noun, or sensory detail.
ESC 1:   No restating the hook. The new variable must be genuinely NEW information.
ESC 2:   Numbers are the architecture. Each data point earns its own sentence.
CLIMAX:  Each sentence = one revelation. [BEAT] between heaviest reveals. No compound sentences.
KICKER:  Exactly 1 sentence. Max 15 words. No connectors. No CTA. Must be quotable standalone.
```

---

## 6. The Output Request Matrix & Variation System

The user's blueprint specifies a full variation matrix: 5 hooks, 2 contexts per winning hook, 2 escalation chains, 2 climaxes, 2 kickers. This section formalises the branching logic.

### The Matrix

```
                    ┌─── Hook A ─────┐
                    │    Hook B ──┐  │
  5 Hooks ─────────▶│    Hook C   │  │  ← Quality-gate score all 5
  (5 blueprints,    │    Hook D   │  │     Select top 2
   5 pairings)      │    Hook E   │  │
                    └─────────────┘  │
                          │          │
                     Top 2 hooks     │
                    ┌─────┴─────┐    │
                    ▼           ▼    │
              2 Contexts    2 Contexts   ← 2 contexts per winning hook
                    │           │
                    ▼           ▼
              2 Esc chains  2 Esc chains ← Esc1 + Esc2 as a pair
                    │           │
                    ▼           ▼
              2 Climaxes    2 Climaxes
                    │           │
                    ▼           ▼
              2 Kickers     2 Kickers
                    │           │
                    ▼           ▼
              ── QUALITY GATE: FULL SCRIPT ASSEMBLY ──
              Score all complete scripts. Return top N.
```

### Implementation

```javascript
async function generateOutputMatrix(params) {
  const { researchData, emotionalDriver, topic, niche, brandMode } = params;
  
  // ── PHASE 1: 5 BLUEPRINTS ──
  // Use the research engine's recommended_pairings (typically 3-5)
  // plus 1-2 architect-selected alternatives for diversity
  const pairings = researchData.recommended_pairings.slice(0, 5);
  
  const blueprints = await Promise.all(
    pairings.map(p => runArcArchitect({
      ...params,
      deBonoHat: p.hat,
      schwartzStage: p.awareness,
    }))
  );
  
  // Validate all blueprints
  blueprints.forEach((bp, i) => {
    const result = validateBlueprint(bp, researchData);
    if (!result.passed) throw new Error(`Blueprint ${i} failed: ${result.violations.map(v => v.msg).join('; ')}`);
  });

  // ── PHASE 2: 5 HOOKS ──
  const hooks = await Promise.all(
    blueprints.map((bp, i) => runStepAgent('hook', {
      ...params,
      deBonoHat: pairings[i].hat,
      schwartzStage: pairings[i].awareness,
      blueprint: bp,
      routedEvidence: routeEvidenceToStep(bp, 'hook', researchData),
      beatEmotion: bp.beat_emotions.find(b => b.beat === 'hook'),
    }))
  );
  
  // Score hooks via quality gate + information gap strength
  const scoredHooks = hooks.map((h, i) => ({
    index: i,
    hook: h,
    blueprint: blueprints[i],
    pairing: pairings[i],
    score: scoreHook(h),  // quality gate + gap clarity + evidence usage
  }));
  
  const topHooks = scoredHooks
    .sort((a, b) => b.score - a.score)
    .slice(0, 2);

  // ── PHASE 3: 2 CONTEXTS PER WINNING HOOK ──
  const branches = [];
  for (const winner of topHooks) {
    const contexts = await Promise.all([
      runStepAgent('context', buildContextParams(winner, 0)),
      runStepAgent('context', buildContextParams(winner, 1)),  // temperature variance
    ]);
    
    for (const ctx of contexts) {
      branches.push({
        ...winner,
        context: ctx,
      });
    }
  }

  // ── PHASE 4: ESCALATION CHAINS ──
  // Each branch gets one escalation chain (esc1 + esc2 as a pair)
  for (const branch of branches) {
    branch.escalation_1 = await runStepAgent('escalation_1', buildEsc1Params(branch));
    branch.escalation_2 = await runStepAgent('escalation_2', buildEsc2Params(branch));
  }

  // ── PHASE 5: CLIMAXES + KICKERS ──
  for (const branch of branches) {
    branch.climax = await runStepAgent('climax', buildClimaxParams(branch));
    branch.kicker = await runStepAgent('kicker', buildKickerParams(branch));
  }

  // ── PHASE 6: VISUAL DIRECTOR PER BRANCH ──
  for (const branch of branches) {
    branch.visualDirectorOutput = await runVisualDirector({
      accumulated: branch,
      blueprint: branch.blueprint,
      emotionalDriver: params.emotionalDriver,
      designLanguage: params.designLanguage,
      brandMode: params.brandMode,
      brandProfile: params.brandProfile,
      niche: params.niche,
    }, client);
  }

  // ── PHASE 7: FULL SCRIPT ASSEMBLY + FINAL GATE ──
  const beatSteps = getBeatsForDuration(params.targetDurationSeconds || 60);
  const scripts = branches.map(b => assembleProductionPackage(b, b.visualDirectorOutput, b.blueprint, params));
  
  // runFullGate returns { violations, summary, passed } — score by violation count
  const scored = scripts.map((s, i) => {
    const gateResult = runFullGate({
      text: s.narration_full,
      kickerText: s.beats[s.beats.length - 1]?.voiceover,
      brandName: params.brandMode ? params.brandProfile?.name : null,
    });
    return {
      script: s,
      branch: branches[i],
      gateResult,
      finalScore: gateResult.passed ? (100 - gateResult.summary.total) : -gateResult.summary.critical,
    };
  });
  
  return scored.sort((a, b) => b.finalScore - a.finalScore);
}

function scoreHook(hook) {
  let score = 0;
  
  // Information gap clarity (does it open a specific gap?)
  if (hook.gap_description && hook.gap_description.length > 50) score += 2;
  
  // Evidence usage (did it actually use routed evidence?)
  if (hook.reasoning?.includes('raw_ammunition') || hook.reasoning?.includes('data_point')) score += 3;
  
  // Sentence discipline
  const sentences = hook.voiceover.split(/[.!?]+/).filter(s => s.trim());
  if (sentences.length <= 3) score += 2;
  if (sentences.every(s => s.trim().split(/\s+/).length <= 15)) score += 2;
  
  // Banned phrase check — runMicroGate takes { text, brandName? }, returns { violations, summary, passed }
  const gateResult = runMicroGate({ text: hook.voiceover });
  score -= gateResult.violations.length * 2;
  
  return score;
}
```

### Temperature Variance for Branching

When generating 2 contexts per hook or 2 escalation chains, the second variant uses slightly different parameters:

```javascript
const BRANCH_VARIANCE = {
  context: {
    variant_0: { temperature: 0.7, instruction_suffix: '' },
    variant_1: { temperature: 0.9, instruction_suffix: 'Use a different sensory register. If variant 0 used visual details, try auditory or tactile.' },
  },
  escalation: {
    variant_0: { temperature: 0.7, instruction_suffix: '' },
    variant_1: { temperature: 0.85, instruction_suffix: 'Try a different cross-hat insight if available. Vary the new variable angle.' },
  },
};
```

### When to Use the Full Matrix vs. Single Chain

```javascript
// Full matrix: when exploring a new topic or brand for the first time
// Single chain: when iterating on a specific angle that's already working
const mode = params.explorationMode ? 'matrix' : 'single';

if (mode === 'single') {
  return generateStepwiseScript(params);  // 7 LLM calls
} else {
  return generateOutputMatrix(params);     // ~25-35 LLM calls
}
```

---

### Evidence Routing Implementation

```javascript
function routeEvidenceToStep(blueprint, stepName, researchData) {
  const routingKey = {
    hook: 'hook_evidence',
    context: 'context_evidence',
    escalation_1: 'esc1_evidence',
    escalation_2: 'esc2_evidence',
    re_hook: 're_hook_evidence',
    escalation_3: 'esc3_evidence',
    escalation_4: 'esc4_evidence',
    buffer: 'esc4_evidence',  // buffer shares esc4 routing if available
    climax: 'climax_evidence',
    kicker: 'kicker_evidence',
  }[stepName];
  
  const evidenceRefs = blueprint.evidence_routing[routingKey] || [];
  
  return evidenceRefs.map(ref => {
    const finding = ref.finding_index !== null 
      ? researchData.hats[ref.hat]?.findings?.[ref.finding_index]
      : null;
    return {
      hat: ref.hat,
      finding_index: ref.finding_index,
      finding: finding,
      usage_instruction: ref.usage_instruction,
    };
  });
}

function routeCrossHatInsights(blueprint, stepName, researchData) {
  return (blueprint.evidence_routing.cross_hat_insights_used || [])
    .filter(x => x.target_beat === stepName)
    .map(x => ({
      insight: researchData.cross_hat_insights[x.insight_index],
      usage_instruction: x.usage_instruction,
    }));
}
```

### Step Agent Output Schema

All step agents (Steps 1-6) return the same shape. The Visual Director returns a different shape.

```javascript
const StepAgentOutput = z.object({
  reasoning: z.string().describe('Which technique, which evidence, how this serves the blueprint. 2-4 sentences.'),
  voiceover: z.string().describe('The beat voiceover text with [BEAT] markers.'),
  text_overlay: z.string().describe('On-screen text complementing (not duplicating) voiceover.'),
  information_gap_state: z.enum(['opened', 'preserved', 'widened', 'stretched', 'closed', 'reframed']),
  gap_description: z.string().describe('Current state of the information gap after this beat.'),
  tension_level: z.number().min(1).max(10),
});

const VisualDirectorBeatOutput = z.object({
  visual_prompts: z.array(z.object({
    prompt: z.string(),
    camera_motion: z.string(),
    duration_hint_seconds: z.number(),
    character_ids: z.array(z.string()).default([]),
  })),
  sfx_cues: z.array(z.string()).default([]),
  transition_out: z.string().default('cut'),
  music_event: z.string().optional(),
});

const VisualDirectorOutput = z.object({
  title: z.string(),
  description: z.string(),
  hashtags: z.array(z.string()),
  visual_style: z.string(),
  character_references: z.array(z.object({
    id: z.string(),
    description: z.string(),
    role: z.string(),
  })),
  music: z.object({
    style: z.string(),
    bpm_range: z.string(),
    energy_curve: z.string(),
    key_moments: z.array(z.object({
      timestamp: z.string(),
      event: z.string(),
    })),
  }),
  thumbnail_direction: z.object({
    concept: z.string(),
    primary_subject: z.string(),
    emotion: z.string(),
    text_overlay_suggestion: z.string(),
    source_beat: z.string(),
    expectation_set: z.string(),
    first_3s_validation: z.string(),
  }),
  loop_note: z.string(),
  beats: z.array(VisualDirectorBeatOutput),
});
```

### The `runStepAgent` Function

The central dispatch function that runs any step agent with the correct system/user prompt pair:

```javascript
async function runStepAgent(stepName, params, client) {
  const model = STEP_MODELS[stepName] || 'claude-sonnet-4-6';
  const systemPrompt = buildStepSystemPrompt(stepName, params);
  const userPrompt = buildStepUserPrompt(stepName, params);
  
  // If previous gate failures exist, append correction section to user prompt
  const fullUserPrompt = params._previousGateFailures
    ? `${userPrompt}\n\n${params._previousGateFailures}`
    : userPrompt;
  
  const response = await client.messages.create({
    model,
    max_tokens: 2048,
    system: systemPrompt,
    messages: [{ role: 'user', content: fullUserPrompt }],
    // Force JSON output matching StepAgentOutput schema
    ...(stepName === 'visual_director'
      ? { tools: [{ name: 'visual_direction', input_schema: zodToJsonSchema(VisualDirectorOutput) }], tool_choice: { type: 'tool', name: 'visual_direction' } }
      : { tools: [{ name: 'write_beat', input_schema: zodToJsonSchema(StepAgentOutput) }], tool_choice: { type: 'tool', name: 'write_beat' } }
    ),
  });
  
  // Extract structured output from tool_use block
  const toolUse = response.content.find(c => c.type === 'tool_use');
  return toolUse.input;
}
```

### Branch Parameter Builders

Helper functions for the matrix path. Each builds the params object for `runStepAgent`:

```javascript
function buildContextParams(winner, variantIndex) {
  const variance = BRANCH_VARIANCE.context[`variant_${variantIndex}`];
  return {
    ...winner,
    routedEvidence: routeEvidenceToStep(winner.blueprint, 'context', winner.researchData),
    beatEmotion: winner.blueprint.beat_emotions.find(b => b.beat === 'context'),
    previousSteps: { hook: winner.hook },
    temperature: variance.temperature,
    _instruction_suffix: variance.instruction_suffix,
  };
}

function buildEsc1Params(branch) {
  return {
    ...branch,
    routedEvidence: routeEvidenceToStep(branch.blueprint, 'escalation_1', branch.researchData),
    crossHatInsights: routeCrossHatInsights(branch.blueprint, 'escalation_1', branch.researchData),
    beatEmotion: branch.blueprint.beat_emotions.find(b => b.beat === 'escalation_1'),
    previousSteps: { hook: branch.hook, context: branch.context },
  };
}

function buildEsc2Params(branch) {
  return {
    ...branch,
    routedEvidence: routeEvidenceToStep(branch.blueprint, 'escalation_2', branch.researchData),
    crossHatInsights: routeCrossHatInsights(branch.blueprint, 'escalation_2', branch.researchData),
    beatEmotion: branch.blueprint.beat_emotions.find(b => b.beat === 'escalation_2'),
    previousSteps: { hook: branch.hook, context: branch.context, escalation_1: branch.escalation_1 },
  };
}

function buildClimaxParams(branch) {
  return {
    ...branch,
    routedEvidence: routeEvidenceToStep(branch.blueprint, 'climax', branch.researchData),
    beatEmotion: branch.blueprint.beat_emotions.find(b => b.beat === 'climax'),
    previousSteps: { hook: branch.hook, context: branch.context, escalation_1: branch.escalation_1, escalation_2: branch.escalation_2 },
  };
}

function buildKickerParams(branch) {
  return {
    ...branch,
    routedEvidence: routeEvidenceToStep(branch.blueprint, 'kicker', branch.researchData),
    beatEmotion: branch.blueprint.beat_emotions.find(b => b.beat === 'kicker'),
    previousSteps: { hook: branch.hook, context: branch.context, escalation_1: branch.escalation_1, escalation_2: branch.escalation_2, climax: branch.climax },
  };
}
```

### The Chain Runner

```javascript
async function generateStepwiseScript(params) {
  const {
    topic, niche, keys, userId, userEmail,
    deBonoHat, schwartzStage, emotionalDriver,
    sophisticationStage,
    researchData,        // Full AudienceResearchOutput
    brandMode, brandProfile,
    targetDurationSeconds,
  } = params;
  
  const client = new Anthropic({ apiKey: keys.anthropicKey });
  
  // ── STEP 0: ARC ARCHITECT ──
  const blueprint = await runArcArchitect({
    topic, niche, deBonoHat, schwartzStage, emotionalDriver,
    sophisticationStage, researchData, brandMode, targetDurationSeconds,
  }, client);
  validateBlueprint(blueprint, researchData);
  
  // ── STEP 1-6: SPECIALIST CHAIN ──
  // Beat list is dynamic — standard 6 for shorts, 8/10-12 for longer formats
  const steps = getBeatsForDuration(targetDurationSeconds || 60);
  const accumulated = {};
  
  for (const step of steps) {
    const routedEvidence = routeEvidenceToStep(blueprint, step, researchData);
    const crossHatInsights = routeCrossHatInsights(blueprint, step, researchData);
    const beatEmotion = blueprint.beat_emotions.find(b => b.beat === step);
    
    accumulated[step] = await runStepAgent(step, {
      topic, niche, deBonoHat, schwartzStage, emotionalDriver,
      blueprint,
      routedEvidence,
      crossHatInsights,
      beatEmotion,
      previousSteps: accumulated,
      brandMode,
    }, client);
    
    const prevStep = steps[steps.indexOf(step) - 1];
    accumulated[step] = await validateOrRetry(
      step, accumulated[step], accumulated[prevStep] || null, params, client
    );
  }
  
  // ── STEP 7: VISUAL DIRECTOR ──
  const visualDirectorOutput = await runVisualDirector({
    accumulated,
    blueprint,
    emotionalDriver,
    designLanguage: params.designLanguage,
    brandMode,
    brandProfile,
    niche,
  }, client);
  
  return assembleProductionPackage(accumulated, visualDirectorOutput, blueprint, { ...params, beatSteps: steps });
}
```

### Model Selection

```javascript
const STEP_MODELS = {
  arc_architect:  'claude-opus-4-7',    // Full arc design — needs maximum reasoning
  hook:           'claude-opus-4-7',    // Most critical beat — maximum creativity
  context:        'claude-sonnet-4-6',  // Grounding is more mechanical
  escalation_1:   'claude-opus-4-7',    // New variable needs creative reasoning  
  escalation_2:   'claude-sonnet-4-6',  // Scale shift is systematic (data-driven)
  climax:         'claude-opus-4-7',    // Peak revelation — maximum capability
  kicker:         'claude-opus-4-7',    // Reframe is pure creative distillation
};
```

---

## 7. The Visual Director Agent (Step 7)

### The Problem

Steps 1-6 produce voiceover + text_overlay per beat. But the `ProductionPackage` schema requires much more per beat: `visual_prompts[]` (each with cinematic prompt, camera_motion, duration_hint), `sfx_cues[]`, `kinetic_sfx[]`, `transition_out`, `music_event`, `animation_effect`. Plus package-level fields: `title`, `description`, `hashtags`, `visual_style`, `character_references[]`, `music{}`, `thumbnail_direction{}`, `loop_note`, `narration_full`, `total_word_count`.

Adding visual/SFX/music output to every step agent would split attention between writing and visual direction — the exact problem the stepwise architecture exists to solve. Instead: a dedicated VISUAL DIRECTOR agent runs after all voiceover is assembled.

### Architecture

```
Steps 0-6 (voiceover chain)
         │
         ▼
   Assembled Script
   (6 voiceover beats + text overlays + blueprint)
         │
         ▼
┌─────────────────────────────────────┐
│  STEP 7: VISUAL DIRECTOR           │
│                                      │
│  Receives:                          │
│  • Complete voiceover (all 6 beats) │
│  • Arc blueprint (emotional arc)    │
│  • Emotional driver (visual_approach)│
│  • Design language                  │
│  • Brand profile (if brand mode)    │
│  • Sound grammar reference          │
│  • Visual grammar reference         │
│                                      │
│  Produces:                          │
│  • visual_prompts[] per beat        │
│  • sfx_cues[] per beat              │
│  • music{} (global)                 │
│  • character_references[]           │
│  • thumbnail_direction{}            │
│  • visual_style (global)            │
│  • title, description, hashtags     │
│  • transitions per beat             │
│  • loop_note                        │
└─────────────────────────────────────┘
```

### System Prompt

```
You are a VISUAL DIRECTOR. You receive a complete voiced script (6 beats of voiceover) and produce all non-voiceover elements of the production package: visual prompts, sound design, music direction, character references, thumbnail, and metadata.

You are NOT rewriting voiceover. The voiceover is LOCKED. Your job is to build the visual and sonic world around it.

═══ VISUAL GRAMMAR (injected from visualGrammar.js) ═══

{visual_grammar_section}

PROMPT ANATOMY (strict order):
1. Subject — who/what, centered in frame
2. Action/State — what they're doing or the mood of the scene
3. Setting — where, grounded in specific environment
4. Lighting — direction, quality, colour temperature
5. Composition + Texture — framing, depth, material surfaces

MULTI-SHOT COVERAGE PATTERNS:
- Master-Coverage-Detail: wide establishing → mid activity → close-up reveal
- Intensification: each shot tighter than the last (fear/injustice drivers)
- Reverse-Intensification: starts tight, pulls back to reveal scale (wonder)
- Establish-and-Insert: alternating wide context + tight detail

CHARACTER CONSISTENCY:
Every recurring character gets a CharacterReference with precise physical details.
These descriptions are injected into EVERY visual prompt featuring that character.
Maintain visual consistency across all beats.

═══ SOUND GRAMMAR (injected from soundGrammar.js) ═══

{sound_grammar_section}

THREE LAYERS + THE WEAPON:
1. VOICE — Layer 1 (always top of the mix). Non-negotiable clarity.
2. SFX — Layer 2. Punctuation, atmosphere, literal. Video mode: 1-2 per beat.
3. MUSIC — Layer 3. Emotional spine, dynamic range.
4. SILENCE — The weapon. Louder than any sound. Deploy at climax [BEAT] pauses.

MUSIC ARCHITECTURE:
- style: genre/mood descriptor
- bpm_range: matches emotional driver rhythm
- energy_curve: how intensity changes (matches blueprint.rhythm_arc)
- key_moments: timestamp + music event pairs

MUSIC EVENTS: dropout (silence before reveal), riser (building tension),
bass_drop (impact), texture_change (new section), sfx_bridge (SFX replaces music).

═══ EMOTIONAL DRIVER VISUAL APPROACH ═══

{driver.visual_approach}

This is the cinematic DNA of the piece. Every visual prompt must embody this approach.

═══ BEAT ENERGY MODIFIERS ═══

HOOK:     Maximum contrast. Immediate visual engagement. The image GRABS.
CONTEXT:  Grounding. Familiar world. Establish normalcy that the crisis violates.
ESC 1:    First disruption. The visual world shifts. Something is wrong.
ESC 2:    Scale shift. Wide shots. Data visualised. Systemic framing.
CLIMAX:   Peak intensity. Tight close-ups. Staccato visual rhythm.
KICKER:   Stillness. One image. Holds. The visual equivalent of a whisper.

═══ VISUAL-TO-NARRATION SYNC ═══

Each visual prompt must depict EXACTLY what the voiceover says at that moment.
If the voiceover says "$45,000 personal liability" — the visual prompt shows
a courtroom document, a settlement notice, hands on a legal filing.
NOT: a generic "stressed businessman" or "worried person."

═══ DESIGN LANGUAGE ═══

{design_language_brief}

═══ OUTPUT ═══

Produce the complete non-voiceover production package fields:
- visual_prompts[] per beat (1-8 per beat, each with prompt, camera_motion, duration_hint_seconds, character_ids[])
- sfx_cues[] per beat (1-2 per beat in video mode)
- transition_out per beat
- music_event per beat (optional)
- music{} (global: style, bpm_range, energy_curve, key_moments[])
- character_references[] (with id, description, role)
- visual_style (1-2 sentence global aesthetic)
- thumbnail_direction{} (concept, primary_subject, emotion, text_overlay_suggestion, source_beat, expectation_set, first_3s_validation)
- title (under 60 chars, maximum curiosity)
- description (1-2 sentences, YouTube/TikTok)
- hashtags[] (5-10)
- loop_note (how ending connects to beginning)
```

### Model Selection

```javascript
STEP_MODELS.visual_director = 'claude-opus-4-7';  // Full creative direction needs maximum capability
```

### How assembleProductionPackage() Works

```javascript
// BEAT_STEPS is determined by target duration — see getBeatsForDuration() in Section 12
const DEFAULT_BEAT_STEPS = ['hook', 'context', 'escalation_1', 'escalation_2', 'climax', 'kicker'];

function assembleProductionPackage(accumulated, visualDirectorOutput, blueprint, params) {
  // Use the beat list from the blueprint or fall back to standard 6
  const beatSteps = params.beatSteps || DEFAULT_BEAT_STEPS;
  
  return {
    // From visual director
    title: visualDirectorOutput.title,
    description: visualDirectorOutput.description,
    hashtags: visualDirectorOutput.hashtags,
    visual_mode: params.visualMode || 'video',
    visual_style: visualDirectorOutput.visual_style,
    character_references: visualDirectorOutput.character_references,
    music: visualDirectorOutput.music,
    thumbnail_direction: visualDirectorOutput.thumbnail_direction,
    loop_note: visualDirectorOutput.loop_note,
    
    // Merged: voiceover from step agents + visuals from director
    // Visual Director output has a parallel beats[] array keyed by index
    beats: beatSteps.map((step, i) => ({
      beat_type: step,
      voiceover: accumulated[step].voiceover,
      visual_prompts: visualDirectorOutput.beats[i].visual_prompts,
      text_overlay: accumulated[step].text_overlay,
      sfx_cues: visualDirectorOutput.beats[i].sfx_cues,
      transition_out: visualDirectorOutput.beats[i].transition_out,
      music_event: visualDirectorOutput.beats[i].music_event || '',
    })),
    
    // Computed
    narration_full: beatSteps.map(s => accumulated[s].voiceover).join(' '),
    total_word_count: beatSteps.reduce((sum, s) => 
      sum + accumulated[s].voiceover.split(/\s+/).length, 0),
    
    // Metadata
    _stepwise_metadata: {
      blueprint,
      beat_count: beatSteps.length,
      per_step_gate_results: beatSteps.map(s => accumulated[s]._gate_result),
      evidence_routing_used: blueprint.evidence_routing,
    },
  };
}
```

---

## 8. Per-Step Quality Gates & Retry Mechanism

### Gate Composition Per Step

Each step agent's output is validated by a specific combination of gates from `qualityGates.js`. Different steps have different concerns.

```javascript
const STEP_QUALITY_GATES = {
  arc_architect: {
    validators: [validateBlueprint],  // Custom — defined in spec Section 3
    max_retries: 2,
  },
  
  hook: {
    validators: [
      (text) => validateSentenceDiscipline(text, { maxWords: 15 }),
      validateBannedPhrases,
      // Hook-specific: check if voiceover starts with a banned opener
      // (validateBannedOpeners doesn't exist — validateKicker checks openers for kickers,
      //  so we inline the check here using BANNED_OPENERS from craftRules.js)
      (text) => {
        const lower = text.toLowerCase().trim();
        const violations = [];
        for (const opener of BANNED_OPENERS) {
          if (lower.startsWith(opener.toLowerCase())) {
            violations.push({ type: 'banned_opener', severity: 'critical', message: `Hook starts with banned opener: "${opener}"`, match: opener });
          }
        }
        return violations;
      },
      validateHedging,
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        // Hook must be 1-3 sentences
        const sentences = output.voiceover.split(/[.!?]+/).filter(s => s.trim());
        if (sentences.length > 3) return [{ severity: 'critical', msg: `Hook is ${sentences.length} sentences (max 3)` }];
        return [];
      },
      (output) => {
        // Must have opened an information gap
        if (output.information_gap_state !== 'opened') return [{ severity: 'critical', msg: 'Hook did not open information gap' }];
        return [];
      },
    ],
    max_retries: 2,
  },
  
  context: {
    validators: [
      (text) => validateSentenceDiscipline(text, { maxWords: 15 }),
      validateBannedPhrases,
      validateHedging,
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        // Context must preserve the gap, not close it
        if (output.information_gap_state === 'closed') return [{ severity: 'critical', msg: 'Context closed the gap prematurely' }];
        return [];
      },
      (output) => {
        // Must be 2-4 sentences
        const sentences = output.voiceover.split(/[.!?]+/).filter(s => s.trim());
        if (sentences.length > 4) return [{ severity: 'warning', msg: `Context is ${sentences.length} sentences (target 2-4)` }];
        return [];
      },
      (output) => {
        // Abstract noun check — every sentence should have a number, proper noun, or sensory detail
        const sentences = output.voiceover.split(/[.!?]+/).filter(s => s.trim());
        const abstract = sentences.filter(s => !/\d|[A-Z][a-z]{2,}/.test(s));
        if (abstract.length > 0) return [{ severity: 'warning', msg: `${abstract.length} sentence(s) lack specific anchors (number/proper noun/sensory detail)` }];
        return [];
      },
    ],
    max_retries: 1,
  },
  
  escalation_1: {
    validators: [
      (text) => validateSentenceDiscipline(text, { maxWords: 15 }),
      validateBannedPhrases,
      validateHedging,
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        if (output.information_gap_state !== 'widened') return [{ severity: 'warning', msg: 'Esc1 should widen the gap' }];
        return [];
      },
      (output, prev) => {
        if (output.tension_level <= prev.tension_level) return [{ severity: 'warning', msg: `Esc1 tension (${output.tension_level}) should exceed context (${prev.tension_level})` }];
        return [];
      },
    ],
    max_retries: 1,
  },
  
  escalation_2: {
    validators: [
      (text) => validateSentenceDiscipline(text, { maxWords: 15 }),
      validateBannedPhrases,
      validateHedging,
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        if (output.information_gap_state !== 'stretched') return [{ severity: 'warning', msg: 'Esc2 should stretch the gap to breaking' }];
        return [];
      },
      (output) => {
        if (output.tension_level < 8) return [{ severity: 'warning', msg: `Esc2 tension should be 8+ (got ${output.tension_level})` }];
        return [];
      },
    ],
    max_retries: 1,
  },
  
  climax: {
    validators: [
      (text) => validateSentenceDiscipline(text, { maxWords: 15 }),
      validateBannedPhrases,
      validateHedging,
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        if (output.information_gap_state !== 'closed') return [{ severity: 'critical', msg: 'Climax must close the information gap' }];
        return [];
      },
      (output) => {
        if (output.tension_level < 9) return [{ severity: 'warning', msg: `Climax tension should be 9-10 (got ${output.tension_level})` }];
        return [];
      },
      (output) => {
        // Must have at least 2 [BEAT] markers
        const beatCount = (output.voiceover.match(/\[BEAT\]/g) || []).length;
        if (beatCount < 2) return [{ severity: 'warning', msg: `Climax has ${beatCount} [BEAT] markers (minimum 2)` }];
        return [];
      },
    ],
    max_retries: 2,
  },
  
  kicker: {
    validators: [
      (text) => validateKicker(text),
      (text, params) => params.brandMode ? validateBrandMode(text, params.brandName) : [],
    ],
    custom: [
      (output) => {
        // Must be exactly 1 sentence
        const sentences = output.voiceover.split(/[.!?]+/).filter(s => s.trim());
        if (sentences.length > 1) return [{ severity: 'critical', msg: `Kicker is ${sentences.length} sentences (must be 1)` }];
        return [];
      },
      (output) => {
        // Must be under 15 words
        const words = output.voiceover.split(/\s+/).length;
        if (words > 15) return [{ severity: 'critical', msg: `Kicker is ${words} words (max 15)` }];
        return [];
      },
    ],
    max_retries: 2,
  },
  
  visual_director: {
    validators: [],  // Visual output validated differently
    custom: [
      (output) => {
        // Every beat must have at least 1 visual prompt
        const violations = [];
        for (const beat of output.beats) {
          if (!beat.visual_prompts?.length) violations.push({ severity: 'critical', msg: `Beat missing visual prompts` });
        }
        return violations;
      },
      (output) => {
        if (!output.thumbnail_direction?.concept) return [{ severity: 'warning', msg: 'Missing thumbnail direction' }];
        return [];
      },
    ],
    max_retries: 1,
  },
};
```

### The `runStepGate` Function

Composes the per-step validators and custom checks into a single violation list:

```javascript
function runStepGate(stepName, output, prevOutput, params) {
  const gateConfig = STEP_QUALITY_GATES[stepName];
  if (!gateConfig) return [];
  
  const violations = [];
  
  // Run text-level validators (each returns an array of violations)
  for (const validator of (gateConfig.validators || [])) {
    const result = validator(output.voiceover || '', params);
    if (Array.isArray(result)) violations.push(...result);
  }
  
  // Run custom output-level checks
  for (const check of (gateConfig.custom || [])) {
    const result = check(output, prevOutput, params);
    if (Array.isArray(result)) violations.push(...result);
  }
  
  return violations;
}
```

### The Retry Mechanism (from gateRetry.js)

When a step fails its quality gate, the step is re-run with correction instructions injected:

```javascript
async function validateOrRetry(step, output, prevOutput, params, client) {
  const gateConfig = STEP_QUALITY_GATES[step];
  let attempt = 0;
  let currentOutput = output;
  const gateFailures = [];
  
  while (attempt <= gateConfig.max_retries) {
    const violations = runStepGate(step, currentOutput, prevOutput, params);
    const critical = violations.filter(v => v.severity === 'critical');
    
    if (critical.length === 0) {
      currentOutput._gate_result = { passed: true, violations, attempt };
      return currentOutput;
    }
    
    // Build correction section from failures (pattern from gateRetry.js)
    gateFailures.push({ attempt, violations: critical });
    const correctionSection = buildGateCorrectionSection(gateFailures);
    
    // Re-run the step with correction instructions appended
    currentOutput = await runStepAgent(step, {
      ...params,
      _previousGateFailures: correctionSection,
    }, client);
    
    attempt++;
  }
  
  // Max retries exceeded — return with violations attached
  currentOutput._gate_result = { passed: false, violations: runStepGate(step, currentOutput, prevOutput, params), attempt };
  return currentOutput;
}

function buildGateCorrectionSection(failures) {
  return `
═══ QUALITY GATE CORRECTION — PREVIOUS ATTEMPTS FAILED ═══

${failures.map(f => `Attempt ${f.attempt + 1}:
${f.violations.map(v => `- [${v.severity}] ${v.msg}`).join('\n')}`).join('\n\n')}

Fix ALL critical violations. Do not repeat the same mistakes. The voiceover you write must pass the quality gate.
`;
}
```

---

## 9. Narrative Theory Injections

Every step agent receives narrative theory via `buildNarrativeTheorySection()` from `narrativeTheory.js`. The following critical theory components must be injected into step agent system prompts.

### Mini-Arc (Fractal Principle)

From `narrativeTheory.js ARC_TYPES.mini_arc`. Injected into ALL step agents (Steps 1-6):

```
═══ MINI-ARC — THE FRACTAL RULE ═══

The Fichtean Curve is the macro shape. The Mini-Arc is the fractal.
Inside YOUR beat there must be a smaller arc — a micro-hook, a micro-tension,
a micro-payoff. A piece whose big arc rises beautifully but whose beat-level
arcs are flat will feel boring despite strong structure.

SENTENCE LEVEL:
Every sentence opens and closes a tiny loop. The opening clause creates a small
expectation; the rest subverts, deepens, or fulfils it.

FLAT: "Ellie ran a small fitness brand and her customer acquisition cost was too high."
MINI-ARC: "Ellie ran a four-person fitness brand. Her CAC had been climbing for eight months. Nothing in the reports explained it."

Three sentences, three mini-arcs. Each opens a question the next partially
answers and partially deepens. The reader cannot stop at any sentence boundary.

PARAGRAPH / BEAT LEVEL:
Your beat has its own hook (first line pulls), escalation (middle deepens),
and micro-kicker (last line lands). If you can remove the final line without
losing anything, the beat has no mini-arc.

TEST: Read your beat. Does the last sentence land harder than the first?
If yes → mini-arc works. If no → the beat is flat. Rewrite.
```

### The Gap (Brand Mode — Bem's Self-Perception Theory)

From `narrativeTheory.js PULL_MECHANISMS.the_gap`. Injected into Arc Architect + Kicker Agent when `brandMode=true`:

```
═══ THE GAP — BRAND CONTENT'S SECRET WEAPON ═══

Composite mechanism: Zeigarnik (open loop persistence) + Loewenstein (curiosity
discomfort) + Bem's Self-Perception Theory (1972): people infer their attitudes
from observing their own behaviour and its context.

Brand content creates a problem the viewer now feels urgently but has NO solution
for — and then REFUSES to offer one. The viewer carries the unresolved tension
past the end of the video, looks at who published it, and infers the solution
themselves. Because THEY made the inference, they own it. Ownership creates
stronger brand association than any CTA.

TEST: If the SCRIPT closes the gap, it is an ad. If the VIEWER closes the gap
themselves, it is brand content.

FIVE WRITER RULES FOR THE GAP:
1. Brand name appears ZERO times in the content.
2. No sentence nudges toward the solution category — not even obliquely.
3. The narrative loop resolves (the story has an ending). The PROBLEM loop
   stays open (the viewer still has the problem).
4. The kicker is a CHOICE, not an instruction. The viewer decides what to do.
5. The channel identity must match the solution space — the brand's expertise
   is implicit through the quality and depth of domain knowledge shown.

FAILURE MODES:
- "Subtle" CTA ("if you're looking for help...") — kills The Gap instantly.
- Solution hinting ("there are tools that...") — the viewer stops inferring.
- Brand name in closing frame text — breaks the mechanism.
- Too-helpful kicker that points toward next steps — the open loop collapses.
```

### Loewenstein's Five Triggers

From `narrativeTheory.js PULL_MECHANISMS.information_gap.the_five_triggers`. Injected into Arc Architect + Hook Agent:

```
═══ LOEWENSTEIN'S FIVE CURIOSITY TRIGGERS ═══

Each trigger opens the gap differently. Match your hook technique to the trigger:

1. QUESTION WITHOUT ANSWER — "Why are fingerprints unique — even for identical twins?"
2. UNRESOLVED SEQUENCE — A series where the next step is withheld.
3. VIOLATED EXPECTATION — A fact that shouldn't be true. (→ Paradox/Contradiction hooks)
4. KNOWLEDGE OTHERS HAVE — "The number every senior PM has memorised."
   (→ Information Gap/Specificity Signal hooks)
5. FORGOTTEN KNOWLEDGE — Something the viewer once knew but has lost.
   (→ Confession hooks)
```

### Hook Technique × Hat Pairings

From `narrativeTheory.js HOOK_TECHNIQUES[].pairs_best_with`. Injected into Arc Architect for validation:

```
═══ HOOK TECHNIQUE × HAT AFFINITY ═══

Each hook technique works best with evidence from specific DeBono hats:

PARADOX        → Green Hat (contrarian insight) or White Hat (data that contradicts belief)
CONTRADICTION  → Green Hat (observation that shatters practice) or Black Hat (failure that shouldn't happen)
INFORMATION GAP → Green Hat, White Hat, or Blue Hat (decision-stage knowledge)
SPECIFICITY SIGNAL → White Hat (precise data) or Black Hat (specific failure case)
CONFESSION     → Red Hat (audience's own voice) or Green Hat (insider contrarian view)

When routing evidence to the hook, the architect should validate that the chosen
hook technique matches the hat of the routed evidence.
```

### [BEAT] Protocol

From `narrativeTheory.js BEAT_PROTOCOL`. Injected into ALL step agents:

```
═══ BEAT PROTOCOL — TWO MEANINGS ═══

"Beat" is used two ways. Do not confuse them.

1. STRUCTURAL BEATS — the named units (hook, context, escalation_1, etc.).
   They are the SKELETON. Each has its own voiceover, visual prompt, SFX.

2. [BEAT] PAUSE MARKERS — the literal token [BEAT] inside voiceover text.
   Controls TTS pause timing (~0.8s pause). A RHYTHM tool, not a structure tool.

WHERE [BEAT] EARNS ITS PLACE:
- After the hook sentence — let the paradox or gap land.
- Between climax revelations — each revelation needs its own landing.
- Before a reveal — anticipation IS the payoff.
- After a shocking statement — silence multiplies impact.
- Before the final kicker line.
- At least 2 [BEAT] pauses in the climax. Non-negotiable.

FAILURE MODES:
- [BEAT] between every sentence — rhythm flattens to monotone.
- Skipping [BEAT] in the climax — revelations compress, each getting less weight.
- Using [BEAT] where a period would do — [BEAT] is a LONGER pause. Earn it.
```

---

## 10. Driver, Hat & Awareness Fields

### Missing Driver Fields

The Arc Architect system prompt must inject ALL driver fields, not just tension_mechanic and pacing_note:

```javascript
// Current (incomplete):
// TENSION MECHANIC: {driver.tension_mechanic}
// SENTENCE RHYTHM: {driver.pacing_note}
// FAILURE MODES: {driver.failure_modes}

// Required (complete):
function buildFullDriverInjection(driver) {
  return `═══ EMOTIONAL DRIVER: ${driver.name} ═══

DESCRIPTION: ${driver.description}

TENSION MECHANIC:
${driver.tension_mechanic}

SCRIPT INSTRUCTION (primary writing directive):
${driver.script_instruction}

SENTENCE RHYTHM (${driver.sentence_rhythm}):
${driver.pacing_note}

VISUAL APPROACH (injected into Visual Director):
${driver.visual_approach}

FAILURE MODES:
${driver.failure_modes.map(f => `- ${f}`).join('\n')}

HAT AFFINITY: pairs well with ${driver.pairs_well_with_hat.join(', ')} hats
AWARENESS AFFINITY: pairs well with ${driver.pairs_well_with_awareness.join(', ')} stages
`;
}
```

### HAT_AWARENESS_MATRIX Validation

The Arc Architect must receive the full 30-cell compatibility matrix and validate pairings:

```javascript
// Inject into Arc Architect system prompt via buildHatAwarenessMatrixSection()
// The matrix contains weight (0-5) and rationale for every hat × awareness pair

// Add to Step 0 quality gate:
function validatePairing(deBonoHat, schwartzStage) {
  // validateHatAwarenessPairing returns { ok, weight, alternatives: [{hatKey, weight, rationale}], refusal_message }
  const result = validateHatAwarenessPairing(deBonoHat, schwartzStage);
  if (!result.ok) {
    const altStr = result.alternatives.map(a => `${a.hatKey} (weight ${a.weight})`).join(', ');
    return [{
      severity: 'critical',
      msg: `Hat×Awareness pairing ${deBonoHat}×${schwartzStage} has weight ${result.weight}/5: ${result.refusal_message}. Alternatives: ${altStr}`,
    }];
  }
  return [];
}
```

### Per-Hat Content Patterns

Each DeBono hat has a `content_pattern` defining the canonical narrative shape when that hat leads:

```
WHITE HAT content_pattern:  Cold opener with a number. Escalation stacks additional data.
                            Kicker reframes what the data means for them personally.

RED HAT content_pattern:    Hook is a feeling-in-their-words. Escalation stacks specific
                            moments when the feeling hits. Kicker names the feeling for
                            the first time in a way that validates it.

BLACK HAT content_pattern:  Hook is a specific cost or consequence already paid. Escalation
                            shows how the failure unfolded step by step. Kicker transforms
                            the wound into awareness.

YELLOW HAT content_pattern: Hook is a sensory fragment of the destination.
                            Escalation shows the small daily shifts. Kicker places the viewer
                            inside the destination without lecturing.

GREEN HAT content_pattern:  Hook is the contrarian claim stated flatly. Escalation is
                            evidence stacking. Climax is the reframe that makes the whole
                            problem look different. Kicker gives the viewer the new frame
                            in one quotable line.

BLUE HAT content_pattern:   Hook names the decision-process friction. Escalation walks
                            through stakeholder perspectives. Kicker gives the viewer
                            a specific move that unblocks their path.
```

These patterns inform the Arc Architect's evidence routing — the hat's content_pattern should align with how routed evidence flows through beats.

### Controlled Emotion Vocabulary

The existing `emotionalArcPlanner.js` uses a controlled vocabulary of 28 emotions in 7 families. The Arc Architect's `beat_emotions[].target_emotion` should draw from this vocabulary for consistency. These are the EXACT emotions from the source:

```
FEAR FAMILY:       unease, dread, fear, horror, panic
ANGER FAMILY:      indignation, outrage, disgust, contempt
SADNESS FAMILY:    concern, melancholy, grief, resignation
WONDER FAMILY:     curiosity, surprise, shock, awe, wonder
CONNECTION FAMILY: recognition, empathy, tenderness, resolve
COGNITIVE FAMILY:  doubt, confusion, realization, vindication
NEUTRAL ANCHORS:   calm, focus
```

### Evidence Tag Matching

The research engine's per-hat findings have typed tags that inform routing:

```
RedFinding.emotion_tags:  overwhelm | paralysis | inadequacy | betrayal | anxiety |
                          exhaustion | FOMO | skepticism | hope | resignation |
                          anger | isolation | urgency

BlackFinding.objection_tags: price_too_high | tried_before_burned | dont_trust_ai |
                             cant_prove_roi | too_busy_to_onboard | need_internal_approval |
                             already_have_agency | diy_with_tools | privacy_concern |
                             quality_concern | lock_in_fear | timing_not_right

BlueFinding.decision_stage: discovery | evaluation | approval | objection_handling |
                            decision | post_decision_review
```

The Arc Architect should match `RedFinding.emotion_tags` to beat target emotions (e.g., route a "betrayal"-tagged finding to a beat targeting "betrayal" emotion). Match `BlueFinding.decision_stage` to beat position (route "discovery" to context, "decision" to climax).

---

## 11. Post-Assembly Pipeline

After the stepwise chain (Steps 0-7) produces the full ProductionPackage, the existing multi-pass pipeline from `multiPassWriter.js` runs additional passes. Each pass is toggleable.

### Pass Sequence

```
Stepwise Chain Output (Steps 0-7)
         │
         ▼
┌─────────────────────────────────────┐
│  POST-ASSEMBLY PASSES               │
│  (all optional, all toggleable)     │
│                                      │
│  8. CRITIQUE (Sonnet)               │
│     → CritiqueOutput: needs_revision,│
│       weakest_beats[], preserve[]    │
│                                      │
│  9. REVISE (Opus) — if critique says │
│     → Rewrites specific beats per    │
│       critique instructions          │
│                                      │
│  10. POLISH (Sonnet per beat)        │
│      → Sentence-level tightening:    │
│        filler removal, sentence      │
│        breaking, semicolon fix,      │
│        wordy phrase tightening       │
│                                      │
│  11. VIRALITY THESIS (Sonnet)        │
│      → Explains WHY script works.    │
│        virality_thesis, auto_fixes[],│
│        risk_flags[], shareability    │
│                                      │
│  12. SENSORY VALIDATOR (no LLM)      │
│      → Deterministic scan: does each │
│        beat have sensory markers?    │
│        (audio, visual, tactile,      │
│         numbers, dates, dollars)     │
│                                      │
│  13. VOICE PASS (if voice fingerprint│
│      exists) → Transforms script to  │
│      match brand's voice fingerprint │
│                                      │
│  14. PATTERN LEARNING (no LLM)       │
│      → Captures structural pattern   │
│        for future reference          │
└─────────────────────────────────────┘
```

### Why Fewer Issues Expected

The stepwise chain should produce cleaner output than single-shot because:

- Each beat was quality-gated independently (sentence discipline, banned phrases, hedging)
- Evidence was routed deliberately (not self-selected from a dump)
- Emotional arc was planned (not improvised)
- Mini-arc discipline was enforced per-beat

The critique/revise cycle should catch fewer structural issues and focus on fine-grained polish.

### Pass Toggle Configuration

```javascript
const STEPWISE_POST_PASSES = {
  runCritique:        true,   // Recommended — catches cross-beat coherence issues
  runRevise:          true,   // Only if critique finds issues
  runPolish:          true,   // Always — sentence-level tightening is always valuable
  runThesis:          false,  // Optional — virality thesis is informational
  runSensory:         true,   // Always — deterministic, no cost
  runVoice:           true,   // If voice fingerprint exists
  runPatternLearning: true,   // Always — no cost, builds pattern library
  
  // These are REPLACED by the stepwise chain:
  runResearch:        false,  // Research is an input, not a pass
  runArc:             false,  // Arc Architect replaces emotionalArcPlanner
  runVisualLanguage:  false,  // Visual Director replaces this
  runOutlierAnalysis: false,  // Consider re-enabling for niche benchmarking
};
```

---

## 12. Additional System References

### Sound Grammar

`soundGrammar.js` exports `buildSoundGrammarSection({ tier })` at three tiers:
- `'full'` — all sections (for Visual Director)
- `'compact'` — layers + mix hierarchy + [BEAT] alignment + music events
- Not applicable to step agents (they produce voiceover only)

The Visual Director receives the full sound grammar. Step agents do NOT — they produce voiceover with [BEAT] markers, and the Visual Director adds the sonic layer.

### Visual Grammar

`visualGrammar.js` exports `buildVisualGrammarSection({ format })` at three tiers:
- `'full'` — all sections (for Visual Director)
- `'compact'` — prompt anatomy + multi-shot coverage
- `'micro'` — prompt anatomy only

The Visual Director receives the full visual grammar. Step agents do NOT.

### Niche Blueprints

`nicheBlueprints.js` provides niche-specific guidance: connector flavors, duration sweet spots, writing tone, SFX density. Injected into the Arc Architect system prompt via `buildNichePromptSection(niche)` when a known niche is specified.

### Deep Research

`deepResearch.js` runs per-topic factual research (Exa + Sonnet) DISTINCT from audience research. The audience research covers the market/audience; deep research covers the specific topic's facts. In the stepwise chain, deep research output is passed as additional context to the Arc Architect:

```javascript
// In the chain runner, BEFORE arc architect:
const deepResearchResults = params.runDeepResearch 
  ? await runDeepResearch({ topic, niche, keys })
  : null;

// Passed to arc architect as additional context:
const blueprint = await runArcArchitect({
  ...params,
  deepResearchResults,  // Topic-specific facts, separate from audience research
});
```

### Variable Beat Counts

The spec's 6-beat architecture (hook, context, esc1, esc2, climax, kicker) covers shorts and standard-length content. For longer formats (kinetic 3-5min, comic), the structural beat vocabulary expands:

```
STANDARD (6 beats):  hook → context → esc1 → esc2 → climax → kicker
EXTENDED (8 beats):  hook → context → esc1 → esc2 → re_hook → esc3 → climax → kicker
LONG (10-12 beats):  hook → context → esc1 → esc2 → re_hook → esc3 → esc4 → buffer → climax → kicker
```

The `re_hook` beat functions as a second engagement point at the ~50% mark. It is essentially a "second hook agent" that re-opens a new micro-loop. The Arc Architect specifies the beat count based on target duration, and the chain runner dynamically instantiates the right number of specialist agents.

```javascript
function getBeatsForDuration(targetDurationSeconds) {
  if (targetDurationSeconds <= 90) return ['hook', 'context', 'escalation_1', 'escalation_2', 'climax', 'kicker'];
  if (targetDurationSeconds <= 180) return ['hook', 'context', 'escalation_1', 'escalation_2', 're_hook', 'escalation_3', 'climax', 'kicker'];
  return ['hook', 'context', 'escalation_1', 'escalation_2', 're_hook', 'escalation_3', 'escalation_4', 'buffer', 'climax', 'kicker'];
}
```

### Market Sophistication Integration

The Arc Architect receives the full market sophistication stage via `buildMarketSophisticationSection(sophisticationKey)` from `deBonoSchwartz.js`. Each stage has:

```
STAGE 1 (First to Market):
  hook_approach: "State the claim directly. 'This does X.' No mechanism needed — the claim IS the novelty."
  writer_instruction: "Resist the urge to embellish. The audience has not heard any claim in this space."

STAGE 2 (Competitors Arrive):
  hook_approach: "Amplify the claim. 'This does X, twice as fast.' Numbers and comparison statements enter."
  writer_instruction: "Add scale, speed, or specificity to the basic claim. Do not yet explain the mechanism."

STAGE 3 (Claims Escalate, Audience Skeptical):
  hook_approach: "Lead with mechanism. 'This does X because of [specific mechanism].' The mechanism is the new differentiator."
  writer_instruction: "Introduce the mechanism — the specific reason the claim works. This is where proof, specificity, and named processes enter the hook. Not 'lose 30 pounds' but 'lose 30 pounds by disrupting the glucose-insulin cycle.'"

STAGE 4 (Mechanism Wars):
  hook_approach: "Differentiate the mechanism or show a BETTER/SIMPLER mechanism. Proof points, clinical studies, specific techniques named."
  writer_instruction: "Your mechanism must clearly beat the competing mechanisms. Add evidence, specificity, and comparative framing. Name why this mechanism is better — simpler, faster, more elegant, backed by different proof."

STAGE 5 (Jaded — Identity / New Dimension):
  hook_approach: "Bring a new dimension — identity, experience, community, or a total reframe of the category. The Fichtean Curve excels at stage 5 because it uses NARRATIVE, not claims."
  writer_instruction: "Do not make a claim. Tell a story, offer an identity, or reframe the category. A claim at stage 5 will be ignored regardless of its truth. The viewer is not shopping for better products — they are shopping for who they want to be and who they want to be among."
```

This guides hook technique selection and overall framing.

---

## 13. Integration With Existing Systems

**Audience Research Engine** → produces `researchData` input. Run once per brand, reused across all generations. The per-hat typed findings with `raw_ammunition` are the PRIMARY fuel. `extractAudienceFraming()` bridges stored research output to the writer's input format, auto-selecting hats based on emotional driver affinity from `emotionalDrivers.js` `pairs_well_with_hat`: fear→[black, white], identity→[yellow, green], curiosity→[green, white], injustice→[black, white], wonder→[green, yellow]. Note: `audienceResearchEngine.js` has a separate `DRIVER_HAT_AFFINITY` mapping that differs slightly (fear→black, identity→red, curiosity→green, injustice→black, wonder→yellow) — the canonical source is `emotionalDrivers.js`.

**Emotional Arc Planner** → the Arc Architect REPLACES this for stepwise mode. The blueprint's `beat_emotions` serves the same function but integrates arc + evidence routing in one pass. The controlled `EMOTION_VOCABULARY` from the planner is referenced in the spec (Section 10).

**Multi-Pass Writer** → the post-assembly passes (critique, revise, polish, thesis, sensory, voice) still run on the assembled output (Section 12). Fewer issues expected. Pass toggle flags allow selective activation.

**Quality Gates** → `runFullGate()` runs on the assembled script as a final check. Per-step gates (Section 8) handle per-beat validation during the chain. The retry mechanism injects correction instructions from previous failures.

**productionEngine.js** → the stepwise chain + Visual Director assembles the same `ProductionPackage` schema, so all downstream systems (TTS, visual generation, media pipeline) work unchanged. The `assembleProductionPackage()` function (Section 7) merges voiceover from step agents with visuals/sound from the Visual Director.

**Visual Language Planner** → REPLACED by the Visual Director (Step 7) for stepwise mode. The Visual Director receives full visual grammar and produces all visual direction in one pass after voiceover is locked.

**Sound Grammar** → injected into the Visual Director system prompt. Step agents produce voiceover with [BEAT] markers; the Visual Director layers SFX, music, and transitions over the locked voiceover.

**Design Languages** → injected into step agents for text_overlay constraints and into the Visual Director for image/composition direction.

**Dispatcher** → `fichteanWriter/index.js` dispatches to format adapters. A new `stepwise: true` parameter in the dispatch call routes to `generateStepwiseScript()` instead of `generateProductionPackage()`. The dispatcher still handles `_audienceFraming` auto-population from stored research.

**Pattern Learning** → `captureScriptPattern()` runs post-assembly (pass 14) to build the pattern library. `queryWinningPatterns()` can optionally be passed to the Arc Architect as `winningPatterns` context for pattern-informed arc design.

---

## 14. Cost & Performance

| Metric | Current (single-shot) | Stepwise (single) | Stepwise (matrix) |
|---|---|---|---|
| LLM calls for draft | 1 | 8 (1 architect + 6 writers + 1 visual director) | ~35 (5 architects + 5 hooks + ~20 branched beats + ~5 visual directors) |
| Total tokens (est.) | ~12K in, ~4K out | ~50K in, ~12K out | ~200K in, ~50K out |
| Cost per run | ~$0.08-0.12 | ~$0.60-0.90 | ~$2.50-3.50 |
| Latency | ~15-25s | ~60-120s (sequential) | ~4-6min (parallel where possible) |
| Quality ceiling | Bounded by attention splitting | Each step gets full model capability + real evidence | Best-of-N selection across multiple angles |
| Retry cost | Regenerate entire script (~$0.10) | Regenerate one beat (~$0.05-0.08) | Regenerate one beat (~$0.05-0.08) |
| Evidence utilisation | Dumped as block, model self-selects | Architect routes specific findings per beat | Same, across 5 different hat×awareness angles |
| Arc coherence | Implicit (one model holds it all) | Explicit (blueprint enforces it) | Explicit per branch, best selected |
| Visual/sound quality | Writer splits attention between script + visuals | Dedicated Visual Director with full grammar | Same, per branch |
| Scripts produced | 1 | 1 | 4 ranked (top 2 hooks × 2 contexts, each completed) |

---

## 15. What's Different From v1

1. **Arc Architect (Step 0)** — the missing conductor. Designs the entire narrative spine before any beat is written. Plans the dominant loop, gap trajectory, emotional arc, scale shift, and reframe. Routes specific research findings to specific beats.

2. **Evidence routing** — each step receives SPECIFIC findings from the audience research, with usage instructions. The architect decides which BlackFinding goes in the hook, which WhiteFinding enables the scale shift, which GreenFinding closes the climax. Not a generic dump.

3. **Emotional arc is planned, not improvised** — the blueprint maps target emotion AND intensity AND sentence rhythm per beat. Each specialist knows exactly where they sit in the arc.

4. **Research data is the fuel, not decoration** — the `raw_ammunition` field from every finding is the primary input. Few-shot examples show agents USING the evidence, not writing around it. The typed schemas (WhiteFinding, RedFinding, BlackFinding, etc.) are referenced by name in every prompt.

5. **Cross-hat insights drive escalation** — contradictions, amplifiers, and content_opportunities from the research are routed to specific beats. A cross-hat contradiction IS a new variable. An amplifier IS a scale shift mechanism.

6. **The variation matrix uses recommended_pairings** — instead of hardcoded Golden Paths, the research engine's own recommended hat×awareness pairings drive the variation generation.

7. **Design Language awareness** — every step agent receives the active design language's constraints (headline length, casing, marker words, body text rules). Text overlay adapts to the visual system; voiceover stays unconstrained. Design language × emotional driver interaction guidance included.

8. **Craft Rules injection** — `buildCraftRulesSection()` output is injected into every step agent's system prompt. Banned phrases, banned openers, AI clichés, hedging words, and connector discipline are enforced per-beat, not just post-hoc.

9. **Full Output Request Matrix** — the variation system is now fully specified: 5 blueprints (one per recommended pairing) → 5 hooks → quality-gate top 2 → 2 contexts per winner → escalation chains → climaxes → kickers → final assembly + scoring. Temperature variance for branching. Single-chain vs. matrix mode selection.

10. **Visual Director (Step 7)** — dedicated agent for all non-voiceover output: visual prompts (with cinematic prompt anatomy, camera_motion, duration_hint, character_ids), SFX cues, music direction (style, bpm_range, energy_curve, key_moments), character references, thumbnail direction, title, description, hashtags, transitions, loop note. Receives full visual grammar and sound grammar. Voiceover is LOCKED before visual direction begins.

11. **Per-step quality gates** — each step has a specific gate composition (which validators run, which custom checks apply, how many retries). Gate retry mechanism injects correction instructions from previous failures. Brand-mode validation runs on every step when brandMode=true.

12. **Narrative theory injections** — Mini-arc (fractal principle from Dwight Swain) injected into all step agents. The Gap (Bem's Self-Perception) injected for brand mode. Loewenstein's 5 specific triggers enumerated. Hook technique × hat affinity validated. [BEAT] protocol (structural beats vs. pause markers) with placement rules and failure modes.

13. **Complete driver injection** — `script_instruction`, `visual_approach`, `pairs_well_with_hat`, `pairs_well_with_awareness`, and `sentence_rhythm` key all surfaced. HAT_AWARENESS_MATRIX weights validated (blocks dead pairings). Per-hat `content_pattern` and `raw_evidence_type` referenced. Controlled emotion vocabulary (28 emotions, 7 families). Evidence tag matching (RedFinding.emotion_tags, BlackFinding.objection_tags, BlueFinding.decision_stage).

14. **Post-assembly pipeline** — 7 post-assembly passes specified: critique, revise, polish, virality thesis, sensory validator, voice pass, pattern learning. Pass toggle configuration. Which passes are replaced by stepwise chain vs. which still run.

15. **Additional system references** — sound grammar, visual grammar, niche blueprints, deep research (separate from audience research), variable beat counts (6/8/10-12 for different durations with re_hook, esc3, esc4, buffer), market sophistication stages with per-stage hook_approach, `assembleProductionPackage()` fully defined.
