# Staging, GPT Image 2.6

A character placed into a place's concept painting, then relit by one light. On GPT Image 2.6 Sunburst's edit endpoint, `openai/gpt-image-2.6/sunburst/edit` on fal, with the place's painting first, then each character's reference.

Title, in the reply only: `CONCEPT: {{moment}}, staging`

## Prompt

The owner's approved prompt of 2026-11-12 in sections. Each image is named instead of numbered, and one clause describing the character reference is cut, both under the owner's rules of 2026-11-27; every other word is theirs.

```text
Concept artwork: Place {{who}} into {{place_painting}}: {{where_and_what}}.
Size: {{scale}}
Painting: Paint {{each}} in the simplified shapes of {{character_ref}}, but with the brush size of {{place_painting}}: the same size of brushstroke across the whole painting, on {{them}} as on {{nearby_objects}}, so {{they}} {{has}} no more detail than anything else in the {{room}}. {{shading}} {{They}} {{is}} painted, not cel-shaded: each area keeps the loose brushstrokes and slight changes of colour of the painting around {{them}}, and the edge between light and shadow is a brushed edge, neither a smooth gradient nor a hard, clean line.
Light: Change the light of {{place_painting}} in {{four_ways}} and keep everything else in it as it is, the same painting and the same objects. First, the light comes from {{light_source}}, which is the only {{light}} lit{{lights_off}}. Second, the {{room}}'s values follow depth, distance from the camera, not areas of the frame: the plane of focus is {{subject}}'s distance from the camera, and everything at that depth, across the whole width of the picture, keeps its value; things nearer the camera than {{they}} {{is}}, and things further away, are gradually darker the further their depth is from {{theirs}}. The foreground, {{foreground}}, falls into deep shadow, clearly darker than {{beside_them}}, and the background, {{background}}, is only very slightly darker than the middle of the {{room}}, lit by the ambient light so {{background_details}} read clearly{{background_kept_dark}}. It is not a vignette: nothing is darker for being near the edge of the frame. Every colour and shape stays readable. Third, a soft, {{ambient_colour}} ambient light reaches the rest of the {{room}}, away from {{subject}}, so {{rest_of_place}} each show their own colours, edges, and painted texture rather than sinking into one flat dark; it lifts the {{room}}, not {{them}}: the shadows on {{them}} stay as deep as they are. Every shadow follows the {{light}}, without the {{light}} or the {{room}} getting any brighter: each object is lighter on the side that faces the {{light}} and darker on the side away from it, and casts a clear shadow on the surface beneath it, pointing away from the {{light}}. {{cast_shadows}} {{fourth_light}}
Rim light: The light on {{them}} is rim light from {{the_light}} {{direction}}, not a soft light over {{them}}: thin, bright edges of {{light_colour}} light only along the {{rim_side}} outline of {{their}} form, {{rim_parts}}, each painted as a brushed stroke; the {{light}} also lights {{lit_surface}}. Everything inside those edges, {{inside_parts}}, stays in {{shadow_colour}}, dark but readable{{face_shade}}. Light comes from no other direction: no edge of {{them}} is lit from {{other_directions}}.
References: {{place_painting}} is the finished concept painting of the empty {{place}}; {{character_bindings}}.
Constraints: Add nothing that no attached image has. One painting, {{subject}} painted with the {{room}}, lit only by {{the_light}}.
```

## Filling it

Every slot is filled for every image; this template carries the fifteen things the owner set on 2026-11-12 every staging request carries, each found by a round that failed without it. The examples are a keeper in a lighthouse room.

**The images and the character:**
- `{{place_painting}}`: the place's concept painting, made with [the place painting prompt](place-painting-template.md), named by what it is: `the concept painting of the lighthouse room`. `{{place}}`: `lighthouse room`. `{{room}}`: the word for the space: `room`, or `valley` outdoors.
- `{{character_ref}}`: the character's study, `the keeper's character study`; with no study, the character reference that exists, named by what it is, such as `the keeper's character sheet`.
- `{{character_bindings}}`: for a study, `the keeper's character study is the finished concept painting of the keeper`; for another reference, `the keeper's character sheet shows the keeper`. Never what it shows beyond whose it is.
- `{{who}}`, `{{subject}}`, `{{theirs}}`: `the keeper`, `the keeper`, `his`; `{{each}}`, `{{them}}`, `{{they}}`, `{{They}}`, `{{their}}`, `{{has}}`, `{{is}}`: `him`, `him`, `he`, `He`, `his`, `has`, `is`, or the plural for two.
- `{{where_and_what}}`: where the character stands, which way the body faces, what each hand does, named both ways, where the eyes look, and the expression with its strength, as [the rules](../../../docs/rules.md#staging) says: `behind the table on the right, close to the camera, under the hanging lamp, his body facing the camera, both hands on the open logbook, the pen in his right hand, the hand on the left of the frame, his head bowed and his eyes on the page, not at the camera, his mouth closed, his face tired and calm`. A character with no direction looked somewhere different in every image (2026-11-11).
- `{{scale}}`: size against the nearest objects: `He is a tall man: the table top reaches his hips, the lamp hangs just above his head, and his shoulders are as wide as the window behind him.` A model left to choose made the character small (2026-11-11).

**The painting:**
- `{{nearby_objects}}`: `the walls, the table, and the stair`. The place painting's brush size on the character, never the reference's detail, and no stroke length, which a model exaggerates (2026-11-11).
- `{{shading}}`: with a study, `Shade him as flatly as the keeper's character study does.`; with a reference that is not a flat painting, the approved sentence in full: `Shade him flatly: each part of him, his head, his arms, his coat, in one or two large, simple areas of colour, a lit side and a shadow side, and no modelling of muscles, wrinkles, or folds.` Asked only for brush size, the model modelled the muscles; asked for no gradient, the character came out almost cel-shaded (2026-11-11, 2026-11-12).

**The light,** a relight of a finished painting. Added to a place's first painting, the same sentences made it more rendered, brighter, and flatter (2026-11-12).
- `{{four_ways}}`: `four ways`, or `three ways` without `{{fourth_light}}`.
- `{{light_source}}`: the one light, findable in the painting: `the hanging lamp above the table`; `{{lights_off}}`: any light the painting shows lit that is now off, `; the lamp by the stair is off`, or nothing; `{{light}}`: its short name, `lamp`.
- `{{foreground}}`, `{{background}}`: by their objects across the whole width, never as areas of the frame: `the nearest chair and the coil of rope at the lower left`; `the far wall, the window, and the stair`. `{{beside_them}}`: `the table beside him`. `{{background_details}}`: `the stone, the window frame, and the stair's rail`. `{{background_kept_dark}}`: `, while the window stays dark`, or nothing. Darkening by areas of the frame read as a bad vignette, and a dark background made the place dull (2026-11-12).
- `{{ambient_colour}}`, `{{rest_of_place}}`: `cool grey`; `the stair, the shelves, the floor, and the far wall`. Its own sentence: without it the place away from the character was dull, and asked to brighten the middle ground, the model spread the main light instead (2026-11-12).
- `{{cast_shadows}}`: each object's shadow from this light, the character's own included: `The chair casts its shadow across the floor away from the table; the logbook and the mug cast theirs along the table, away from him; and he, directly under the lamp, casts his own shadow straight down onto the table around his hands.` Naming the light alone left its direction unread (2026-11-12).
- `{{fourth_light}}`: a faint light the place has, or nothing: `Fourth, a subtle, faint moonlight, cool blue-white, comes in through the window: it lays a soft, pale shape of the window on the floor below it; it is much weaker than the lamp and does not reach him.`

**The rim light,** thin edges on the side facing the light only. Soft light flattened the character, and a rim with no direction rule lit edges the light could not reach (2026-11-12).
- `{{the_light}}`: `the hanging lamp`; `{{direction}}`: `directly above him`; `{{light_colour}}`: `warm white`; `{{rim_side}}`: `top` for a light above.
- `{{rim_parts}}`: `the crown of his head, the tops of his shoulders, and the top edges of his forearms and hands`; `{{lit_surface}}`: `the table in front of him`.
- `{{inside_parts}}`: `his face, his chest, and his lower body`; `{{shadow_colour}}`: `the room's dim blue shadow`; `{{face_shade}}`: `, his brow shading his eyes`, or nothing; `{{other_directions}}`: `the side or from behind` for a light above, `the front or the other side` for a light behind.

**The rest:**
- `Add nothing that no attached image has`: a short instruction alone let the model add detail and change the light (2026-11-11).
