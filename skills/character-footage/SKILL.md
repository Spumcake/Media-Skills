---
name: character-footage
description: Create a waist-up character performance clip from a character reference and a new start frame. Use when selected frames will extend the character's pose and expression references. Not for film shots or location flythroughs.
---

# Character footage

A performance clip shows how a character behaves, so selected frames can extend the character's reference beyond appearance.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The character's reference sheet, by its exact path. If it is missing, say so and stop.
- The character's behavior, from the request or series brief. Describe it as visible actions.

## Method

1. Make a waist-up start frame of the character alone from the reference sheet. Fill [the start-frame template](templates/start-frame-template.md).
2. Make the clip from that frame with [the test-footage template](templates/test-footage-template.md). Send the start frame as `image_url` and the character sheet separately as `reference_image_urls`. The clip opens on the start frame; the sheet remains a character reference, not its opening image.
3. Keep the camera fixed so the selected frames show the character's behavior clearly.

## Styles

- **Design:** Put the series' style guide's `Style:` section in `{{brief}}` for the start frame.
- **Medium:** Put [feature CG](../../docs/styles/feature-cg.md#the-block), or another finished medium named by the request or brief, in `{{medium}}`. The clip keeps the start frame's look.

## Endpoint

**MiniMax H3 Max reference-to-video on fal.** Source: [the saved endpoint schema](../../docs/endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).

- `model`: `minimax/h3-max/reference-to-video`.
- `prompt`: required; no negative field.
- **Inputs:** `image_url` for the start frame and `reference_image_urls` for the character sheet.
- **Settings:** `duration` 10, `resolution` `"768P"`, `aspect_ratio` `"16:9"`, `prompt_expansion_mode` `"disabled"`, `enable_safety_checker` true, `sync_mode` false.
- **Price:** `price_per_minute` 4.8, based on fal's $0.08 per second at 768P.
- `returns`: `video`.

## Return

Return one [spec](../../docs/rules.md#return-a-spec) with the test-footage template, the start frame and character sheet in the fields above, and a `purpose` that says what the clip is for. request-runner sends it only after the user approves the plan.

## Check

Before handoff, confirm the clip opens on the new start frame, the character sheet is a separate reference, and the camera stays fixed.
