# The start frame

Seedream 5.5 edit: `bytedance/seedream/v5.5/edit`, `image_size` `{"width": 1536, "height": 864}`, 16:9. At most 10 references in `image_urls`: a storyboard frame first when there is one, then each character's reference, then the place's reference, then each prop's reference.

The footage opens exactly on this frame, so it is drawn in the footage's look and shows the opening image only, as the prompt engine's keyframe rule says. It is written to the engine's standalone anatomy: the bindings, the output, the subject and their visible state, the composition, the stillness, the constraints, and the success condition, with the style last.

## Prompt

```text
{{bindings}}. The first frame of a piece of footage, {{framing}}: {{subject}} {{composition}} Everything is still, in the moment before the action starts. Keep {{who}} exactly as {{their_references}} show them. Add nothing else, and no text. A single frame, not a sheet or panels.

{{design}}
{{medium}}
```

With no design, `{{design}}` is `Keep the look of {{a reference}}.` `{{medium}}` is then empty.

## Filling it

- `{{bindings}}`: each reference's role and what to keep from it, such as `The storyboard frame gives the shot's composition and staging, not its line-art look, and the keeper's character reference shows the keeper`. Nothing a reference shows is described.
- `{{framing}}`: the shot size, angle, and viewpoint, such as `a wide shot from the side, at the height of the keeper's shoulders`.
- `{{subject}}`: who is in the frame and their physical state before the action starts, as the [staging rules](../../../docs/rules.md#staging) say: where each stands against what they touch, their size against a figure or the nearest objects, which way the body faces by the frame's sides, where the eyes look, named as it appears in the frame, and the expression with its strength.
- `{{composition}}`: what is in the foreground, middle, and background that no reference shows, as plain visual words; the light, from its source, and what catches it in the air, as [CG's light in the scene](../../../docs/styles/medium/cg.md#light-in-the-scene) says; and the room the motion will need, such as `open space above the keeper on the right of the frame, where the stair climbs`.
- **Changing an earlier start frame:** the frame is sent first, its binding naming what it gives, and the prompt says only what changes; everything else stays as it shows. The owner, 2026-12-05: "we can just edit the image of the girl handing the ember to the rider to include her looking up, with the rider not in shot anymore."
- **Continuity:** what the scene's earlier frames show of a place stays as they show it, such as the side a door hinges on and whether the lights are on, written into `{{composition}}`. The owner, 2026-12-05, on the hall's door swinging from the other side, and its lights out, in the next frame: "The hinge should always be on the left," and "the lights are off in this image and they should be on."
- `{{who}}`, `{{their_references}}`: the characters, and the roles of the references that show them.
- `{{design}}`: the design, word for word.
- `{{medium}}`: [CG's block](../../../docs/styles/medium/cg.md#the-block), with the sections that apply, when the design is the house's; the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/medium/2d-animation.md#the-block); or empty when `{{design}}` keeps the look of an image sent.

Never the action to come, and never what a reference shows.
