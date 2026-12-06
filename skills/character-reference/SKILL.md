---
name: character-reference
description: Write the request for a character's reference sheet by the YouTube creator's workflow the owner worked through with ChatGPT - three views on a neutral grey studio background (a headless full-body front for the costume, a full-body rear, and a front close-up) with the character's description or reference image, the house style guide from spumcake-originals, and clean studio lighting. Use when the user asks for a character's reference, character sheet, or reference sheet, or to append poses and expressions from a character's test footage to an existing reference. Not locations or props (location-reference, prop-reference), and not line art for boards (line-art).
---

# Character reference

A character's reference sheet shows one character three ways on a plain grey background, so every later image of them holds the same identity, proportions, and costume:
- the costume and body from the front, with no head;
- the whole character from behind;
- the face close up.

It is the YouTube creator's workflow that the owner worked through with ChatGPT. The four screenshots of it are in spumcake-originals' `.project/documents/references/jack-kennedy-workflow/`:
1. Claude is given the animation prompt engine;
2. it is given the character's description;
3. it writes the character sheet prompt;
4. the prompt is pasted into an image generator.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The character,** as the request gives them, in one of two ways:
  - **their description in words,** used word for word;
  - **a reference image, named by its exact path:** for a production's result, its request folder and iteration file, such as `src/prod_nano/interpret-artwork/request_2026-12-05T18-27-18Z/output/it_2026-12-05T18-27-51Z/interpret-artwork.png` in request-runner.

  A request that points at an image without its exact path is sent back to say which file.
- **The look:** the house style guide, word for word, from spumcake-originals' style-guide skill, `/mnt/Hot/Source/src/media-team/src/spumcake-originals/skills/style-guide/SKILL.md`, which is what it is for. A brief or a request's own style is not added.

## The request

One request: [the sheet template](templates/sheet.md), filled as its "Filling it" says. With a reference image, the image is sent and named by what it is; it is never described again. A character who is an animal takes [the animal sheet template](templates/animal-sheet.md) instead, and has no append mode; the owner, 2026-12-05, on the rider's horse: "It doesn't need character footage or expressions."

## Append mode

Once a character has test footage, from character-footage, their reference is appended, so it shows how they behave as well as how they look. The owner, 2026-12-05: "the character-reference skill should have an append mode, which appends character personality details unto an existing image." Each part is its own request, and the existing reference is never redrawn. The owner: "I would have wanted you to do three body poses as its own image, then the nine facial expressions as their own image - and then for you to stitch them together manually."

1. **Three body poses,** one request, from [part 1](templates/append-poses.md).
2. **Nine facial expressions,** one request, from [part 2](templates/append-expressions.md).
3. **The stitch,** a tool step, not a request. The existing reference goes on top, unchanged, then the poses, then the expressions, each scaled to the reference's width:

   ```sh
   python3 -c "import sys; from PIL import Image; ims=[Image.open(f).convert('RGB') for f in sys.argv[2:]]; w=ims[0].width; ims=[i.resize((w, round(i.height*w/i.width))) for i in ims]; out=Image.new('RGB', (w, sum(i.height for i in ims))); y=0
for i in ims: out.paste(i, (0, y)); y+=i.height
out.save(sys.argv[1])" <stitched.png> <reference> <poses> <expressions>
   ```

   It is saved in the production as `<task>/stitch_<UTC time>/`, with the stitched image and `stitch.json`, which lists each source by its exact path and says what the image is for. The stitched image is the character's reference from then on; the owner, 2026-12-05: "creating start frames using the new references we've built".

Both requests send the existing reference first, then the chosen frames, each named by its exact path, as every input is. Both parts sit on the reference's grey background, with no text. The owner, 2026-12-05, on the first keeper's: "I do not think the text is useful" and "the expressions should have the same gray background".

## Endpoint

**Seedream 5.5 on fal, for every character reference,** as the owner set on 2026-12-05: "All character references need to go through seedream 5.5". With a reference image, its edit endpoint: Source: [endpoints/seedream-5.5-edit.openapi.json](endpoints/seedream-5.5-edit.openapi.json).
- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required. The schema has no negative and no seed.
- **Inputs:** `image_urls`, the reference image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, for three views side by side; `num_images` 1; `output_format` `"png"`; `enable_safety_checker` true; `price_per_request` 0.03.
- `returns`: `image`.

A character given only in words, with no image to send, uses `bytedance/seedream/v5.5/text-to-image`, with the same settings.

## The spec

```json
{"production": "nano", "skill": "character-reference",
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864},
                           "num_images": 1, "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the sheet template, filled>",
 "references": [
  {"file": "interpret-artwork/request_2026-12-05T18-27-18Z/output/it_2026-12-05T18-27-51Z/interpret-artwork.png",
   "role": "the house-style still of the rider at the door", "field": "image_urls"}]}
```
