# Level-of-detail sheet

Step 3. One reference: the prop's liked sheet.

Title, in the reply only: `LEVEL-OF-DETAIL SHEET: {{prop_name}}`

## Prompt

```text
Level-of-detail sheet: one prop four times side by side, left to right, resting on one shared ground line on {{background}}, as it would look at four distances from the camera.
[CLOSE] On the left, its full height fills almost the whole height of the sheet: {{close}}.
[MIDDLE DISTANCE] Half that height: {{middle}}.
[FAR] A quarter of that height: {{far}}.
[VERY FAR] An eighth of that height: {{very_far}}.
Prop: the {{prop}} in {{sheet}}, in the same view in all four.
{{style}}
References: {{sheet}} gives the prop's shape, parts, and colours.
Constraints: The whole sheet made with one and the same size of {{mark}}, so the further the prop is, the fewer {{mark}}s it is made of. The same colours, the same soft, even light, and the same view in all four. No labels, no text, and nothing else on the sheet.
```

## Filling it

- `{{prop_name}}`, `{{prop}}`: the prop's name, and what it is in a word or two, such as `lamp`; `{{sheet}}`: the reference's role, such as `the lamp's sheet`.
- `{{background}}`: a plain background of a value both the prop's lightest and darkest colours stand out against, such as `a plain mid-grey background`; a light prop on a light ground loses its silhouette at a distance.
- `{{mark}}`: the look's smallest mark, from the style guide or the sheet, such as `brushstroke`, `line`, or `cut paper shape`.
- `{{close}}`, `{{middle}}`, `{{far}}`, `{{very_far}}`: what each figure is made of, by the prop's own parts, never their look. Close, its parts and markings each read as their own simple marks, such as `the handle, the wick knob, and the rim each read as their own simple marks`; middle, its main parts as single shapes; far, its silhouette and main colours; very far, one shape.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, `Style: the look of {{sheet}}.`
