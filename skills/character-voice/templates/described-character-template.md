# A spoken line, in a described voice

## The line

Seed Audio 1.0: `bytedance/seed-audio-1.0`. One line, one take, voice only. No references.

### Prompt

Old `generate-voice`'s template, which made the take the owner kept on 2026-11-13, word for word:

```text
Voice only, no sound effects and no music. {{voice}} {{non_verbal_before}}{{delivery}}: "{{line}}"{{non_verbal_after}}
```

### Filling it

- `{{voice}}`: the speaker's voice description, word for word, as the brief holds it or [the design template](#designing-the-voice) wrote it, ending with a full stop.
- `{{non_verbal_before}}`: a voice sound before the line, when the user asks for one, as a sentence followed by a space, such as `A short breath in. `; otherwise nothing.
- `{{delivery}}`: how the line is said, leading into its words, such as `Quietly and quickly, almost to herself, rising on the last word`. With no note, `Spoken plainly, at conversational volume`.
- `{{line}}`: the line, word for word, as [the skill](../SKILL.md#the-prompt) says.
- `{{non_verbal_after}}`: a voice sound after the line, when the user asks for one, such as ` Then a short, quiet laugh.`; otherwise nothing.

## Designing the voice

Writes a designed voice, which then fills `{{voice}}` in [the speech template](#the-line) for each line of the voice test. It is not a request on its own.

### Description

Two or three sentences, most important first:

```text
{{who_and_age}}: {{pitch_and_timbre}}, {{accent}}, {{pace}}. {{temperament_and_manner}}.
```

### Filling it

From the user's words about the voice, each kept as given, and what they say of the character:
- `{{who_and_age}}`: who the speaker is, their age range, and their gender presentation, such as `A night-shift baker in his thirties`.
- `{{pitch_and_timbre}}`: the voice's register and grain, such as `a light, slightly husky tenor`.
- `{{accent}}`: such as `a soft Scottish accent`.
- `{{pace}}`: such as `quick and clipped`.
- `{{temperament_and_manner}}`: how they speak, such as `Warm and teasing, never raises his voice`.

A kind of voice, never a named actor or any other real person. Show the description to the user before the voice test.
