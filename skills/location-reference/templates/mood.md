# Mood or time of day

Step 3. One reference: the place's texture pass, or its main view when there is no pass.

Title, in the reply only: `LOCATION: {{place_name}}, {{time}}`

## Prompt

```text
Location reference: {{place_image}} repainted as the same empty {{place}} {{time}}, one image of the same shape.
Place: the {{place}} in {{place_image}}, with its layout, objects, camera, and own colours.
Light: {{light_palette}}. {{light_and_shadow}}
{{style}}
References: {{place_image}} gives the layout, the objects, the camera, and the colours, kept exactly.
Constraints: Only the light changes. Add nothing, and move nothing. No text, labels, or borders. The same place, read at once as {{time}}.
```

## Style words

Used only when no style guide is given: the owner's tuning of 2026-11-11 against their reference of feature-animation concept art, split into the two sections.

```text
Style: A bold, ultra-minimalist painting in a loose gouache technique, through stylized shapes, dry-brush strokes, and layered {{colour_character}} complementary colors. Everything reduced to broad stylized shapes rather than fine detail.
Lighting & presentation: Big simple shapes of light and shadow, controlled directional light, and cinematic stillness.
```

## Filling it

- `{{place_image}}`: the reference's role, such as `the lighthouse room's texture pass`.
- `{{place}}`: the kind of place, such as `lighthouse room`.
- `{{time}}`: a few words, such as `at dusk`.
- `{{light_palette}}`: the colours of the light and the shadow only, such as `cool white lamplight, cold blue moonlight, and deep blue shadow`. The place's own colours and objects are never named: the reference shows them.
- `{{light_and_shadow}}`: one sentence saying where the light falls, what shape it makes, and what falls into shadow, such as `Most of the room sinks into deep blue shadow; a single pool of lamplight falls on the table, and moonlight lays pale window shapes across the floor.` Naming the light sources alone left the room evenly lit; describing the shadow is what made the light shape the picture (2026-11-11). What the mood changes in an object, such as which lamps are on, goes here too.
- `{{colour_character}}`: one word or two, such as `muted`; loud, saturated colour was rejected.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, the style words above.

## Words that stay out

Each was tried in this prompt and failed (2026-11-11 and 2026-11-12):
- `impasto oil` and `visible paint ridges`, which made every model paint thick oil;
- `digital painting`, which confused the model;
- any length of brush stroke, long or short, which the model exaggerates;
- `grain`;
- `volumetric haze` and `atmospheric depth`, which filled the room with fog;
- `volumetric light beams`, which looked wrong;
- a block of lighting lines, such as key, rim, and lifted shadows, which made the model render every form.

Add nothing else unless a test shows it keeps the prompt's simplicity.
