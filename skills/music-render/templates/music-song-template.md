# Music, a song

ACE-Step 1.5 on fal: `fal-ai/ace-step-1.5`. The style in `prompt`, at most 512 characters; the lyrics in `lyrics`, listed in the spec's `texts`; the length, tempo, key, and metre in its settings, from the plan, and `vocal_language` for the lyrics' language. From spumcake-host's `create-music`, in ACE-Step's shape.

## Prompt

```text
{{genre}}: a song sung by {{kind_of_voice}}, {{mood_and_energy}}, {{instruments}}, in the sections the lyrics mark, ending {{how_it_ends}}, {{production}}.
```

## Lyrics

```text
[{{section}}]
{{lines, word for word}}

[{{section}}]
{{lines, word for word}}

[{{instrumental section}}]
```

## Filling it

- `{{genre}}`: genre and era, such as `1970s folk song`.
- `{{kind_of_voice}}`: a kind of voice, never a named singer, such as `a breathy female vocal`.
- `{{mood_and_energy}}`, `{{instruments}}`, `{{how_it_ends}}`, `{{production}}`: as in [the cue template](music-cue-template.md).
- The lyrics: the user's words, word for word, each section in square brackets in the order sung, such as `[Verse 1]`, `[Chorus]`, and `[Outro]`, with an instrumental passage as its own section, such as `[Instrumental]`.
