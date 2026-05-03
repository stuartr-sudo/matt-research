# Route Prototype Smoke Test: I-Type -> D-Type Explainer

Date: 2026-05-01

Status: **Pass with documentation fixes applied**

This smoke test checks whether the I-Type -> D-Type Explainer route can move through the pipeline without requiring the writer to invent structure.

It is not a factual article test.

It uses a tiny mock source fixture to test contracts, sequence, source assignment, loop handling, and validator expectations.

## 1. Smoke Test Goal

Test whether the current route prototype can support this pipeline:

```text
Information Gatherer
-> Route + Structure Outliner
-> Plan Validator
-> Section Writer
-> Section Validator
-> Running State Update
-> Whole-Piece Validator
```

The smoke test specifically checks:

- Packaging / Headline Promise stays outside the writer loop.
- The writer-loop body sequence starts with Hook / Entry Point.
- The route uses Setup before Curiosity Transition.
- Route evidence scores all six allowed routes.
- `required_source_ids` and `assigned_source_ids` can be validated.
- `pressure_or_stakes_thread` does not force artificial drama.
- `emotional_thread` can honestly be `not_applicable`.
- Every written section can satisfy concrete usage without purple prose.
- The I-Type -> D-Type pivot is structurally explicit.

## 2. Mock Fixture

Topic / assignment:

```text
Explain why bees learning flower colours can become a practical problem for commercial growers.
```

Mock source material:

| Source id | Mock source content |
| --- | --- |
| SRC-001 | Bees can learn and return to flower colours associated with reward. |
| SRC-002 | Commercial growers may need bees to visit specific crop flowers during pollination windows. |
| SRC-003 | If bees prefer non-target flowers, pollination effort can be diverted away from the crop flowers growers need visited. |

Note:

These sources are deliberately minimal. They are used only to test the route mechanics.

## 3. Information Gatherer Smoke Output

Expected route evidence:

| Route | Support | Reason |
| --- | --- | --- |
| `i_type_to_d_type_explainer` | strong | Starts with an interesting bee-learning detail, then pivots into a practical consequence for growers. |
| `d_type_to_i_type_investigative_backtrack` | weak | There is no disaster, scandal, lawsuit, collapse, or consequence that should lead. |
| `news_presenting_hard_lead` | not_supported | No current event or public-interest update is present. |
| `counter_intuitive_insight` | moderate | There is a mild counter-intuitive angle, but the stronger route is discovery into consequence. |
| `transformation_story` | weak | There is no person, organization, or entity transformation arc. |
| `framework_list_explainer` | weak | The material supports one curiosity escalation, not a list of principles. |

Expected extracted candidates:

| Field | Smoke value |
| --- | --- |
| strongest detail | Bees can learn and return to rewarding flower colours. |
| concrete usage candidates | bees, flower colours, crop flowers, pollination window, non-target flowers. |
| pressure / stakes candidate | Growers may need bees to visit crop flowers, but bee preference can redirect visits elsewhere. |
| open-loop candidate | Why can a useful learning ability create a mismatch for growers? |
| payoff candidate | Bee learning is useful at the insect level but can conflict with human crop-pollination goals. |

Smoke result:

```text
PASS
```

Reason:

The Information Gatherer can score all six routes and identify the I-Type -> D-Type route without inventing facts.

## 4. Outliner Smoke Output

Expected global constants:

| Constant | Smoke value |
| --- | --- |
| selected_route | `i_type_to_d_type_explainer` |
| central_gap_focus | Why a bee learning ability can become a grower problem. |
| i_type_interest_driver | Bees can learn flower colours associated with reward. |
| d_type_pressure_driver | The flowers bees prefer may not be the flowers growers need pollinated. |
| pressure_or_stakes_thread | A behaviour that helps bees can create a practical mismatch for growers. |
| emotional_thread | `{ status: "not_applicable", reason_if_not_applicable: "The mock source material contains no supported human emotional thread." }` |
| final_payoff | Bee colour learning is not trivia; it explains how pollinator preference can conflict with agricultural need. |

Expected packaging metadata:

| Field | Smoke value |
| --- | --- |
| headline candidate | The Bee Habit That Can Work Against Growers |
| visible topic | Bee flower-colour learning and crop pollination. |
| promise of payoff | The article will explain why an interesting bee behaviour can create a practical grower problem. |
| unresolved focus | Why helpful bee learning can conflict with crop-pollination goals. |

Expected writer-loop body sequence:

```text
1. Hook / Entry Point
2. Orientation / So What
3. Setup / Starting State
4. Curiosity Transition: I->D
5. Care / Conflict / Stakes
6. Proof / Context / Mechanism
7. Examples / Mini-Stories
8. Complication / Escalation / Reversal
9. Final Build
10. Payoff / Resolution
11. Exit / CTA
```

Important:

Packaging / Headline Promise must not appear in `section_sequence` or `section_plans`.

Smoke result:

```text
PASS AFTER FIX
```

Issue found:

Earlier wording could make an outliner include Packaging / Headline Promise inside `section_sequence`.

Fix applied:

- [Writing-System-Zod-Contracts-Draft.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Zod-Contracts-Draft.md) now states that `section_sequence` and `section_plans` contain only body sections.
- [Writing-System-Technical-Framework.md](/Users/stuarta/stitch/writing-system-docs/Writing-System-Technical-Framework.md) now labels these as body section sequence and body section plans.
- [Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Prompt-Pack-v1-I-Type-to-D-Type-Explainer.md) now tells the outliner not to put Packaging in `section_sequence` or `section_plans`.

## 5. Plan Validator Smoke Checks

Expected deterministic checks:

| Check | Expected result |
| --- | --- |
| Required fields exist | pass |
| Route evidence has six entries | pass |
| Route evidence contains each allowed route once | pass |
| Selected route is allowed | pass |
| Packaging metadata exists | pass |
| Packaging excluded from body section sequence | pass |
| Body sequence starts with Hook / Entry Point | pass |
| Setup comes before Curiosity Transition | pass |
| Required source ids are subset of assigned source ids | pass |
| Every body section has concrete usage candidate | pass |
| Central loop has closure point | pass |
| Final payoff exists | pass |

Expected contract checks:

| Check | Expected result |
| --- | --- |
| I-Type interest driver is specific | pass |
| D-Type pressure driver is real | pass |
| Pivot movement is explicit | pass |
| Pressure is not exaggerated into disaster | pass |
| Emotional thread is not invented | pass |
| Payoff answers central focus | pass |

Smoke result:

```text
PASS
```

## 6. Section Writer Smoke Test

Tested section:

```text
Hook / Entry Point
```

Mock section plan:

| Field | Value |
| --- | --- |
| section_id | `sec_001_hook` |
| canonical_section_type | `hook_entry_point` |
| section_title_working | `The Colour Lesson Bees Remember` |
| assigned_source_ids | `["SRC-001"]` |
| required_source_ids | `["SRC-001"]` |
| assigned_concrete_image_ids | `["img_bees", "img_flower_colours"]` |
| required_concrete_image_ids | `["img_flower_colours"]` |
| open-loop action | `open` central I-Type loop |
| must_withhold | final payoff |

Acceptable smoke output shape:

```md
## The Colour Lesson Bees Remember

Bees do not just bump from flower to flower at random. When a colour leads them to a reward, they can learn that colour and return to it.

That sounds like a small animal fact. But it points to a larger pattern: bees are not only visiting flowers. They are making choices.
```

Expected trace:

| Requirement | Expected result |
| --- | --- |
| Markdown heading included | pass |
| Uses required source `SRC-001` | pass |
| Uses required concrete image `img_flower_colours` | pass |
| Opens I-Type loop | pass |
| Does not reveal final payoff | pass |
| Does not invent unsupported stakes | pass |

Smoke result:

```text
PASS
```

## 7. Section Validator Negative Test

Bad section example:

```md
## The Colour Lesson Bees Remember

This tiny bee habit could destroy harvests across the world.
```

Expected failures:

| Failure type | Reason |
| --- | --- |
| source-material failure | The claim is unsupported by assigned source material. |
| contract failure | The hook creates artificial disaster instead of I-Type curiosity. |
| concrete usage failure | It has a vague referent, not a traceable assigned concrete image. |
| reveal / pressure failure | It escalates pressure before the planned I-Type phase. |

Expected validator result:

```text
FAIL
```

Smoke result:

```text
PASS
```

Reason:

The current contracts give the validator enough grounds to reject the bad output.

## 8. Curiosity Transition Smoke Test

Tested section:

```text
Curiosity Transition: I->D
```

Expected movement:

```text
interesting detail
-> broader pattern
-> missing piece
-> consequence of not knowing
-> central focus
```

Acceptable smoke movement:

```text
Interesting detail:
Bees can learn flower colours associated with reward.

Broader pattern:
That means their flower visits are shaped by preference, not only availability.

Missing piece:
But preference becomes complicated when the flowers bees favour are not the flowers growers need visited.

Consequence:
In a commercial crop, that mismatch can redirect pollination effort away from the target flowers.

Central focus:
The article now needs to explain how a useful bee learning ability can create a grower problem.
```

Smoke result:

```text
PASS
```

Reason:

The route contract is specific enough to prevent a vague pivot like "but there was a problem."

## 9. Whole-Piece Smoke Check

Expected final payoff:

```text
Bee colour learning is useful because it helps bees return to rewarding flowers. But in a crop system, that same preference can create a mismatch: the flowers bees choose are not always the flowers growers need pollinated.
```

Expected whole-piece checks:

| Check | Expected result |
| --- | --- |
| Payoff answers headline promise | pass |
| Payoff answers hook-created focus | pass |
| I-Type -> D-Type transition is visible | pass |
| Central loop closes | pass |
| No invented emotional thread | pass |
| No artificial disaster framing | pass |
| Concrete usage appears without over-writing | pass |

Smoke result:

```text
PASS
```

## 10. Smoke Test Findings

### Finding 1: Packaging sequence ambiguity

Status:

```text
FIXED
```

Problem:

Packaging / Headline Promise is route-level metadata, but some earlier wording could make it appear inside `section_sequence`.

Fix:

The Zod draft, technical framework, and prompt pack now state that `section_sequence` and `section_plans` are body-section-only writer-loop structures.

### Finding 2: Route evidence uniqueness needs deterministic validation

Status:

```text
FIXED IN NOTES
```

Problem:

`route_evidence: z.array(RouteEvidenceSchema).length(6)` proves there are six entries, but not that each route appears exactly once.

Fix:

The deterministic checks now specify that route evidence must contain each allowed route exactly once.

### Finding 3: Required source validation needs both plan and writer checks

Status:

```text
FIXED IN NOTES
```

Problem:

`required_source_ids` must be validated at two points:

- plan time: required source ids must be a subset of assigned source ids,
- writer time: required source ids must be used or explained.

Fix:

Both checks are now listed in the Zod draft deterministic validation notes.

## 11. Smoke Test Verdict

The I-Type -> D-Type Explainer route prototype is ready for a controlled live test.

The route is coherent enough to test because:

- the route style is operational,
- the section contract is explicit,
- the implementation boundary prevents writer re-planning,
- the schema draft catches the main state and validation needs,
- the prompt pack maps cleanly onto the contracts,
- the smoke test caught and resolved the main Packaging / writer-loop ambiguity.

Recommended next step:

```text
Run one live test topic through Information Gatherer -> Outliner -> Plan Validator only.
```

Do not test full section writing until the first live plan validates cleanly.
