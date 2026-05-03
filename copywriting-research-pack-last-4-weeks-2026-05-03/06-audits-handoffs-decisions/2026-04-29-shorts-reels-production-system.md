# Shorts/Reels Production System - Architecture Specification v1

**Status:** Source-of-truth architecture draft  
**Created:** 2026-04-29  
**Scope:** Brand Kit controlled short-form video production for Short/Reel, Kinetic, Comic, and Series outputs.  
**Important:** This is a clean rebuild. Existing Shorts/Workbench/Storyboard code is reference material only.

---

## 0. Non-Negotiables

This system must not repair or extend the broken old Shorts Builder as the primary architecture. It must build a new durable production system and selectively salvage proven parts only after they are inspected.

Implementation rules:

1. No stubs.
2. No hardcoded fake data.
3. No hidden demo paths in production flow.
4. No silent fallbacks that produce weaker output.
5. No continuing after failed generation by substituting generic text, generic images, or fake assets.
6. No model choice outside the selected Brand Kit defaults unless the user explicitly overrides it.
7. No Shorts/Reels output without a persisted source narrative or source topic.
8. No scene generation without a persisted scene plan.
9. No final assembly without persisted media assets.
10. No temporary FAL/provider URLs left as final records; generated media must be uploaded to durable storage.
11. Every generated artifact must map back to Supabase.
12. Every LLM input field must be explicitly mapped from persisted data.
13. Every LLM output must validate against a schema before it is saved.
14. External API calls retry with exponential backoff and jitter up to 3 retries.
15. After 3 failed attempts, the step is marked failed with the real error and the run pauses.
16. The app must never hide failed continuity, audio, caption, image, video, or assembly steps.

The goal is not to create a one-click toy. The goal is to create a brand-aware production system that can turn an approved narrative into high-retention short-form video while preserving continuity, pacing, and production quality.

---

## 1. Product Definition

The Shorts/Reels Production System creates video outputs from a brand-approved source narrative.

Supported production types:

```text
Short/Reel
Kinetic Video
Comic Video
Series
```

The selected Brand Kit determines which production types are enabled for that brand.

The system can start from:

```text
Approved Master Narrative
Approved Master Narrative branch
```

V1 source rule:

```text
Short/Reel production starts only from an approved Master Narrative or approved Master Narrative branch.
```

V2 source options, not first build:

```text
Brand Kit + approved topic candidate + distilled research
Manual topic, only if Brand Kit and research rules allow it
Series episode plan
```

The V2 Shorts-First flow is useful, but it is deliberately excluded from V1 so the first build has one clean source path and one approval model.

When the source is an approved Master Narrative, the Shorts/Reels system must preserve the approved core:

```text
question/topic
angle
approved script
approved facts
approved narrative tension
approved primary image concept, when useful
audience framing
Brand Kit intelligence
```

The Shorts/Reels system may adapt the narrative into voiceover, scenes, visuals, music, SFX, captions, thumbnail/first-frame, and platform packaging. It must not invent a new factual story unless a research step provides it and the human approves it.

---

## 2. Relationship To Master Narrative

Master Narrative and Shorts/Reels are separate layers.

Master Narrative owns:

```text
research
distillation
Fichtean arc
hooks
human-approved script branches
platform text/image outputs for posts, ads, stories, carousels
composition for static/platform visual outputs
```

Shorts/Reels owns:

```text
voiceover script adaptation
scene planning
shot planning
image generation
video generation
kinetic animation
comic panel planning
series arc planning
voiceover generation
music direction and generation
SFX direction and generation
caption/subtitle styling
thumbnail/first-frame direction
continuity analysis
assembly
scene repair
final review
publishing/calendar handoff
```

This distinction matters:

```text
Master Narrative platform writers must not add voiceover, SFX, music, metadata, or thumbnail direction.
Shorts/Reels production writers must add those things because video production requires them.
```

---

## 3. Brand Kit Control

The Brand Kit is the production control plane.

Required Brand Kit production configuration:

```json
{
  "shorts_reels": {
    "enabled": true,
    "enabled_production_types": ["short", "kinetic", "comic", "series"],
    "default_production_type": "short",
    "platforms": ["youtube_shorts", "instagram_reels", "tiktok"],
    "dimensions": {
      "short": "9:16",
      "kinetic_under_180s": "9:16",
      "kinetic_over_180s": "16:9",
      "comic_under_180s": "9:16",
      "comic_over_180s": "16:9"
    },
    "image_models": {
      "default": "fal_nano_banana",
      "allowed": ["fal_nano_banana", "fal_flux", "fal_seedream", "fal_imagen4"],
      "fallback_allowed": false
    },
    "video_models": {
      "default_i2v": "fal_veo3",
      "default_r2v": "fal_kling_o3",
      "allowed": ["fal_veo3", "fal_veo3_lite", "fal_kling_v3", "fal_kling_o3"],
      "generate_audio": false
    },
    "voiceover": {
      "enabled": true,
      "provider": "minimax",
      "voice_id": "string",
      "voice_style": "string",
      "speed": 1.0,
      "pause_policy": "preserve_beat_markers"
    },
    "music": {
      "enabled": true,
      "model": "elevenlabs_music",
      "default_mood": "string",
      "instrumental_only": true,
      "volume": 0.15
    },
    "sfx": {
      "enabled": true,
      "density": "light | medium | high",
      "library_first": true
    },
    "captions": {
      "enabled": true,
      "style": "word_pop | karaoke_glow | word_highlight | news_ticker | brand_custom",
      "position": "top | center | bottom",
      "font": "string",
      "highlight_color": "brand.accent"
    },
    "visual_style": {
      "style_id": "string",
      "style_prompt": "string",
      "lighting": "string",
      "mood": "string",
      "intensity": "balanced"
    },
    "continuity": {
      "mode": "continuous | fresh_consistent",
      "analyze_previous_video": true,
      "analyze_last_frame": true,
      "provider": "google_gemini_video"
    },
    "hard_rules": [],
    "prohibited_elements": []
  }
}
```

Storage location:

```text
brand_kit.production_defaults.shorts_reels
```

Reason:

```text
brand_kit.production_defaults already exists as the per-brand production settings JSONB.
Shorts/Reels model defaults, voice defaults, caption defaults, continuity defaults, and enabled production types are production settings.
brand_profiles remains responsible for profile-level publishing choices, audience research, output formats, platform maps, and design language.
```

The UI may read the active `brand_profiles` row alongside the selected `brand_kit`, but the executable Shorts/Reels production configuration lives under `brand_kit.production_defaults.shorts_reels`.

If a Brand Kit does not enable a production type, the UI must not present that type as available for production. If a required model or voice configuration is missing, the app must surface a configuration error instead of guessing.

---

## 4. End-To-End Flow

```text
Brand Kit
→ Source Narrative selection
→ Production Type selection
→ Production defaults loaded from Brand Kit
→ Shorts/Reels Source Adapter
→ Video Arc + Runtime Planner
→ Voiceover Script Planner
→ Scene Planner
→ Human review of production plan
→ Asset Generation Runner
→ Per-scene image/video generation
→ Last frame + previous video continuity analysis
→ Next-scene continuity packet
→ Audio generation
→ Captions/subtitles
→ Assembly
→ Human review / scene repair / reassembly
→ Final approval
→ Publishing/calendar handoff
```

The UI must show the user where they are in this sequence and what is ready/missing.

---

## 5. Source Adapter

The Source Adapter converts the selected source into a normalized production input.

Input types:

```text
master_narrative
master_narrative_branch
topic_candidate
manual_topic
series_episode
```

Normalized output:

```json
{
  "source_type": "master_narrative",
  "source_id": "uuid",
  "brand_kit_id": "uuid",
  "question_id": "uuid",
  "topic_candidate_id": "uuid | null",
  "approved_script": "string",
  "approved_hook": "string",
  "approved_angle": "string",
  "approved_facts": [],
  "forbidden_facts": [],
  "audience_pack": {
    "debono_hat": "red",
    "schwartz_stage": "problem_aware",
    "golden_path": "red_problem_aware",
    "audience_language": [],
    "objections": [],
    "desires": []
  },
  "brand_context": {},
  "primary_image_concept": "string | null",
  "research_snapshot": {}
}
```

Rules:

1. Downstream video writers receive the normalized source input, not raw loose app state.
2. The approved source script is the factual boundary.
3. Any new factual claim must be traceable to approved facts or a selected research candidate.
4. The source adapter must save a snapshot for auditability.

---

## 6. Production Types

### 6.1 Short/Reel

Short/Reel is the standard 9:16 video output.

Characteristics:

```text
voiceover-driven
scene-based
AI-generated images
I2V/R2V video clips
continuity analysis between scenes
music + SFX + captions
thumbnail/first-frame direction
platform packaging
```

Default runtime:

```text
60-75 seconds, unless Brand Kit explicitly allows another range
```

Clip duration constraints:

```text
provider/model minimum duration must be respected
provider/model maximum duration is 8 seconds by default
the full Short/Reel is stitched from multiple generated clips
clip count is solved after voiceover timing, not guessed before voiceover exists
```

### 6.2 Kinetic Video

Kinetic uses still images animated with motion, transitions, overlays, and dense audio design. It is useful for lower cost, longer runtime, or visual concepts where I2V consistency is unreliable.

Characteristics:

```text
image generation only
server-side FFmpeg animation
camera movement through still images
motion overlays
dense SFX optional
music + voiceover + captions
can produce 9:16 or 16:9
```

Default runtime:

```text
60-300 seconds
duration is selected from Brand Kit production configuration
```

Kinetic does not need I2V scene continuity, but it still needs visual continuity across generated images.

### 6.3 Comic Video

Comic mode turns the narrative into panel pages, then animates through the panels.

Characteristics:

```text
panel planning
panel image generation
comic page composition
camera path through page
panel transitions
voiceover/music/SFX/captions
```

Default runtime:

```text
60-300 seconds
duration is selected from Brand Kit production configuration
```

Comic requires stable visual characters, locations, and props across panels. Character reference strategy must be explicit.

### 6.4 Series

Series creates multiple connected episodes from a brand-approved premise or Master Narrative family.

Series owns:

```text
series premise
episode count
episode arc
recurring characters or motifs
visual continuity bible
episode-to-episode memory
per-episode production plan
per-episode assets
series-level publishing metadata
```

Series output can produce any of:

```text
Short/Reel episodes
Kinetic episodes
Comic episodes
mixed-format episodes, if Brand Kit allows it
```

Series must not be a loose batch of unrelated shorts. It must have a persisted series arc and episode map.

---

## 7. Writer And Planner Agents

The new system should use separate focused agents/calls. It should not ask one overloaded LLM to produce everything at once.

Required planning steps:

```text
1. Source Adapter
2. Production Mode Router
3. Video Arc + Runtime Planner
4. Voiceover Script Adapter
5. Scene Planner
6. Visual Continuity Planner
7. Audio Director
8. Caption Director
9. Thumbnail / First-Frame Director
10. Post-Production Director
11. Mode-Specific Production Director
```

The exact call count can be optimized with caching and batching, but the responsibilities must remain separated in code and persisted outputs.

---

## 7A. Script Writing System - Priority Layer

Script writing is the pivotal layer of the Shorts/Reels system. If the script is weak, no visual model, voice model, caption style, or edit pass can rescue the output.

The system must not treat script writing as a generic "make a short from this" call. It must treat it as a dedicated multi-step narrative process with human review before visual production.

### 7A.1 Script Writing Goal

The script system adapts an approved source narrative into a spoken, high-retention short-form video script.

It must preserve:

```text
approved facts
approved angle
approved audience psychology
approved open loop
approved emotional endpoint
approved brand constraints
approved narrative tension
```

It must transform:

```text
written narrative → spoken voiceover
static script beats → timed video beats
reader pacing → viewer/listener pacing
text-based implication → audiovisual implication
single script → mode-aware video script
```

It must not:

```text
invent new facts
flatten the story into explanation
turn the script into Wikipedia narration
over-explain what the viewer can infer
add CTAs unless Brand Kit/output requires it
write visual prompts before the narrative spine is approved
write SFX/music as generic mood tags
generate scenes before the voiceover arc is locked
```

### 7A.2 Script Inputs

Every script-writing run must receive a persisted source packet.

Required inputs:

```text
Brand Kit intelligence
Brand Kit Shorts/Reels production config
source narrative snapshot
approved facts
forbidden facts
audience pack
DeBono Hat
Schwartz Awareness stage
Golden Path, if present
emotional driver
brand voice constraints
source open loop
source kicker/reframe
selected production type
target platform/dimension
target runtime
mode constraints: Short/Reel, Kinetic, Comic, or Series
```

The writer should receive distilled/approved information, not loose raw research. Raw research remains traceable in Supabase but must not be dumped into downstream prompts unless the step explicitly needs source inspection.

### 7A.3 Script Output Objects

The script system must persist separate objects:

```text
shorts_script_strategy
shorts_opening_options
shorts_approved_opening
shorts_voiceover_beats
shorts_voiceover_script
shorts_script_quality_review
shorts_script_revision
shorts_approved_script
```

The approved script is the only object allowed to feed scene planning.

Persisted table mapping:

```text
shorts_script_strategy -> narrative_shorts_script_plans
shorts_opening_options -> narrative_shorts_opening_options
shorts_approved_opening -> narrative_shorts_opening_options.status = approved
shorts_voiceover_beats -> narrative_shorts_voiceover_beats
shorts_script_quality_review -> narrative_shorts_script_reviews.review_type = quality_gate
shorts_script_revision -> narrative_shorts_script_reviews.review_type = revision
shorts_approved_script -> narrative_shorts_script_plans.status = approved
```

### 7A.4 Script Call Sequence

The recommended call sequence:

```text
1. Script Strategy Planner
2. Production-Type Script Router
3. Mode-Specific Opening Writer
4. Human approves opening
5. Mode-Specific Beat Voiceover Writers, sequential
6. Mode-Specific Beat Production Notes
7. Narrative Stitcher
8. Script Critic
9. Revision Writer
10. Deterministic Quality Gates
11. Human approves voiceover script
12. Scene Planner begins
```

This sequence is intentionally separated. The system must not ask one LLM to produce strategy, hook, full voiceover, scenes, visuals, SFX, music, thumbnail, and metadata in a single request.

The first strategy layer can be shared because the story spine is shared. After that, the writers should branch by production type. The system must not use one generic "video script writer" for Short/Reel, Kinetic, Comic, and Series.

### 7A.4.1 Production-Type Script Router

The Production-Type Script Router selects the correct script call family after the strategy is created.

Router output:

```json
{
  "production_type": "short",
  "writer_family": "short_reel_writer",
  "beat_to_scene_policy": "one_beat_per_scene",
  "scene_motion_policy": "single_scene_multi_shot_allowed",
  "retention_policy": {
    "no_dead_zones": true,
    "beat_change_required": true,
    "visual_or_audio_stimulus_per_beat": true,
    "max_static_seconds_without_change": 2
  },
  "mode_specific_constraints": []
}
```

The router must choose one of:

```text
short_reel_writer
kinetic_writer
comic_writer
series_writer
```

Each writer family shares the same facts and strategy, but receives different instructions, schemas, and quality gates.

### 7A.5 Script Strategy Planner

The Script Strategy Planner does not write final prose.

It decides:

```text
dominant open loop
opening contradiction
viewer assumption to challenge
what the viewer should infer
what must be withheld
what must be revealed
where backstory enters
what backstory increases tension
where the scale shifts
where the mechanism is revealed
how the kicker opens the larger idea
runtime allocation
mode-specific pacing
```

Output schema:

```json
{
  "dominant_open_loop": "string",
  "viewer_assumption": "string",
  "assumption_violation": "string",
  "inference_gap": "string",
  "emotional_endpoint": "string",
  "backstory_policy": {
    "required": true,
    "why_it_increases_tension": "string",
    "allowed_backstory_facts": [],
    "excluded_backstory_facts": []
  },
  "beat_strategy": [
    {
      "beat_key": "hook",
      "job": "string",
      "viewer_question": "string",
      "open_loop_state": "opened | deepened | partially_closed | closed | reopened",
      "information_to_reveal": [],
      "information_to_withhold": [],
      "noun_visuals_to_use": [],
      "runtime_seconds": 6
    }
  ],
  "script_mode_notes": {
    "production_type": "short",
    "runtime_target_seconds": 60,
    "pacing_reasoning": "string"
  },
  "risk_flags": []
}
```

### 7A.6 Opening Writer

The Opening Writer creates options, not the full script.

For a Master Narrative source, it adapts the approved hook into video openings without changing the factual angle.

Recommended output:

```text
3 opening options for Short/Reel
3 opening options for Kinetic
3 opening options for Comic
episode-level opening strategy for Series
```

Opening types:

```text
contradiction-first
object-first
mid-story consequence
sensory shock
quiet wrongness
identity mirror
mechanism tease
```

Each opening must identify:

```text
what loop it opens
what it withholds
what assumption it violates
what concrete noun or visual it anchors
why the viewer needs the next line
```

Output schema:

```json
{
  "openings": [
    {
      "option_index": 1,
      "opening_type": "mid_story_consequence",
      "voiceover_text": "string",
      "dominant_open_loop": "string",
      "withheld_information": "string",
      "assumption_violation": "string",
      "noun_visual_anchor": "string",
      "why_it_earns_next_line": "string",
      "risk_flags": []
    }
  ]
}
```

Human approval is required after opening options. The rest of the script branches from the approved opening.

### 7A.7 Sequential Beat Voiceover Writers

After the opening is approved, the rest of the script is written sequentially.

Each beat writer receives:

```text
Brand Kit intelligence
source narrative snapshot
Script Strategy Plan
approved opening
previous approved/generated beats
current open loop state
current beat instructions
runtime remaining
facts already used
facts still available
viewer inference state
mode-specific pacing constraints
```

Each beat writer must output:

```json
{
  "beat_key": "context",
  "voiceover_text": "string",
  "runtime_estimate_seconds": 8,
  "open_loop_state": {
    "dominant_loop": "string",
    "status_before": "opened",
    "status_after": "deepened",
    "new_micro_loop": "string | null",
    "closed_micro_loop": "string | null"
  },
  "craft_reasoning": {
    "what_it_did": "string",
    "why_it_earns_next_line": "string",
    "what_it_withheld": "string",
    "viewer_inference_created": "string",
    "noun_visuals_used": [],
    "facts_used": []
  },
  "quality_self_check": {
    "no_new_facts": true,
    "sentence_limit_passed": true,
    "no_fluff": true,
    "audience_psychology_used": true,
    "mode_constraints_respected": true
  }
}
```

Beat writers:

```text
Hook / Opening
Context / Backstory
Escalation 1
Escalation 2
Climax / Mechanism Reveal
Kicker / Reframe
Optional Bridge or Re-hook for longer Kinetic/Comic/Series episodes
```

### 7A.8 Backstory Rule

Backstory is required, but it must earn its place.

The system should not ask whether backstory exists. It should decide how to introduce it so the opening becomes more tense.

Good backstory:

```text
makes the hook feel more impossible
adds a concrete object, place, date, routine, document, body, machine, bill, inbox, kitchen table, dashboard, or visible trace
shows the normal world before it breaks
sets up the mechanism without explaining it too early
gives the viewer enough to infer the missing piece
```

Bad backstory:

```text
explains the category
summarizes market context
adds Wikipedia exposition
repeats the hook
answers the mystery too early
uses abstract business nouns
```

### 7A.9 Micro-Open-Loop Discipline

Every beat must carry the viewer forward.

Allowed loop moves:

```text
open a loop
deepen tension
ground with evidence
shift scale
reveal mechanism
set up a reframe
land a punch
```

A micro-open-loop and an assumption violation are the same mechanic viewed from two sides:

```text
The viewer expects X.
The script gives them Y.
The viewer needs the next line to resolve the conflict.
```

Every beat output must state:

```text
current open loop
micro-loop opened, if any
micro-loop closed, if any
what remains unresolved
why the next line is necessary
```

### 7A.10 Inference Gap Rule

The script should let the viewer complete some connections.

The writer must not explain everything that the viewer can infer from juxtaposition.

Use:

```text
specific consequence + withheld mechanism
ordinary object + abnormal outcome
confident claim + delayed proof
expected conclusion + contradiction
physical evidence + emotional implication
```

Avoid:

```text
therefore
this means
in other words
the reason is simple
what this teaches us
the lesson is
```

The script should close the selected question while opening a larger idea.

### 7A.11 Positive, Neutral, And Wonder-Based Scripts

The script system must not assume every great video is fear-based or negative.

Supported emotional engines:

```text
fear
injustice
curiosity
identity
wonder
aspiration
relief
admiration
quiet recognition
```

Even positive scripts need tension.

Positive tension examples:

```text
the result seems impossible until the mechanism appears
the viewer underestimates the effort behind a beautiful outcome
the ordinary object reveals an elegant hidden system
the expected shortcut fails, but the slower path wins
the audience recognizes a private desire before it is named
```

Wonder-based scripts should still use:

```text
partial reveal
scale shift
specific physical details
delayed mechanism
earned reframe
```

### 7A.12 Mode-Specific Writing Differences

The same source narrative must adapt differently by production type.

This must be implemented as production-type-specific calls after the shared Script Strategy Planner. The shared strategy defines the narrative spine. The mode-specific writer defines how that spine becomes a timed audiovisual script.

### 7A.12.1 Shared Retention Rules

All modes follow high-retention short-form principles:

```text
no dead zones
no passive filler
no scene that merely illustrates the previous scene
every beat causes a perceptual change
every scene earns the next scene
every beat gets a visual, audio, motion, or information shift
every line either opens, deepens, reveals, reframes, or punches
```

The system may use [BEAT] markers, but a [BEAT] is not empty silence. It is a controlled retention device that must coincide with at least one of:

```text
visual cut
camera shift
caption emphasis
SFX hit
music dropout or swell
motion graphic
transition
facial reaction
object reveal
```

### 7A.12.2 Beat-To-Scene / Beat-To-Clip Rule

The default narrative mapping is:

```text
one narrative beat = one production scene
```

A production scene is a narrative unit, not necessarily one provider video call.

For Short/Reel:

```text
one beat may become one generated clip
one beat may become multiple generated clips if timing requires it
one generated clip may cover part of a beat, but should not cover unrelated beats by default
```

The clip plan must be solved after voiceover timing because the voiceover is the master clock.

Each production scene can contain multiple shots, angles, overlays, and motion events, but it remains one narrative scene. The system must not confuse multi-shot planning with expensive multi-scene model prompting.

Important distinction:

```text
Allowed: one beat/scene with 2-4 shot notes, such as wide → insert → reaction → detail.
Allowed: splitting one long beat into two short generated clips when the voiceover duration exceeds model limits.
Not allowed by default: expensive multi-scene video model prompts that ask one model call to create several unrelated narrative scenes.
```

Reason:

```text
multi-scene video generation is often expensive
multi-scene video generation is harder to repair
multi-scene video generation weakens continuity control
scene-level assets are easier to regenerate
scene-level continuity packets are easier to persist
```

Scene writers should therefore output:

```json
{
  "beat_key": "escalation_1",
  "scene_index": 3,
  "voiceover": "string",
  "scene_job": "string",
  "estimated_voiceover_seconds": 9,
  "clip_strategy": {
    "requires_split": true,
    "reason": "voiceover exceeds selected model max duration",
    "target_clip_count": 2,
    "max_clip_seconds": 8,
    "min_clip_seconds": 4
  },
  "shot_plan": [
    {
      "shot_index": 1,
      "shot_role": "establish | insert | reaction | proof | reveal | transition",
      "visual_change": "string",
      "camera_or_motion": "string",
      "duration_seconds": 2
    }
  ],
  "audio_stimulus": {
    "background_music_instruction": "string",
    "sfx_cue": "string",
    "sfx_library_query": "string",
    "music_event": "none | swell | dropout | riser | hit | texture_change"
  },
  "motion_graphics": [
    {
      "trigger": "beat_start | word | reveal | transition",
      "effect_type": "caption_pop | underline | impact_flash | zoom_burst | diagram_trace | evidence_stamp",
      "purpose": "string"
    }
  ],
  "transition_out": {
    "type": "hard_cut | match_cut | whip | flash | zoom | page_turn | panel_snap",
    "why": "string"
  },
  "why_next_scene_is_needed": "string"
}
```

### 7A.12.3 Short/Reel Writer

Short/Reel:

```text
fastest hook
voiceover carries the spine
one beat = one production scene
one production scene may become one or more generated clips
each scene may contain multi-shot instructions
visuals must directly tie to the voiceover
scene changes should happen before energy drops
SFX or motion graphic stimulus at each beat
background music carries momentum across scenes
targeted previous-clip window + last frame analysis informs the next scene
```

Short/Reel writing must anticipate video generation constraints:

```text
single dominant action per scene
simple camera motion
model-friendly clip durations
selected model minimum duration
selected model maximum duration, default 8 seconds
clear subject and environment
no overloaded prompt with multiple separate events
dialogue or character reaction only when it serves the beat
```

Short/Reel writer output must include:

```text
voiceover beat
scene visual intent
clip split recommendation
shot plan inside the scene
SFX cue
motion graphic/overlay cue
transition cue
continuity handoff intent
```

### 7A.12.4 Kinetic Writer

Kinetic:

```text
more rhythmic sentence structure
stronger image-by-image cadence
more caption-friendly phrasing
can sustain longer loops
can use denser sound design
one beat = one generated image or image sequence
motion is created through animation, camera moves, overlays, and transitions
each beat needs a strong freeze-frame visual
audio and motion graphics carry much of the stimulation
```

Kinetic writing must produce lines that can be rhythmically animated.

Each beat should specify:

```text
hero image concept
caption emphasis phrase
animation style
transition style
SFX hit or texture
music energy event
overlay/motion graphic event
```

Kinetic can use more frequent visual/text changes than Short/Reel because the cost is lower than I2V. It should still avoid empty filler frames.

### 7A.12.5 Comic Writer

Comic:

```text
panel-worthy lines
clear page turns
visual beats that freeze well
more declarative narration
stronger cliffhanger panels
one beat = one panel, panel group, or page moment
each beat must be drawable as a clear composition
page turns and panel reveals become retention devices
SFX can be visualized as graphic impact, not only audio
```

Comic writing must think in panels:

```text
what freezes well
what panel gets the reveal
what detail is hidden until the camera move
what line belongs over the panel
what page turn creates the next question
```

Comic output should include:

```text
panel/page role
panel composition
camera path through panel or page
caption/lettering emphasis
impact graphic
page/panel transition
audio cue
```

### 7A.12.6 Series Writer

Series:

```text
episode hook must serve the episode and the larger series promise
each episode closes one loop and leaves a series-level loop alive
recurring motifs should carry meaning, not decoration
episode recap must be avoided unless needed for tension
each episode has its own beat-to-scene plan
series memory informs every episode script
episode endings must make the next episode feel necessary
```

Series writing requires two layers:

```text
series arc writer
episode script writer
```

The Series Arc Writer defines:

```text
series promise
season-level open loop
episode map
recurring motifs
character/world continuity
what each episode resolves
what each episode leaves unresolved
```

The Episode Script Writer then follows the Short/Reel, Kinetic, or Comic writer depending on the episode production type.

### 7A.12.7 Audio, SFX, Motion, And Transition Responsibility

Each beat needs production stimulation. This does not mean noisy clutter. It means the viewer should never feel that nothing changed.

Every beat-level script output must include:

```text
background audio intention
specific SFX cue
SFX library search phrase
generate-if-missing flag
motion graphic or overlay cue
transition out
caption emphasis phrase
visual change reason
```

SFX policy:

```text
reuse from the SFX/audio library first
generate only when no suitable library match exists
save generated SFX with tags, beat type, emotional use, and source prompt
avoid generic whoosh spam
SFX must match the beat's action or reveal
```

Background audio policy:

```text
one overall background music plan per script
music energy curve mirrors the Fichtean arc
beat-level events can swell, duck, drop out, hit, or change texture
music must not fight voice intelligibility
lyrics are disabled unless explicitly required
```

Motion graphics policy:

```text
use at beat starts, reveals, proof moments, list shifts, mechanism diagrams, and transitions
do not add decoration without narrative purpose
motion graphics should clarify, punctuate, or stimulate
```

### 7A.12.8 Production Effects Responsibility

Transitions, lighting overlays, VFX, color treatment, motion graphics, and edit effects are first-class production decisions.

They must not be sprinkled in after assembly as generic decoration. They must be planned per beat and tied to retention purpose.

Allowed production-effect categories:

```text
scene transition
lighting overlay
color grade shift
VFX accent
motion graphic
caption animation
camera/crop movement
speed ramp
freeze frame
impact frame
film grain / texture
vignette / focus pull
evidence stamp
diagram trace
split-screen / comparison frame
screen flash / blackout / dropout
```

Each effect must declare:

```text
beat_key
timing trigger
effect type
duration
visual purpose
retention purpose
whether it is rendered during clip generation or post-production
whether it can be reused from a template library
```

Effects must serve one of these jobs:

```text
signal a beat change
punctuate a reveal
clarify a mechanism
make a detail readable
heighten contrast
hide a cut
bridge continuity
reset viewer attention
create a cliff-edge before the next beat
```

Effects must not:

```text
decorate without meaning
obscure the subject
fight captions
make the visual harder to understand
break brand style
overwhelm voice intelligibility
```

### 7A.13 Few-Shot Library Requirement

The prompt library should include compact few-shot examples. They should teach mechanics, not copy topics.

Required few-shot categories:

```text
good vs bad opening
backstory that increases tension
backstory that kills tension
micro-open-loop creation
micro-open-loop closure
inference gap
noun visual upgrade
climax hammer-blow pacing
kicker reframe
positive/wonder tension
fear/injustice tension
Short/Reel cadence
Kinetic cadence
Comic panel cadence
Series episode loop
```

Few-shots should be short and abstract enough to avoid contaminating topics, but concrete enough that the model understands the move.

### 7A.14 Deterministic Quality Gates

Before human approval, the generated script must pass deterministic gates.

Required gates:

```text
no new facts
sentence length
no semicolons
no "which" clauses
no banned openers
no generic transition phrases
no CTA unless required
dominant open loop present
all beats have open-loop state
every beat earns next line
backstory included and tension-relevant
noun visual density threshold
abstract noun warning
approved facts coverage
forbidden facts absence
runtime word count range
mode compatibility
```

The quality gate should return:

```json
{
  "passed": false,
  "violations": [
    {
      "code": "GENERIC_TRANSITION",
      "severity": "high",
      "location": "beat:escalation_1",
      "message": "string",
      "suggested_revision_instruction": "string"
    }
  ]
}
```

If gates fail, the Revision Writer receives the violations and rewrites only the failing beats. It must not rewrite strong beats.

### 7A.15 Human Approval Before Scenes

Scene planning cannot begin until the voiceover script is approved.

Human options:

```text
approve script
edit script
rerun opening
rerun one beat
rerun from beat forward
run critic again
duplicate as variant
```

The approved voiceover script becomes the narrative source for Scene Planner, Audio Director, Caption Director, and Thumbnail Director.

### 7A.16 Voiceover-First Timing Order

For Short/Reel, the voiceover is the master clock.

The correct order is:

```text
1. Approved voiceover script
2. Generate voiceover
3. Analyze voiceover timing / word timestamps
4. Build beat timing map
5. Solve production scenes and clip splits against model duration limits
6. Generate background music to match final runtime and energy curve
7. Generate or reuse beat-level SFX against the timing map
8. Generate captions/subtitles from timing map
9. Generate scene images/video clips
10. Analyze previous clip + last frame for continuity after each scene/clip
11. Assemble clips + voiceover + music + SFX + captions
12. Review, repair, reassemble
```

The Scene Planner can create a provisional scene plan before voiceover exists, but the final clip plan must wait for voiceover timing.

Why:

```text
voiceover length determines real runtime
model clip duration limits determine split points
music length must match final runtime
SFX timing depends on beat and word timing
captions depend on voiceover timestamps
assembly depends on all of the above
```

### 7A.17 Timing Map

After voiceover generation, the system must create a persisted timing map.

Timing map output:

```json
{
  "voiceover_url": "string",
  "total_duration_seconds": 68.4,
  "word_timestamps": [],
  "beat_timings": [
    {
      "beat_key": "hook",
      "start_seconds": 0.0,
      "end_seconds": 7.2,
      "duration_seconds": 7.2,
      "voiceover_text": "string",
      "retention_event": "opening contradiction"
    }
  ],
  "clip_plan": [
    {
      "clip_index": 1,
      "beat_key": "hook",
      "start_seconds": 0.0,
      "end_seconds": 7.2,
      "duration_seconds": 7.2,
      "clip_role": "full_beat | beat_part_1 | beat_part_2 | bridge",
      "reason_for_split": "none | model_max_duration | retention_cut | visual_shift",
      "model_duration_request": "8s"
    }
  ],
  "music_duration_seconds": 68.4,
  "caption_sync_source": "word_timestamps"
}
```

Clip split rules:

```text
do not create clips longer than the selected model supports
do not create clips shorter than the selected model minimum unless the model supports it
prefer natural beat/phrase boundaries
use retention cuts before energy drops
avoid splitting a reveal across clips unless the split creates tension
preserve continuity packet handoff at each generated clip boundary
```

### 7.1 Video Arc + Runtime Planner

Input:

```text
Brand Kit production config
normalized source input
production type
platform/dimension defaults
target runtime
audience pack
```

Output:

```json
{
  "production_type": "short",
  "runtime_target_seconds": 60,
  "arc_strategy": "string",
  "open_loops": [],
  "beat_map": [
    {
      "beat_key": "hook",
      "source_text": "string",
      "purpose": "open contradiction",
      "runtime_seconds": 6,
      "viewer_question": "string",
      "closure_strategy": "string"
    }
  ],
  "risk_notes": [],
  "human_review_notes": []
}
```

### 7.2 Voiceover Script Adapter

This step converts the approved source narrative into spoken voiceover.

Rules:

1. Write for the ear, not the page.
2. Preserve the approved facts.
3. Preserve open loops and tension.
4. Use [BEAT] markers where silence matters.
5. Do not add new facts.
6. Keep sentence discipline.
7. Keep noun visuals and inference gaps.
8. Use the Brand Kit voiceover style.

Output:

```json
{
  "voiceover_text": "string",
  "word_count": 145,
  "beat_voiceover": [
    {
      "beat_key": "hook",
      "text": "string",
      "open_loop_state": "opened"
    }
  ],
  "pause_markers": [],
  "quality_notes": {
    "what_changed_from_source": "string",
    "facts_preserved": [],
    "facts_removed": [],
    "risk_flags": []
  }
}
```

### 7.3 Scene Planner

The Scene Planner turns voiceover beats into renderable scenes.

It must not merely split text by sentence. It must create scenes based on:

```text
visual action
beat purpose
runtime
model duration constraints
continuity needs
scene variety
production type
Brand Kit visual defaults
```

Output:

```json
{
  "scenes": [
    {
      "scene_index": 1,
      "beat_key": "hook",
      "narration_span": "string",
      "duration_seconds": 6,
      "visual_intent": "string",
      "primary_subject": "string",
      "setting": "string",
      "action": "string",
      "camera_plan": "string",
      "image_prompt_brief": "string",
      "video_motion_brief": "string",
      "continuity_requirements": [],
      "must_not_show": [],
      "audio_cues": [],
      "caption_emphasis": []
    }
  ],
  "scene_count": 10,
  "total_duration_seconds": 60
}
```

### 7.4 Visual Continuity Planner

This step defines what must remain consistent.

Output:

```json
{
  "visual_bible": {
    "characters": [],
    "locations": [],
    "objects": [],
    "color_world": "string",
    "lighting_rules": "string",
    "camera_language": "string",
    "negative_rules": []
  },
  "continuity_mode": "continuous",
  "scene_to_scene_policy": {
    "use_last_frame_as_next_start": true,
    "use_previous_video_analysis": true,
    "use_last_frame_analysis": true
  }
}
```

### 7.5 Audio Director

Audio Director creates music and SFX plans.

Output:

```json
{
  "voiceover": {
    "provider": "minimax",
    "voice_id": "string",
    "style_instructions": "string",
    "pause_marker_policy": "string"
  },
  "music": {
    "enabled": true,
    "prompt": "string",
    "instrumental_only": true,
    "energy_curve": [],
    "volume": 0.15
  },
  "sfx": [
    {
      "scene_index": 1,
      "trigger": "beat_start | word | transition | reveal",
      "timing_seconds": 0.0,
      "description": "string",
      "library_query": "string",
      "generate_if_missing": true
    }
  ]
}
```

### 7.6 Caption Director

Caption Director must use Brand Kit caption defaults.

Output:

```json
{
  "caption_style": "word_pop",
  "position": "bottom",
  "font": "string",
  "highlight_color": "string",
  "word_grouping": "string",
  "emphasis_words": [],
  "safe_area_notes": "string"
}
```

### 7.7 Thumbnail / First-Frame Director

Shorts/Reels needs a first-frame/thumbnail concept.

Output:

```json
{
  "thumbnail_concept": "string",
  "primary_subject": "string",
  "emotional_signal": "string",
  "text_overlay": "0-5 words or empty",
  "source_beat": "hook | climax",
  "first_three_seconds_alignment": "string",
  "image_prompt": "string"
}
```

### 7.8 Post-Production Director

The Post-Production Director owns edit-layer orchestration after the script, timing map, scene plan, and audio plan exist.

It does not write new narrative content. It translates beat timing into production stimulation.

Input:

```text
approved voiceover script
beat timing map
scene/clip plan
Brand Kit visual defaults
caption plan
audio plan
production type
platform/dimension
continuity packets, if available
```

Output:

```json
{
  "edit_rhythm": {
    "overall_pace": "fast | very_fast | controlled_fast",
    "max_seconds_without_visual_change": 2,
    "retention_strategy": "string"
  },
  "beat_effects": [
    {
      "beat_key": "hook",
      "clip_index": 1,
      "start_seconds": 0.0,
      "effects": [
        {
          "effect_id": "impact_flash_01",
          "effect_type": "lighting_overlay | vfx | motion_graphic | transition | color_shift | camera_crop | caption_animation",
          "trigger": "beat_start | word | reveal | transition | silence_marker",
          "duration_seconds": 0.3,
          "render_layer": "pre_clip | post_clip | assembly | caption",
          "purpose": "string",
          "template_key": "string | null",
          "brand_safety_notes": "string"
        }
      ],
      "transition_out": {
        "type": "hard_cut | match_cut | whip | flash | zoom | glitch | blackout | page_turn | panel_snap",
        "duration_seconds": 0.2,
        "purpose": "string"
      }
    }
  ],
  "global_treatment": {
    "color_grade": "string",
    "lighting_overlay_policy": "string",
    "texture_policy": "string",
    "vfx_density": "low | medium | high",
    "motion_graphics_density": "low | medium | high"
  },
  "quality_risks": []
}
```

The Post-Production Director must coordinate with the render engine. If an effect cannot be rendered with the available compositor, it must be flagged before generation or assembly. The system must not pretend an unsupported effect exists.

### 7.9 Render Graph Planner

The Render Graph Planner converts all approved media and effect plans into a deterministic render order.

It prevents the system from mixing concerns or applying effects in the wrong order.

Render graph output:

```json
{
  "nodes": [
    {
      "node_id": "clip_001",
      "node_type": "generated_clip | kinetic_clip | comic_page_clip | voiceover | music | sfx | caption_layer | overlay_layer | transition | final_assembly",
      "inputs": [],
      "outputs": ["public_url_or_buffer_ref"],
      "depends_on": [],
      "status": "queued"
    }
  ],
  "edges": [
    {
      "from": "clip_001",
      "to": "transition_001",
      "reason": "clip must exist before transition render"
    }
  ],
  "assembly_order": [
    "normalize_clip_durations",
    "apply_clip_level_effects",
    "join_clips_with_transitions",
    "mix_voiceover_music_sfx",
    "burn_or_overlay_captions",
    "apply_final_safe_area_checks",
    "export_final_video"
  ]
}
```

Assembly order must be explicit because captions, overlays, transitions, and audio can interfere with one another.

---

## 8. Continuity Analysis

Continuity is a first-class system requirement.

After each generated scene, the app must analyze:

```text
the last frame/image
the previous generated video clip
```

The previous video clip must be analyzed with Google's video understanding capability, not only manual static frame extraction.

The analysis becomes a persisted continuity packet used by the next scene.

Google/Gemini video analysis decision:

```text
provider = google_gemini_video
api = Gemini API generateContent with video input
model = gemini-3-flash-preview for first implementation, configurable later
input method = Files API for generated clips, inline data only for tiny local fixtures under 20MB
clip selection = videoMetadata.startOffset + videoMetadata.endOffset
default analysis window = final 5 seconds of the previous generated clip
frame sampling = default 1 FPS unless Brand Kit continuity config overrides it
media resolution = low for routine continuity checks unless fine text/detail is required
```

The continuity analyzer must not ask Gemini to describe the entire assembled video during per-scene generation. It should ask for a targeted continuity packet from a short window at the end of the previous generated clip.

For a generated clip shorter than 5 seconds, analyze the full clip. For a longer clip, analyze only the final 5 seconds by default:

```json
{
  "fileData": {
    "fileUri": "uploaded_file_uri",
    "mimeType": "video/mp4"
  },
  "videoMetadata": {
    "startOffset": "3s",
    "endOffset": "8s"
  }
}
```

The prompt must ask for continuity facts only:

```text
Describe the final continuity state needed for the next scene.
Return characters, subject position, visible objects, environment, lighting, color palette, camera angle, motion, action end-state, and continuity risks.
Do not summarize the story.
Do not invent what happened before this clip.
Return structured JSON only.
```

Continuity packet shape:

```json
{
  "scene_index": 1,
  "clip_url": "string",
  "last_frame_url": "string",
  "video_analysis_provider": "google_gemini_video",
  "frame_analysis_provider": "google_gemini_image",
  "characters": [],
  "subject_state": "string",
  "environment": "string",
  "lighting": "string",
  "color_palette": "string",
  "camera_position": "string",
  "camera_motion": "string",
  "action_end_state": "string",
  "objects_visible": [],
  "continuity_warnings": [],
  "next_scene_instructions": []
}
```

Next scene prompt generation must receive:

```text
scene plan
visual bible
last frame URL, when useful
previous video continuity packet
last frame continuity packet
Brand Kit visual rules
model-specific prompt rules
```

For Continuous mode:

```text
Scene 1 generates a fresh starting image.
Scene 2+ uses the previous scene last frame as the starting reference where the selected model supports it.
```

For Fresh Consistent mode:

```text
Each scene gets a fresh image, but the visual bible and continuity packet maintain character/world consistency.
```

If continuity analysis fails, the run must pause or flag the scene as needing review. It must not silently proceed as though continuity was analyzed.

---

## 9. Asset Generation Runner

The Asset Generation Runner executes the persisted plan.

It must be durable and resumable.

Per scene:

```text
1. Build model-specific image prompt from scene plan + visual bible + continuity packet.
2. Generate or reuse starting image.
3. Upload image to durable storage.
4. Generate video clip, if production type requires video.
5. Upload video clip to durable storage.
6. Extract/derive last frame, if not returned by provider.
7. Upload last frame to durable storage.
8. Analyze last frame.
9. Analyze targeted previous-clip window, defaulting to the final 5 seconds.
10. Save continuity packet.
11. Advance next scene only after required artifacts exist.
```

Parallelism rules:

```text
Continuous video scenes are mostly sequential because each scene depends on the previous scene's output.
Fresh Consistent scenes may run in controlled parallel batches.
Kinetic image generation can batch where continuity does not require strict sequencing.
Comic panel images can batch by page once visual bible is locked.
Audio generation can run in parallel with image/video generation after voiceover script is locked.
Assembly runs only after required media assets are succeeded.
```

No step should depend on transient in-memory state only.

---

## 10. Mode-Specific Execution

### 10.1 Short/Reel Execution

```text
Voiceover script locked
→ Voiceover generated
→ Timing/word timestamps generated
→ Scene durations reconciled
→ Clip plan solved against selected model min/max durations
→ Scene images/clips generated with continuity
→ Music/SFX generated or reused
→ Clips assembled
→ Captions burned
→ Optional overlays
→ Thumbnail/first-frame generated
→ Review
```

### 10.2 Kinetic Execution

```text
Voiceover script locked
→ Timing/word timestamps generated
→ Kinetic beat/image timing plan
→ Image generation
→ FFmpeg still animation
→ Transitions
→ Music/SFX/captions
→ Assembly
→ Review
```

### 10.3 Comic Execution

```text
Voiceover script locked
→ Timing/word timestamps generated
→ Comic page/panel plan
→ Panel images generated
→ Page composites rendered
→ Camera path animation
→ Music/SFX/captions
→ Assembly
→ Review
```

### 10.4 Series Execution

```text
Series premise/source selected
→ Series arc plan
→ Episode map
→ Episode 1 production plan
→ Human approves or edits episode plan
→ Episode generation
→ Episode continuity memory saved
→ Next episode inherits series memory
```

Series memory must include:

```text
character bible
visual world
running motifs
episode summaries
unresolved loops
resolved loops
asset references
viewer promise
```

### 10.5 Required Production Readiness Checklist

Before final assembly, the run must have:

```text
approved voiceover script
voiceover audio URL
voiceover timing/word timestamps
beat timing map
scene/clip plan
background music asset matching final runtime
music energy events mapped to beat timings
SFX library matches or generated SFX per required beat
caption/subtitle timing plan
scene media assets
continuity packets, when continuity mode requires them
transition/effect plan
motion graphics/overlay plan
post-production plan
render graph
final assembly payload
QA report
```

For Short/Reel, scene media assets means:

```text
starting image or reference image for each generated clip
generated video clip for each clip plan item
last frame for each generated clip
targeted previous-clip analysis for continuity handoff
last-frame analysis for continuity handoff
```

For Kinetic, scene media assets means:

```text
beat image or image sequence
animation parameters
transition parameters
overlay/effect parameters
rendered kinetic clip
```

For Comic, scene media assets means:

```text
panel images
page composites
camera path timing
rendered page clips
panel/page transitions
```

---

## 11. Human-In-The-Loop Gates

Required human review gates:

```text
1. Source selection
2. Production type selection
3. Production plan approval
4. Voiceover script approval
5. Scene plan approval
6. Final render approval
```

Optional review gates:

```text
per-scene image approval
per-scene clip approval
scene repair approval
thumbnail approval
series episode approval
```

The UI should allow:

```text
approve
edit
rerun
repair scene
rerun from this scene forward
reassemble only
duplicate as new variant
```

Repair must be scoped. If a single scene fails, the user should not be forced to rerun the entire production unless continuity requires it.

---

## 12. Database Objects

V1 creates fresh `narrative_shorts_*` tables.

No legacy Shorts or generated media tables are reused.

Created tables:

```text
narrative_shorts_production_runs
narrative_shorts_script_plans
narrative_shorts_scene_plans
narrative_shorts_media_assets
narrative_shorts_continuity_packets
narrative_shorts_render_graphs
narrative_shorts_assembly_runs
narrative_shorts_qa_reports
narrative_shorts_generation_jobs
narrative_shorts_generation_steps
```

V2 may add dedicated Series tables after Short/Reel execution is working.

First backend endpoint:

```text
POST /api/narrative/shorts-runs
```

Required body:

```json
{
  "master_narrative_id": "uuid",
  "target_platform": "youtube_shorts",
  "production_type": "short"
}
```

The endpoint:

```text
requires the Master Narrative to be approved
loads brand_kit.production_defaults.shorts_reels
fails if Shorts/Reels is not enabled in the Brand Kit
fails if production_type is not enabled in the Brand Kit
fails if target_platform is not enabled in the Brand Kit
fails if the configured short dimension is missing
creates narrative_shorts_production_runs
persists source_snapshot from the approved Master Narrative
persists brand_config_snapshot from the Brand Kit/profile
sets current_step = source_locked
```

List endpoint:

```text
GET /api/narrative/shorts-runs
```

Minimum run record:

```json
{
  "id": "uuid",
  "user_id": "uuid",
  "brand_kit_id": "uuid",
  "source_type": "master_narrative",
  "source_id": "uuid",
  "production_type": "short",
  "status": "queued | running | waiting_for_review | succeeded | failed | cancelled",
  "current_step": "string",
  "model_config_snapshot": {},
  "brand_config_snapshot": {},
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "error": "string | null"
}
```

Scene asset record:

```json
{
  "id": "uuid",
  "run_id": "uuid",
  "scene_plan_id": "uuid",
  "scene_index": 1,
  "asset_type": "image | video | last_frame | comic_page | kinetic_clip",
  "provider": "fal",
  "model": "string",
  "prompt": "string",
  "public_url": "string",
  "storage_path": "string",
  "status": "queued | running | succeeded | failed",
  "request_payload": {},
  "response_payload": {},
  "error": "string | null"
}
```

---

## 13. Prompt Caching And Batching

Caching and batching should be used where they do not compromise correctness.

Cache-stable prefix:

```text
system prompt
Brand Kit production config
Brand Kit audience intelligence
Brand Kit visual rules
allowed model contracts
mode-specific rules
schema instructions
```

Variable suffix:

```text
source narrative snapshot
selected production type
current step instructions
previous generated section
current continuity packet
scene-specific data
```

Important:

1. Do not mutate the cache-stable prefix during a cache window.
2. Scene continuity data must be variable suffix content because it changes every scene.
3. Batch only independent units.
4. Continuous scene generation cannot be blindly batched because scene N+1 needs scene N analysis.
5. Fresh Consistent image scenes, Kinetic stills, and Comic panel images can be batched after their shared visual bible is locked.
6. If human review takes longer than the cache window, start a fresh cache window. Do not assume old cache is alive.

---

## 14. Provider And Model Contracts

Every model integration must have a contract file or equivalent metadata:

```text
provider
model_id
input fields
duration format
aspect ratio support
reference image support
end-frame support
audio generation default
how to disable model audio
queue response shape
polling method
result parser
known failure modes
retry rules
cost logging category
```

Critical video rule:

```text
All generated video clips must set provider audio generation to false where the model supports generated audio.
```

The system owns voiceover/music/SFX separately. Provider-generated video audio would corrupt assembly.

---

## 15. Production QA And Repair

The system needs a production QA layer before human final review.

QA must check:

```text
all required media assets exist in durable storage
all clips match expected duration within tolerance
voiceover length matches timing map
music bed matches final runtime
SFX are present at required beat triggers
captions are readable inside safe areas
captions do not cover important subjects
motion graphics do not obscure captions or faces
transitions render in the correct order
lighting overlays and VFX do not make the image unreadable
final aspect ratio and resolution match platform target
no provider-generated clip audio leaked into the final mix
continuity packets exist where required
Google video analysis did not flag major continuity breaks
```

QA output:

```json
{
  "passed": false,
  "issues": [
    {
      "code": "CAPTION_OCCLUSION",
      "severity": "high",
      "target": "clip_004",
      "message": "Caption overlaps the subject's face during the reveal.",
      "repair_options": ["move_caption", "reduce_caption_size", "rerender_overlay"]
    }
  ],
  "repair_recommendations": []
}
```

Repair options:

```text
rerun script beat
rerun voiceover
rebuild timing map
rerun one image
rerun one clip
rerun from this clip forward
replace SFX
regenerate music bed
move/resize captions
rerender overlay layer
rerender transitions
reassemble only
duplicate as new variant
```

Repair must be scoped. The app should not rerun the whole video unless the broken element invalidates downstream continuity or timing.

---

## 16. UI Requirements

The new UI should not expose a confusing pile of old options.

Primary structure:

```text
1. Source
2. Production Type
3. Plan
4. Voice + Audio
5. Visuals
6. Generate
7. Review
8. Publish / Calendar
```

The UI must show:

```text
selected Brand Kit
enabled production types
source narrative
model defaults from Brand Kit
missing configuration warnings
run status
per-step readiness
per-scene assets
continuity packets
failed step errors
repair options
final outputs
```

The UI should not allow assembly until required scene assets, voiceover/audio, captions, transitions, overlays, render graph, and continuity checks are ready or explicitly disabled.

---

## 17. Salvage Policy

Existing code is not trusted by default.

Potentially salvageable areas:

```text
FAL queue polling helpers
media upload helpers
model registry metadata
voiceover generator integrations
caption burner
FFmpeg kinetic/comic helpers
comic page compositor
Google/Gemini video analyzer
audio library
SFX/music generation helpers
thumbnail builder ideas
scene repair/reassemble ideas
motion graphics overlay compositor ideas
transition/FFmpeg helpers
render graph ideas, if any exist
```

Not automatically salvageable:

```text
old page flow
old state model
old route naming
old docs
old one-call production package assumptions
old fallback behavior
old batch pipeline as primary architecture
unsupported effects pretending to render
```

Before reuse, each candidate module must be reviewed for:

```text
real provider behavior
response parsing
durable storage
error handling
silent fallbacks
Brand Kit input mapping
schema validation
cost logging
testability
effect support
render order correctness
```

---

## 18. Implementation Order

Recommended build order:

```text
1. Brand Kit shorts/reels production config schema
2. New database tables
3. Source Adapter from Master Narrative
4. Production run repository
5. Production Plan writer
6. Voiceover Script Adapter
7. Scene Planner
8. Post-Production Director
9. Render Graph Planner
10. UI shell for Source → Plan → Review
11. Asset Generation Runner in fixture mode
12. Real voiceover generation
13. Real image generation
14. Google video + last-frame continuity analysis
15. Real video generation
16. Kinetic execution
17. Comic execution
18. Assembly
19. QA/review/repair/reassemble
20. Series
21. Publishing/calendar handoff
```

Fixture mode may only use explicitly marked fixture data to test orchestration. Fixture mode must never be mixed into production mode.

---

## 19. Resolved First-Build Decisions

Resolved as of 2026-04-29:

```text
first build scope = Short/Reel execution first
Kinetic, Comic, and Series = schema-ready, not first execution target
captions/subtitles = final render step
caption provider = FAL auto-subtitle/burn-in tool
render strategy = hybrid compositor
Brand Kit production config path = brand_kit.production_defaults.shorts_reels
Google video analysis = Gemini API video understanding via generateContent
default continuity analysis window = final 5 seconds of previous generated clip
first overlay implementation = real Playwright→FFmpeg compositing, verified first with fixtures
human review = full scene plan only, not every scene
generated media storage = new Shorts/Reels media tables, no legacy table reuse for first build
```

### 19.1 Hybrid Compositor Decision

Use a hybrid compositor for the first build.

FFmpeg owns:

```text
clip concatenation
clip trimming/normalization
xfade-style transitions
filter-based lighting overlays
filter-based color treatment
filter-based texture/VFX
audio mixing
music/SFX/voiceover alignment
final video muxing
```

Playwright owns:

```text
HTML/CSS motion graphic templates
animated text/number overlays
annotation overlays
notification/card overlays
diagram/progress/checklist overlays
brand-styled overlay rendering
transparent or keyed overlay asset generation
```

FFmpeg then composites Playwright-rendered overlay assets onto the video according to the render graph.

Reasoning:

```text
FFmpeg is best for deterministic media operations, transitions, filters, and audio/video muxing.
Playwright is best for rendering brandable HTML/CSS graphics using the existing template system.
Hybrid lets the app reuse existing local code without introducing a full new video framework on day one.
```

Remotion is a possible future option, but not first build. It has strong official support for overlays and transitions, but adopting it would add a new rendering stack while this repo already has Playwright motion-graphics templates and FFmpeg processors.

Research references:

```text
FFmpeg filters: https://ffmpeg.org/ffmpeg-filters.html
FFmpeg xfade: https://trac.ffmpeg.org/wiki/Xfade
Playwright screenshots/video docs: https://playwright.dev/docs/screenshots and https://playwright.dev/docs/videos
Remotion overlays/transitions: https://www.remotion.dev/docs/overlay and https://www.remotion.dev/docs/transitions/
FAL auto-subtitle: https://fal.ai/models/fal-ai/workflow-utilities/auto-subtitle/api
Gemini video understanding: https://ai.google.dev/gemini-api/docs/video-understanding
Gemini clipping intervals: https://ai.google.dev/gemini-api/docs/video-understanding#clipping-intervals
```

### 19.2 First Supported Transition Templates

The first Short/Reel build should support a small, reliable transition set.

Supported first:

```text
hard_cut
cross_dissolve
fade_through_black
match_dissolve
whip_blur
zoom_burst
flash_cut
slide_push
glitch_heavy, sparingly
```

Rules:

```text
hard_cut is the default for fast pacing
cross_dissolve is used for emotional handoff, not generic softness
fade_through_black is used for danger, loss, or a hard chapter break
whip_blur pairs with motion and transition SFX
zoom_burst pairs with reveal, scale shift, or shock
flash_cut pairs with impact/reveal but must be rationed
glitch_heavy is rare and only for tech, corruption, system failure, mystery, or instability
```

Do not expose every possible FFmpeg transition in the first UI. The writer/director should choose from the curated set above.

### 19.3 First Supported Lighting / VFX / Texture Effects

Supported first:

```text
vignette_static
vignette_tighten
vignette_pulse
film_grain_light
film_grain_heavy
scanlines
desaturation_pulse
warm_to_cold
cold_to_warm
flash_white
flash_red
```

Rules:

```text
lighting/color effects must be beat-motivated
effects must not reduce subject readability
effects must not fight captions
effects must respect Brand Kit style
filter-based effects ship first
asset-based overlays such as rain, fog, dust, smoke, and light leaks come later unless assets already exist and are verified
```

### 19.4 First Supported Motion Graphic Templates

Use the existing motion graphics template library, but start with a curated subset.

Supported first:

```text
big_number_reveal
stat_big_number
counter_animated
progress_bar
timer_countdown
scribble_underline
arrow_annotation
checklist_reveal
comparison_bars
lower_third
headline_bold
headline_chromatic
terminal_typewriter
browser_chrome
notification_ios
notification_macos
notification_slack
toast_notification
live_badge
logo_stamp
sticker_pop
quote_block
speech_bubble
card_tweet
card_reddit
card_youtube_comment
```

Rules:

```text
templates must declare safe-area behavior
templates must not overlap final captions
templates must validate props before render
templates must be selected for a beat purpose, not decoration
templates should be disabled if they cannot render at the selected platform dimensions
```

### 19.5 Caption Order Decision

Captions are final.

Render order:

```text
1. Generate/assemble base clips
2. Apply clip-level effects and transitions
3. Composite motion graphics and overlays
4. Mix voiceover, music, and SFX
5. Run final caption/subtitle burn-in through FAL
6. Run QA
```

Reason:

```text
captions must remain readable over the final image
captions must not be covered by overlays
FAL auto-subtitle operates on the finished video/audio
caption QA can inspect the true final output
```

### 19.6 Google/Gemini Continuity Analysis Decision

Use Gemini API video understanding for previous-clip analysis.

First implementation:

```text
model = gemini-3-flash-preview
endpoint = models.generateContent
SDK = @google/genai on Node.js
file input = Files API for generated clips
fixture input = inline video only when under 20MB
metadata = videoMetadata.startOffset / videoMetadata.endOffset
default window = final 5 seconds of previous clip
default FPS = 1 FPS
```

The analyzer should compute the clipping window from known clip duration:

```text
startOffset = max(0, durationSeconds - 5)
endOffset = durationSeconds
```

If the video is shorter than 5 seconds, analyze the full clip.

Reasoning:

```text
The next scene does not need a full story recap.
It needs the final visual/audio state that must be preserved or intentionally changed.
Five seconds is enough to capture the final pose, action, camera state, lighting, and objects for most generated clips.
Keeping the window short reduces tokens, cost, latency, and irrelevant description.
```

The prompt must return structured continuity JSON and must not produce a broad video summary.

### 19.7 Overlay Implementation Decision

The first implementation should include real Playwright→FFmpeg compositing.

Fixture overlays are allowed only as test inputs.

Implementation rule:

```text
Build the real overlay render path now.
Verify it first using fixture clips and fixture overlay plans.
Do not ship a fixture-only compositor.
```

Reasoning:

```text
Fixture-only overlay rendering would validate the wrong thing.
The hard part is timing, alpha/keying, safe areas, dimensions, FFmpeg composition, and caption clearance.
Those are exactly the parts we need to prove before the production engine can be trusted.
```

The first UI may hide complex overlay controls, but the backend should already persist and execute a real render graph.

### 19.8 Human Review Decision

Human review is required before the full scene plan is executed.

Human review is not required before every scene generation.

The full scene plan review should show:

```text
selected source narrative or source topic
production type
target platform and aspect ratio
final voiceover script
estimated runtime
voiceover pacing notes
music direction
scene list
beat-to-scene mapping
per-scene purpose
per-scene voiceover text
per-scene visual prompt
per-scene shot plan
per-scene motion/camera direction
per-scene transition intent
per-scene overlay/motion graphic intent
per-scene SFX cues
continuity mode
model choices from Brand Kit
cost/runtime estimate
known risks
```

The user can edit or rerun:

```text
the whole scene plan
a single scene plan
the voiceover script
the visual prompt for one scene
the shot plan for one scene
the transition/effect plan
the overlay/motion graphic plan
the SFX/music direction
the model choice, only within Brand Kit allowed models
the target runtime, only within Brand Kit production limits
```

After the full scene plan is approved, the system should generate the first starting/reference image and show it before expensive video generation begins.

Starting image review is a visual-anchor checkpoint, not scene-by-scene review.

The user can:

```text
approve the starting image
rerun the starting image from the same approved prompt
edit the starting image prompt
switch to a different allowed image model
```

Once the starting image is approved, the runner proceeds through the scene queue without asking for approval before every scene. Failed scenes still pause or enter repair mode.

### 19.9 Generated Media Storage Decision

Do not reuse existing generated media tables for the first Shorts/Reels build.

Create new Shorts/Reels-specific media tables.

Reason:

```text
Existing media paths have too much historical risk.
The new production engine needs clear ownership, durable run state, clip-level status, continuity packets, render graph references, and repair provenance.
Legacy table coupling could hide hardcoded assumptions and make failures hard to trace.
```

Existing media tables and helper code may be read as reference material only.

---

## 20. Open Decisions

All first-build decisions are resolved.

Implementation may begin.
