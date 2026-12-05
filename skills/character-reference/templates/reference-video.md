# Reference video

MiniMax H3, image-to-video, `duration` 10, `resolution` `"768P"`. One reference: the opening frame, role `the opening frame`, field `image_url`.

## Prompt

H3's layout: the alignment line exactly as its source gives it, a blank line, then the three sections in order. The motion parts, as [prompt roles](../../../docs/prompt-roles.md#motion) says, go in the description.

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description: [Shot 1] {{style}} A character study of the character in the opening frame, starting exactly as the opening frame shows them. {{actions}} {{acting}} They end {{ending}}. The camera stays locked, framing the whole figure throughout. The character keeps the same silhouette, proportions, face, and costume as the opening frame throughout, on the same plain background.

overall_soundscape: {{sounds}}

non_diegetic_music: N/A
```

## Style words

Used only when no style guide is given, from the owner's working prompt of 2026-11-27:

```text
Style: pre-production CG character render, smooth, sculpted forms. Lighting & presentation: soft, mostly neutral studio lighting with a subtle cool color bias.
```

## Filling it

- `{{style}}`: the style guide's two sections, word for word, on one line; with no guide, the style words above.
- `{{actions}}`, the action order: what moves first, its path and speed, then the next action, about two for each five seconds. A study turns the character slowly through a full circle, so their side, back, and other side show, then moves them a few steps.
- `{{acting}}`: a few clear expressions and one or two gestures, with the eyes, brows, and hands given distinct work. Write what the description says of how they behave as actions that show it.
- `{{ending}}`: the final pose, concrete and reachable in the clip, such as `facing the viewer again, in the opening frame's pose`.
- `{{sounds}}`: the sounds of the action, such as `soft footsteps and the rustle of clothing as the character turns, in a quiet, empty room`. No speech, since nobody is given words.

Never write what the opening frame already shows, such as clothes, colours, or build.

## How it maps to the motion parts

- **Start state:** "starting exactly as the opening frame shows them".
- **Action order and acting:** `{{actions}}` and `{{acting}}`.
- **End state:** `{{ending}}`.
- **Camera:** locked, since the staging carries the study.
- **Continuity:** the anchors named in the last sentence.
