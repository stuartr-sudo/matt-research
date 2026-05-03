# Writing System Content Researcher

This document describes the implemented content-research boundary.

## Critical Correction

The Content Researcher is not one step.

It is two separate steps:

```text
Discovery
-> human approval
-> full retrieval
-> Information Gatherer
```

Discovery excerpts are only for the human to decide whether a source looks relevant.

They must not be passed to the Information Gatherer as source material.

The Information Gatherer only receives full retrieved content from approved sources.

## Purpose

The Content Researcher sits before the Information Gatherer.

It does not:

- write the article,
- choose the route,
- create the outline,
- extract the final structured facts,
- ask the Writer to work from snippets.

Its job is to support human source selection, then retrieve the approved source content in full.

## Retrieval Approaches

The researcher supports two broad discovery approaches.

### Topic-Based Discovery

Used to find trending, evergreen, historic, current, or topical material.

This can return:

- articles,
- explainers,
- legal guides,
- primary-source pages,
- current discussions,
- historical context sources.

### PAA-Based Discovery

Used to find People Also Ask questions and related source pages.

The question and snippet are treated as approval material only.

If approved, the linked source is retrieved in full before downstream stages can use it.

## Implemented Phases

### 1. Discovery

Code:

[api/lib/writingSystem/contentResearcher.js](/Users/stuarta/stitch/api/lib/writingSystem/contentResearcher.js:1)

Function:

```text
discoverContentCandidates()
```

Output:

```text
discovery_candidates[]
research_log[]
raw_context
telemetry
```

Each candidate has:

```text
candidate_id
discovery_type
title
url
source_name
published_date
query
excerpt_for_human_review
reason_found
retrieval_status
```

The excerpt is intentionally short. It exists only so the user can approve or reject the source.

### 2. Full Retrieval

Function:

```text
retrieveApprovedSources()
```

Input:

```text
approved_source_requests[]
```

Each approved request has:

```text
candidate_id
url
approved_by
approval_note
```

Output:

```text
source_material[]
retrieval_log[]
raw_context
telemetry
```

Each full source has:

```text
source_id
candidate_id
source_type
title
url
content
content_format
retrieval_tool
retrieved_at
content_length
content_truncated
retrieval_note
```

This is the only output that should feed the Information Gatherer.

## Tools Used

The implementation reuses:

- [api/lib/exaResearch.js](/Users/stuarta/stitch/api/lib/exaResearch.js:1)
- [api/lib/serpResearch.js](/Users/stuarta/stitch/api/lib/serpResearch.js:1)
- [api/lib/fichteanWriter/core/deepResearch.js](/Users/stuarta/stitch/api/lib/fichteanWriter/core/deepResearch.js:1), optional legacy path only

Discovery uses Exa search highlights, SERP organic results, SERP People Also Ask, and SERP case-law search where available.

Full retrieval uses Exa Contents on approved URLs.

## Modes

```text
fixture
auto
live
legacy_fichtean_deep_research
```

### fixture

Uses a local fixture source for contract tests only.

### auto

Uses real Exa/SERP tools when keys are available.

If no keys are available, the old one-shot runner falls back to fixture mode. The discovery CLI still records the phase and artifacts.

### live

Requires `EXA_API_KEY` or `SERP_API_KEY` for discovery.

Full retrieval requires `EXA_API_KEY`.

### legacy_fichtean_deep_research

Uses the original Fichtean `runDeepResearch` pathway.

This remains available for comparison, but it is not the preferred default because it returns a synthesized old-research shape rather than the new discovery-approval-retrieval structure.

## CLI

Discovery only:

```sh
npm run writing-system:research-test -- --phase=discover --mode=auto "Can a manufacturer be liable if someone uses a product incorrectly?"
```

This writes:

```text
00-discovery/discovery-candidates.json
00-discovery/approval-template.json
00-discovery/research-log.json
00-discovery/research-context.json
```

Human approval then happens by editing `approval-template.json`.

Rows with `selected: false` are ignored. Selected rows are retrieved.

Full retrieval:

```sh
npm run writing-system:research-test -- --phase=retrieve --mode=auto --approved-file=/path/to/approval-template.json "Can a manufacturer be liable if someone uses a product incorrectly?"
```

This writes:

```text
01-retrieval/sources.json
01-retrieval/retrieval-log.json
01-retrieval/research-context.json
01-retrieval/quality-report.json
```

Smoke test only:

```sh
npm run writing-system:research-test -- --phase=full --mode=auto --auto-approve=4 "Can a manufacturer be liable if someone uses a product incorrectly?"
```

`--auto-approve` exists only to test the plumbing without a UI.

It must not become the production decision path.

## Runner Boundary

The dry-run runner can still use:

```sh
npm run writing-system:dry-run -- --research=fixture
```

If using live research in the dry-run runner, the run must provide approved sources or use `--auto-approve=N` for smoke testing only:

```sh
npm run writing-system:dry-run -- --research=auto --auto-approve=4 "Can a manufacturer be liable if someone uses a product incorrectly?"
```

The correct production flow is:

```text
discover
-> user approves candidates
-> retrieve full approved content
-> Information Gatherer
```

## Current Boundary

The content researcher now has the correct phase split.

The next product decision is whether approval happens through:

- a simple file-based approval pass,
- a small admin UI,
- or the existing Assureful interface pattern.

The technical contract should remain the same whichever interface is used.
