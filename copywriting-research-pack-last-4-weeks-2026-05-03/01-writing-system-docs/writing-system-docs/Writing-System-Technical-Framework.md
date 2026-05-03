# Writing System Technical Framework

This document establishes the technical shape of the writing system before prompt design or JSON/Zod schema design.

The goal is to stop treating writing as one large generation call. The system should work as a controlled pipeline:

```text
Topic/PAA Discovery
-> Human Selection
-> Full Source Retrieval
Information Gatherer
-> Route + Structure Outliner
-> Section Writer
-> Section Validator
-> State Update
-> Loop Until Complete
-> Whole-Piece Validator
```

The core principle:

> The writer does not decide the structure. The writer executes one prepared section at a time.

Persistence model:

[Writing-System-Supabase-Persistence-Contract.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Supabase-Persistence-Contract.md)

The production system of record is Supabase, not local run folders. Local folders are only smoke-test artifacts.

## 1. Canonical Section Map

The system starts from a fixed section map.

This map comes from [Script-Article-Section-Map.md](/Users/stuarta/stitch/writing-system-docs/Script-Article-Section-Map.md).

The sections are not vague content blocks. Each one is a known script/article function:

```text
0. Research Selection / Route Choice
1. Packaging / Headline Promise
2. Hook / Entry Point
3. Orientation / So What
4. Curiosity Transition: I->D or D->I
5. Setup / Starting State
6. Care / Conflict / Stakes
7. Causal Movement
8. Proof / Context / Mechanism
9. Examples / Mini-Stories
10. Complication / Escalation / Reversal
11. Open Loops / Re-Engagement
12. Final Build
13. Payoff / Resolution
14. Exit / CTA
```

The canonical map is the approved list of section types.

It is not the fixed order for every article.

Each route contract is authoritative for the order it uses, drawn from this canonical map.

The four cross-cutting control layers apply throughout:

```text
A. Clarity and compression
B. Imagery and specificity
C. Rhythm and voice
D. Trust and measurement
```

Technical implication:

- The outliner may select a route and instantiate the section sequence for that route.
- The outliner may decide what each section must do.
- The writer may not invent, rename, merge, skip, or reinterpret section jobs.
- Each section must be addressable by a stable section id.

## 2. Information Gatherer

The Information Gatherer runs before outlining.

Its job is not to write. Its job is to extract usable source material and prepare it for structural planning.

### Inputs

- Topic or assignment
- Source material
- Research notes
- Brand or voice constraints
- Article mode
- Audience context
- Any known factual boundaries

### Outputs

The gatherer should produce structured material the outliner can reason over:

- strongest facts
- surprising details
- emotional moments
- concrete images
- quotes
- contradictions
- conflict candidates
- pressure / pressure or stakes candidates
- transformation candidates
- possible open loops
- possible payoff candidates
- route evidence
- unusable or weak material
- factual uncertainty flags

### Technical Responsibilities

The gatherer should:

- deduplicate source material,
- preserve source references,
- distinguish verified facts from assumptions,
- extract candidate story material without deciding final structure,
- score all six allowed route flows so route choice is explicit, even when one route is being prototyped.

The gatherer should not:

- draft sections,
- choose final wording,
- collapse source material into generic summaries,
- invent pressure, stakes, emotion, or conflict not present in the material.

## 3. Route + Structure Outliner

The outliner is the architecture stage.

Its job is to create the execution plan the writer will follow.

### Inputs

- Information Gatherer output
- Canonical Section Map
- Writing-System-Script-Groups reference
- Route flow definitions
- Article constraints
- Audience context
- Voice and brand constants

### Outputs

The outliner should produce a complete section plan:

- selected route
- global arc
- promise of payoff
- final payoff
- central gap, focus, question, topic tension, or missing piece
- transformation
- pressure or stakes thread
- emotional thread
- section-by-section plan
- reveal / withhold plan
- open-loop plan
- evidence assignment
- section success criteria

### Technical Responsibilities

For each section, the outliner defines:

- section id
- canonical section type
- section purpose
- audience state entering the section
- audience state leaving the section
- techniques from the section map
- relevant research groups from Writing-System-Script-Groups
- source material assigned to the section
- what must be revealed
- what must be withheld
- what must be escalated
- what must be clarified
- what must be carried forward
- what must not happen
- validator expectations

The outliner should explain the purpose of each section to the writer, but it should not write the section.

### Constants

The outliner also creates constants that will be cached and reused throughout the writer loop:

- global arc
- central transformation
- promise of payoff
- final payoff
- main unresolved focus
- pressure or stakes thread
- emotional thread
- audience starting state
- audience desired end state
- route choice
- voice constraints
- factual boundaries
- reveal schedule
- section list

These constants should not drift during writing.

## 4. Plan Validator

Before writing begins, the section plan must be validated.

This is separate from validating the final prose.

### What It Checks

- every section has a stable id,
- every section maps to a canonical section type,
- every section has a concrete purpose,
- every section has source material or a clear reason it does not need source material,
- the promise and payoff are aligned,
- the reveal / withhold plan is coherent,
- the I-Type -> D-Type or D-Type -> I-Type transition is explicit where used,
- open loops have planned closure points,
- stakes are not introduced without consequence,
- payoff does not resolve the focus, gap, topic tension, or question the hook created,
- no section asks the writer to do something vague like "make this engaging" without operational guidance.

### Failure Behavior

If the plan fails validation:

- do not write,
- send the plan back to the outliner,
- request only structural repair,
- preserve accepted sections of the plan where possible.

## 5. Section Writer

The Section Writer writes one section at a time.

It receives the current section plan and cached constants.

This is not a single writer call for the full article.

The implementation must run a writer loop:

```text
build SectionWriterInput
-> call Section Writer for one section
-> run deterministic checks
-> call Section Validator
-> retry once if needed
-> update running state only after acceptance
-> move to the next section
```

The article is not assembled until every body section has passed validation.

When the writer uses Anthropic Claude Opus 4.7, the stable writer prompt and route rules must use Anthropic prompt caching. See [Writing-System-Anthropic-Caching.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Anthropic-Caching.md).

### Inputs

- cached global constants
- current section contract
- assigned source material
- relevant previous section output
- current running state
- voice/style constraints
- prohibited language rules
- output format requirements

### Outputs

The writer should produce:

- section draft
- section trace
- state delta

The section draft is the prose or script text.

The section trace explains how the writer fulfilled the section contract.

The state delta updates the running state for the next section.

### Writer Responsibilities

The writer should:

- write only the current section,
- use assigned source material,
- obey reveal / withhold rules,
- continue from previous state,
- preserve cached constants,
- obey prohibited language rules,
- satisfy the current section's purpose,
- produce a trace that can be validated.

The writer should not:

- decide the route,
- change the global arc,
- reveal future payoff early,
- add unsupported facts,
- rewrite previous sections,
- create a new structure,
- solve missing planning decisions by improvising.

## 6. Section Validator

Every written section is validated before the loop moves on.

### Validation Layers

There are two kinds of validation.

Deterministic validation:

- output has required fields,
- section id matches,
- word or length targets are respected,
- banned phrases are absent,
- banned openers are absent,
- AI cliches are absent,
- CTA and selling patterns are absent unless explicitly permitted,
- hedging words are absent from restricted locations unless legal uncertainty wording is explicitly permitted,
- required source references are used,
- required reveals are present,
- forbidden reveals are absent,
- open-loop state is updated,
- sentence/rhythm rules are checked where measurable.

LLM-assisted validation:

- section fulfilled its stated purpose,
- section used the assigned technique correctly,
- section did not fake compliance,
- section continues from prior state,
- section creates the intended audience state,
- section preserves trust and clarity.

The LLM judge should not be asked "is this good?"

It should be asked to check the section against the section contract.

### Failure Behavior

If the section fails:

- retry the same section with validator feedback,
- keep cached constants unchanged,
- keep previous accepted sections unchanged,
- limit retry count,
- if still failing, mark the section as blocked for human review.

## 7. Running State

The loop needs memory, but not loose conversational memory.

It needs explicit running state.

### State Should Track

- completed sections
- current section index
- previous accepted output
- open loops
- closed loops
- pressure or stakes thread status
- emotional thread status
- transformation progress
- revealed facts
- withheld facts
- used source material
- unresolved validator warnings
- continuity notes for next section

### State Update Rule

Only accepted sections update state.

Rejected drafts should not update state.

## 8. Writer Loop

The writer loop is mechanical:

```text
load constants
load section plan
load running state
write current section
validate current section
if pass:
  append section to output
  update state
  continue to next section
if fail:
  retry current section with feedback
if retry limit exceeded:
  stop and mark blocked
```

The loop ends only when every planned section is accepted.

## 9. Whole-Piece Validator

After all sections are complete, a final validator reviews the complete piece.

### What It Checks

- the hook promise was paid off,
- central gap was closed,
- no major open loops remain unintentionally open,
- transformation is visible,
- stakes were carried and resolved,
- causality holds across sections,
- sections do not repeat each other,
- no section feels like generic filler,
- final payoff resolves the right focus, gap, topic tension, or question,
- ending does not drag after payoff,
- trust is preserved.

### Failure Behavior

Whole-piece failure should not trigger a blind rewrite.

It should identify:

- which section failed,
- whether the failure is structural or prose-level,
- whether the outliner must repair the plan,
- whether only one section needs revision.

## 10. Caching Strategy

Caching matters because many instructions are constant across section calls.

### Cacheable Constants

- canonical section map
- Writing-System-Script-Groups reference
- route definitions
- technique definitions
- voice rules
- global arc
- promise of payoff
- final payoff
- pressure or stakes thread
- reveal schedule
- factual boundaries
- accepted prior sections
- running state

### Per-Section Non-Cache Inputs

- current section contract
- validator feedback
- current state delta
- section-specific source material
- previous section tail

The technical goal is to keep repeated context stable and cheap, while keeping each section call focused.

## 11. Minimal Module Layout

This is a possible system layout, not an implementation request.

```text
writing-system/
  section-map/
    canonical-sections
    cross-cutting-layers
    route-flows

  research/
    information-gatherer
    source-extractor
    route-evidence-scorer

  planning/
    route-selector
    structure-outliner
    plan-validator

  writing/
    section-writer
    writer-loop
    state-manager

  validation/
    deterministic-section-gates
    llm-section-judge
    whole-piece-validator

  storage/
    run-state
    section-outputs
    source-assignments
    validation-results
```

## 12. Settled Design Decisions

These decisions were answered before prompt work.

### 1. What is the exact canonical section list?

Decision:

```text
0. Research Selection / Route Choice
1. Packaging / Headline Promise
2. Hook / Entry Point
3. Orientation / So What
4. Curiosity Transition: I->D or D->I
5. Setup / Starting State
6. Care / Conflict / Stakes
7. Causal Movement
8. Proof / Context / Mechanism
9. Examples / Mini-Stories
10. Complication / Escalation / Reversal
11. Open Loops / Re-Engagement
12. Final Build
13. Payoff / Resolution
14. Exit / CTA
```

Why this matters:

The outliner can only build from approved section types. If the section list is unclear, the outliner may invent or reinterpret structure.

### 2. Which route flows are allowed initially?

Decision:

```text
Support all six route flows in Script-Article-Section-Map.md from the start.
```

Why this matters:

Route flows determine the order and job of sections. Supporting fewer routes first makes the system easier to validate.

### 3. Should each route use the same section ids, or should each route have its own section sequence?

Decision:

```text
Each route has its own fixed sequence, drawn from the canonical section map.
```

Why this matters:

This controls how rigid the loop is. It also determines how section state, validation, and completion tracking should work.

### 4. What counts as a structural failure versus a prose failure?

Decision:

```text
Structural failures:
- payoff does not answer the hook promise
- section has no clear purpose
- reveal / withhold plan is inconsistent
- missing pressure or stakes thread
```

Why this matters:

A prose failure can be retried by the section writer. A structural failure means the plan itself is broken, so rewriting the prose will not solve it.

### 5. What is the retry limit per section?

Decision:

```text
Allow 1 automatic retry, then require human review.
```

Why this matters:

Without a retry limit, the loop can waste cost and still fail. With too few retries, good sections may be blocked too early.

### 6. What state fields are required for every run?

Decision:

```text
Every run must track:
- completed_sections
- open_loops
- closed_loops
- revealed_facts
- withheld_facts
- pressure_or_stakes_thread_status
- emotional_thread_status
- transformation_progress
- previous_section_summary
```

Important note:

The system prompt must explain what each state value means.

Why this matters:

The writer loop should not rely on memory. It needs explicit state so each section can continue the piece without drifting.

### 7. Which validation checks must be deterministic before using an LLM judge?

Decision:

```text
Deterministic checks:
- required fields exist
- section id matches the plan
- forbidden reveal does not appear
- required source ids are used
- word count is within range
- sentence length is within range
- banned phrases are absent
- all open loops have ids
```

Why this matters:

Deterministic checks are cheaper, more reliable, and less subjective. LLM judges should be reserved for contract interpretation, not basic schema or text checks.

### 8. Where should human review enter the loop?

Decision:

```text
Human review is required when:
- plan validation fails twice
- a section fails after 1 retry
- the whole-piece validator finds a structural failure
- source material is insufficient for the selected route
- the final payoff is weak or unsupported
```

Why this matters:

Some failures are judgment or source-material problems, not generation problems. The system needs a clean stop point instead of pretending it can solve everything automatically.

## 13. Immediate Next Step

The next step is not prompt writing.

The next step is to define the **technical contracts** between stages.

In this document, a "contract" means:

> A precise agreement about what one stage must receive, what it must produce, what fields are required, what each field means, and what conditions count as success or failure.

It is not a prompt yet.

It is also not necessarily the final JSON/Zod schema yet.

It is the technical boundary between two parts of the pipeline.

For example:

```text
Information Gatherer output contract:
- What source facts must be extracted?
- How are facts referenced?
- How are uncertainty flags represented?
- How are possible routes scored?
- What must be present before the Outliner is allowed to run?
```

Another example:

```text
Section Writer input contract:
- Which cached constants are always included?
- Which current section fields are required?
- How is previous section context passed in?
- How are reveal / withhold rules represented?
- What state fields must be available?
```

The contracts to define are:

```text
Information Gatherer output
Outliner output
Plan Validator result
Section Writer input
Section Writer output
Section Validator result
Running State update
Whole-Piece Validator result
```

Once those contracts are stable, prompts can be designed around them.

## 14. Contract Definition Options

If "contracts" still feels too abstract, there are several ways to define them. We should choose the level of strictness before building schemas or prompts.

### Option A: Plain-Language Stage Contracts

This is the lightest version.

Each stage gets a short written description:

```text
Information Gatherer must produce:
- extracted facts
- source references
- route evidence
- uncertainty flags
- unusable material notes
```

Good for:

- early thinking,
- fast iteration,
- making sure the system concept is right.

Risk:

- too loose for implementation,
- easy for fields to drift,
- not enough for Zod validation.

### Option B: Field Lists With Definitions

This is the next level.

Each stage gets a required field list, and every field has a definition.

Example:

```text
field: open_loops
meaning: unresolved questions, topic tensions, missing pieces, unanswered causes, or open focuses that the audience has been taught to care about.
required: yes
used_by: Section Writer, Section Validator, Whole-Piece Validator
```

Good for:

- clarifying what every value means,
- preventing vague state fields,
- preparing for schemas without writing schemas yet.

Risk:

- still does not enforce shape in code.

### Option C: Input / Output Tables

Each pipeline stage gets a table:

```text
Stage: Section Writer

Inputs:
- cached_constants
- current_section_plan
- running_state
- previous_section_summary
- assigned_sources

Outputs:
- section_markdown
- section_trace
- state_delta
- validation_notes
```

Good for:

- seeing the whole pipeline clearly,
- checking whether every handoff makes sense,
- spotting missing data before implementation.

Risk:

- tables show the handoff, but not detailed field rules.

### Option D: Pseudo-Schema Contracts

This is close to JSON, but not final Zod.

Example:

```text
SectionWriterInput:
  run_id: string
  cached_constants: CachedConstants
  current_section: SectionPlan
  running_state: RunningState
  previous_section_context: string
  assigned_sources: SourceReference[]
```

Good for:

- getting close to implementation,
- discussing shape without writing real code,
- making hidden assumptions visible.

Risk:

- can accidentally become too technical before the concepts are settled.

### Option E: Full Zod-Ready Contracts

This is the implementation-ready version.

Each contract becomes a schema later.

Example direction:

```text
SectionWriterInputSchema
SectionWriterOutputSchema
RunningStateSchema
PlanValidatorResultSchema
```

Good for:

- reliable implementation,
- validation,
- retries,
- preventing malformed output.

Risk:

- too early if the conceptual field meanings are not settled.

### Selected Path

Selected for the next step:

```text
Option C: Input / Output Tables
```

This means the next planning layer should show what each stage receives and returns.

Do not start with full Zod.

Do not write prompts yet.

Use tables to make the handoffs visible first.

## 15. Stage Input / Output Tables

These tables are the first pass at the technical contracts between stages.

They are not final schemas.

They are not prompts.

They define the information each stage needs and the information it must produce.

### 15.1 Information Gatherer

Purpose:

Extract usable material from sources before any structure or writing happens.

| Inputs | Meaning |
| --- | --- |
| Topic / assignment | The subject the piece needs to cover. |
| Source material | Raw notes, documents, URLs, transcripts, research, or user-provided material. |
| Article mode | Fixed for this system stage: the output is an article. Other formats are not considered here. |
| DeBono x Schwartz research | Audience lens, awareness stage, emotional evidence, pain, objections, decision context, and likely entry point. |
| Brand / voice constraints | Any tone, style, audience, or brand boundaries. |
| Factual boundaries | Things known to be true, unknown, disputed, off-limits, or requiring verification. |

| Outputs | Meaning |
| --- | --- |
| Extracted facts | Specific facts that may be usable in the piece. |
| Source references | Where each fact, quote, claim, or detail came from. |
| Strongest details | The most vivid, strange, memorable, or concrete details. |
| Concrete noun / image candidates | Specific nouns, objects, places, gestures, scenes, sensory details, or visualizable details that could make the article less abstract. |
| Emotional moments | Moments that could create care, empathy, stakes, or emotional contrast. |
| Conflict candidates | Possible wants, obstacles, tensions, risks, or blocked goals. |
| Stakes candidates | Possible consequences if the conflict is not resolved. |
| Transformation candidates | Possible "from X to Y" arcs. |
| Open-loop candidates | Possible missing pieces, unanswered causes, contradictions, topic tensions, unresolved questions, or open focuses. |
| Payoff candidates | Possible answers, reveals, lessons, or resolutions. |
| Route evidence | Evidence from the source material and DeBono x Schwartz research that scores all six allowed article route flows, including routes that are weak or unsupported. |
| Weak / unusable material | Material that is irrelevant, boring, unsupported, repetitive, or too confusing. |
| Uncertainty flags | Claims or details that need verification or should not be treated as settled. |

### 15.2 Route + Structure Outliner

Purpose:

Choose the route and produce the section-by-section execution plan.

| Inputs | Meaning |
| --- | --- |
| Information Gatherer output | The structured research material. |
| Canonical section map | The approved section types from section 12.1. |
| Route flow definitions | The six allowed route flows from Script-Article-Section-Map.md. |
| Writing-System-Script-Groups reference | The research groups and techniques available for section planning. |
| Article mode | Fixed for this system stage: the outliner is planning an article. |
| DeBono x Schwartz audience context | Audience knowledge, pain, curiosity, awareness stage, hat lens, objections, emotional evidence, and likely entry point. |
| Brand / voice constraints | Stable voice and style boundaries. |

| Outputs | Meaning |
| --- | --- |
| Selected route | The chosen route flow for this piece. |
| Route rationale | Why this route fits the gathered material. |
| Packaging / headline promise metadata | Headline candidates, optional subheading candidates, visible topic, promise of payoff, unresolved focus, and image-text notes. This is generated separately from the section writer loop. |
| Global arc | The overall movement of the piece. |
| Promise of payoff | What the audience is being asked to stay for. |
| Final payoff | The answer, reveal, lesson, or resolution the piece must eventually deliver. |
| Central gap / focus | The main unresolved focus: this may be a question, trending topic, popular topic, evergreen topic, contradiction, missing cause, unresolved consequence, or pattern to explain. |
| Pressure or pressure or stakes thread | The consequence or pressure that makes the piece matter. |
| Emotional thread | The human feeling or care line carried through the piece. |
| Transformation | The before-and-after movement the piece creates. |
| Body section sequence | The fixed writer-loop sequence for the selected route, drawn from the canonical section map. Packaging / Headline Promise is separate metadata, not a writer-loop body section. |
| Body section plans | One plan for each body section in the route. |
| Overall reveal / withhold plan | The whole-article reveal schedule: what is known early, what is held back, and where withheld material is resolved. |
| Per-section reveal / withhold plan | For each section, what should be revealed, what should remain withheld, and whether that section resolves any withheld material. |
| Overall open-loop plan | The whole-article loop map: central loop, supporting loops, where each loop opens, where it is carried, and where it closes. |
| Per-section open-loop plan | For each section, which loops it opens, carries, sharpens, partially closes, reframes, or closes. |
| Evidence assignment | Which source material belongs to which section. |
| Concrete usage assignment | Which concrete nouns, specific referents, objects, places, gestures, scenes, sensory details, or visualizable examples are assigned to each section. Each section needs at least one usable candidate, but the writer should not be forced to use every assigned candidate. |
| Section success criteria | What must be true for each section to pass validation. |

### 15.3 Plan Validator

Purpose:

Check whether the outliner produced a usable plan before any writing begins.

| Inputs | Meaning |
| --- | --- |
| Outliner output | The full route and section plan. |
| Canonical section map | The approved section types. |
| Route flow definitions | The allowed route sequences. |
| Structural failure rules | The known structural failure types from section 12.4. |

| Outputs | Meaning |
| --- | --- |
| Pass / fail status | Whether writing is allowed to begin. |
| Structural failures | Plan-level failures that require outliner repair. |
| Missing required fields | Any absent plan components. |
| Inconsistency notes | Reveal, payoff, stakes, route, or section issues. |
| Repair instructions | Specific planning fixes needed before writing. |
| Human review flag | Whether the plan needs human review instead of automatic repair. |

### 15.4 Section Writer Input

Purpose:

Give the writer everything needed to write one section, and nothing that lets it re-plan the whole piece.

| Inputs | Meaning |
| --- | --- |
| Cached constants | Stable global decisions such as arc, promise, payoff, stakes, route, voice, and factual boundaries. |
| Current section plan | The exact section being written now. |
| Assigned source material | Facts, quotes, examples, and details allowed in this section. |
| Running state | Current state after accepted previous sections. |
| Previous section summary | Short continuity guide from the last accepted section. |
| Previous section text tail | Optional small excerpt for flow and transition. |
| Validator feedback | Only present on retry. Explains what failed in the prior attempt. |
| Output requirements | Required format, length range, and required returned parts. |

### 15.5 Section Writer Output

Purpose:

Return the drafted section plus enough trace information for validation and state update.

| Outputs | Meaning |
| --- | --- |
| Section id | Must match the current section plan. |
| Section draft | The actual article section prose as Markdown, including the planned Markdown heading for that section. |
| Section trace | Explanation of how the draft fulfilled the section plan. |
| Used source ids | The source material actually used in the draft. |
| Concrete usage | The concrete nouns, specific referents, objects, places, gestures, scenes, sensory details, or visualizable examples actually used in the draft. |
| Revealed facts | Facts or answers revealed in this section. |
| Withheld facts maintained | Facts intentionally not revealed yet. |
| Open loops opened | New unresolved questions, topic tensions, missing causes, or open focuses created by this section. |
| Open loops closed | Existing unresolved questions, topic tensions, missing causes, or open focuses resolved by this section. |
| Pressure or pressure or stakes update | How the pressure or stakes thread changed or was recalled. |
| Emotional thread update | How the care or emotional thread changed. |
| Transformation update | How the piece moved from the starting state toward the ending state. |
| Next-section handoff | What the next section needs to know to continue cleanly. |

### 15.6 Section Validator

Purpose:

Check whether a written section satisfies its section plan.

| Inputs | Meaning |
| --- | --- |
| Current section plan | The contract the section was supposed to execute. |
| Section writer output | The draft and trace from the writer. |
| Running state before section | State before this section was written. |
| Deterministic validation rules | Required fields, source ids, forbidden reveals, word count, sentence length, banned phrases, loop ids, and required concrete usage trace when assigned. |
| Structural failure rules | Conditions that mean the plan is broken, not just the prose. |

| Outputs | Meaning |
| --- | --- |
| Pass / fail status | Whether the section is accepted. |
| Deterministic failures | Objective field, source, length, reveal, or formatting failures. |
| Contract failures | Failures against the section purpose or required section job. |
| Concrete usage failures | Cases where assigned concrete details were missing, too abstract, or not traceable in the draft. |
| Structural failure flag | Whether the section failure points back to the plan. |
| Retry feedback | Specific feedback for the one automatic retry. |
| Human review flag | Whether automatic retry is no longer allowed. |
| Accepted state delta | State changes allowed only if the section passes. |

### 15.7 Running State Update

Purpose:

Update memory after a section passes.

| Inputs | Meaning |
| --- | --- |
| Previous running state | State before the accepted section. |
| Accepted section output | The section draft and trace. |
| Accepted state delta | Validator-approved changes from the section. |

| Outputs | Meaning |
| --- | --- |
| completed_sections | Sections accepted so far. |
| open_loops | Unresolved questions, topic tensions, missing pieces, unanswered causes, or open focuses currently active. |
| closed_loops | Questions, topic tensions, missing pieces, unanswered causes, or open focuses already resolved. |
| revealed_facts | Facts already revealed to the audience. |
| withheld_facts | Facts still intentionally held back. |
| pressure_or_stakes_thread_status | Current state of consequence, risk, or pressure. |
| emotional_thread_status | Current state of care, empathy, or emotional movement. |
| transformation_progress | Current progress from starting state to ending state. |
| previous_section_summary | Concise summary of the latest accepted section. |

### 15.8 Whole-Piece Validator

Purpose:

Check the completed piece after every planned section has passed.

| Inputs | Meaning |
| --- | --- |
| Full assembled piece | All accepted sections in order. |
| Outliner output | The original route, arc, promise, payoff, and section plan. |
| Final running state | State after the last accepted section. |
| Structural failure rules | Conditions that require plan repair or human review. |
| Trust / ethics rules | Rules around payoff quality, evidence, clickbait, and overstatement. |

| Outputs | Meaning |
| --- | --- |
| Pass / fail status | Whether the complete piece is accepted. |
| Structural failures | Whole-piece failures that cannot be fixed by light editing. |
| Prose / polish failures | Issues that can be fixed without changing the structure. |
| Open loop report | Any loops left open intentionally or accidentally. |
| Promise-payoff report | Whether the payoff answered the original promise. |
| Trust report | Whether the piece overpromised, overstated, or under-delivered. |
| Revision target | Specific section or plan component that must be repaired. |
| Human review flag | Whether the system must stop for human review. |
