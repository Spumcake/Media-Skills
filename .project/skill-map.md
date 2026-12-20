# Skill map

This document shows which file owns each part of prompt work. A skill handles one task; its template supplies the prompt; shared rules and styles keep work consistent.

## Files and responsibilities

- **`skills/<task>/SKILL.md` and linked resources:** what the task is for, the inputs it needs, how to choose a template, task-specific guidance, any tool steps, and what to return.
- **`skills/<task>/templates/`:** endpoint-specific prompts and instructions for filling their slots. A template contains only what is sent and what the agent needs to fill it.
- **`docs/rules.md`:** prompt rules shared by all skills, including the difference between a scene brief and a visual design.
- **`docs/styles/`:** reusable mediums and visual looks, including capture, film-era, animation, and material treatments. An image prompt also takes a design, how things are shaped: the series' style guide, kept beside its brief. `footage-reference` owns genre-specific scene direction, practical-light guidance, and cinematic staging.
- **`docs/scenes/`:** reusable settings, such as a studio, with their light.
- **The series brief:** approved story facts, designs, and results the user wants to keep. It connects work between tasks.
- **Outside Media-Skills:** spumcake-originals' plan-narrative, plan-direction, and plan-task turn a series' premise into story beats, shots, and tasks, each task carrying its request for a Media-Skills skill; request-runner sends each approved request and files its result.

## Follow the handoffs

1. Choose the skill that matches the current task.
2. Use its inputs and decision rules to select a template.
3. Fill the template with the user's scene intent, approved design and references, and only details that no reference provides. Keep the scene brief, design, medium, and camera in their own fields.
4. Return the request and its spec. request-runner handles sending, retries, and records.
5. Put results the user keeps into the series brief. Later tasks can attach them as named references.

A production is a chain of tasks. For example, a character reference can inform a performance clip; selected frames can extend the reference; and those sheets can guide staging and footage. A location reference can inform a flythrough, whose chosen frames update the location reference.

For a film shot, [footage-reference](../skills/footage-reference/SKILL.md) creates the approved still frames; [footage-render](../skills/footage-render/SKILL.md) turns those frames or visual references into footage. Keep still creation and video rendering in their respective skills.

## Keep the boundaries clear

- One skill owns one task. It chooses its template and states why that template fits.
- A template is written for one endpoint. If wording changes for another endpoint, give that endpoint its own template.
- Keep a style in its own file so different tasks can use the same design and medium.
- Name references by what they are. Describe only what they do not show.
- Change template wording only after a user has judged a test. Moving or splitting a template must not change the request it sends.
