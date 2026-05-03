# Master Narrative Writing System Handoff - 2026-04-30

## Current State

The Master Narrative pipeline now runs end-to-end for the writing branch, but the writing quality is still not acceptable as a product direction.

The latest diagnosis is important:

We may be forcing story structure onto material that is not actually a story.

A question such as `Why do Amazon sellers need liability insurance?` is usually an explainer prompt unless it is attached to a specific incident, lawsuit, news item, customer anecdote, claim event, platform enforcement event, or other concrete sequence. When the system forces a Fichtean story arc onto a general FAQ, the result can sound dramatic but artificial.

The next thread should not continue prompt-tuning the current system blindly. It should step back and add a content-shape gate.

## Latest Recommended Direction

Add a classifier before writing:

1. Story Lane
   Use only when source material contains a real story:
   - specific event
   - sequence of events
   - conflict
   - consequence
   - evidence
   - change from one state to another

   Structure can use Fichtean / causal chain / cinematic treatment.

2. Explainer Lane
   Use for FAQs, definitions, objections, comparisons, and direct questions.

   Suggested structure:
   `Question -> misconception -> simple answer -> proof -> consequence -> reframe`

3. Insight Lane
   Use for strategic POV, contrarian takes, category beliefs, or lessons.

   Suggested structure:
   `Claim -> tension -> evidence -> implication -> sharper claim`

Do not make every answer cinematic. Make every piece engaging in the form it actually deserves.

## What Was Built

Recent commits pushed to `main`:

- `fa15c24 fix: support safe narrative branch retries`
- `ae68bd4 fix: retry narrative chain validation failures`
- `649940b fix: enforce invisible but therefore narrative chains`
- `f76722d fix: add hook-specific narrative arc planning`
- `ce87490 fix: render story beat imagery and image costs`

Core files touched in the latest Master Narrative writing work:

- `api/lib/masterNarrative/workflow.js`
- `api/lib/masterNarrative/repository.js`
- `api/lib/masterNarrative/fixtures.js`

### Implemented Writing Flow

Current branch-generation flow:

1. Existing research/distiller/arc plan is reused.
2. Hook options exist and one or more hooks can be approved.
3. For each approved hook, the system creates or safely reruns a script branch.
4. A hook-specific arc planner runs after hook approval.
5. Sequential section writers run:
   - context
   - escalation_1
   - escalation_2
   - climax
   - kicker
6. The branch assembles the approved hook plus generated sections into `assembled_script`.

### Hook-Specific Arc Planner

Added after human hook approval.

It stores the plan in:

`narrative_script_branches.branch_metadata.hook_specific_arc_plan`

It includes:

- `critical_component`
- `promise_contract`
- `dominant_assumption`
- `approved_hook`
- `hook_psychology`
- `main_open_loop`
- `beat_chain`
- `section_blueprint`
- `line_level_rules`
- `forbidden_moves`

### Invisible But/Therefore Causality

The system now stores causal scaffolding but forbids exposing it in visible script text.

Each beat/section includes:

- `causal_connector_from_previous`
- `causal_connector_to_next`
- `invisible_viewer_monologue`
- `visible_script_strategy`
- `anti_and_then_test`

The validator rejects generated section text that exposes scaffolding such as:

- literal `therefore`
- `but/therefore`
- `[but]`
- `[therefore]`

The intent is that the viewer feels the causal turn internally, without the script showing the machinery.

### Validation and Retries

Validation was tightened for:

- complete beat chain
- required connectors
- invisible viewer monologue
- anti-`and then` checks
- no visible connector scaffolding

Validation-aware retries were added for:

- hook-specific arc planner
- section writers

This matters because Claude may miss a required JSON field. The retry now gives it the validation error and asks for a complete JSON object again.

### Safe Failed-Branch Reruns

The DB has a unique constraint:

`narrative_branch_one_per_hook`

This blocked live testing when a failed branch already existed for a hook.

The workflow now safely reuses an existing branch only when:

- branch status is `failed`, `cancelled`, or `retrying`
- the branch has zero section outputs

It refuses to overwrite succeeded branches or branches with existing sections.

Helper functions added:

- `loadBranchByApprovedHookId`
- `countSectionsForBranch`

## Live Test Results

Existing topic reused:

- Question: `amazon liability insurance`
- Question ID: `d1e586d6-9ea8-472e-adc1-b0559c88a66d`
- Brand Kit ID: `1feb764f-6660-4bec-a0d1-1c5f0c6d29b3`
- Brand Profile ID: `a662a704-67f8-4c53-82be-2ae82c813745`

Existing approved hook already had a succeeded branch, so it was not overwritten.

Alternate hook used:

> The certificate says ACTIVE. The disbursement is gone anyway.

Successful branch:

- Branch ID: `924c4804-81cc-4390-a9e6-91408dc8a3ee`
- Job ID: `57124e5c-5a87-4ccd-828b-d44b8694c496`
- Status: `succeeded`

Generated script:

```text
The certificate says ACTIVE. The disbursement is gone anyway.

Two months earlier, one sales month crossed ten thousand dollars. The email arrived the next morning. Thirty-day countdown. A certificate, a specific carrier rating, exact wording on the additional-insured line. The seller called a broker. Uploaded the PDF. Refreshed Seller Central. The badge turned green.

The seller calls the carrier. Policy active. Premium current. No lapse. The seller refreshes the dashboard. Line item still there. Amount still gone. Reads the notice again. A customer filed a claim. Amazon resolved it. Funds pulled from the balance. Two phone screens, two true sentences. Neither one touches the other.

The seller opens the certificate. Highlights one line. Amazon.com Services LLC and its affiliates and assignees, named as additional insured. Then opens the agreement signed at sign-up. Scrolls past the fee schedule. Stops at a paragraph in plain English. The seller indemnifies Amazon. The seller holds Amazon harmless. Two documents on the kitchen table. Both signed. Neither one in the seller's name.

The certificate cleared because it was written to defend Amazon. [BEAT] The deduction never needed the policy at all.

Back at the kitchen table. The badge still glows green. A receipt, the seller realizes, for the wrong product. On the next tab, the private-label logo. The trademark filing. The A+ content the seller paid a designer to build. Every brand move pinned the seller closer to the front of the chain. The platform was always the harder name to serve. The seller is the easier one.
```

Quality note:

The output is structurally better than earlier attempts, but still not good enough as a product direction. It may be over-storyfying a general question. It also needs factual verification around claims like `Amazon resolved it` and whether the policy/deduction mechanism is legally/operationally correct.

## Important Unresolved Findings

The following review findings remain unresolved and should not be forgotten:

1. `api/lib/masterNarrative/imageAssets.js`
   Primary image workflow still sends `arcPlan.primary_image_prompt` directly to Fal.

2. `api/lib/masterNarrative/imageAssets.js`
   Beat images still concatenate prompts instead of using a cohesive LLM prompt compiler.

3. `api/lib/masterNarrative/imageAssets.js`
   Trademark/brand avoidance is instruction-only and not sanitized before Fal.

4. `api/lib/narrativeShorts/mediaAssets.js`
   Shorts image prompts have the same concat risk.

Do not run image generation until these are fixed.

## Key Lesson From Research

High-retention content is not created by adding more frameworks.

The important transferable insights were:

- Parker/Stone: beats must connect by consequence or complication, not adjacency.
- Each beat must be locally interesting and structurally necessary.
- MrBeast-style retention: expectation must be satisfied immediately, then re-engaged through proof, surprise, escalation, and payoff.
- Simplicity matters. More nuance can reduce retention if it weakens the chain.
- End after the payoff. Do not decompress.

Current system partially captures this through invisible causal chains, but it does not yet decide whether the source material deserves a story lane at all.

## Recommended Next Steps

Start the next thread with this goal:

Design and implement a pre-writing content-shape classifier.

Suggested output:

```json
{
  "content_lane": "story|explainer|insight",
  "confidence": 0.0,
  "why_this_lane": "string",
  "has_actual_story": true,
  "story_signals": {
    "specific_event": true,
    "sequence_of_events": true,
    "conflict": true,
    "consequence": true,
    "named_or_specific_evidence": true,
    "state_change": true
  },
  "recommended_structure": "string",
  "missing_inputs_for_story": ["string"]
}
```

Then create separate writer paths:

- Story Writer
- Explainer Writer
- Insight Writer

Only Story Writer should use full Fichtean cinematic treatment.

## Operational Notes

- Do not delete or reset unrelated dirty files.
- Current worktree has unrelated dirty files:
  - `src/pages/HomePage.jsx`
  - `src/pages/homepage.css`
  - `supabase/.temp/cli-latest`
  - many untracked research/docs/assets files
- These were intentionally left untouched.
- Last verified build command:
  - `npm run build`
- Last successful push:
  - `main` at `fa15c24` before this handoff document commit.

