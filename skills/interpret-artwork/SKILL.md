---
name: interpret-artwork
description: Read one liked artwork, such as a concept painting or a drawing, and write a prompt template that captures what it means rather than how it was made - its moment, staging and camera, light, shadow, atmosphere, colour, and mood - with {{style}} and {{rendering}} slots where a style guide and a rendering are later put in, written in the reply. Use when the user wants an artwork's mood, light, colour, and staging carried into a new image on any model or in any look. Not a new moment from words (concept-artwork), a style (style-guide), or a request; it sends nothing.
---

# Interpret an artwork

A concept painting is not meticulously prompted; much is left to interpretation, such as props and exact staging. What it settles is what matters: its mood, its light and colour, and its staging. This skill reads those from the artwork itself and writes them as a prompt template. It leaves out how the artwork was made, such as brush strokes and texture, so a rendering can be put into the template and the same picture made in any look. The owner set the skill on 2026-12-05, quoted in full in Spumcake-Skills' v0.1 plan, and renamed it from interpret-painting "to expand into other uses".

A good interpretation, filled with any rendering, gives back the artwork's moment, mood, light, colour, and staging. A failed one copies the artwork's medium, invents detail the artwork leaves loose, or loses the mood into a list of objects.

Every interpretation follows [prompt roles](../../docs/prompt-roles.md), its image words above all: visual descriptors, a feeling turned into what shows it, and no names.

## The request and its inputs

- **The artwork,** a file the user names or a liked artifact in the series' brief. When it is missing, say so and stop.
- **The series' brief,** `codename_<name>/brief_premise.md` in spumcake-originals, for who is who. The interpretation describes only what the artwork shows.

## What it carries from the basis

- **The prompt engine's standalone anatomy:** the subject and its visible state, the composition, the action or stillness, a style place, and the constraints, with a feeling written as what shows it.
- **The Studio Animation Director package:** a look defined by its palette and its light's direction and softness, and a frame's shot notes: shot size, angle, viewpoint, and each figure's placement, scale, orientation, pose, and expression.
- **Matteo AI's method:** the design before the frames. The liked artwork is the design; the interpretation carries it to whatever comes next.
- **The Jack Kennedy workflow:** labelled sections, with the look's place before `Constraints:`, where `{{style}}` and `{{rendering}}` sit.

## The steps

1. **Look at the artwork at full size,** with the Read tool on the image file, and read it as it is, never from the prompt that made it.
2. **Fill [the interpretation template](templates/interpretation.md),** section by section. Light, shadow, atmosphere, and colour are written in detail, as the owner asked. Moment and staging keep to the artwork's own precision: a prop it leaves loose stays loose.
3. **Check it:** nothing of the artwork's mechanics, nothing it does not show, and no names. Read it back as if the artwork were lost: would a model make the same moment, in the same light and colour, staged the same way, feeling the same?

## What it says, and what the rendering says

Light and camera each have two halves. The interpretation says which light is where, its colour, and what it falls on, and where the camera stands and how close. A rendering says how light behaves in its medium, such as its gradients, falloff, and bloom, and what the lens is. A style guide says how shapes are designed.

## Handing it over

The reply holds the interpretation as one block, titled, with `{{style}}` and `{{rendering}}` left in place. Nothing is saved or sent. When the owner likes one, they keep it in the series' brief beside the artwork. To make an image from it, a style guide and a rendering fill its slots, and the image task's skill sends it to its endpoint.

This skill has no endpoint and writes no spec.
