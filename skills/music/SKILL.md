---
name: music
description: Write the request for one piece of music on ACE-Step 1.5 on fal - a theme for a character, a place, or a series, a score cue under a scene, or a song with lyrics - as a short style description, with lyrics in marked sections when it is sung, music alone. Use when the user asks for a music prompt, a theme, a score, a music cue, underscore, a title song, a jingle, a musical sting, or a song a character sings. Not sound effects or ambience (sound-effects), or speech (voice).
---

# Music

Music carries what the characters feel and where the story turns. One request makes one piece: a **theme**, a short melody that belongs to a character, a place, or the series; a **cue**, which sits under a scene and follows its beats; or a **song**, sung with lyrics. A good piece has its beat's mood, at the length, tempo, and structure planned: a cue builds and turns where its scene does, a theme is simple enough to return, changed, in later cues, and a song sings its lyrics as written, in order. One that runs the wrong length, swells where the scene is quiet, or sings words nobody wrote has failed, however good it sounds. The user judges by listening.

**Music is its own task.** The owner, 2026-12-05: "yes they are separate since the sound is likely using a sound generator like seed-audio, whereas music generators only deal with music." A music prompt names only music: never a sound effect, an ambience, or a speaking voice, which sound-effects and voice make apart. Name what a piece is for, never its scene's sounds: `a theme for a calm sea at dawn`, never `with waves and gulls`.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## What it carries from the basis

- **The prompt engine's single-prompt mode:** the skill is asked for "a music prompt from the following", and keeps the owner's wording, and any lyrics, exactly.
- **Prose apart from settings:** the style description is provider-neutral prose; the length, tempo, key, metre, lyrics, and language are the endpoint's settings, from fal's saved schema, and are not repeated in words. A control the schema does not show is never claimed; it is marked "verify before routing".
- **The standalone anatomy, for music:** the output (the kind of piece), its subject (what it is for), the action over time (its structure: where it builds, turns, and ends), its style (genre, mood, instruments, vocals, production), the constraints (instrumental, music alone), and the success condition above.
- **The Studio Animation Director's edit and audio plan:** music enters and recedes at cue times on the edit, and a cue is planned to its edit window.
- **Its duration rule:** when the endpoint cannot make the exact length, ask for the shortest length it allows that covers the window, and say which window the edit keeps. ACE-Step makes at least 10 seconds, so a 6-second sting asks for 10, with the sting in its first 6 seconds and a held end.

## The request and its inputs

- **The user's words for the piece,** as written: its mood and how the series sounds, also from the series' brief, `codename_<name>/brief_premise.md` in spumcake-originals.
- **Its length** in seconds; for a cue, the moments it must land on.
- **For a song, the lyrics,** word for word from the user. New lyrics only with the user's go-ahead, shown before anything is made; never lyrics someone else owns.
- **For a cue built on a theme:** the theme the brief holds, with its tempo and key.

When one is missing, say which and stop. Use no music the user lacks the right to use, and never imitate a named artist, composer, singer, or song.

## Planning the piece

- **Tempo and length:** in four beats to a bar, one bar lasts 240 divided by the tempo, in seconds, so two seconds at 120 beats a minute. Choose a tempo and a number of bars close to the length, with each moment the piece must land on at the start of a bar, and say what is left over and where it would be trimmed or held.
- **Structure:** its sections in order, with bars and seconds, such as `intro 4 bars, build 8 bars, hit at the reveal, tail 2 bars`; for a song, its verses, choruses, bridge, and outro.
- **A theme the owner liked** keeps its tempo and key in every cue built on it, unless the user asks otherwise.

## The prompt

Fill [the theme template](templates/theme.md), [the cue template](templates/cue.md), or [the song template](templates/song.md).

**ACE-Step's prompt rules** are the team's rules for its ComfyUI 1.5 graphs, ace-step-workflows' `prompt-skills/ace-step-music.md`. They are prompt rules, not measurements: its workflow skill records nothing measured yet. On fal they are written to fal's schema, not to the ComfyUI field names, so the style goes in `prompt`, not `style`.
- **The style:** one genre label, a colon, and one or two sentences, leading with genre and era, then the mood and energy, the instruments that carry it, the vocals, and the production. Five or six strong qualities beat fifteen weak ones. For an instrumental, say `instrumental, no vocals`.
- **The lyrics:** each section on its own line in square brackets, such as `[Verse 1]`, `[Chorus]`, `[Bridge]`, and `[Outro]`, in the order sung, with short singable lines and an instrumental passage as its own section. An instrumental piece's lyrics are `[Instrumental]`.

**A cue built on a theme:** this endpoint takes no audio, so the cue describes the theme's melody and instruments in words, and the reply says the cue may not hold the theme.

## Endpoint

**ACE-Step 1.5 on fal.** Source: [`endpoints/ace-step-1.5.json`](endpoints/ace-step-1.5.json), fal's published schema, from `https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=fal-ai/ace-step-1.5`, read on 2026-12-05. fal hosts ACE-Step 1.5, the version the team's prompt rules are for, and its schema has every part a theme, a cue, and a song need.
- `model`: `fal-ai/ace-step-1.5`.
- **Text:** `prompt`, the style, at most 512 characters, which request-runner sends from the spec's `prompt`; `lyrics`, at most 4,096 characters, a setting listed in the spec's `texts`. `lm_negative_prompt` is left out.
- **Inputs:** none. It takes no reference or source audio.
- **Settings:**
  - `duration`, 10 to 600 seconds: the planned length, at least 10;
  - `bpm`, `key_scale` such as `"D Minor"`, and `time_signature` `"2"`, `"3"`, `"4"`, or `"6"`, for 2/4, 3/4, 4/4, and 6/8: from the plan;
  - `vocal_language` `"en"` for a song in English; left out for an instrumental;
  - `thinking` false: when on, a language model rewrites the prompt, which fal returns as `enhanced_prompt`, so the prompt used would not be the prompt sent, and it costs twice as much. Its effect on the music is unmeasured;
  - `num_outputs` 1: request-runner files fal's `audio`, the first take, and cannot read the takes inside `audios`, so a second take would be lost;
  - `seed` only to repeat a result;
  - the rest, `num_inference_steps` 8, `shift` 3, and the guidance and sampling settings, at the schema's defaults.
- **Output:** `audio`, which request-runner files.
- `returns`: `audio`. **Price:** $0.0003 a second of output, twice that with `thinking`, from fal's page on 2026-12-05, so the spec's endpoint carries `price_per_minute` 0.018 and `plan` gives a real estimate.

## Style guide and brief artifacts

- **A style guide is visual,** so it is not added, unless the user asks for a sound's style in words; then their words go into the style as given.
- **From the brief:** a theme the owner liked gives its tempo, key, and a description of its melody in words, since this endpoint takes no audio.

## The spec

A 30-second instrumental theme:

```json
{"production": "nano", "skill": "music",
 "endpoint": {"kind": "fal", "model": "fal-ai/ace-step-1.5", "returns": "audio", "price_per_minute": 0.018,
              "settings": {"lyrics": "[Instrumental]", "duration": 30, "bpm": 72, "key_scale": "D Major",
                           "time_signature": "4", "thinking": false, "num_outputs": 1}},
 "prompt": "<the theme template, filled>",
 "references": [],
 "texts": ["lyrics"]}
```
