---
name: staging-reference
description: Make line drawings for planning shots, locations, and references. Use for storyboards, animatics, or line versions of existing work. Not for finished footage or expression and pose sheets.
---

# Staging reference

Staging drawings settle who is where, facing which way, and doing what before a shot is finished.

Every prompt follows [the shared rules](../../docs/rules.md), especially its staging rules.

## Input

- The moment and camera from the request, plus the series brief.
- The place's layout drawing or a liked location view. If neither exists, say so and stop.
- Each character's animatic sheets when available; otherwise its character reference or selected frames. If a needed character has no image reference, say which and stop.
- The user's sketch, if supplied; it fixes the composition.
- The design requested or named in the series brief.

## Method

Prepare only the references needed for the frames:

1. **Layout:** When several frames share a camera on the same place, make a line layout from a chosen flythrough frame listed in the location stitch. Keep only what characters touch or look at. For a form that changes, such as an opening door, make a layout for each state.
2. **Character sheets:** Use the animatic expression or pose panels the frames need. Make a line version and a line level-of-detail sheet from a character's reference when needed. A frame that needs a look not shown by a panel requires that panel first; text cannot override the drawing.
3. **Frame:** Choose [the storyboard or animatic template](templates/storyboard-frame-template.md) for a frame from references, or [the sketch template](templates/frame-from-sketch-template.md) when the user's sketch fixes the composition. Say only what the references do not show. If the sketch is unclear or conflicts with the request, ask instead of guessing.
4. **End frame:** For a camera move, use the same place and characters, shifted only by the camera and action.

Choose from [the line-version template](templates/line-version-template.md) for a liked frame, render, location view, or character sheet, and [the detail-sheet template](templates/detail-sheet-template.md) for a line level-of-detail sheet. Use the request's purpose to decide which task is needed.

## Styles

Use [linework](../../docs/styles/medium/linework.md) for every frame. Put the requested design, if any, in `{{design}}` where the template specifies. Keep line art unshaded. A storyboard frame may use arrows; an animatic frame has none.

## Endpoint

Read model facts from `qwen-image-workflows/endpoints/qwen-image-fal-edit.endpoint.json` and `prompt-skills/qwen-image-edit.md`.

- `model`: `fal-ai/qwen-image-edit-2511`.
- **Fields:** `prompt` required; omit `negative_prompt`.
- **Inputs:** `image_urls`, one to three images, in this order: user's sketch when present; place layout or view; then each character, main reference before its level-of-detail sheet. For an end frame, put the liked start frame after the place.
- **When inputs exceed the limit,** omit only in this order: a character's second view, then its level-of-detail sheet. Size that character against nearby objects instead. Never omit the sketch, place, end frame's start frame, or main character reference. Tell the user which reference was omitted. If the required references still do not fit, ask them to split the frame.
- **Settings:** `image_size` `{"width": 1664, "height": 928}` for 16:9 frames and line sheets; a line version keeps its source image's shape. Set `num_inference_steps` 40, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, and `enable_safety_checker` true.
- `returns`: `image`.

## Return

Return one spec per frame, with the template, design, medium `linework`, and references in the order above.

```json
{"production": "nano", "skill": "staging-reference",
 "made_with": {"skills": ["staging-reference"], "templates": ["staging-reference/templates/storyboard-frame-template.md"], "design": "none", "medium": "linework"},
 "endpoint": {"kind": "fal", "model": "fal-ai/qwen-image-edit-2511", "returns": "image",
              "settings": {"image_size": {"width": 1664, "height": 928}, "num_inference_steps": 40,
                           "guidance_scale": 4.0, "acceleration": "none", "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the storyboard-frame template, filled>",
 "references": [
  {"file": "<place reference path>", "role": "<place>'s location reference", "field": "image_urls"},
  {"file": "<character reference path>", "role": "<character>'s front view", "field": "image_urls"}]}
```

## Check

Confirm every figure's position, size, facing, eyeline, and contact matches the references and request. Do not add props, people, or staging the inputs do not establish.
