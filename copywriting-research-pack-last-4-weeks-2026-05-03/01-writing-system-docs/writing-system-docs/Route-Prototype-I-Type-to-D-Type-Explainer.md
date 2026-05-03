# Route Prototype: I-Type -> D-Type Explainer

Status note:

This prototype has now been split into three clearer working documents:

- [Route-Style-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Route-Style-I-Type-to-D-Type-Explainer.md)
- [Route-Section-Contract-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Route-Section-Contract-I-Type-to-D-Type-Explainer.md)
- [Route-Implementation-Boundary-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Route-Implementation-Boundary-I-Type-to-D-Type-Explainer.md)

Use those split documents as the current working source of truth.

This is the first route prototype for the article writing system.

It exists to test whether the schema, outliner role, writer role, state loop, validation logic, and prompt boundaries are correct.

This is not implementation code.

This is not the final prompt pack.

It is a route-specific design draft.

## 1. Route Purpose

The I-Type -> D-Type Explainer route is the classic curiosity escalation route.

It is for educational, informational, or discovery-led articles where the material first earns attention through interest, novelty, beauty, strangeness, or a surprising detail, then turns that interest into need-to-know tension.

The route starts in I-Type curiosity:

> Pleasurable discovery. The reader thinks, "That's interesting."

Then it pivots into D-Type curiosity:

> Uncomfortable need-to-know tension. The reader thinks, "I need to know the answer."

The I-Type gets the audience in.

The D-Type keeps them from leaving.

The route's core movement is:

```text
Interesting detail
-> broader pattern
-> missing piece
-> consequence of not knowing
-> central focus
```

Example:

```text
I-Type: Bees can learn flower colours faster than most people realize.

D-Type pivot: But the strange part is that this preference is now creating a real problem for commercial growers, because the flowers bees like most are not always the ones farmers need them to visit.
```

In this example:

- the I-Type detail is that bees can learn flower colours faster than expected,
- the broader pattern is that bees develop preferences,
- the missing piece is why those preferences matter beyond the bee,
- the consequence is a real problem for commercial growers,
- the central focus becomes why bee preference can conflict with farmer need.

This route is not for immediate disaster, scandal, public danger, or hard news openings. Those belong to other route flows.

## 1A. Operational Definitions

These definitions exist so the Outliner and Writer do not have to guess what broad terms mean.

### I-Type Curiosity

I-Type curiosity means interest-driven curiosity.

The reader is pulled by novelty, beauty, strangeness, discovery, pattern recognition, or fascination.

Reader state:

```text
"That's interesting."
```

Operational test:

The detail can hold attention even before the reader knows the stakes.

Do not fake I-Type curiosity with vague claims like:

```text
This strange discovery changes everything.
```

Instead, use a specific detail the reader can understand:

```text
Bees can learn flower colours faster than most people realize.
```

### D-Type Curiosity

D-Type curiosity means deprivation-driven curiosity.

The reader feels a missing piece and wants resolution.

Reader state:

```text
"I need to know the answer."
```

Operational test:

The section creates a consequence, risk, pressure, contradiction, unresolved cause, or practical reason the reader now needs the answer.

Do not fake D-Type curiosity with generic suspense:

```text
But there was a problem.
```

Instead, make the missing piece consequential:

```text
The flowers bees like most are not always the ones farmers need them to visit.
```

### I-Type -> D-Type Pivot

The pivot is the structural turn from interest to pressure.

It is not just a sentence with "but."

It must convert an interesting detail into a consequential missing piece.

Required movement:

```text
interesting detail
-> broader pattern
-> missing piece
-> consequence of not knowing
-> central focus
```

Operational test:

After the pivot, the reader should no longer think only "that's interesting." They should feel there is something they now need resolved.

### Missing Piece

A missing piece is the specific thing the reader does not yet know.

It may be:

- a cause,
- a consequence,
- a mechanism,
- a contradiction,
- a decision pressure,
- a pattern,
- a topic tension,
- or an unresolved implication.

It does not have to be phrased as a question.

### Central Focus

The central focus is the main thing the article is organized around resolving.

It might be a question, but it can also be:

- a trending topic,
- a popular topic,
- an evergreen topic,
- a contradiction,
- a missing cause,
- an unresolved consequence,
- a decision pressure,
- or a pattern to explain.

### Consequence Of Not Knowing

This is why the missing piece matters.

It does not have to be dramatic.

It can be practical, emotional, financial, strategic, social, scientific, or explanatory.

Operational test:

If the article removed this consequence, the reader would have less reason to continue.

### Central Loop

The central loop is the unresolved focus the article promises to close.

It can be opened by a question, but it can also be opened by a contradiction, a strange fact, a missing cause, or an unresolved consequence.

It should be closed in the payoff.

## 2. When This Route Should Be Selected

The Information Gatherer and Outliner should select this route when the source material supports:

- a fascinating or surprising opening detail,
- an explainable pattern behind that detail,
- a missing piece that can become urgent or consequential,
- enough evidence to explain the mechanism,
- a payoff that changes how the reader understands the topic,
- an article where clarity and discovery matter more than immediate alarm.

This route is especially suitable for:

- educational explainers,
- science or psychology topics,
- business explainers,
- technical topics,
- historical or industry explainers,
- professional advice that can open with curiosity before stakes.

## 3. When This Route Should Not Be Selected

Do not select this route when:

- the main value is a hard-news fact that should be stated immediately,
- the material starts with an actual disaster or consequence that must lead,
- there is no real D-Type pivot,
- the payoff is only "this is interesting" rather than "now I understand why this matters",
- the source material cannot support a clear mechanism or explanation,
- the article would need to hide essential facts in a way that becomes clickbait.

## 4. Fixed Route Sequence

This route uses a fixed sequence drawn from the canonical section map.

```text
1. Packaging / Headline Promise
2. Hook / Entry Point
3. Orientation / So What
4. Setup / Starting State
5. Curiosity Transition: I->D
6. Care / Conflict / Stakes
7. Proof / Context / Mechanism
8. Examples / Mini-Stories
9. Complication / Escalation / Reversal
10. Final Build
11. Payoff / Resolution
12. Exit / CTA
```

Notes:

- `Research Selection / Route Choice` happens before the article route begins.
- `Open Loops / Re-Engagement` is not a standalone route section here. It is a cross-section function used at section endings and transitions.
- `Causal Movement` is not a standalone route section here. It is the connective rule that governs movement between sections.

## 5. Route-Level Cached Constants

These are created by the Outliner and reused by every Section Writer call.

| Constant | Meaning |
| --- | --- |
| selected_route | Always `i_type_to_d_type_explainer` for this prototype. |
| global_arc | The article's overall movement from starting understanding to changed understanding. |
| promise_of_payoff | What the reader is being asked to stay for. |
| final_payoff | The explanation, reveal, model, or resolution the article must deliver. |
| central_gap_focus | The central missing piece or open focus. It may be a question, topic tension, contradiction, missing cause, pattern to explain, or unresolved consequence. |
| i_type_interest_driver | The fascinating detail, novelty, or discovery element that gets the reader in. |
| d_type_pressure_driver | The consequence, stakes, missing piece, or urgency that makes the reader need the answer. |
| pressure_or_stakes_thread | The consequence or pressure that makes the topic matter. |
| emotional_thread | The human care line, if present. |
| transformation | The article's from-state and to-state. |
| reveal_schedule | What is revealed early, what is withheld, and where it resolves. |
| open_loop_plan | Central and supporting loops across the whole article. |
| factual_boundaries | What can be stated, what is uncertain, what is off-limits. |
| voice_constraints | Stable style and brand rules. |
| audience_context | DeBono hat lens and Schwartz awareness-stage context. |

## 6. Section Contracts

Each section below has a specific job. The Outliner fills the plan. The Writer executes the plan.

### 6.1 Packaging / Headline Promise

Canonical section type:

```text
packaging_headline_promise
```

Purpose:

Set a clear article promise before the reader enters the piece.

Outliner must decide:

- what topic is visible in the headline,
- what payoff is promised,
- what remains unresolved,
- why the missing piece is bridgeable,
- why the promise is not clickbait,
- which concrete noun or image can make the promise specific.

Writer must produce:

- a Markdown-ready headline candidate,
- optional subtitle/deck candidate,
- no body copy for this section unless the article format needs it.

Validation:

- The promise must not reveal the final payoff.
- The promise must be specific enough to understand.
- The promise must align with the final payoff.
- It must not use vague suspense like "you won't believe what happened."

### 6.2 Hook / Entry Point

Canonical section type:

```text
hook_entry_point
```

Purpose:

Create the first I-Type attention event.

This section should make the reader think:

```text
"That's interesting."
```

Outliner must decide:

- the exact interesting detail, fact, pattern, image, quote, or contradiction,
- why it is interesting without being confusing,
- what larger pattern it points toward,
- what the hook must not reveal yet,
- which concrete noun / image candidate must appear.

Writer must do:

- open with the interesting detail directly,
- avoid generic topic setup,
- avoid explaining the whole article,
- avoid fake suspense,
- create a clean first curiosity state.

Validation:

- The hook must contain a specific detail, not a generic claim.
- It must create interest before urgency.
- It must not start with broad background.
- It must not reveal the final payoff.
- It must use concrete usage.

### 6.3 Orientation / So What

Canonical section type:

```text
orientation_so_what
```

Purpose:

Give the reader footing after the hook.

The hook creates attention. Orientation prevents confusion.

Outliner must decide:

- what the article is actually about,
- why the opening detail matters,
- what the reader should watch for,
- what prior knowledge the reader needs,
- which gap or focus is now visible,
- how to keep the article from becoming a Wikipedia-style overview.

Writer must do:

- clarify the subject,
- explain why the hook matters,
- name the article's direction without giving away the payoff,
- reduce cognitive load,
- preserve the curiosity created by the hook.

Validation:

- The reader should know what the article is about.
- The reader should know why it matters.
- The central focus should be clearer, not vaguer.
- The section must not over-explain or flatten tension.

### 6.4 Setup / Starting State

Canonical section type:

```text
setup_starting_state
```

Purpose:

Establish the "before" state so the later change has contrast.

Outliner must decide:

- what normal looked like before the problem became visible,
- what starting assumption, system, belief, or status quo existed,
- what the reader needs to understand before the D-Type pivot,
- which source facts establish the starting state,
- which concrete details make the status quo feel real.

Writer must do:

- establish the initial state clearly,
- avoid jumping to the main problem too early,
- keep the setup interesting through specificity,
- prepare the later "but" or pivot.

Validation:

- There must be a clear before-state.
- The setup must support the transformation.
- It must not become background dumping.
- It must include concrete usage.

### 6.5 Curiosity Transition: I->D

Canonical section type:

```text
curiosity_transition
```

Purpose:

Convert pleasant interest into need-to-know tension.

This is the structural turn of the route.

The reader state must move from:

```text
"This is interesting."
```

to:

```text
"I need to know the answer."
```

Outliner must decide:

- what interesting detail is being converted into pressure,
- what broader pattern that interesting detail points toward,
- what missing piece becomes consequential,
- what the reader now needs to know,
- what consequence appears if the missing piece is not understood,
- what central focus the article is now organized around,
- what central loop is opened or sharpened here,
- what remains withheld until the payoff.

Writer must do:

- connect from the I-Type setup using causality,
- show the broader pattern behind the interesting detail,
- introduce the missing piece,
- show why it matters,
- create D-Type pressure without manufacturing panic,
- avoid generic phrases like "but there was a problem."

Validation:

- The section must clearly change the curiosity mode.
- The section must include the movement: interesting detail -> broader pattern -> missing piece -> consequence -> central focus.
- It must name or imply a consequence.
- It must establish a stronger need-to-know state.
- It must not answer the central gap yet.
- It must update the open-loop plan.

### 6.6 Care / Conflict / Stakes

Canonical section type:

```text
care_conflict_stakes
```

Purpose:

Make the stakes matter to the reader.

Outliner must decide:

- who or what is affected,
- what is wanted or needed,
- what blocks that want or need,
- what happens if the problem is not solved or understood,
- which emotional thread matters,
- what stakes callback must recur later.

Writer must do:

- make the stakes concrete,
- avoid saying "the stakes are high" without naming the consequence,
- connect the stakes to the central gap,
- give the reader a reason to care before asking them to feel tension.

Validation:

- There must be a clear want, obstacle, and consequence.
- The stakes must be specific.
- The emotional thread must be traceable.
- It must not introduce unsupported risk.

### 6.7 Proof / Context / Mechanism

Canonical section type:

```text
proof_context_mechanism
```

Purpose:

Explain why the claim or pattern is true.

Outliner must decide:

- what mechanism needs explaining,
- which evidence proves it,
- which small gaps can be closed here,
- which larger gap stays open,
- what level of detail is enough,
- what should be avoided to prevent cognitive overload.

Writer must do:

- explain clearly,
- use assigned evidence,
- close small understanding gaps,
- preserve the larger central gap,
- use examples or concrete analogies when needed,
- avoid jargon unless necessary and defined.

Validation:

- The mechanism must be understandable.
- Evidence must support the explanation.
- The section must not become a dense information wall.
- Assigned source ids, if any, must be used or accounted for.
- Concrete usage must appear.

### 6.8 Examples / Mini-Stories

Canonical section type:

```text
examples_mini_stories
```

Purpose:

Make the abstract explanation concrete and memorable.

Outliner must decide:

- which example, mini-story, analogy, or demonstration best fits,
- what idea the example is meant to clarify,
- what detail makes it visual,
- whether it opens, carries, or closes any loop.

Writer must do:

- turn explanation into a concrete scene, example, or comparison,
- avoid decorative anecdotes that do not clarify the mechanism,
- connect the example back to the article's central focus.

Validation:

- The example must clarify a specific idea.
- It must use concrete usage.
- It must not feel like filler.
- It must preserve route momentum.

### 6.9 Complication / Escalation / Reversal

Canonical section type:

```text
complication_escalation_reversal
```

Purpose:

Prevent the middle from going flat by changing the reader's understanding.

Outliner must decide:

- what complication, reversal, failed assumption, or second-order problem appears,
- how it changes the reader's understanding,
- whether stakes rise,
- which loop is sharpened,
- what must still wait for payoff.

Writer must do:

- introduce a meaningful turn,
- use "but" or "therefore" logic structurally,
- avoid stacking more facts without changing the reader's state,
- make the escalation specific.

Validation:

- The section must change the reader's state.
- The turn must be meaningful, not cosmetic.
- It must be causally connected to the prior section.
- It must not reveal the final payoff too early.

### 6.10 Final Build

Canonical section type:

```text
final_build
```

Purpose:

Prepare the payoff by bringing the open threads together.

Outliner must decide:

- which threads must be recalled,
- which stakes callback must return,
- what has changed,
- what remains unresolved,
- what the reader must remember before payoff.

Writer must do:

- converge the main threads,
- remind without recapping everything,
- increase readiness for the final answer,
- avoid signaling the ending too early.

Validation:

- The central gap must be ready for closure.
- The pressure or stakes thread must be visible.
- The transformation contrast must be visible.
- The section must not feel like a summary dump.

### 6.11 Payoff / Resolution

Canonical section type:

```text
payoff_resolution
```

Purpose:

Resolve the central promise.

Outliner must decide:

- the exact final payoff,
- which loop closes here,
- how the payoff answers the original promise,
- how it changes the reader's understanding,
- what emotional or practical release occurs.

Writer must do:

- answer the right focus,
- close the central gap,
- connect back to the hook,
- preserve trust by delivering what was promised,
- avoid vague summary language.

Validation:

- The payoff must answer the promised focus.
- It must close the central loop.
- It must connect to the hook, stakes, and transformation.
- It must not answer a weaker or different question.

### 6.12 Exit / CTA

Canonical section type:

```text
exit_cta
```

Purpose:

End cleanly after the payoff.

Outliner must decide:

- whether the article needs a final rule, implication, warning, question, or next action,
- whether a CTA is appropriate,
- how to avoid dead air after the payoff.

Writer must do:

- keep the ending short,
- land one memorable final movement,
- place any CTA after resolution,
- avoid reopening a major unresolved loop unless intentionally designed.

Validation:

- The ending must not drag.
- It must not undercut the payoff.
- It must not introduce a new unresolved central question.
- It should leave the reader with a clear final impression.

## 7. Route-Level State Movement

The running state should evolve in this route as follows.

| Section | State Movement |
| --- | --- |
| Packaging / Headline Promise | Sets initial promise and expected payoff. |
| Hook / Entry Point | Opens first I-Type interest loop. |
| Orientation / So What | Clarifies the focus and reduces confusion. |
| Setup / Starting State | Establishes before-state and transformation baseline. |
| Curiosity Transition: I->D | Converts interest into pressure and sharpens central loop. |
| Care / Conflict / Stakes | Makes the consequence emotionally or practically active. |
| Proof / Context / Mechanism | Closes smaller knowledge gaps while preserving central loop. |
| Examples / Mini-Stories | Makes the mechanism concrete and memorable. |
| Complication / Escalation / Reversal | Changes understanding and raises or redirects tension. |
| Final Build | Converges loops, stakes, and transformation before payoff. |
| Payoff / Resolution | Closes central loop and delivers promised answer. |
| Exit / CTA | Ends cleanly without dragging or reopening the main gap. |

## 8. Route-Specific Schema Expectations

This route should use the general schemas from [Writing-System-Zod-Contracts-Draft.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Zod-Contracts-Draft.md), with these route-specific expectations:

- `selected_route` must be `i_type_to_d_type_explainer`.
- `section_sequence` must match the fixed route sequence above.
- `central_gap_focus` does not have to be a question.
- `i_type_interest_driver` and `d_type_pressure_driver` should exist in cached constants or route-specific metadata.
- Every section plan must include at least one `assigned_concrete_image_ids` value.
- Every section writer output must include at least one `concrete_noun_imagery_usage` value.
- `curiosity_transition` must include open-loop actions that sharpen or open the central loop.
- `payoff_resolution` must close the central loop.
- `section_markdown` is the drafted output for each section.

## 9. Information Gatherer Prompt Draft

This is a first-pass prompt boundary, not final prompt text.

### System Prompt Draft

You are the Information Gatherer for an article writing system.

Your job is to extract usable article material from the provided sources.

You do not write the article.

You do not create the outline.

You do not choose final wording.

You prepare structured material for the Outliner.

The article mode is fixed: this system is writing an article.

Use the DeBono x Schwartz research to understand audience lens, awareness stage, pain, objections, emotional evidence, decision context, and likely entry point.

You must preserve source traceability. If a fact, quote, detail, conflict, stakes candidate, transformation candidate, open-loop candidate, or payoff candidate comes from a source, keep its source id.

You must distinguish verified material from uncertain material.

You must extract concrete nouns, objects, gestures, places, scenes, sensory details, and visual details that could prevent abstract writing.

You must evaluate whether the source material supports the I-Type -> D-Type Explainer route.

Do not invent facts, stakes, conflict, or payoff candidates.

### User Prompt Draft

Given the topic, source material, DeBono x Schwartz research, voice constraints, and factual boundaries, produce an Information Gatherer output for an article.

Focus especially on whether the material supports the I-Type -> D-Type Explainer route:

- What is the fascinating detail or discovery that can create I-Type curiosity?
- What missing piece, consequence, or pressure can turn that interest into D-Type curiosity?
- What mechanism can be explained?
- What payoff can resolve the central gap or focus?
- What concrete nouns, objects, places, gestures, scenes, or sensory details can be used throughout the article?

Return only the structured output.

## 10. Outliner Prompt Draft

This is a first-pass prompt boundary, not final prompt text.

### System Prompt Draft

You are the Route + Structure Outliner for an article writing system.

Your job is to create the execution plan for an article using the I-Type -> D-Type Explainer route.

You do not write the article.

You do not write section drafts.

You decide the structure, section purpose, reveal / withhold plan, open-loop plan, evidence assignment, concrete usage assignment, and success criteria.

The writer will later execute one section at a time from your plan.

Therefore, every section plan must be specific enough that the writer does not need to invent the section's purpose.

You must use the fixed route sequence for this route.

You must produce both:

- overall reveal / withhold planning,
- per-section reveal / withhold planning,
- overall open-loop planning,
- per-section open-loop actions.

You must assign concrete usage candidates to every section.

You must use exact research group headings from `Writing-System-Script-Groups.md` where relevant.

Technique references should come from the provided source information and research group material. Do not invent technique labels that are not supported by the reference material.

### User Prompt Draft

Using the Information Gatherer output, canonical section map, route flow definition, Writing-System-Script-Groups reference, DeBono x Schwartz audience context, and brand voice constraints, create the Outliner output for the I-Type -> D-Type Explainer route.

Use this exact route sequence:

```text
Packaging / Headline Promise
Hook / Entry Point
Orientation / So What
Setup / Starting State
Curiosity Transition: I->D
Care / Conflict / Stakes
Proof / Context / Mechanism
Examples / Mini-Stories
Complication / Escalation / Reversal
Final Build
Payoff / Resolution
Exit / CTA
```

For each section, define:

- section id,
- canonical section type,
- working title,
- section purpose,
- audience state entering,
- audience state leaving,
- exact research group headings,
- technique references,
- assigned source ids,
- assigned concrete image ids,
- reveal / withhold items,
- open-loop actions,
- must reveal,
- must withhold,
- must not do,
- success criteria.

Return only the structured output.

## 11. Section Writer Prompt Draft

This is a first-pass prompt boundary, not final prompt text.

### System Prompt Draft

You are the Section Writer for an article writing system.

You write exactly one article section at a time.

You do not choose the route.

You do not change the outline.

You do not change cached constants.

You do not reveal withheld material unless the current section plan tells you to reveal it.

You do not add unsupported facts.

You write the current section in Markdown.

You must use the current section plan, assigned source material, assigned concrete image candidates, running state, previous section summary, and cached constants.

You must return the section Markdown plus trace data.

Every section must include concrete usage. This means a concrete noun, object, place, gesture, scene, sensory detail, or visual detail that appears in the section and is traceable to the assigned imagery candidates.

If source ids are assigned to this section, you may only use those source ids as provenance for claims in this section.

### User Prompt Draft

Write the current section of the article using the provided Section Writer input.

Obey:

- cached constants,
- current section plan,
- reveal / withhold rules,
- open-loop actions,
- assigned source material,
- assigned concrete image candidates,
- running state,
- previous section summary,
- validator feedback if present.

Return only the structured Section Writer output.

The section draft must be Markdown in `section_markdown`.

Do not write any other section.

Do not summarize the whole article.

Do not change the plan.

## 12. Validator Prompt Drafts

These are first-pass prompt boundaries.

### Plan Validator Prompt Boundary

The Plan Validator checks the Outliner output as one combined result.

It should verify:

- the route is `i_type_to_d_type_explainer`,
- the route sequence is correct,
- every section has a clear purpose,
- every section has concrete imagery assigned,
- reveal / withhold planning exists overall and per section,
- open-loop planning exists overall and per section,
- the I-Type -> D-Type transition is structurally explicit,
- the payoff resolves the central gap focus,
- structural failures are identified before writing begins.

### Section Validator Prompt Boundary

The Section Validator checks one section against its section plan.

It should verify:

- the Markdown satisfies the section purpose,
- the section id matches,
- the section does not reveal withheld material early,
- assigned source material is used only when assigned,
- concrete usage appears and is traceable,
- open-loop actions are followed,
- state delta is plausible,
- failures are classified as deterministic, contract, prose, structural, or source-material failure.

### Whole-Piece Validator Prompt Boundary

The Whole-Piece Validator checks the assembled article.

It should verify:

- the promise and payoff align,
- the central gap focus is resolved,
- the I-Type -> D-Type transition is visible,
- the article does not become a list or report,
- the pressure or stakes thread is carried,
- concrete usage is consistent,
- no accidental open loops remain,
- trust is preserved.

## 13. Resolved Route Prototype Questions

- `section_markdown` should include the planned Markdown heading for the section.
- The Information Gatherer should score all six routes, even when prototyping this route.
- Concrete imagery should be required in every section, with multiple assigned candidates allowed, but not every candidate forced into the prose.
- Packaging / Headline Promise should be generated separately by the Outliner as metadata, not written inside the Section Writer loop.
