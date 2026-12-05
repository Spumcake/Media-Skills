---
name: line-art
description: Write the requests that make line drawings for planning - a shot's board frame or animatic frame from its references or from the owner's sketch sent as its structure, a line version of an existing image such as a place's layout drawing, and line versions of a character's sheets drawn with one pen width - in clean line with no shading, with any style guide's look. Use when the user asks for boards, a storyboard frame, an animatic frame, a layout drawing, a sketch put on model, or a character's sheets in line. Not finished frames or footage (footage-render), and not a character's, place's, or prop's own references (character-reference, location-reference, prop-reference).
---

# Line art

Line art is for planning: boards and animatic frames that show who is where, facing which way, doing what, before anything is finished. A frame is drawn to be read: every character on model, in the right place, at the right size, in clean line. It has failed when a character drifts from their references, their size disagrees with their level-of-detail sheet, someone is swapped, missing, or added, shading creeps in, or, from a sketch, the composition moved.

Every prompt follows [prompt roles](../../docs/prompt-roles.md), and every frame follows its [staging rules](../../docs/prompt-roles.md#staging): placement against what the characters touch, size from a level-of-detail figure, and never a character's own left or right.

## The request and its inputs

- **The moment,** in the user's words: who does what, the framing and angle, and for a board frame the camera's move. Read the series' brief, `codename_<name>/brief_premise.md` in spumcake-originals, first.
- **The place:** its layout drawing, or a liked view of it from location-reference. With neither, say so and stop.
- **Each character's references:** their line sheets when they have them, otherwise their character sheet or frames. A character with no images stops the frame; say which.
- **The owner's sketch,** when they give one: it fixes the composition.
- **A style guide,** when the request names one or the brief holds one.

## What it carries from the basis

- **The prompt engine:** asked as "produce a line-art prompt from the following". Each prompt is standalone, in the engine's anatomy, and a frame describes only its image: the moment it shows, never the action before or after it. Prose stays apart from the endpoint section's settings.
- **The Studio Animation Director package:** a frame's shot notes, its shot size, angle, and viewpoint, each figure's placement, scale, orientation, pose, and expression, and what sits in the foreground, middle ground, and background; and its continuity notes for frames that cut together: screen direction, eyeline, the spatial axis, which hand holds a prop and where, and the body's phase. Its low-poly look and numbered attachments are not carried.
- **Matteo AI's method:** designs before keyframes, keyframes before motion. Frames are drawn from settled references, and an end frame carries its start frame's place and characters.
- **The Jack Kennedy workflow:** each prompt in sections, with labelled panels on a sheet, then the subject, `Line:`, the guide's `Style:` and `Lighting & presentation:`, and `Constraints:`, and a title kept in the reply.

## The steps

Each step is one request, using only results the user has not turned down.

1. **A layout drawing,** when several frames share a camera on one place: a line version of the place's view, keeping only what the characters touch or look at, sent to every frame from that camera so they draw the place the same way (2026-11-12). A form that changes during the shot, such as a door that opens, gets one layout per state, each an edit of the first changing only that form (2026-11-13).
2. **The character's line sheets,** when the frames need them, each sent the character's sheet or frames: the sheet as a line version; an expression or acting sheet with the panels the frames need; and a line level-of-detail sheet. A frame's look is a panel drawn for it: text that contradicts a panel loses to the drawing, so when no panel looks the way a frame needs, make that panel first (2026-11-12).
3. **The frame,** from its references or from the owner's sketch. The prompt says what each image is, then only what no image shows: placement, size, the expression panel, the arrows, and what differs from the references. An earlier template of about 900 words restated its images and contradicted them (2026-11-12). Where a sketch leaves something unclear, or disagrees with the request, ask; never invent it.
4. **An end frame,** for a camera move, sent the place, then the liked start frame, then the characters: the same place and characters, moved only as the camera and the action move them.

## Templates

- [frame.md](templates/frame.md): a board or animatic frame, and an end frame.
- [from-sketch.md](templates/from-sketch.md): a frame from the owner's sketch.
- [line-version.md](templates/line-version.md): a layout drawing, a liked frame or render, or a character's sheet, in line.
- [sheet.md](templates/sheet.md): a line expression or acting sheet.
- [detail-sheet.md](templates/detail-sheet.md): a line level-of-detail sheet.

Each carries the owner's line rules of 2026-11-12 in its `Line:` section:
- **line art, never loose sketch:** clean, confident, single lines, with only here and there a construction stroke; looser sketch lines were too sketchy;
- **no shading by default:** no fills, grey tones, or colour, since these models shade by habit; grey only for a shadow the moment needs, as one flat, light shape;
- **the place is only what the characters touch or look at,** in light grey outlines floating on the white page; a door a character speaks to is kept (2026-11-13);
- **one pen width** across a sheet, so a smaller figure has fewer lines, never thinner ones.

A storyboard frame carries arrows as storyboard marks; an animatic frame has none.

## Endpoint

Read from the source named, never from memory.

**Qwen-Image Edit 2511,** every request. Source: qwen-image-workflows' `endpoints/qwen-image-fal-edit.endpoint.json`, with its rules in `prompt-skills/qwen-image-edit.md`.
- `model`: `fal-ai/qwen-image-edit-2511`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** `image_urls`, one to three images, at most three. There is no structure input: the owner's sketch goes first in `image_urls`, and the prompt calls it the structure. The order:
  1. the owner's sketch, when there is one;
  2. the place's layout drawing or view; for an end frame, the liked start frame after it;
  3. each character, main character first: their expression sheet, sheet, or frame, then their level-of-detail sheet.
- **When they do not fit,** leave out, in this order and only as far as needed: a character's second view, then a level-of-detail sheet, sizing that character against the nearest objects instead. Never the sketch, the place, an end frame's start frame, or a character's main reference. Say which were left out; when those alone do not fit, say so and ask the user to split the frame.
- **Settings:**
  - `image_size`: `{"width": 1664, "height": 928}` for a 16:9 frame and for line sheets; a line version keeps its image's shape, from the source's choices;
  - the fixed arguments: `num_inference_steps` 40, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- `returns`: `image`.

## Style guide and brief artifacts

- **A style guide's** `Style:` and `Lighting & presentation:` go word for word after the `Line:` section and before `Constraints:`. Line drawings have no style words of their own for it to replace: `Line:` is the owner's rule for planning, and stays. So the constraints say to take only the guide's shapes and proportions, drawn in line, never its colour, surface, or lighting.
- **Liked artifacts in the brief,** such as a character's sheet, a place's main view, or a liked frame, are sent as references, named by what they are.

## The spec

A storyboard frame of one character on a stair:

```json
{"production": "nano", "skill": "line-art",
 "endpoint": {"kind": "fal", "model": "fal-ai/qwen-image-edit-2511", "returns": "image",
              "settings": {"image_size": {"width": 1664, "height": 928}, "num_inference_steps": 40,
                           "guidance_scale": 4.0, "acceleration": "none", "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the frame template, filled>",
 "references": [
  {"file": "location-reference/request_<UTC time>/output/it_<UTC time>/location-reference.png",
   "role": "the lighthouse room's main view", "field": "image_urls"},
  {"file": "<frames folder>/frame-001.png", "role": "the keeper's front view", "field": "image_urls"},
  {"file": "<frames folder>/frame-002.png", "role": "the keeper's side view", "field": "image_urls"}]}
```

Each spec passes `request.py plan` with no warning about an unnamed reference before it is handed over.
