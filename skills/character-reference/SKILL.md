---
name: character-reference
description: Write the requests that make a character's reference images by the owner's method - a three-view sheet from the description, a reference video, frames from it, test renders, and the character sheet of three full-body poses and nine expressions - with any style guide in each prompt. Use when the user asks for a character's references or sheet from a description or from images of the character. Not locations or props (location-reference, prop-reference), and not line art for boards (line-art).
---

# Character reference

The method is the owner's character reference guide of 2026-11-27, which the owner set on 2026-12-05 as the one to follow "for now". In the guide's words, "a single image can't define a character", and "The best way to produce strong references for a single character is to produce a reference video first." Each request is given as much consistent context as it can take.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

Asked as "produce a character-reference prompt from the following", with:
- **The character's description,** in the user's words. It goes, word for word, into the first image's `Character:` section and nowhere else, since nothing yet shows the character there, and every later request sends images that do.
- **A style guide,** when the request names one or the series' brief holds one.
- **Images of the character the user gives or the brief holds,** such as their own drawing, liked frames, or test renders. Start from the step they reach: a drawing replaces the first image, and liked frames go straight to the test renders. A character who already has images is never drawn again from words alone, since a text-to-image redraw took a character off model.

## What it carries from the basis

- **The Jack Kennedy workflow:** the first image is his character-sheet prompt, in its shape: a title, a sheet line, three labelled views (a headless full-body front for the costume, a full-body rear, a front close-up), `Character:` with the description word for word, `Style:` and `Lighting & presentation:` from the style guide, and `Constraints:`.
- **The prompt engine:** each image prompt is its standalone prompt, as the templates map out, and the reference video holds its motion parts. A start frame describes only the opening image. References are named by what they are, and prose stays apart from the endpoint sections.
- **The Studio Animation Director package:** the design is settled before anything uses it; several views and expressions belong on a sheet, one image is one moment; continuity anchors (silhouette, proportions, face, hair, costume, colours) are kept by naming them and the reference that shows them.
- **Matteo AI's method:** designs locked before keyframes.

## The steps

Each step uses only results the user has not turned down.

1. **The first image,** a three-view sheet, text-to-image with Qwen-Image, from [the first image template](templates/first-image.md). State each wanted trait positively, such as `a bare head with no cap`, since a negative cannot remove what a description brings with it.
2. **The reference video,** in two requests:
   - **Its opening frame,** an edit with Qwen-Image Edit 2511 from [the opening frame template](templates/opening-frame.md): the whole three-view sheet goes in, and one full-body, front-facing figure comes out. The sheet is not cut up for this. Its front view is headless by design, and its only full-body view with a head is from behind, so a cut-out would leave the video model to invent the face, the very drift the method exists to stop. The edit takes the face from the close-up and the body and costume from the two full-body views.
   - **The video,** image-to-video with MiniMax H3, from [the reference video template](templates/reference-video.md): a character study from the opening frame, giving "form, shape, proportion, props, color, texture, and personality" in the guide's words. It turns the character round, moves them, and shows expressions and gestures, and never describes what the opening frame shows.
3. **The frames,** a tool step, not a request:

   ```sh
   mkdir -p <frames folder>
   ffmpeg -i <reference video> -vf fps=2 <frames folder>/frame-%03d.png
   ```

   The folder is outside any repository; request-runner files a copy of each frame sent. Keep frames that show the character in different ways, such as front, side, back, and three-quarter views and clear expressions, and none blurred or cut off. Name each kept frame by what it is, such as "Mira's side view"; that name is its role in every later request.
4. **Test renders,** edits with Qwen-Image Edit 2511, from [the test render template](templates/test-render.md), two to four of them, so the sheet shows the character posing and behaving as they should. Each sends up to three frames and shows one pose or action the character would take, from the user's request or their description.
5. **The sheet,** an edit with Qwen-Image Edit 2511, from [the sheet template](templates/sheet.md), the guide's working prompt: three full-body poses and nine expressions, twelve panels, the most a sheet holds. It sends at most three references, the frames and test renders that matter most, with at least one of each, and the reply says which were left out. Its prompt never repeats the description.

## Endpoints

Read from the sources named, never from memory.

**Qwen-Image,** the first image. Source: qwen-image-workflows' `endpoints/qwen-image-fal-text-to-image.endpoint.json`, with its rules in `prompt-skills/qwen-image-text.md`.
- `model`: `fal-ai/qwen-image`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** none.
- **Settings:** `image_size` `{"width": 1664, "height": 928}`, 16:9, for three views side by side; the source's fixed arguments, `num_inference_steps` 50, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true; `seed` only to repeat a result. Qwen's `Ultra HD, 4K, cinematic composition` suffix is left out unless the look is filmic.
- `returns`: `image`.

**Qwen-Image Edit 2511,** the opening frame, the test renders, and the sheet. Source: qwen-image-workflows' `endpoints/qwen-image-fal-edit.endpoint.json`, with its rules in `prompt-skills/qwen-image-edit.md`.
- `model`: `fal-ai/qwen-image-edit-2511`.
- **Fields:** `prompt`, required; `negative_prompt`, left out.
- **Inputs:** `image_urls`, a list of one to three images, at most three.
- **Settings:** `image_size` `{"width": 1664, "height": 928}` for the opening frame, which sets the video's shape; `{"width": 1140, "height": 1472}` for a test render; `{"width": 1584, "height": 1056}`, the source's default, for the sheet. The fixed arguments: `num_inference_steps` 40, `guidance_scale` 4.0, `acceleration` `"none"`, `num_images` 1, `output_format` `"png"`, `enable_safety_checker` true.
- `returns`: `image`.

**MiniMax H3 image-to-video,** the reference video. Source: minimax-h3-workflows' `endpoints/minimax-h3-fal-image-to-video.endpoint.json`, with its rules in `prompt-skills/minimax-h3-fal-video.md`.
- `model`: `minimax/h3/image-to-video`.
- **Fields:** `prompt`, required, in English, in H3's layout; there is no negative.
- **Inputs:** the opening frame in `image_url`, one file; `end_image_url` and `target_audio_url` are not sent.
- **Settings:** `duration` 5 to 15, send 10; `resolution` `"768P"`, or `"480P"` for a draft; the fixed arguments `prompt_expansion_mode` `"disabled"`, `enable_safety_checker` true, `sync_mode` false. There is no size: the clip takes the opening frame's shape.
- `returns`: `video`.

## Style guide and brief artifacts

- **A style guide** fills the `Style:` and `Lighting & presentation:` sections of every image template, word for word, and opens `[Shot 1]` in the reference video. It replaces each template's own style words, the owner's CG words, which are used only when no guide is given.
- **Liked images of the character in the brief** are sent as references, named by what they are. A liked sheet is the character's reference for every other skill.

## The spec

The sheet's, with two frames and one test render:

```json
{"production": "nano", "skill": "character-reference",
 "endpoint": {"kind": "fal", "model": "fal-ai/qwen-image-edit-2511", "returns": "image",
              "settings": {"image_size": {"width": 1584, "height": 1056}, "num_inference_steps": 40,
                           "guidance_scale": 4.0, "acceleration": "none", "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the sheet template, filled>",
 "references": [
  {"file": "<frames folder>/frame-003.png", "role": "Mira's front view", "field": "image_urls"},
  {"file": "<frames folder>/frame-009.png", "role": "Mira's side view", "field": "image_urls"},
  {"file": "character-reference/request_<UTC time>/output/it_<UTC time>/character-reference.png",
   "role": "Mira's test render at the counter", "field": "image_urls"}]}
```

Each spec passes `request.py plan` with no warning about an unnamed reference before it is handed over.
