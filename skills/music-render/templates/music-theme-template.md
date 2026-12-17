# Music, a theme

ACE-Step 1.5 on fal: `fal-ai/ace-step-1.5`. The style in `prompt`, at most 512 characters; the length, tempo, key, and metre in its settings, from the plan. From spumcake-host's `create-music`, in ACE-Step's shape.

## Prompt

```text
{{genre}}: a short theme for {{what_it_belongs_to}}, one simple, memorable melody on {{lead_instrument}} over {{accompaniment}}, stated clearly so it can return, changed, in later cues. {{mood_and_energy}}, {{vocals}}, {{structure_and_ending}}, {{production}}.
```

## Lyrics

`[Instrumental]`, unless the theme is sung; then the user's words in sections, as [the song template](music-song-template.md) marks them.

## Filling it

- `{{genre}}`: genre and era, such as `Gentle folk`.
- `{{what_it_belongs_to}}`: the character, place, or series, as what it is, such as `a calm sea at dawn`. Never its sounds.
- `{{lead_instrument}}`, `{{accompaniment}}`: such as `a solo fiddle`, `soft fingerpicked guitar`.
- `{{mood_and_energy}}`: from the user's words, such as `Calm, open, and unhurried`.
- `{{vocals}}`: `instrumental, no vocals`, or the kind of voice.
- `{{structure_and_ending}}`: such as `stated once, then again an octave higher, ending on a held chord`.
- `{{production}}`: such as `close and warm, light room reverb`.
