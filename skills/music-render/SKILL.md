---
name: music-render
description: Write one prompt for a theme, score cue, or song with lyrics. Use when a production needs music that fits a character, place, series, or scene. Not for sound effects, ambience, or spoken voice.
---

# Music render

A theme gives a character, place, or series a melody to return to; a cue follows a scene's beats; a song carries its lyrics.

Every prompt follows [the shared rules](../../docs/rules.md).

## Input

- The user's description of the music and the series' sound, using their words as given.
- The requested length; for a cue, include the moments the music must meet.
- For a song, lyrics supplied by the user. Do not write new lyrics without approval, and do not use lyrics the user does not have the right to use.
- For a cue based on a theme, the approved theme description, tempo, and key from the brief.

If required information is missing, say which and stop. Never imitate a named artist, composer, singer, or song.

## Method

Choose one template:

- [Theme](templates/music-theme-template.md) for a recurring melody belonging to a character, place, or series. A jingle is a theme.
- [Cue](templates/music-cue-template.md) for music under a scene. A musical sting is a cue.
- [Song](templates/music-song-template.md) when the piece is sung.

Plan the music against its intended duration. In 4/4, one bar lasts `240 / bpm` seconds. Put each timed beat at a bar boundary, and state any trim or held ending. ACE-Step requires at least 10 seconds, so request 10 seconds for a shorter cue and state which part of it the edit will keep. Keep an approved theme's tempo and key in any cue based on it unless the user asks otherwise.

Fill the selected template and follow `ace-step-workflows`'s `prompt-skills/ace-step-music.md` for field syntax. The style goes in `prompt`; lyrics go in `lyrics`, in labeled sections. This endpoint accepts no reference audio, so describe an approved theme's melody and instruments in words and tell the user when the model may not preserve it.

## Endpoint

**ACE-Step 1.5 on fal.** Source: [the saved endpoint schema](endpoints/ace-step-1.5.json).

- `model`: `fal-ai/ace-step-1.5`.
- **Text:** `prompt`, required, at most 512 characters; `lyrics`, at most 4,096 characters, listed in the spec's `texts`. Leave out `lm_negative_prompt`.
- **Inputs:** none.
- **Settings:** `duration` 10–600 seconds; `bpm` and `key_scale` from the plan; `time_signature` one of `"2"`, `"3"`, `"4"`, or `"6"`; `vocal_language` `"en"` for English songs and omitted for instrumentals; `thinking` false; `num_outputs` 1. Leave `seed` unset unless repeating a result. Keep the other inference and sampling settings at schema defaults.
- **Output:** `audio`.
- **Price:** `price_per_minute` 0.018. `thinking` doubles the price, so leave it off.
- `returns`: `audio`.

## Styles

Do not add visual design or medium. If the user asks for a sound's style in words, preserve their wording in the style description. Use an approved theme from the brief as text because this endpoint accepts no audio.

## Return

Return one spec with the selected template in `prompt`, lyrics in the `lyrics` setting when applicable, and `texts: ["lyrics"]` when lyrics are sent.

```json
{"production": "nano", "skill": "music-render",
 "made_with": {"skills": ["music-render"], "templates": ["music-render/templates/music-theme-template.md"]},
 "endpoint": {"kind": "fal", "model": "fal-ai/ace-step-1.5", "returns": "audio", "price_per_minute": 0.018,
              "settings": {"lyrics": "[Instrumental]", "duration": 30, "bpm": 72, "key_scale": "D Major",
                           "time_signature": "4", "thinking": false, "num_outputs": 1}},
 "prompt": "<the theme template, filled>",
 "references": [],
 "texts": ["lyrics"]}
```

## Check

Confirm the music serves the requested role, fits the planned edit window, preserves any approved theme and lyrics, and contains no unrequested effects or voices.
