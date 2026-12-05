# Stinger

Seed Audio 1.0: `bytedance/seed-audio-1.0`. No references unless the user asks. From spumcake-host's `create-sound`. A stinger here is a sound with no melody; a musical sting is the music skill's.

## Prompt

```text
A short stinger for {{the_moment_it_marks}}: {{sources}}, {{space_and_distance}}. {{the_rise}}; one hit {{hit_second}} seconds in, {{the_hits_character}}; then a tail that {{how_it_dies_away}} and ends cleanly in silence. {{seconds}} seconds in all. The mood is {{mood}}.

Only this one sound. No music, no melody, no voices or speech.
```

## Filling it

- `{{the_moment_it_marks}}`: the turn, as what happens, such as `the moment the lamp goes out`.
- `{{sources}}`: at most three, such as `a low metal scrape and a deep thud`.
- `{{space_and_distance}}`: such as `close and dry`.
- `{{the_rise}}`: such as `A quiet scrape rises for a second`, or `No rise: it starts on the hit`.
- `{{hit_second}}`, `{{the_hits_character}}`: the second of the one hit, and how it sounds, such as `sharp and heavy`.
- `{{how_it_dies_away}}`: such as `rings briefly in a large empty space`.
- `{{seconds}}`, `{{mood}}`: the length, and the mood from the user's words.
