# Bed

Seed Audio 1.0: `bytedance/seed-audio-1.0`. No references unless the user asks. From old `generate-sound`'s template, which made a scene's effects and music together; the owner made them separate tasks on 2026-12-05, so the music is taken out.

## Prompt

```text
One continuous {{seconds}}-second scene in {{place}}, heard from {{where}}: sound effects only, with no music and no voices at all. Timeline, in seconds:
{{timeline}}
Nothing else: no music, no voices, no breathing, {{never}}.
```

## Filling it

- `{{seconds}}`, `{{place}}`, `{{where}}`: the scene's length, where it is, and where it is heard from.
- `{{timeline}}`: one line per event or stretch, in the order heard, timed from the scene's start, with a line for every event the scene holds, on screen or off, such as `0.0 to 3.0: rain taps steadily on a tin roof, close overhead. Under everything, the whole time: the low hum of a fridge across the room.` Where a voice will be laid over the bed: `3.0 to 6.3: no new sound; the room only.`
- `{{never}}`: what the series never has, such as `no echo`. It never names a sound an event in the scene makes.
