---
name: character-voice
description: Create one voice-only take of a supplied line in a described or consensually cloned voice. Use for dialogue, narration, voice tests, or character voices. Not for music, effects, or revoicing a recording.
---

# Character voice

Making voice separately gives the editor a clean take that can be placed alongside sound effects and music.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The line's cue id, speaker, and exact words from the user's script or request. Never invent or change a line.
- The speaker's voice description from the series brief, or the user's description for a new voice.
- Any delivery notes and any requested breath, laugh, or other voice sound before or after the line.
- For a cloned voice, a clean clip of one speaker and the user's confirmation that the speaker consented.

If a required input is missing, say which and stop. A clip may be used only for a requested voice clone; use it only with consent. Never imitate a named performer.

## Method

Choose the template that matches the request:

- [Described voice](templates/described-character-template.md) for a voice written in words. Use the same approved description for every line. This is the default.
- The design section of [the described-voice template](templates/described-character-template.md#designing-the-voice) to create a new voice. Build a test from three to five lines the user wrote, covering the voice's range. Show the description for approval, then keep it in the series brief for later lines.
- [Cloned voice](templates/cloned-character-template.md) only when the user requests a clone or provides a clip and confirms consent. The clip must contain one speaker, no music or other voices, and last no more than 30 seconds.

### The prompt

For every take, preserve the line's words, order, and punctuation. Leave out the speaker's name and stage directions; turn delivery notes into a short description of emotion, energy, pace, volume, and emphasis. Write numbers and abbreviations as spoken. Ask if a line can be read more than one way. With no delivery note, use `Spoken plainly, at conversational volume`. Keep the prompt within 2,048 characters; if the line is longer, split it at a sentence boundary and use the same voice and delivery for each take.

Estimate duration at about 100 billed words per minute, including padding. At $0.1875 per minute, a 25-word line is about 15 seconds and $0.05. Give the user the estimate because the endpoint has no length setting.

Breeze TTS 2 is non-commercial and may be used only for the unmonetized channel.

## Endpoint

**Seed Audio 1.0.** Source: [the saved endpoint schema](endpoints/seed-audio-1.0.json).

- `model`: `bytedance/seed-audio-1.0`.
- `prompt`: required, at most 2,048 characters; no negative field.
- **Inputs:** `audio_urls`, up to three clips, each at most 30 seconds and 10 MB, in WAV, MP3, PCM, or OGG Opus. The prompt names each as `@Audio1` through `@Audio3` in send order. Send audio only for a clone. Do not send `image_url`.
- **Settings:** `output_format` `"wav"`, `sample_rate` 48000, `speed` 1.0, and `pitch` 0. Leave `voice` unset unless the user names a preset; set `multilingual` true for non-English or mixed-language lines. Leave `volume` and `enable_safety_checker` at their defaults.
- **Price:** `price_per_minute` 0.1875.
- `returns`: `audio`.

## Keep the voice consistent

Use the character's approved voice description from the brief, word for word. A take the user likes may be attached only when the user asks; name it by what it is. Voice descriptions are text, so do not add visual design or medium.

## Return

Return one spec per take with the prompt exactly as sent. For a clone, attach the clip under `audio_urls` and name it in the prompt as `@Audio1, <speaker>'s voice clip`.

```json
{"production": "nano", "skill": "character-voice",
 "made_with": {"skills": ["character-voice"], "templates": ["character-voice/templates/described-character-template.md"]},
 "endpoint": {"kind": "fal", "model": "bytedance/seed-audio-1.0", "returns": "audio", "price_per_minute": 0.1875,
              "settings": {"output_format": "wav", "sample_rate": 48000, "speed": 1.0, "pitch": 0}},
 "prompt": "<the speech template, filled>",
 "references": []}
```

## Check

Read the prompt aloud: every word should match the supplied line, the delivery should match the note, and nothing should add effects, music, or another voice.
