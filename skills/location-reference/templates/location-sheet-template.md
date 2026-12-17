# Location reference sheet

The owner's words, 2026-12-05: "A location reference has to have multiple views, showing the interior and exterior within the same image, so it is spatially consistent", and "I wanted multiple views within the same image with interior AND exterior views within the same image - I asked for this for consistency. In otherwords, its the same technique used for the character reference." The prompt says that, names the one source image, describes what is known of the place without staging, and carries the series' style guide. Nothing else is added.

Title, in the reply only, not sent:

```text
LOCATION SHEET: {{place_name}}
```

## Prompt

```text
Location reference sheet — multiple views of one place within the same image, showing both its exterior and its interior, so the place is spatially consistent across every view.
Place: {{place}} No one is in it.
{{design}}
{{medium}}
```

## Filling it

- `{{place_name}}`: for the title only.
- `{{place}}`: the place in the world of the one source image, then what is known of it from the other images and the concept artwork, as what it is: its shape, its materials, its rooms and what stands in them. Never staging: no one in it, no action, no moment. Nothing the source image shows is described again. For a place the story never goes inside, such as a village, its interior is the place from within, such as down in its lanes, never inside a building; the owner, 2026-12-05, on a village sheet with a cottage's inside: "We have two cottages now, which is not at all ideal."
- `{{design}}`: the series' style guide's `Style:` section, word for word, from the style guide the user supplies or points to.
- `{{medium}}`: [CG's block](../../../docs/styles/medium/cg.md#the-block), as [CG](../../../docs/styles/medium/cg.md#in-a-reference-sheet) says for a reference sheet; or the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/medium/2d-animation.md#the-block).
