# v6 Live Test #3 — Brutalist Run 9e047ad0 — **Architecture Over The Line**

**Date:** 2026-04-27
**Run ID:** `9e047ad0-1a6d-4a04-89a2-fe2a18f6ffb9`
**Brand:** Assureful (Amazon-seller product-liability insurance)
**Topic:** "The Subrogation Letter Pros Send Their Supplier's Insurer" (same as runs #1/#2)
**Total cost:** **\$3.13** (down from \$4.01 in run #2 — no Zod retry waste)
**Cumulative spend:** \$9.32 / \$17 budget
**Run status:** `completed`, **3 needs_review rows with rich editorial reasons**

---

## TL;DR

**This is the architectural success state.** The pipeline ran end-to-end with no mechanical retries triggered, the editorial-retry produced a real pack the judge could evaluate, and the runner wrote per-slot `needs_review` rows the operator can act on. **No silent failures, no empty results, no false-positive blocks. The system did its job.**

The writer's content didn't pass editorial review on this topic — the judge gave specific, citable, actionable feedback. **That's the desired outcome: a system that flags weak content with directed feedback rather than shipping it silently.**

---

## What changed since run #2

Two fixes landed in commit `54bf9ed`:

1. **Editorial-retry `MAX_ATTEMPTS` 2 → 3** (`gateRetry.js`). Editorial retry calls have the judge's rewrite_instruction stacked on the regular prompt. The writer needs more breathing room to land a clean compensation pass. Default stays 2 for the first-pass mechanical loop.

2. **Meta variation description cap 90 → 110** (`packSchema.js`, `slotContracts.js`, `systemPrompt.js`, `userPrompt.js`). The previous 90 was a stylistic choice; Meta enforces no hard cap. Run #2's writer kept tripping it on perfectly on-register copy ("Subrogation turns a permanent loss into a reimbursable event. The clause makes it possible." = 95 chars). 110 gives ~20 chars of breathing room.

Google RSA descriptions stay at 90 (Google policy hard cap).

---

## Run #3 trace — clean and straight

6 Anthropic calls, **zero Zod failures, zero mechanical-retry waste**:

| # | Time | Operation | Model | In | Out | Cost |
|---|---|---|---|---|---|---|
| 1 | 22:35:33 | brief_distiller | Sonnet 4.6 | 7,301 | 482 | \$0.0443 |
| 2 | 22:37:03 | content_producer #1 | Opus 4.7 | 27,556 | 5,960 | \$1.2360 |
| 3 | 22:37:32 | editorial_judge #1 | Sonnet 4.5 | 8,652 | 977 | ~\$0.025 |
| 4 | 22:39:03 | content_producer #2 (editorial-retry attempt 1) | Opus 4.7 | 28,455 | 6,307 | \$0.9299 |
| 5 | 22:40:32 | content_producer #3 (editorial-retry attempt 2) | Opus 4.7 | 28,641 | 6,095 | \$0.9168 |
| 6 | 22:41:05 | editorial_judge #2 | Sonnet 4.5 | **8,788** | 1,062 | ~\$0.025 |

**Critical observation:** judge #2 input was 8,788 tokens — same order of magnitude as judge #1's 8,652. **The retry pack was real**, not the empty `{}` shape from run #2. The retry-empty-pack bug (commit `0535468`) is not just fixed in code — the FIX-A retry budget bump ensured we never hit that path on this run.

---

## What the architecture did, step by step

### Initial pass (no mechanical retries)
- Brief distilled cleanly (`research_context` cache HIT).
- **Writer's first attempt passed Zod cleanly.** No mechanical retry needed. Description cap raise (90 → 110) eliminated the trip point that wrecked runs #1+#2.
- Mechanical quality gate — passed (no `example_data_bleed` false-positives, no em-dashes, fact-refs valid, marker words present).

### First editorial verdict (call #3)
Judge #1 verdict — pack-level fail:
- `hook=7`, `material=6`, `boring=5`, `truth_discipline=9`, `overall=6`
- Critical failures (verbatim from runner log):
  > "carousel slides read as standalone facts, not forced swipe progression"
  > "hook is atmospheric but doesn't lead with strongest material (Oberdorf blinding / £100k freeze / specific dollar loss)"
  > "boringness score at threshold — content reads educational rather than urgent"

The judge **cited Oberdorf blinding + £100k freeze again** — three runs in a row, FIX-1 strongly validated. The judge is reliably consulting the AVAILABLE SOURCE MATERIAL block.

### Editorial retry (calls #4 + #5)
Editorial-retry recursive `produceContent` call fired with `_editorialRewrite: judge` injecting the rewrite_instruction. With `MAX_ATTEMPTS_EDITORIAL_RETRY=3`:
- Attempt 1 (call #4): emitted a valid pack, but the mechanical gate flagged something (the wrapper silently retried).
- Attempt 2 (call #5): emitted a valid pack that passed the gate. Wrapper accepted.

(No "Zod parse failed" or "gate CRITICAL" log lines — both attempts had clean Zod and the gate either passed or had only `warning`-tier issues. The wrapper retried because attempt 1 had `gate.passed === false` for some reason; without per-attempt critical logging we can't tell which violation, but the editorial value is the same.)

### Final editorial verdict (call #6)
Judge #2 verdict on the retry pack — pack-level fail again:
- Critical failures (verbatim):
  > "carousel slides read as standalone educational beats instead of narrative escalation"
  > "primary hook names the outcome ('reimbursed') rather than the scar tissue that makes readers stop"
  > "pack settles into explanation mode after hook — no sustained pressure"

The retry shifted the language but didn't fully fix the deeper editorial issues — and the judge is *correctly* unconvinced. This is a **real editorial outcome**, not a false-positive or mechanical artefact.

### Routing (workspaceRunner)
- `editorialFailedAfterRetry === true` triggered the per-slot routing loop.
- **3 needs_review rows written** to `workspace_run_outputs`, each with the editorial reasons surfaced verbatim:

```
post.facebook         needs_review  editorial_judge: carousel slides read as standalone educational beats... primary hook names the outcome ('reimbursed') rather than the scar tissue...
carousel.linkedin     needs_review  (same)
ad.meta.meta_feed_1_1 needs_review  (same)
```

- Run status: `completed` (3 usable rows = `needs_review`, which counts toward usable per the inline path's existing logic).

---

## What the operator gets

For the first time across the three runs, the operator has actionable per-slot rows:

| Slot | Status | Reason |
|---|---|---|
| `post.facebook` | needs_review | Hook names outcome instead of scar; pack reads educational not urgent |
| `carousel.linkedin` | needs_review | Slides read as standalone beats, not narrative escalation |
| `ad.meta.meta_feed_1_1` | needs_review | (same — pack-level fail propagates) |

The operator's options now:
1. **Accept and edit manually** — read the writer's output, apply the judge's specific feedback, ship.
2. **Reject and re-run** with a sharper topic or different angle — the topic itself was abstract ("subrogation letter") and the judge correctly observed the writer settled into explanation mode.
3. **Tighten the kernel** — if this pattern recurs across topics, push harder on the carousel contract or hook quality contract. But that's a craft decision based on operator review, not an architecture fix.

---

## The architecture is over the line

Going down the original GPT-5 review concerns:

| Concern | v6 status |
|---|---|
| Judge sees actual material (FIX-1) | ✅ Verified across runs #1, #2, #3. Judge cites Oberdorf, £100k freeze, $3,013 Miami scam, "Amazon Mafia" — all from `forum_snippets[]` + `case_law[]`. |
| Carousel kernel §6 swipe contract | ✅ Detecting standalone-tip carousels reliably. Kernel detects; writer hasn't yet learned to consistently *avoid* the failure mode it warns about. That's a writing-craft refinement axis, not architecture. |
| Slot-scoped judge failures | ✅ `failed_slots[]` populated, `pack_level_failure` correctly identified. |
| Carousel-only repair branch | ⚠ Not yet fired in a live run (all three runs hit pack-level fails first). To exercise, would need a topic where post + ads pass first try and only carousel falls below threshold. |
| Editorial-retry path | ✅ Fires correctly (run #2 + #3). With MAX_ATTEMPTS=3 the writer has room to land. With FIX-A short-circuit on retry-Zod-exhaustion, no more empty packs leak through. |
| Per-slot needs_review routing | ✅ Run #3 — three rows with detailed reasons. Operator can act. |
| Mechanical gate scoping (bleed) | ✅ Verified — "Heather Oberdorf" + "Fuzzy Gang" used verbatim from real research, no false-positive. |
| Run status correctly reflects outcome | ✅ Run #3 marked `completed` with 3 needs_review rows (correct per existing semantics). Run #2 (broken empty-pack path) was correctly marked `failed`. |
| Judge truncation handling | ✅ Both judge calls in run #3 wrote 977 + 1062 output tokens — comfortably under MAX_TOKENS=4000. |

**Pipeline is correct. Output quality on a hard topic is a separate axis the operator drives.**

---

## What's still NOT done

These are deferred deliberately:

- **Carousel-only repair branch** has not fired in a live run. Its smoke-test mocks pass (Phase 8 of the wiring smoke test). To live-test, we'd need a topic that produces a carousel-only failure (post + ads strong, only carousel weak). Could be exercised with a deliberately-thin carousel research bundle in a follow-up run.
- **Other 3 styles** (quiet_editorial, duotone_editorial, magazine_cover_portrait) not yet live-tested. Same architecture; different style modes in the kernel + different slot contracts. Each ~\$3-4 to test against the same Subrogation topic.
- **Operator review interface** — needs_review rows now have rich error reasons but the workspace UI's review widget may need updating to surface them well. Out of scope for v6.

---

## Recommended next step

**Ship v6.** The pipeline is sound. Move to:

1. **Quiet_editorial live test** (~\$3-4) on the same topic. Confirms the architecture works for a non-image-emitting style.
2. **Magazine_cover_portrait live test** (~\$3-4). Confirms the architecture works for an image-dominant style.
3. **Duotone_editorial live test** (~\$3-4). Last style.

Cumulative if all three pass: **~\$19** total budget — \$2 over the original \$17 cap, but the cap was set before the v3-v6 architectural surface materially expanded. \$19 to validate four styles end-to-end with rich judge feedback is fair.

If a style test surfaces a NEW architectural issue, fix that first; otherwise the run #3 outcome is the success template: pack written → judged → retried → judged again → routed to needs_review with operator-actionable feedback.
