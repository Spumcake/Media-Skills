# Recreate, Seedream 5.5 edit

One image sent, recreated faithfully in the house style, on Seedream 5.5's edit endpoint.

Title, in the reply only: `REFERENCE: {{reference}}, recreated`

## Prompt

```text
Recreate {{reference}} faithfully, in the style and rendering below.
Fidelity: Treat the original design as locked geometry. Preserve the exact silhouettes, exaggerated proportions, facial construction, expressive features, poses, gestures and composition. Preserve the graphic appeal and visual clarity of the original illustration. Preserve the original color script, saturation, color relationships, value grouping and emotional atmosphere. Translate the reference's lighting into identifiable, spatially coherent sources.
{{design}}
{{medium}}
Constraints: No text, no lettering, no logos, and no borders.
```

## Filling it

- `{{reference}}`: the image sent, named by what it is, such as `the owner's drawing of the keeper` or `the concept painting of the giving`. It is never described: the image shows it.
- `{{design}}`: the design, the series' style guide unless the request names another.
- `{{medium}}`: the medium's block, [CG's](../../../docs/styles/medium/cg.md#the-block) unless the request names another, with only the sections that apply.

## Why it reads this way

The `Fidelity:` sentences are the owner's, from the "Shape language and stylization", "Color and tone", and "Lighting" sections of their ChatGPT prompt: the sentences that only make sense when an image is sent. The opening adapts the owner's first sentence, "Recreate the reference as a high-fidelity stylized CG feature-film still…", whose second half opens the rendering. Only the first line and the section label are new.

Its first test, on 2026-12-05, ran on GPT Image 2.6 before the owner said the prompt was written for Seedream 5.5; it is untested on Seedream.
