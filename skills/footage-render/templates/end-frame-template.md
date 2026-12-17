# The end frame

Seedream 5.5 edit: `bytedance/seedream/v5.5/edit`, `image_size` the start frame's. At most 10 references in `image_urls`: the start frame first, then the references that show the characters.

Only for a camera move, and only when the ending composition must be exact: the footage's last frame, once the move is done. Otherwise the footage prompt directs its ending in prose. It follows [the start frame](start-frame-template.md)'s anatomy, with the ending composition in place of the opening.

## Prompt

```text
The start frame is the first frame of a piece of footage, and {{bindings}}. The last frame of the same footage, {{framing}}: {{subject}} {{changes}} Everything else stays as the start frame shows it: the same {{who}}, the same place, the same light. Add nothing else, and no text. A single frame, not a sheet or panels.

{{design}}
{{medium}}
```

With no design, `{{design}}` is `Keep the look of the start frame.` `{{medium}}` is then empty.

## Filling it

- `{{bindings}}`: the other references' roles and what to keep from them, such as `the keeper's back view shows the keeper`.
- `{{framing}}`: where the camera's move has ended, such as `once the camera has risen with the keeper to the top of the stair`.
- `{{subject}}`: the final pose of each character, as the [staging rules](../../../docs/rules.md#staging) say, settled and reachable from the start frame within the clip.
- `{{changes}}`: the positions of the objects the action moved, such as `the hatch above the keeper now open`.
- `{{who}}`: the characters, by name.
- `{{design}}`: the design, word for word.
- `{{medium}}`: [CG's block](../../../docs/styles/medium/cg.md#the-block), with the sections that apply, when the design is the house's; the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/medium/2d-animation.md#the-block); or empty when `{{design}}` keeps the look of an image sent.
