# Spumcake-Skills — overview

Approved by the owner on 2026-12-05: "Approve the three overviews." The house style lines approved the same day: "approve the three overview lines."

Spumcake-Skills is a collection of skills that Claude uses to write prompts for generative endpoints. Each skill turns one request, and the material that comes with it, into a prompt ready to send: a character's reference sheet, a location, a keyframe, a shot. Spumcake-Skills writes the prompt, and request-runner sends it.

## Where it is going

At 1.0, there is a skill for every task a series' test footage needs:

- character, location, and prop references;
- keyframes;
- shot video;
- voice;
- sound effects;
- music.

Given a request and its inputs, Claude follows the task's skill and writes a prompt that request-runner can send unchanged.

## What is always true

- **One skill, one task.** The skill's name is its task, and the task names the folder its requests are kept in.
- **A skill writes prompts; it never sends them.** Sending, retrying, and recording belong to request-runner.
- **The user's wording is used as written.** Material the user supplies goes into the prompt as given.
- **References are named by what they show,** such as "the knight's front view", never "image 1".
- **A rejected result is never used as an input again.**
- **A skill states what its endpoint needs:** the inputs, their order, and the settings the prompt assumes.

## What it will never be

- Not pipeline skills: planning a version, writing a diary, or breaking a brief into a request roll live elsewhere.
- Not Spumcake for Desktop's runtime prompt engine, which is a repository of its own.
- Not the house style: its style guide, rendering, reference image, and concept artwork are in spumcake-originals.

## Words we use

- **Request:** one thing asked of an endpoint, from the ask to its result.
- **Task:** the kind of request a skill handles, and the name of its folder.
- **Prompt:** the text, with its inputs, that a skill writes for one request.
