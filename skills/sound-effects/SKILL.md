---
name: sound-effects
description: Write the request for one sound cue on Seed Audio 1.0 - an ambience under a place, a single effect, a stinger that marks a turn, or a scene's bed of effects on a timeline - with no music and no voices. Use when the user asks for a sound-effects prompt, ambience, room tone, a soundscape, foley, a sound effect, a hit, or a scene's sounds. Not voices (voice), and not music, a musical sting included (music).
---

# Sound effects

Sound tells the audience where they are and what just happened. One request makes one cue. A good cue is the sound asked for, at the length asked for: an ambience runs steady with no seam the ear catches, an effect lands where the action lands, and a stinger hits and dies away cleanly. A cue that carries music or mumbled voices nobody asked for, swells where it should sit still, or sounds like another place has failed, however rich it sounds. The user judges by listening.

**Sound and music are separate tasks.** On 2026-11-13 a scene's sound effects and music were made together in one take; the owner replaced that on 2026-12-05: "yes they are separate since the sound is likely using a sound generator like seed-audio, whereas music generators only deal with music." Seed Audio makes music when it is asked to, so every prompt here says plainly that there is no music. Voices are made apart, as the owner set on 2026-11-13, and no reference sound is sent unless the user asks, since the owner keeps requests as simple as possible.

Every prompt follows [prompt roles](../../docs/prompt-roles.md).

## What it carries from the basis

- **The prompt engine's single-prompt mode:** the skill is asked for "a sound-effects prompt from the following", and keeps the owner's wording exactly.
- **Prose apart from settings:** the template's prose is provider-neutral; the endpoint section, filled from fal's saved schema, holds the settings. Seed Audio has no length setting and no negative, so the length and what to leave out are said in the prose. A control the schema does not show is never claimed; it is marked "verify before routing".
- **The standalone anatomy, for a sound:** the output (the kind of cue), the subject (what makes each sound), the space it is heard in, the action over time (its shape), any asset binding (a reference sound, by its role and slot), the constraints (no music, no voices), and the success condition above.
- **The Studio Animation Director's edit and audio plan:** every effect and ambience is placed by its cue time on the edit, and intended silence is kept as a cue of its own. Sound is mixed outside the picture: a cue is made here and laid in at its time.
- **Its duration rule:** when the endpoint cannot be told an exact length, ask for a take that covers the cue with a little to spare, and say which window the edit keeps.

## The request and its inputs

- **What is heard,** in the user's words, as written.
- **The place and the action,** and where the sound is heard from.
- **Its length** in seconds; for a bed, each event's time from the scene's start.
- **What the series never has,** from the user or the series' brief, `codename_<name>/brief_premise.md` in spumcake-originals, such as `no echo`.
- **A reference sound,** only when the user asks, and only a recording they have the right to use.

What the request leaves unsaid, such as the place or the action, is elaborated from the request and the brief, as [prompt roles](../../docs/prompt-roles.md) says; never change what the brief establishes.

## The kinds and their templates

- [Ambience](templates/ambience.md): a steady bed under a place, with no beginning or end, for a loop.
- [Effect](templates/effect.md): one sound, such as a door slamming.
- [Stinger](templates/stinger.md): a short hit that marks a turn, with no melody. A musical sting is music's.
- [Bed](templates/bed.md): a scene's effects on a timeline, in seconds, for voices to be laid over. From old `generate-sound`'s template, with its music taken out.

Restraint: when every shot has a stinger, none of them lands.

## The prompt

What a microphone would hear, in this order:
1. **What it is:** one line naming the kind.
2. **The sources:** what makes each sound, what it is made of, and what it does, as a precise noun and verb, such as `a heavy wooden door slams shut`, never a feeling such as `a scary sound`. At most three sources in a cue; a busy scene is several cues.
3. **The space and distance:** the room's size and surfaces, near or far, such as `far off, in a large stone hall with a long echo`.
4. **The shape over time:** an ambience is steady, with any sparse event and how often; an effect gives its start, the second of its hit, and its tail; a stinger gives its rise, its hit, and a clean end.
5. **The length** in seconds.
6. **What to leave out,** as a plain sentence: no music, no voices or speech, and any sound that belongs to another cue, such as footsteps in an ambience.

Keep it to a few sentences, within the endpoint's 2,048 characters.

**A loop** asks for a sound with no beginning or end, no fade in or out, and no event near either edge. It is a few seconds longer than the loop, so the loop points sit inside steady sound.

**A bed** has one timeline line per event, with its time, for every event the scene holds, on screen or off. Where a voice will be laid over it, the line says `no new sound`, so the bed leaves room. Check the never list against the events: a sound an event makes must not be on it. A bell over a door rang with `no door creak` on the never list, and the door made no sound. Seed Audio put a bell timed at 3.0 seconds at about 3.45 seconds, only faintly above the room (old `generate-sound/SKILL.md:31`). So a sound that must land on its frame is made as its own effect and laid in at its time, and the reply says so.

## Endpoint

**Seed Audio 1.0.** Source: [`endpoints/seed-audio-1.0.json`](endpoints/seed-audio-1.0.json), fal's published schema, from `https://fal.ai/api/openapi/queue/openapi.json?endpoint_id=bytedance/seed-audio-1.0`, read on 2026-12-05.
- `model`: `bytedance/seed-audio-1.0`.
- **Text:** `prompt`, required, at most 2,048 characters, which request-runner sends from the spec's `prompt`. There is no negative and no length setting.
- **Inputs:** `audio_urls`, at most three reference sounds, each at most 30 seconds and 10 MB, called `@Audio1` to `@Audio3` in the prompt, in the order sent, only when the user asks. It takes no video, so a cue cannot follow a shot's picture. `image_url` is not sent.
- **Settings:** `output_format` `"wav"` and `sample_rate` 48000, as the voices are made, so they mix. `voice`, `speed`, `pitch`, `multilingual`, `volume`, and `enable_safety_checker` are left at the schema's defaults.
- **Output:** `audio`, one file, which request-runner files.
- `returns`: `audio`. The spec's endpoint also carries `price_per_minute` 0.1875, fal's price as recorded on 2026-11-13 and still given on 2026-12-05.

## Style guide and brief artifacts

- **A style guide is visual,** so it is not added, unless the user asks for a sound's style in words; then their words go in as given, before what to leave out.
- **From the brief:** a sound the owner liked, such as a place's ambience, is sent as a reference only when the user asks, named by what it is, such as `@Audio1, the harbour's ambience`.

## The spec

A single effect:

```json
{"production": "nano", "skill": "sound-effects",
 "endpoint": {"kind": "fal", "model": "bytedance/seed-audio-1.0", "returns": "audio", "price_per_minute": 0.1875,
              "settings": {"output_format": "wav", "sample_rate": 48000}},
 "prompt": "<the effect template, filled>",
 "references": []}
```
