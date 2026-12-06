---
name: location-reference
description: Write the request for a place's location reference sheet - several views of one place in one image, its exterior and its interior together, so it stays spatially consistent - built on the series' one source image, named by its exact path, with the rest of the place described in words and no staging, with the house style guide from spumcake-originals, on Seedream 5.5. Use when the user asks for a location, a set, a place's reference, or a film's locations, or to stitch a place's flythrough frames into a more consistent reference. Not characters or props (character-reference, prop-reference), and not board frames (line-art).
---

# Location reference

A location reference fixes a place, so every later image of it is the same place: the same doors, windows, walls, and objects in the same spots, inside and out. The owner, 2026-12-05: "A location reference has to have multiple views, showing the interior and exterior within the same image, so it is spatially consistent."

One image is the single source of truth for every location; the rest of each place is described in words. The owner, 2026-12-05: "You're treating the stills as canonical, which they aren't. The only things that are canonical are the references. The stills aren't references. They are TESTS. We are making the references now. My advice to you is to start with just ONE image - this one, and let it be the single source of truth for every location - and describe the rest of the locations necessary using semantics of what you know about the world based on what you can learn from the other images and concept artwork, but do NOT convey staging information because we will need to build new staging references based on whatever location reference is made."

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The place,** as the request names it.
- **The one source image,** the same for every location of the series, named by its exact path: for a production's result, its request folder and iteration file, such as `src/prod_nano/interpret-artwork/request_2026-12-05T18-27-18Z/output/it_2026-12-05T18-27-51Z/interpret-artwork.png` in request-runner. A request that points at an image without its exact path is sent back to say which file. Once a place has a reference stitched from its flythrough, that stitch is the one source image for every other location; the owner, 2026-12-05: "The village needs to be constructed from the new reference." An older sheet is never sent once it is replaced.
- **What is known of each place** from the other images and the concept artwork, described as what the place is, never as staging: no one in it, no action, no moment.
- **The look:** the house style guide, word for word, from spumcake-originals' style-guide skill, `/mnt/Hot/Source/src/media-team/src/spumcake-originals/skills/style-guide/SKILL.md`. A brief or a request's own style is not added.

## The request

One request per location: [the sheet template](templates/sheet.md), filled as its "Filling it" says. Only the one source image is sent.

## From the flythrough

Once a place has a flythrough, from location-flythrough, the frames the owner chooses from it become a more consistent reference. The owner, 2026-12-05: "find a way to stitch together the final zip file (location) such that it provides a better more consistent location reference." The frames come from one continuous shot, so they already agree with each other; no model redraws them, so nothing drifts. This is a tool step, not a request. The frames are stitched as they are, three to a row, at the largest frame's size, from the inside out: the inside first, then each view further away. The owner, 2026-12-05: "Place the interior images at the top, starting from interior to further away - that way I feel it reads better."

```sh
python3 -c "import sys; from PIL import Image; ims=[Image.open(f).convert('RGB') for f in sys.argv[2:]]; w,h=max(i.size for i in ims); out=Image.new('RGB', (w*3, h*-(-len(ims)//3))); [out.paste(i.resize((w, h)), (k%3*w, k//3*h)) for k,i in enumerate(ims)]; out.save(sys.argv[1])" <stitched.png> <frame> ...
```

It is saved in the production as `location-reference/stitch_<UTC time>/`, with the stitched image and `stitch.json`, which lists each frame by its exact path and what it shows, and says what the image is for. The stitched image is the place's reference from then on. Places that join, such as a hall and the village below it, share one stitched reference: a later flythrough's frames replace the views they show again, and the earlier frames are kept for the rest, in the same order. The owner, 2026-12-05, on the hall and the village: "we keep the bottom three images from the initial reference, and we use the new images for the exterior and village shots."

## Endpoint

**Seedream 5.5 edit on fal,** as the owner set for the location references on 2026-12-05: "run those in seedream 5.5". Source: [endpoints/seedream-5.5-edit.openapi.json](endpoints/seedream-5.5-edit.openapi.json).
- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required. The schema has no negative and no seed.
- **Inputs:** `image_urls`, the one source image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`; `num_images` 1; `output_format` `"png"`; `enable_safety_checker` true; `price_per_request` 0.03.
- `returns`: `image`.

## The spec

The spec carries `purpose`: what the sheet is for. request-runner records it and shows it in the report, so later requests can find it as an input.

```json
{"production": "nano", "skill": "location-reference",
 "purpose": "Created as the location reference for the keeper's hall: its exterior and interior in one sheet.",
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the sheet template, filled>",
 "references": [
  {"file": "interpret-artwork/request_2026-12-05T18-27-12Z/output/it_2026-12-05T18-27-45Z/interpret-artwork.png",
   "role": "the house-style still of the dark valley", "field": "image_urls"}]}
```
