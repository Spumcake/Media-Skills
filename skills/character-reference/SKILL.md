---
name: character-reference
description: Make a character reference sheet, append pose and expression pages, or draw an animatic turnaround. Use when establishing or extending one character's visual reference. Not for locations, props, or storyboard frames.
---

# Character reference

A character reference gives later images a stable source for the character's identity, proportions, costume, and expression.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The character's description, used word for word, or a reference image identified by its exact path. If a path is missing, ask which file to use and stop.
- The series' style guide, which the user supplies or points to. Do not add a style line from the brief or the request.
- For an animatic turnaround, the character's concept painting and animatic expression sheet. If either is missing, say which and stop.
- For append mode, the existing reference and the user's chosen frames from [character-footage](../character-footage/SKILL.md), each by exact path.

## Method

### Make the film reference

Fill [the reference-sheet template](templates/reference-sheet-template.md). Use its animal-sheet mode for an animal; animals do not use append mode. With an image input, attach the image and name it by what it is instead of describing it again.

### Make the animatic turnaround

Fill [the turnaround template](templates/turnaround-template.md) for five neutral views. Send the character's concept painting first and the animatic expression sheet second; the turnaround takes its line from those references. Use the image-edit model and settings in [the model configuration](../character-model-sheet/models.json).

### Append poses and expressions

Use [the append-poses template](templates/append-poses-template.md) for three body poses, then [the append-expressions template](templates/append-expressions-template.md) for nine expressions. Make each as a separate request. Send the existing reference first, then the chosen footage frames, naming every input by what it is. Keep the reference's grey background and add no text. Never redraw the existing reference.

After both sheets are approved, stitch them below the unchanged reference at its width, poses first and expressions second:

```sh
python3 -c "import sys; from PIL import Image; ims=[Image.open(f).convert('RGB') for f in sys.argv[2:]]; w=ims[0].width; ims=[i.resize((w, round(i.height*w/i.width))) for i in ims]; out=Image.new('RGB', (w, sum(i.height for i in ims))); y=0
for i in ims: out.paste(i, (0, y)); y+=i.height
out.save(sys.argv[1])" <stitched.png> <reference> <poses> <expressions>
```

Save the combined image with a `stitch.json` listing each source path and the purpose of the image. Use the approved stitch as the character's reference from then on.

## Styles

- **Design:** The film reference uses the series' style guide's `Style:` section in `{{design}}`. The animatic turnaround takes its design from the concept painting.
- **Medium:** The film reference uses [CG](../../docs/styles/medium/cg.md#the-block) in `{{medium}}` and the close-up words in `{{surface}}`; another finished medium may be used when the request or brief names one. The turnaround uses [sketch](../../docs/styles/medium/sketch.md#matching-a-sheet-already-drawn). Append sheets keep the reference's look.

## Endpoint

**Seedream 5.5 edit on fal** for references with an image input. Source: [the saved endpoint schema](endpoints/seedream-5.5-edit.openapi.json).

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; no negative or seed field.
- **Input:** `image_urls`, containing the reference image.
- **Settings:** `image_size` `{"width": 1536, "height": 864}`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

A character described only in words uses `bytedance/seedream/v5.5/text-to-image` with the same settings. The turnaround uses the image-edit model and settings in [the model configuration](../character-model-sheet/models.json), not Seedream.

## Return

Return one spec per generated sheet, in plan order, with its filled template, exact input paths, and a descriptive role for each input. For append mode, return the stitched file and its `stitch.json` after the user approves both sheets.

```json
{"production": "nano", "skill": "character-reference",
 "made_with": {"skills": ["character-reference"], "templates": ["character-reference/templates/reference-sheet-template.md"], "design": "the series' style guide", "medium": "CG"},
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the reference-sheet template, filled>",
 "references": [{"file": "<source image path>", "role": "<what the image is>", "field": "image_urls"}]}
```

## Check

Confirm the reference keeps the character's identity and proportions. For append mode, verify the original reference is unchanged, the poses and expressions are separate sheets, and the stitch preserves their order and background.
