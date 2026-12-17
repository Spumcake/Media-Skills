# Ideation, GPT Image 2.6

From text alone, no references: one moment of the story, staged planimetrically and lit by layer, on GPT Image 2.6 Sunburst's text-to-image endpoint, `openai/gpt-image-2.6/sunburst/text-to-image` on fal. Seedream 5.5 has its own template, [the Seedream ideation prompt](ideation-seedream-template.md).

Title, in the reply only: `CONCEPT: {{moment}}, ideation`

## Prompt

The owner's approved prompt of 2026-11-16, word for word, in sections.

```text
Concept painting: {{painting}}
{{painting_section}}
Staging: The staging is planimetric: the camera faces the scene square-on through a long lens, and the scene is built in three flat layers parallel to the picture, like stage flats. The foreground is {{foreground}}, a dark framing shape. The middle ground is {{middle_ground}}. The background is {{background}}, flattened by {{atmosphere}}. Every object faces the camera with its most recognisable side, as a clear, simple silhouette; nothing recedes on a diagonal.
Action: {{action}}, each character a clear silhouette against the plainest area behind them, never looking at the camera. {{scale}} The characters are painted with the same brush size as everything else, so they have no more detail than the place.
Light: One light, {{light}}, shapes the picture. The light falls on the background, not on the middle ground: the background, {{lit_area}}, is the brightest layer of the picture. The whole middle ground, everything at the characters' distance from the camera, {{middle_objects}} alike, stands in shadow as one dark, low-value layer, almost a silhouette against the bright background, with clear rims of light along the edges that face the light, each a single brushed stroke, bright where it faces the light and fading away from it. The foreground is the darkest layer of all. A soft, {{ambient_colour}} ambient light keeps the shadowed layers readable without lifting them out of shadow. Every object casts a clear shadow away from the light, and the characters are edged with a clear rim light from it, a single brushed stroke along each edge that faces the light, bright where it faces the light and fading away from it, never a continuous outline, their insides in shadow, painted, not cel-shaded. {{second_light}}
Colour: The colours are {{world_palette}}, while the light and shadow are painted in {{light_palette}}.
Constraints: No text, no lettering, no logos, and no borders.
```

## Filling it

The examples are the approved lighthouse prompt.

- `{{moment}}`: a short name, for the title.
- `{{painting}}`: [painting's opening](../../../docs/styles/medium/painting.md#the-opening), showing `, a concept painting for an animated feature, shows {{premise}}`, in `muted` colours.
- `{{painting_section}}`: [painting's words for GPT Image 2.6](../../../docs/styles/medium/painting.md#the-painting-gpt-image-26).
- `{{premise}}`: the moment in a few words: `an old lighthouse keeper carrying a lantern up the rocks to a lighthouse at dusk`.
- `{{foreground}}`, `{{middle_ground}}`, `{{background}}`: the three layers by their objects, each front-on: `dark, sea-worn rocks along the bottom of the frame`; `a flat shelf of rock with the white lighthouse standing front-on and a small keeper's hut beside it`; `the grey-green sea and a low sky with distant headlands`. `{{atmosphere}}`: what flattens the background: `sea haze`.
- `{{action}}`: each character, in the user's or the brief's words where they describe them, then where they are in the middle ground, which way they face, what the hands do, and where the eyes go, in profile where it reads, as [the rules](../../../docs/rules.md#staging) says: `The keeper, a stooped old man in a yellow oilskin coat, walks in profile across the middle ground to the right, towards the lighthouse door, a lantern held out in his right hand, his eyes on the door`.
- `{{scale}}`: each character's size against the objects around them: `He is small against the lighthouse, no taller than its door.`
- `{{light}}`: the one light and where it is, behind or beyond the characters: `the setting sun, low behind the lighthouse on the left`. `{{lit_area}}`: the background where it falls: `the sunlit sea and sky`. `{{middle_objects}}`: everything at the characters' distance, characters and buildings together: `the keeper, the lighthouse, and the hut`. `{{ambient_colour}}`: `cool blue-violet`.
- `{{second_light}}`: a faint second light, or nothing: `The lighthouse's lamp, just lit, is a small, faint second light, much weaker than the sun.`
- `{{world_palette}}`: the things' own colours: `white-washed stone, slate-grey rock, a faded red door, a yellow oilskin, and a grey-green sea`. `{{light_palette}}`: the light's and the shadow's colours: `low golden sunlight and cool blue-violet shadow`.

## Why it reads this way

Each part was found by a round the owner judged, in the planimetric ideation benchmark:
- **Planimetric staging** held from the first round (2026-11-12). Its opposite, deep staging on diagonals, reads less clearly as a concept layout.
- **Light by layer, not by subject** (2026-11-12): asking for the characters in shadow left the buildings beside them lit, and a saturated coat resisted it; the whole middle ground in shadow against a bright background worked in all three premises.
- **The painting's own lines** are in [painting](../../../docs/styles/medium/painting.md#why-it-reads-this-way).

## Words that stay out

- `low detail`, the light source out of frame, and atmospheric perspective: the owner liked those pictures less (2026-11-12).
- **The painting's own words** are in [painting](../../../docs/styles/medium/painting.md#words-that-stay-out).

A change names only what is to change (2026-11-16).
