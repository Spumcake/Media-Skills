# Board or animatic frame

Step 3 or 4. In order: the place's layout drawing or view, the liked start frame for an end frame, then each character's references, at most three in all.

Title, in the reply only: `{{KIND}}: {{shot_name}}, {{moment}}`

## Prompt

```text
{{a_kind}}: one shot, {{moment}}, a single panel in line.
Shot: {{framing}}.
Staging: {{who}} in {{place}}. {{placement}} {{size}}
Acting: {{expression}}{{changes}}
Composition: {{depth}} {{place_line}}{{continuity}}
{{marks}}
Line: partially completed digital line art: the main forms in clean, confident, single lines in dark grey-black, with only here and there a light construction stroke still showing. No fills, no shading, no grey tones, and no colour, on a plain white page.{{shadow}}
{{style}}
References: {{place}} gives the place{{place_take}}; {{their_refs}} {{give}} {{who}}'s build, face, and costume, never colour or finish{{lod_take}}.
Constraints: Only this moment, as it is seen, and nothing before or after it. No one the shot does not name. No text, captions, numbers, or borders.{{guide_rule}} Every character on model, where the staging puts them, readable at a glance.
```

## Filling it

The frame describes only its image, as the prompt engine set for a frame: the moment it shows, with the body already in that state, never the action that leads to it or follows it.

- `{{KIND}}`, `{{a_kind}}`: `STORYBOARD FRAME` and `A storyboard frame`, or `ANIMATIC FRAME` and `An animatic frame`.
- `{{moment}}`: `its first moment`, or, for an end frame, `its last moment, after the camera's move`.
- `{{framing}}`: shot size, angle, and viewpoint in camera words, such as `a wide shot at eye level from the room's doorway`.
- `{{who}}`: each character by name, such as `the keeper`.
- `{{place}}`: the place reference's role, such as `the lighthouse room's main view` or `the layout`.
- `{{placement}}`: for each thing a character touches, which side of it they are on, how far along it, what it hides of them, and where their hands land, by the frame's sides and by things drawn, never their own left or right. A hand is named both ways: `He stands on the stair, a third of the way up it, his right hand, the hand on the left of the frame, on the rail; the steps above hide his feet.`
- `{{size}}`: a level-of-detail figure when the sheet is sent, such as `His size and detail are those of the third figure on the keeper's level-of-detail sheet.`; otherwise against the nearest objects, such as `The rail reaches his hip.`
- `{{expression}}`: the panel by its label in double quotes, such as `His expression is the panel "the climb" on the keeper's expression sheet.`; with no panel sent, where the body faces, where the eyes look, and the expression's strength, as the staging rules say: `His body faces the top of the stair, his head tilted up towards it, his mouth closed, his face calm.`
- `{{changes}}`: only what differs from the references, such as a prop in a hand; usually empty.
- `{{depth}}`: what is in the foreground, middle ground, and background, and any room the action or the next shot needs, such as `The stair runs from the lower left to the upper right; empty space above him for the climb.`
- `{{place_line}}`: with a view, `From {{place}}, draw only {{touched}}, each as a simple light grey outline floating on the white page, and nothing else of it.`, where `{{touched}}` names, by part, only what the characters touch or look at; with a layout drawing, `The layout kept exactly as it is.`
- `{{continuity}}`: for a frame that cuts with another, what carries across the cut, as the Studio Animation Director package records it: screen direction, eyeline, which hand holds a prop and where, and the body's phase, such as ` He faces the right of the frame, as he did in the frame before; the lamp in his left hand, the hand on the right of the frame.` Otherwise empty.
- `{{marks}}`: for a storyboard frame, `Marks: a thin curved arrow along his path, and {{camera_arrow}}, drawn as storyboard marks on top of the picture, not as objects in the scene.`, where `{{camera_arrow}}` is the camera's move, such as `a broad arrow along the top edge for a pan to the right`, or `no camera arrow` for a still shot; for an animatic frame, `Marks: none.`
- `{{shadow}}`: empty, or a shadow the scene casts that the moment needs, such as ` Only the doorway's shadow on him, as one flat, light grey shape.`
- `{{their_refs}}`, `{{give}}`: each character reference's role, joined with commas and "and", such as `the keeper's front view and the keeper's side view`, and `gives` or `give`.
- `{{place_take}}`: `, only for what the characters touch or look at` with a view; empty with a layout drawing. For an end frame, add `; the liked start frame gives the same place and characters, moved only as the camera and the action move them`.
- `{{lod_take}}`: `; the keeper's level-of-detail sheet gives his size and detail` when it is sent; otherwise empty.
- `{{style}}`: the style guide's `Style:` and `Lighting & presentation:`, word for word; with none, empty.
- `{{guide_rule}}`: with a style guide, ` Take only the shapes and proportions of the Style above, drawn in line, never its colour, surface, or lighting.`; with none, empty.
