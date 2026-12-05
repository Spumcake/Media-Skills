# Neutral pass

Step 2. One reference: the main view, or a liked view of the place.

Title, in the reply only: `LOCATION: {{place_name}}, {{pass}}`

## Prompt

```text
Location reference: the {{pass}} of {{view}}, one image of the same shape.
Place: the place in {{view}}, with the same objects, shapes, and camera.
Pass: {{pass_words}}.
{{style}}
References: {{view}} gives every object, every shape, and the camera, kept exactly.
Constraints: No mood, no time of day, and no reflections. Change nothing else, and add nothing. No text, labels, or borders.{{guide_rule}} Every object where {{view}} has it, {{success}}.
```

## The passes

| `{{pass}}` | `{{pass_words}}` | `{{success}}` |
|---|---|---|
| `grey form pass` | `as a 3D scene in a viewport with solid shading and no textures, every surface plain matte grey, lit flat and evenly` | `its shapes alone` |
| `coloured form pass` | `as a 3D scene in a viewport with solid shading and no textures, each object in its own plain, flat colour{{part_colours}}, with no pattern or texture, lit flat and evenly` | `each told apart by its colour` |
| `texture pass` | `as a 3D scene in a viewport's material preview, with the same colours and surface textures, lit by a neutral, even light` | `its surfaces plain to read` |

The `Pass:` line is the pass's own presentation, not a style: it stays when a style guide is given.

## Filling it

- `{{view}}`: the reference's role, such as `the lighthouse room's main view`.
- `{{part_colours}}`: the place's colours, chosen once and named the same in every view's coloured form pass, such as `: the stair blue, the table red, the floor beige`. Each object takes one colour, even where it has a stripe or a pattern, so it separates from what it touches.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, empty.
- `{{guide_rule}}`: with a style guide, ` Take only the shapes and edges of the Style above; the pass replaces its colours, surfaces, and lighting.`; with none, empty.
