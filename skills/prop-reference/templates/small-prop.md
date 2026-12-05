# Small prop sheet

Step 2. The character's sheet or frame first, for the arm, the hand, and the look, then one or two images of the prop.

Title, in the reply only: `SMALL PROP SHEET: {{prop_name}}`

## Prompt

```text
Small prop reference sheet: one prop alone and in the hand that uses it, on a plain, flat background.
[THE PROP ALONE] {{prop_alone}}.
[IN THE HAND] Several small panels of the forearm and hand of the character in {{character_image}}, the same hand in every panel, using it: {{uses}}.
Prop: the prop {{prop_images}} {{show}}.
{{style}}
References: {{character_image}} gives the arm, the hand, and their look; {{prop_images}} {{give}} the prop's shape, parts, and colours.
Constraints: Only the arm and hand, never the rest of the character. No text or labels. The same prop in every panel, its shape, proportions, and colours unchanged, separate from the hand and everything it touches.
```

## Style words

Used only when no style guide is given, from the old small-prop sheet, so the prop separates clearly from the hand:

```text
Style: as a 3D model in the character's own style, captured in a viewport with solid shading and no textures, each part in its own plain, flat colour with no pattern or texture.
Lighting & presentation: lit flat and evenly.
```

## Filling it

- `{{prop_name}}`: the prop's name, for the title.
- `{{prop_alone}}`: the prop by itself in the ways it can lie, such as `laid out flat, and folded in quarters`.
- `{{character_image}}`: the character reference's role, such as `the keeper's front view`.
- `{{uses}}`: each way the story or the character uses it, such as `wiping a counter; folded over the wrist; wringing it out`. Never the hand's or the prop's look.
- `{{prop_images}}`, `{{show}}`, `{{give}}`: each prop image's role, joined with "and", and `shows`/`show`, `gives`/`give`.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, the style words above.
