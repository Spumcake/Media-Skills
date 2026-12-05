# Character sheet

Qwen-Image Edit 2511, `image_size` `{"width": 1584, "height": 1056}`. At most three references in `image_urls`: the frames and test renders that matter most, at least one of each.

The body is the owner's working prompt, from their character reference guide of 2026-11-27, line 30, in their words, "propostions" included. The only words added are the `References:` line, which names the files, and the `Constraints:` line, the success condition.

## Prompt, with a style guide

The owner's style words are left out, and the guide's two sections take their place.

```text
References: {{frames}} {{frames_are}} of the character's reference video, and {{renders}} {{renders_are}} of the character, for everything about the character.
create pre-production character render. three different full body poses and nine radically different facial expressions. preserve the exact original stylized propostions, silhouette, facial structure, hair outline, clothing shape, and accessory placement. background is white.
Style: {{style}}
Lighting & presentation: {{lighting}}
Constraints: One character, the same in all twelve panels. No extra figures, no background environment.
```

## Prompt, with no style guide

The owner's prompt as written, between the same two lines.

```text
References: {{frames}} {{frames_are}} of the character's reference video, and {{renders}} {{renders_are}} of the character, for everything about the character.
create pre-production CG character render. three different full body poses and nine radically different facial expressions. use smooth, sculpted forms. preserve the exact original stylized propostions, silhouette, facial structure, hair outline, clothing shape, and accessory placement. The forms have to make sense in 3D space and must seem like an actual 3D model. use soft, mostly neutral studio lighting with a subtle cool color bias. background is white. no shading on eyes. no aggressive post-processing, bloom, or effects. no isolated hair strands.
Constraints: One character, the same in all twelve panels. No extra figures, no background environment.
```

Its style words, left out when a guide is given: "CG", "use smooth, sculpted forms.", "The forms have to make sense in 3D space and must seem like an actual 3D model.", "use soft, mostly neutral studio lighting with a subtle cool color bias.", "no shading on eyes.", "no aggressive post-processing, bloom, or effects.", and "no isolated hair strands."

## Filling it

- `{{frames}}`: each frame's role, joined with commas and "and"; `{{frames_are}}`: `are frames`, or `is a frame` for one.
- `{{renders}}`: each test render's role, the same way; `{{renders_are}}`: `are test renders`, or `is a test render` for one.
- `{{style}}`, `{{lighting}}`: the words after `Style:` and `Lighting & presentation:` in the style guide, so its two lines appear whole, word for word.

Nothing else: the description, and anything the references show, stay out.

## How it maps to the standalone prompt

- **Named asset bindings:** `References:`.
- **Output, composition, and action:** the owner's first two sentences.
- **Subject and visible state:** the owner's "preserve" sentence, pointing at the references.
- **Style:** `Style:` and `Lighting & presentation:`, or the owner's own style words.
- **Constraints, and the success condition:** `Constraints:`.
