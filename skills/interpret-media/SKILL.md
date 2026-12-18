---
name: interpret-media
description: Turn a still image, or a past request and its record, into reusable visual semantics, leaving design and medium open. Use when creating derivative media from an image or a request. Not for faithful recreation or text-only ideation.
---

# Interpret media

Turn a still image, or a request request-runner filed, into visual semantics that another image or footage task can use. Preserve the source's defining moment and visual relationships across a change of design and medium. Convey its feeling through what is visible, not through its original technique or an invented story.

## Input

- Use one still image: a user-provided file, a chosen result, or a frame from footage. Read the image itself at full size; its source prompt is not evidence.
- A series brief may help identify a figure. Use it only for that purpose; the image determines what the interpretation describes.
- Or use a reference request: a request folder from request-runner. Its record names what made the output: the prompt as sent, the skills, templates, design, and medium in `made_with`, each reference's role, and the purpose. Read the output itself at full size; the record places it, it does not replace it.
- If the source image or the request folder is missing, say so and stop.

## Method

1. For an image, fill [the interpretation template](templates/interpretation-template.md). For a request, fill [the request interpretation template](templates/request-interpretation-template.md), which says how to read its record. Follow each template's sections.
2. Describe the scene's visual structure, not just its objects: the moment, camera position and framing, spatial relationships, light and shadow, atmosphere, palette, and mood.
3. Preserve the source's level of precision. Leave details unspecified when the image does. Add no lore, props, or other facts the image does not show. Ground any statement of mood in visible cues such as gesture, spacing, light, or contrast.
4. Keep the source's design and medium out of the interpretation. Do not describe its brushwork, rendering, finish, or lens. Leave `{{brief}}` and `{{medium}}` open for the downstream task. Follow [the shared image rules](../../docs/rules.md), including their rule against names.

## Return

Return one block in the template's format, under its title. Leave `{{brief}}` and `{{medium}}` untouched. This skill produces context for another task; it does not write or send a generation request.

The interpretation is the brief for the new request: the next skill puts its words where that template takes a description, such as a character reference's `{{character}}`, with its own design and medium. Attach the request's output as a reference only when its forms must hold exactly; then pass on only what the image cannot show, since a reference is never described again.

## Check

If the source image were gone, would the interpretation still carry its moment, staging, light, colour, and mood, or, for a subject, its forms, face, costume, and colours? Does every detail come from the image, and is its original look left open?
