# Location flythrough, MiniMax H3 Max

The owner's words set it: one flythrough of the location showing both its exterior and its interior, so they cannot drift apart, with no motion blur. H3 Max's one fixed syntax counts each reference: "Image 1 is …".

## Prompt

```text
Image 1 is {{reference}}. One continuous flythrough of {{place}}, outside and in, as {{reference}} shows it, the same from the first frame to the last. No one is in it. [0s-6s] {{outside}} [6s-9s] {{entry}} [9s-15s] {{inside}} The camera moves slowly and steadily, in one unbroken shot. Each frame crisp, with no motion blur and no smear.
```

## Filling it

- `{{reference}}`: the location reference sheet's role, such as `the keeper's hall's location reference sheet`.
- `{{place}}`: the place's name, such as `the keeper's hall`.
- `{{outside}}`, `{{entry}}`, `{{inside}}`: where the camera moves and what it passes, one sentence each: around the outside, through the way in, then through the inside. They describe camera movement only, never a story moment. For a place the story never goes inside, such as a village, the inside is the place from within, as its location reference sheet shows it, and the camera never enters a building.
