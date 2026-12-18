# Start frame, Seedream 5.5 edit

The character alone from the waist up, from their character reference sheet, to open their test footage. Seedream 5.5 edit, `image_size` `{"width": 1536, "height": 864}`, with the sheet in `image_urls`.

## Prompt

```text
{{Character}} from the waist up, alone, as {{reference}} shows {{them}}, facing the camera.

**Brief**

{{brief}}

**Medium**

{{medium}}

**Camera**

{{camera}}
```

## Filling it

- `{{Character}}`, `{{them}}`: the character's name and pronoun.
- `{{reference}}`: the sheet's role, such as `the rider's character reference sheet`.
- `{{brief}}`: the series' style guide's `Style:` section, word for word, from the style guide the user supplies or points to.
- `{{medium}}`: [feature CG's block](../../../docs/styles/feature-cg.md#the-block), with the sections that apply, or the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/2d-animation.md#the-block).
- `{{camera}}`: [camera's block](../../../docs/styles/camera.md#the-block), with the option the medium names; empty when `{{medium}}` is.
