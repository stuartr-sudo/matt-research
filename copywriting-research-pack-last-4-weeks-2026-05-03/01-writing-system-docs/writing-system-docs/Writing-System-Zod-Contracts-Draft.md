# Writing System Zod Contracts Draft

This is a Zod-ready contract draft for the article writing system.

It is not prompt text.

It is not wired into the app.

It translates the stage input/output tables from [Writing-System-Technical-Framework.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Technical-Framework.md) into schema-shaped contracts.

Important implementation note:

The current repo uses `zod` v3.23.8. If these schemas are later used for tool/function schemas, use the repo's current `zod-to-json-schema` path unless the project upgrades to Zod v4.

## 1. Schema Design Goals

The schemas should make the pipeline enforceable:

- the writer cannot invent structure,
- the outliner must produce section-level plans,
- reveal / withhold planning exists both globally and per section,
- open-loop planning exists both globally and per section,
- the writer returns trace data, not just prose,
- every section returns Markdown as its section draft,
- concrete usage can be validated,
- state is explicit and updated only after accepted sections,
- structural failures stop the loop instead of producing more prose.

## 2. Core Enums

These are the stable controlled vocabularies.

```js
import { z } from 'zod';

export const ArticleModeSchema = z.literal('article');

export const DeBonoHatSchema = z.enum([
  'white',
  'red',
  'black',
  'yellow',
  'green',
  'blue',
]);

export const SchwartzAwarenessStageSchema = z.enum([
  'unaware',
  'problem_aware',
  'solution_aware',
  'product_aware',
  'most_aware',
]);

export const CanonicalSectionTypeSchema = z.enum([
  'research_selection_route_choice',
  'packaging_headline_promise',
  'hook_entry_point',
  'orientation_so_what',
  'curiosity_transition',
  'setup_starting_state',
  'care_conflict_stakes',
  'causal_movement',
  'proof_context_mechanism',
  'examples_mini_stories',
  'complication_escalation_reversal',
  'open_loops_reengagement',
  'final_build',
  'payoff_resolution',
  'exit_cta',
]);

export const RouteFlowSchema = z.enum([
  'i_type_to_d_type_explainer',
  'd_type_to_i_type_investigative_backtrack',
  'news_presenting_hard_lead',
  'counter_intuitive_insight',
  'transformation_story',
  'framework_list_explainer',
]);

export const ValidationStatusSchema = z.enum([
  'pass',
  'fail',
  'blocked_for_human_review',
]);

export const FailureTypeSchema = z.enum([
  'structural',
  'prose',
  'deterministic',
  'contract',
  'source_material',
]);
```

## 3. Shared Schemas

These objects are reused across stages.

```js
export const SourceReferenceSchema = z.object({
  source_id: z.string().min(1),
  source_type: z.string().min(1),
  title: z.string().optional(),
  url: z.string().url().optional(),
  locator: z.string().optional(),
  reliability_note: z.string().optional(),
});

export const SourceBackedClaimSchema = z.object({
  claim_id: z.string().min(1),
  text: z.string().min(1),
  source_ids: z.array(z.string().min(1)).min(1),
  confidence: z.enum(['verified', 'likely', 'uncertain', 'disputed']),
  notes: z.string().optional(),
});

export const ConcreteImageCandidateSchema = z.object({
  image_id: z.string().min(1),
  kind: z.enum(['noun', 'object', 'place', 'gesture', 'scene', 'sensory_detail', 'visual_detail']),
  text: z.string().min(1),
  source_ids: z.array(z.string().min(1)).default([]),
  why_useful: z.string().min(1),
});

export const GapFocusTypeSchema = z.enum([
  'question',
  'trending_topic',
  'popular_topic',
  'evergreen_topic',
  'contradiction',
  'missing_cause',
  'unresolved_consequence',
  'decision_pressure',
  'pattern_to_explain',
]);

export const GapFocusSchema = z.object({
  focus_id: z.string().min(1),
  focus_type: GapFocusTypeSchema,
  focus_statement: z.string().min(1),
  missing_piece: z.string().min(1),
});

export const TechniqueReferenceSchema = z.object({
  technique_reference_id: z.string().min(1),
  technique_name: z.string().min(1),
  source_group_heading: z.string().min(1),
  source_detail: z.string().min(1),
  why_relevant_to_section: z.string().min(1),
  how_writer_should_use_it: z.string().min(1),
});

export const AudienceContextSchema = z.object({
  hat_lens: DeBonoHatSchema,
  awareness_stage: SchwartzAwarenessStageSchema,
  audience_knowledge: z.string().min(1),
  audience_pain: z.string().optional(),
  audience_curiosity: z.string().optional(),
  likely_entry_point: z.string().min(1),
  objections_or_resistance: z.array(z.string()).default([]),
  emotional_evidence: z.array(z.string()).default([]),
  decision_context: z.string().optional(),
});

export const BrandVoiceConstraintsSchema = z.object({
  voice_summary: z.string().optional(),
  style_rules: z.array(z.string()).default([]),
  prohibited_phrases: z.array(z.string()).default([]),
  prohibited_openers: z.array(z.string()).default([]),
  forbidden_terms: z.array(z.string()).default([]),
  ai_cliches: z.array(z.string()).default([]),
  cta_patterns: z.array(z.string()).default([]),
  selling_patterns: z.array(z.string()).default([]),
  hedging_words: z.array(z.string()).default([]),
  required_terms: z.array(z.string()).default([]),
});

export const ProhibitedLanguageRulesSchema = z.object({
  source_ref: z.string().min(1),
  universal_banned_phrases: z.array(z.string()).default([]),
  banned_openers: z.array(z.string()).default([]),
  ai_cliches: z.array(z.string()).default([]),
  cta_patterns: z.array(z.string()).default([]),
  selling_patterns: z.array(z.string()).default([]),
  hedging_words: z.array(z.string()).default([]),
  sentence_rules: z.object({
    max_words_per_sentence: z.number().int().positive().optional(),
    no_semicolons: z.boolean().default(true),
    no_which_clauses: z.boolean().default(true),
    prefer_fragments: z.boolean().default(true),
  }).default({}),
  restricted_hedging_locations: z.array(z.enum([
    'headline',
    'section_first_sentence',
    'section_last_sentence',
  ])).default(['headline', 'section_first_sentence', 'section_last_sentence']),
  cta_allowed_section_types: z.array(CanonicalSectionTypeSchema).default(['exit_cta']),
  selling_allowed: z.boolean().default(false),
  legal_uncertainty_exception_note: z.string().optional(),
});

export const FactualBoundariesSchema = z.object({
  verified_claim_ids: z.array(z.string()).default([]),
  uncertain_claim_ids: z.array(z.string()).default([]),
  disputed_claim_ids: z.array(z.string()).default([]),
  off_limits_claim_ids: z.array(z.string()).default([]),
  verification_notes: z.array(z.string()).default([]),
});

export const EmotionalThreadSchema = z.object({
  status: z.enum(['present', 'not_applicable']),
  thread: z.string().optional(),
  evidence_source_ids: z.array(z.string()).default([]),
  reason_if_not_applicable: z.string().optional(),
});
```

## 4. Information Gatherer Contracts

### Information Gatherer Input

```js
export const InformationGathererInputSchema = z.object({
  article_mode: ArticleModeSchema,
  topic_or_assignment: z.string().min(1),
  source_material: z.array(z.object({
    source_id: z.string().min(1),
    source_type: z.string().min(1),
    content: z.string().min(1),
    title: z.string().optional(),
    url: z.string().url().optional(),
  })).min(1),
  debono_schwartz_research: AudienceContextSchema,
  brand_voice_constraints: BrandVoiceConstraintsSchema.default({}),
  factual_boundaries: FactualBoundariesSchema.default({}),
});
```

### Information Gatherer Output

```js
export const RouteEvidenceSchema = z.object({
  route: RouteFlowSchema,
  support_level: z.enum(['strong', 'moderate', 'weak', 'not_supported']),
  evidence: z.array(z.string()).default([]),
  risks: z.array(z.string()).default([]),
});

export const PackagingHeadlinePromiseSchema = z.object({
  headline_candidates: z.array(z.string().min(1)).min(1),
  subheading_candidates: z.array(z.string().min(1)).default([]),
  visible_topic: z.string().min(1),
  promise_of_payoff: z.string().min(1),
  unresolved_focus: GapFocusSchema,
  why_not_clickbait: z.string().min(1),
  image_text_notes: z.array(z.string()).default([]),
});

export const InformationGathererOutputSchema = z.object({
  article_mode: ArticleModeSchema,
  source_references: z.array(SourceReferenceSchema).min(1),
  extracted_facts: z.array(SourceBackedClaimSchema).default([]),
  strongest_details: z.array(SourceBackedClaimSchema).default([]),
  concrete_noun_image_candidates: z.array(ConcreteImageCandidateSchema).default([]),
  emotional_moments: z.array(SourceBackedClaimSchema).default([]),
  conflict_candidates: z.array(SourceBackedClaimSchema).default([]),
  stakes_candidates: z.array(SourceBackedClaimSchema).default([]),
  transformation_candidates: z.array(z.object({
    transformation_id: z.string().min(1),
    from_state: z.string().min(1),
    to_state: z.string().min(1),
    source_ids: z.array(z.string()).default([]),
  })).default([]),
  open_loop_candidates: z.array(z.object({
    loop_candidate_id: z.string().min(1),
    focus: GapFocusSchema,
    source_ids: z.array(z.string()).default([]),
  })).default([]),
  payoff_candidates: z.array(z.object({
    payoff_candidate_id: z.string().min(1),
    payoff: z.string().min(1),
    answers_loop_candidate_ids: z.array(z.string()).default([]),
    source_ids: z.array(z.string()).default([]),
  })).default([]),
  route_evidence: z.array(RouteEvidenceSchema).length(6),
  weak_or_unusable_material: z.array(z.object({
    material: z.string().min(1),
    reason: z.string().min(1),
  })).default([]),
  uncertainty_flags: z.array(z.object({
    item_id: z.string().min(1),
    issue: z.string().min(1),
    severity: z.enum(['low', 'medium', 'high']),
  })).default([]),
});
```

## 5. Outliner Contracts

The outliner creates both global constants and section-level execution plans.

### Reveal / Withhold And Open Loop Schemas

```js
export const RevealWithholdItemSchema = z.object({
  item_id: z.string().min(1),
  fact_or_answer: z.string().min(1),
  status: z.enum(['reveal_now', 'withhold_until_later', 'already_revealed']),
  reveal_section_id: z.string().optional(),
  source_ids: z.array(z.string()).default([]),
});

export const OpenLoopSchema = z.object({
  loop_id: z.string().min(1),
  focus: GapFocusSchema,
  opens_in_section_id: z.string().min(1),
  carried_in_section_ids: z.array(z.string()).default([]),
  closes_in_section_id: z.string().optional(),
  closure_answer: z.string().optional(),
  importance: z.enum(['central', 'supporting', 'minor']),
});
```

### Section Plan

```js
export const SectionPlanSchema = z.object({
  section_id: z.string().min(1),
  canonical_section_type: CanonicalSectionTypeSchema,
  section_title_working: z.string().min(1),
  section_purpose: z.string().min(1),
  audience_state_entering: z.string().min(1),
  audience_state_leaving: z.string().min(1),
  research_group_headings: z.array(z.string().min(1)).default([]),
  technique_references: z.array(TechniqueReferenceSchema).default([]),
  assigned_source_ids: z.array(z.string()).default([]),
  required_source_ids: z.array(z.string()).default([]),
  assigned_concrete_image_ids: z.array(z.string()).min(1),
  required_concrete_image_ids: z.array(z.string()).default([]),
  concrete_imagery_instruction: z.string().min(1),
  reveal_withhold_items: z.array(RevealWithholdItemSchema).default([]),
  open_loop_actions: z.array(z.object({
    loop_id: z.string().min(1),
    action: z.enum(['open', 'carry', 'sharpen', 'partially_close', 'reframe', 'close']),
    instruction: z.string().min(1),
  })).default([]),
  must_reveal: z.array(z.string()).default([]),
  must_withhold: z.array(z.string()).default([]),
  must_not_do: z.array(z.string()).default([]),
  success_criteria: z.array(z.string()).min(1),
  target_word_range: z.object({
    min: z.number().int().positive(),
    max: z.number().int().positive(),
  }).optional(),
});
```

### Outliner Output

`packaging_headline_promise` is separate metadata.

`section_sequence` and `section_plans` contain only the body sections that the Section Writer loop will draft.

For this prototype, the first body section is Hook / Entry Point.

```js
export const GlobalConstantsSchema = z.object({
  article_mode: ArticleModeSchema,
  selected_route: RouteFlowSchema,
  route_rationale: z.string().min(1),
  global_arc: z.string().min(1),
  promise_of_payoff: z.string().min(1),
  final_payoff: z.string().min(1),
  central_gap_focus: GapFocusSchema,
  pressure_or_stakes_thread: z.string().min(1),
  emotional_thread: EmotionalThreadSchema,
  transformation: z.object({
    from_state: z.string().min(1),
    to_state: z.string().min(1),
  }),
  factual_boundaries: FactualBoundariesSchema,
  brand_voice_constraints: BrandVoiceConstraintsSchema,
  audience_context: AudienceContextSchema,
});

export const OutlinerOutputSchema = z.object({
  run_id: z.string().min(1),
  global_constants: GlobalConstantsSchema,
  packaging_headline_promise: PackagingHeadlinePromiseSchema,
  section_sequence: z.array(z.object({
    section_id: z.string().min(1),
    canonical_section_type: CanonicalSectionTypeSchema,
  })).min(1),
  section_plans: z.array(SectionPlanSchema).min(1),
  overall_reveal_withhold_plan: z.array(RevealWithholdItemSchema).default([]),
  overall_open_loop_plan: z.array(OpenLoopSchema).default([]),
  evidence_assignment_notes: z.array(z.string()).default([]),
});
```

## 6. Plan Validator Result

```js
export const PlanValidatorResultSchema = z.object({
  status: ValidationStatusSchema,
  structural_failures: z.array(z.object({
    failure_id: z.string().min(1),
    failure_type: FailureTypeSchema,
    message: z.string().min(1),
    affected_section_ids: z.array(z.string()).default([]),
  })).default([]),
  missing_required_fields: z.array(z.string()).default([]),
  inconsistency_notes: z.array(z.string()).default([]),
  repair_instructions: z.array(z.string()).default([]),
  human_review_required: z.boolean(),
});
```

## 7. Running State Schema

The system prompt must later explain what each value means. The schema only enforces shape.

```js
export const RunningStateSchema = z.object({
  run_id: z.string().min(1),
  completed_sections: z.array(z.string()).default([]),
  open_loops: z.array(OpenLoopSchema).default([]),
  closed_loops: z.array(OpenLoopSchema).default([]),
  revealed_facts: z.array(z.object({
    item_id: z.string().min(1),
    text: z.string().min(1),
    revealed_in_section_id: z.string().min(1),
  })).default([]),
  withheld_facts: z.array(z.object({
    item_id: z.string().min(1),
    text: z.string().min(1),
    intended_reveal_section_id: z.string().optional(),
  })).default([]),
  pressure_or_stakes_thread_status: z.string().min(1),
  emotional_thread_status: z.string().min(1),
  transformation_progress: z.string().min(1),
  previous_section_summary: z.string().default(''),
});
```

## 8. Section Writer Contracts

### Section Writer Input

```js
export const SectionWriterInputSchema = z.object({
  run_id: z.string().min(1),
  cached_constants: GlobalConstantsSchema,
  current_section_plan: SectionPlanSchema,
  assigned_source_material: z.array(SourceBackedClaimSchema).default([]),
  assigned_concrete_images: z.array(ConcreteImageCandidateSchema).default([]),
  running_state: RunningStateSchema,
  previous_section_summary: z.string().default(''),
  previous_section_text_tail: z.string().optional(),
  validator_feedback: z.array(z.string()).default([]),
  prohibited_language_rules: ProhibitedLanguageRulesSchema,
  output_requirements: z.object({
    output_kind: z.literal('article_section'),
    draft_format: z.literal('markdown'),
    include_markdown_heading: z.literal(true),
    require_trace: z.literal(true),
    require_state_delta: z.literal(true),
  }),
});
```

### Section Writer Output

```js
export const StateDeltaSchema = z.object({
  completed_section_id: z.string().min(1),
  opened_loop_ids: z.array(z.string()).default([]),
  closed_loop_ids: z.array(z.string()).default([]),
  revealed_fact_ids: z.array(z.string()).default([]),
  withheld_fact_ids_maintained: z.array(z.string()).default([]),
  pressure_or_stakes_thread_update: z.string().optional(),
  emotional_thread_update: z.string().optional(),
  transformation_update: z.string().optional(),
  previous_section_summary: z.string().min(1),
});

export const SectionWriterOutputSchema = z.object({
  run_id: z.string().min(1),
  section_id: z.string().min(1),
  section_markdown: z.string().min(1),
  section_trace: z.array(z.object({
    criterion: z.string().min(1),
    how_satisfied: z.string().min(1),
    draft_evidence: z.string().optional(),
  })).default([]),
  used_source_ids: z.array(z.string()).default([]),
  unused_required_source_explanations: z.array(z.object({
    source_id: z.string().min(1),
    reason_not_used: z.string().min(1),
  })).default([]),
  concrete_noun_imagery_usage: z.array(z.object({
    image_id: z.string().min(1),
    text_used: z.string().min(1),
    usage_type: z.enum(['noun', 'object', 'place', 'gesture', 'scene', 'sensory_detail', 'visual_detail']),
  })).min(1),
  revealed_facts: z.array(z.string()).default([]),
  withheld_facts_maintained: z.array(z.string()).default([]),
  open_loops_opened: z.array(z.string()).default([]),
  open_loops_closed: z.array(z.string()).default([]),
  pressure_or_stakes_thread_update: z.string().optional(),
  emotional_thread_update: z.string().optional(),
  transformation_update: z.string().optional(),
  next_section_handoff: z.string().min(1),
  state_delta: StateDeltaSchema,
});
```

## 9. Section Validator Result

```js
export const SectionValidatorResultSchema = z.object({
  run_id: z.string().min(1),
  section_id: z.string().min(1),
  status: ValidationStatusSchema,
  deterministic_failures: z.array(z.object({
    check: z.string().min(1),
    message: z.string().min(1),
  })).default([]),
  contract_failures: z.array(z.object({
    criterion: z.string().min(1),
    message: z.string().min(1),
  })).default([]),
  concrete_noun_imagery_failures: z.array(z.string()).default([]),
  prohibited_language_failures: z.array(z.object({
    rule_id: z.string().min(1),
    matched_text: z.string().min(1),
    location: z.string().min(1),
    message: z.string().min(1),
  })).default([]),
  structural_failure: z.boolean(),
  retry_feedback: z.array(z.string()).default([]),
  human_review_required: z.boolean(),
  accepted_state_delta: StateDeltaSchema.optional(),
});
```

## 10. Whole-Piece Validator Result

```js
export const WholePieceValidatorResultSchema = z.object({
  run_id: z.string().min(1),
  status: ValidationStatusSchema,
  structural_failures: z.array(z.object({
    failure_id: z.string().min(1),
    message: z.string().min(1),
    affected_section_ids: z.array(z.string()).default([]),
  })).default([]),
  prose_polish_failures: z.array(z.object({
    section_id: z.string().optional(),
    message: z.string().min(1),
  })).default([]),
  prohibited_language_failures: z.array(z.object({
    section_id: z.string().optional(),
    rule_id: z.string().min(1),
    matched_text: z.string().min(1),
    location: z.string().min(1),
    message: z.string().min(1),
  })).default([]),
  open_loop_report: z.object({
    unresolved_loop_ids: z.array(z.string()).default([]),
    intentionally_open_loop_ids: z.array(z.string()).default([]),
  }),
  promise_payoff_report: z.object({
    promise: z.string().min(1),
    payoff: z.string().min(1),
    aligned: z.boolean(),
    notes: z.string().optional(),
  }),
  trust_report: z.object({
    overpromised: z.boolean(),
    overstated_evidence: z.boolean(),
    underdelivered: z.boolean(),
    notes: z.string().optional(),
  }),
  revision_target: z.object({
    target_type: z.enum(['section', 'plan', 'human_review']),
    target_section_ids: z.array(z.string()).default([]),
    instruction: z.string().min(1),
  }).optional(),
  human_review_required: z.boolean(),
});
```

## 11. Deterministic Checks To Build Around These Schemas

These are the first deterministic validators implied by the contracts.

```text
Plan checks:
- all section ids are unique
- every section plan appears in the section sequence
- every section type is canonical
- canonical section map is treated as approved section types, not fixed order
- selected route contract supplies the authoritative section order
- every selected route uses an allowed route flow
- route evidence scores all six allowed route flows before the selected route is finalized
- route evidence contains each allowed route exactly once
- packaging / headline promise metadata exists outside the Section Writer loop
- section_sequence and section_plans contain body sections only, not Packaging / Headline Promise
- required_source_ids are a subset of assigned_source_ids for each section
- every open loop has an open section
- every central open loop has a close section
- every reveal item with status "withhold_until_later" has a reveal section
- final payoff exists and is not empty

Writer output checks:
- section_id matches current_section_plan.section_id
- section_markdown includes the section's Markdown heading
- if source ids are assigned to the section, used_source_ids must be drawn from those assigned ids
- `used_source_ids` must be a subset of `assigned_source_ids`
- `required_source_ids` must be used unless the writer explains why not and validation accepts the reason
- source ids are used for provenance and tracking, not because every section must cite source material
- forbidden withheld facts do not appear in section_markdown
- prohibited phrases are absent
- prohibited openers are absent at section starts and after Markdown headings
- AI cliches are absent
- CTA patterns are absent outside allowed CTA sections
- selling patterns are absent unless explicitly allowed
- hedging words are absent from restricted locations unless the section plan explicitly permits legal uncertainty wording
- required trace is present
- every written section includes at least one concrete noun, specific referent, object, place, gesture, scene, sensory detail, or visualizable example
- concrete usage references assigned concrete image ids
- every required concrete image id is used when `required_concrete_image_ids` is provided
- assigned concrete image ids are candidates; the writer should use enough for vividness without forcing every candidate into the prose
- word range is respected when provided
- all opened loops have ids

State checks:
- only accepted sections update completed_sections
- revealed facts are removed from withheld_facts when appropriate
- closed loops are no longer active in open_loops
- previous_section_summary is updated after every accepted section
```

## 12. Settled Schema Decisions From Review

These decisions were resolved after the first schema draft.

- Section drafts should be Markdown.
- The Markdown draft lives inside each `SectionWriterOutput` object as `section_markdown`, paired with the section's `section_id`.
- `section_markdown` should include the section's Markdown heading, using the planned `section_title_working` unless the route contract says otherwise.
- Source ids are required only when assigned to a section. Their main purpose is provenance, traceability, and validation that the writer used allowed source material.
- `assigned_source_ids` are available candidates for the section. `required_source_ids` must be used unless the writer explains why not and validation accepts the reason.
- The Information Gatherer should score all six allowed route flows, even when one route is being prototyped. This makes route choice visible and shows what the selected route may be missing.
- The canonical section map is the approved list of section types, not a fixed order. The selected route contract is authoritative for section order.
- `stakes_thread` has been renamed to `pressure_or_stakes_thread` so explainers do not force artificial drama.
- `emotional_thread` is evidence-bound and may be marked `not_applicable` when the source material does not support an emotional thread.
- Concrete usage should be required in every written section for consistency, but the rule should be concrete rather than overly sensory.
- Concrete imagery should allow more than one candidate per section, but the writer should not be forced to use every assigned candidate. Required imagery can be marked with `required_concrete_image_ids`; all other assigned candidates are available for vividness.
- The outliner should create `section_title_working` during planning.
- Packaging / Headline Promise should be generated separately by the Outliner as metadata, not drafted inside the Section Writer loop.
- Research groups should refer to the exact headings from `Writing-System-Script-Groups.md` for now.
- Technique references should be provided from source information and research group material. For now this is handled as a dynamic `technique_references` table inside each section plan, not as a fixed controlled technique-id enum.
- Plan validation should return one combined result.

## 13. Remaining Schema Questions

These should be resolved before implementation:

- Should `technique_references` eventually become controlled technique ids after the source-derived table stabilizes?
- Should the complete article assembler preserve section markdown as separate sections, or concatenate into one Markdown document at the end?
