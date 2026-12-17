---
name: character-model-sheet
description: Create expression, pose, mouth, colour, and animatic sheets from an established subject reference. Use when a subject needs reusable expressions, actions, speech shapes, or colour values. Not for first references, turnarounds, or multi-subject galleries.
---

# Character model sheet

These sheets add reusable expressions, poses, mouth shapes, and colour values while keeping the subject's established design.

Every prompt follows [the shared rules](../../docs/rules.md), including its staging rules.

## Input

- The subject's base reference: a character sheet from [character-reference](../character-reference/SKILL.md) for a character, or a sheet from [prop-reference](../prop-reference/SKILL.md) for another subject. Include the relevant variant sheet when needed. For an animal, use its animal sheet. If a three-quarter character view is needed but unavailable, use the front and close-up views and tell the user. If there is no base reference, make one first.
- For animatic sheets, the character's concept painting, the film moments in story order, and the character's voice description when it affects performance.
- The series brief for the subject's personality, signature expression, palette, and look.
- The approved script, shot list, or request roll for the expressions and poses the film needs.
- When relevant: a style sheet sent by the user, a storyboard frame and layout for a look panel, the project's lip-sync mouth set, and user-specified colour values.

Use the brief to plan the sheets, never to describe the subject's style in a prompt. If a required reference or story input is missing, name it and stop.

## Method

### Plan the sheets

Fill [the sheet-plan template](templates/sheet-plan-template.md) and [the colour-list template](templates/colour-list-template.md), then show both to the user for approval before any paid request. The user's corrections take priority. After approval, keep labels and values fixed.

- **Expressions:** include neutral, happy, sad, angry, surprised, and afraid; add the brief's signature expression and any needed by the script. Name each in one or two words.
- **Poses:** choose six to eight distinct actions or attitudes from the script, shot list, or the subject's personality. Name each briefly.
- **Mouth shapes:** use the user's lip-sync set when one exists. Otherwise use:
  - `REST`: closed and relaxed, for silence;
  - `MBP`: lips pressed together, for m, b, and p;
  - `AI`: wide open, jaw dropped, for a and i;
  - `E`: open and stretched wide, teeth showing, for e;
  - `O`: round and open, for o;
  - `U`: small and pushed forward, for u, w, and oo;
  - `FV`: upper teeth on the lower lip, for f and v;
  - `L`: tongue tip behind the upper teeth, for l and th;
  - `ETC`: teeth together, lips a little apart, for c, d, g, k, n, r, s, t, y, and z.
- **Colours:** make one list row per subject region. Use user-provided values exactly; otherwise propose values from the base reference and mark them *proposed*. Do not take colours from a painting or line drawing.

### Which approach, and why

Use film sheets for references that will guide finished frames: they keep the base reference's look. Use animatic sheets when storyboards need expressions and poses drawn from the concept painting in [sketch](../../docs/styles/medium/sketch.md). Animatic expression panels show the performance for a specific camera; make a separate panel when a shot needs a different eyeline or view. Animatic pose sheets have six distinct full-body drawings from different angles, with no repeated action and no props or setting. The turnaround belongs to [character-reference](../character-reference/SKILL.md).

### Filling the templates

Use [the expression-sheet template](templates/expression-sheet-template.md) and [pose-sheet template](templates/pose-sheet-template.md) in their film or animatic modes. Use [the mouth-chart template](templates/mouth-chart-template.md) for one view at a time, front first and three-quarter only when needed; use [the colour-model template](templates/colour-model-template.md) for colour callouts. The templates define each sheet's layout and prompt wording; do not repeat or improvise those instructions here.

### Make and inspect each sheet

Use an image-edit model so the subject stays tied to its references. Read [the model configuration](models.json) and the selected workflow's prompt skill for model limits. If a required model or skill is missing, say which and stop. If no model is named and several fit, ask. For a new model, make one sheet first; continue only after the user approves it.

Make one sheet per request. For film sheets, send the base reference first, then a variant sheet if needed, then a user-supplied style sheet last. For animatic sheets, send the concept painting first and, for a pose sheet, the animatic expression sheet after it. Show each result and report any drift, structural errors, repeated panels, or label errors. Check each colour label against the approved list; report a mismatch rather than trusting the image.

## Choose the look

- **Design:** use no design words. Film sheets keep the base reference's design; animatic sheets take their design from the concept painting.
- **Medium:** film sheets keep the base reference's look. Animatic sheets use [sketch](../../docs/styles/medium/sketch.md) and its page layout. A user-supplied style sheet applies only when the template allows it.

## Return

Return the approved sheet plan and colour list, then one spec per sheet in plan order. Each spec names its template, endpoint, settings, and exact reference paths and roles. Include the inspection result with each sheet. Add only sheets the user keeps to the brief, with approved colour values. A paid request waits for the user's approval of its plan and cost.

```json
{"production": "nano", "skill": "character-model-sheet",
 "made_with": {"skills": ["character-model-sheet"], "templates": ["character-model-sheet/templates/expression-sheet-template.md"], "design": "the series' style guide, through the base reference", "medium": "CG, through the base reference"},
 "endpoint": {"kind": "fal", "model": "openai/gpt-image-2.6/sunburst/edit", "returns": "image",
              "settings": {"image_size": {"width": 1536, "height": 864}, "quality": "high",
                           "num_images": 1, "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the expression-sheet template, filled>",
 "references": [{"file": "<base reference path>", "role": "<character>'s character reference sheet", "field": "image_urls"}]}
```

## Check

Confirm each sheet changes only its assigned feature, preserves the base reference's identity and proportions, and has legible labels. For a colour model, verify every callout against the approved colour list.
