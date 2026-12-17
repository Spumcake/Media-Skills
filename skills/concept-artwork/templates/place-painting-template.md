# Place painting, GPT Image 2.6

The empty place repainted as a concept painting in a mood, the painting a staging places characters into. On GPT Image 2.6 Sunburst's edit endpoint, `openai/gpt-image-2.6/sunburst/edit` on fal, with one reference: the empty place's image.

Title, in the reply only: `CONCEPT: {{place}}, {{time}}`

## Prompt

The owner's approved night-mood prompts of 2026-11-11 in sections. The list of the place's own colours and the list of its objects are cut, under the owner's rule of 2026-11-27 against describing an image that is sent; every other word is theirs.

```text
Place painting: {{painting}}
Place: The {{place}} keeps its own colors, those of {{place_image}}, while the light and shadow are painted in {{light_palette}}.
Light: {{light_and_shadow}}
Composition: Everything in it is reduced to broad stylized shapes, emphasizing controlled directional light and cinematic stillness rather than fine detail.
Constraints: No text, labels, or borders.
```

## Filling it

- `{{place_image}}`: the empty place's image, named by what it is: a frame the owner chose from its flythrough, such as `the lighthouse room from the door`, or a liked image of the place in the brief. It is a finished, textured image: from a coloured form pass the painting kept its arbitrary colours, and from a texture pass it worked (2026-11-10). It is sent sharp, never blurred to cut detail (2026-11-11).
- `{{painting}}`: [painting's opening](../../../docs/styles/medium/painting.md#the-opening), showing ` reimagines the same empty {{place}} {{time}}`, in `{{colour_character}}` colours.
- `{{place}}`: the kind of place: `lighthouse room`. `{{time}}`: a few words: `late at night`.
- `{{colour_character}}`: one word or two: `muted`. Loud, saturated colour was rejected (2026-11-11).
- `{{light_palette}}`: the colours of the light and the shadow only: `cool white lamplight, deep blue shadow, and near-black`. The place's colours and the light's are kept in separate lists, so the light can be bold without repainting the place (2026-11-11).
- `{{light_and_shadow}}`: one sentence saying where the light falls, what shape it makes, and what falls into shadow, with what the mood changes in an object, such as which lamps are on: `A soft cool white light from the hanging lamp falls on the table and fades gently into a dim blue room; the stair and the window are dark but still readable.` Naming the light sources alone left the room evenly lit (2026-11-11).

## Words that stay out

Each was tried in this prompt and failed (2026-11-11 and 2026-11-12):
- **The painting's own words** are in [painting](../../../docs/styles/medium/painting.md#words-that-stay-out).
- the staging template's light rules, which made the painting more rendered, brighter, and flatter (2026-11-12).

The prompt stays short: add nothing unless a test shows it keeps the painting's simplicity.
