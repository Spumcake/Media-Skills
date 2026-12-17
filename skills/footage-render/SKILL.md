---
name: footage-render
description: Build footage from start and end frames, a previous clip, or visual references. Use when the user asks for a film shot, clip, or footage prompt. Not for storyboards, character performance tests, or location flythroughs.
---

# Footage render

Frames establish the look and composition; the footage request describes what changes over time and hands the ending state to the next shot.

Every prompt follows [the shared rules](../../docs/rules.md), including its motion rules.

## Input

- What happens, in the user's words: action, camera, dialogue if any, and the length needed by the edit.
- The requested design, or the series design from the brief.
- The character, place, and prop references for the shot, plus a storyboard frame when available.
- For a continuation, the previous footage and its handoff. For a reference-driven shot, any motion reference and cue track.

If a named file is missing, say which and stop.

## Method

Choose the route that can hold the shot:

- **From frames (default):** use [the start-frame template](templates/start-frame-template.md) and, for a camera move that needs an exact ending, [the end-frame template](templates/end-frame-template.md), then [the footage-from-frames template](templates/footage-from-frames-template.md). Choose this route when a still can establish the shot's look and composition. Use an existing start frame when provided.
- **From references:** use [the reference-footage template](templates/footage-from-references-template.md) when no single frame can hold the action, or when motion or a cue track must drive it.

For the frame route, create and show each new frame before preparing footage. Send the place and character references needed for each frame. Make the footage from the approved start frame and, when used, its end frame. Describe only motion in the footage prompt; the frames establish its opening picture. Give every footage request a fixed seed and keep that seed for its later takes.

For a continuation, extract the actual final frame of the previous clip and use it as the next start frame; do not substitute the planned end frame. Keep the same design and resolution. Use a cue track when the route supports it and sound must align to action. Use time ranges only on the reference-to-video route; the image-to-video route does not support them. Final footage has no motion blur.

```sh
ffmpeg -sseof -0.5 -i <previous footage> -update 1 -y <frames folder>/last-frame.png
```

## Styles and references

- **Design:** Put the selected design at the end of frame prompts and at the start of `[Shot 1]` for MiniMax footage prompts, as the selected template specifies.
- **Medium:** Frames use [CG](../../docs/styles/medium/cg.md#the-block) by default, or another finished medium named by the request or brief. Footage keeps the look of its start frame or attached references.
- Attach approved brief artifacts by descriptive role. A liked clip's actual last frame may start a continuation.

## Endpoints

Read endpoint facts from their named sources.

### Seedream 5.5 edit for frames

Source: [the saved endpoint schema](endpoints/seedream-5.5-edit.openapi.json).

- `model`: `bytedance/seedream/v5.5/edit`; `prompt` required; no negative or seed field.
- **Input:** `image_urls`, up to 10, in the order required by the selected frame template.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

### MiniMax H3 image-to-video

Source: `minimax-h3-workflows/endpoints/minimax-h3-fal-image-to-video.endpoint.json` and `prompt-skills/minimax-h3-fal-video.md`.

- `model`: `minimax/h3/image-to-video`; `prompt` required in English; no negative field.
- **Inputs:** `image_url` for the start frame; optional `end_image_url`; optional `target_audio_url` cue track, at least 2 seconds and at most 15 MB.
- **Settings:** `duration` 5–15 whole seconds; `resolution` `"768P"` or `"480P"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false. The clip follows the start frame's shape.
- **Price:** $0.06/second at 768P and $0.05/second at 480P. Set `resolution`; the endpoint otherwise defaults to 2K. Use `price_per_minute` 3.6 at 768P.
- `returns`: `video`.

### MiniMax H3 Max reference-to-video

Source: [the saved endpoint schema](endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).

- `model`: `minimax/h3-max/reference-to-video`; `prompt` required; no negative field.
- **Inputs:** up to 9 `reference_image_urls`; up to 3 `reference_video_urls` and 3 `reference_audio_urls` (2–15 seconds each, 15 seconds combined); optional `image_url` and `end_image_url`; optional `target_audio_url`, never with reference audio. At most 12 references total. Omit `reference_conditions`, `middle_image_url`, and `middle_frame_time`.
- **Settings:** `duration` 0.92–15 seconds, at least 2 with a cue track; `resolution` `"768P"`, `"480P"`, or `"1080P"`; `aspect_ratio` `"adaptive"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false.
- **Price:** $0.08/second at 768P; use `price_per_minute` 4.8.
- `returns`: `video`.

## Return

Return one spec per frame or clip, with the exact prompt, settings, and reference files in send order. Include `made_with` entries for every template used and a `purpose` that describes the shot. request-runner sends each request only after the user approves its plan.

```json
{"production": "nano", "skill": "footage-render",
 "made_with": {"skills": ["footage-render"], "templates": ["footage-render/templates/footage-from-frames-template.md"], "design": "the series' style guide", "medium": "CG, through the start and end frames"},
 "purpose": "<what this shot shows and where it hands off>",
 "endpoint": {"kind": "fal", "model": "minimax/h3/image-to-video", "returns": "video",
              "settings": {"duration": 8, "resolution": "768P", "seed": 4021,
                           "prompt_expansion_mode": "disabled", "enable_safety_checker": true, "sync_mode": false}},
 "prompt": "<the footage template, filled>",
 "references": [
  {"file": "<start frame path>", "role": "the start frame", "field": "image_url"},
  {"file": "<end frame path>", "role": "the end frame", "field": "end_image_url"}]}
```

## Check

Confirm the approved frames establish the shot, the motion reaches a possible ending state, continuity anchors remain stable, the seed is recorded, and final footage has no motion blur.
