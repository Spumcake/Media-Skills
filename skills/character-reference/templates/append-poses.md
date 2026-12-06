# Append, part 1: three body poses

Seedream 5.5 edit, `image_size` `{"width": 1536, "height": 864}`, with the character's reference first in `image_urls`, then the chosen frames of their character test footage, at most 10 images in all.

## Prompt

```text
Three full body poses of {{character}}, side by side, as {{reference}} shows {{them}}, based on {{frames}}, on the same grey background as {{reference}}. No text or labels.
```

## Filling it

- `{{character}}`, `{{them}}`: the character's name and pronoun.
- `{{reference}}`: the existing reference's role, such as `the keeper's character reference sheet`.
- `{{frames}}`: each frame by what it shows, joined with commas and "and", then where they come from, such as `the frame of the keeper calm, looking ahead, and the frame of the keeper's small, sad smile, from the keeper's character test footage`.
