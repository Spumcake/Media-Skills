# Mouth chart

Settings:

```yaml
image_size: {"width": 1536, "height": 1024}
quality: high
```

## Prompt

Create a clean mouth chart for {{name}}, the {{kind}} in {{reference_name}}: the mouth shapes its lip-sync is drawn from, each labelled by its sound.{{references_line}}{{style_sheet_line}} Do not switch to another rendering style.

{{page}}

**Header**

A thin strip across the top, with the title "Mouth chart", the name "{{name}}", and "{{view}} view".

**Panels**

{{panel_count}} panels in a grid of {{rows}} rows, read left to right, top to bottom. Each shows the same head at the same size and the same {{view}} angle, with a neutral expression, and its label in capitals beneath:
{{mouth_shapes}}

Only the mouth, jaw, teeth, and tongue change between panels. The head, eyes, brows, and everything else are identical in every panel. Each mouth is clearly different from the others, so no two can be mistaken.

Nothing else: no background, body, props, or notes. One head per panel.
