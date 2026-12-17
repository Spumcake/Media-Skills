# Shared rules

These rules apply to every Media-Skills prompt. A skill links here instead of repeating them. A skill prepares the prompt and its spec; request-runner sends, retries, and records requests. A retry changes one thing and keeps the seed.

## Write image prompts

An image prompt works when each phrase tells the model what to draw.

- **Use visual descriptors, not story prose.** Write short labeled phrases or a compact sentence of descriptors. For example: `Dusk: muted blue-grey light through the windows, dim cool lamps, soft shadows.`
- **Describe only visible qualities.** Name light colour, source, direction, fall, and edge; name hues and saturation; describe surfaces, shapes, edges, and composition. Give concrete detail: `large flat shapes, no small objects, no fine texture` says more than `minimal`.
- **Show the feeling.** Replace an abstract label such as `lonely` with the visible evidence, such as one small pool of cool light, an otherwise shadowed room, and empty stools.
- **Be literal.** If something is unusual, name exactly what is unusual or leave it out. Vague phrases can suggest an unintended supernatural effect or distortion.
- **Leave out nonvisual content.** Do not add sounds, smells, silence, story, or backstory. A quality such as `uneasy` needs visible evidence. Do not use names or capitalized descriptors unless the image should contain those words. Section labels such as `Style:` are structure; constraints say not to draw them.
- **Keep it short.** Add no more than about 100 words beyond the template's fixed text and the user's material.

Before handoff, read every phrase and ask whether a painter could put it on the canvas. Cut it or describe its visible evidence.

## Filling the fields

- Use the user's wording as given. Keep every term; do not trim or rephrase it. The exception is a brand, studio, film, IP, artist, or performer name: express what the name achieves without putting the name in a prompt, template, or skill.
- Elaborate only on what the request and brief leave open. Never change story facts they establish.
- Use the endpoint's own fields and syntax. Keep the prompt in `prompt`; put other text, such as lyrics or a negative, in the endpoint's field and list sent text fields in `texts`. Leave a negative empty unless there is something specific to remove.
- Record every input file in the spec with its exact `file`, endpoint `field`, and a `role` that the prompt uses. Use the correct kind: `references` for appearance or sound, `structure` for material to follow, and `audio` for sound to carry. Send files in the endpoint's stated order and within its limits.
- Use only fields and values supported by the named endpoint source.
- Never rewrite a prompt that was already sent. A changed prompt is a new request.

## References

- Name each reference by what it is, never by a number. Do not describe what an attached reference already shows. Say what to preserve from it, then describe only details no file provides.
- Use the same name for the reference in the prompt and the spec's `role`.
- Tie a subject or location name to the file that shows it. The model cannot infer the meaning of a name from a brief or another document it was not sent.
- Do not drop a useful reference and replace it with a text description. When the endpoint has a smaller input limit, send the most important files and tell the user which ones were left out.
- Preserve any fixed syntax required to count or align inputs. Elsewhere, refer to each file by its role.

## Choose safe inputs

Use a user's file, an approved artifact from the series brief, or a result from the current work that the user has not rejected or replaced. Never reuse a rejected result or anything made from it. When the user edits a result, use their edit. A correction starts from the last result they kept.

## Staging

For every character, state where they stand, which way their body faces, and where they look. Describe position against nearby objects: which side, how far along, what is hidden, and where hands land. Use the character's level-of-detail figure for size when available; otherwise compare them with nearby objects.

- Use the frame's left or right, or name a visible object. Do not give direction from the character's own left or right. When a hand matters, identify both the character's hand and its side of the frame.
- Name what the character looks at as it appears in the image, not by a document name. If it is behind them, the character turns away from camera.
- A character faces the person they speak to. A look into camera means they address the audience; use it only when the scene breaks the fourth wall.
- Describe a turn as one movement: where its target is in the frame, how the body faces, and how the head turns toward it. Keep the movement within the body's range.
- For eyes alone, state where each pupil sits and that both eyes look the same way.
- Give expressions their strength, such as a barely open mouth for quiet speech.
- For an edit, say what stays unchanged. Add nothing the request does not ask for.

## Describe motion

Use these rules for every video prompt:

- Describe only movement after the opening frame. The start frame supplies the opening image.
- Order actions by what happens first, its path and speed, any contact and reaction, then the next action. About two actions in five seconds is a useful limit. Follow the endpoint's timing format.
- Give the opening state and a reachable ending state, including the final pose and the position of important objects.
- Describe visible acting or mechanics: eyes, brows, torso, hands, and feet; for a mechanism, what drives what and what remains fixed. Keep secondary motion smaller than the main action.
- Keep the camera fixed when the staging carries the beat. For a moving camera, give its path, speed, start and end framing, and reason for moving.
- Name continuity anchors that must not drift: silhouette, proportions, feature placement, hair, palette, materials, costume construction, handedness, carried props, and staging.

## Apply styles

Image and footage prompts take a design, from the series' style guide, and a medium, from [the mediums](styles/medium/):

- **Design** describes the shapes, proportions, and colours of things. Use the design named in the request; otherwise the series' style guide, which the user supplies or points to, such as `codename_<name>/context/style-guide.md` beside its brief in spumcake-originals. If you can't find it, ask the user where it is.
- **Medium** describes how the image is drawn or rendered, including its finish, lens, and how light behaves. Use the medium named by the skill. If the skill takes its look from attached images, keep their medium. The available media are [linework](styles/medium/linework.md), [sketch](styles/medium/sketch.md), [painting](styles/medium/painting.md), [CG](styles/medium/cg.md), and [2D animation](styles/medium/2d-animation.md).
- Put each style's text word for word in the template's `{{design}}` or `{{medium}}` slot, or in the fixed location the endpoint requires. Include it in the prompt before `Constraints:` when the template uses that order.
- Keep the scene's light sources, colours, palette, and camera position in the scene description. The medium describes only how light behaves in that medium.
- A design describes the series' look, not the contents of a reference. Use one design and one medium per prompt.
- Record the design and medium in `made_with`. Keep a new design in the reply until the user adds it to the series' style guide.

## Use brief artifacts

Attach each approved artifact a request needs from the series brief, and name it by what it is. Do not describe it again in the prompt. If the endpoint cannot take all relevant artifacts, prioritize the most important ones and tell the user what was omitted.

## Protect minors and real people

- For a character who reads as a minor, keep descriptions ordinary and neutral. Do not use sexual, suggestive, or body-focused wording. Never prepare sexual content involving a minor.
- Use real people's files only when the user has the right to use them. Show a recognizable real person or clone a real voice only with that person's consent, or a guardian's consent for a child. Never make media that deceives viewers about what a real person did or said.
