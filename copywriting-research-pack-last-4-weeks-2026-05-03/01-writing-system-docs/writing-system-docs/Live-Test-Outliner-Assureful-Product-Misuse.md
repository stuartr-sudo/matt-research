# Live Test: Outliner - Assureful Product Misuse Topic

Date: 2026-05-01

Stage:

```text
Route + Structure Outliner
```

Input:

- [Live-Test-Information-Gatherer-Assureful-Product-Misuse.md](/Users/stuarta/stitch/writing-system-docs/Live-Test-Information-Gatherer-Assureful-Product-Misuse.md)
- [Route-Section-Contract-I-Type-to-D-Type-Explainer.md](/Users/stuarta/stitch/writing-system-docs/Route-Section-Contract-I-Type-to-D-Type-Explainer.md)

## 1. Selected Route

```text
i_type_to_d_type_explainer
```

Route rationale:

The topic has a strong misconception-driven opening: "used incorrectly" sounds like it should end liability. The gathered legal sources show a more interesting and more useful hinge: foreseeable misuse, defect, warning adequacy, causation, and jurisdiction. That creates the route's core movement:

```text
interesting detail
-> broader pattern
-> missing piece
-> consequence of not knowing
-> central focus
```

This route is stronger than Counter-Intuitive Insight because the article should not simply overturn a belief. It needs to move from curiosity into practical pressure for ecommerce sellers without becoming legal advice.

## 2. Cached Global Constants

| Constant | Value |
| --- | --- |
| article_mode | `article` |
| selected_route | `i_type_to_d_type_explainer` |
| global_arc | The reader moves from "incorrect use probably ends liability" to "misuse only matters through defect, warnings, causation, foreseeability, and jurisdiction." |
| promise_of_payoff | The article will explain when incorrect product use may matter legally and why it does not automatically end product-liability risk. |
| final_payoff | Incorrect use is not the end of the analysis. The sharper question is whether the misuse was reasonably foreseeable, whether the product or warning was defective, whether that defect caused the injury, and how jurisdiction treats the claim. |
| central_gap_focus | Incorrect use sounds like it should end a liability claim, but it may not. The missing piece is when misuse stops liability and when foreseeability keeps it alive. |
| i_type_interest_driver | "Used incorrectly" is not the real legal hinge. "Foreseeable" is. |
| d_type_pressure_driver | Sellers and manufacturers may assume misuse ends the issue, but foreseeable misuse or inadequate warnings can keep liability risk alive. |
| pressure_or_stakes_thread | A seller may think the customer or manufacturer owns the problem, but product-liability risk can follow the product chain and turn on facts the seller did not think to check. |
| emotional_thread | `{ status: "present", thread: "The seller thinks this is someone else's problem, then realizes the legal analysis can still involve foreseeability, warnings, and their place in the product chain.", evidence_source_ids: ["ASR-002", "ASR-003", "ASR-004", "LAW-001", "LAW-003", "LAW-004"] }` |
| understanding_transformation | Before: "If the customer used it wrong, the manufacturer is probably off the hook." After: "The real question is whether the misuse was foreseeable and whether the product, warning, or distribution chain created liability exposure." |
| factual_boundaries | General information only; not legal advice; jurisdiction-dependent; no "always liable" or "never liable" claims. |
| audience_context | Amazon / Shopify / ecommerce sellers, likely problem-aware or solution-aware, concerned with product-liability exposure, platform compliance, imported products, and coverage gaps. |

## 3. Packaging / Headline Promise Metadata

Packaging is metadata only.

It must not appear in `section_sequence` or `section_plans`.

Headline candidates:

```text
1. Can a Manufacturer Still Be Liable If a Customer Uses the Product Wrong?
2. The Word That Changes Product Misuse Claims
3. Incorrect Use Is Not Always the End of Product Liability
```

Recommended headline:

```text
Can a Manufacturer Still Be Liable If a Customer Uses the Product Wrong?
```

Optional subheading:

```text
The answer usually turns on foreseeability, warnings, defects, causation, and state law.
```

Visible topic:

```text
Product misuse and product-liability exposure.
```

Promise of payoff:

```text
The reader will understand why "they used it wrong" is not always the final answer in a product-liability claim.
```

Unresolved focus:

```text
When does incorrect use defeat liability, and when does foreseeable misuse keep the claim alive?
```

Why not clickbait:

The headline asks the exact question the article answers. The payoff does not promise a universal legal answer; it promises the decision framework.

Image-text notes:

- "Used wrong" vs. "foreseeable"
- warning label
- product manual
- Amazon listing

## 4. Body Section Sequence

The Section Writer loop begins here:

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

## 5. Overall Reveal / Withhold Plan

| Item id | Fact or answer | Status | Reveal section |
| --- | --- | --- | --- |
| RW-001 | Incorrect use does not automatically end product-liability risk. | reveal_now | Hook / Entry Point |
| RW-002 | The key hinge is often foreseeability. | reveal_now | Hook / Entry Point |
| RW-003 | Product liability also depends on defect, warnings, causation, and jurisdiction. | withhold_until_later | Curiosity Transition: I->D |
| RW-004 | A warning failure can matter even when the product was not used exactly as intended. | withhold_until_later | Proof / Context / Mechanism |
| RW-005 | Ecommerce sellers may still care because claims can involve the product chain, not only the factory. | withhold_until_later | Care / Conflict / Stakes |
| RW-006 | The final model: foreseeable misuse + defect/warning + causation + jurisdiction. | withhold_until_later | Payoff / Resolution |

## 6. Overall Open-Loop Plan

| Loop id | Importance | Opens | Carried | Closes | Closure answer |
| --- | --- | --- | --- | --- | --- |
| LOOP-001 | central | Hook / Entry Point | Orientation, Setup, Curiosity Transition, Care, Proof, Examples, Complication, Final Build | Payoff / Resolution | Incorrect use matters, but the legal analysis turns on foreseeability, defect, warning adequacy, causation, and jurisdiction. |
| LOOP-002 | supporting | Curiosity Transition: I->D | Care, Proof | Proof / Context / Mechanism | A warning failure can matter when foreseeable misuse should have been anticipated and the risk was not adequately explained. |
| LOOP-003 | supporting | Care / Conflict / Stakes | Proof, Examples, Complication | Final Build | Ecommerce sellers care because product-liability claims can involve parties along the product chain. |

## 7. Section Plans

### 7.1 Hook / Entry Point

| Field | Value |
| --- | --- |
| section_id | `sec_001_hook` |
| canonical_section_type | `hook_entry_point` |
| section_title_working | `The Word That Changes Misuse` |
| section_purpose | Create the first I-Type curiosity event by revealing that "used incorrectly" is not the real hinge; "foreseeable" is. |
| audience_state_entering | Assumes incorrect use is probably the end of liability. |
| audience_state_leaving | Interested because the ordinary answer is less complete than it sounds. |
| assigned_source_ids | `["LAW-003", "LAW-004", "LAW-005"]` |
| required_source_ids | `["LAW-003"]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-002", "IMG-006"]` |
| required_concrete_image_ids | `["IMG-006"]` |
| reveal_withhold_items | Reveal RW-001 and RW-002. Withhold full model RW-006. |
| open_loop_actions | Open LOOP-001. |
| must_reveal | Incorrect use is not automatically the final answer; foreseeability matters. |
| must_withhold | Full legal model; seller-chain consequence. |
| must_not_do | Do not say manufacturers are always liable; do not give legal advice; do not start with broad product-liability background. |
| success_criteria | Specific hook; concrete product-use referent; no fake suspense; no final payoff. |

### 7.2 Orientation / So What

| Field | Value |
| --- | --- |
| section_id | `sec_002_orientation` |
| canonical_section_type | `orientation_so_what` |
| section_title_working | `Why This Question Matters` |
| section_purpose | Clarify that this is a general product-liability explainer for ecommerce sellers, not legal advice. |
| audience_state_entering | Curious about foreseeability but not yet oriented. |
| audience_state_leaving | Understands the article will explain the decision framework, not deliver a universal legal answer. |
| assigned_source_ids | `["LAW-001", "ASR-001", "ASR-002", "ASR-004"]` |
| required_source_ids | `["LAW-001", "ASR-004"]` |
| assigned_concrete_image_ids | `["IMG-003", "IMG-004", "IMG-005"]` |
| required_concrete_image_ids | `["IMG-003"]` |
| reveal_withhold_items | Reveal jurisdiction boundary and audience relevance. Withhold detailed mechanism. |
| open_loop_actions | Carry LOOP-001. |
| must_reveal | Product liability varies by jurisdiction; this is general information; ecommerce sellers are the audience. |
| must_withhold | Exact payoff framework; failure-to-warn detail. |
| must_not_do | Do not imply Assureful gives legal advice; do not turn into product pitch. |
| success_criteria | Reader knows what the article is about and what kind of answer is coming. |

### 7.3 Setup / Starting State

| Field | Value |
| --- | --- |
| section_id | `sec_003_setup` |
| canonical_section_type | `setup_starting_state` |
| section_title_working | `The Common Assumption` |
| section_purpose | Establish the starting belief: if a customer used the product wrong, the manufacturer or seller may assume the claim stops there. |
| audience_state_entering | Understands the topic and audience relevance. |
| audience_state_leaving | Sees the before-state clearly: blame appears to sit with the user. |
| assigned_source_ids | `["LAW-003", "LAW-004"]` |
| required_source_ids | `[]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-002", "IMG-006"]` |
| required_concrete_image_ids | `[]` |
| reveal_withhold_items | Carry RW-003 and RW-006 withheld. |
| open_loop_actions | Carry LOOP-001. |
| must_reveal | The ordinary assumption that misuse defeats the claim. |
| must_withhold | The complete legal model. |
| must_not_do | Do not straw-man the assumption; do not overstate legal certainty. |
| success_criteria | Clear starting belief; prepares the pivot. |

### 7.4 Curiosity Transition: I->D

| Field | Value |
| --- | --- |
| section_id | `sec_004_transition` |
| canonical_section_type | `curiosity_transition` |
| section_title_working | `When Misuse Becomes Foreseeable` |
| section_purpose | Convert I-Type curiosity into D-Type pressure by showing that predictable misuse can keep the analysis alive. |
| audience_state_entering | Thinks misuse may be a simple defense. |
| audience_state_leaving | Needs to know how foreseeability, warnings, and defect interact. |
| assigned_source_ids | `["LAW-003", "LAW-004", "LAW-005"]` |
| required_source_ids | `["LAW-003", "LAW-004"]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-002", "IMG-006"]` |
| required_concrete_image_ids | `["IMG-001"]` |
| reveal_withhold_items | Reveal RW-003. Keep RW-006 withheld until payoff. |
| open_loop_actions | Sharpen LOOP-001; open LOOP-002. |
| must_reveal | The movement: interesting detail -> broader pattern -> missing piece -> consequence -> central focus. |
| must_withhold | Final answer model. |
| must_not_do | Do not use vague pivot "but there was a problem"; do not manufacture panic. |
| success_criteria | Clear I-Type -> D-Type mode change. |

### 7.5 Care / Conflict / Stakes

| Field | Value |
| --- | --- |
| section_id | `sec_005_stakes` |
| canonical_section_type | `care_conflict_stakes` |
| section_title_working | `Why Sellers Cannot Ignore It` |
| section_purpose | Connect the legal mechanism to ecommerce sellers without overstating liability. |
| audience_state_entering | Understands the missing piece is consequential. |
| audience_state_leaving | Sees why product-chain exposure matters to Amazon and Shopify sellers. |
| assigned_source_ids | `["LAW-001", "ASR-001", "ASR-002", "ASR-003"]` |
| required_source_ids | `["LAW-001", "ASR-002"]` |
| assigned_concrete_image_ids | `["IMG-003", "IMG-004", "IMG-005"]` |
| required_concrete_image_ids | `["IMG-003"]` |
| reveal_withhold_items | Reveal RW-005. Carry RW-006. |
| open_loop_actions | Connect LOOP-001 to consequence; open LOOP-003. |
| must_reveal | Product-liability chain can include sellers / distributors; Assureful audience relevance. |
| must_withhold | Do not resolve final model. |
| must_not_do | Do not say every seller is liable; do not use unsupported claim amounts. |
| success_criteria | Specific consequence; no artificial drama; pressure thread traceable. |

### 7.6 Proof / Context / Mechanism

| Field | Value |
| --- | --- |
| section_id | `sec_006_mechanism` |
| canonical_section_type | `proof_context_mechanism` |
| section_title_working | `The Four-Part Legal Shape` |
| section_purpose | Explain the mechanism: defect, warnings, causation, foreseeability, and jurisdiction. |
| audience_state_entering | Wants the mechanism behind the pressure. |
| audience_state_leaving | Understands the moving parts without receiving the final compressed payoff. |
| assigned_source_ids | `["LAW-001", "LAW-002", "LAW-003", "LAW-004", "LAW-005"]` |
| required_source_ids | `["LAW-001", "LAW-002", "LAW-003", "LAW-004"]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-002", "IMG-006"]` |
| required_concrete_image_ids | `["IMG-001", "IMG-002"]` |
| reveal_withhold_items | Reveal RW-004; partially reveal RW-006. |
| open_loop_actions | Partially close LOOP-002; carry LOOP-001. |
| must_reveal | Defect categories, causation, foreseeable use / misuse, warning adequacy. |
| must_withhold | Final seller-specific synthesis. |
| must_not_do | Do not become a dense legal encyclopedia; do not present state-specific advice. |
| success_criteria | Mechanism is clear and source-backed. |

### 7.7 Examples / Mini-Stories

| Field | Value |
| --- | --- |
| section_id | `sec_007_examples` |
| canonical_section_type | `examples_mini_stories` |
| section_title_working | `Two Misuse Scenarios` |
| section_purpose | Make the abstract mechanism concrete with simple hypothetical scenarios. |
| audience_state_entering | Understands the mechanism abstractly. |
| audience_state_leaving | Can picture the difference between unforeseeable misuse and foreseeable misuse. |
| assigned_source_ids | `["LAW-003", "LAW-004"]` |
| required_source_ids | `["LAW-004"]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-002", "IMG-006"]` |
| required_concrete_image_ids | `["IMG-006"]` |
| reveal_withhold_items | Carry RW-006. |
| open_loop_actions | Carry LOOP-001; partially close LOOP-002. |
| must_reveal | A hypothetical foreseeable misuse example and a hypothetical unpredictable misuse example. |
| must_withhold | Do not claim either hypothetical decides every case. |
| must_not_do | Do not invent a real case; label examples as hypotheticals. |
| success_criteria | Examples clarify the mechanism, not decorate it. |

### 7.8 Complication / Escalation / Reversal

| Field | Value |
| --- | --- |
| section_id | `sec_008_complication` |
| canonical_section_type | `complication_escalation_reversal` |
| section_title_working | `The Seller Is Not Outside the Chain` |
| section_purpose | Reframe the article from manufacturer-only liability to product-chain exposure for sellers. |
| audience_state_entering | Understands manufacturer liability can survive some misuse. |
| audience_state_leaving | Understands why sellers still need to care even when the question names the manufacturer. |
| assigned_source_ids | `["LAW-001", "ASR-002", "ASR-003"]` |
| required_source_ids | `["LAW-001"]` |
| assigned_concrete_image_ids | `["IMG-003", "IMG-004", "IMG-005"]` |
| required_concrete_image_ids | `["IMG-005"]` |
| reveal_withhold_items | Carry RW-006; intensify RW-005. |
| open_loop_actions | Reframe LOOP-003; sharpen LOOP-001. |
| must_reveal | Product liability can involve the chain of manufacture and sale; ecommerce sellers should not assume the manufacturer question excludes them. |
| must_withhold | Final compressed takeaway. |
| must_not_do | Do not say Amazon sellers are automatically liable; do not cite unsupported campaign claim amounts. |
| success_criteria | Meaningful turn; seller relevance without overclaiming. |

### 7.9 Final Build

| Field | Value |
| --- | --- |
| section_id | `sec_009_final_build` |
| canonical_section_type | `final_build` |
| section_title_working | `The Question To Ask Instead` |
| section_purpose | Bring together misuse, foreseeability, warning adequacy, causation, jurisdiction, and product-chain exposure before payoff. |
| audience_state_entering | Has all pieces but not the compressed model. |
| audience_state_leaving | Ready for the final answer. |
| assigned_source_ids | `["LAW-001", "LAW-002", "LAW-003", "LAW-004", "ASR-003"]` |
| required_source_ids | `[]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-003", "IMG-006"]` |
| required_concrete_image_ids | `[]` |
| reveal_withhold_items | Prepare RW-006. |
| open_loop_actions | Prepare LOOP-001 closure; prepare LOOP-003 closure. |
| must_reveal | The better question: was the misuse foreseeable, was there a defect or warning problem, did it cause harm, and who was in the chain? |
| must_withhold | Final payoff sentence. |
| must_not_do | Do not recap every source; do not drag. |
| success_criteria | Threads converge without full payoff yet. |

### 7.10 Payoff / Resolution

| Field | Value |
| --- | --- |
| section_id | `sec_010_payoff` |
| canonical_section_type | `payoff_resolution` |
| section_title_working | `The Real Answer` |
| section_purpose | Close the central loop with the promised model payoff. |
| audience_state_entering | Ready for answer. |
| audience_state_leaving | Understands the conditional answer and why it matters. |
| assigned_source_ids | `["LAW-001", "LAW-002", "LAW-003", "LAW-004", "LAW-005"]` |
| required_source_ids | `["LAW-001", "LAW-003", "LAW-004"]` |
| assigned_concrete_image_ids | `["IMG-001", "IMG-006"]` |
| required_concrete_image_ids | `[]` |
| reveal_withhold_items | Reveal RW-006. |
| open_loop_actions | Close LOOP-001 and LOOP-002. |
| must_reveal | Incorrect use is not the end; the analysis turns on foreseeability, defect/warning, causation, and jurisdiction. |
| must_withhold | No new unresolved central question. |
| must_not_do | Do not provide legal advice; do not imply universal outcome. |
| success_criteria | Payoff answers headline and hook promise exactly. |

### 7.11 Exit / CTA

| Field | Value |
| --- | --- |
| section_id | `sec_011_exit` |
| canonical_section_type | `exit_cta` |
| section_title_working | `Before the Claim` |
| section_purpose | End with a clean implication for ecommerce sellers without reopening the loop. |
| audience_state_entering | Understands the legal model. |
| audience_state_leaving | Leaves with a practical risk-check frame. |
| assigned_source_ids | `["ASR-001", "ASR-002", "ASR-004"]` |
| required_source_ids | `["ASR-004"]` |
| assigned_concrete_image_ids | `["IMG-003", "IMG-004"]` |
| required_concrete_image_ids | `[]` |
| reveal_withhold_items | No major withheld item remains. |
| open_loop_actions | Close LOOP-003; do not reopen LOOP-001. |
| must_reveal | Final implication: sellers should understand exposure before a claim, not after. |
| must_withhold | Do not introduce new legal test. |
| must_not_do | Do not hard-sell Assureful; do not say "contact us for legal advice." |
| success_criteria | Short clean ending; no dead air; no new central loop. |

## 8. Evidence Assignment Notes

- `LAW-003` and `LAW-004` are the core route sources because they support the misuse / foreseeable misuse distinction.
- `LAW-001` and `LAW-002` provide product-liability context and defect categories.
- `LAW-005` supports the idea that product-safety analysis can consider consumer misuse and foreseeability.
- `ASR-001`, `ASR-002`, and `ASR-003` are audience and brand-context sources, not legal proof of liability.
- `ASR-004` is a writing-governance source: use it to enforce specificity and anti-fabrication.

## 9. Outliner Self-Check

| Check | Result |
| --- | --- |
| Packaging kept outside writer-loop section plans | pass |
| Body sequence starts with Hook / Entry Point | pass |
| Setup comes before Curiosity Transition | pass |
| Every body section has stable id | pass |
| Every body section has concrete usage candidates | pass |
| Required source ids are subset of assigned source ids | pass |
| Central loop has planned closure | pass |
| Emotional thread is source-supported and bounded | pass |
| No universal legal answer promised | pass |
| Payoff matches central gap focus | pass |

## 10. Outliner Verdict

```text
Ready for Plan Validator.
```
