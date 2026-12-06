---
name: character-footage
description: Write the request for a character's test footage on MiniMax H3 Max - the character from their character reference, from the waist up, with no camera movement, showing their personality in motion - so the frames the owner chooses from it can add the character's poses and expressions to their reference. Use when the user asks for character test footage or a character in motion. Not a film's shots (footage-render), and not a place (location-flythrough).
---

# Character footage

Character test footage shows a character's personality in motion, so they look right and also behave right. The owner, 2026-12-05: "I got the best results when plugging a character into H3 and producing character test footage. This allows me to show the characters personality in motion. This footage should have no camera movement and should depict the character from the waist up."

What it is for: the owner takes frames from the footage at various points, and character-reference's [append mode](../character-reference/SKILL.md#append-mode) makes the character's poses and expressions from them, stitched below their reference. The owner: "it can help the model not only capture what they're supposed to look like but also how they would typically behave in motion."

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The character's reference,** the character reference sheet from character-reference, named by its exact path. A request without it stops.
- **How the character behaves,** from the request or the series' brief, `codename_<name>/brief_premise.md` in spumcake-originals: their personality, written as what they do.

## The requests

Two requests per character, so the reference sheet is only ever a reference. On 2026-12-05, H3 Max given the rider's sheet alone animated the sheet itself, all three views, "it used the reference as a start frame instead of a character reference which was not the intent" (the owner), and the owner asked that the skill prevent it.

1. **The start frame:** the character alone from the waist up, made from the sheet on Seedream 5.5 edit, as every character image is, from [the start frame template](templates/start-frame.md).
2. **The footage:** on H3 Max, from [the footage template](templates/footage.md), with the start frame in `image_url` and the sheet in `reference_image_urls`. The footage opens on the start frame, so the sheet is never its picture.

## Endpoint

**MiniMax H3 Max reference-to-video on fal.** Source: [endpoints/minimax-h3-max-fal-reference-to-video.openapi.json](endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).
- `model`: `minimax/h3-max/reference-to-video`.
- `prompt`: required. It has no negative.
- **Inputs:** `reference_image_urls`, the character reference sheet; `image_url`, the start frame.
- **Settings:**
  - `duration` 10;
  - `resolution` `"768P"`;
  - `aspect_ratio` `"16:9"`;
  - `prompt_expansion_mode` `"disabled"`;
  - `enable_safety_checker` true;
  - `sync_mode` false;
  - `price_per_minute` 4.8, from fal's $0.08 a second at 768P.
- `returns`: `video`.

## The spec

The spec carries `purpose`, which request-runner records and shows in the report.

```json
{"production": "nano", "skill": "character-footage",
 "purpose": "Created as the keeper's character test footage: her personality in motion, from the waist up, with no camera movement, so frames from it can add her poses and expressions to her reference.",
 "endpoint": {"kind": "fal", "model": "minimax/h3-max/reference-to-video", "returns": "video", "price_per_minute": 4.8,
              "settings": {"duration": 10, "resolution": "768P", "aspect_ratio": "16:9", "prompt_expansion_mode": "disabled",
                           "enable_safety_checker": true, "sync_mode": false}},
 "prompt": "<the footage template, filled>",
 "references": [{"file": "character-reference/request_<UTC time>/output/it_<UTC time>/character-reference.png",
                 "role": "the keeper's character reference sheet", "field": "reference_image_urls"}]}
```
