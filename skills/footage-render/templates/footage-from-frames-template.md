# Footage, from its frames

MiniMax H3, image-to-video: `minimax/h3/image-to-video`. The start frame in `image_url`, role `the start frame`; for a camera move, the end frame in `end_image_url`, role `the end frame`; a cue track, when there is one, in `target_audio_url`.

The prompt is the prompt engine's motion prompt, laid out in H3's syntax: the starting read, who or what drives the action, the beats in order, the acting, secondary movement, the camera, what stays stable, and a concrete ending, then the sound. It describes what changes and nothing the start frame shows.

## Prompt

The alignment line exactly as its source gives it, a blank line, then the three sections in order.

```text
{{alignment}}

integrated_multimodal_description: [Shot 1] {{design}} The footage opens exactly on the start frame. {{continuing}}{{action}} {{acting}} {{secondary}} {{camera}} {{stable}} {{ending}}{{final}}{{shots}}

overall_soundscape: {{sounds}}

non_diegetic_music: {{music}}
```

## The alignment line

From minimax-h3-workflows' `prompt-skills/minimax-h3-fal-video.md`, "The alignment line", kept exactly:

- **The start frame alone:**

  ```text
  For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
  ```

- **The start frame and the end frame,** with `N` the last shot's number, 1 for one shot, and `S.SS` the clip's length:

  ```text
  How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
  ```

  `S.SS` for each `duration`, from the same source: 5 is 5.17, 6 is 6.58, 7 is 7.29, 8 is 8.00, 9 is 9.42, 10 is 10.13, 11 is 11.54, 12 is 12.25, 13 is 13.67, 14 is 14.38, and 15 is 15.08.

## Filling it

- `{{design}}`: the design, word for word. With none, the medium's words for video, such as [2D animation's](../../../docs/styles/medium/2d-animation.md#on-video).
- `{{continuing}}`: for a continuation only, the incoming state from the previous footage's handoff: `The start frame is the last frame of the footage before this one: {{handoff}}, and that motion carries on at the same pace. `
- `{{action}}`: who or what drives the action, then the beats in the order they happen: which part moves first, its path and speed, anticipation, contact and reaction, and follow-through. One or two actions for each five seconds. Time an event in the prose, such as `as the keeper reaches the landing`, never as a range, which H3's rules forbid. Staging follows the [staging rules](../../../docs/rules.md#staging).
- `{{acting}}`: where visible, distinct work for the eyes, brows, torso, hands, and feet, and the expression with its strength. Spoken words only when the user gives them, verbatim: `(S1), a man in his sixties with a low, rough voice, says <d>[English] Mind the step.</d>`.
- `{{secondary}}`: movement the action or the place causes, such as a coat's hem swinging, kept smaller than the action; or empty.
- `{{camera}}`: one sentence in H3's terms, a motion type with its amplitude and speed, such as `The camera pedestals up with small amplitude at slow speed, following the keeper.` Lock it, `The camera stays static.`, when the staging carries the beat. One move is safest.
- `{{stable}}`: what must not drift, named as it is in the start frame and never described, such as `The keeper, the stair, and the rail stay exactly as the start frame shows them.`
- `{{ending}}`: the ending composition, reachable within the clip: the final pose, where the moved objects are, and a settling beat when the cut needs one. With an end frame, `The footage ends exactly on the end frame.`
- `{{final}}`: for a final render only, ` Each frame crisp, with no motion blur and no smear.`
- `{{shots}}`: further shots only when asked for, each ` [Shot 2] At 00:03.500, the camera cuts to ...`, at increasing times inside the clip.
- `{{sounds}}`: one to four sentences: the ambience, the sounds of the action, and sounds without words, such as breathing. With a cue track sent, the sounds it holds at their times. `N/A` only for a silent clip.
- `{{music}}`: `N/A`, unless the user asks for a score: its instruments, tempo, and dynamics.

## Length

`duration` is whole seconds, 5 to 15. When the edit needs less, or a length between, request the shortest duration that covers it, direct the beat inside the window the edit keeps, and hold still for the rest. Give the retained window in the reply, such as `keep 0.50 s to 3.75 s`, never in the prompt.

## The handoff

After the prompt, the reply records the footage's ending state for the next shot: screen direction, eyeline, the action's phase, which hand holds what, moving parts' states, and the light. A continuation's `{{handoff}}` is written from it.
