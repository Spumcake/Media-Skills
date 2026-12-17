---
name: sound-effects
description: Write one sound cue, from a steady ambience to a timed effect or a scene bed. Use when the request needs sound effects without music or voices. Not for dialogue or music, including musical stings.
---

# Sound effects

A sound cue places one kind of sound in a scene; keeping effects, voices, and music separate makes each cue easier to time and mix.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- What should be heard, in the user's words.
- The place, action, point of view, and length of the cue. For a bed, include the time of each event.
- Any sounds the series must avoid, from the user or the brief.
- A reference recording only when the user asks and has the right to use it.

When the request leaves out the place or action, elaborate from the brief without changing what it establishes. If a required input is missing, say which and stop.

## Method

Choose one template for each request:

- [Ambience](templates/ambience-template.md) for a steady loop under a place.
- [Effect](templates/effect-template.md) for one discrete sound.
- [Stinger](templates/stinger-template.md) for a short non-musical hit that marks a turn.
- [Bed](templates/bed-template.md) for effects arranged on a scene timeline.

Keep music and voices out. Limit each cue to three sound sources. Because the endpoint has no length setting, ask for a take slightly longer than needed and state which window to keep. If an event must land exactly on a picture, make it as its own effect and place it during editing; a timed bed may drift. In a bed, leave room for spoken lines by writing `no new sound` at those times. Compare every timed event against the series' avoid list.

## Endpoint

**Seed Audio 1.0.** Source: [the saved endpoint schema](endpoints/seed-audio-1.0.json).

- `model`: `bytedance/seed-audio-1.0`.
- `prompt`: required, at most 2,048 characters; there is no negative field or length setting.
- **Inputs:** `audio_urls`, up to three reference recordings, each no longer than 30 seconds or 10 MB. Name each in the prompt as `@Audio1` through `@Audio3`, in send order. Send only when the user asks. `image_url` is not used.
- **Settings:** `output_format` `"wav"`, `sample_rate` 48000. Other settings stay at the schema defaults.
- **Price:** `price_per_minute` 0.1875.
- `returns`: `audio`.

## Return

Return one spec using the selected template, with any requested reference recording bound by role. request-runner sends it only after the user approves the plan.

```json
{"production": "nano", "skill": "sound-effects",
 "made_with": {"skills": ["sound-effects"], "templates": ["sound-effects/templates/effect-template.md"]},
 "endpoint": {"kind": "fal", "model": "bytedance/seed-audio-1.0", "returns": "audio", "price_per_minute": 0.1875,
              "settings": {"output_format": "wav", "sample_rate": 48000}},
 "prompt": "<the effect template, filled>",
 "references": []}
```

## Check

Confirm the prompt makes only the requested cue, includes no music or voices, and gives every event the requested timing and duration.
