# First image: the three-view sheet

Qwen-Image, text-to-image, `image_size` `{"width": 1664, "height": 928}`. No references: nothing yet shows the character, so the description goes in word for word.

The Jack Kennedy character-sheet prompt's shape. Its title is the prompt's heading in the reply, and is not sent:

```text
CHARACTER SHEET: {{name}}, {{outfit}}
```

## Prompt

```text
Character reference sheet — three views on a neutral grey studio background, arranged left to right:
[VIEW 1 — FULL BODY, FRONT, HEADLESS] The character's body and costume from the front, standing straight, arms held a little away from the sides, from the neck to the feet with no head, the costume shown as if worn. Show how {{costume}} sit, layer, and fit.
[VIEW 2 — FULL BODY, REAR] The same character from directly behind, in the same neutral pose, head to feet, with the back of the head and the back of every garment.{{rear_detail}}
[VIEW 3 — FRONT CLOSE-UP] The head and shoulders, straight on, in sharp focus on the face and its features.
Character: {{description}}
Style: {{style}}
Lighting & presentation: {{lighting}}
Constraints: The same character, proportions, and costume in all three views. No text, no watermarks, no extra figures, no background environment.
```

## Style words

Used only when no style guide is given, from the owner's working prompt of 2026-11-27:

- `{{style}}`: `pre-production CG character render. use smooth, sculpted forms.`
- `{{lighting}}`: `use soft, mostly neutral studio lighting with a subtle cool color bias.`

## Filling it

- `{{name}}`, `{{outfit}}`: the character's name, or "the character", and a few words for what they wear, for the title only.
- `{{costume}}`: the costume's main pieces, named as the description names them, such as `the raincoat, its hood, and the boots`.
- `{{rear_detail}}`: optional, one short sentence for anything only the back shows, such as ` The hood hangs down the back.`
- `{{description}}`: the user's description, word for word, with each wanted trait stated positively.
- `{{style}}`, `{{lighting}}`: the words after `Style:` and `Lighting & presentation:` in the style guide, so its two lines appear whole, word for word; with no guide, the style words.

## How it maps to the standalone prompt

- **Output:** the sheet line.
- **Subject and visible state:** the views and `Character:`.
- **Composition:** three views, left to right, on a grey background.
- **Stillness:** the same neutral pose in each view.
- **Style:** `Style:` and `Lighting & presentation:`.
- **Named asset bindings:** none, since no file is sent.
- **Constraints, and the success condition:** `Constraints:`, whose first sentence is the success condition.
