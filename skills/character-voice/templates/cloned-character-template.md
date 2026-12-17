# A spoken line, in a cloned voice

Seed Audio 1.0: `bytedance/seed-audio-1.0`. One line, one take, voice only. One reference: the speaker's clip, at most 30 seconds, in `audio_urls`, its role naming whose voice it is, such as `Ada's voice clip`. Seed Audio takes no transcript. Used only with the speaker's consent, as the user confirmed.

## Prompt

The speech template's opening, then the clip, bound by the endpoint's own mention, `@Audio1`, and named by its role:

```text
Voice only, no sound effects and no music. Speak in the voice of @Audio1, {{clip_role}}: the same speaker, pitch, timbre, and accent. {{non_verbal_before}}{{delivery}}: "{{line}}"{{non_verbal_after}}
```

## Filling it

- `{{clip_role}}`: the clip's role, in those very words.
- `{{non_verbal_before}}`, `{{delivery}}`, `{{line}}`, and `{{non_verbal_after}}`: as in [the speech template](described-character-template.md#the-line).
