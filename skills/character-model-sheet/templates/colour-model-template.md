# Colour model

Settings:

```yaml
image_size: {"width": 1536, "height": 1024}
quality: high
```

## Prompt

Create a clean colour model for {{name}}, the {{kind}} in {{reference_name}}: the single source of truth for its exact colours.{{references_line}} Redraw it from the front and the back exactly as {{reference_name}} shows it, and do not change any colour.{{style_sheet_line}} Do not switch to another rendering style.

A wide landscape page on a plain white background, with small, legible labels.

**Header**

A thin strip across the top, with the title "Colour model" and the name "{{name}}"{{form_header}}.

**Views**

The whole {{kind}} from the front and the back, side by side at the same scale, in flat, even light with no cast shadows.

**Callouts**

A thin straight line from each coloured region to a small label outside the figure, giving the colour's name and value exactly as written here:
{{callouts}}

**Swatches**

A column down the right edge, with one square swatch per colour, in the same order, each labelled with its name and value.

Every label is written exactly as given, in capitals. Nothing else: no background, props, or notes. One {{kind}} only, in two views.
