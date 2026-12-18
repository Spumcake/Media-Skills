# Template notes

Why the tuned templates read as they do, and what was tried, for whoever edits them. An agent using a skill doesn't need these.

## concept-artwork, ideation on GPT Image 2.6

Each part was found by a round the owner judged, in the planimetric ideation benchmark:
- **Planimetric staging** held from the first round (2026-11-12). Its opposite, deep staging on diagonals, reads less clearly as a concept layout.
- **Light by layer, not by subject** (2026-11-12): asking for the characters in shadow left the buildings beside them lit, and a saturated coat resisted it; the whole middle ground in shadow against a bright background worked in all three premises.

## concept-artwork, ideation on Seedream 5.5

Sent unchanged, GPT's template gave Seedream paintings the owner judged on 2026-12-05: "the only thing wrong with the seedream ones is the complexity of the color palette, and the light thats there blankets too much of the scene." Each change below was tested on all three premises, and all but the last answer one of the owner's verdicts that day:
- **The palette is the light's two colours,** the things' own colours only tints within them. Seedream painted each listed colour as its own patch.
- **The shadowed layers are mid-toned and lit only by their rims,** with no ambient light sentence, and the middle ground is "one darker layer… still showing its colours and detail". The owner: "the light thats there blankets too much of the scene", and later "The shading should never be so harsh with such high contrasts."
- **Every object in the middle ground whole within the frame,** added by the refinement itself: the lighthouse's top had been cut off.

## concept-artwork, the character study

- **Part by part:** asked only to reimagine the character, the model left it barely changed; the **Simplify** section, the silhouette, the face, the hands, and the clothes each simplified, changed it enough (2026-11-11).
- **One front view:** several painted views of one character drift apart.
- **Soft, even light on a plain background:** the staging lights the character for its moment.

## footage-reference, the recreate template

The **Fidelity** sentences are the owner's, from the "Shape language and stylization", "Color and tone", and "Lighting" sections of their ChatGPT prompt: the sentences that only make sense when an image is sent. The opening adapts the owner's first sentence, "Recreate the reference as a high-fidelity stylized CG feature-film still…", whose second half opens the rendering. Only the first line and the section heading are new.

Its first test, on 2026-12-05, ran on GPT Image 2.6 before the owner said the prompt was written for Seedream 5.5; it is untested on Seedream.

## The painting medium

- **The brushwork and the rims,** "exactly what we want" (2026-11-16): long, curving strokes of one size, each layer's strokes in its own value range, and rims that fade away from the light.
- **Flat, simple, matte rendering with close values and no gradient, glow, or bloom,** and nothing modelled in the round. The owner: "it seems to overely on gradients, and bloom. There's too much 3-dimentiality in it", and "I asked for there to be less gradients because I wanted the rendering to be flatter and simpler - but when I say softer in this context I mean less contrast."
- **A value range, mid-dark to soft pale, never near black or glaring white.** Asking for low contrast alone left Seedream near black. The owner: "the contrast is too deep".
- **Detail falls off with distance, and the foreground, where it is named, is the most detailed layer, with no objects added.** The owner: "Objects in the foreground should be more detailed - and detail should decrease as the view is further away." Said only in the Painting section, it lost to the foreground's darkness.
- **Every surface painted matte, naming no material.** The owner: "Reflections, shiny surfaces, and what would be PBR materials are rendered too faithfully for such an artistic style." It halved the junkyard's and the night market's highlights.

The Seedream lines answer the owner's verdicts of 2026-12-05 on the GPT words sent unchanged to Seedream.

## The feature CG medium's sources

- **The Jack Kennedy workflow:** headed sections in the look's place, before **Constraints**.
- **The owner's ChatGPT prompt** of 2026-12-05, split with the series' style guide and footage-reference.

**When it is used:** with interpret-media's template, footage-reference, or any image prompt in feature CG, in its `{{medium}}` slot. Not for which light is where or where the camera stands, which the interpretation or the task's own prompt says, or how shapes are designed, which is the series' style guide's.
