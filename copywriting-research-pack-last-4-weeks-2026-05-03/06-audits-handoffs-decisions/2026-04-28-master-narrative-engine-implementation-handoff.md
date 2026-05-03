# Master Narrative Engine Implementation Handoff

**Date:** 2026-04-28  
**Repo:** `/Users/stuarta/stitch`  
**App route:** `http://localhost:4390/master-narrative`  
**Primary spec:** `/Users/stuarta/stitch/docs/superpowers/specs/master-narrative-engine-architecture.md`  
**Purpose:** Hand this to another coding agent and have it continue the build without losing architecture, skipping requirements, adding fake stubs, or collapsing steps together.

---

## 0. Read This First

This project has already been damaged by over-simplified implementation choices. Do not invent a smaller version. Do not merge steps for convenience. Do not add invisible fake data. Do not reuse old broken content-package flows unless explicitly audited.

The user wants a full app that:

1. Starts from a selected Brand Kit.
2. Uses Brand Kit audience intelligence, including DeBono and Schwartz research.
3. Discovers/searches PAA questions and other topic seeds.
4. Runs research against selected seeds.
5. Surfaces topic/evidence candidates.
6. Lets the human select candidates.
7. Distills selected candidate evidence.
8. Generates a Fichtean Arc Plan.
9. Generates exactly 5 Golden Path hook options.
10. Lets the human approve one or more hooks.
11. For each approved hook, generates a full script branch sequentially.
12. Lets the human approve/edit the Master Narrative.
13. Uses approved Master Narratives for downstream platform/style/dimension outputs.
14. Generates and reuses images through the saved image-asset flow.
15. Composes, QA checks, approves, and eventually publishes or calendars.

The system is not a one-shot writer. It is a durable, human-in-the-loop, section-by-section narrative engine.

---

## 1. Non-Negotiable Implementation Rules

Follow these rules exactly:

1. No stubs.
2. No hardcoded fake outputs in production mode.
3. Fixture mode is allowed only when clearly labeled as `execution_mode: "fixture"`.
4. No silent fallback copy.
5. No hidden default Brand Kit.
6. No hidden default question.
7. No hidden default research.
8. No downstream platform writer may receive raw research.
9. Every generated artifact must be saved to Supabase.
10. Every provider request must have a durable job/step row.
11. Every LLM output must be valid JSON and schema-checked before saving.
12. Failed provider calls retry with exponential backoff and jitter up to 3 attempts.
13. After 3 failures, mark the exact step failed with the real error.
14. Do not continue to the next pipeline stage after a failure.
15. Do not auto-continue across human checkpoints.
16. Do not overwrite unrelated git changes.
17. Do not touch `supabase/.temp/cli-latest`.
18. Do not use old `workspaceRunner` as the new pipeline. It is reference material only.
19. Do not build platform outputs before a human-approved Master Narrative exists.
20. Do not flatten research into vague bullets. Preserve evidence and source detail.

---

## 2. Current Completed Work

These slices are already implemented and pushed.

### 2.1 Master Architecture Spec

File:

```text
/Users/stuarta/stitch/docs/superpowers/specs/master-narrative-engine-architecture.md
```

This is the conceptual source of truth. It includes:

- Brand Kit foundation
- PAA/question seed system
- research runs
- topic candidates
- Distiller
- Arc Planner
- Golden Path hooks
- branch generation
- section writers
- Master Narrative
- image prompt/Fal image flow
- downstream platform/style writers
- caching/batch strategy
- durable jobs

### 2.2 Main Master Narrative Schema

File:

```text
/Users/stuarta/stitch/supabase/migrations/20260428_master_narrative_engine.sql
```

Creates:

```text
narrative_saved_questions
narrative_research_runs
narrative_distiller_runs
narrative_arc_plans
narrative_hook_options
narrative_script_branches
narrative_section_outputs
narrative_master_narratives
narrative_image_assets
narrative_generation_jobs
narrative_generation_steps
```

The user has already run this SQL successfully.

### 2.3 Topic Candidate Schema

File:

```text
/Users/stuarta/stitch/supabase/migrations/20260428b_master_narrative_topic_candidates.sql
```

Creates:

```text
narrative_topic_candidates
```

Also adds:

```text
narrative_distiller_runs.topic_candidate_id
narrative_arc_plans.topic_candidate_id
```

The user says this SQL has already been run successfully.

### 2.4 Backend Narrative API

Main route:

```text
/Users/stuarta/stitch/api/narrative/narrative.js
```

Repository:

```text
/Users/stuarta/stitch/api/lib/masterNarrative/repository.js
```

Workflow logic:

```text
/Users/stuarta/stitch/api/lib/masterNarrative/workflow.js
```

Fixture builders:

```text
/Users/stuarta/stitch/api/lib/masterNarrative/fixtures.js
```

Mounted in:

```text
/Users/stuarta/stitch/server.js
```

Available resource endpoints include:

```text
GET  /api/narrative
GET  /api/narrative/brand-context
GET  /api/narrative/questions
POST /api/narrative/questions
PATCH /api/narrative/questions/:id
GET  /api/narrative/topic-candidates
POST /api/narrative/topic-candidates
PATCH /api/narrative/topic-candidates/:id
GET  /api/narrative/research-runs
GET  /api/narrative/distiller-runs
GET  /api/narrative/arc-plans
GET  /api/narrative/hooks
GET  /api/narrative/branches
GET  /api/narrative/sections
GET  /api/narrative/master-narratives
GET  /api/narrative/images
GET  /api/narrative/jobs
GET  /api/narrative/steps
```

Current workflow endpoints:

```text
POST /api/narrative/workflows/research-discovery
POST /api/narrative/workflows/distill-candidates
POST /api/narrative/workflows/arc-plan
```

Legacy/testing workflow still exists:

```text
POST /api/narrative/workflows/research-distill
```

Do not use `research-distill` as the main product path. It collapses research and distillation and only remains for compatibility/testing.

### 2.5 Current UI

File:

```text
/Users/stuarta/stitch/src/pages/MasterNarrativePage.jsx
```

Route:

```text
/master-narrative
```

Current UI sections:

```text
Brand
Keywords
Run
Question Bank
Add Questions
Research Results
Topic Candidates
Distiller Runs
Arc Plans
```

Current user path in fixture mode:

1. Select Brand Kit.
2. Add manual question or use fixture question discovery.
3. Select saved question(s).
4. Run discovery/research.
5. Select topic candidates.
6. Distill selected candidates.
7. Select completed Distiller Runs.
8. Generate Arc Plans.

---

## 3. Current Commits To Know

Recent committed slices:

```text
910aa2b docs: add master narrative engine schema and spec
c3a514f feat: add master narrative backend access layer
9850ae8 feat: add narrative research distill workflow
abc21e3 feat: add master narrative workspace shell
f4daa3a fix: add login route for protected app pages
847cf6d fix: clarify narrative API JSON errors
dc9ffa6 fix: clarify narrative research controls
79206ca feat: add narrative topic candidates
c49670b feat: add candidate distiller workflow
2d3d430 feat: add narrative arc planner workflow
```

If these are not present in GitHub, stop and inspect git history before continuing.

---

## 4. Environment And Run Commands

Working directory:

```bash
cd /Users/stuarta/stitch
```

Frontend dev server:

```bash
npm run dev
```

Expected frontend URL:

```text
http://localhost:4390/
```

Backend API server:

```bash
npm run server
```

Expected backend URL:

```text
http://localhost:3003
```

Build check:

```bash
npm run build
```

Backend syntax checks:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/lib/masterNarrative/workflow.js
node --check api/lib/masterNarrative/fixtures.js
node --check api/narrative/narrative.js
```

Current known unrelated log noise:

```text
[content-producer-batch-poller] tick failed: cpBatchTick is not a function
```

Do not chase this while implementing Master Narrative unless the user explicitly asks. It is unrelated.

---

## 5. Environment Variables And Provider Keys

Backend Supabase service client needs:

```text
SUPABASE_URL
VITE_SUPABASE_URL
SUPABASE_SERVICE_ROLE_KEY
```

Live research and LLMs use user/API key lookup through:

```text
/Users/stuarta/stitch/api/lib/getUserKeys.js
```

Relevant user/provider keys:

```text
anthropic_key
exa_key
serp_key
fal_key
openai_key
google_ai_key
```

Fixture mode must work without paid model credit. Live mode must fail loudly if needed keys are missing.

Do not fake live provider success.

---

## 6. Current Data Model Details

### 6.1 Questions

Table:

```text
narrative_saved_questions
```

Purpose:

Question/PAA/manual/topic seed bank.

Important columns:

```text
id
user_id
brand_kit_id
brand_profile_id
question_text
question_hash
topic_pillar
keyword_inputs
source_type
source_endpoint
source_payload
status
selected_count
last_researched_at
metadata
```

Allowed `source_type`:

```text
paa
manual
topic_keyword
imported
```

Allowed `status`:

```text
saved
selected
researched
archived
```

### 6.2 Research Runs

Table:

```text
narrative_research_runs
```

Purpose:

Stores raw and normalized Exa/SERP/etc research against a saved question.

Important columns:

```text
question_id
batch_key
query_text
enabled_streams
provider_keys_used
status
attempt_count
raw_results
normalized_results
telemetry
error
```

### 6.3 Topic Candidates

Table:

```text
narrative_topic_candidates
```

Purpose:

Human-selectable topics/evidence surfaced from research. This is the missing layer between PAA seeds and scripts.

Allowed `candidate_type`:

```text
news_article
case_law
forum_thread
paa_answer
trend
source_document
video
ad
manual
fixture
other
```

Allowed `status`:

```text
candidate
selected
rejected
archived
distilled
```

Do not treat a saved question as the final script topic. The candidate is the script seed.

### 6.4 Distiller Runs

Table:

```text
narrative_distiller_runs
```

Purpose:

Retrieve, clean, preserve, and structure evidence for writing. The Distiller does not decide narrative angle and does not write copy.

Important columns:

```text
question_id
research_run_id
topic_candidate_id
model
cache_policy
input_snapshot
distilled_output
source_map
usage
status
```

Current fixture output is in:

```text
buildFixtureDistillerOutput()
```

Live path currently uses:

```text
distillBrief()
```

### 6.5 Arc Plans

Table:

```text
narrative_arc_plans
```

Purpose:

Creates the narrative spine and primary image prompt. It does not write hooks or script sections.

Important columns:

```text
question_id
distiller_run_id
topic_candidate_id
model
cache_policy
arc_plan
primary_image_prompt
image_prompt_reasoning
evidence_routing
usage
status
```

Current fixture output is in:

```text
buildFixtureArcPlanOutput()
```

Live model configured in workflow:

```text
claude-opus-4-7
```

### 6.6 Hook Options

Table exists but workflow is not implemented yet:

```text
narrative_hook_options
```

This is the next major implementation slice.

It must store exactly 5 hook options per Arc Plan:

```text
1. Red Hat x Problem-Aware
2. Black Hat x Solution-Aware
3. Green Hat x Solution-Aware
4. Yellow Hat x Product-Aware
5. Blue Hat x Most-Aware
```

Allowed fields already in schema:

```text
variation_index
golden_path
debono_hat
schwartz_stage
generated_text
edited_text
final_text
writer_output
evidence_used
loop_state_after
usage
status
approved_at
deleted_at
error
```

### 6.7 Script Branches And Sections

Tables exist but workflows are not implemented yet:

```text
narrative_script_branches
narrative_section_outputs
```

Each approved hook creates one branch. Each branch then writes:

```text
context
escalation_1
escalation_2
climax
kicker
```

These must be generated sequentially per branch. Multiple branches can run in parallel.

### 6.8 Master Narratives

Table exists but workflow is not implemented yet:

```text
narrative_master_narratives
```

Purpose:

Human-approved locked script. Downstream platform/style writers consume this, not raw research.

### 6.9 Image Assets

Table exists but Fal.ai generation workflow is not implemented yet:

```text
narrative_image_assets
```

Purpose:

Store primary campaign image prompt/assets and beat-specific image assets. Must include Fal polling metadata.

---

## 7. Current Implemented Workflows

### 7.1 Research Discovery

Endpoint:

```text
POST /api/narrative/workflows/research-discovery
```

Request shape:

```json
{
  "brand_kit_id": "uuid",
  "brand_profile_id": "uuid optional",
  "execution_mode": "fixture or live",
  "discover_questions": true,
  "keywords": ["keyword"],
  "question_limit": 8,
  "question_ids": ["uuid"]
}
```

Behavior:

1. Loads Brand Kit and active Brand Profile.
2. In fixture mode, can generate fixture questions.
3. Marks selected questions.
4. Creates `narrative_generation_jobs` row.
5. Runs research per question.
6. Saves `narrative_research_runs`.
7. Extracts `narrative_topic_candidates`.
8. Does not distill.

Important:

Live question discovery is not wired yet. Live research on already saved questions is partially wired through `researchTopic()`.

### 7.2 Candidate Distillation

Endpoint:

```text
POST /api/narrative/workflows/distill-candidates
```

Request shape:

```json
{
  "brand_kit_id": "uuid",
  "brand_profile_id": "uuid optional",
  "execution_mode": "fixture or live",
  "candidate_ids": ["uuid"]
}
```

Behavior:

1. Loads selected topic candidates.
2. Creates durable distiller job.
3. Builds focused research context from candidate and source research run.
4. Creates `narrative_distiller_runs`.
5. Runs fixture or live Distiller.
6. Saves `distilled_output`.
7. Marks candidates `distilled` only after success.

### 7.3 Arc Planning

Endpoint:

```text
POST /api/narrative/workflows/arc-plan
```

Request shape:

```json
{
  "brand_kit_id": "uuid",
  "brand_profile_id": "uuid optional",
  "execution_mode": "fixture or live",
  "distiller_run_ids": ["uuid"]
}
```

Behavior:

1. Loads succeeded Distiller Runs.
2. Creates durable `arc_plan` job.
3. Creates `narrative_arc_plans`.
4. Runs fixture or live Arc Planner.
5. Saves:
   - `arc_plan`
   - `primary_image_prompt`
   - `image_prompt_reasoning`
   - `evidence_routing`
6. Does not generate hooks automatically.

---

## 8. Remaining Implementation Slices In Correct Order

Do these in order. Do not skip ahead.

---

## 9. Slice 1: Hook Generation From Arc Plan

### 9.1 Goal

Build:

```text
Arc Plan -> exactly 5 Golden Path hook options -> human review
```

Do not generate script sections yet.

### 9.2 Required Endpoint

Add:

```text
POST /api/narrative/workflows/hooks
```

Request:

```json
{
  "brand_kit_id": "uuid",
  "brand_profile_id": "uuid optional",
  "execution_mode": "fixture or live",
  "arc_plan_ids": ["uuid"]
}
```

Response:

```json
{
  "success": true,
  "job": {},
  "arc_plans": [],
  "results": [
    {
      "arc_plan_id": "uuid",
      "status": "succeeded",
      "hook_ids": ["uuid", "uuid", "uuid", "uuid", "uuid"]
    }
  ]
}
```

### 9.3 Required Repository Functions

Add to:

```text
api/lib/masterNarrative/repository.js
```

Functions:

```text
loadArcPlansByIds()
createHookOptions()
updateHookOption()
```

Validation:

1. Arc Plans must belong to user.
2. Arc Plans must belong to selected Brand Kit.
3. Arc Plans must be `status = "succeeded"`.
4. Exactly 5 hooks must be inserted per Arc Plan.
5. Unique `(arc_plan_id, variation_index)` must be respected.
6. Unique `(arc_plan_id, golden_path)` must be respected.

### 9.4 Required Fixture Builder

Add to:

```text
api/lib/masterNarrative/fixtures.js
```

Function:

```text
buildFixtureHookOptions({ question, brandKit, brandProfile, arcPlan, distillerRun })
```

It must return exactly 5 hook objects:

```json
[
  {
    "variation_index": 1,
    "golden_path": "red_problem_aware",
    "debono_hat": "red",
    "schwartz_stage": "problem_aware",
    "generated_text": "string",
    "writer_output": {
      "golden_path_reasoning": "string",
      "loewenstein_gap": "string",
      "contradiction": "string",
      "noun_visuals": ["string"],
      "open_loop_created": "string",
      "why_this_hook_fits": "string"
    },
    "evidence_used": [],
    "loop_state_after": {}
  }
]
```

Golden Path mapping must be exact:

```text
1 red_problem_aware       red     problem_aware
2 black_solution_aware    black   solution_aware
3 green_solution_aware    green   solution_aware
4 yellow_product_aware    yellow  product_aware
5 blue_most_aware         blue    most_aware
```

Do not create more or fewer.

### 9.5 Live Hook Prompt Requirements

Use model:

```text
claude-opus-4-7
```

Static/system prompt must include:

```text
You are the Master Fichtean Hook Writer.
You write ONLY hook options.
You do not write context, escalation, climax, kicker, visual direction, SFX, music, metadata, thumbnail, platform copy, or voiceover.
You must return JSON only.
You must produce exactly 5 hooks.
Each hook maps to exactly one Golden Path.
Each hook must open a Loewenstein information gap.
Each hook must create a contradiction or assumption violation.
Each hook must use concrete noun visuals when possible.
No sentence may exceed 15 words unless source accuracy requires it.
No generic marketing copy.
No "But here's the thing."
No "Turns out."
No abstract corporate filler.
```

Variable input must include:

```text
Brand Kit
Brand Profile
Audience Research / Audience Pack from Brand Profile
Selected question
Distiller output
Arc Plan
Golden Path mapping
```

Output JSON must include:

```json
{
  "hooks": [
    {
      "variation_index": 1,
      "golden_path": "red_problem_aware",
      "debono_hat": "red",
      "schwartz_stage": "problem_aware",
      "generated_text": "string",
      "writer_output": {},
      "evidence_used": [],
      "loop_state_after": {}
    }
  ]
}
```

Validate before saving:

1. `hooks.length === 5`
2. all required Golden Paths present exactly once
3. all text non-empty
4. no hook contains obvious platform/visual/SFX instructions
5. no hook creates facts absent from Distiller/Arc Plan

### 9.6 UI Requirements

Update:

```text
src/pages/MasterNarrativePage.jsx
```

Add section:

```text
Hook Options
```

Before this section, add controls in Arc Plans section:

```text
Select Arc Plan(s)
Generate Hooks
```

Hook cards must show:

```text
Golden Path
DeBono Hat
Schwartz Stage
Generated hook text
Status
Approve button
Edit button or text area
Delete/archive button
```

Minimum first implementation:

1. show hook cards
2. approve/unapprove hook
3. edit hook text and save
4. deleted hooks must not be used for branches

### 9.7 Acceptance Criteria

1. Fixture mode creates exactly 5 persisted hooks per Arc Plan.
2. Live mode fails if Anthropic key missing.
3. UI shows hooks after generation.
4. Approving a hook persists `status = "approved"` and `approved_at`.
5. Editing a hook updates `edited_text`; `final_text` generated column reflects edit.
6. Deleted hooks show as deleted or are hidden from branch generation.
7. `npm run build` passes.
8. `node --check` passes for changed backend files.

---

## 10. Slice 2: Hook Approval And Rewrite

### 10.1 Goal

Implement human-in-the-loop hook management before branch generation.

### 10.2 Required Behavior

For each hook:

```text
Approve
Unapprove
Edit
Delete
Rewrite
```

Rewrite is a micro-prompt. It rewrites one hook only. It must not regenerate all hooks unless explicitly requested.

### 10.3 Endpoint Suggestions

```text
PATCH /api/narrative/hooks/:id
POST  /api/narrative/hooks/:id/rewrite
```

If `api/narrative/narrative.js` path handling is too generic, add specific resource/action handling.

### 10.4 Rewrite Input

```json
{
  "execution_mode": "fixture or live",
  "rewrite_instruction": "optional user micro prompt"
}
```

### 10.5 Rewrite Output

Update same hook row:

```text
generated_text or edited_text
writer_output
evidence_used
loop_state_after
usage
status
```

Do not create duplicate hook rows unless implementing version history. If version history is desired, add a separate table first. Do not sneak it in ad hoc.

---

## 11. Slice 3: Script Branch Generation

### 11.1 Goal

For each approved hook, create one script branch and write the remaining sections sequentially.

Branch flow:

```text
approved hook
-> create narrative_script_branches row
-> Context Writer
-> Escalation 1 Writer
-> Escalation 2 Writer
-> Climax Writer
-> Kicker Writer
-> assembled_script
```

### 11.2 Required Endpoint

```text
POST /api/narrative/workflows/branches
```

Request:

```json
{
  "brand_kit_id": "uuid",
  "brand_profile_id": "uuid optional",
  "execution_mode": "fixture or live",
  "hook_ids": ["uuid"]
}
```

Only approved hooks are valid.

### 11.3 Branch Creation Rules

For each approved hook:

1. Load hook.
2. Load Arc Plan.
3. Load Distiller Run.
4. Load question.
5. Load Brand Kit/Profile/Audience Research.
6. Create `narrative_script_branches`.
7. Generate sections in order.
8. Save every section to `narrative_section_outputs`.
9. Update branch `current_section` during generation.
10. Save final `assembled_script`.

### 11.4 Parallelism Rule

Branches can run in parallel across approved hooks, but sections inside one branch must be sequential.

Correct:

```text
hook A branch: context -> esc1 -> esc2 -> climax -> kicker
hook B branch: context -> esc1 -> esc2 -> climax -> kicker
```

Incorrect:

```text
generate all contexts for all hooks, then all escalations with no branch loop state
```

### 11.5 Required Section Writer Inputs

Each section writer receives:

```text
Brand Kit
Brand Profile
Audience Research / Audience Pack
Selected question
Topic candidate
Distiller output
Arc Plan
Approved hook
Previously generated sections in this branch
Current loop state
Section-specific instructions
Evidence routing
Golden Path of approved hook
```

Do not omit audience research. Do not give raw research to the writer separately. The writer uses Distiller output plus Arc Plan.

### 11.6 Section Writer Output JSON

Every section writer returns:

```json
{
  "section_type": "context",
  "generated_text": "string",
  "writer_output": {
    "what_it_did": "string",
    "why_it_did_it": "string",
    "open_loops_before": [],
    "open_loops_after": [],
    "evidence_used": [],
    "noun_visuals_used": [],
    "assumption_shift": "string",
    "next_section_handoff": "string"
  },
  "evidence_used": [],
  "loop_state_before": {},
  "loop_state_after": {},
  "quality_self_check": {
    "every_line_earns_next": true,
    "no_fluff": true,
    "keeps_main_loop_open_or_closes_when_required": true,
    "uses_noun_visuals": true,
    "does_not_invent_facts": true
  }
}
```

### 11.7 Section Rules

Context:

```text
Mandatory backstory.
Only include backstory that increases tension.
Do not define the topic generically.
Do not answer the hook.
Make the hook feel more impossible.
```

Escalation 1:

```text
Introduce first jolt.
Use human reaction or broken mechanism.
Open a sub-loop.
Do not close the main loop.
```

Escalation 2:

```text
Shift scale.
Use money, time, operations, legal risk, or systemic stakes.
Close the Escalation 1 sub-loop.
Keep the main loop open.
```

Climax:

```text
Reveal mechanism.
Close the main loop.
Use hammer-blow pacing.
Short sentences.
No hedging.
```

Kicker:

```text
Do not summarize.
Reframe the hook.
Open a larger idea loop.
Leave viewer wanting to know more about the category/idea.
```

### 11.8 Acceptance Criteria

1. Selecting 3 approved hooks creates 3 branches.
2. Each branch has exactly 5 section outputs.
3. Each branch has an assembled script.
4. Every section has loop state metadata.
5. Failed section stops that branch only.
6. Other branches can continue.
7. UI shows branch progress and completed scripts.

---

## 12. Slice 4: Master Narrative Approval

### 12.1 Goal

Let the human approve/edit a complete script branch into a locked Master Narrative.

### 12.2 Required UI

Add:

```text
Script Branches
Master Narratives
```

For each branch show:

```text
approved hook
assembled script
section breakdown
section reasoning/loop notes
edit controls
approve as Master Narrative
```

### 12.3 Required Endpoint

```text
POST /api/narrative/master-narratives
PATCH /api/narrative/master-narratives/:id
```

### 12.4 Save Rules

When approving:

```text
narrative_master_narratives.branch_id
narrative_master_narratives.selected_hook_id
narrative_master_narratives.selected_sections
narrative_master_narratives.edited_sections
narrative_master_narratives.assembled_script
narrative_master_narratives.status
narrative_master_narratives.approved_at
```

Downstream output generation must only accept approved Master Narratives.

---

## 13. Slice 5: Primary Image Asset Generation

### 13.1 Goal

Use the Arc Planner primary image prompt to create the shared campaign image asset.

### 13.2 Rules

The primary image concept is produced by the Arc Planner. Individual platform writers must not invent a new visual world.

The primary image is reused across:

```text
posts
ads
first carousel frame
first story frame
```

Story and carousel beat images can later use beat-specific guidance, but should reuse compatible images where possible.

### 13.3 Required Fal.ai Behavior

Inspect existing Fal.ai integration before implementing. The user said there is Fal.ai MCP/flow in the app and polling/response structure matters.

Use the existing app pattern for:

```text
request id
status URL
response URL
raw response
polling
storage upload
public URL
```

Save to:

```text
narrative_image_assets
```

Required initial asset:

```text
asset_role = "primary"
aspect_ratio = "16:9"
prompt = arc_plan.primary_image_prompt
prompt_reasoning = arc_plan.image_prompt_reasoning
model = actual Fal model
```

### 13.4 Do Not

1. Do not generate a new image prompt in post/ad/carousel writers.
2. Do not crop/resize destructively.
3. Do not create text inside images.
4. Do not hide failed image generation with placeholder URLs.

---

## 14. Slice 6: Downstream Platform/Style/Dimension Writers

### 14.1 Goal

Transform approved Master Narratives into platform-specific outputs.

Inputs:

```text
Approved Master Narrative
Brand Kit output configuration
Allowed language styles
Allowed platforms
Allowed dimensions
Saved primary image asset
Design language rules
Composition constraints
```

Not allowed:

```text
raw research
new facts
new claims
new visual concept
new story angle
```

### 14.2 Need New Tables

Current schema does not yet have full downstream platform output tables. Add a migration when implementing.

Suggested tables:

```text
narrative_platform_outputs
narrative_platform_output_frames
narrative_composition_runs
narrative_publish_targets
```

Do not overload `narrative_master_narratives`.

### 14.3 Output Families

Everything feeds off the approved Master Narrative:

```text
Shorts
Posts
Stories
Carousels
Ads
```

The user explicitly corrected that voiceover, visual direction, SFX, music, metadata, and thumbnails are not part of the Master Narrative writer. Those belong only in specialized downstream tools when relevant, especially Shorts.

### 14.4 Grouping Strategy

Group work by:

```text
language-style
-> platform
-> dimension
```

Reason:

Language style controls typography and composition constraints. Platform/dimension controls fit and frame count.

### 14.5 Design Languages

Current design language spec includes:

```text
Brutalist
Duotone Editorial
Quiet Editorial
Magazine Cover Portrait
```

Do not simplify these into generic styles.

### 14.6 Image Reuse Rules

Primary image:

```text
one per Master Narrative / campaign
landscape 16:9
used under overlays
shared by posts, ads, first carousel frame, first story card
```

Stories and carousels:

```text
same beat sequence
story output can often adapt to carousel output
beat-specific image guidance is allowed
reuse compatible generated images where possible
```

---

## 15. Slice 7: Composition And QA

### 15.1 Goal

Take platform/style/dimension writer output and compose actual visual outputs.

The user believes there is an existing composition tool that may be salvageable. Audit before replacing.

### 15.2 Required Human Checkpoint

After composition, the human can:

```text
approve
rerun
minor edit
```

This is not deep narrative approval. Deep narrative approval already happened at Master Narrative stage.

### 15.3 QA Rules

Composition must check:

```text
text bleed
overlap
dimension fit
image visible under overlay
no missing assets
no wrong language style
no platform-incompatible text length
```

---

## 16. Slice 8: Publishing And Calendar

### 16.1 Goal

Final approved outputs can be:

```text
published automatically
added to content calendar
exported
```

Publishing credentials are not fully set up yet.

The user mentioned possible services:

```text
Blotato
cheaper alternatives
```

### 16.2 Required Safety

Publishing is an external action. Before implementing actual final publish, ensure UI requires explicit human confirmation at action time.

Calendar scheduling should be durable and visible.

---

## 17. Prompt Caching Strategy

The user specifically wants Claude caching to reduce cost.

Important principle:

Do not change cached content after the initial request in a cache window. If static prompt bytes change, the cache misses.

Use two cache windows:

```text
Cache Window 1:
Arc Plan + Hook generation burst

Human approves hooks.
Cache may expire.

Cache Window 2:
Approved-hook branch generation burst
```

Static cached content should include:

```text
system prompt
core rules
Brand Kit
Brand Profile
Audience Pack
Distiller output
Arc Plan
Golden Path rules
```

Variable non-cached tail should include:

```text
current hook
previous branch sections
current section instructions
current loop state
micro rewrite instruction
```

For parallel hooks/branches:

1. Use the same static prompt prefix.
2. Keep variable per-request content at the end.
3. Do not mutate cached prefix between branch calls.
4. Cache TTL is short, around 5 minutes. Do not rely on it across human pauses.

Current `api/lib/llmProvider.js` does not expose Anthropic cache-control blocks. If implementing real cache control, modify Anthropic calls carefully and only for Master Narrative workflows. Do not break existing users of `callLlm()`.

Suggested approach:

1. Add an optional `config.anthropic_cache_control` or dedicated helper for Anthropic messages.
2. Support content blocks with `cache_control: { type: "ephemeral" }`.
3. Keep default behavior unchanged for existing callers.

---

## 18. Batch Processing Strategy

Batch processing can save cost/time for many independent outputs.

Use batch only when:

```text
multiple topics
multiple approved hooks
multiple platform outputs
```

Do not use batch for:

```text
one section depending on previous section inside same branch
human checkpoint interactions
anything requiring immediate UI response
```

Caching is higher priority than batch. Batch and cache can work together only if request prefixes are stable.

---

## 19. Real PAA/Search Discovery Still Needed

Current state:

Fixture question discovery works.

Live question discovery currently throws:

```text
Live question discovery is not wired yet. Use fixture mode now, or save selected live questions first.
```

Need to implement live PAA discovery using configured endpoints.

### 19.1 Required Inputs

```text
Brand Kit
Brand Profile
brand research_streams config
manual keywords
brand-derived keywords
topic pillars/keyword bank if added
question limit
locale
```

### 19.2 Required Outputs

Save to:

```text
narrative_saved_questions
```

Preserve:

```text
source_type = "paa" or "topic_keyword"
source_endpoint
source_payload
keyword_inputs
topic_pillar
metadata.provider
metadata.raw_result
```

### 19.3 Need Brand Keyword Bank

The UI currently derives brand keywords in memory from Brand Kit/Profile fields.

The user wants editable brand keywords, possibly about 50 per brand.

Implement properly:

Option A:

```text
add brand_kit.research_keywords jsonb
```

Option B:

```text
new table brand_research_keywords
```

Option B is cleaner if keywords need grouping, editing, status, and source metadata.

Suggested table:

```text
brand_research_keywords
id
user_id
brand_kit_id
brand_profile_id
topic_pillar
keyword
source_type
status
metadata
created_at
updated_at
```

Do not block Hook/Branch work on this unless the user asks for live PAA next.

---

## 20. Existing Code To Treat As Reference Only

The user does not trust the old flow.

Use as reference only:

```text
api/lib/workspaceRunner.js
api/lib/briefDistiller.js
api/lib/topicResearcher.js
old contentPack paths
old multi-step writer files
```

Potentially salvageable:

```text
api/lib/topicResearcher.js
api/lib/briefDistiller.js schema ideas
composition tooling
Fal.ai polling/upload patterns
design language config
Brand Kit output config
```

Do not copy old production package assumptions.

Do not add `ProductionPackage` shape to the Master Narrative writer.

---

## 21. Quality Bar For Writing

The system exists to turn boring information into cinematic edutainment.

Operational definition of boring:

```text
starts at the beginning
defines before creating tension
answers too early
uses abstract nouns
explains obvious conclusions
lists facts without causal movement
sounds like Wikipedia
uses generic transitions
has no visible object/place/person/document/number/moment
has no assumption being challenged
has no reason to read next line
```

Operational definition of cinematic:

```text
starts inside a moment already in motion
shows concrete noun visual
creates unanswered mechanism
uses only tension-relevant backstory
uses evidence as story material
makes viewer revise first assumption
lets viewer infer some connections
closes question while opening larger idea
```

Every writer prompt must enforce:

```text
open a loop
deepen tension
ground with evidence
shift scale
reveal mechanism
set up a reframe
land a punch
```

Every line must earn the next.

---

## 22. Exact Golden Paths

These are fixed unless the user explicitly changes them:

```text
Hook 1: Red Hat x Problem-Aware
Hook 2: Black Hat x Solution-Aware
Hook 3: Green Hat x Solution-Aware
Hook 4: Yellow Hat x Product-Aware
Hook 5: Blue Hat x Most-Aware
```

Meaning:

```text
Red x Problem-Aware:
The Frustration Mirror. Voice the exact pain.

Black x Solution-Aware:
The Scar Tissue Trap. Expose failure in a solution/category they trust.

Green x Solution-Aware:
The Contrarian Reframe. Break an industry assumption.

Yellow x Product-Aware:
The Sensory Destination. Show textured success/outcome.

Blue x Most-Aware:
The Friction Killer. Attack process/political inertia.
```

Golden Path is effectively the DeBono Hat x Schwartz Stage pairing. It can also carry emotional driver detail, but emotional driver must not contradict the Hat/Stage.

---

## 23. Git Hygiene

Current worktree may contain unrelated files. Do not stage them.

Known unrelated dirty item:

```text
supabase/.temp/cli-latest
```

Known unrelated untracked docs/assets may exist. Leave them alone.

Before committing:

```bash
git status --short
git diff --stat
```

Stage only touched Master Narrative files:

```bash
git add api/lib/masterNarrative/... api/narrative/narrative.js src/pages/MasterNarrativePage.jsx docs/superpowers/... supabase/migrations/...
```

Do not run:

```bash
git reset --hard
git checkout -- .
```

---

## 24. Testing Checklist For Every Slice

Run:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/lib/masterNarrative/workflow.js
node --check api/lib/masterNarrative/fixtures.js
node --check api/narrative/narrative.js
npm run build
```

Restart backend after backend changes:

```bash
npm run server
```

Verify UI:

```text
http://localhost:4390/master-narrative
```

Use fixture mode for no-cost testing.

Minimum browser checks:

```text
page loads
Brand Kit dropdown works
question bank loads
topic candidate section loads
distiller runs section loads
arc plans section loads
new section for current slice appears
buttons are disabled when required selection is empty
workflow result appears after run
```

---

## 25. Implemented After Initial Handoff: Hook Options Slice

This slice has now been implemented and should be treated as current repo state.

Added backend support for:

```text
Arc Plan -> exactly 5 Golden Path Hook Options
```

Files touched:

```text
api/lib/masterNarrative/repository.js
api/lib/masterNarrative/fixtures.js
api/lib/masterNarrative/workflow.js
api/narrative/narrative.js
src/pages/MasterNarrativePage.jsx
docs/superpowers/handoffs/2026-04-28-master-narrative-engine-implementation-handoff.md
```

Current routes added:

```text
POST /api/narrative/workflows/hooks
POST /api/narrative/hooks
PATCH /api/narrative/hooks/:id
GET /api/narrative/hooks?brand_kit_id=...
```

Behavior:

```text
fixture mode creates exactly 5 hooks per selected Arc Plan
live mode calls the Hook Writer and validates JSON shape
each hook must map exactly to one required Golden Path
hooks cannot include downstream production instructions
hooks store writer_output, evidence_used, loop_state_after, usage, status
UI allows selecting Arc Plans
UI can generate hooks
UI shows Hook Options
UI supports Save Edit, Approve/Unapprove, and soft Delete
```

Required Golden Path order:

```text
1. red_problem_aware
2. black_solution_aware
3. green_solution_aware
4. yellow_product_aware
5. blue_most_aware
```

Checks already run:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/lib/masterNarrative/workflow.js
node --check api/lib/masterNarrative/fixtures.js
node --check api/narrative/narrative.js
npm run build
git diff --check -- api/lib/masterNarrative/repository.js api/lib/masterNarrative/fixtures.js api/lib/masterNarrative/workflow.js api/narrative/narrative.js src/pages/MasterNarrativePage.jsx
```

Browser smoke check:

```text
http://localhost:4390/master-narrative
visible: Generate Hooks
visible: Hook Options
visible: Arc Plans
visible: No hook options yet
```

Known caveat:

```text
The browser page did not have visible Arc Plans in the test session, so fixture hook generation was not clicked end-to-end in the UI during this slice.
```

---

## 26. Implemented After Initial Handoff: Script Branch Slice

This slice has now been implemented and should be treated as current repo state.

Added backend support for:

```text
Approved Hook -> Script Branch -> Context -> Escalation 1 -> Escalation 2 -> Climax -> Kicker -> assembled_script
```

Current routes added:

```text
POST /api/narrative/workflows/script-branches
GET  /api/narrative/branches?brand_kit_id=...
GET  /api/narrative/sections?brand_kit_id=...
```

Behavior:

```text
only approved hooks are eligible
one branch is created per approved hook
each branch writes sections sequentially
multiple approved hooks can be submitted in one batch
failed section stops only that branch
other branches continue
each section stores generated_text, writer_output, evidence_used, loop_state_before, loop_state_after, quality_self_check
branch stores assembled_script
section writers are forbidden from platform, visual director, SFX, music, metadata, thumbnail, captions, or voiceover work
```

UI added:

```text
Script Branches section
approved hook selection
Generate Branches button
branch status display
assembled script display
section-by-section breakdown
```

Checks already run:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/lib/masterNarrative/workflow.js
node --check api/lib/masterNarrative/fixtures.js
node --check api/narrative/narrative.js
npm run build
```

Browser smoke check:

```text
http://localhost:4390/master-narrative
visible: Script Branches
visible: Generate Branches
visible: Selected approved hooks
visible: No script branches yet
```

Known caveat:

```text
The visible test session did not have approved hooks available, so branch generation was not clicked end-to-end in the UI during this slice.
```

---

## 27. Implemented After Initial Handoff: Master Narrative Approval Slice

This slice has now been implemented and should be treated as current repo state.

Added backend support for:

```text
Completed Script Branch -> Draft Master Narrative -> Approved Master Narrative
```

Current routes added:

```text
POST  /api/narrative/master-narratives
PATCH /api/narrative/master-narratives/:id
GET   /api/narrative/master-narratives?brand_kit_id=...
```

Behavior:

```text
only completed branches can become Master Narratives
assembled_script can be edited before save/approval
new versions are created per branch on create
approval status sets approved_at
selected_sections stores section ids from the branch
approved Master Narrative is now the locked source for downstream platform/style writers
```

UI added:

```text
Master Narratives section
completed branch candidates
editable assembled script textarea
Save Draft button
Approve Master button
approved status display
```

Checks already run:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/narrative/narrative.js
node --check api/lib/masterNarrative/workflow.js
npm run build
```

Browser smoke check:

```text
http://localhost:4390/master-narrative
visible: Master Narratives
visible: Complete a script branch before creating a Master Narrative
```

Known caveat:

```text
The visible test session did not have completed branches available, so Save Draft / Approve Master were not clicked end-to-end in the UI during this slice.
```

---

## 28. Implemented After Initial Handoff: Platform Output Slice

This slice has now been implemented and should be treated as current repo state.

Added migration:

```text
supabase/migrations/20260428c_narrative_platform_outputs.sql
```

New tables:

```text
narrative_platform_outputs
narrative_platform_output_frames
narrative_composition_runs
narrative_publish_targets
```

Added backend support for:

```text
Approved Master Narrative -> Brand Kit output_config -> platform/style/dimension output rows -> frame rows
```

Current routes added:

```text
POST /api/narrative/workflows/platform-outputs
GET  /api/narrative/platform-outputs?master_narrative_id=...
GET  /api/narrative/platform-frames?platform_output_id=...
```

Behavior:

```text
only approved Master Narratives are eligible
Brand Kit output configuration is mandatory
brand_profile.design_language_id is mandatory
brand_profile.output_formats is mandatory
brand_profile.format_platforms is mandatory
approved Master Narrative is the source
raw research is not used
new facts are forbidden
primary image concept from the Arc Plan is reused in image guidance
post/carousel/ad slots are generated from existing outputConfig rules
frames are persisted separately for composition handoff
```

UI added:

```text
approved Master Narrative selection
Generate Outputs button
platform output job summary after generation
```

Important:

```text
Run the SQL migration before using Generate Outputs in Supabase.
```

Checks already run:

```bash
node --check api/lib/masterNarrative/repository.js
node --check api/lib/masterNarrative/workflow.js
node --check api/lib/masterNarrative/fixtures.js
node --check api/narrative/narrative.js
npm run build
```

Browser smoke check:

```text
http://localhost:4390/master-narrative
visible: Master Narratives
page reloads without depending on the new platform-output tables
```

Known caveat:

```text
The visible test session did not have approved Master Narratives available, so Generate Outputs was not clicked end-to-end in the UI during this slice.
```

---

## 29. Immediate Next Task

Implement Slice 5:

```text
Platform Output Frames -> Composition Run -> Render QA
```

Do not implement publishing in this slice.

Recommended order:

1. Audit existing composition tools:
   - `api/lib/contentProducer/renderEmission.js`
   - `api/lib/compositionPlanner.js`
   - existing carousel/post/ad render endpoints
2. Decide which composer can consume `narrative_platform_output_frames` without changing the approved Master Narrative.
3. Add composition workflow endpoint:

```text
POST /api/narrative/workflows/compose-outputs
```

4. Persist every attempt to `narrative_composition_runs`.
5. Add Human QA controls after composition:
   - approve composition
   - reject composition
   - rerun composition
6. Keep image generation separate unless the composition path explicitly needs image assets.
7. Run checks.
8. Commit.

Acceptance criteria:

```text
only succeeded platform outputs can be composed
composition does not rewrite text
composition uses frame payloads and Brand Kit style data
composition result is persisted
human approval status persists
build passes
backend syntax checks pass
```

---

## 30. Previously Planned Platform Output Slice

This section is retained for context. It has been implemented by Slice 4 above.

Previous target:

Implement Slice 4:

```text
Approved Master Narrative -> Platform / Language Style / Dimension Writers
```

Do not implement publishing in this slice.

Recommended order:

1. Confirm Brand Kit output configuration shape for:
   - platforms
   - dimensions
   - language styles
   - image requirements
2. Add fresh tables or use existing approved output tables only if unquestionably correct.
3. Build downstream writer orchestration from the approved Master Narrative only.
4. Group generation by language style, then platform/dimension.
5. Keep the Master Narrative tension intact. Do not add new facts.
6. Add composer handoff data for posts, ads, stories, carousels, and shorts.
7. Run checks.
8. Commit.

Acceptance criteria:

```text
only approved Master Narratives can enter downstream generation
writers receive approved script, Brand Kit, output config, language style rules, platform/dimension constraints
writers do not receive raw research
writers do not invent new facts
image prompt reuse rules are represented
build passes
backend syntax checks pass
```

---

## 31. Previously Planned Master Narrative Slice

This section is retained for context. It has been implemented by Slice 3 above.

Previous target:

Implement Slice 3:

```text
Completed Script Branch -> Human Review/Edit -> Master Narrative
```

Do not implement downstream platform writers in the same slice.

Recommended order:

1. Add repository functions for Master Narrative create/update.
2. Add endpoint:

```text
POST /api/narrative/master-narratives
PATCH /api/narrative/master-narratives/:id
```

3. UI:
   - show completed branches as candidates
   - allow human edit of final assembled script
   - save draft Master Narrative
   - approve Master Narrative
4. Preserve selected hook and selected sections in JSON.
5. Run checks.
6. Commit.

Acceptance criteria:

```text
completed branch can become draft Master Narrative
edited script persists
approval status persists
approved Master Narrative becomes the only input for downstream platform/style writers
build passes
backend syntax checks pass
```

---

## 32. Previously Planned Branch Slice

This section is retained for context. It has been implemented by Slice 2 above.

Previous target:

Implement Slice 2:

```text
Approved Hooks -> Script Branches -> Sequential Section Writers
```

Do not implement downstream platform writers in the same slice.

Recommended order:

1. Add repository functions for approved hook load, branch creation, and section output create/update.
2. Add fixture section writers for no-cost testing.
3. Add live Context Writer, Escalation 1 Writer, Escalation 2 Writer, Climax Writer, and Kicker Writer.
4. Ensure each section writer receives:
   - static Brand Kit intelligence
   - selected question
   - distiller output
   - Arc Plan
   - approved hook
   - previously generated sections in that branch
   - current open-loop state
   - section-specific instructions
5. Add workflow endpoint:

```text
POST /api/narrative/workflows/script-branches
```

6. Add UI controls:
   - list approved hooks
   - Generate Script Branches
   - display branch progress
   - display each section output in order
7. Run checks.
8. Commit.

Acceptance criteria:

```text
fixture mode creates one branch per approved hook
each branch creates sections in script order
section writers receive previous sections only within that branch
section output stores generated_text and writer_output
section output stores loop_state_before and loop_state_after
section output does not include platform, visual director, SFX, music, metadata, or thumbnail instructions
UI shows branch and section outputs
build passes
backend syntax checks pass
```

---

## 33. Stop Conditions

Stop and ask the user before:

1. Changing schema for existing non-narrative tables.
2. Removing old code.
3. Replacing composition tools.
4. Adding a new third-party publishing service.
5. Changing Brand Kit architecture beyond additive fields/tables.
6. Implementing real external publishing.
7. Sending live provider requests if the user expects no-cost fixture mode.

Do not ask before normal additive Master Narrative implementation slices. Proceed carefully and commit often.
