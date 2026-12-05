# Style guide

The Jack Kennedy prompt's two look sections. Each is one line, so both drop into a sectioned prompt between the subject and `Constraints:`.

## The guide

```text
Style: {{users_words}}. {{shape}}, {{line}}, {{colour}}, {{surface}}, {{detail}}.
Lighting & presentation: {{light}}. {{finish}}.
```

## Filling it

- `{{users_words}}`: the user's description of the style, word for word.
- `{{shape}}`: how forms are built and how their edges read, such as `simple rounded shapes with soft corners`.
- `{{line}}`: the outline and inner lines, or that there are none, such as `no outlines`.
- `{{colour}}`: the palette as named hues and how saturated, such as `muted ochre, slate blue, and off-white with one warm accent`.
- `{{surface}}`: what every surface is made of or painted with, such as `visible paper fibre on every surface`.
- `{{detail}}`: what is kept and what is dropped, such as `faces as a few simple pieces, no fine texture`.
- `{{light}}`: the light's direction, softness, and colour, and how shading falls, such as `flat, even light from the front, a thin soft shadow under each layer`.
- `{{finish}}`: how the image is finished, and what the look never has, such as `no gradients, no gloss, no bloom or post effects`.

Leave out a slot the user's words give nothing for. The whole guide is about 60 words.

## An example

From the description `flat cut-paper shapes`:

```text
Style: flat cut-paper shapes. Every form a flat piece of matte paper with crisp, slightly uneven scissor-cut edges, no outlines, muted ochre, slate blue, off-white, and deep teal, visible paper fibre on every surface, faces as a few cut pieces with dot eyes.
Lighting & presentation: Flat, even light from the front, a thin soft shadow under each paper layer. No gradients, no gloss, no post effects.
```

The Jack Kennedy prompt's `Lighting & presentation:` also carried its sheet's backdrop and a line about consistency across the views. In a guide, those stay with each task's own sections.
