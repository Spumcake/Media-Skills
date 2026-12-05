---
name: location-reference
description: Write the requests that make a place's reference images - its main view, from a description or from references in the brief; its grey form, coloured form, and texture passes; the place in a mood or a time of day; and a relight of a liked image of it - with any style guide appended. Use when the user asks for a location, a set, a place's look, or the place at another time or in another light. Not characters or props (character-reference, prop-reference), and not board frames or layout drawings (line-art).
---

# Location reference

A place's references fix what it is: its layout, its objects, and its surfaces, so every later image of it, a board frame's place or a piece of footage's set, is the same place. A good reference shows only the place, with nobody in it, and holds what its inputs hold. A failed one adds objects, lets a figure in, or carries a mood into a pass meant to be neutral.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The place's description,** in the user's words. It goes, as written, into the main view's prompt and nowhere else: every later request sends an image that shows it.
- **References in the brief or from the user,** such as their drawing, photographs of real places, or a liked image of the place. When they exist, the main view is made from them, never from words alone. A board frame of the shot the place is for may be sent for its framing only: the prompt says to match its camera and not to draw its characters.
- **A style guide,** when the request names one or the series' brief holds one. Read the brief, `codename_<name>/brief_premise.md` in spumcake-originals, first.

## What it carries from the basis

- **The prompt engine:** asked as "produce a location-reference prompt from the following". Each prompt is standalone, in the engine's anatomy: the output, the place, its composition and stillness, the look, each reference bound by its role and what to take from it, the constraints, and what success is. Prose stays apart from the endpoint section's settings.
- **The Studio Animation Director package:** a location's master view is settled before any frame uses it, fixing its layout, landmarks, paths, and prop positions, with later views and states, such as a time of day or a window opening, recorded against that same place. Its low-poly look is not carried.
- **Matteo AI's method:** designs before keyframes. The main view and its passes come before line-art's frames and footage-render's frames place anyone in them.
- **The Jack Kennedy workflow:** each prompt in sections, a sheet line, `Place:` in place of `Character:`, then `Style:`, `Lighting & presentation:`, and `Constraints:`, with a title kept in the reply. The description goes in word for word only while nothing attached shows the place.

## The steps

Each step uses only results the user has not turned down, and sends each image as it is, never blurred, shrunk, or softened to reduce detail (2026-11-11).

1. **The main view,** text-to-image with Qwen-Image from the description, or an edit with Qwen-Image Edit 2511 from the references: the place alone, with the floor or ground drawn whole where figures will stand.
2. **The neutral passes,** each an edit of the main view alone, so form, surfaces, and light can be judged apart: a **grey form** pass for the shapes; a **coloured form** pass, each object one flat colour, chosen once for the place and named the same in every view, or they drift; and a **texture** pass, the surface reference. A pass that keeps a mood or a time of day is made again.
3. **A mood or a time of day,** an edit of the texture pass alone, or of the main view when there is no pass: the place in the mood's light, keeping its own colours. Short: what to make, how it is painted, and the light; a block of lighting instructions made the model render every form.
4. **A relight,** an edit of one liked image of the place alone, when two images must cut together: everything kept exactly, only the light changed.

## Templates

One per step: [main-view.md](templates/main-view.md), [neutral-pass.md](templates/neutral-pass.md), [mood.md](templates/mood.md), with the words that failed and stay out, and [relight.md](templates/relight.md). Each one's "Filling it" says what each slot takes.

## Endpoints

Read from the sources named, never from memory.

**Qwen-Image,** the main view from a description. Source: qwen-image-workflows' `endpoints/qwen-image-fal-text-to-image.endpoint.json`, with its rules in `prompt-skills/qwen-image-text.md`.
- `model`: `fal-ai/qwen-image`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** none.
- **Settings:**
  - `image_size`, one of the source's choices; send `{"width": 1664, "height": 928}`, 16:9, or `{"width": 928, "height": 1664}` for a tall place;
  - the source's fixed arguments: `num_inference_steps` 50, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true;
  - `seed` only to repeat a result.
- Qwen's `Ultra HD, 4K, cinematic composition` suffix is left out unless the look is filmic.
- `returns`: `image`.

**Qwen-Image Edit 2511,** the main view from references, the passes, moods, and relights. Source: qwen-image-workflows' `endpoints/qwen-image-fal-edit.endpoint.json`, with its rules in `prompt-skills/qwen-image-edit.md`.
- `model`: `fal-ai/qwen-image-edit-2511`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** `image_urls`, a list of one to three images, at most three. A pass, a mood, and a relight send one image. A main view from references sends the most telling first, such as the user's drawing, then photographs, then a board frame for framing; with more than three, send those that matter most and say which were left out.
- **Settings:**
  - `image_size`: the shape of the image edited, `{"width": 1664, "height": 928}` for a 16:9 view;
  - the fixed arguments: `num_inference_steps` 40, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- `returns`: `image`.

## Style guide and brief artifacts

- **A style guide's** `Style:` and `Lighting & presentation:` go word for word in each template's own style place, after the place and before `Constraints:`. They replace the main view's and the mood's style words. A neutral pass keeps its `Pass:` line, which is its job, not a style, and its constraints say to take only shapes and edges from the guide.
- **Liked images of the place in the brief** are sent as references, named by what they are, such as "the lighthouse room's main view". A liked main view and its passes are the place's reference for every other skill.

## The spec

The mood, from the texture pass:

```json
{"production": "nano", "skill": "location-reference",
 "endpoint": {"kind": "fal", "model": "fal-ai/qwen-image-edit-2511", "returns": "image",
              "settings": {"image_size": {"width": 1664, "height": 928}, "num_inference_steps": 40,
                           "guidance_scale": 4.0, "acceleration": "none", "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the mood template, filled>",
 "references": [
  {"file": "location-reference/request_<UTC time>/output/it_<UTC time>/location-reference.png",
   "role": "the lighthouse room's texture pass", "field": "image_urls"}]}
```

Each spec passes `request.py plan` with no warning about an unnamed reference before it is handed over.
