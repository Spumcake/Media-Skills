---
name: location-flythrough
description: Write the request for a flythrough of a location on MiniMax H3 Max - one continuous video of the place from its location reference, its exterior and then its interior, with no motion blur - so frames from it can build new, more consistent location references. Use when the user asks for a location flythrough or footage of a place. Not a film's shots (footage-render), and not a character (character-footage).
---

# Location flythrough

A flythrough shows a place continuously, so new references made from its frames agree with each other. The owner, 2026-12-05: "We can advance this technique by creating a flythrough of the locations and create new references of the location using this flythrough, so the location references are even more consistent. This footage should have no motionblur."

The frames the owner chooses from it are stitched into the place's new reference, as location-reference's [From the flythrough](../location-reference/SKILL.md#from-the-flythrough) says.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## The request and its inputs

- **The location's reference,** the location reference sheet from location-reference, named by its exact path. A request without it stops.

## The request

One request per place: one continuous flythrough showing both its exterior and its interior, so the two cannot drift apart. The owner, 2026-12-05: "the flythrough was supposed to be one video, which showed both the exterior and the interior. I wanted this because there could be drift between the two videos and there absolutely ended up being drift." From [the flythrough template](templates/flythrough.md).

## Endpoint

**MiniMax H3 Max reference-to-video on fal.** Source: [endpoints/minimax-h3-max-fal-reference-to-video.openapi.json](endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).
- `model`: `minimax/h3-max/reference-to-video`.
- `prompt`: required. It has no negative.
- **Inputs:** `reference_image_urls`, the location reference sheet.
- **Settings:**
  - `duration` 15, the most H3 Max takes, for the outside and the inside together;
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
{"production": "nano", "skill": "location-flythrough",
 "purpose": "Created as one flythrough of the keeper's hall, outside and in, with no motion blur, so frames from it can build more consistent location references.",
 "endpoint": {"kind": "fal", "model": "minimax/h3-max/reference-to-video", "returns": "video", "price_per_minute": 4.8,
              "settings": {"duration": 15, "resolution": "768P", "aspect_ratio": "16:9", "prompt_expansion_mode": "disabled",
                           "enable_safety_checker": true, "sync_mode": false}},
 "prompt": "<the flythrough template, filled>",
 "references": [{"file": "location-reference/request_<UTC time>/output/it_<UTC time>/location-reference.png",
                 "role": "the keeper's hall's location reference sheet", "field": "reference_image_urls"}]}
```
