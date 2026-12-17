---
name: interpret-media
description: Turn a still image's creative essence into reusable visual semantics, leaving design and medium open. Use when creating derivative media from an image. Not for faithful recreation or text-only ideation.
---

# Interpret media

Turn a still image into visual semantics that another image or footage task can use. Preserve the source's defining moment and visual relationships across a change of design and medium. Convey its feeling through what is visible, not through its original technique or an invented story.

## Input

- Use one still image: a user-provided file, a chosen result, or a frame from footage. Read the image itself at full size; its source prompt is not evidence.
- A series brief may help identify a figure. Use it only for that purpose; the image determines what the interpretation describes.
- If the source image is missing, say so and stop.

## Method

1. Fill [the interpretation template](templates/interpretation-template.md). Follow its sections and examples.
2. Describe the scene's visual structure, not just its objects: the moment, camera position and framing, spatial relationships, light and shadow, atmosphere, palette, and mood.
3. Preserve the source's level of precision. Leave details unspecified when the image does. Add no lore, props, or other facts the image does not show. Ground any statement of mood in visible cues such as gesture, spacing, light, or contrast.
4. Keep the source's design and medium out of the interpretation. Do not describe its brushwork, rendering, finish, or lens. Leave `{{design}}` and `{{medium}}` open for the downstream task. Follow [the shared image rules](../../docs/rules.md), including their rule against names.

## Return

Return one block in the template's format, using its title: `INTERPRETATION: {{source}}`. Leave `{{design}}` and `{{medium}}` untouched. This skill produces context for another task; it does not write or send a generation request.

## Check

If the source image were gone, would the interpretation still carry its moment, staging, light, colour, and mood? Does every detail come from the image, and is its original look left open?
