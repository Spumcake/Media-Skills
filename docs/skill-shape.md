# Skill shape

What every Spumcake-Skills skill holds. Its rules are in [prompt roles](prompt-roles.md), which opens with the basis every skill is built on; a skill points to them and never repeats them.

## How a skill is asked

As the prompt engine is: "produce a ___ prompt from the following", such as "produce a character-reference prompt from the following", then the material. The skill writes that prompt and its spec, and returns them directly.

## The folder

`skills/<task>/`, holding `SKILL.md` and a `templates/` folder with one file per prompt. A skill whose endpoint has no field file in a model family's workflow repository also keeps fal's published schema for that endpoint in its folder, as its source.

## SKILL.md

**Front matter:** `name`, the task, which is also the folder request-runner files the skill's requests under, `src/prod_<codename>/<task>/`; and `description`, what it writes, when to use it, and what it is not for.

**Then these sections:**

1. **The request and its inputs,** such as the user's words, files, a style guide, and the brief's artifacts. When a file is missing, it says which and stops.
2. **What it carries from the basis:** which parts of the prompt engine, the Studio Animation Director package, Matteo AI's method, and the Jack Kennedy workflow it is built on.
3. **The steps,** for a skill that makes more than one request. Each step is one request, or a plainly stated tool step, such as an `ffmpeg` command.
4. **Templates:** which template each request fills, and what each slot takes.
5. **The endpoint section,** one per endpoint, kept apart from the prompt prose: its source file by path, never memory; the endpoint id; its text fields; its inputs, with their fields, order, and limit; and its settings, with the values sent and the source's fixed arguments.
6. **Style guide and brief artifacts:** where the guide goes in this skill's prompts, and which brief artifacts it sends under what roles, as [prompt roles](prompt-roles.md#style-guides) says.
7. **The spec,** an example handed to request-runner.

## Templates

A template holds prompt prose only, its fixed words and its `{{slots}}`; settings stay in the endpoint section. Slots take the user's words as given, the names of the files sent, and only what no file shows. A template written from the owner's own prompt keeps their words exactly. Where an endpoint needs its own prompt layout, as MiniMax H3 does, the template follows it. A template is written for one endpoint, and its heading names it; another endpoint gets its own template, since wording tuned on one model does worse on another. The owner, 2026-12-05: "It works for seedream but the version we had when we started this session worked better for GPT, so the templates should be endpoint opinionated."

**An image template** is the prompt engine's standalone prompt, in the Jack Kennedy prompt's sections where a part needs more than a phrase:
1. the output: what the image is, its sheet line;
2. the subject and its visible state;
3. the composition;
4. the action, or stillness;
5. the style: `Style:` and `Lighting & presentation:`, from the style guide, or the template's own words, marked, when no guide is given;
6. the named asset bindings: each file by its role, and what to take from it;
7. `Constraints:`;
8. the success condition, such as one consistent character across every view.

**A motion template** holds the engine's motion parts, as [prompt roles](prompt-roles.md#motion) says: the action order, the start and end states, acting or mechanics, the camera, and continuity.

## Style guides and briefs

- **A style guide is visual.** Image and footage skills use it; voice, sound-effects, and music do not, unless the user asks for a sound's style in words.
- **A series' brief** is `codename_<name>/brief_premise.md` in spumcake-originals. Style guides and liked artifacts the owner added are in it, or beside it, as the brief says. Read the brief before writing a series' request.

## The spec

A skill ends by handing request-runner a spec, a JSON file written outside any repository.

```json
{"production": "nano", "skill": "character-reference",
 "endpoint": {"kind": "fal", "model": "openai/gpt-image-2.6/sunburst/edit", "returns": "image",
              "settings": {"image_size": {"width": 1680, "height": 960}, "quality": "high", "num_images": 1}},
 "prompt": "the prompt, exactly as it will be sent",
 "references": [{"file": "/path/to/frame-003.png", "role": "the keeper's front view", "field": "image_urls"}]}
```

- **`production`:** the series' codename, or `nano` for a test; **`skill`:** the task.
- **`endpoint`:** `kind` `fal`; `model`, the endpoint id; `settings`, only fields from its source; `returns`, `image`, `video`, or `audio`; and, optionally, `price_per_minute`, from the endpoint's named source, which request-runner reads with the `duration` setting to estimate an audio or video request.
- **Outputs:** request-runner files only a top-level `image`, `video`, or `audio`, or a top-level `images`, `videos`, or `audios` list. A model that nests its takes, such as ACE-Step 1.5, is asked for one output per request.
- **`prompt`:** exactly as sent, with any style guide in it.
- **`references`,** in the order sent, each with its `file`, relative to the production or absolute; its `role`, the name the prompt calls it by; and its `field`, the endpoint's key.
- **`texts`,** optional: setting keys whose values are texts sent, such as `["lyrics"]`, quoted in every report.

Each spec passes `python3 <request-runner>/request.py plan <spec>`, which sends nothing, with no warning about an unnamed reference, except where a template is the owner's own prompt word for word and names no file, as character-reference's test renders and sheet are. A send waits for the owner's yes to its cost; a skill never sends, retries, or records.

A skill that writes context rather than a request, as interpret-artwork does, has no endpoint section and no spec.
