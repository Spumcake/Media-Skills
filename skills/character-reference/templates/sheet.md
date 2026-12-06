# Character reference sheet

The YouTube creator's character reference sheet prompt, which the owner worked through with ChatGPT: three views of one character on a neutral grey studio background. Its words are kept, and only its slots change. Its style, which named a studio, is the house style guide instead.

Title, in the reply only, not sent:

```text
CHARACTER SHEET: {{name}}, {{outfit}}
```

## Prompt

```text
Character reference sheet — three views on a neutral grey studio background, arranged left to right:
[VIEW 1 — FULL BODY, FRONT, HEADLESS] Full-body front-facing view of this character's costume and body, standing straight-on, arms slightly away from the sides. Full body visible from neck to feet — no head, the costume shown as if worn on an invisible/absent head. Focus on how {{costume}} sit, layer and fit.
[VIEW 2 — FULL BODY, REAR] Full-body rear view of the same character, directly from behind, standing in the same neutral pose. Full body visible head to feet, including the back of the head, and the rear of every garment.{{rear_detail}}
[VIEW 3 — FRONT CLOSE-UP] Head-and-shoulders extreme close-up, straight-on front view. Sharp, detailed focus on facial features, expression range and soft subsurface skin with fine stylised texture.
Character: {{character}}
{{style}}
Lighting & presentation: Clean, even studio lighting — soft key light from the upper left, gentle fill from the right. Consistent character identity, proportions, and costume details across all three views. Even, neutral grey seamless backdrop.
Constraints: No text, no watermarks, no extra figures, no background environment.
```

## Filling it

- `{{name}}`, `{{outfit}}`: for the title only. The character's name, and a few words for what they wear.
- `{{style}}`: the house style guide's `Style:` section, word for word, from spumcake-originals' style-guide skill, `/mnt/Hot/Source/src/media-team/src/spumcake-originals/skills/style-guide/SKILL.md`. Nothing else about the look is written: not a style from the brief, the request, or the creator's prompt.
- `{{costume}}`: the costume's main pieces, such as `the long dress and the shawl`.
- `{{rear_detail}}`: optional, one short sentence for anything only the back shows, such as ` The braid hangs down the back.`
- `{{character}}`, by what the request gives:
  - **The character's description in words:** the description, word for word.
  - **A reference image, named by its exact path in the request:** the character as that image shows them, named by what the image is and where in it they are, such as `the keeper, the woman on the left in the house-style still of the rider at the door, as that image shows her.` Nothing the image shows is described again.
