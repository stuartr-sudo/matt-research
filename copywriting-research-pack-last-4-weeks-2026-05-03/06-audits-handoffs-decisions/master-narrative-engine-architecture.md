# Master Narrative Engine - Architecture Specification v1

**Status:** Source-of-truth architecture draft  
**Created:** 2026-04-28  
**Scope:** Brand-based research, distillation, Fichtean script generation, human curation, platform/style outputs, composition, approval, and publishing.

---

## 0. Non-Negotiables

This system must not be reduced to a lightweight or partial version.

Implementation rules:

1. No stubs.
2. No hardcoded fake data.
3. No silent fallbacks.
4. No placeholder model outputs.
5. No "demo" paths mixed into production paths.
6. No platform output before a Master Narrative exists.
7. No downstream writer may invent new facts.
8. No raw research is sent to downstream platform writers.
9. No hidden default Brand Kit, question, audience pack, or research run.
10. Every generated artifact must map back to Supabase.
11. Every LLM input field must be explicitly mapped from real persisted data.
12. Every LLM output must be validated against a schema before it is saved.
13. Failed LLM/API calls retry with exponential backoff and jitter up to 3 retries.
14. After 3 failed attempts, the step is marked failed with the real error.
15. The app must never continue by substituting generic copy, fake research, or a weaker output.

The goal is not to create "content." The goal is to create a brand-aware narrative engine that turns researched audience questions into cinematic, high-retention scripts, then repurposes approved scripts into platform-specific outputs.

---

## 1. End-to-End Product Flow

```text
Brand Kit
→ Brand topics / keyword bank
→ PAA question discovery and saved questions
→ User selects one or more questions
→ Question-level research
→ Research saved against question IDs
→ Topic/evidence candidates surfaced for human selection
→ User selects one or more candidates to write about
→ Distiller Agent
→ Fichtean Arc Planner
→ Hook Writer creates 5 Golden Path hooks
→ Human approves desired hooks
→ One script branch per approved hook
→ Sequential section writers per branch
→ Complete script branches
→ Human edits/approves Master Narrative(s)
→ Platform + language-style + dimension writers
→ Shared image generation and asset reuse
→ Composition/rendering
→ Human final approval or rerun
→ Publish automatically or add to content calendar
```

The Brand Kit is the foundation. The system never starts from a free-floating topic without brand context.

---

## 2. Brand Kit Foundation

The Brand Kit is not only logos, colors, and typography. It is the strategic source of truth for the entire system.

Required Brand Kit intelligence:

```text
brand identity
positioning
offer/category context
voice constraints
audience research
audience language
DeBono Hat x Schwartz Awareness grid
Golden Path guidance
emotional vocabulary
objections
desires
decision friction
content topics
keyword bank
configured research endpoints/sources
allowed output targets
allowed language styles
allowed dimensions
image/style defaults
publishing/channel settings, when available
```

Brand-level audience research should already exist in or around the Brand Kit. The question-level process reuses that intelligence. It does not rediscover the entire audience from scratch.

If the Brand Kit does not contain required fields, the app must surface a missing-configuration error. It must not fill missing fields with guessed or hardcoded values.

---

## 3. Topic, Keyword, and PAA Question System

The Brand Kit should define or reference topic discovery inputs.

Recommended structure:

```text
Brand Kit
→ Topic Pillars
→ Editable Keyword Bank
→ PAA Discovery Runs
→ Saved Questions
→ Research Runs
→ Topic Candidates
```

The keyword bank should support approximately 50 high-relevance editable keywords per brand, grouped by topic pillar where possible.

Question discovery:

1. Uses brand topics and/or keyword bank.
2. Uses configured research/PAA endpoints.
3. Finds real questions people ask through Google/search-style data.
4. Saves discovered questions for future use.
5. Allows the user to select one question or multiple questions as research seeds.
6. Supports batching selected questions to reduce repeated calls and cost.
7. Does not assume a saved question is the final script topic.

Saved questions are durable records. A selected question is not a temporary prompt string.

Each question must map to:

```text
brand_id
topic_pillar_id, if available
keyword_ids, if available
question_text
source
source_endpoint
discovery_run_id
status
last_researched_at
created_at
updated_at
```

---

## 4. Question-Level Research

For each selected question, the app runs question-level research using the Brand Kit's configured research sources. The selected question is a seed. It is not always the final thing the script will be about.

Research sources may include Exa, SERP AI, and other configured endpoints. These tools can have multiple endpoint types, such as search, content retrieval, SERP/PAA retrieval, related results, page enrichment, or scrape-like extraction. The exact endpoints must be verified in the codebase before implementation.

Research rules:

1. Research is saved against the question ID.
2. Raw results are preserved.
3. Sources, URLs, snippets, timestamps, and endpoint metadata are preserved.
4. Multiple selected questions can be processed as a durable batch job.
5. Duplicate research should be avoided when a usable recent research run already exists, unless the user explicitly reruns it.
6. Research should produce selectable topic/evidence candidates before distillation.
7. No research result should be discarded before candidate extraction, unless it fails validation or source-quality checks.

Research records should preserve:

```text
question_id
brand_id
research_run_id
provider
endpoint
query
raw_response
normalized_results
source_urls
retrieved_at
status
error
```

---

## 5. Topic Candidate Selection

Research can return several possible things worth writing about: a news article, a legal/case-law item, a forum thread, a trend signal, a source document, a PAA-answer cluster, or another evidence-backed angle.

The app must surface those as durable topic candidates. The human chooses what should become the script seed.

This is a required human choice point because PAA questions often discover the territory; they do not always define the final story.

Topic candidate records should preserve:

```text
brand_id
question_id
research_run_id
candidate_type
title
source_url
source_name
published_at
seed_query
summary
evidence_payload
ranking_score
status
selected_at
metadata
created_at
updated_at
```

Allowed candidate types:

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

The Distiller runs after candidate selection. It should receive the selected candidate and its attached research payload, not a vague unselected question.

---

## 6. Distiller Agent

The Distiller is the bridge between messy research and usable narrative fuel.

The Fichtean writers should receive the Distiller output, not raw research separately. Raw research remains saved and traceable, but the writer works from structured research in a rich, evidence-preserving format.

The Distiller must not flatten research into basic bullet trash. It must preserve detail while organizing it for writing.

Distiller input:

```text
Brand Kit intelligence
Audience Pack
Selected question / seed query
Selected topic candidate
Candidate evidence payload
Linked question-level raw research records
Source metadata
```

Distiller output:

```text
question_answer_core
evidence_pack
audience_language
mechanisms
contradictions
objections
risks
aspirations
decision_friction
specific examples
noun visuals
source map
confidence notes
writing implications
```

The Distiller should produce hat-organized research fuel:

```text
White Hat: facts, numbers, dates, objective claims
Red Hat: audience quotes, feelings, frustrations, exact language
Black Hat: risks, failures, costs, traps, objections
Yellow Hat: desired outcomes, sensory success states, aspirations
Green Hat: non-obvious insights, contradictions, mechanisms
Blue Hat: buying/process friction, stakeholder issues, decision blockage
```

The Distiller output should also include "raw ammunition" style fields: full useful quotes, facts, examples, source excerpts, or mechanisms with enough context for the writer to use accurately.

The Distiller output is saved and versioned.

---

## 7. Golden Paths, DeBono, Schwartz, and Emotional Driver

### 7.1 DeBono Hat

The DeBono Hat defines the evidence/emotional lens:

```text
White: facts and objective reality
Red: feelings and audience language
Black: risks, failure, scar tissue
Yellow: aspiration and sensory destination
Green: non-obvious contrarian angle
Blue: decision process and friction
```

### 7.2 Schwartz Awareness Stage

Schwartz defines information density and entry point:

```text
Unaware: describe the lived symptom without naming the category
Problem-Aware: mirror the frustration
Solution-Aware: surface trade-offs and challenge category assumptions
Product-Aware: resolve specific objections and show textured outcomes
Most-Aware: attack procedural friction and cost of waiting
```

### 7.3 Golden Path

A Golden Path is the pairing:

```text
DeBono Hat x Schwartz Awareness Stage
```

The system may store `golden_path`, `debono_hat`, and `schwartz_stage` separately for queryability, but conceptually the Golden Path is the matrix pairing.

The canonical hook exploration set is:

```text
1. Red Hat x Problem-Aware
   The Frustration Mirror

2. Black Hat x Solution-Aware
   The Scar Tissue Trap

3. Green Hat x Solution-Aware
   The Contrarian Reframe

4. Yellow Hat x Product-Aware
   The Sensory Destination

5. Blue Hat x Most-Aware
   The Friction Killer
```

These are the default five hook angles unless the Brand Kit's audience grid explicitly overrides or reweights them.

Each Golden Path needs detailed guidance:

```text
what the audience already knows
what they feel
what they distrust
what evidence persuades them
where tension lives
what kind of hook works
how much explanation is allowed
what not to say
what the awareness stage requires
```

### 7.4 Emotional Driver

The Emotional Driver must not conflict with DeBono.

```text
DeBono = evidence/emotional lens
Schwartz = awareness density and entry point
Golden Path = strategic pairing
Emotional Driver = pacing and retention engine
```

Emotional Driver controls:

```text
rhythm
sentence pressure
tension movement
emotional arc
retention feel
```

It supports the Golden Path rather than replacing it.

---

## 8. Fichtean Arc Planner

The Arc Planner is a separate LLM step. It does not write the final script sections. It creates the spine the section writers must obey.

The Arc Planner turns the selected question and Distiller output into a cinematic narrative strategy.

Arc Planner input:

```text
Brand Kit intelligence
Audience Pack
Selected question
Distiller output
Golden Path set
Emotional Driver, if configured
```

Arc Planner output:

```text
dominant_open_loop
question_answer_position
cinematic_entry_point
mandatory_backstory
primary_noun_visuals
assumption_to_destabilize
tension_turn_strategy
context_strategy
escalation_1_strategy
escalation_2_strategy
climax_strategy
kicker_reframe_strategy
larger_idea_loop
evidence_routing
forbidden_explanations
compression_rules
primary_image_prompt
image_prompt_reasoning
```

### 8.1 Dominant Open Loop

The dominant open loop is the central question/tension the script creates and eventually resolves.

It must:

1. Connect directly to the selected question.
2. Be specific.
3. Be answerable by the distilled evidence.
4. Be emotionally relevant to the Brand Kit audience.
5. Be strong enough to drive the whole script.

### 8.2 Cinematic Entry Point

The script must not start at the start.

It should open in media res:

```text
a moment already in motion
a consequence already visible
a document already received
a dashboard already broken
a bill already due
a question already being asked
a failure already unfolding
```

The Arc Planner must specify where the viewer is dropped into the story.

### 8.3 Mandatory Backstory

Backstory is mandatory, but compressed.

Backstory exists to intensify the hook, not to explain the topic from the beginning.

Allowed backstory:

```text
the normal-world detail that makes the hook feel more impossible
the prior assumption that will later collapse
the missing fact that makes the viewer care
the context needed to understand the stakes
```

Forbidden backstory:

```text
chronology for its own sake
definitions the audience already knows
generic market context
brand history
"to understand this, first..."
```

### 8.4 Tension Turn

The Tension Turn is the core engagement mechanism.

It includes:

```text
contradiction
assumption violation
micro-open-loop
```

These are not separate moves. They are one move: the script makes the viewer's current assumption unstable.

Pattern:

```text
Viewer assumes X.
The script reveals evidence that makes X unstable.
The viewer now needs to know Y.
```

### 8.5 Noun Visuals

The Arc Planner must identify concrete noun visuals that make the idea photographable.

Examples:

```text
invoice
dashboard
Slack thread
court filing
kitchen table
shipping label
calendar invite
Stripe receipt
unopened email
sales call transcript
warehouse shelf
Google Doc
chargeback notice
```

If a line has no tension, evidence, or noun visual, it probably does not belong.

### 8.6 Boring vs Cinematic

"Boring" must be operationally defined.

Boring means:

```text
starts at the beginning
defines the topic before creating tension
answers the question too early
uses abstract nouns instead of physical nouns
explains conclusions the viewer could infer
lists facts without causal movement
sounds like an article, report, or Wikipedia entry
uses generic transitions
has no visible object, place, person, document, number, or moment
has no assumption being challenged
has no reason to read the next line
```

Cinematic means:

```text
starts inside a moment already in motion
shows a concrete noun visual
creates an unanswered mechanism
gives only the backstory needed to intensify the hook
uses evidence as story material
makes the viewer revise their first assumption
lets the viewer connect some dots themselves
closes the question while opening a larger idea
```

---

## 9. Hook Writer

The Hook Writer creates exactly 5 hook options.

It runs after the Arc Planner and before branch generation.

Hook Writer input:

```text
Brand Kit intelligence
Audience Pack
Selected question
Distiller output
Fichtean Arc Plan
Canonical Golden Path set
```

Hook Writer output:

```text
5 hook options
```

Each hook maps to one Golden Path:

```text
Red x Problem-Aware
Black x Solution-Aware
Green x Solution-Aware
Yellow x Product-Aware
Blue x Most-Aware
```

The hooks are not random variations. Each hook answers the same selected question from a different audience-psychology angle.

Each hook option must include:

```json
{
  "hook_option": {
    "text": "",
    "golden_path": "",
    "debono_hat": "",
    "schwartz_stage": "",
    "evidence_used": [],
    "noun_visuals_used": [],
    "dominant_open_loop_opened": "",
    "viewer_assumption": "",
    "tension_turn": "",
    "word_count": 0
  },
  "writer_notes": {
    "what_it_did": "",
    "why_it_did_it": "",
    "why_this_golden_path_fits": "",
    "open_loops_after": [],
    "what_must_remain_unanswered": "",
    "next_section_expectation": ""
  }
}
```

After hooks are generated, the user must approve one or more hooks before full script branches are generated.

---

## 10. Human Hook Approval

Hook approval is a required human-in-the-loop checkpoint.

The user may:

```text
approve one hook
approve multiple hooks
edit a hook before approval
delete weak hooks
rerun hook generation
rerun a single hook angle
```

If 1 hook is approved, the app generates 1 script branch.

If 3 hooks are approved, the app generates 3 script branches.

If 5 hooks are approved, the app generates 5 script branches.

Approved hooks must be persisted before branch generation begins.

---

## 11. Script Branch Generation

Each approved hook creates one script branch.

Branches may run in parallel across approved hooks.

Inside each branch, generation is sequential:

```text
Approved Hook
→ Context Writer
→ Escalation 1 Writer
→ Escalation 2 Writer
→ Climax Writer
→ Kicker Writer
```

The system uses Option A:

```text
one best context
one best escalation 1
one best escalation 2
one best climax
one best kicker
```

There are no multiple later-section options in the first approved architecture.

Each section writer receives:

```text
Brand Kit intelligence
Audience Pack
Selected question
Distiller output
Fichtean Arc Plan
Approved hook
Previously generated sections in this branch
Current open loop state
Section-specific instructions
Expected JSON output contract
```

Each step must explicitly describe:

```text
what loops are currently open
why those loops are open
what this section must do with each loop
what must stay unanswered
what evidence must be used
what the next section should inherit
```

Nothing is left to chance or assumption.

---

## 12. Loop State Handoff

Every section writer must receive and return loop state.

Loop state includes:

```json
{
  "dominant_loop": {
    "description": "",
    "opened_by": "",
    "current_status": "open",
    "must_not_reveal_yet": ""
  },
  "micro_loops": [
    {
      "name": "",
      "opened_by": "",
      "why_viewer_cares": "",
      "current_status": "open|deepened|partially_closed|closed",
      "this_section_instruction": ""
    }
  ],
  "viewer_assumption": {
    "current_assumption": "",
    "should_destabilize": true,
    "destabilizing_evidence": ""
  },
  "next_section_expectation": ""
}
```

Loop progression:

```text
Hook:
opens dominant loop

Context:
adds mandatory backstory
deepens dominant loop
opens recognition loop if useful

Escalation 1:
creates Tension Turn
destabilizes first assumption
opens or sharpens mechanism loop

Escalation 2:
shifts scale/stakes
partially resolves the Escalation 1 loop
keeps dominant loop open

Climax:
closes dominant loop
reveals mechanism
answers the selected question

Kicker:
reframes the hook
opens larger idea loop
leaves viewer wanting more from the idea/category
```

---

## 13. Section Writer Responsibilities

### 13.1 Context Writer

Purpose:

```text
provide mandatory compressed backstory
make the hook more relevant and more impossible
preserve the dominant loop
```

The context must not start at the beginning. It fills only the gaps needed to increase tension.

Output must include:

```text
context text
backstory detail used
noun visuals
evidence used
loop state after context
what remains unanswered
```

### 13.2 Escalation 1 Writer

Purpose:

```text
create the first Tension Turn
destabilize the viewer's first assumption
introduce a new variable
open or sharpen the mechanism loop
```

Escalation 1 is not a restatement of the hook.

### 13.3 Escalation 2 Writer

Purpose:

```text
shift the scale or stakes
make the problem bigger than it first appeared
partially resolve the Escalation 1 loop if appropriate
keep the dominant loop open
```

Scale can move through:

```text
money
time
frequency
volume
legal exposure
operational drag
reputation cost
decision delay
compounding risk
```

### 13.4 Climax Writer

Purpose:

```text
close the dominant loop
reveal the mechanism
answer the selected question
deliver the core revelation in compressed hammer blows
```

The Climax must not become a lecture.

### 13.5 Kicker Writer

Purpose:

```text
reframe the hook
make the first line mean something different on reread
open the larger idea loop
avoid summary
avoid CTA
```

The Kicker is the psychological exit. It should leave the viewer asking a larger question.

---

## 14. Writing Standard

This is edutainment, not Wikipedia.

Every line must earn the next.

Every line must do at least one job:

```text
open a loop
deepen tension
ground with evidence
create a noun visual
shift scale
reveal mechanism
set up a reframe
contradict the viewer's assumed conclusion
leave an inference gap
land a punch
```

No fluff:

```text
no filler setup
no generic explanation
no "in today's world"
no "it is important to understand"
no repeating the question
no summarizing what the viewer already knows
no long sentence when a shorter version hits harder
no abstract noun when a physical detail exists
no balanced-overview voice
no academic padding
no SEO answer-post tone
```

Inference gaps are encouraged. The script should arrange evidence so the viewer completes some connections themselves.

Example pattern:

```text
Line 1: Everyone blamed the ads.
Line 2: The checkout page loaded in 6.8 seconds.
```

The writer does not need to explain every conclusion. The viewer should feel the connection happen.

---

## 15. Section Writer JSON Output

Every section writer returns content plus reasoning/loop handoff metadata.

Required structure:

```json
{
  "section": {
    "type": "context|escalation_1|escalation_2|climax|kicker",
    "text": "",
    "evidence_used": [],
    "noun_visuals_used": [],
    "word_count": 0
  },
  "writer_notes": {
    "what_it_did": "",
    "why_it_did_it": "",
    "open_loops_before": [],
    "open_loops_after": [],
    "loop_action": "opened|deepened|partially_closed|closed|reframed",
    "viewer_assumption": "",
    "tension_turn": "",
    "must_remain_unanswered": "",
    "next_section_expectation": ""
  },
  "quality_self_check": {
    "no_fluff": true,
    "uses_distiller_evidence": true,
    "uses_noun_visual": true,
    "does_not_invent_facts": true,
    "does_not_close_loop_too_early": true
  }
}
```

The reasoning is not optional. It is the handoff contract for the next writer and the debugging trail for the user.

---

## 16. Master Narrative

After branch generation, each branch becomes a complete script candidate.

The human can:

```text
approve a branch
edit sections
rerun a failed or weak section
compare branches
delete branches
save multiple Master Narratives
```

The Master Narrative is the locked psychological script.

It stores:

```text
brand_id
question_id
distiller_run_id
arc_plan_id
approved_hook_id
branch_id
selected sections
edited section text, if any
assembled_script
approval_status
version
created_at
updated_at
```

Downstream platform writers receive the approved Master Narrative. They do not receive raw research as a free source of new claims.

---

## 17. Image Prompt and Fal.ai Image Generation

The primary image prompt is produced by the Arc/script system, not by individual platform tools.

The Arc Planner or branch-level script system must produce:

```text
primary_image_prompt
image_prompt_reasoning
image_style_constraints
image_reuse_notes
```

This is saved to the database and generated after hooks are approved and branch generation begins or completes.

The primary image belongs to the script branch / Master Narrative, not to a single platform output.

Image generation:

```text
primary image prompt
→ Fal.ai MCP
→ polling
→ generated image asset saved
→ downstream outputs reuse asset
```

Fal.ai integration must be inspected before implementation. The app must understand:

```text
MCP call shape
request payload
response structure
polling behavior
asset URL handling
failure states
where generated files/URLs are saved
```

Image reuse rules:

1. Stories, Carousels, Posts, and Ads share the same starting image.
2. The starting image is generated in landscape.
3. Platform compositions use hidden overflow rather than destructive cropping/resizing.
4. Images are usually supporting atmosphere under overlays, not the main communicative surface.
5. Stories and Carousels share subsequent images where possible.
6. Story output and Carousel output are sibling render targets from a shared sequence.

Recommended model:

```text
Image Set
  primary_image
  beat_image_1
  beat_image_2
  beat_image_3

Render Targets
  story_9x16 uses Image Set
  carousel_4x5 uses same Image Set
  carousel_1x1 uses same Image Set where configured
  post/ad uses primary_image
```

Platform writers do not invent the visual world. They consume saved narrative image prompts/assets and produce layout-aware instructions.

---

## 18. Platform, Language-Style, and Dimension Writers

After the Master Narrative is approved, downstream writers adapt the script into output targets.

Output target:

```text
platform
format
language_style
dimensions
```

Examples:

```text
Instagram / Carousel / Brutalist / 1080x1350
Instagram / Story / Duotone / 1080x1920
LinkedIn / Post / Quiet Editorial / text-only or image post
Meta / Ad / Magazine Cover Portrait / 1080x1080
TikTok / Short / Brutalist / 1080x1920
```

Allowed combinations should be predefined in the Brand Kit.

Downstream writers:

```text
do not invent new claims
do not add new research
do not change the core psychological tension
do not rewrite the approved narrative into a different idea
do shape the content for platform, format, language style, and dimensions
do prevent text bleed and layout overflow
do split/crop/compress text into layout-safe chunks
do use shared image assets and prompts
```

These writers should still understand the writing principles, but their job is adaptation, not ideation.

---

## 19. Design Language Layer

Language styles are grouped at the Brand Kit level and applied during downstream output generation.

Known language styles:

```text
Brutalist
Duotone Editorial
Quiet Editorial
Magazine Cover Portrait
```

The style layer controls:

```text
typography rules
casing
copy length
body copy allowance
image rules
overlay rules
emphasis rules
layout variants
anti-patterns
text-safe zones
```

The output writer must generate copy that fits the selected composition and dimension. It must not rely on the composition tool to magically fix text overflow.

---

## 20. Composition, QA, Approval, and Rerun

After platform/style/dimension writers finish, their outputs are composed/rendered.

The composition system should receive:

```text
approved Master Narrative
platform output copy
language style
dimensions
image assets
layout instructions
safe-zone rules
text chunks
```

After composition, there is a final human approval interface.

The human can:

```text
approve output
rerun composition
rerun output formatting
rerun image generation, if needed
send to calendar
publish, if credentials exist
```

This is not the deep narrative curation step. It is final QA.

---

## 21. Publishing and Calendar

Final outputs can be:

```text
published automatically
added to a content calendar
exported for manual use
```

Publishing credentials may not be configured yet.

Potential publishing options:

```text
native platform APIs
third-party publisher such as Blotato or another provider
content calendar only
```

Provider choice should be decided after inspecting existing integrations and current cost/API constraints.

The publishing system must be modular. Missing credentials should block publishing but not destroy generated outputs.

---

## 22. Claude Prompt Caching Strategy

Claude prompt caching must be designed into the pipeline.

Rule:

```text
Large stable context first.
Small changing instructions last.
Never mutate cached blocks.
```

Cacheable content may include:

```text
system rules
Brand Kit intelligence
Audience Pack
Golden Path framework
Distiller output
Fichtean Arc Plan
output schemas
static writing rules
```

Variable content must come after the cache breakpoint:

```text
approved hook
previous generated sections
current open loops
current section task
retry notes
```

Do not put previous writer outputs inside the static cached prefix.

Cache windows:

```text
Cache Window 1:
Arc Plan + Hook generation burst

Human approval pause:
Cache may expire

Cache Window 2:
Approved-hook branch generation burst
```

Prompt caching has no manual cache ID in the normal API flow. Reuse depends on identical prompt prefixes and cache lifetime.

For cache-critical bursts:

```text
send first request to warm/create the cache
wait for first response to begin/return
send remaining parallel requests with identical cached prefix
```

The system should not rely on cache surviving human pauses. If the user takes more than 5 minutes, rebuild the cache cleanly.

---

## 23. Claude Batch Processing Strategy

Batch processing can be used when multiple independent outputs are needed and async completion is acceptable.

Batch use cases:

```text
multiple selected questions
bulk hook generation
bulk branch generation after approval
bulk platform/style outputs
```

Batch plus prompt caching may stack, but cache hits are best effort in batch mode because requests are processed asynchronously/concurrently.

For batch requests:

```text
use identical cache_control blocks in every request
use a longer cache TTL if supported and appropriate
do not assume perfect cache hits
persist every request and result
```

Cache remains the higher-priority optimization because cache reads can save approximately 90 percent of cached input cost. Batch is additional cost/throughput optimization, not a replacement for prompt caching.

---

## 24. Durable Job System

Generation must be server-side and durable.

The UI must not own the generation state. If the user closes the window or moves tabs, the run continues or resumes safely.

Persist:

```text
generation_job
generation_step
llm_request
llm_response
retry_attempt
research_run
distiller_run
arc_plan
hook_option
script_branch
section_output
master_narrative
image_asset
platform_output
render_output
publishing_job
```

Statuses:

```text
queued
running
succeeded
retrying
failed
cancelled
approved
deleted
```

Every step must be resumable or retryable without losing prior successful outputs.

---

## 25. Retry and Failure Behavior

No fallback content.

On failure:

```text
retry same operation
use exponential backoff
add jitter
max 3 retries
persist every attempt
do not slam provider endpoints
```

After 3 failures:

```text
mark step failed
store provider error
show actionable error in UI
allow user to retry the exact failed step
do not continue with fake or generic content
```

Failures should be scoped to the smallest possible unit:

```text
one research endpoint
one distiller run
one hook option
one branch section
one image generation
one platform output
one render
one publish job
```

---

## 26. Core Data Objects

Minimum conceptual objects:

```text
BrandKit
AudiencePack
TopicPillar
Keyword
PAAQuestion
QuestionResearchRun
ResearchResult
TopicCandidate
DistillerRun
FichteanArcPlan
HookOption
ScriptBranch
SectionOutput
MasterNarrative
ImagePrompt
ImageAsset
PlatformOutputTarget
PlatformOutput
RenderOutput
PublishingJob
GenerationJob
GenerationStep
LLMRequest
LLMResponse
```

These names may map to existing tables differently after code inspection. The conceptual relationships must be preserved.

---

## 27. Salvage Audit Plan

After this spec is accepted, inspect the existing app and classify code into:

```text
salvage
patch
replace
quarantine
delete only with explicit approval
```

Audit targets:

```text
original multi-step-writer
current broken stepwise/Fichtean implementation
Brand Kit schema and UI
Audience Pack / DeBono-Schwartz grid storage
research topic and PAA discovery code
Exa integration
SERP AI integration
Distiller code
Supabase schema/migrations
job/queue system
Fal.ai MCP integration
composition tool
platform output writers
publishing/calendar integrations
```

No implementation work begins until the desired architecture and salvage map are clear.

---

## 28. Implementation Principle

Build section by section.

Do not implement the entire system in one sweep.

Recommended build order after salvage audit:

```text
1. Verify Brand Kit and Audience Pack data availability
2. Verify saved questions and research persistence
3. Verify/repair Distiller output shape
4. Implement Arc Planner schema and prompt contract
5. Implement 5 Golden Path Hook Writer
6. Implement hook approval persistence
7. Implement branch job creation from approved hooks
8. Implement sequential section writers with loop-state handoff
9. Implement Master Narrative approval/editing
10. Implement primary image prompt and Fal.ai generation flow
11. Implement platform/style/dimension writers
12. Connect composition and final approval
13. Add calendar/publishing integrations
```

Each step must have real data, real persistence, real validation, and real error handling before the next step is built.
