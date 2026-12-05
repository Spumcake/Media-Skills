# Ambience

Seed Audio 1.0: `bytedance/seed-audio-1.0`. No references unless the user asks. From spumcake-host's `create-sound`.

## Prompt

```text
A seamless ambience loop of {{place}}: {{sources}}, heard {{space_and_distance}}. A steady bed of sound with no beginning and no end: no fade in, no fade out, and nothing that stands out near the start or the end. {{sparse_events}} The mood is {{mood}}. {{seconds}} seconds.

No music, no voices or speech, no footsteps or other sounds of action.
```

## Filling it

- `{{place}}`: where it is, from the user's words, such as `a small harbour at night`.
- `{{sources}}`: at most three, each a precise noun and verb, such as `slack water lapping at stone steps, rigging ticking against a mast`.
- `{{space_and_distance}}`: such as `close, from the quay, under an open sky`.
- `{{sparse_events}}`: any rare event and how often, as a sentence, such as `Once, far off, a buoy bell rings.`; otherwise nothing.
- `{{mood}}`: from the user's words, such as `still and cold`.
- `{{seconds}}`: a few seconds longer than the loop.
