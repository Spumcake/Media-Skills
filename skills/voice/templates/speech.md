# Speech

Seed Audio 1.0: `bytedance/seed-audio-1.0`. One line, one take, voice only. No references.

## Prompt

Old `generate-voice`'s template, which made the take the owner kept on 2026-11-13, word for word:

```text
Voice only, no sound effects and no music. {{voice}} {{non_verbal_before}}{{delivery}}: "{{line}}"{{non_verbal_after}}
```

## Filling it

- `{{voice}}`: the speaker's voice description, word for word, as the brief holds it or [the design template](design.md) wrote it, ending with a full stop.
- `{{non_verbal_before}}`: a voice sound before the line, when the user asks for one, as a sentence followed by a space, such as `A short breath in. `; otherwise nothing.
- `{{delivery}}`: how the line is said, leading into its words, such as `Quietly and quickly, almost to herself, rising on the last word`. With no note, `Spoken plainly, at conversational volume`.
- `{{line}}`: the line, word for word, as [the skill](../SKILL.md#the-prompt) says.
- `{{non_verbal_after}}`: a voice sound after the line, when the user asks for one, such as ` Then a short, quiet laugh.`; otherwise nothing.
