# Animal reference sheet

For a character who is an animal, such as a horse: the character sheet's views are a person's, a headless costume view and a face close-up, so an animal takes the technique the owner set for every reference instead, several views of one subject in one image, with the character sheet's background, lighting, and constraints.

## Prompt

```text
Character reference sheet — multiple views of one animal within the same image, on a neutral grey studio background, so the animal is consistent across every view.
Character: {{character}} No one is on it.
{{style}}
Lighting & presentation: Clean, even studio lighting — soft key light from the upper left, gentle fill from the right. Consistent identity, proportions, and tack across all views. Even, neutral grey seamless backdrop.
Constraints: No text, no watermarks, no extra figures, no background environment.
```

## Filling it

- `{{character}}`, `{{style}}`: as [the character sheet](sheet.md) fills them, such as `the pale horse, the horse on the right behind the rider in the house-style still of the rider at the door, as that image shows it.`

## What is kept

The full-body views alone, both sides, the front, and the rear; the close-ups and any cut-off view are cropped away, a tool step saved as `character-reference/crop_<UTC time>/` with `crop.json`, which names the sheet by its exact path and the box kept. The owner, 2026-12-05, cropping the horse's sheet to those four views: "This is about all we need for the horse."
