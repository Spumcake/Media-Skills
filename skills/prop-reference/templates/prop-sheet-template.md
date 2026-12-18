# Prop reference sheet

The same technique as the character and location references: several views of one prop within the same image, so it is consistent in every later image. The prompt says that, names the one source image, describes what is known of the prop without staging, and carries the series' style guide. Nothing else is added.

Title, in the reply only, not sent:

```text
PROP SHEET: {{prop_name}}
```

## Prompt

```text
Prop reference sheet — multiple views of one prop within the same image, so the prop is consistent across every view.

**Prop**

{{prop}} Nothing else is in it.

**Brief**

{{brief}}

**Medium**

{{medium}}
```

## Filling it

- `{{prop_name}}`: for the title only.
- `{{prop}}`: the prop in the world of the one source image, then what is known of it from the other images and the concept artwork, as what it is: its shape, its size, its materials. Never staging: no one holding it, no action, no moment. Nothing the source image shows is described again.
- `{{brief}}`: the series' style guide's `Style:` section, word for word, from the style guide the user supplies or points to.
- `{{medium}}`: [feature CG's block](../../../docs/styles/feature-cg.md#the-block), as [feature CG](../../../docs/styles/feature-cg.md#in-a-reference-sheet) says for a reference sheet; or the block of another finished medium the request or the series' brief names, such as [2D animation](../../../docs/styles/2d-animation.md#the-block).
