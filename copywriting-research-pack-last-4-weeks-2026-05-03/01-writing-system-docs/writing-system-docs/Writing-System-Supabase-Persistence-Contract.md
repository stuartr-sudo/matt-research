# Writing System Supabase Persistence Contract

This document defines the intended persistence model before any Supabase migration is written.

The goal is to prevent duplicate research spend, preserve old discovery results, and make every article run traceable from the original topic or PAA question through to the final written sections.

## Core Correction

The system has two upstream workflows:

```text
Topic Discovery
PAA / FAQ Discovery
```

They are not the same workflow.

Both can eventually create article runs, but they discover and select durable units differently.

## Durable Units

The durable units are:

```text
topic_search
topic_candidate
paa_search
saved_paa_question
discovery_extract
selected_content_unit
source_document
writing_run
```

The most important distinction:

```text
discovery_extracts = saved selection context
source_documents = full retrieved source material for writing
```

Discovery extracts help the user decide what to work on.

Source documents ground the Information Gatherer, Outliner, and Writer.

The live Stitch project already has brand, FAQ, topic, research-context, and
cost-ledger tables. The article writing system should not replace those tables.
It should link to them where useful while keeping article discovery, retrieval,
planning, writing, validation, and audit records in article-specific tables.

## Workflow A: Topic Discovery

The user enters a topic, keyword, or broad subject.

The system searches Exa/SERP for interesting available material:

```text
evergreen sources
research sources
current/news sources
historic sources
interesting content angles
unusual examples
source articles
```

The system saves:

```text
the search
the returned topic candidates
the initial extracts attached to those candidates
provider telemetry
cost events
```

The user can select a topic candidate immediately or later.

Each selected topic candidate becomes its own independent article run.

The system must not combine multiple topic candidates into one article unless the user explicitly requests a combined piece.

## Workflow B: PAA / FAQ Discovery

The user enters top-level keywords.

The system uses SERP API to find People Also Ask questions and related questions.

The system saves:

```text
the PAA search
the saved PAA questions
the initial extracts/snippets attached to the questions
question source metadata
provider telemetry
cost events
```

The user can select one or more questions now or later.

Each selected question becomes its own independent article run.

The goal is to answer the selected question clearly and use an engaging structure.

The system must not fabricate a story, invent a case study, or force multiple PAA questions into one narrative unless the user explicitly asks for a combined FAQ/article.

## Backend Entry Points

The first backend slice exposes these authenticated routes:

```text
POST /api/writing-system/discovery/topic
POST /api/writing-system/discovery/paa
GET  /api/writing-system/discovery/searches
POST /api/writing-system/selected-units
GET  /api/writing-system/selected-units
POST /api/writing-system/source-retrievals
POST /api/writing-system/information-gatherer
GET  /api/writing-system/research-inventory
POST /api/writing-system/script-plans
GET  /api/writing-system/script-plans
POST /api/writing-system/script-plan-assignments
POST /api/writing-system/outliner
POST /api/writing-system/sections
```

Important boundary:

```text
discovery/topic and discovery/paa save selection context only.
source-retrievals saves full source documents for the selected unit.
information-gatherer reads only the selected unit's linked source documents.
research-inventory exposes neutral source-backed material for human selection.
script-plans store the human-selected route, angle, section structure, and assignments.
outliner reads the declared human script plan, Information Gatherer run, and saved inventory assignments.
sections reads the declared outline run, reconstructs running state from accepted section runs, writes one section, validates it, and persists the attempt.
```

The Information Gatherer should not search folders, scrape fresh pages, or infer which source material to use. It reads the declared selected unit and its linked `article_source_documents` rows.

The Information Gatherer should not choose the route, recommend the angle, or decide which material belongs in the script. It creates a neutral research inventory.

The human script builder is the control layer. The user selects the route, fills the expanded section JSON, assigns inventory items to section gaps, and may create multiple variations from the same research.

The Outliner should not rediscover source material, choose a route, or invent the angle. It reads the declared `article_script_plans` row and its associated section assignments, then compiles that human plan into writer-ready section contracts.

The Section Writer should not pick a new plan or infer prior state. It reads the declared `article_outline_runs` row and accepted `article_section_runs` deltas.

## Entity Map

```text
article_discovery_searches
  -> article_topic_candidates
      -> article_discovery_extracts
      -> article_selected_units
          -> article_source_retrievals
          -> article_selected_unit_source_documents
              -> article_source_documents
          -> article_information_gatherer_runs
          -> article_evidence_packets
          -> article_research_inventory_items
          -> article_script_plans
              -> article_script_plan_sections
                  -> article_script_plan_section_items
          -> article_outline_runs
          -> article_section_runs
          -> article_generation_steps

article_discovery_searches
  -> article_paa_questions
      -> article_discovery_extracts
      -> article_selected_units
          -> article_source_retrievals
          -> article_selected_unit_source_documents
              -> article_source_documents
          -> article_information_gatherer_runs
          -> article_evidence_packets
          -> article_research_inventory_items
          -> article_script_plans
              -> article_script_plan_sections
                  -> article_script_plan_section_items
          -> article_outline_runs
          -> article_section_runs
          -> article_generation_steps
```

Cost logging attaches across the whole graph:

```text
article_cost_events
cost_ledger
```

## Proposed Tables

### article_discovery_searches

Stores each user-initiated discovery request.

One row can represent a topic search or a PAA search.

Fields:

```text
id
user_id
brand_kit_id
brand_profile_id
brand_username
source_research_context_id nullable
search_type: topic | paa
input_query
normalized_query
locale_gl
locale_hl
search_intent: evergreen | current | historic | research | mixed | paa
enabled_tools
status
provider_payload
telemetry
created_at
updated_at
```

Deduplication:

```text
user_id + brand_kit_id + brand_profile_id + search_type + normalized_query + locale_gl
```

This lets the interface show previous searches and avoid unnecessary duplicate discovery runs.

### article_topic_candidates

Stores selectable topic candidates found from topic discovery.

Fields:

```text
id
discovery_search_id
user_id
brand_kit_id
brand_profile_id
brand_username
source_brand_topic_id nullable
source_brand_topics_seen_id nullable
candidate_hash
candidate_type: evergreen | current | historic | research | article | case_law | forum | other
title
source_url
source_name
published_at
initial_summary
why_interesting
status: candidate | selected | rejected | archived
selected_count
metadata
created_at
updated_at
```

Deduplication:

```text
user_id + brand_kit_id + brand_profile_id + candidate_hash, when a profile exists
user_id + brand_kit_id + candidate_hash, when no profile exists
```

The same candidate can be rediscovered by later searches without creating a duplicate topic.

### article_paa_questions

Stores durable PAA questions found from cached or live SERP API results.

Fields:

```text
id
discovery_search_id
user_id
brand_kit_id
brand_profile_id
brand_username
source_faq_id nullable
question_hash
question_text
top_level_keyword
source: serp_live | cached_faq | imported | manual
source_url
snippet
title
commercial_score
status: saved | selected | rejected | archived
selected_count
last_researched_at
metadata
created_at
updated_at
```

Deduplication:

```text
user_id + brand_kit_id + brand_profile_id + question_hash, when a profile exists
user_id + brand_kit_id + question_hash, when no profile exists
```

This preserves the PAA bank so the user can return later and select questions that were not chosen originally.

### article_discovery_extracts

Stores initial extracts associated with either a topic candidate or a saved PAA question.

These are not writer source material.

Fields:

```text
id
discovery_search_id
topic_candidate_id nullable
paa_question_id nullable
user_id
brand_kit_id
brand_username
extract_type: search_excerpt | paa_snippet | exa_highlight | serp_snippet | source_preview | note
source_url
source_name
title
extract_text
provider
query_used
metadata
created_at
```

Rules:

```text
Exactly one of topic_candidate_id or paa_question_id should be present.
extract_text can be used for human selection context.
extract_text must not be passed to the Writer as final evidence unless it is also retrieved as a source_document.
```

### article_selected_units

Stores the exact unit the user selected for a writing run.

Fields:

```text
id
user_id
brand_kit_id
brand_profile_id
brand_username
unit_type: topic_candidate | paa_question
topic_candidate_id nullable
paa_question_id nullable
selection_label
selection_note
status: selected | retrieval_ready | gathering | script_building | outlining | writing | complete | failed | archived
created_at
updated_at
```

Rules:

```text
One selected unit equals one article run by default.
Exactly one of topic_candidate_id or paa_question_id should be present.
Bulk selection creates multiple selected_units, not one combined unit.
```

### article_source_retrievals

Stores each full retrieval attempt for a selected unit.

Fields:

```text
id
selected_unit_id
user_id
brand_kit_id
brand_username
provider: exa_contents | firecrawl | manual | other
status: queued | running | succeeded | failed
requested_urls
retrieved_url_count
failed_urls
telemetry
error
started_at
completed_at
created_at
```

This is the retrieval run, not the retrieved document itself.

### article_source_documents

Stores full retrieved source material.

Fields:

```text
id
user_id
brand_kit_id
brand_username
source_hash
canonical_url
original_url
title
source_name
content_format: markdown | text | html
content_text
content_length
content_truncated
retrieval_tool
retrieved_at
stale_after
metadata
created_at
```

Deduplication:

```text
canonical_url + source_hash
```

If a source has already been retrieved and is not stale, the system can reuse it instead of paying again.

### article_selected_unit_source_documents

Links selected units to reusable full source documents.

Fields:

```text
id
selected_unit_id
source_document_id
retrieval_id nullable
user_id
role: source | primary_source | supporting_source | reference
metadata
created_at
```

### article_information_gatherer_runs

Stores each Information Gatherer LLM run.

Fields:

```text
id
selected_unit_id
user_id
brand_kit_id
brand_username
model
status: queued | running | succeeded | failed
input_source_document_ids
input_payload
output_payload
validation_payload
usage_payload
cost_event_id
started_at
completed_at
created_at
```

The output should not be the only durable evidence store. Evidence packets should be broken out into rows.

### article_evidence_packets

Stores source-backed claims, examples, details, open-loop candidates, payoff candidates, and concrete imagery candidates extracted by the Information Gatherer.

Fields:

```text
id
information_gatherer_run_id
selected_unit_id
user_id
brand_kit_id
brand_username
packet_type: fact | strongest_detail | concrete_image | conflict | pressure_or_stakes | transformation | open_loop | payoff | uncertainty | weak_material
source_document_ids
source_ids
exact_excerpt
claim_text
locator
confidence
usable_for_sections
route_relevance
payload
created_at
```

This is raw extracted material from the Information Gatherer.

It is not route selection.
It is not an angle recommendation.

### article_research_inventory_items

Stores neutral source-backed research inventory for the human script builder.

This is the palette in the literal sense: facts, requirements, numbers, case studies, risks, definitions, process steps, examples, source excerpts, visual details, and uncertainties.

The system may create these rows from evidence packets, but the human decides how they are used.

Fields:

```text
id
information_gatherer_run_id nullable
selected_unit_id
user_id
brand_kit_id
brand_username
evidence_packet_id nullable
item_type: fact | requirement | definition | number | process_step | example | case_study | risk | claim | quote | mechanism | source_excerpt | uncertainty | brand_claim | visual_detail | other
item_text
exact_excerpt
source_document_ids
source_ids
tags
confidence
review_status: pending | approved | rejected | needs_check
reuse_scope: selected_unit_only | brand_reusable | global_reusable
human_label
human_note
approved_by
approved_at
metadata
created_at
updated_at
```

Reuse rule:

```text
source_documents are reusable by default when fresh.
research_inventory_items are reusable only when review_status and reuse_scope allow it.
```

### article_script_plans

Stores the human-selected route and angle plan.

This is the missing user-in-the-loop control layer.

The user can create multiple script plans from the same selected unit and research inventory.

Fields:

```text
id
parent_script_plan_id nullable
information_gatherer_run_id nullable
selected_unit_id
user_id
brand_kit_id
brand_username
selected_route
plan_name
angle_notes
central_gap
intended_payoff
route_structure
status: draft | ready_for_outline | compiled | archived
metadata
created_at
updated_at
```

### article_script_plan_sections

Stores the expanded JSON structure for the selected route.

The right-hand builder panel should render these rows.

Fields:

```text
id
script_plan_id
user_id
section_id
canonical_section_type
section_order
section_label
section_job
human_notes
must_include
must_withhold
open_loop_notes
payoff_role
metadata
created_at
updated_at
```

### article_script_plan_section_items

Stores drag-and-drop assignments into route sections.

The user can assign an inventory item, evidence packet, source document, or their own typed instruction.

Fields:

```text
id
script_plan_section_id
script_plan_id
user_id
research_inventory_item_id nullable
evidence_packet_id nullable
source_document_id nullable
user_added_text nullable
assignment_role: primary | supporting | example | contrast | must_include | withhold | payoff | context
sort_order
human_instruction
metadata
created_at
updated_at
```

The Outliner should compile from `article_script_plans`, `article_script_plan_sections`, and `article_script_plan_section_items`.

It should not decide the route or invent the angle.

### article_outline_runs

Stores compiled section planning.

In the new builder flow, this is downstream of the human script plan.

Fields:

```text
id
selected_unit_id
information_gatherer_run_id
user_id
brand_kit_id
brand_username
selected_route
route_rationale
section_sequence
section_plans
assigned_evidence_packet_ids
validation_payload
status
model
usage_payload
cost_event_id
created_at
updated_at
```

### article_section_runs

Stores section writer and validator attempts.

Fields:

```text
id
selected_unit_id
outline_run_id
user_id
brand_kit_id
brand_username
section_id
section_type
attempt_number
writer_input_payload
writer_output_payload
validator_output_payload
accepted_state_delta
status: drafted | accepted | rejected | human_review_required
model
usage_payload
cost_event_id
created_at
updated_at
```

### article_cost_events

Stores cost events for this writing system.

This can wrap the existing `cost_ledger` table and attach article-specific metadata.

Fields:

```text
id
user_id
brand_kit_id
brand_username
selected_unit_id nullable
discovery_search_id nullable
cost_ledger_id nullable
stage
provider
operation
model_or_tool
input_tokens
output_tokens
cache_creation_input_tokens
cache_read_input_tokens
search_count
url_count
estimated_cost_usd
metadata
created_at
```

Required cost stages:

```text
topic_discovery
paa_discovery
source_retrieval
information_gatherer
outliner
plan_validator
section_writer
section_validator
whole_piece_validator
```

### article_generation_steps

Stores each external generation or tool-call boundary.

This is the audit trail for "what actually fired": provider, model/tool,
request payload, response payload, usage, retry state, cache usage, and cost
linkage. It prevents the system from passing a smoke test only because local
files happened to exist.

Fields:

```text
id
user_id
brand_kit_id
brand_profile_id
brand_username
selected_unit_id nullable
writing_run_id nullable
discovery_search_id nullable
stage
step_type
step_order
target_table
target_id
provider
model_or_tool
status: queued | running | succeeded | retrying | failed | cancelled | human_review_required
attempt_number
max_attempts
next_retry_at
request_payload
response_payload
usage_payload
telemetry
cost_event_id nullable
error
started_at
completed_at
created_at
updated_at
```

## Reuse Rules

### Discovery Reuse

If a user repeats the same search, the interface should show prior saved results first.

The user can then:

```text
select an old topic/question
refresh the search
run a new search variation
archive irrelevant candidates
```

### PAA Reuse

SERP PAA questions should be saved, even when they came from a live fallback.

If the same PAA question is found again, increment discovery metadata rather than creating a duplicate question.

### Source Reuse

If the selected unit requires a URL already stored in `article_source_documents`, reuse the existing full document when:

```text
canonical_url matches
source_hash matches
document is not stale
content_truncated is false
```

If the document is stale or truncated, retrieve again and store a new version.

### Run Reuse

A previous Information Gatherer output can be reused only if:

```text
same selected_unit_id
same source_document_ids
same gatherer schema version
same route contract version where relevant
no source document is stale
```

Otherwise, create a new gatherer run.

## Interface Implications

The interface needs two separate entry points.

### Topic Discovery UI

Shows:

```text
previous topic searches
topic candidates
initial extracts
source previews
status
selected before / not selected
```

User action:

```text
select topic candidate
create selected_unit
retrieve full sources
```

### PAA Discovery UI

Shows:

```text
previous PAA searches
top-level keywords
saved PAA questions
initial snippets/extracts
used/selected status
```

User action:

```text
select one or more questions
create one selected_unit per question
retrieve answer sources per selected_unit
```

Bulk selection creates multiple independent runs.

## Existing Code To Learn From

Useful existing pieces:

```text
api/studio/paa-themes.js
api/lib/serpResearch.js -> googleRelatedQuestions()
supabase/migrations/20260414_used_paa_questions.sql
supabase/migrations/20260423e_research_contexts_and_monitors.sql
supabase/migrations/20260428_master_narrative_engine.sql
supabase/migrations/20260428b_master_narrative_topic_candidates.sql
api/lib/costLogger.js
```

Do not blindly copy the Fichtean tables.

They are script/narrative-oriented and include concepts that do not map cleanly to article writing.

Reuse the durable ideas:

```text
saved questions
research runs
human-selectable candidates
source caching
cost logging
RLS by user/brand
```

Redesign the table names and payloads around this article-writing system.

## Migration Readiness Checklist

Before writing the migration, confirm:

```text
1. Table names are acceptable.
2. Topic and PAA workflows are separate enough.
3. discovery_extracts are durable but not writer evidence.
4. selected_units are the one-run-per-topic/question boundary.
5. source_documents can be reused across runs.
6. evidence_packets are the Outliner bridge.
7. cost events can either extend cost_ledger or mirror it.
8. RLS policy should be user-owned with brand scoping.
9. article_paa_questions can link back to frequently_asked_questions.
10. article_topic_candidates can link back to brand_topics / brand_topics_seen.
11. article_discovery_searches can link back to research_contexts where a cached context was reused.
12. article_generation_steps captures every provider/tool/model call needed to diagnose failed smoke tests.
```
