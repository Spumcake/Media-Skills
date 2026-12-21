---
name: scene-generation
description: Prepare video generation prompts and specs for a scene (or opt-in single shot) from locked identity references, approved scene-frames, or a previous clip. Default route uses beat-anchored outcome-led direction (identity sheets + scene-frames as loose beat context + story beats and directorial feel). Not for creating still scene-frames, storyboards, character performance tests, or location flythroughs.
---

# Scene generation

This skill prepares video generation prompts and specs for a scene (request-runner sends them after approval). Its prompt describes target outcome, story beats, directorial feel, motion, performance, soundscape, and continuity bounds; it does not create or revise still `scene-frames`.

Every prompt follows [the shared rules](../../docs/rules.md), including its motion rules.

## Input

Do not rely on a summarized task request alone when source briefs exist—read them directly so direction, continuity, and intent are never lost at handoff:

- **The task request:** what *this* generation covers (a scene in `scenes/<scene_id>.md`, or an opt-in single shot), its target length, and attached reference files.
- **Source briefs, when linked or beside the premise:**
  - `brief_direction.md`: its `**Mode:**` (`outcome-led` default, or opt-in `shot-by-shot`), look, directorial feel, continuity/story bounds, authored key moments, and music policy.
  - `brief_narrative.md`: what each beat must make the viewer feel, exact dialogue if any, and what is true afterwards.
  - `brief_editor.md`: scene boundaries, target scene duration, scene-to-scene transitions, sound/music bridges, and audio-stem separation.
  - `scenes/<scene_id>.md`: the active scene plan, its identity references, its `scene-frames`, and any task grouping notes.
  - `brief_style.md` (or the named style guide): the series design, word for word.
- **The directorial style guide**, if `brief_direction.md` or the user names one (in spumcake-originals, `docs/director/<style>.md`): apply its transferable craft and `## 11. Words that carry it` (`Use` / `Avoid`)—never copy analogue film, director, studio, or IP names from its Section 3 into a prompt.
- **Approved media:** locked identity/world sheets (characters, location, props) and approved **`scene-frames`** from [scene-reference](../scene-reference/SKILL.md). For opt-in frame-locked continuations, the previous clip's actual last frame; for timed motion, any motion reference and cue track.

If a named file is missing, say which and stop.

## Method

Match `brief_direction.md`'s `**Mode:**` (and the scene plan's explicit ask), then choose the route that holds it:

- **Beat-anchored outcome-led scene (default for multi-shot models):** use [the scene outcome template](templates/scene-outcome-template.md). Separate references cleanly into two tiers:
  1. **Locked identity & world references** (characters, location, props—keep silhouettes, proportions, coloration, and materials consistent).
  2. **Approved `scene-frames` as loose story-beat visual context**—label each strictly by the beat it illustrates for lighting, mood, environment, and staging feel, and explicitly tell the model **not** to freeze on them as rigid start frames or fixed cut timings.
  Push the model in the right direction using story beats, `scene-frames`, and directorial feel rather than dictating exact per-shot runtimes or rigid choreography.
- **From frames (opt-in `shot-by-shot` / single-shot I2V only):** use [the footage-from-frames template](templates/footage-from-frames-template.md) with an approved opening `scene-frame` and, when needed, exact end frame. Describe only what changes from the opening frame; fix and reuse the seed when the endpoint supports it.
- **From references (opt-in `shot-by-shot` timed ranges only):** use [the reference-footage template](templates/footage-from-references-template.md) only when the user explicitly wants exact per-shot timestamps and rigid choreography, or when a motion reference / cue track must drive timing.

If a needed `scene-frame` does not exist, hand off to [scene-reference](../scene-reference/SKILL.md) to create it; do not make or revise stills here.

For a frame-locked continuation, extract the actual final frame of the previous clip rather than substituting a planned end frame:

```sh
ffmpeg -sseof -0.5 -i <previous footage> -update 1 -y <frames folder>/last-frame.png
```

## Styles and references

- **Design:** Keep the stylized or photographic design carried by the approved identity references and `brief_style.md`. Do not restate what an attached reference already shows.
- **Look:** Preserve the approved references' design and medium throughout the scene. If any historical `scene-frame` carries a small lighting or continuity contradiction (e.g., residual interior glow when the story calls for darkness), state the explicit override cleanly in the prompt's continuity bounds.
- Attach every approved reference by exact descriptive role (plus any required endpoint counting syntax such as `Image 1`, `Image 2`, ...).

## Endpoints

Read endpoint facts from their named sources.

### Happy Wan reference-to-video

Source: [the saved endpoint schema](../../docs/endpoints/happy-wan-reference-to-video.openapi.json) (and [Prime schema](../../docs/endpoints/happy-wan-prime-reference-to-video.openapi.json)).

- `model`: `alibaba/happy-wan/reference-to-video` (standard) or `alibaba/happy-wan/prime/reference-to-video` (Prime, adds `4k` and `hdr`). `prompt` required (1–25,000 characters); no negative field, no `seed` field, and no `prompt_expansion_mode` field.
- **Inputs:** up to 50 `reference_image_urls` (`Image 1` is the first URL; introduce each reference in list order with `Image <n>` and its role, separating locked identity/world refs from loose beat-context `scene-frames`); up to 10 `reference_video_urls` (2–45 s each, max 45 s total, billed in addition to output); up to 10 `reference_audio_urls` (wav/mp3, 2–45 s each, max 15 MB, max 45 s total).
- **Settings:** `duration` integer `2`–`45` seconds (or `null` to let the model choose; default `5`); `resolution` `"480p"`, `"720p"`, or `"1080p"` (default `"1080p"`; Prime adds `"4k"` and `hdr` boolean requiring `"4k"`); `aspect_ratio` `"adaptive"`, `"21:9"`, `"16:9"`, `"4:3"`, `"1:1"`, `"3:4"`, or `"9:16"` (set explicitly, such as `"16:9"`, when sending mixed-aspect reference sheets); `audio` boolean (default `true`; generates native synchronized audio—state `no non-diegetic music` in the prompt when keeping diegetic foley/ambience clean); `enable_safety_checker` `true`.
- **Price (fal.ai, read 2026-12-20; reference images and audio are free):**
  - Standard: `price_per_second` `0.05` (`480p`), `0.10` (`720p`), `0.20` (`1080p`).
  - Prime: `price_per_second` `0.14` (`720p`), `0.28` (`1080p`).
  - Put the resolution-matched `price_per_second` on the spec's `endpoint` so `request.py plan` estimates accurately.
- `returns`: `video`.

### MiniMax H3 image-to-video

Source: `minimax-h3-workflows/endpoints/minimax-h3-fal-image-to-video.endpoint.json` and `prompt-skills/minimax-h3-fal-video.md`.

- `model`: `minimax/h3/image-to-video`; `prompt` required in English; no negative field.
- **Inputs:** `image_url` for the opening frame; optional `end_image_url`; optional `target_audio_url` cue track, at least 2 seconds and at most 15 MB.
- **Settings:** `duration` 5–15 whole seconds; `resolution` `"768P"` or `"480P"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false. Final H3 footage has no motion blur.
- **Price:** $0.06/second at 768P and $0.05/second at 480P. Set `resolution`; the endpoint otherwise defaults to 2K. Use `price_per_minute` 3.6 at 768P.
- `returns`: `video`.

### MiniMax H3 Max reference-to-video

Source: [the saved endpoint schema](../../docs/endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).

- `model`: `minimax/h3-max/reference-to-video`; `prompt` required; no negative field.
- **Inputs:** up to 9 `reference_image_urls`; up to 3 `reference_video_urls` and 3 `reference_audio_urls` (2–15 seconds each, 15 seconds combined); optional `image_url` and `end_image_url`; optional `target_audio_url`, never with reference audio. At most 12 references total. Omit `reference_conditions`, `middle_image_url`, and `middle_frame_time`.
- **Settings:** `duration` 0.92–15 seconds, at least 2 with a cue track; `resolution` `"768P"`, `"480P"`, or `"1080P"`; `aspect_ratio` `"adaptive"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false. Final H3 footage has no motion blur.
- **Price:** $0.08/second at 768P; use `price_per_minute` 4.8.
- `returns`: `video`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) per scene (or opt-in shot), with the exact prompt (or `prompt_file: "prompt.md"` inside `execution/<scene_id>/<task_id>/`), settings, and reference files in send order. Include `made_with` entries for the template used, the director guide (if any), and the mode (`outcome-led` or `shot-by-shot`), plus a `purpose` that says what the scene contributes to the story. `request-runner` sends each request only after the user approves its visible plan.

## Check

Confirm the route matches `brief_direction.md` and the scene plan (default beat-anchored `outcome-led` passes `scene-frames` strictly as loose beat context with no rigid shot timestamps; opt-in `shot-by-shot` uses approved frames/ranges); any named director guide's nameless `Use`/`Avoid` craft is carried over without analogue names; continuity anchors and `brief_editor.md` notes (scene transitions, clean audio stems, music policy) are honored; and if a `scene-frame` needs to be created or revised, route that work to `scene-reference`.
