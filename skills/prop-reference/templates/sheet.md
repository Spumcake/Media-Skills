# Prop sheet

Step 1. From a description, no references. From images, the prop's images first, then its character's, at most three.

Title, in the reply only: `PROP SHEET: {{prop_name}}`

## Prompt, from a description

```text
Prop reference sheet: four views and {{count}} close-ups of one prop on a plain white background, arranged left to right at one consistent scale.
[FRONT VIEW] The whole prop seen straight from the front.
[THREE-QUARTER VIEW] The whole prop from the front three-quarter.
[SIDE VIEW] The whole prop from the side.
[BACK VIEW] The whole prop from behind.
[CLOSE-UPS] The parts that must stay the same: {{details}}.
Prop: {{description}}
{{style}}
Constraints: Each view resting on a common faint ground line, with space between them. No text, labels, colour swatches, other objects, or scenery. One prop, the same shape, proportions, colours, and materials in every panel.
```

## Prompt, from images

```text
Prop reference sheet: four views and {{count}} close-ups of one prop on a plain white background, arranged left to right at one consistent scale.
[FRONT VIEW] The whole prop seen straight from the front.
[THREE-QUARTER VIEW] The whole prop from the front three-quarter.
[SIDE VIEW] The whole prop from the side.
[BACK VIEW] The whole prop from behind.
[CLOSE-UPS] The parts that must stay the same: {{details}}.{{use_view}}
Prop: the prop {{prop_images}} {{show}}.
{{style}}
References: {{bindings}}
Constraints: Each view resting on a common faint ground line, with space between them. No text, labels, colour swatches, other objects, or scenery. One prop, the same shape, proportions, colours, and materials in every panel.
```

## Style words

Used only when no style guide is given: the owner's working prompt of 2026-11-27, with a prop in place of a character.

```text
Style: pre-production CG prop render. use smooth, sculpted forms.
Lighting & presentation: soft, mostly neutral studio lighting with a subtle cool color bias. Orthographic views, lit evenly.
```

From images, when one of them shows the look, `Style: the look of {{look_ref}}.` replaces them.

## Filling it

- `{{prop_name}}`: the prop's name, for the title.
- `{{description}}`: the user's description of the prop, word for word, with each wanted trait stated positively. Only while nothing attached shows the prop.
- `{{count}}`, `{{details}}`: two to four, and the parts by name only, such as `the handle, the wick knob, and the base`; never their look. A flat prop takes the views it has, such as `[FROM ABOVE]` and `[SIDE VIEW]`.
- `{{prop_images}}`, `{{show}}`: each image's role, joined with commas and "and", such as `the owner's drawing of the lamp`, and `shows` or `show`.
- `{{use_view}}`: when the character's sheet or frame is sent, a new line, `[IN USE] One small panel of the character in {{character_image}} {{use}}, so the prop's size against them is clear.`, such as `carrying it by its handle`; otherwise empty.
- `{{bindings}}`: each image by its role and what to take from it, such as `the owner's drawing of the lamp gives its shape, parts, and colours; the keeper's front view gives the character in the panel in use, for the prop's size.`
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, the style words above.
