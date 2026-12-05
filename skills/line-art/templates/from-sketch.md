# Frame from the owner's sketch

Step 3, from a sketch. In order: the sketch, then the place's layout drawing or view when the sketch draws the place, then each character's references, at most three in all. The endpoint has no structure input, so the prompt says the sketch is the structure.

Title, in the reply only: `{{KIND}}: {{shot_name}}, from the owner's sketch`

## Prompt

```text
{{a_kind}}: one shot, {{moment}}, a single panel in line, redrawn from {{sketch}}.
Shot: {{sketch}} is the structure: its composition kept exactly, every figure in the same place, at the same size, in the same pose, facing the same way, with the same framing and horizon.
Staging: {{who_is_who}}
Acting: {{expression}}
{{marks}}
Line: partially completed digital line art: the main forms in clean, confident, single lines in dark grey-black, with only here and there a light construction stroke still showing. No fills, no shading, no grey tones, and no colour, on a plain white page.
{{style}}
References: {{sketch}} gives the composition; {{their_refs}} {{give}} who each figure is, their build, face, and costume, never their colour or finish, and never move, add, or remove anything {{sketch}} shows{{place_take}}.
Constraints: Change only how it is drawn, and add nothing {{sketch}} does not have. No text, captions, numbers, or borders.{{guide_rule}} Laid over {{sketch}}, every figure matches it.
```

## Filling it

Never describe what the sketch shows: it carries the composition, and the references carry who each figure is. Where the sketch leaves something unclear, or disagrees with the request, ask; never invent it.

- `{{KIND}}`, `{{a_kind}}`, `{{moment}}`: as [the frame template](frame.md).
- `{{sketch}}`: the sketch's role, such as `the owner's sketch`.
- `{{who_is_who}}`: which figure is which character, by its place in the frame, such as `The figure on the stair is the keeper.`; never what the figure looks like.
- `{{expression}}`: each character's panel by its label in double quotes, when an expression sheet is sent; otherwise `As the sketch draws it.`
- `{{marks}}`: for a storyboard frame, `Marks: its arrows, redrawn as clean storyboard marks.`; for an animatic frame, `Marks: none; its arrows, grey tones, and storyboard marks are left out.`
- `{{their_refs}}`, `{{give}}`: each character reference's role, joined with commas and "and", and `gives` or `give`.
- `{{place_take}}`: when the place is sent, `; {{place}} gives {{touched}}, drawn as light grey outlines where {{sketch}} puts them`; otherwise empty.
- `{{style}}`, `{{guide_rule}}`: as [the frame template](frame.md).
