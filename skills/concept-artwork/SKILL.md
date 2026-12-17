---
name: concept-artwork
description: Create concept paintings for ideation, places, character studies, or staged moments. Use when a production needs to explore how a moment, place, or character should look. Not for reference sheets, storyboard frames, or finished footage.
---

# Concept artwork

Concept art lets the team decide what a moment, place, or character should look and feel like before production fixes its details.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- For ideation, the user's description of the moment, who is present, and what they do.
- The series brief and its approved references.
- For a place painting, one view of the empty place: a user-chosen flythrough frame, a frame listed in the location stitch, or a liked image in the brief.
- For a character study, a whole-body front view of the character and a reference sheet for every carried prop.
- For staging, the place's concept painting and each character's study or available character reference.

If a required image is missing, name it and stop.

## Method

Choose the request that fits the work:

1. **Ideation:** Fill [the ideation template](templates/ideation-template.md) with text alone. Use [the Seedream ideation template](templates/ideation-seedream-template.md) only when that route is requested. Make one image of one action.
2. **Place painting:** Fill [the place-painting template](templates/place-painting-template.md) from the empty place image. Keep it short and do not add staging.
3. **Character study:** Fill [the character-study template](templates/character-study-template.md) from the front view, then attach each prop sheet.
4. **Staging:** Fill [the staging template](templates/staging-template.md) from the place painting, then attach each character's study or available reference. Relight the finished place painting with one clear light source.

Ideation comes before references and staging. For ideation and staging, state each image's purpose before its prompt: what it tests, what it shows, and why. Make additional images only to resolve a real choice. Revise one failed image with one targeted request that says only what should change. When an action turns on one object, make the image close enough to read it. Do not use an edit to create another angle of an action; stage that view separately. Submit each image at 1536 × 864, in high quality, without resizing, blurring, or softening it.

## Styles and references

Concept artwork uses [painting](../../docs/styles/medium/painting.md) and no design words. Do not add the series' genre or style line. A liked character study, place painting, or prop sheet may be attached by its role. A liked ideation painting goes into the brief for reference skills to use later.

## Endpoints

### GPT Image 2.6 Sunburst on fal

Use text-to-image for ideation and edit for place paintings, character studies, and staging. Sources: [text-to-image schema](endpoints/gpt-image-2.6-sunburst-text-to-image.openapi.json) and [edit schema](endpoints/gpt-image-2.6-sunburst-edit.openapi.json).

- **Text-to-image:** `model` `openai/gpt-image-2.6/sunburst/text-to-image`; `prompt` required; no references or negative field.
- **Edit:** `model` `openai/gpt-image-2.6/sunburst/edit`; `prompt` required; `image_urls` required, up to 16, in the order described above; no negative field.
- **Settings for both:** `image_size` `{"width": 1536, "height": 864}`, `quality` `"high"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true. `reasoning_effort` is omitted.
- `returns`: `image`. Price is unknown.

### Seedream 5.5 on fal

Use for ideation only, with [the Seedream ideation template](templates/ideation-seedream-template.md). Source: [text-to-image schema](endpoints/seedream-5.5-text-to-image.openapi.json).

- `model`: `bytedance/seedream/v5.5/text-to-image`.
- `prompt`: required; no references, negative field, or seed.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one spec per image, using its template and the endpoint for that request. For an edit, include references in the specified order. request-runner sends each request only after the user approves the plan.

```json
{"production": "nano", "skill": "concept-artwork",
 "made_with": {"skills": ["concept-artwork"], "templates": ["concept-artwork/templates/staging-template.md"], "design": "none", "medium": "painting"},
 "endpoint": {"kind": "fal", "model": "openai/gpt-image-2.6/sunburst/edit", "returns": "image",
              "settings": {"image_size": {"width": 1536, "height": 864}, "quality": "high",
                           "num_images": 1, "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the staging template, filled>",
 "references": [
  {"file": "<place painting path>", "role": "the concept painting of <place>", "field": "image_urls"},
  {"file": "<character study path>", "role": "<character>'s character study", "field": "image_urls"}]}
```

## Check

Confirm the image serves its stated purpose, shows one readable action, and uses only the references required for that request.
