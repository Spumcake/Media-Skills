---
name: style-guide
description: Turn a user's description of a style into a style guide, the two look sections of a sectioned prompt, "Style:" and "Lighting & presentation:", written in the reply, which any other image or footage skill puts word for word into its prompts so a character, a location, a frame, and a piece of footage hold one look. Use when the user describes a style or a look, or asks for a style sheet or a colour key, on its own or with another task, such as "create a character from this description, and use this description to make a style guide". Not an image or a request; it sends nothing.
---

# Style guide

A style guide is context, not a request. As the owner set on 2026-12-05, this skill "takes a request from a user which describes the style and the skill translates that into context that can be added to any other prompt request". Every other image and footage skill puts the guide into its prompts, so skills combine to scale the work while keeping one look. Style sheets and colour keys are written the same way, since "all of this works like the style guide does". The rules for using a guide are in [prompt roles](../../docs/prompt-roles.md#style-guides).

## The request and its inputs

- **The user's description of the style,** in their words. It is the only input.
- **A picture of the style** the user gives is never described in the guide. It is a file the owner can keep in the series' brief, and a skill sends it as a reference, by name.
- **A change to an existing guide** is a new guide, written the same way from the user's words.

## What it carries from the basis

- **The Jack Kennedy prompt's look sections.** That prompt holds its look in two labelled sections, `Style:` and `Lighting & presentation:`, between the subject and `Constraints:`. A guide is exactly those two sections, so it drops into any sectioned prompt in their place.
- **The prompt engine:** asked as "produce a style guide prompt from the following"; the owner's wording kept exactly; style as one part of every standalone prompt.
- **The Studio Animation Director package:** a look defined by its shape language, surface finish, palette, and light direction and softness, since one phrase alone, such as "low-poly", cannot define it. Its default low-poly look is not carried: the user's description sets the look.

## Writing it

Fill [the style guide template](templates/style-guide.md).

1. **The user's words first, whole,** opening `Style:`. Every phrase of their description goes in as given, never trimmed or reworded.
2. **Then what makes it checkable.** In `Style:`, the shapes and edges, line, colour as named hues, surface and texture, and the level of detail. In `Lighting & presentation:`, the light's direction, softness, and colour, how shading falls, and the finish, such as what the look never has. Each phrase must be concrete enough to check a picture against: not `bold lines`, but `one even dark outline on every shape, no inner lines`. Add only what follows from the user's words, and never contradict them.
3. **Image-prompt words,** as [prompt roles](../../docs/prompt-roles.md#the-words-of-an-image-prompt) says: visual descriptors only, no story or feelings.
4. **Fit for any prompt.** No subject, pose, composition, camera, view, or backdrop, and no mention of any file or model; those belong to each task's own sections. Both sections must read correctly in a character's sheet, a location's view, a board frame, and the opening of a video's shot.
5. **Short:** about 60 words in all, since it rides on every prompt.

Before handing it over, read each phrase and ask whether a painter could put it on the canvas, and whether it would fit a prompt for a place as well as for a character.

## Handing it over

The reply holds the guide as one block, its two sections ready to copy, then one line naming the phrases added beyond the user's words, so the owner can strike any. Nothing is saved or sent. When the owner likes the guide, they add it to the series' next brief, and from then on every request that names it, or whose brief holds it, carries it word for word.

When the user asks for a guide together with another task, write the guide first, then follow that task's skill with the guide in its prompts.

This skill has no endpoint and writes no spec.
