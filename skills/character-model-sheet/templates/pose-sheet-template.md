# Pose sheet template

One template for the film's pose sheet and the animatic's, filled as the expression sheet template is.

Settings:

```yaml
aspect_ratio: "{{aspect_ratio}}"
quality: high
```

## Prompt

Create a clean pose sheet for {{name}}, the {{kind}} in {{reference_name}}: the single source of truth for how it moves and stands.{{references_line}}{{style_sheet_line}}{{hold_look}}{{medium}}

{{page}}

Header (a thin strip across the top): the title "Pose sheet" and the name "{{name}}".

Panels: {{panel_count}} panels in a grid of {{rows}} rows, read left to right, top to bottom. Each shows the whole {{kind}} at the same scale, {{ground}}, with its label beneath:
{{poses}}

{{acting}} The {{kept}} are identical in every panel, and exactly those of {{reference_name}}.

Nothing else: no background, props beyond those named in a pose, or notes. One {{kind}} only, once per panel.

## Filling it

**For the film,** the slots are filled as [filling the templates](../SKILL.md#filling-the-templates) says, and:
- `{{medium}}`: empty; the look is the base reference's, and a style sheet's when the user sends one.
- `{{hold_look}}`: ` Do not switch to another rendering style.`
- `{{ground}}`: `on a faint ground line`.
- `{{acting}}`: `Each pose is clear in silhouette and shows the {{kind}}'s personality: {{personality}}.`
- `{{kept}}`: `{{identity_features}}, proportions, {{form_word}}, and colours`.
- `{{aspect_ratio}}`: `3:2`.

**For the animatic,** drawn after the animatic expression sheet, which is sent after the concept painting and carries the line:
- `{{name}}`, `{{kind}}`, and the pronouns: as the expression sheet template's.
- `{{reference_name}}`: `{{their}} concept painting`.
- `{{references_line}}`: ` Keep {{their}} build, face, and costume from {{their}} concept painting, and {{their}} faces as {{their}} expression sheet draws them.`
- `{{style_sheet_line}}`: empty.
- `{{hold_look}}`: empty, since the concept painting sent is not the sheet's look.
- `{{medium}}`: ` Draw it `, then [sketch's words for matching the expression sheet](../../../docs/styles/medium/sketch.md#matching-a-sheet-already-drawn), then `.`.
- `{{page}}`: [sketch's page](../../../docs/styles/medium/sketch.md#the-page).
- `{{panel_count}}`, `{{rows}}`: `six` in `two`.
- `{{ground}}`: `with no ground but a short shadow line under the feet`.
- `{{poses}}`: one per moment of the film and of the character's personality, each with its label in quotes, its angle, and what the whole body and the face do, with no prop or furniture in it, and no two alike: "\"tired\", from the front three-quarter, slumped, his shoulders dropped, his arms hanging heavy, his head down, his eyes half closed".
- `{{acting}}`: `Each pose acts a different moment with the whole body, the weight, the shoulders, the spine, the hands, and the face together, each from a different angle, and no pose repeats another's pose, expression, or angle. {{They}} {{is}} alone in every panel, acting with nothing: no props and no furniture.`
- `{{kept}}`: `build, face, proportions, and costume`.
- `{{aspect_ratio}}`: `16:9`.

As the user set on 2026-11-12, an acting sheet never repeats a pose or a motion, and the character never touches a prop or the place: a sheet that drew each action from three angles, leaning on a counter, was rejected.
