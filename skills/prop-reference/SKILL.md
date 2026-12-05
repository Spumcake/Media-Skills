---
name: prop-reference
description: Write the requests that make a prop's reference images - its sheet of views and close-ups, a small prop's sheet with its character's hand using it, and its level-of-detail sheet of the prop at four distances - with any style guide appended. Use when the user asks for a prop, an object a character carries or uses, or anything that must look the same every time it appears that is not a character or a place. Not characters or places (character-reference, location-reference), and not line versions for boards (line-art).
---

# Prop reference

A prop's references fix what it looks like every time it appears. A good sheet shows the same shape, proportions, colours, and materials in every panel; a good level-of-detail sheet loses detail figure by figure as the prop shrinks. A failed sheet changes the prop between views, adds text, or draws it at no clear size.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The prop's description,** in the user's words. It goes, as written, into the sheet's prompt from a description and nowhere else.
- **Images of the prop** the user gives or the brief holds, such as their drawing, photographs, or a liked sheet. When they exist, the sheet is made from them, never from words alone.
- **The character who carries or uses it,** by their sheet or frames, when the sheet shows its size against them or a small prop's sheet shows their hand.
- **A style guide,** when the request names one or the series' brief holds one. Read the brief, `codename_<name>/brief_premise.md` in spumcake-originals, first.

## What it carries from the basis

- **The prompt engine:** asked as "produce a prop-reference prompt from the following". Each prompt is standalone, in the engine's anatomy: the sheet, its views, the prop, the look, each reference bound by its role and what to take from it, the constraints, and what success is. Prose stays apart from the endpoint section's settings.
- **The Studio Animation Director package:** an object's design is settled before a frame uses it: its scale, silhouette and construction, colours and materials, landmarks, orientations, the points where it is held or used, and its distinct states. One image is one moment, so views belong on a sheet. Its low-poly look is not carried.
- **Matteo AI's method:** designs before keyframes. A prop's sheet and level-of-detail sheet come before any frame shows it.
- **The Jack Kennedy workflow:** a sheet line, labelled views, `Prop:` in place of `Character:`, then `Style:`, `Lighting & presentation:`, and `Constraints:`, with a title kept in the reply. The description goes in word for word only while nothing attached shows the prop.

## The steps

Each step uses only results the user has not turned down.

1. **The sheet:** the prop alone at one scale, in views, with close-ups of the parts that must stay the same, and, when its character is sent, one small panel of them using it, so its size against them is clear. From a description, text-to-image with Qwen-Image, so the views are drawn together and agree. From images, an edit with Qwen-Image Edit 2511.
2. **A small prop's sheet** instead, for a small prop with few details, such as a rag, a mug, or a bell: the prop alone, laid out as it can be, such as flat and folded, and small panels of its character's forearm and hand using it in each way the story needs, never the rest of the character. An edit sent the character's sheet or frame first, for the hand, then the prop's images.
3. **The level-of-detail sheet,** an edit sent the liked sheet alone: the prop four times on one ground line, at halving heights, drawn with one size of mark, so the further it is, the fewer marks it is made of. Image models keep a reference's detail at any size, and either draw a small subject more finely than its surroundings or make it huge to hold that detail (2026-11-12). A frame that places the prop names the figure whose height matches it. Make one; a second request is for a sheet that failed.

## Templates

One per step: [sheet.md](templates/sheet.md), from a description or from images; [small-prop.md](templates/small-prop.md); and [detail-sheet.md](templates/detail-sheet.md). Each one's "Filling it" says what each slot takes.

## Endpoints

Read from the sources named, never from memory.

**Qwen-Image,** the sheet from a description. Source: qwen-image-workflows' `endpoints/qwen-image-fal-text-to-image.endpoint.json`, with its rules in `prompt-skills/qwen-image-text.md`.
- `model`: `fal-ai/qwen-image`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** none.
- **Settings:**
  - `image_size`, one of the source's choices; send `{"width": 1584, "height": 1056}`, 3:2, a sheet's page;
  - the source's fixed arguments: `num_inference_steps` 50, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true;
  - `seed` only to repeat a result.
- Qwen's `Ultra HD, 4K, cinematic composition` suffix is left out of a sheet.
- `returns`: `image`.

**Qwen-Image Edit 2511,** the sheet from images, the small prop's sheet, and the level-of-detail sheet. Source: qwen-image-workflows' `endpoints/qwen-image-fal-edit.endpoint.json`, with its rules in `prompt-skills/qwen-image-edit.md`.
- `model`: `fal-ai/qwen-image-edit-2511`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** `image_urls`, a list of one to three images, at most three, in the order each step gives: the prop's images first for its sheet, then its character; the character first for a small prop's sheet. With more than three, send those that matter most and say which were left out.
- **Settings:**
  - `image_size`: `{"width": 1584, "height": 1056}`, the source's default, for a sheet or a small prop's sheet; `{"width": 1664, "height": 928}`, 16:9, for the level-of-detail sheet, which needs the width for four figures;
  - the fixed arguments: `num_inference_steps` 40, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- `returns`: `image`.

## Style guide and brief artifacts

- **A style guide's** `Style:` and `Lighting & presentation:` go word for word in each template's own style place, after the prop and before `Constraints:`, replacing the template's own style words.
- **Liked images of the prop in the brief** are sent as references, named by what they are, such as "the lamp's sheet". A liked sheet and its level-of-detail sheet are the prop's references for every other skill.

## The spec

The level-of-detail sheet, from the liked sheet:

```json
{"production": "nano", "skill": "prop-reference",
 "endpoint": {"kind": "fal", "model": "fal-ai/qwen-image-edit-2511", "returns": "image",
              "settings": {"image_size": {"width": 1664, "height": 928}, "num_inference_steps": 40,
                           "guidance_scale": 4.0, "acceleration": "none", "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the level-of-detail template, filled>",
 "references": [
  {"file": "prop-reference/request_<UTC time>/output/it_<UTC time>/prop-reference.png",
   "role": "the lamp's sheet", "field": "image_urls"}]}
```

Each spec passes `request.py plan` with no warning about an unnamed reference before it is handed over.
