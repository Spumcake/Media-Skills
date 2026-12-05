# Effect

Seed Audio 1.0: `bytedance/seed-audio-1.0`. No references unless the user asks. From spumcake-host's `create-sound`.

## Prompt

```text
A single sound effect: {{source_and_action}}, heard {{space_and_distance}}. {{how_it_starts}}; the main hit comes {{hit_second}} seconds in; then {{how_it_dies_away}}. {{seconds}} seconds, with silence after the tail.

Only this one sound. No music, no voices or speech, no background ambience.
```

## Filling it

- `{{source_and_action}}`: what makes the sound and what it does, such as `a heavy wooden door slams shut in its frame`.
- `{{space_and_distance}}`: such as `close, in a small room with plaster walls`.
- `{{how_it_starts}}`: such as `A short swing of air as the door moves`.
- `{{hit_second}}`: the second of the hit inside the take, such as `0.5`.
- `{{how_it_dies_away}}`: such as `the latch rattles once and a short room echo fades`.
- `{{seconds}}`: from just before the sound to the end of its tail.
