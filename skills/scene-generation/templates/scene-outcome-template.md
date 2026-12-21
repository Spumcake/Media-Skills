# Scene, beat-anchored outcome-led multi-shot

Model-agnostic default template for flagship multi-shot video endpoints (such as Happy Wan) generating a coherent scene (continuous location and block of time) from locked identity references plus approved **`scene-frames`** passed as loose story-beat visual context. When targeting a specific endpoint, apply its required reference-counting syntax (per [the shared rules](../../../docs/rules.md#references)) without adding a rigid shot list or fixed per-shot timestamps.

This prompt tells the model **who and what must stay on model**, **what each story beat feels and looks like** (via loose `scene-frames` and narrative beats), and **what directorial feel and continuity bounds govern the scene**—leaving exact framing, camera moves, transitions, and cut timing to the model.

## Prompt

```text
{{identity_references}}

{{scene_frame_references}}

**Target outcome**
{{outcome}}

**Look and medium**
{{look}}

**Directorial feel**
{{direction_feel}}

**Story arc and bounds**
{{arc_and_bounds}}

**Sound and dialogue**
{{sound}}

**Constraints**
{{constraints}}
```

Omit any empty section and its label.

## Filling it

- `{{identity_references}}`: locked identity & world references (characters, location, props), introduced in send order using the endpoint's counting syntax (e.g., `Image 1 is <role>.`), stating that designs, silhouettes, proportions, coloration, and materials stay locked from first frame to last without describing what the images already show.
- `{{scene_frame_references}}`: optional but strongly recommended (proven in `codename_nano-v1.5c`). Approved `scene-frames` from `scene-reference`, introduced strictly by the story beat each represents (e.g., `Image 6 is the <beat> scene-frame (mood, lighting, and atmosphere of <beat>).`), with an explicit header telling the model **not** to treat them as locked start frames, frozen compositions, or fixed cut timings—draw lighting, mood, environment, and staging feel from them while choosing framing, camera moves, transitions, and rhythm freely. State any explicit continuity override if a historical still has an unintended detail.
- `{{outcome}}`: target scene running time, core emotional trajectory from scene opening to close, and what the viewer must experience—in plain, vivid terms.
- `{{look}}`: acknowledge the look carried by the references, include the series' `brief_style.md` `Style:` block verbatim when preventing photorealistic or off-model drift, and state the scene's light and colour progression (physical sources, un-lifted shadows, real airborne matter).
- `{{direction_feel}}`: draw from the named director guide (in spumcake-originals, `docs/director/<style>.md`)—framing spirit, pacing rhythm, performance temperament, ambient life, lighting motivation, and nameless `Use` phrases from `## 11. Words that carry it`. Express the *feel* and *rules*, never rigid per-shot timestamps and **never** film, director, studio, or IP names from its analogues section.
- `{{arc_and_bounds}}`: the scene's story beats from `brief_narrative.md` and `brief_editor.md` (what happens, what each beat makes the viewer feel, what is true at scene end), plus non-negotiable continuity, entry/exit states for adjacent scenes, and world bounds. **Do not** write `[0s-6s] Shot 1` timestamps or frame-by-frame choreography.
- `{{sound}}`: dialogue policy (spoken, sparse, wordless, or voiceover—quoting exact lines verbatim only when required), ambience/foley character, transition sound bridges from `brief_editor.md`, and music policy (`no non-diegetic music` when keeping audio clean or scoring separately).
- `{{constraints}}`: concrete `Avoid` terms from the director guide and `brief_direction.md` (including avoiding rigid slideshow start-frame locking), plus any endpoint-specific guardrails.

## Notes

- Record `mode: "outcome-led"`, any director guide used, and this template path in `made_with`.
- Keep each scene within one clean single-pass generation window (e.g., ≤ 45 s on Happy Wan) and break longer films into multiple scenes via `plan-edit` (`brief_editor.md`) and `plan-scene` (`scenes/`).
