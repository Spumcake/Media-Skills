---
name: location-reference
description: Make a reference sheet that fixes a place's interior and exterior as one consistent location. Use when establishing or updating a production's location references. Not for character or prop references, or storyboard staging.
---

# Location reference

A location sheet gives later images one shared source for the place's layout, inside and out.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The place named in the request.
- The series' current source image, by its exact path. Use the source designated by the series workflow; a newer approved stitch replaces the source it supersedes. If the path is missing, ask which file to use and stop.
- Other images or concept art that clarify what the place is. Use these to describe the place, never to add people, action, or staging.
- Use the series' style guide, which the user supplies or points to. Do not substitute a style named in the brief or request.

## Method

Make one request for each place using [the location-sheet template](templates/location-sheet-template.md). Send only the current source image. Describe the remaining known features of the place in words, with no staging.

### Build a reference from flythrough frames

After [location-flythrough](../location-flythrough/SKILL.md), ask the user which frames to keep. Stitch the chosen frames unchanged, with interior views first and views farther away after them, three per row, scaled to the largest frame. This is a file operation, not a generation request.

```sh
python3 -c "import sys; from PIL import Image; ims=[Image.open(f).convert('RGB') for f in sys.argv[2:]]; w,h=max(i.size for i in ims); out=Image.new('RGB', (w*3, h*-(-len(ims)//3))); [out.paste(i.resize((w, h)), (k%3*w, k//3*h)) for k,i in enumerate(ims)]; out.save(sys.argv[1])" <stitched.png> <frame> ...
```

Save the stitch with a `stitch.json` that records each frame's exact path, what it shows, and the purpose of the combined image. Use the approved stitch as the location reference from then on. When one stitch covers connected places, replace only views a later flythrough shows again; keep the other approved views in their existing order.

## Styles

- **Design:** Put the series' style guide's `Style:` section in `{{design}}`. Do not substitute a design from the brief or request.
- **Medium:** Put [CG](../../docs/styles/medium/cg.md#the-block), or another finished medium named by the request or brief, in `{{medium}}`. A stitched reference keeps its source frames unchanged.

## Endpoint

**Seedream 5.5 edit on fal.** Source: [the saved endpoint schema](endpoints/seedream-5.5-edit.openapi.json).

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; no negative or seed field.
- **Input:** `image_urls`, containing the one source image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one spec with the source image under its descriptive role and a `purpose` naming the place and the reference it creates.

```json
{"production": "nano", "skill": "location-reference",
 "made_with": {"skills": ["location-reference"], "templates": ["location-reference/templates/location-sheet-template.md"], "design": "the series' style guide", "medium": "CG"},
 "purpose": "Location reference for <place>, showing its interior and exterior.",
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the location-sheet template, filled>",
 "references": [{"file": "<source image path>", "role": "<what the source image is>", "field": "image_urls"}]}
```

## Check

Confirm the sheet shows the requested place inside and out, uses only the current source image, and adds no staging.
