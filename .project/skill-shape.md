# Skill shape

Use this structure to write short, direct instructions for an agent. Keep task decisions in the skill, prompt wording in templates, shared rules in `docs/rules.md`, and reusable looks in `docs/styles/`.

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

Image and footage prompts use two reusable parts:

- **Design:** the shapes, proportions, and colours of things.
- **Medium:** how the image is drawn or rendered, including its finish and how light behaves.

Keep each in `docs/styles/` and link to the exact file and section. Voice, sound-effects, and music skills do not use visual design or medium unless the user asks for a sound's style in words.

The series brief is `codename_<name>/brief_premise.md` in spumcake-originals. Read it before preparing a series request. It contains the series' design and approved story details and artifacts.

## Return a spec

A skill that prepares a request returns a spec as JSON outside any repository. The prompt is exactly what will be sent. The spec records the skill, templates, endpoint, settings, references and their roles, and visual design and medium when used.

```json
{"production": "nano", "skill": "character-reference",
 "made_with": {"skills": ["character-reference"], "templates": ["character-reference/templates/reference-sheet-template.md"],
               "design": "the series' style guide", "medium": "CG"},
 "endpoint": {"kind": "fal", "model": "bytedance/seedream/v5.5/edit", "returns": "image", "price_per_request": 0.03,
              "settings": {"image_size": {"width": 1536, "height": 864}, "num_images": 1,
                           "output_format": "png", "enable_safety_checker": true}},
 "prompt": "<the prompt exactly as it will be sent>",
 "references": [{"file": "<image path>", "role": "<what the image is>", "field": "image_urls"}]}
```

request-runner checks a spec with `request.py plan` before it is handed over. A send waits for the user's approval; the skill does not send, retry, or record requests.
