# Skill shape

Use this structure to write short, direct instructions for an agent. Keep task decisions in the skill, prompt wording in templates, shared rules in `docs/rules.md`, reusable mediums in `docs/styles/`, reusable scenes in `docs/scenes/`, and endpoint schemas in `docs/endpoints/`.

## Folder and name

Each skill lives in `skills/<task>/` with a `SKILL.md` and a `templates/` folder. The frontmatter `name` matches `<task>`; request-runner uses it as the task folder name.

## Write the skill

Use this order:

1. **Description:** three short sentences: what the skill produces, when to use it, and what it does not cover.
2. **Title and purpose:** use the skill name as the title, then one sentence saying why the task matters.
3. **Input:** name the required user material, files, brief details, and references. If a required input is missing, say which one and stop.
4. **Method:** tell the agent how to choose an approach or template and what steps to follow. State current decisions directly. Link to a template instead of repeating its prompt, slot definitions, or examples.
5. **Styles and references:** for image work, name the design and medium each template takes, where they go, and which approved artifacts to attach. Follow [the shared rules](../docs/rules.md#apply-styles).
6. **Endpoint:** for each endpoint, link its source file and state its ID, text fields, input fields and order, limits, settings, output, and price when known. Do not rely on memory.
7. **Return:** say exactly what the agent hands back. Include a concise spec example for request-runner when the skill creates requests.
8. **Check:** end with a check the agent can perform on the result or handoff.

Use task headings such as `Input`, `Method`, `Return`, and `Check`. Add headings like `Styles` or `Endpoint` when the work needs them. Keep the skill under about 1,000 words. Do not include dated history, owner quotes, origin stories, or project-specific failures; express the current rule and the reason it matters in plain language.

A skill that creates context for another task, such as [interpret-media](../skills/interpret-media/SKILL.md), has no endpoint or request spec.

## Write templates

Each template in `templates/` is for one endpoint. It holds the prompt that endpoint receives, its fixed words, its slots, and how to fill them. When a task uses more than one endpoint, give each endpoint its own template. The skill says which one to use and why; it does not repeat the template's content.

Use the user's words as given. Name each reference by what it is. Add only details no input file provides. Keep a template's wording unchanged until a user has judged a test; moving or splitting it must not change what it sends.

## Use styles and briefs

Image and footage prompts keep four parts distinct:

- **Scene brief:** the specific moment or purpose the image should carry, taken from the user's request or approved story material.
- **Design:** the shapes, proportions, and colours of things: the series' style guide or an approved reference.
- **Medium:** how materials are drawn or rendered.
- **Camera:** how the image is captured, such as its lens, film, focus, and exposure.

Templates name and place these parts. Keep mediums in `docs/styles/` and link to the exact file and section. Voice, sound-effects, and music skills do not use visual design or medium unless the user asks for a sound's style in words.

The series brief is `codename_<name>/brief_premise.md` in spumcake-originals. Read it before preparing a series request. It holds the approved story details and artifacts; the series' style guide is often beside it, in `context/style-guide.md`.

## Return a spec

A skill that prepares a request returns a spec, as [the rules](../docs/rules.md#return-a-spec) say.
