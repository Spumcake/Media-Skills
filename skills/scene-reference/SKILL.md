---
name: scene-reference
description: Create still scene-frames for a scene's story beats. Use for beat-context scene-frames, adapted images, exact end frames (when opting into frame-locked single shots), or Seedream 5.5 cinematic frames in period, D&D fantasy, or theatrical-anime styles. It does not generate video.
---

# Scene reference

Create the still `scene-frames` that establish a scene's visual beats—its lighting ratio, atmosphere, environment, staging mood, and world continuity. By default, `scene-frames` feed `scene-generation` as **loose story-beat visual context** (never locked start frames or fixed cut timings) alongside identity sheets; they may also serve as locked opening/ending frames when a scene explicitly opts into `shot-by-shot` single-shot control. Use the scene brief to establish the moment, and visual references to carry the intended design and staging. A character reference defines identity and design; it does not set the new frame's pose or action unless the user asks.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The beat's purpose, moment, action, emotion, setting, and visual mood from the user or approved story material. If the user gives no action, choose a simple, natural one that fits without inventing backstory.
- When linked or beside the premise, read `brief_direction.md` (its look and authored key moments / `scene-frames`), `brief_narrative.md`, `brief_editor.md`, the active scene plan (`scenes/<scene_id>.md`), and any named director guide (in spumcake-originals, `docs/director/<style>.md`) directly—applying its framing, staging, and lighting rules plus nameless `Use`/`Avoid` terms, never analogue names.
- Character, place, prop, or storyboard references; selected design, medium, and camera. If a named file is missing, say which and stop.

## Method

Choose the still that the scene needs:

- **New scene-frame (default):** use [the scene-frame template](templates/scene-frame-template.md). Build a new composition from the authored direction moment and references. A still is one clear, charged instant, not an idle or symmetrical pose.
- **Adapt a source image:** use [the recreate template](templates/recreate-template.md) when the user wants its visible moment and composition carried into the series' design and medium. Name the source image without describing it again.
- **Exact end frame (opt-in `shot-by-shot` only):** use [the end-frame template](templates/end-frame-template.md) when a frame-locked single-shot camera move requires a specified final composition. Base it on the approved opening scene-frame.

Copy reusable medium and camera blocks verbatim. Medium defines rendering; Brief defines the scene. Let a visual reference carry the subject's design. Never restate its features, proportions, colors, clothing, texture, or other visible details. Describe the subject only through action, pose, behavior, and emotion. Make the brief specific about setting, materials, light, and moment—not action alone.

Describe the unreferenced environment through concrete materials and conditions: wet cobbles reflecting cloud, snow packed against stone, rain darkening timber. Also describe how scene light and weather interact with referenced materials: where light falls, how nearby surfaces return light or color into shadows, and how conditions meet existing surfaces. Snow may add cool bounce; wet ground may return broken highlights. Do not define the subject's appearance or material qualities; state only how the scene interacts with what the reference establishes. Name the light source, direction, lit surfaces, bounce, and shadow. Show the generated `scene-frame` and get approval before passing it into `scene-generation`.

## Fill the templates

The files in `templates/` contain prompt text only. Use these instructions to fill their placeholders; keep workflow notes here.

### New scene-frame

- Send references in this order: storyboard frame, if any; character references; place reference; prop references.
- `{{bindings}}` names each reference and what it establishes. A character reference carries identity and design, not the new pose or action unless the user asks for those to be preserved. Do not describe the reference's visible contents.
- `{{subject}}` describes the referenced character's action, expression, pose, body direction, gaze, placement, and contact with objects or ground. Do not characterize the subject's appearance. Use [the staging rules](../../docs/rules.md#staging).
- `{{composition}}` describes the unreferenced environment: foreground, middle ground, background, specific materials and their response to the world's conditions, light, atmosphere, continuity, and room for the scene's motion. Include how scene light and environmental conditions interact with materials carried by a reference—illumination, reflected light or color, highlights, and shadow—without describing their appearance or intrinsic qualities.
- `{{framing}}` gives shot size, angle, viewpoint, and camera distance. `{{design}}` is the selected style guide, word for word, only when a reference does not carry the design. Omit empty optional sections and labels.
- `{{medium}}` takes the chosen reusable medium block. `{{camera}}` takes the camera block and its selected option verbatim.

### Adapt a source image

Send the source image as the sole reference and name it in `{{reference}}`; do not describe the image again. `{{brief}}` carries the selected design or series style guide unless the request names another. Fill `{{medium}}` and `{{camera}}` with their chosen reusable blocks. Preserve the source's visible moment and composition unless the user asks to change them. In the reply, title it `REFERENCE: {{reference}}, recreated`.

### Exact end frame

Use only when an opt-in `shot-by-shot` move requires an exact final composition. Send the approved opening scene-frame first, then references that establish characters. `{{bindings}}` names what those references establish; `{{framing}}` gives the move's final viewpoint; `{{subject}}` gives each character's final pose; `{{changes}}` names the changed object positions; and `{{who}}` names the characters. `{{brief}}` carries the selected design word for word. If the end frame keeps the opening frame's look and has no separate design, use `Keep the look of the opening scene-frame.` and leave `{{medium}}` and `{{camera}}` empty. Otherwise, fill them with the chosen reusable blocks.

### Cinematic scene guidance

For cinematic frames, apply [the cinematography guidance](cinematography.md).

## Endpoint

**Seedream 5.5 edit on fal.** See the [endpoint schema](../../docs/endpoints/seedream-5.5-edit.openapi.json). Use 1536×864 for a `scene-frame`, the approved opening frame's dimensions for an exact end frame, and the source image's dimensions when adapting an image.

- `model`: `bytedance/seedream/v5.5/edit`.
- `prompt`: required; no negative or seed field.
- **Input:** `image_urls`, up to 10 images. Scene-frame order: storyboard, characters, place, props. Adaptation: source image only. End frame: opening scene-frame, then character references.
- **Settings:** dimensions follow the selected use; `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true. `sync_mode`, `watermark`, and `background` are omitted.
- **Price:** `price_per_request` 0.03.
- `returns`: `image`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) per still, with its exact prompt, settings, and reference files in send order. Include the template in `made_with` and describe the `scene-frame`'s story beat purpose.

## Check

Check that the `scene-frame` expresses the intended story beat, lighting ratio, and atmosphere, preserves referenced identity and design, and carries no unintended light/continuity contradictions. Inspect legs, shoes, ground contact, hands, fingers, and contact with props and surfaces; call out visible clipping or anatomy problems when returning results. For a source-image adaptation, keep its intended composition and visible moment.
