# Reference sheet template

## The reference sheet

The YouTube creator's character reference sheet prompt, which the owner worked through with ChatGPT: three views of one character on a neutral grey studio background. Its words are kept, and only its slots change. Its style, which named a studio, is the series' style guide instead.

Title, in the reply only, not sent:

```text
CHARACTER SHEET: {{name}}, {{outfit}}
```

### Prompt

```text
Character reference sheet — three views on a neutral grey studio background, arranged left to right:
[VIEW 1 — FULL BODY, FRONT, HEADLESS] Full-body front-facing view of this character's costume and body, standing straight-on, arms slightly away from the sides. Full body visible from neck to feet — no head, the costume shown as if worn on an invisible/absent head. Focus on how {{costume}} sit, layer and fit.
[VIEW 2 — FULL BODY, REAR] Full-body rear view of the same character, directly from behind, standing in the same neutral pose. Full body visible head to feet, including the back of the head, and the rear of every garment.{{rear_detail}}
[VIEW 3 — FRONT CLOSE-UP] Head-and-shoulders extreme close-up, straight-on front view. Sharp, detailed focus on facial features, expression range and {{surface}}.
Character: {{character}}
{{design}}
{{medium}}
Lighting & presentation: Clean, even studio lighting — soft key light from the upper left, gentle fill from the right. Consistent character identity, proportions, and costume details across all three views. Even, neutral grey seamless backdrop.
Constraints: No text, no watermarks, no extra figures, no background environment.
```

### Filling it

- `{{name}}`, `{{outfit}}`: for the title only. The character's name, and a few words for what they wear.
- `{{design}}`: the series' style guide's `Style:` section, word for word, from the style guide the user supplies or points to. Nothing else about the look is written: not a style from the brief, the request, or the creator's prompt.
- `{{medium}}`: [CG's block](../../../docs/styles/medium/cg.md#the-block), as [CG](../../../docs/styles/medium/cg.md#in-a-reference-sheet) says for a reference sheet; or the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/medium/2d-animation.md#the-block).
- `{{surface}}`: [CG's words for the close-up](../../../docs/styles/medium/cg.md#a-reference-sheets-close-up), or those of the medium in `{{medium}}`, such as [2D animation's](../../../docs/styles/medium/2d-animation.md#a-reference-sheets-close-up).
- `{{costume}}`: the costume's main pieces, such as `the long dress and the shawl`.
- `{{rear_detail}}`: optional, one short sentence for anything only the back shows, such as ` The braid hangs down the back.`
- `{{character}}`, by what the request gives:
  - **The character's description in words:** the description, word for word.
  - **A reference image, named by its exact path in the request:** the character as that image shows them, named by what the image is and where in it they are, such as `the keeper, the woman on the left in the house-style still of the rider at the door, as that image shows her.` Nothing the image shows is described again.

## An animal's reference sheet

For a character who is an animal, such as a horse: the character sheet's views are a person's, a headless costume view and a face close-up, so an animal takes the technique the owner set for every reference instead, several views of one subject in one image, with the character sheet's background, lighting, and constraints.

### Prompt

```text
Character reference sheet — multiple views of one animal within the same image, on a neutral grey studio background, so the animal is consistent across every view.
Character: {{character}} No one is on it.
{{design}}
{{medium}}
Lighting & presentation: Clean, even studio lighting — soft key light from the upper left, gentle fill from the right. Consistent identity, proportions, and tack across all views. Even, neutral grey seamless backdrop.
Constraints: No text, no watermarks, no extra figures, no background environment.
```

### Filling it

- `{{character}}`, `{{design}}`, `{{medium}}`: as [the character sheet](#the-reference-sheet) fills them, such as `the pale horse, the horse on the right behind the rider in the house-style still of the rider at the door, as that image shows it.`

### What is kept

The full-body views alone, both sides, the front, and the rear; the close-ups and any cut-off view are cropped away, a tool step saved as `character-reference/crop_<UTC time>/` with `crop.json`, which names the sheet by its exact path and the box kept. The owner, 2026-12-05, cropping the horse's sheet to those four views: "This is about all we need for the horse."
