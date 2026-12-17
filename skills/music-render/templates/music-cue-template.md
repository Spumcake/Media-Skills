# Music, a cue

ACE-Step 1.5 on fal: `fal-ai/ace-step-1.5`. The style in `prompt`, at most 512 characters; the length, tempo, key, and metre in its settings, from the plan, and `lyrics` `[Instrumental]`. From spumcake-host's `create-music`, in ACE-Step's shape.

## Prompt

```text
{{genre}}: a score cue under {{what_happens}}, {{mood_and_energy}}, carried by {{instruments}}, instrumental, no vocals. {{structure}}, ending {{how_it_ends}}, {{production}}.{{theme}}
```

## Filling it

- `{{genre}}`: genre and era, such as `Quiet orchestral score`.
- `{{what_happens}}`: the scene, as what happens in it, never its sounds, such as `a slow walk along an empty pier`.
- `{{mood_and_energy}}`: such as `uneasy, slowly tightening`.
- `{{instruments}}`: such as `low strings and a soft piano`.
- `{{structure}}`: its sections, with where it builds, peaks, or turns, in seconds, such as `Starts sparse, builds from 8 seconds, turns at 20 seconds`.
- `{{how_it_ends}}`: such as `on a held chord`, or `stopping dead`.
- `{{production}}`: such as `wide hall reverb`.
- `{{theme}}`: for a cue built on a theme, its melody in words and how this cue changes it, such as ` Built on the keeper's theme, a rising five-note figure, now slower, on a single cello.`; otherwise nothing.
