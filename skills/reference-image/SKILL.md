---
name: reference-image
description: Recreate one image faithfully in a chosen design and medium. Use when carrying its composition and visible details into a new render. Not for concept art from text or visual interpretations for derivative media.
---

# Reference image

This skill keeps what the source image shows and changes how it is designed and rendered.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- One image supplied by the user or chosen from the series brief. If it is missing, say so and stop.
- The series' style guide, which the user supplies or points to, unless the request names another design.
- [CG](../../docs/styles/medium/cg.md), unless the request names another finished medium. Use the skin and hair sections only when the image has characters.

## Method

Fill [the recreate template](templates/recreate-template.md) for the edit endpoint. Attach the source as the reference and name it by what it is; do not describe its contents again. Add the selected design and medium in their template slots.

## Endpoint

**Seedream 5.5 edit on fal.** Source: [the saved endpoint schema](endpoints/seedream-5.5-edit.openapi.json).

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; no negative or seed field.
- **Input:** `image_urls`, with one source image. The endpoint accepts up to 10.
- **Settings:** `image_size` uses the source image's dimensions; `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true. `sync_mode`, `watermark`, and `background` are omitted.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one spec with the source image under a role naming what it is, plus the design and medium used.

```json
{"production": "nano", "skill": "reference-image",
 "made_with": {"skills": ["reference-image"], "templates": ["reference-image/templates/recreate-template.md"], "design": "the series' style guide", "medium": "CG"},
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864},
                           "num_images": 1, "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the recreate template, filled>",
 "references": [{"file": "<source image path>", "role": "<what the image is>", "field": "image_urls"}]}
```

## Check

Compare the result with the source: keep its framing, pose, silhouettes, colours, light, and mood while applying only the requested design and medium.
