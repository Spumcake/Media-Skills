---
name: footage-render
description: Write the requests that make a piece of footage - a start frame and, for a camera move, an end frame, in the footage's look, then the footage with MiniMax H3; a continuation from the previous footage's last frame; or footage from references with MiniMax H3 Max - with any style guide in every prompt. Use when the user asks for a shot, a clip, footage, or "a footage prompt from the following". Not board or animatic frames (line-art), a character's test footage (character-footage), or a place's flythrough (location-flythrough).
---

# Footage render

A frame carries the look; the footage prompt carries the time: what changes, in order, and nothing a frame shows. The owner's lesson from codename_nano's test footage, 2026-12-06: "don't expect much if you don't have previs, and don't expect video editors to help much because they won't". Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **What happens,** in the user's words: the action, the camera, any spoken words, and the length the edit needs.
- **A style guide,** when the request names one or the series' brief holds one.
- **References,** each named by its exact path in the request: each character's reference, the place's reference, the reference of each prop in the shot, and a board frame from line-art when there is one. For a continuation, the previous footage and its handoff.
- **For footage from references,** optionally a motion reference video and a cue track.

When a file the request names is missing, say which and stop.

## The steps

Designs come before frames, and frames before motion. Each step uses only results the user has not turned down. A new start or end frame is shown to the user, and the footage made from it waits for their look; the owner, 2026-12-05: "I wish you didn't go ahead and send to minimax before I had a chance to review the images."

1. **The start frame,** an edit with Seedream 5.5, from [the start frame template](templates/start-frame.md): the opening image only, in the footage's look. A start frame the user gives, or the brief holds, replaces this step.
2. **The end frame,** for a camera move whose ending must be exact, from [the end frame template](templates/end-frame.md), with the start frame sent first.
3. **The footage,** MiniMax H3 image-to-video, from [the footage template](templates/footage.md), with the start frame and any end frame. The reply ends with the footage's handoff, its ending state for the next shot.
4. **Continuing,** a tool step, then step 3 again. Take the previous footage's last frame:

   ```sh
   ffmpeg -sseof -0.5 -i <previous footage> -update 1 -y <frames folder>/last-frame.png
   ```

   The frames folder is outside any repository. That frame starts the next footage, under the same style guide and resolution. Use the real last frame, never the end frame, since the footage may have drifted from it.

**From references instead,** one request: MiniMax H3 Max reference-to-video, from [the reference footage template](templates/reference-footage.md), when the characters must be held by their references rather than by one frame. A start frame may open it.

## What it carries from the basis

- **The prompt engine** (request-runner's `.claude/skills/prompt-engine/SKILL.md`): the single-prompt ask; motion prompts, with action order, start and end states, acting, camera, and continuity, for the footage templates; the standalone anatomy, for the frame templates; a start frame that describes the opening image only; and prose apart from settings, which come from named sources, with anything unsettled marked "verify before routing".
- **The source notes** (spumcake-originals' `.project/documents/references/source-notes.md`), Matteo AI's method: designs before frames, frames before motion, an explicit handoff between shots, and the ending the user kept carried into the next.
- **The Studio Animation Director package:** its image-to-video prompts, from the starting read through anticipation, contact, follow-through, and secondary movement to a concrete ending; its shot timeline's split between the edit's length and the request's; its adapter notes, that the endpoint decides durations, inputs, and frame controls, and that with no end frame the ending is directed in prose; and its continuity record. Not carried: its default look, numbered attachments, and design details restated in words.

## What was measured

From spumcake-host's `skills/create-final-animation/SKILL.md:19–29`, on H3 Max reference-to-video:

- **Timed cues:** a sharp sound at each event in the cue track held timing within a tenth of a second, where prompts alone spread it over 2.5 seconds (2026-11-14). H3 image-to-video takes a cue track too, but "How well H3 matches a supplied soundtrack is not measured yet", its prompt rules say.
- **Time ranges,** on the reference route only; H3 image-to-video's rules forbid them.
- **A fixed seed** in every footage spec, kept for every take of that footage.
- **Enough references** on the reference route, as the user set on 2026-11-15.
- **An entrance is not held by ranges or words,** measured on 2026-12-06 in codename_nano's last shot, on H3 Max with a start frame, an end frame, and references. Asked to keep the sky empty until 6 seconds and never bring the rider in from a side, H3 Max still brought him in close from the frame's top edge at 3.5 seconds, in four takes running. Only the end frame's pose held: once it showed him from behind, he rode away into the distance.
- **No motion blur, for a final render,** as recorded of the user on 2026-11-15: "a final render has no motion blur at all, and every prompt for one asks for each frame crisp, with no motion blur and no smear; blur is added in post".

## Endpoints

Read from the sources named, never from memory. Kling's video edit is never used, as the owner set on 2026-12-06 after one edit of the last shot: "We're never using Kling edit for anything ever again."

**Seedream 5.5 edit,** the frames: the endpoint every reference is made on, and one that takes every reference a shot needs, at most 10 images, where Qwen-Image Edit 2511 took 3. Source: [endpoints/seedream-5.5-edit.openapi.json](endpoints/seedream-5.5-edit.openapi.json).
- `model` `bytedance/seedream/v5.5/edit`; `prompt`, required; the schema has no negative and no seed.
- **Inputs:** `image_urls`, at most 10, in each template's order.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, 16:9; `num_images` 1; `output_format` `"png"`; `enable_safety_checker` true; `price_per_request` 0.03. `returns` `image`.

**MiniMax H3 image-to-video,** the footage. Source: minimax-h3-workflows' `endpoints/minimax-h3-fal-image-to-video.endpoint.json`, rules in `prompt-skills/minimax-h3-fal-video.md`.
- `model` `minimax/h3/image-to-video`; `prompt`, required, in English; no negative.
- **Inputs:** `image_url`, the start frame; `end_image_url`, the end frame; `target_audio_url`, a cue track of at least 2 seconds and at most 15 MB.
- **Settings:** `duration`, whole seconds from 5 to 15, which fal bills; `resolution` `"768P"`, or `"480P"` for a draft; `seed`; the fixed arguments `prompt_expansion_mode` `"disabled"`, `enable_safety_checker` true, `sync_mode` false. No size: the footage takes the start frame's shape. `returns` `video`.
- **Price,** from fal's page for the endpoint (its `llms.txt`, read on 2026-12-05): $0.06 a second at 768P and $0.05 at 480P, `price_per_minute` 3.6 at 768P. Its default resolution there is 2K, an upscale at $0.13 a second, so `resolution` is always sent.

**MiniMax H3 Max reference-to-video.** Source: fal's published schema, saved as [endpoints/minimax-h3-max-fal-reference-to-video.openapi.json](endpoints/minimax-h3-max-fal-reference-to-video.openapi.json), read on 2026-12-05, with its address.
- `model` `minimax/h3-max/reference-to-video`; `prompt`, required; no negative.
- **Inputs, in order:** `reference_image_urls`, at most 9; `reference_video_urls` and `reference_audio_urls`, at most 3 each, 2 to 15 seconds each and 15 together; `image_url` and `end_image_url`, both optional; `target_audio_url`, never with reference audio. At most 12 references in all. `reference_conditions`, `middle_image_url`, and `middle_frame_time` are left out.
- **Settings:** `duration`, 0.92 to 15 seconds, at least 2 with a cue track; `resolution` `"768P"`, `"480P"`, or `"1080P"`; `aspect_ratio` `"adaptive"`, which follows the start frame; `seed`; `prompt_expansion_mode` `"disabled"`, required; `enable_safety_checker` true; `sync_mode` false. `returns` `video`.
- **Price,** from fal's page (`fal.ai/models/minimax/h3-max/reference-to-video/llms.txt`, 2026-12-05): $0.08 a second at 768P, with 4,096 reference tokens included.

## Style guide and brief artifacts

- **A style guide** goes word for word at the end of the frame and reference footage prompts, and opens `[Shot 1]` in H3's footage prompt. These templates have no style words of their own.
- **From the brief:** liked sheets, frames, place references, board frames, and footage, each under a role naming what it is, such as `the keeper's character sheet`. A liked footage's last frame starts a continuation.

## The spec

The footage, with a start and an end frame:

```json
{"production": "nano", "skill": "footage-render",
 "endpoint": {"kind": "fal", "model": "minimax/h3/image-to-video", "returns": "video",
              "settings": {"duration": 8, "resolution": "768P", "seed": 4021,
                           "prompt_expansion_mode": "disabled", "enable_safety_checker": true, "sync_mode": false}},
 "prompt": "<the footage template, filled>",
 "references": [
  {"file": "<start frame>.png", "role": "the start frame", "field": "image_url"},
  {"file": "<end frame>.png", "role": "the end frame", "field": "end_image_url"}]}
```

Each spec passes `request.py plan` with no warning about an unnamed reference before it is handed over.
