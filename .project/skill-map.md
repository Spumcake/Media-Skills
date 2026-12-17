# Skill map

This document shows which file owns each part of prompt work. A skill handles one task; its template supplies the prompt; shared rules and styles keep work consistent.

## Files and responsibilities

- **`skills/<task>/SKILL.md`:** what the task is for, the inputs it needs, how to choose a template, any tool steps, and what to return.
- **`skills/<task>/templates/`:** endpoint-specific prompts and instructions for filling their slots. A template contains only what is sent and what the agent needs to fill it.
- **`docs/rules.md`:** prompt rules shared by all skills.
- **`docs/styles/`:** reusable mediums, how an image is drawn or rendered. An image prompt also takes a design, how things are shaped: the series' style guide, kept beside its brief.
- **The series brief:** approved story facts, designs, and results the user wants to keep. It connects work between tasks.
- **Outside Media-Skills:** a request roll breaks a larger ask into tasks; request-runner sends each approved request and files its result.

## Follow the handoffs

1. Choose the skill that matches the current task.
2. Use its inputs and decision rules to select a template.
3. Fill the template with the user's wording, approved references, and only details that no reference provides.
4. Return the request and its spec. request-runner handles sending, retries, and records.
5. Put results the user keeps into the series brief. Later tasks can attach them as named references.

A production is a chain of tasks. For example, a character reference can inform a performance clip; selected frames can extend the reference; and those sheets can guide staging and footage. A location reference can inform a flythrough, whose chosen frames update the location reference.

## Keep the boundaries clear

- One skill owns one task. It chooses its template and states why that template fits.
- A template is written for one endpoint. If wording changes for another endpoint, give that endpoint its own template.
- Keep a style in its own file so different tasks can use the same design and medium.
- Name references by what they are. Describe only what they do not show.
- Change template wording only after a user has judged a test. Moving or splitting a template must not change the request it sends.
