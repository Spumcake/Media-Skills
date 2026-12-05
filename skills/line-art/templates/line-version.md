# Line version of an existing image

Steps 1 and 2, and any liked frame or render. One reference: the image.

Title, in the reply only: `LINE VERSION: {{image}}`

## Prompt

```text
Line version: {{image}} redrawn as line art, one image of the same shape.
Subject: {{what_stays}}, exactly as {{image}} has it. {{keep}}
Line: partially completed digital line art: the main forms in clean, confident, single lines in {{ink}}, with only here and there a light construction stroke still showing. No fills, no shading, no grey tones, and no colour, on a plain white page.{{pen}}
{{style}}
References: {{image}} gives everything kept, where it is.
Constraints: Change only how it is drawn, and add nothing. No text, captions, numbers, or borders{{labels}}.{{guide_rule}} Laid over {{image}}, every kept line matches it.
```

## Its uses

| Use | `{{what_stays}}` | `{{keep}}` | `{{ink}}` | `{{pen}}` |
|---|---|---|---|---|
| A place's layout drawing, from its view | `the camera, the perspective, and where each kept form sits` | `Only what the characters touch or look at: {{kept}}, each as a simple outline floating on the white page. Everything else left out, the walls, the floor, and the ceiling too: {{left_out}}. No figures and no grid.` | `light grey` | empty |
| A liked frame or render | `every figure, in the same place, at the same size, in the same pose, facing the same way, with the same framing` | `Every figure and what they hold or wear{{place_kept}}.` | `dark grey-black` | empty |
| A character's sheet | `every panel and every figure in it, at the same size and pose` | empty | `dark grey-black` | ` The whole page drawn with one and the same pen width, so a smaller figure has fewer lines, never thinner ones.` |

## Filling it

- `{{image}}`: the reference's role, such as `the lighthouse room's main view` or `the keeper's character sheet`.
- `{{kept}}`: by part, only what the characters touch or look at, such as `the stair, its rail, and the window`. A door a character speaks to is kept.
- `{{left_out}}`: the place's other parts, by name, so the model drops them, such as `the table, the stool, and the shelves`; names only, never their look.
- `{{place_kept}}`: `, and, of the place, only {{touched}}, as light grey outlines`, or `, and nothing of the place`.
- `{{labels}}`: `, except its labels` for a sheet whose panels carry them; otherwise empty.
- `{{style}}`, `{{guide_rule}}`: as [the frame template](frame.md).
