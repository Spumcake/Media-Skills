# Footage, from references

MiniMax H3 Max, reference-to-video: `minimax/h3-max/reference-to-video`. The references define who and what is in the footage; an optional start frame in `image_url` opens it, an optional end frame in `end_image_url` ends it, and an optional cue track in `target_audio_url` times it.

The prompt is the prompt engine's motion prompt, as in [the footage template](footage-from-frames-template.md), with this route's measured timing: ranges, cues, and enough references.

## Prompt

H3 Max has no fixed layout. Its one fixed syntax counts each reference: its source says to refer to each "by their modality and order in the reference lists". So each reference is introduced once with its count, then called by its role everywhere else, as [the rules](../../../docs/rules.md#references) keeps an endpoint's counting syntax.

```text
{{introductions}} {{opening}} {{keep}} {{motion}} {{ranges}} {{camera}} {{ending}}{{final}}{{sounds}}

{{design}}
```

With no design, `{{design}}` is `Keep the look of {{a reference}}.`

## Filling it

- `{{introductions}}`: one sentence for each reference, in the order sent, with the endpoint's count for its kind and its role: `Image {{n}} is {{role}}.`, `Video {{n}} is {{role}}.`, `Audio {{n}} is {{role}}.`, counting each kind from one. Nothing a reference shows is described.
- `{{opening}}`: with a start frame, `The footage opens exactly on the start frame.`; without one, the framing and only what no reference shows of the place.
- `{{keep}}`: each character by name and the roles that show them, such as `The keeper is as the keeper's character sheet and the keeper's side view show them, the same from the first frame to the last.`
- `{{motion}}`: with a motion reference, `The motion reference is guidance for the motion and its timing, never for its look.`; otherwise empty.
- `{{ranges}}`: every thing that moves, the place's and each character's, timed as ranges across the whole shot, saying what happens and what does not, such as `[0s-3s] The hatch stays shut and still. [3s-4s] At the 3-second mark, the hatch swings open.` Each range carries the [footage template](footage-from-frames-template.md)'s beats and acting, and agrees with the motion reference and the cues. Staging follows the [staging rules](../../../docs/rules.md#staging).
- `{{camera}}`: one sentence, such as `The camera stays still for the whole shot.`
- `{{ending}}`: the ending composition; with an end frame, `The footage ends exactly on the end frame.`
- `{{final}}`: for a final render only, ` Each frame crisp, with no motion blur and no smear.`
- `{{sounds}}`: H3 Max makes the footage's sound too, so ` Its sound is `, then the ambience and the sounds of the action, as [the footage template](footage-from-frames-template.md)'s `{{sounds}}` takes them, and ` with no music.` unless the user asks for a score.
- `{{design}}`: the design, word for word.

## The references

The references define each character on this route, so send enough: the character at the shot's key poses and expressions, with turnaround views. As the user set on 2026-11-15, two standing front views of a character were not enough. All references together are at most 12 files.

## The cue track

A sharp sound at each timed event, with nothing sharp before it, from the user or sound-effects. Measure its cues before sending it, and check each against its range:

```sh
ffmpeg -i <cue track> -af silencedetect=noise=-40dB:d=0.3 -f null - 2>&1 | grep silence_end
```
