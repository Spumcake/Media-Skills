# Shared rules

These rules apply to every Media-Skills prompt. A skill links here instead of repeating them. A skill prepares the prompt and its spec; request-runner sends, retries, and records requests. A retry changes one thing and keeps the seed.

## Write image prompts

A prompt works when its brief, visual description, design, medium, and camera each have a distinct job.

- **Use visual descriptors in the image description.** Write short labeled phrases or a compact sentence of visible qualities, such as `Dusk: muted blue-grey light through the windows, dim cool lamps, soft shadows.` If the template has a scene brief, use it for the user's purpose or story context.
- **Describe only visible qualities.** Name light colour, source, direction, fall, and edge; name hues and saturation; describe surfaces, shapes, edges, and composition. In a scene with depth, a foreground obstruction can reinforce the viewpoint when it belongs to the setting; do not force one or prescribe a fixed percentage. Give concrete detail: `large flat shapes, no small objects, no fine texture` says more than `minimal`.
- **Show the feeling.** Replace an abstract label such as `lonely` with the visible evidence, such as one small pool of cool light, an otherwise shadowed room, and empty stools.
- **Be literal.** If something is unusual, name exactly what is unusual or leave it out. Vague phrases can suggest an unintended supernatural effect or distortion.
- **Keep intent and depiction separate.** Keep the user's story facts and purpose in a scene brief when the template has one. Do not invent story or backstory. In the visual description, show the visible cues that carry that intent. Leave out sounds and smells unless the endpoint has a field for them.
- Do not use names or capitalized descriptors unless the image should contain those words. Section headings and labels, such as **Constraints** or `Style:`, are structure; constraints say not to draw them.
- **Keep it short.** Add no more than about 100 words beyond the template's fixed text and the user's material.

Before handoff, read the visual description and ask whether a painter could put it on the canvas. Cut a phrase or describe its visible evidence.

## Filling the fields

- Use the user's wording as given. Keep every term; do not trim or rephrase it. The exception is a brand, studio, film, IP, artist, or performer name: express what the name achieves without putting the name in a prompt, template, or skill.
- Elaborate only on what the request and brief leave open. Never change story facts they establish.
- Use the endpoint's own fields and syntax. Keep the prompt in `prompt`; put other text, such as lyrics or a negative, in the endpoint's field and list sent text fields in `texts`. Leave a negative empty unless there is something specific to remove.
- Record every input file in the spec with its exact `file`, endpoint `field`, and a `role` that the prompt uses. Use the correct kind: `references` for appearance or sound, `structure` for material to follow, and `audio` for sound to carry. Send files in the endpoint's stated order and within its limits.
- Use only fields and values supported by the named endpoint source.
- Never rewrite a prompt that was already sent. A changed prompt is a new request.

## References

- Name each reference by what it is, never by a number. A character reference carries identity and design; it does not set a new scene's action, pose, or emotion unless the user asks to preserve them. A storyboard or staging reference carries the shot elements the user assigns to it. Do not describe what an attached reference already shows; say what it controls, then describe only details no file provides.
- Use the same name for the reference in the prompt and the spec's `role`.
- Tie a subject or location name to the file that shows it. The model cannot infer the meaning of a name from a brief or another document it was not sent.
- Do not drop a useful reference and replace it with a text description. When the endpoint has a smaller input limit, send the most important files and tell the user which ones were left out.
- Preserve any fixed syntax required to count or align inputs. Elsewhere, refer to each file by its role.

## Choose safe inputs

Use a user's file, an approved artifact from the series brief, or a result from the current work that the user has not rejected or replaced. Never reuse a rejected result or anything made from it. When the user edits a result, use their edit. A correction starts from the last result they kept.

## Staging

For every character in a scene, choose a posture that reads as the requested action, with a clear distribution of weight. A centered, front-facing stance is a deliberate choice, not the default. State where they stand, which way their body faces, and where they look. Describe position against nearby objects: which side, how far along, what is hidden, and where hands land. Use the character's level-of-detail figure for size when available; otherwise compare them with nearby objects.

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

Image prompts keep scene intent, design, medium, and camera distinct:

- **Scene brief** says what this image should carry and why this moment matters. Use only the user's intent or approved story facts. Keep it short; the visual description supplies the visible evidence.
- **Design** describes the shapes, proportions, and colours of things. Use the design named in the request; otherwise the series' style guide, which the user supplies or points to, such as `codename_<name>/brief_style.md` beside its premise in spumcake-originals. If you can't find it, ask the user where it is. A reference can carry the design directly.
- **Medium** describes how surfaces and materials are drawn or rendered. Use the medium named by the skill or request. If the task takes its look from an attached image, preserve that look unless the user asks to change it. The available media are [linework](styles/linework.md), [sketch](styles/sketch.md), [painting](styles/painting.md), [feature CG](styles/feature-cg.md), [2D animation](styles/2d-animation.md), and [photoreal](styles/photoreal.md).
- **Camera** describes capture, such as the lens, film, depth of field, focus, exposure, and optical response. A template's `{{camera}}` takes [camera](styles/camera.md). The template's framing field sets shot size, viewpoint, and camera distance; scene description sets the palette and named light sources. The medium describes how materials respond to that light.
- **Design, Medium, and Camera are reusable prompt blocks.** Select the applicable source text and copy it word for word into the template slot. Do not rewrite, shorten, combine, or add request-specific wording to these blocks. The request changes which existing block is selected, not its wording. If no existing block fits, raise that as a reusable style change instead of inventing one for a render. When a template includes both scene intent and appearance, keep them separate: **Brief** is scene intent and **Design** is appearance. Omit an empty slot and its label.
- **Keep full prompts distinct from reusable blocks.** A skill template supplies the complete prompt structure for its task. A style guide may also contain a standalone full-prompt template for cases where no skill template applies; do not combine that full prompt with a skill template. When a skill template already supplies the structure, copy only the style's reusable block into the matching slot, such as `{{medium}}`.
- A prompt uses one design and one medium. Do not describe a reference's contents again; name what it controls and describe only what it does not show.
- Record the design and medium in `made_with`. Keep a new design in the reply until the user adds it to the series' style guide.

## Use brief artifacts

Attach each approved artifact a request needs from the series brief, and name it by what it is. Do not describe it again in the prompt. If the endpoint cannot take all relevant artifacts, prioritize the most important ones and tell the user what was omitted.

## Protect minors and real people

- For a character who reads as a minor, keep descriptions ordinary and neutral. Do not use sexual, suggestive, or body-focused wording. Never prepare sexual content involving a minor.
- Use real people's files only when the user has the right to use them. Show a recognizable real person or clone a real voice only with that person's consent, or a guardian's consent for a child. Never make media that deceives viewers about what a real person did or said.

## Return a spec

Return each request as a spec: JSON written either outside any repository (for one-off requests) or in the series' `execution/<scene_id>/<task_id>/spec.json` with `"prompt_file": "prompt.md"` when orchestrated through `execute-tasks`. The prompt is exactly what will be sent. The spec records the skill, templates, endpoint, settings, references and their roles, and visual design and medium when used.

```json
{"production": "nano", "skill": "character-reference",
 "made_with": {"skills": ["character-reference"], "templates": ["character-reference/templates/reference-sheet-template.md"],
               "design": "the series' style guide", "medium": "feature CG"},
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the prompt exactly as it will be sent>",
 "references": [{"file": "<image path>", "role": "<what the image is>", "field": "image_urls"}]}
```

Check each spec with request-runner's `request.py plan`, which sends nothing. Before a send, show the user inline in chat—not only in tool output, a local file, or a link—the complete request: exact prompt, reference files and roles in send order, endpoint and model, settings, output count, and estimated cost. Show reference images inline when available. A request to create a render authorizes preparing it, not sending an unseen prompt. Send only after the user explicitly approves that visible version. The plan hash is runner bookkeeping, never a substitute for the preview or approval. If any sent detail changes, show the updated request and get approval again. Tell the user in chat when sending starts, if it is still waiting or fails, and when results arrive. After a successful send, display every image inline, give a chat-accessible link to the HTML report, and state the result. Skills prepare specs; request-runner sends, retries, and records approved requests.
