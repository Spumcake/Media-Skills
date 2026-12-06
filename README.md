# Spumcake-Skills

Spumcake-Skills is a collection of skills that Claude uses to write prompts for generative endpoints, from [Spumcake](https://spumcake.tv), an AI-native entertainment and technology company. Each skill turns one request, and the material that comes with it, into a prompt ready to send: a character's reference sheet, a location, a board frame, a piece of footage, a sound. Spumcake-Skills writes the prompt, and request-runner sends it.

- **One skill, one task.** The skill's name is its task.
- **A skill writes prompts; it never sends them.** Sending, retrying, and recording belong to request-runner.
- **The user's wording is used as written.**
- **References are named by what they show,** such as "the knight's front view", never by a number, and never described again in words.
- **A rejected result is never used as an input again.**
- **A skill states what its endpoint needs:** the inputs, their order, and the settings.

## The skills

| Skill | Writes |
|---|---|
| [character-reference](skills/character-reference/SKILL.md) | a character's reference sheet, three views on a grey studio background, and later their poses and expressions, from frames of their test footage, stitched below it |
| [location-reference](skills/location-reference/SKILL.md) | a place's reference sheet, outside and inside in one image, and later a more consistent one stitched from frames of its flythrough |
| [prop-reference](skills/prop-reference/SKILL.md) | a prop's reference sheet, several views in one image |
| [character-footage](skills/character-footage/SKILL.md) | a character's test footage: their personality in motion, from the waist up, with no camera movement |
| [location-flythrough](skills/location-flythrough/SKILL.md) | a place's flythrough: one continuous video, outside and then in, with no motion blur |
| [interpret-artwork](skills/interpret-artwork/SKILL.md) | a liked artwork's moment, staging, light, colour, and mood, as a template a style guide and a rendering are put into |
| [line-art](skills/line-art/SKILL.md) | line drawings for planning: board and animatic frames |
| [footage-render](skills/footage-render/SKILL.md) | a piece of footage, from its start frame and an end frame for a camera move, or from references |
| [voice](skills/voice/SKILL.md) | a voice line |
| [sound-effects](skills/sound-effects/SKILL.md) | sound effects, with no music |
| [music](skills/music/SKILL.md) | music alone |

The house style's skills, its style guide, rendering, reference image, and concept artwork, live in Spumcake's private spumcake-originals repository.

## How they combine

Ask: "Make the keeper's character reference." Claude follows character-reference: her three-view sheet. character-footage then shows her in motion, and from the frames you choose, character-reference stitches her poses and expressions below her sheet. A place goes the same way: its sheet, its flythrough, and a new reference stitched from the flythrough's frames. Start frames are made from those references.

A result you like goes into the series' brief. Later requests send it as an input, named by what it shows, and never describe it again. A character's sheet becomes a reference for line-art's board frames, a board frame becomes footage-render's start frame, and voice, sound-effects, and music write each part of the same scene's sound.

## Documents

- [The overview](docs/overview.md): what Spumcake-Skills is and where it is going.
- [Skill shape](docs/skill-shape.md): what every skill holds, and the request it hands to request-runner.
- [Prompt roles](docs/prompt-roles.md): the rules every skill shares.

## Using them

Link a skill's folder into Claude's skills folder, and every session finds it:

```sh
ln -s "$PWD/skills/character-reference" ~/.claude/skills/character-reference
```

## Licence

Spumcake-Skills is licensed under the [Apache License 2.0](LICENSE).
