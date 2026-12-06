---
name: prop-reference
description: Write the request for a prop's reference sheet - several views of one prop in one image, so it stays consistent - built on one source image named by its exact path, with the rest of the prop described in words and no staging, with the house style guide from spumcake-originals, on Seedream 5.5. Use when the user asks for a prop, an object a character carries or uses, or a film's props. Not characters or places (character-reference, location-reference), and not board frames (line-art).
---

# Prop reference

A prop reference fixes an object that must look the same every time it appears. It uses the same technique as the character and location references: several views of one subject in one image. Every story has at least one; the owner, 2026-12-05: "if the story doesn't have at least ONE prop then its not worth telling."

One image is the source of truth, and the rest is described in words, as for locations. The owner, 2026-12-05: "The stills aren't references. They are TESTS. We are making the references now." Staging is never conveyed, since staging references are built later from the references.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The prop,** as the request names it.
- **The one source image,** named by its exact path: for a production's result, its request folder and iteration file, such as `src/prod_nano/interpret-artwork/request_2026-12-05T18-07-59Z/output/it_2026-12-05T18-08-31Z/interpret-artwork.png` in request-runner. A request that points at an image without its exact path is sent back to say which file.
- **What is known of the prop** from the other images and the concept artwork, described as what it is, never as staging: no one holding it, no action, no moment.
- **The look:** the house style guide, word for word, from spumcake-originals' style-guide skill, `/mnt/Hot/Source/src/media-team/src/spumcake-originals/skills/style-guide/SKILL.md`. A brief or a request's own style is not added.

## The request

One request per prop: [the sheet template](templates/sheet.md), filled as its "Filling it" says. Only the one source image is sent.

## Endpoint

**Seedream 5.5 edit on fal,** as the owner set for the references on 2026-12-05. Source: [endpoints/seedream-5.5-edit.openapi.json](endpoints/seedream-5.5-edit.openapi.json).
- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required. The schema has no negative and no seed.
- **Inputs:** `image_urls`, the one source image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`; `num_images` 1; `output_format` `"png"`; `enable_safety_checker` true; `price_per_request` 0.03.
- `returns`: `image`.

## The spec

The spec carries `purpose`, which request-runner records and shows in the report, so later requests can find it as an input.

```json
{"production": "nano", "skill": "prop-reference",
 "purpose": "Created as the prop reference for the keeper's only ember: several views of it in one sheet.",
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the sheet template, filled>",
 "references": [
  {"file": "interpret-artwork/request_2026-12-05T18-07-59Z/output/it_2026-12-05T18-08-31Z/interpret-artwork.png",
   "role": "the house-style still of the giving", "field": "image_urls"}]}
```
