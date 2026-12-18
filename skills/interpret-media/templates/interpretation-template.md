# Interpretation

What the agent writes from one piece of visual media: a prompt with three open slots, `{{brief}}`, `{{medium}}`, and `{{camera}}`, which a design, a medium, and a camera fill later. It is not tied to any endpoint until they and a task's skill take it.

Title, in the reply only: `INTERPRETATION: {{source}}`

## Prompt

```text
**Moment**

{{moment}}

**Staging**

{{staging}}

**Light**

{{light}}

**Shadow**

{{shadow}}

**Atmosphere**

{{atmosphere}}

**Colour**

{{colour}}

**Mood**

{{mood}}

**Brief**

{{brief}}

**Medium**

{{medium}}

**Camera**

{{camera}}

**Constraints**

No text, no lettering, no logos, and no borders.
```

## Filling it

Every slot is read from the source, at the source's own precision, in visual descriptors. The examples read the concept painting of the giving.

- `{{moment}}`: who is there and what happens, in one sentence, with props only as exact as the source shows them: `A woman in a long dark-red dress and a grey shawl holds a small glowing ember in her cupped hands out to a tall, hooded, gaunt figure who bends towards it from the right, in an open doorway in a snowstorm.`
- `{{staging}}`: the camera, its height, its angle, and how close; the layers from front to back; then each figure and object placed against the others, which way each faces and looks, what the hands do, and their sizes: `Eye-level camera, square-on, a medium-wide shot through the doorway. Foreground: dark door posts frame both sides and a dark bench crosses the lower left. Middle ground: the doorway, the woman on the left in profile facing right, the figure on the right in profile facing left, bent so their heads nearly meet above the ember; both look down at it. The figure is a head taller than the woman. Background: the storm outside, a pale moon high on the left, a low hillside.`
- `{{light}}`: each light, where it is, its colour, how hard its edges are, what it falls on, and the highlights and rims it makes: `One cold, pale moonlight from behind, high on the left, lights the storm and the snow beyond the door. The figures are lit only by thin pale rims along their tops and outer edges. The ember is a small, warm orange second light that lights only her fingers and the undersides of both faces.`
- `{{shadow}}`: where the shadow falls, its shape, its colour, and how deep it goes: `The doorway and both figures stand in deep blue shadow as one dark shape against the bright storm; the door posts and bench are the darkest of all, near black-blue, with no detail lost to pure black.`
- `{{atmosphere}}`: fog, haze, snow, or rain; how far one can see, and how the distance fades: `Diagonal blowing snow fills the doorway and thickens outside; the hillside fades to pale blue-grey within a short distance.`
- `{{colour}}`: the palette as named hues, its saturation, warm against cool, and which layer is brightest and which darkest: `A limited palette of cold blue-white and deep slate blue, low in saturation; the only warm colours are the ember's small orange and the muted dark red of the dress. The background is the brightest layer, the middle ground mid-dark, the foreground darkest.`
- `{{mood}}`: what the picture makes one feel, written as what shows it: `Grief and quiet resolve: her head bowed over the ember, the figure's slow bend towards her, the stillness of both, the cold pressing in at the door, and the one small warmth held between them.`
- `{{brief}}`, `{{medium}}`, and `{{camera}}`: left as slots. A design fills `{{brief}}` with how shapes are designed. A medium fills `{{medium}}` with how it is drawn or rendered, its finish, and how light behaves in it, and [camera](../../../docs/styles/camera.md) fills `{{camera}}` with its lens; never which light is where, the palette, or where the camera stands, which this interpretation holds. With none given, each slot is left empty.

## Words that stay out

- **The source's mechanics:** brush, stroke, texture, edge quality, paint, gouache, painterly, flat, detailed, rendered, illustration, lens, or any medium or finish. They belong to `{{medium}}` and `{{camera}}`.
- **What the source does not show,** such as a prop's exact design or a face's features it leaves loose.
- **A name** of a brand, studio, film, IP, or artist, as [the rules](../../../docs/rules.md#filling-the-fields) says.
