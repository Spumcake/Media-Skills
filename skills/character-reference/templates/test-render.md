# Test render

Qwen-Image Edit 2511, `image_size` `{"width": 1140, "height": 1472}`. One to three frames of the reference video, each in `image_urls`, named by what it is.

## Prompt

```text
A test render: one full-body image of the character {{action_short}}, on a neutral grey studio background, the whole figure in frame.
References: {{frames}} {{frames_are}} of the character's reference video, for the character's identity, proportions, face, hair, costume, and colours.
Action: {{action}}
Style: {{style}}
Lighting & presentation: {{lighting}}
Constraints: The character exactly as the frames show them. One figure, no text, no background environment.
```

## Style words

Used only when no style guide is given, as in [the first image template](first-image.md).

## Filling it

- `{{action_short}}`: the action in a few words, such as `climbing a stair`.
- `{{frames}}`: each frame's role, joined with commas and "and", such as `Mira's front view, Mira's side view, and Mira's back view`; `{{frames_are}}`: `are frames`, or `is a frame` for one.
- `{{action}}`: one pose or action the character would take, from the user's request or their description, as what can be seen, following the [staging rules](../../../docs/prompt-roles.md#staging): where they face, where they look, what their hands do. Never what the frames already show.
- `{{style}}`, `{{lighting}}`: the words after `Style:` and `Lighting & presentation:` in the style guide, so its two lines appear whole, word for word; with no guide, the style words.

## How it maps to the standalone prompt

- **Output and composition:** the first line.
- **Named asset bindings:** `References:`.
- **Subject's visible state and action:** `Action:`.
- **Style:** `Style:` and `Lighting & presentation:`.
- **Constraints, and the success condition:** `Constraints:`.
