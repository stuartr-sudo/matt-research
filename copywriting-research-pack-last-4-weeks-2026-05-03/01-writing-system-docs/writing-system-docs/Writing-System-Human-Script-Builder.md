# Writing System Human Script Builder

This document defines the corrected control layer between research and writing.

## Core Rule

The AI does not choose the angle.

The AI does not decide which research becomes the hook, gap, complication, or payoff.

The Information Gatherer creates a neutral research inventory. The human builds the script plan.

## Stage Shape

```text
PAA / topic selection
-> approved source retrieval
-> full source documents
-> Information Gatherer
-> neutral research inventory
-> human route selection
-> human section assignment
-> plan compiler / validator
-> section writer loop
```

## Research Inventory

The left panel should show source-backed research inventory, not AI angle suggestions.

Inventory item types:

```text
fact
requirement
definition
number
process_step
example
case_study
risk
claim
quote
mechanism
source_excerpt
uncertainty
brand_claim
visual_detail
other
```

Each item should show:

```text
item text
source document(s)
source ids
confidence
tags
review status
reuse scope
human note
```

## Script Builder

The user selects a route.

The route opens an expanded structure in the right panel.

The user can:

```text
drag inventory items into sections,
assign an item role,
type human notes,
add must-include material,
add must-withhold material,
define open-loop notes,
define payoff role,
duplicate a plan into a new variation.
```

## Route Ownership

The route is human-selected.

Route scores from the Information Gatherer can exist for diagnostics, but they must not auto-select the route.

Allowed routes:

```text
i_type_to_d_type_explainer
d_type_to_i_type_investigative_backtrack
news_presenting_hard_lead
counter_intuitive_insight
transformation_story
framework_list_explainer
```

## Plan Compiler Boundary

The Outliner becomes a compiler.

It receives:

```text
selected route,
route structure,
human notes,
assigned inventory items,
must-include instructions,
must-withhold instructions,
open-loop notes,
intended payoff,
source material references.
```

It produces writer-ready section contracts.

It must not:

```text
choose a different route,
invent an angle,
move assigned material to unrelated sections,
replace human notes with its own creative idea,
turn the plan into a generic explainer.
```

## Variations

A variation is a new `article_script_plans` row with `parent_script_plan_id` pointing to the original plan.

The variation reuses the same selected unit and research inventory.

The user can swap assignments, change the route, or change the angle while preserving the source library.

