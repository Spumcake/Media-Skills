# Ideation, Seedream 5.5

From text alone, no references: one moment of the story, staged planimetrically and lit by layer, on Seedream 5.5's text-to-image endpoint, `bytedance/seedream/v5.5/text-to-image` on fal. GPT Image 2.6 has its own template, [the GPT Image ideation prompt](ideation-template.md).

Title, in the reply only: `CONCEPT: {{moment}}, ideation`

## Prompt

GPT's template, refined on Seedream 5.5 against the planimetric ideation benchmark on 2026-12-05 and kept by the owner: "This is fine for now". Filled with each premise's values, it gives back the last round's three prompts word for word: request-runner's `src/prod_skills/concept-artwork/request_2026-12-05T16-07-01Z`, `…T16-07-03Z` and `…T16-07-05Z`.

```text
Concept painting: {{painting}}
{{painting_section}}
Staging: The staging is planimetric: the camera faces the scene square-on through a long lens, and the scene is built in three flat layers parallel to the picture, like stage flats. The foreground is {{foreground}}, a dark framing shape and the most detailed layer, its detail kept within the objects named, with no objects added. The middle ground is {{middle_ground}}. The background is {{background}}, flattened by {{atmosphere}}. Every object faces the camera with its most recognisable side, as a clear, simple silhouette; nothing recedes on a diagonal, and every object in the middle ground is whole within the frame.
Action: {{action}}, each character a clear silhouette against the plainest area behind them, never looking at the camera. {{scale}} The characters are painted with the same brush size as everything else, so they have no more detail than the place.
Light: One light, {{light}}, shapes the picture. The light falls on the background, not on the middle ground: the background, {{lit_area}}, is the brightest layer of the picture. The whole middle ground, everything at the characters' distance from the camera, {{middle_objects}} alike, stands in shadow as one darker layer against the bright background, still showing its colours and detail, with clear rims of light along the edges that face the light, each a single brushed stroke, bright where it faces the light and fading away from it. The foreground is the darkest layer, still a mid-dark tone. The shadowed layers are painted in {{ambient_colour}}, mid-toned and readable, lit only by their rims, and the light stays on the background. Every object casts a clear shadow away from the light, and the characters are edged with a clear rim light from it, a single brushed stroke along each edge that faces the light, bright where it faces the light and fading away from it, never a continuous outline, their insides in shadow, painted, not cel-shaded. {{second_light}}
Colour: The palette is limited to the two colours of the light and the shadow, {{light_palette}}; the things' own colours, {{world_palette}}, show only as muted tints within them.
Constraints: No text, no lettering, no logos, and no borders.
```

## Filling it

The slots are those of [the ideation prompt on GPT Image 2.6](ideation-template.md), filled as its "Filling it" says, with the same examples, except `{{painting_section}}`, which is [painting's words for Seedream 5.5](../../../docs/styles/medium/painting.md#the-painting-seedream-55). `{{second_light}}` left empty takes the space before it too.

## Why it reads this way

Sent unchanged, GPT's template gave Seedream paintings the owner judged on 2026-12-05: "the only thing wrong with the seedream ones is the complexity of the color palette, and the light thats there blankets too much of the scene." Each change below was tested on all three premises, and all but the last answer one of the owner's verdicts that day:
- **The palette is the light's two colours,** the things' own colours only tints within them. Seedream painted each listed colour as its own patch.
- **The shadowed layers are mid-toned and lit only by their rims,** with no ambient light sentence, and the middle ground is "one darker layer… still showing its colours and detail". The owner: "the light thats there blankets too much of the scene", and later "The shading should never be so harsh with such high contrasts."
- **Every object in the middle ground whole within the frame,** added by the refinement itself: the lighthouse's top had been cut off.
- **The painting's own lines** are in [painting](../../../docs/styles/medium/painting.md#why-it-reads-this-way).

## Words that stay out

- The background as "only a few simple shapes": the lighthouse's headlands lost their shape (2026-12-05).
- **The painting's own words** are in [painting](../../../docs/styles/medium/painting.md#words-that-stay-out).
