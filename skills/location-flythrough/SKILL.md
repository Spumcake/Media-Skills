---
name: location-flythrough
description: Make one continuous flythrough that shows a location's exterior and interior. Use when selected frames will extend or improve its location reference. Not for film shots or character performance clips.
---

# Location flythrough

A single continuous flythrough keeps the exterior and interior connected so frames from it can form a coherent location reference.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The location's reference sheet from [location-reference](../location-reference/SKILL.md), by its exact path. If it is missing, say so and stop.

## Method

Make one request for the place using [the flythrough template](templates/flythrough-template.md). Show the exterior and then the interior in the same continuous video. The reference sheet carries the look, so do not add design or medium words. Ask the user to choose frames for the updated location reference.

## Endpoint

**MiniMax H3 Max reference-to-video on fal.** Source: [the saved endpoint schema](endpoints/minimax-h3-max-fal-reference-to-video.openapi.json).

- `model`: `minimax/h3-max/reference-to-video`.
- `prompt`: required; no negative field.
- **Input:** `reference_image_urls`, containing the location reference sheet.
- **Settings:** `duration` 15, `resolution` `"768P"`, `aspect_ratio` `"16:9"`, `prompt_expansion_mode` `"disabled"`, `enable_safety_checker` true, `sync_mode` false.
- **Price:** `price_per_minute` 4.8, based on fal's $0.08 per second at 768P.
- `returns`: `video`.

## Return

Return one spec with the location reference under a role naming the place and a `purpose` stating that the video covers its exterior and interior for reference frames. request-runner sends it only after the user approves the plan.

```json
{"production": "nano", "skill": "location-flythrough",
 "made_with": {"skills": ["location-flythrough"], "templates": ["location-flythrough/templates/flythrough-template.md"], "design": "the series' style guide, through the location reference sheet", "medium": "CG, through the location reference sheet"},
 "purpose": "Continuous exterior-to-interior flythrough of <place> for selecting reference frames.",
 "endpoint": {"kind": "fal", "model": "minimax/h3-max/reference-to-video", "returns": "video", "price_per_minute": 4.8,
              "settings": {"duration": 15, "resolution": "768P", "aspect_ratio": "16:9", "prompt_expansion_mode": "disabled",
                           "enable_safety_checker": true, "sync_mode": false}},
 "prompt": "<the flythrough template, filled>",
 "references": [{"file": "<location reference path>", "role": "<place>'s location reference sheet", "field": "reference_image_urls"}]}
```

## Check

Confirm the video is one continuous exterior-to-interior move, keeps the reference's look, and has no motion blur.
