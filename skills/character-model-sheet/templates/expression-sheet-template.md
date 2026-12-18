# Expression sheet template

One template for the film's expression sheet and the animatic's: [which approach, and why](../SKILL.md#which-approach-and-why) says which a request needs, and "Filling it" says what each puts in its slots.

Settings:

```yaml
image_size: {{image_size}}
quality: high
```

## Prompt

Create a clean expression sheet for {{name}}, the {{kind}} in {{reference_name}}: the single source of truth for its faces.{{references_line}}{{style_sheet_line}}{{hold_look}}{{medium}}

{{page}}

**Header**

A thin strip across the top, with the title "Expression sheet" and the name "{{name}}".

**Panels**

{{panel_count}} panels in a grid of {{rows}} rows, read left to right, top to bottom. Each shows the head and shoulders at the same size, in a {{view}} view, with its label beneath:
{{expressions}}

{{acting}} The {{kept}} are identical in every panel, and exactly those of {{reference_name}}.

Nothing else: no background, props, or notes. One {{kind}} only, once per panel.

## Filling it

**For the film,** the slots are filled as [filling the templates](../SKILL.md#filling-the-templates) says, and:
- `{{medium}}`: empty; the look is the base reference's, and a style sheet's when the user sends one.
- `{{hold_look}}`: ` Do not switch to another rendering style.`
- `{{acting}}`: `In each panel only the face changes, with a slight tilt of the head and shoulders where the expression needs it.`
- `{{kept}}`: `{{identity_features}} and colours`.
- `{{image_size}}`: `{"width": 1536, "height": 1024}`.

**For the animatic,** the character drawn in [sketch](../../../docs/styles/sketch.md) from their concept painting:
- `{{name}}`, `{{kind}}`: "Otis", "tired diner cook", with no article; `{{them}}`, `{{their}}`, `{{they}}`, `{{is}}`: the character's pronouns.
- `{{reference_name}}`: `{{their}} concept painting`.
- `{{references_line}}`: ` Keep {{their}} build, face, and costume shapes from {{their}} concept painting`, then [sketch's words for taking a design](../../../docs/styles/sketch.md#taking-a-design), then `.`.
- `{{style_sheet_line}}`: empty.
- `{{hold_look}}`: empty, since the concept painting sent is not the sheet's look.
- `{{medium}}`: ` Draw it `, then [sketch's words](../../../docs/styles/sketch.md#the-words), then `{{colour_accents}}.`.
- `{{colour_accents}}`: a colour the acting needs, such as ", except a pink blush where an expression calls for it", or nothing.
- `{{page}}`: [sketch's page](../../../docs/styles/sketch.md#the-page).
- `{{panel_count}}`, `{{rows}}`: the performance's and the personality's panels together, such as `Eight` in `two`.
- `{{view}}`: `three-quarter`.
- `{{expressions}}`: one line per panel, the performance first, then the personality:
  - **the performance:** one expression per moment of the film, from the film's moments and the character's voice description from character-voice, each with its label in quotes, its strength in a few words, and, as opinionated as the face, the body language: which way the chest and shoulders face, how they sit, how the head turns and tilts against them, and where the eyes go on the page, as the shot that uses it needs: "\"the line\", his body in three-quarter view facing the left of the page, his shoulders hunched and leaning as if over a counter, his head turned further left, his eyes on the left edge of the page; speaking quietly, his mouth barely open, his face tired and calm". Every direction is named on the page, left or right, never "forward" or "to the side", which leave the model to choose: a panel whose body faced "forward" came out facing whichever way the model liked. A panel that turned only the head and eyes, the shoulders left square and neutral, carried no body language either. Each panel is drawn exactly as a keyframe will use it; a keyframe never corrects a panel in words.
  - **the personality:** three or four expressions of who the character is, from the series' brief or the film's moments, labelled the same way.
- `{{acting}}`: `In each panel the face, the head, the shoulders, and the chest act together, and the body language is as clear as the face.`
- `{{kept}}`: `build, face, and costume shapes`.
- `{{image_size}}`: `{"width": 1536, "height": 864}`.
