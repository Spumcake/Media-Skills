# Start frame

Qwen-Image Edit 2511: `fal-ai/qwen-image-edit-2511`, `image_size` the footage's shape, such as `{"width": 1664, "height": 928}` for 16:9. One to three references in `image_urls`: a board frame first when there is one, then each character's sheet, then a view near the shot's pose or the place's reference.

The footage opens exactly on this frame, so it is drawn in the footage's look and shows the opening image only, as the prompt engine's keyframe rule says. It is written to the engine's standalone anatomy: the bindings, the output, the subject and their visible state, the composition, the stillness, the constraints, and the success condition, with the style last.

## Prompt

```text
{{bindings}}. The first frame of a piece of footage, {{framing}}: {{subject}} {{composition}} Everything is still, in the moment before the action starts. Keep {{who}} exactly as {{their_references}} show them. Add nothing else, and no text. A single frame, not a sheet or panels.

{{style}}
```

With no style guide, `{{style}}` is `Keep the look of {{a reference}}.`

## Filling it

- `{{bindings}}`: each reference's role and what to keep from it, such as `The board frame gives the shot's composition and staging, not its line-art look, and the keeper's character sheet and the keeper's side view show the keeper`. Nothing a reference shows is described.
- `{{framing}}`: the shot size, angle, and viewpoint, such as `a wide shot from the side, at the height of the keeper's shoulders`.
- `{{subject}}`: who is in the frame and their physical state before the action starts, as the [staging rules](../../../docs/prompt-roles.md#staging) say: where each stands against what they touch, their size against a figure or the nearest objects, which way the body faces by the frame's sides, where the eyes look, named as it appears in the frame, and the expression with its strength.
- `{{composition}}`: what is in the foreground, middle, and background that no reference shows, as plain visual words, and the room the motion will need, such as `open space above the keeper on the right of the frame, where the stair climbs`.
- `{{who}}`, `{{their_references}}`: the characters, and the roles of the references that show them.
- `{{style}}`: the style guide, word for word.

Never the action to come, and never what a reference shows.
