---
name: footage-render
description: Render footage from approved start and end frames, a previous clip, or visual references. Use when the user asks for a film shot or clip. Not for creating still frames, storyboards, character performance tests, or location flythroughs.
---

# Footage render

This skill turns approved frames or visual references into footage. Its prompt describes motion, performance, camera movement, sound, and the ending state; it does not create or revise still frames.

Every prompt follows [the shared rules](../../docs/rules.md), including its motion rules.

## Input

- What happens in the shot: action, performance, camera, dialogue if any, sound, and length needed by the edit.
- Approved start and, when needed, end frames from [footage-reference](../footage-reference/SKILL.md), or the visual references required for the reference-to-video route.
- The shot's purpose and requested design, or the series design from its style guide.
- For a continuation, the previous footage and its handoff. For a reference-driven shot, any motion reference and cue track.

If a named file is missing, say which and stop.

## Method

Choose the video route that can hold the shot:

- **From frames (default):** use [the footage-from-frames template](templates/footage-from-frames-template.md) with the approved start frame and, when needed, end frame. Choose this route when stills establish the shot's look and composition.
- **From references:** use [the reference-footage template](templates/footage-from-references-template.md) when no single frame can hold the action, or when motion or a cue track must drive it.

On the frame route, use only frames the user supplied or approved. If a needed frame does not exist, hand off to [footage-reference](../footage-reference/SKILL.md) to create it; do not make or revise it here. Describe only what changes from the opening frame. Fix and reuse the seed.

For a continuation, extract the actual final frame of the previous clip and use it as the next start frame; do not substitute the planned end frame. Keep the same design and resolution. Use a cue track when the route supports it and sound must align to action. Use time ranges only on the reference-to-video route; the image-to-video route does not support them. Final footage has no motion blur.

```sh
ffmpeg -sseof -0.5 -i <previous footage> -update 1 -y <frames folder>/last-frame.png
```

## Styles and references

- **Design:** Use the selected style guide or the design carried by an approved reference. Do not restate what a reference shows.
- **Look:** Keep the approved start frame's or attached references' design and medium throughout the footage. Do not add image-rendering or camera-block language to the motion prompt.
- Attach approved brief artifacts by descriptive role. A liked clip's actual last frame may start a continuation.

## Endpoints

Read endpoint facts from their named sources.

### MiniMax H3 image-to-video

Source: `minimax-h3-workflows/endpoints/minimax-h3-fal-image-to-video.endpoint.json` and `prompt-skills/minimax-h3-fal-video.md`.

- `model`: `minimax/h3/image-to-video`; `prompt` required in English; no negative field.
- **Inputs:** `image_url` for the start frame; optional `end_image_url`; optional `target_audio_url` cue track, at least 2 seconds and at most 15 MB.
- **Settings:** `duration` 5–15 whole seconds; `resolution` `"768P"` or `"480P"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false. The clip follows the start frame's shape.
- **Price:** $0.06/second at 768P and $0.05/second at 480P. Set `resolution`; the endpoint otherwise defaults to 2K. Use `price_per_minute` 3.6 at 768P.
- `returns`: `video`.

### MiniMax H3 Max reference-to-video

Source: [the saved endpoint schema](../../docs/endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).

- `model`: `minimax/h3-max/reference-to-video`; `prompt` required; no negative field.
- **Inputs:** up to 9 `reference_image_urls`; up to 3 `reference_video_urls` and 3 `reference_audio_urls` (2–15 seconds each, 15 seconds combined); optional `image_url` and `end_image_url`; optional `target_audio_url`, never with reference audio. At most 12 references total. Omit `reference_conditions`, `middle_image_url`, and `middle_frame_time`.
- **Settings:** `duration` 0.92–15 seconds, at least 2 with a cue track; `resolution` `"768P"`, `"480P"`, or `"1080P"`; `aspect_ratio` `"adaptive"`; `seed`; `prompt_expansion_mode` `"disabled"`; `enable_safety_checker` true; `sync_mode` false.
- **Price:** $0.08/second at 768P; use `price_per_minute` 4.8.
- `returns`: `video`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) per clip, with the exact prompt, settings, and reference files in send order. Include `made_with` entries for the video template used and a `purpose` that says what the shot contributes to the story. request-runner sends each request only after the user approves its plan.

## Check

Confirm the approved frames or visual references establish the shot; motion, acting, camera, and sound match the request; the motion reaches a possible ending state; continuity anchors remain stable; the seed is recorded; and final footage has no motion blur. If a still needs to be created or changed, route that work to footage-reference.
