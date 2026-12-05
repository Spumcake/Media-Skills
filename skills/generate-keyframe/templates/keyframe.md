---
aspect_ratio: "{{aspect_ratio}}"
quality: high
---
## Prompt

Draw {{who}} into the layout, as {{their_sheets}} draw {{them}}. {{placement}} {{size}} {{expression}} {{direction}} {{changes}} Add nothing else to the layout.

## Filling it

Each image is named by what it is, never by its number, and nothing an image shows is described, as `docs/prompt-roles.md` says (the user, 2026-11-27). The images are sent as the shot's animatic layout drawing first, then each character's animatic expression sheet, acting sheet, turnaround, and level-of-detail sheet, in that order. Example, Otis saying the line (2026-11-12):

- `{{who}}`, `{{their_sheets}}`, `{{them}}`: "Otis", "his expression sheet, acting sheet, turnaround, and level-of-detail sheet", "him".
- `{{placement}}`: where the character is against each thing they touch: "He stands behind the counter, halfway along it, leaning on both hands on its top; the counter hides him from the waist down."
- `{{size}}`: the level-of-detail sheet's figure: "His size and detail are those of the third figure on his level-of-detail sheet."
- `{{expression}}`: the expression sheet's panel, by its label: "His expression is the panel \"the line\" on his expression sheet."
- `{{direction}}`: left empty. Where the character looks is the expression panel's, drawn for this shot in `generate-model-sheet`; when no panel looks the way the shot needs, make that panel first. Text that contradicts a panel loses to the drawing (2026-11-12).
- `{{changes}}`: only what differs from the sheets: "The towel is under his right hand, the hand on the left of the frame, on the counter, not at his apron."

As the user set on 2026-11-12, a keyframe prompt is this short. An earlier template restated the keyframe look, the characters, and the place on top of the images that show them, and named images that were not sent; at about 900 words it contradicted its own references, and the model drew walls and a horizon the layout had left out.
