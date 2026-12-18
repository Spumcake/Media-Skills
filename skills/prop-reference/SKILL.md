---
name: prop-reference
description: Make a reference sheet that keeps one prop consistent across later images. Use when establishing a prop's shape and parts for a production. Not for characters, locations, or storyboard staging.
---

# Prop reference

A prop sheet gives later images one stable source for the object's shape, parts, and markings.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The prop named in the request.
- One source image, identified by its exact path. If the path is missing, ask which file to use and stop.
- Any other images or concept art that clarify what the prop is. Use them only to understand the object; do not describe staging.

## Method

Make one request from [the prop-sheet template](templates/prop-sheet-template.md), sending only the source image. Add the series' style guide, which the user supplies or points to, in `{{brief}}` and [feature CG](../../docs/styles/feature-cg.md#the-block) in `{{medium}}`, unless the request or series brief names another finished medium.

The sheet shows several views of the same prop. It describes the object, not who holds it or what is happening around it.

## Endpoint

**Seedream 5.5 edit on fal.** Source: [the saved endpoint schema](../../docs/endpoints/seedream-5.5-edit.openapi.json).

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; the schema has no negative or seed.
- **Input:** `image_urls`, containing the one source image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) with the filled template and the source image under its descriptive role. Include a `purpose` naming the prop and what the sheet establishes.

## Check

Confirm every view shows the same prop, only the source image is attached, and the prompt adds no staging.
