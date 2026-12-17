# Character study, GPT Image 2.6

A character's design repainted as one front concept painting, the reference every staging of the character takes. On GPT Image 2.6 Sunburst's edit endpoint, `openai/gpt-image-2.6/sunburst/edit` on fal, with the character's front view first, then the sheet of each prop it carries.

Title, in the reply only: `CONCEPT: {{character_name}}, character study`

## Prompt

The owner's approved prompt of 2026-11-11 in sections. Each image is named instead of numbered, and the list of the character's features is cut, both under the owner's rules of 2026-11-27; every other word is theirs.

```text
Character study: {{painting}}
References: {{keeps}}
Simplify: Simplify the character as a concept painter would: the silhouette into one bold, readable shape that exaggerates the build; the face into a few flat planes, with only a few simple marks for the eyes, brow, nose, and mouth; the hands into simple blocky shapes; the clothes into flat areas of color with only the largest folds, and no buttons, seams, stitching, hair strands, or wrinkles.
Composition: Every part of the character is reduced to broad stylized shapes, full body, standing in the same pose, alone on a plain light background in soft, even light, emphasizing {{pronoun}} silhouette rather than fine detail.
Constraints: No text, labels, logos, or borders.
```

## Filling it

- `{{character_name}}`: for the title.
- `{{painting}}`: [painting's opening](../../../docs/styles/medium/painting.md#the-opening), showing ` reimagines the character in {{front_view}}`, in `muted` colours.
- `{{front_view}}`: the image that shows the character whole from the front, named by what it is: the user's own drawing, such as `the owner's drawing of the keeper`, or, from character-reference, a frame of the reference video or a pose on the character sheet, such as `the front pose on the keeper's character sheet`. The three-view sheet's front view is headless, so it is not used.
- `{{keeps}}`: what the character keeps, and what a further image corrects, naming that image, never describing either: `He keeps his own build, face, and colors, with the lantern from the lantern's sheet in his right hand in place of the one in the front pose on the keeper's character sheet.` With no prop, `He keeps his own build, face, and colors.`
- `{{pronoun}}`: `his`, `her`, or `their`.

## Why it reads this way

- **Part by part:** asked only to reimagine the character, the model left it barely changed; the `Simplify:` sentence, the silhouette, the face, the hands, and the clothes each simplified, changed it enough (2026-11-11).
- **One front view:** several painted views of one character drift apart.
- **Soft, even light on a plain background:** the staging lights the character for its moment.
