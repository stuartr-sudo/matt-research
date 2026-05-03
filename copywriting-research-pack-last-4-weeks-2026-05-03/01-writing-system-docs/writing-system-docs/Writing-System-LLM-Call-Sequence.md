# Writing System LLM Call Sequence

This document defines the exact LLM call sequence for the article writing system.

Purpose:

```text
Make every model call, input object, output object, validator, retry rule, and stop condition explicit before implementation.
```

This is not implementation code.

This is the call map that must be confirmed before building the runner.

## 1. Critical Correction

The existing docs define the architecture and contracts.

They do not yet create an executable pipeline.

No future test should be called a system smoke test unless it proves:

- a real model call happened,
- the model name was recorded,
- the exact system prompt was recorded,
- the exact user prompt was recorded,
- the raw model response was recorded,
- the parsed output was validated,
- deterministic checks ran,
- the next stage consumed the validated output.

## 2. Model Configuration Slots

These are proposed slots, not final configuration.

The user should confirm these before implementation.

| Stage | Proposed model slot | Reason |
| --- | --- | --- |
| Information Gatherer | `gatherer_model` | Needs careful extraction and route scoring, not prose brilliance. |
| Route + Structure Outliner | `outliner_model` | Needs strong structural reasoning. |
| Plan Validator | `validator_model` | Needs strict contract checking. Could be cheaper than writer if reliable. |
| Section Writer | `section_writer_model` | Needs the strongest prose + instruction-following model. |
| Section Validator | `validator_model` | Same validator model as plan validator unless testing shows otherwise. |
| Whole-Piece Validator | `validator_model` or `whole_piece_validator_model` | Needs global structural judgment. |

Current likely first configuration:

```text
gatherer_model: claude-sonnet-4-6
outliner_model: claude-opus-4-7
validator_model: claude-sonnet-4-6
section_writer_model: claude-opus-4-7
whole_piece_validator_model: claude-opus-4-7 or claude-sonnet-4-6
```

These are not locked.

They exist so the implementation cannot silently use the wrong model.

## 3. Anthropic Prompt Caching Requirement

When a stage uses Anthropic, especially `section_writer_model: claude-opus-4-7`, the runner must support Anthropic prompt caching.

The dedicated caching contract is:

[Writing-System-Anthropic-Caching.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Anthropic-Caching.md)

The existing Fichtean setup already uses this pattern in:

- [api/lib/briefDistiller.js](/Users/stuarta/stitch/api/lib/briefDistiller.js)
- [api/lib/audienceResearchEngine.js](/Users/stuarta/stitch/api/lib/audienceResearchEngine.js)
- [api/lib/llmProvider.js](/Users/stuarta/stitch/api/lib/llmProvider.js)

The required Anthropic system format is:

```js
system: [
  {
    type: 'text',
    text: stablePromptText,
    cache_control: { type: 'ephemeral' },
  },
]
```

For the Section Writer loop, `stablePromptText` must be byte-identical across section calls in the same run whenever possible.

Cached stable blocks should include:

```text
Section Writer system prompt
route style document
route section contract
route implementation boundary
Zod/output contract summary
prohibited language rules
global craft rules that do not change per section
```

Dynamic blocks must not be placed inside the cached stable text:

```text
current section plan
assigned source material
assigned concrete images
running state
previous section summary
previous section text tail
validator feedback
```

Every Anthropic execution record must log:

```text
usage.input_tokens
usage.output_tokens
usage.cache_creation_input_tokens
usage.cache_read_input_tokens
```

If `claude-opus-4-7` is used and the execution record cannot prove which model was called, the run is invalid.

## 4. Shared Prohibited Language Rules

Every writer and validator stage must receive the current prohibited language rules.

The source document for this prototype is:

[Writing-System-Prohibited-Language.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Prohibited-Language.md)

These rules are derived from:

[api/lib/fichteanWriter/core/craftRules.js](/Users/stuarta/stitch/api/lib/fichteanWriter/core/craftRules.js)

The implementation must check at least:

```text
universal banned phrases
banned openers
AI cliches
CTA patterns when CTA is not allowed or is premature
selling patterns when the article is not meant to sell
hedging words in headline, first sentence, and last sentence
sentence length constraints where enabled
semicolon / "which" clause constraints where enabled
```

These checks should run deterministically before an LLM validator is trusted.

## 5. Non-LLM Research Acquisition

This happens before the Information Gatherer LLM call.

It is not itself an article-writing LLM call.

It has two phases:

```text
Discovery candidates
-> human approval
-> full retrieval of approved sources
```

Discovery excerpts are for human review only.

The Information Gatherer must only receive full retrieved content from approved sources.

### Inputs

```text
topic_or_assignment
brand_context_request
available_local_sources
external_research_allowed
factual_boundaries
```

### Tools

Possible sources:

- local files,
- EXA,
- SERP API,
- browser search,
- user-provided source material.

Implemented content-research stage:

[Writing-System-Content-Researcher.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Content-Researcher.md)

Persistence contract:

[Writing-System-Supabase-Persistence-Contract.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Supabase-Persistence-Contract.md)

Production stages should read and write Supabase records. Local artifact folders are only smoke-test outputs.

### Discovery Outputs

```text
discovery_candidates[]
research_log[]
raw_context
telemetry
```

Each candidate includes a short `excerpt_for_human_review`.

That excerpt is not source material for the writer.

### Full Retrieval Outputs

```text
source_material[]
retrieval_log[]
raw_context
telemetry
```

### Must Record

Every research run must record:

- tool used,
- query,
- timestamp,
- source URL or local path,
- candidate id assigned during discovery,
- source id assigned after retrieval,
- approval status,
- excerpt for review during discovery,
- full retrieved content after approval,
- whether source is legal / regulatory / brand / audience / other.

### Stop Conditions

Stop before Information Gatherer if:

- discovery candidates have not been approved,
- approved sources have not been retrieved in full,
- the topic is legal, medical, financial, or otherwise high-risk and no authoritative source exists,
- the source material is too thin for the selected route,
- external research was required but unavailable.

## 6. LLM Call 1: Information Gatherer

### Purpose

Extract usable material and score all six route flows.

The Information Gatherer does not write or outline.

### Model Slot

```text
gatherer_model
```

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
1. Information Gatherer / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
1. Information Gatherer / User Prompt
```

### Input Object

```js
InformationGathererInputSchema
```

Required fields:

```text
article_mode
topic_or_assignment
source_material
debono_schwartz_research
brand_voice_constraints
factual_boundaries
```

### Output Object

```js
InformationGathererOutputSchema
```

Required output includes:

```text
source_references
extracted_facts
strongest_details
concrete_noun_image_candidates
emotional_moments
conflict_candidates
pressure / stakes candidates
transformation_candidates
open_loop_candidates
payoff_candidates
route_evidence
weak_or_unusable_material
uncertainty_flags
```

### Deterministic Post-Checks

- output parses as JSON,
- output validates against schema,
- `route_evidence.length === 6`,
- each allowed route appears exactly once,
- every factual claim has at least one source id,
- uncertainty flags exist for high-risk topics,
- no article prose appears.

### LLM Judge Needed?

No, not before deterministic checks.

Optional judge can assess quality of extraction later, but must not replace schema checks.

### Continue Condition

Continue to Outliner only if:

```text
InformationGathererOutputSchema passes
AND selected/prototype route has sufficient support
AND source material is sufficient
```

### Human Review Required If

- route support is weak,
- source material is insufficient,
- legal/financial/medical uncertainty is high,
- gathered facts are too thin to support payoff.

## 7. LLM Call 2: Route + Structure Outliner

### Purpose

Create the article execution plan.

The Outliner does not write body copy.

### Model Slot

```text
outliner_model
```

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
2. Route + Structure Outliner / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
2. Route + Structure Outliner / User Prompt
```

### Input Object

```text
information_gatherer_output
canonical_section_map
route_style_document
route_section_contract
writing_system_script_groups
audience_context
brand_voice_constraints
factual_boundaries
prohibited_language_rules
```

### Output Object

```js
OutlinerOutputSchema
```

Required output includes:

```text
run_id
global_constants
packaging_headline_promise
section_sequence
section_plans
overall_reveal_withhold_plan
overall_open_loop_plan
evidence_assignment_notes
```

### Route-Specific Requirements

For I-Type -> D-Type Explainer:

```text
packaging_headline_promise is metadata only
section_sequence contains body sections only
first body section is hook_entry_point
setup_starting_state comes before curiosity_transition
curiosity_transition includes I->D movement
payoff_resolution closes central loop
```

### Deterministic Post-Checks

- output parses as JSON,
- output validates against schema,
- `selected_route` is allowed,
- `section_sequence` does not include Packaging / Headline Promise,
- section ids are unique,
- every section plan appears in sequence,
- `required_source_ids` are subsets of `assigned_source_ids`,
- every section has assigned concrete image ids,
- open loop ids are valid,
- central loop has planned closure,
- withheld facts have reveal sections.

### Continue Condition

Continue to Plan Validator only if deterministic schema checks pass.

### Human Review Required If

- the Outliner invents facts,
- the Outliner changes route sequence,
- the Outliner leaves section purposes vague,
- the Outliner cannot define payoff,
- the Outliner cannot map reveal / withhold logic.

## 8. LLM Call 3: Plan Validator

### Purpose

Judge whether the Outliner output is structurally usable before writing begins.

The Plan Validator does not write or repair prose.

### Model Slot

```text
validator_model
```

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
3. Plan Validator / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
3. Plan Validator / User Prompt
```

### Input Object

```text
outliner_output
route_section_contract
implementation_boundary
zod_contract_summary
deterministic_check_report
prohibited_language_rules
```

### Output Object

```js
PlanValidatorResultSchema
```

Required output includes:

```text
status
structural_failures
missing_required_fields
inconsistency_notes
repair_instructions
human_review_required
```

### Deterministic Pre-Checks

Run deterministic checks before this LLM call.

Do not ask the LLM to discover missing required fields that code can detect.

### Continue Condition

Continue to Section Writer only if:

```text
status === "pass"
AND human_review_required === false
```

### Retry Rule

If plan validation fails:

```text
send repair instructions to Outliner
allow 1 automatic Outliner repair
then run Plan Validator again
```

If it fails twice:

```text
human review required
```

## 9. Non-LLM Step: Initialize Running State

This is deterministic.

No LLM call.

### Input

```text
run_id
outliner_output
plan_validator_result
```

### Output

```js
RunningStateSchema
```

Initial fields:

```text
completed_sections: []
open_loops: []
closed_loops: []
revealed_facts: []
withheld_facts: from reveal/withhold plan
pressure_or_stakes_thread_status: initial status from global constants
emotional_thread_status: initial status from global constants
transformation_progress: initial before-state
previous_section_summary: ""
```

## 10. Step 5: Section Writer Loop

This is the core loop.

It is not one writer call.

It is a deterministic loop that repeatedly builds a section-specific writer input, calls the Section Writer for exactly one section, validates that output, updates state only after acceptance, and then moves to the next section.

The Section Writer call inside this loop repeats once per body section.

### Purpose

Write exactly one body section.

The Section Writer does not choose structure.

### Model Slot

```text
section_writer_model
```

Default prototype target:

```text
claude-opus-4-7
```

When Anthropic is used, the Section Writer loop must use prompt caching as defined in section 3.

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
4. Section Writer / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
4. Section Writer / User Prompt
```

### Input Object

```js
SectionWriterInputSchema
```

Required input includes:

```text
run_id
cached_constants
current_section_plan
assigned_source_material
assigned_concrete_images
running_state
previous_section_summary
previous_section_text_tail
validator_feedback
output_requirements
prohibited_language_rules
```

### Output Object

```js
SectionWriterOutputSchema
```

Required output includes:

```text
run_id
section_id
section_markdown
section_trace
used_source_ids
unused_required_source_explanations
concrete_noun_imagery_usage
revealed_facts
withheld_facts_maintained
open_loops_opened
open_loops_closed
pressure_or_stakes_thread_update
emotional_thread_update
transformation_update
next_section_handoff
state_delta
```

### Deterministic Post-Checks

- output parses as JSON,
- output validates against schema,
- `section_id` matches current section,
- `section_markdown` includes Markdown heading,
- `used_source_ids` are subset of assigned source ids,
- required source ids are used or explained,
- forbidden withheld facts do not appear,
- prohibited phrases are absent,
- prohibited openers are absent,
- AI cliches are absent,
- hedging words are absent from restricted locations,
- required reveal items appear,
- concrete usage references assigned image ids,
- required concrete image ids appear,
- all opened loop ids exist,
- output contains only current section.

### Continue Condition

Continue to Section Validator only if deterministic checks pass.

### Failure Before Validator

If deterministic parsing or schema validation fails:

```text
retry same Section Writer call once with deterministic failure feedback
```

If it fails again:

```text
human review required
```

### Loop Algorithm

```text
for section_plan in outliner_output.section_sequence:
  retry_count = 0
  running_state_before_section = current_running_state

  while retry_count <= 1:
    build SectionWriterInput from:
      - cached_constants
      - current section_plan
      - assigned source material
      - assigned concrete images
      - running_state_before_section
      - previous accepted section summary
      - previous accepted section text tail
      - validator feedback if retry
      - prohibited language rules

    run deterministic input checks

    call Section Writer LLM
      - model must be recorded
      - prompts must be recorded
      - Anthropic cache usage must be recorded when applicable

    parse SectionWriterOutput
    run deterministic output checks

    if deterministic output checks fail:
      retry_count += 1
      validator_feedback = deterministic failure report
      continue

    call Section Validator LLM

    if Section Validator passes:
      apply accepted_state_delta deterministically
      save accepted section output
      break to next section

    if Section Validator returns structural_failure:
      stop the writer loop
      require human review or Outliner repair

    retry_count += 1
    validator_feedback = Section Validator retry_feedback

  if retry_count > 1:
    stop the writer loop
    require human review
```

The article assembler is not reached until every body section has an accepted Section Validator result.

## 11. LLM Call 5: Section Validator

This call repeats after every Section Writer output.

### Purpose

Judge whether the written section satisfies the section contract.

### Model Slot

```text
validator_model
```

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
5. Section Validator / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
5. Section Validator / User Prompt
```

### Input Object

```text
current_section_plan
section_writer_output
running_state_before_section
cached_constants
deterministic_validation_rules
structural_failure_rules
deterministic_check_report
prohibited_language_rules
```

### Output Object

```js
SectionValidatorResultSchema
```

Required output includes:

```text
run_id
section_id
status
deterministic_failures
contract_failures
concrete_noun_imagery_failures
prohibited_language_failures
structural_failure
retry_feedback
human_review_required
accepted_state_delta
```

### Continue Condition

If:

```text
status === "pass"
AND accepted_state_delta exists
```

then proceed to deterministic Running State Update.

### Retry Rule

If section validation fails:

```text
send retry_feedback to Section Writer
allow 1 automatic retry for that section
run Section Validator again
```

If retry fails:

```text
human review required
```

If `structural_failure === true`:

```text
stop section loop
return to Outliner or human review
```

## 12. Non-LLM Step: Running State Update

This is deterministic.

No LLM call.

### Input

```text
running_state_before_section
accepted_state_delta
section_writer_output
section_validator_result
```

### Output

```js
RunningStateSchema
```

### Deterministic Checks

- only accepted sections update `completed_sections`,
- closed loops move from `open_loops` to `closed_loops`,
- revealed facts move out of `withheld_facts`,
- previous section summary updates,
- pressure / emotional / transformation statuses update.

### Continue Condition

If more body sections remain:

```text
build next SectionWriterInput
call Section Writer
```

If no body sections remain:

```text
assemble article
```

## 13. Non-LLM Step: Article Assembler

This is deterministic.

No LLM call.

### Input

```text
packaging_headline_promise
accepted_section_outputs[]
```

### Output

```text
assembled_article_markdown
section_output_index
```

### Assembly Rule

Use `section_markdown` exactly as accepted.

Do not rewrite headings.

Do not edit prose.

Do not add transitions.

## 14. LLM Call 6: Whole-Piece Validator

### Purpose

Validate the complete assembled article.

### Model Slot

```text
whole_piece_validator_model
```

### System Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
6. Whole-Piece Validator / System Prompt
```

### User Prompt Source

[Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md), section:

```text
6. Whole-Piece Validator / User Prompt
```

### Input Object

```text
assembled_article
outliner_output
final_running_state
packaging_headline_promise
structural_failure_rules
trust_ethics_rules
deterministic_check_report
prohibited_language_rules
```

### Output Object

```js
WholePieceValidatorResultSchema
```

Required output includes:

```text
run_id
status
structural_failures
prose_polish_failures
open_loop_report
promise_payoff_report
trust_report
revision_target
human_review_required
```

### Continue Condition

If:

```text
status === "pass"
```

then article passes structural validation.

If:

```text
status === "fail"
AND revision_target.target_type === "section"
```

then route to targeted section revision if retry limits allow.

If:

```text
revision_target.target_type === "plan"
OR human_review_required === true
```

then stop for human review.

## 15. Required Logging For Every LLM Call

Every LLM call must produce an execution record.

```js
{
  call_id: string,
  run_id: string,
  stage: string,
  model: string,
  provider: string,
  started_at: string,
  completed_at: string,
  system_prompt_path: string,
  user_prompt_path: string,
  input_artifact_path: string,
  raw_response_path: string,
  parsed_output_path: string,
  schema_name: string,
  schema_validation_status: 'pass' | 'fail',
  deterministic_validation_status: 'pass' | 'fail',
  retry_of_call_id: string | null,
  usage: object | null,
  cache_creation_input_tokens: number,
  cache_read_input_tokens: number,
  error: string | null
}
```

No artifact should be treated as a valid stage output unless it has this execution record.

## 16. Required Directory Layout For Runs

Proposed local run structure:

```text
writing-system-runs/
  {run_id}/
    00-discovery/
      discovery-candidates.json
      approval-template.json
      research-log.json
      research-context.json
    01-retrieval/
      sources.json
      retrieval-log.json
      research-context.json
      quality-report.json
    02-information-gatherer/
      input.json
      system-prompt.txt
      user-prompt.txt
      raw-response.json
      parsed-output.json
      validation.json
      execution-record.json
    03-outliner/
      input.json
      system-prompt.txt
      user-prompt.txt
      raw-response.json
      parsed-output.json
      validation.json
      execution-record.json
    04-plan-validator/
      input.json
      system-prompt.txt
      user-prompt.txt
      raw-response.json
      parsed-output.json
      validation.json
      execution-record.json
    05-sections/
      sec_001_hook/
        writer-stable-cached-system-prompt.txt
        writer-input.json
        writer-system-prompt.txt
        writer-user-prompt.txt
        writer-raw-response.json
        writer-parsed-output.json
        writer-validation.json
        writer-execution-record.json
        validator-input.json
        validator-system-prompt.txt
        validator-user-prompt.txt
        validator-raw-response.json
        validator-parsed-output.json
        validator-execution-record.json
      sec_002_orientation/
        ...
    06-assembled/
      article.md
      section-index.json
    07-whole-piece-validator/
      input.json
      system-prompt.txt
      user-prompt.txt
      raw-response.json
      parsed-output.json
      validation.json
      execution-record.json
```

## 17. Sequence Summary

```text
0. Discovery                     non-LLM/tooling
1. Human source approval         user/interface
2. Full source retrieval         non-LLM/tooling
3. Information Gatherer          LLM
4. Outliner                      LLM
5. Plan Validator                LLM
6. Initialize Running State      non-LLM
7. Section Writer Loop           repeated writer -> validator -> state update per body section
8. Section Validator             LLM, called inside Step 7 for each section attempt
9. Running State Update          non-LLM, called inside Step 7 after accepted section
10. Article Assembler            non-LLM
11. Whole-Piece Validator        LLM
```

## 18. Confirmation Needed Before Configuration

The user should confirm:

1. Which provider/model to use for each model slot.
2. Which interface should handle source approval between discovery and full retrieval.
3. Whether validators should be LLM calls, deterministic code, or both.
4. Whether all outputs should be strict JSON only.
5. Whether Section Writer should receive full previous text tail or only previous summary.
6. Whether failed sections get exactly one retry, as currently specified.
7. Whether runs should be stored as local files first before database integration.
8. Whether the prohibited language list should be imported directly from `craftRules.js` or copied into a dedicated writing-system module.
9. Whether Anthropic calls should use direct SDK/tool-use schemas or the existing `callLlm` provider wrapper.

Do not build the runner until this sequence is approved.
