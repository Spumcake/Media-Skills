# Request interpretation

What the agent writes from one request that request-runner filed: the semantics of its output, read from the output itself and placed by the request's record. It becomes the brief for a new request that makes the same subject or moment in another design or medium.

Title, in the reply only: `REQUEST INTERPRETATION: {{request}}`

## Read the record

In the request folder:
- `input/request.json`: the prompt as sent, the `purpose`, `made_with` (its skills, templates, design, and medium), and each reference with its role.
- `output/it_<UTC time>/`: the output and its `report.html`. Use the iteration the user kept; if there are several and none is named, ask which.
- `input/`: each reference as it was sent.

Use the record to:
- know what the output was for and which template made it, so the interpretation keeps that job: a reference sheet describes its subject, a frame its moment;
- set aside every word the design and medium put into the prompt, so nothing of the old look is carried forward as the subject;
- know which parts of the output came from which reference.

The output is the evidence. Where it differs from the prompt, describe the output. If `made_with` names no template, identify it by the prompt's fixed words.

## Prompt

For a subject's reference, such as a character, a creature, or a prop:

```text
**Subject**

{{subject}}

**Form**

{{form}}

**Face**

{{face}}

**Hair**

{{hair}}

**Costume**

{{costume}}

**Colour**

{{colour}}

**Details**

{{details}}

**Brief**

{{brief}}

**Medium**

{{medium}}
```

For a scene or a frame, fill [the interpretation template](interpretation-template.md), reading the record as above.

## Filling it

Every slot comes from the output, at the output's own precision, in visual descriptors: forms, never finish.

- `{{subject}}`: who or what it is, in one line: its kind, age, and build, named as the record names it.
- `{{form}}`: the silhouette and proportions as designed: the head against the body, the shoulders, limbs, hands, and stance. State each exaggeration exactly, such as a head a third larger than a real adult's.
- `{{face}}`: the face's construction: its shape, the eyes' size, set, and shape, the brows, nose, mouth, and ears, and the lines of age. An expression only when it belongs to who they are.
- `{{hair}}`: its shape and mass as designed, its colour, and how it falls; `none` when there is none.
- `{{costume}}`: each garment and accessory, outer to inner: its cut, its layers and fastenings, how it fits, and how worn it is.
- `{{colour}}`: the design's colours as named hues for each part, skin and eyes included, and how saturated they are.
- `{{details}}`: the marks that identify the subject in every image, such as a scar, jewellery, a badge, or a prop they always carry.
- `{{brief}}` and `{{medium}}`: left as slots, as in [the interpretation template](interpretation-template.md).

## Words that stay out

- **The old medium's finish:** CG, rendered, subsurface, stylized texture, shading, studio lighting, and the sheet's backdrop. They belong to `{{medium}}` and the new template.
- **The design's own words** from the prompt, such as the style guide's paragraph. The new request takes its design itself.
- **What the output does not show,** such as the back of a costume a front view hides.
- **A name** of a brand, studio, film, IP, or artist, as [the rules](../../../docs/rules.md#filling-the-fields) says.
