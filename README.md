# Media-Skills

Media-Skills gives agents task-specific instructions for preparing creative prompts and handoffs. Each skill says what it needs, which template to use, and how to return the request; its templates hold the prompts. Before a send, show the exact prompt and request details inline in chat, then wait for explicit approval of that version. Tool output, local files, links, and plan hashes are not user-visible approval. Request-runner sends approved requests; show progress in chat, each generated image inline, and a chat-accessible HTML report link.

## Plan the work

Start from what needs to be achieved, not from a skill. Look in [the strategies](docs/strategies/) for one that reaches that goal, and follow it. If none does, build your own: read the descriptions of the available skills, which say what each one makes, when to use it, and what it is not for, and chain them so that each result becomes the next task's input. Give each task to the skill whose description fits it.

## Keep the look consistent

A series keeps one look through its style guide: the design every image prompt carries, meaning how its shapes, proportions, and colour are designed. The user supplies it, as a file they give or point to on the file system, often beside the series' brief. Use the style guide the user names; if you can't find it, ask the user where it is. Put its words, unchanged, in the template's design slot. The template defines that slot's name. A scene brief says what this particular image should carry; it does not replace the design. Medium and camera wording comes from the reusable blocks in [the styles](docs/styles/) and the skill. Copy the selected blocks unchanged into their template slots for every render. A request may choose a different existing block, but does not rewrite one; when no block fits, propose a reusable style change.

## Carry results forward

Put each result the user likes into the series' brief. Later tasks attach it as a reference, named by what it is and never described again. Never reuse a result the user rejected.

## Supporting files

- [Shared rules](docs/rules.md) apply to every skill.
- [Styles](docs/styles/) hold the reusable mediums, [scenes](docs/scenes/) reusable settings such as a studio, and [endpoints](docs/endpoints/) one saved schema per endpoint.
- [Strategies](docs/strategies/) chain skills to reach a larger goal.
- Each skill's `templates/` folder holds its prompts and how to fill them.
- [Skill map](.project/skill-map.md) explains how the files fit together; [skill shape](.project/skill-shape.md) defines how a skill is written.
- [Film style guides](.project/film-style-guides.md) says how a series' style guide is written: design only, never a medium.

## Install a skill

Link its folder into Claude's skills directory:

```sh
ln -s "$PWD/skills/<skill-name>" ~/.claude/skills/<skill-name>
```

Media-Skills is licensed under the [Apache License 2.0](LICENSE).
