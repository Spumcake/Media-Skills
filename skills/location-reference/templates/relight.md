# Relight

Step 4. One reference: a liked image of the place.

Title, in the reply only: `LOCATION: {{place_name}}, relit for {{mood}}`

## Prompt

```text
Location reference: {{image}} relit for {{mood}}, one image of the same shape.
Place: the place in {{image}}, everything kept exactly: its size and shape, the camera, the framing, the horizon, the layout, every object, every material, and the clear floor where figures will stand.
Light: {{light}}
{{style}}
References: {{image}} gives everything but the light.
Constraints: Change only the light. No figures, text, labels, logos, or borders. This image and {{image}} cut together, matching in everything but the light.
```

## Filling it

- `{{image}}`: the reference's role, such as `the lighthouse room at dusk`.
- `{{mood}}`: a few words, such as `night, the lamp lit`.
- `{{light}}`: the light's colours, where it falls, and what falls into shadow, as the mood template's `{{light_and_shadow}}` is written. Never the image's objects or colours.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, `Style: the same finished look as {{image}}.`
