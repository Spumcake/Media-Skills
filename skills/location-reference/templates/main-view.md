# Main view

Step 1. From a description, no references. From references, one to three, in the order the endpoint section gives.

Title, in the reply only: `LOCATION: {{place_name}}, main view`

## Prompt, from a description

```text
Location reference: the main view of one place, empty, one wide image.
Place: {{description}}
Composition: {{camera}} The floor or ground drawn whole across the frame, with clear room where figures will stand.
{{style}}
Constraints: Only the place, still and empty. No text, labels, logos, or borders. One clear view of the whole place that every later image of it can follow.
```

## Prompt, from references

```text
Location reference: the main view of one place, empty, one wide image.
Place: the place {{refs}} {{show}}.{{only_words}}
Composition: {{camera}} The floor or ground drawn whole across the frame, with clear room where figures will stand.
{{style}}
References: {{bindings}}
Constraints: Add nothing the references do not show. Only the place, still and empty. No text, labels, logos, or borders. One clear view of the whole place that every later image of it can follow.
```

## Style words

Used only when no style guide is given: the owner's working prompt of 2026-11-27, with a place in place of a character, and the low detail a place needs as a background for animation.

```text
Style: pre-production CG environment render. use smooth, sculpted forms. low detail: broad simple shapes with only the detail an animation background needs.
Lighting & presentation: soft, mostly neutral lighting with a subtle cool color bias.
```

From references, when one of them shows the look, `Style: the look of {{look_ref}}.` replaces them.

## Filling it

- `{{place_name}}`: the place's name, for the title.
- `{{description}}`: the user's description of the place, word for word. Only while nothing attached shows the place.
- `{{refs}}`, `{{show}}`: each reference's role, joined with commas and "and", such as `the owner's drawing of the room and the photograph of a lighthouse stair`, and `shows` or `show`.
- `{{only_words}}`: only what no reference shows, from the user's request, as a sentence; usually empty.
- `{{camera}}`: where the camera stands and how high, and where the horizon sits, such as `Seen from the doorway at eye level, the horizon a third of the way up.` Empty when a board frame sets the camera.
- `{{bindings}}`: each reference by its role and what to take from it, never what it shows, such as `the owner's drawing of the room gives the layout and the objects, at its positions; the photograph of a lighthouse stair gives what the stair is made of.` A board frame gives only its camera: `the shot's board frame gives the camera only, and none of its characters are drawn.`
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, the style words above.

Never mention people or characters, not even to leave them out, since naming them invites them. The one exception is a board frame's characters, named so they are not drawn.
