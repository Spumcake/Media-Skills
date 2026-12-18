---
name: footage-reference
description: Create still images for a footage shot. Use for new start frames, exact end frames, adapted images, or Seedream 5.5 cinematic frames in period, D&D fantasy, or theatrical-anime styles. It does not render footage.
---

# Footage reference

Create the still images that establish a footage shot's opening or ending. Use the scene brief to establish the moment, and visual references to carry the intended design and staging. A character reference defines identity and design; it does not set the new shot's pose or action unless the user asks.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The shot's purpose, moment, action, emotion, setting, and visual mood from the user or approved story material. If the user gives no action, choose a simple, natural one that fits without inventing backstory.
- Character, place, prop, or storyboard references; selected design, medium, and camera. If a named file is missing, say which and stop.

## Method

Choose the still that the footage needs:

- **New start frame:** use [the start-frame template](templates/start-frame-template.md). Build a new composition from the brief and references. A still is one clear instant, not an idle or symmetrical pose.
- **Adapt a source image:** use [the recreate template](templates/recreate-template.md) when the user wants its visible moment and composition carried into the footage's design and medium. Name the source image without describing it again.
- **Exact end frame:** use [the end-frame template](templates/end-frame-template.md) when a camera move needs a specified final composition. Base it on the approved start frame.

Copy reusable medium and camera blocks verbatim. Medium defines rendering; Brief defines the scene. Let a visual reference carry the subject's design. Never restate its features, proportions, colors, clothing, texture, or other visible details. Describe the subject only through action, pose, behavior, and emotion. Make the brief specific about setting, materials, light, and moment—not action alone.

Describe the unreferenced environment through concrete materials and conditions: wet cobbles reflecting cloud, snow packed against stone, rain darkening timber. Also describe how scene light and weather interact with referenced materials: where light falls, how nearby surfaces return light or color into shadows, and how conditions meet existing surfaces. Snow may add cool bounce; wet ground may return broken highlights. Do not define the subject's appearance or material qualities; state only how the scene interacts with what the reference establishes. Name the light source, direction, lit surfaces, bounce, and shadow. Show the generated frame and get approval before it is used to render footage.

## Fill the templates

The files in `templates/` contain prompt text only. Use these instructions to fill their placeholders; keep workflow notes here.

### New start frame

- Send references in this order: storyboard frame, if any; character references; place reference; prop references.
- `{{bindings}}` names each reference and what it establishes. A character reference carries identity and design, not the new pose or action unless the user asks for those to be preserved. Do not describe the reference's visible contents.
- `{{subject}}` describes the referenced character's action, expression, pose, body direction, gaze, placement, and contact with objects or ground. Do not characterize the subject's appearance. Use [the staging rules](../../docs/rules.md#staging).
- `{{composition}}` describes the unreferenced environment: foreground, middle ground, background, specific materials and their response to the world's conditions, light, atmosphere, continuity, and room for the footage's motion. Include how scene light and environmental conditions interact with materials carried by a reference—illumination, reflected light or color, highlights, and shadow—without describing their appearance or intrinsic qualities.
- `{{framing}}` gives shot size, angle, viewpoint, and camera distance. `{{design}}` is the selected style guide, word for word, only when a reference does not carry the design. Omit empty optional sections and labels.
- `{{medium}}` takes the chosen reusable medium block. `{{camera}}` takes the camera block and its selected option verbatim.

### Adapt a source image

Send the source image as the sole reference and name it in `{{reference}}`; do not describe the image again. `{{brief}}` carries the selected design or series style guide unless the request names another. Fill `{{medium}}` and `{{camera}}` with their chosen reusable blocks. Preserve the source's visible moment and composition unless the user asks to change them. In the reply, title it `REFERENCE: {{reference}}, recreated`.

### Exact end frame

Use only when a camera move requires an exact final composition. Send the approved start frame first, then references that establish characters. `{{bindings}}` names what those references establish; `{{framing}}` gives the move's final viewpoint; `{{subject}}` gives each character's final pose; `{{changes}}` names the changed object positions; and `{{who}}` names the characters. `{{brief}}` carries the selected design word for word. If the end frame keeps the start frame's look and has no separate design, use `Keep the look of the start frame.` and leave `{{medium}}` and `{{camera}}` empty. Otherwise, fill them with the chosen reusable blocks.

### Cinematic scene guidance

For cinematic frames, apply [the cinematography guidance](cinematography.md).

## Endpoint

**Seedream 5.5 edit on fal.** See the [endpoint schema](../../docs/endpoints/seedream-5.5-edit.openapi.json). Use 1536×864 for a start frame, the approved start frame's dimensions for an exact end frame, and the source image's dimensions when adapting an image.

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; no negative or seed field.
- **Input:** `image_urls`, up to 10 images. Start frame order: storyboard, characters, place, props. Adaptation: source image only. End frame: start frame, then character references.
- **Settings:** dimensions follow the selected use; `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true. `sync_mode`, `watermark`, and `background` are omitted.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) per still, with its exact prompt, settings, and reference files in send order. Include the template in `made_with` and describe the frame's story purpose.

## Check

Check that the frame expresses the intended moment and shot composition, preserves referenced identity and design, and gives the footage a clear opening or ending state. Inspect legs, shoes, ground contact, hands, fingers, and contact with props and surfaces; call out visible clipping or anatomy problems when returning results. For a source-image adaptation, keep its intended composition and visible moment.
