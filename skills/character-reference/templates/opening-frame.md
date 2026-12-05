# Opening frame

Qwen-Image Edit 2511, `image_size` `{"width": 1664, "height": 928}`, which sets the video's shape. One reference: the first image, the three-view sheet, whole, in `image_urls`, with a role such as `Mira's three-view sheet`.

## Prompt

```text
One full-body image of the character in {{sheet}}, to open a video of them.
The character whole, head to feet, facing the viewer, standing in a relaxed, neutral pose, centred, with room on every side, on a plain neutral grey background.
References: {{sheet}}, for everything about the character: the face as its close-up shows it, and the body and costume as its two full-body views show them.
Style: {{style}}
Lighting & presentation: {{lighting}}
Constraints: One figure, the character exactly as {{sheet}} shows them. No text, no other views, no background environment.
```

## Style words

Used only when no style guide is given, as in [the first image template](first-image.md).

## Filling it

- `{{sheet}}`: the three-view sheet's role, the same words each time.
- `{{style}}`, `{{lighting}}`: the words after `Style:` and `Lighting & presentation:` in the style guide, so its two lines appear whole, word for word; with no guide, the style words.

Nothing about the character's look is written: the sheet shows it.

## How it maps to the standalone prompt

- **Output:** the first line.
- **Subject and visible state, composition, stillness:** the second.
- **Named asset bindings:** `References:`.
- **Style:** `Style:` and `Lighting & presentation:`.
- **Constraints, and the success condition:** `Constraints:`.
