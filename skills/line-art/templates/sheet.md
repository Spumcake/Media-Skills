# Line expression or acting sheet

Step 2. One to three references: the character's sheet, frames, or line sheet.

Title, in the reply only: `LINE {{SHEET_KIND}}: {{name}}`

## Prompt

```text
Line {{sheet_kind}}: {{layout}} of one character on a plain white page, each with a small handwritten label beneath it.
{{panels}}
Character: the character in {{refs}}, simplified to what a board artist draws quickly.
Line: partially completed digital line art: the main forms in clean, confident, single lines in dark grey-black, with only here and there a light construction stroke still showing. No fills, no shading, no grey tones, and no colour. The whole page drawn with one and the same pen width.
{{style}}
References: {{refs}} {{give}} the character's build, face, and costume, never colour or finish.
Constraints: {{rule}} No text but the labels.{{guide_rule}} The same character in every drawing, each drawn exactly as a frame will use it.
```

## The sheets

| `{{sheet_kind}}` | `{{layout}}` | `{{rule}}` |
|---|---|---|
| `expression sheet` | `a grid of {{count}} head-and-shoulders drawings at the same size, in a three-quarter view` | `In each, the face, the head, the shoulders, and the chest act together, and the body language is as clear as the face. No background and no props.` |
| `acting sheet` | `{{count}} full-body drawings, spread loosely across the page, each acting a different moment with the whole body and the face together, each from a different angle` | `No drawing repeats another's pose, expression, or angle. The character is alone in every drawing, acting with nothing: no props, no furniture, no ground beyond a short line under the feet, and no background.` |

As the owner set on 2026-11-12, an acting sheet never repeats a pose or a motion, and the character never touches a prop or the place: a sheet that drew each action from three angles, leaning on a counter, was rejected.

## Filling it

- `{{SHEET_KIND}}`, `{{name}}`: the sheet's kind in capitals and the character's name, for the title.
- `{{count}}`: such as `eight, in two rows of four`, or `six`.
- `{{panels}}`: one line per look or moment the frames need, its label in double quotes in brackets, then its strength in a few words and the body language, as opinionated as the face: which way the chest and shoulders face on the page, how the head turns against them, and where the eyes go. Such as `["the climb"] his body in three-quarter view facing the right of the page, his head tilted up, his eyes on the top right corner, his mouth closed, his face calm.` Every direction is the page's left or right, worked out for the frame's camera, never "forward" or "to the side", and never the character's own left or right: a panel that faced "forward" faced whichever way the model liked (2026-11-12).
- `{{refs}}`, `{{give}}`: each reference's role, joined with commas and "and", such as `the keeper's character sheet`, and `gives` or `give`.
- `{{style}}`, `{{guide_rule}}`: as [the frame template](frame.md).
