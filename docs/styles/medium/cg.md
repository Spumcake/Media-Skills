# CG

CG is the house's medium: how an image in the house style is made, with physical materials, light, and optics on stylized shapes. It is the rendering piece of the owner's ChatGPT prompt of 2026-12-05, which "acts as a style guide as well as a means of turning an input image into a faithful recreation of it in 3D space"; the series' style guide holds the design piece, and [reference-image](../../../skills/reference-image/SKILL.md) what is kept from an image sent.

It is written for Seedream 5.5, the model the owner wrote the prompt for. The owner, 2026-12-05: "I should have noted that the prompts made were made with Seedream 5.5 in mind". Another model gets its own rendering, as the owner set: "the templates should be endpoint opinionated".

## What it says, and what it leaves to the prompt

The medium says how light behaves, such as its gradients, falloff, rims, and bloom, and what the lens is. Which light is where, its colour, the palette, and where the camera stands belong to the prompt it goes into: an interpretation from interpret-media, or the image reference-image sends. One sentence of the owner's prompt, "Translate the reference's lighting into identifiable, spatially coherent sources", is reference-image's, since it needs an image sent.

## The block

Every section is the owner's, word for word. Put in every section that applies, in this order:
- **Always:** `Rendering:`, `Camera and optics:`, `Lighting:`, `Materials:`, and `Final appearance:`.
- **Only when the image has characters:** `Skin and organic surfaces:`.
- **Only when a character has hair or fur:** `Hair and fur:`.

Long prompts lose parts, so a place with no one in it carries no skin or hair.

```text
Rendering: A high-fidelity stylized CG feature-film still, combining expressive animated character design with sophisticated physical materials, lighting and photographic optics.
Camera and optics: Use a full-frame camera with a 50mm spherical lens at f/1.8 as a baseline, adapting focal length to preserve the original perspective and field of view. Emphasize shallow depth of field, selective focal clarity and soft, progressive focus falloff toward peripheral and receding surfaces.
Lighting: Establish soft directional illumination, continuous tonal gradients and pronounced distance-dependent light attenuation. Maintain soft local contrast and strong global luminance hierarchy. Where appropriate, use independent environmental rim lighting, delicate directional volumetric scattering and slight optical bloom without excessive haze or lifted black levels. Lighting should reveal and enhance the original stylized forms rather than introduce additional anatomical definition.
Skin and organic surfaces: Use physically based skin materials with rich subsurface scattering, thickness-dependent transmission, high surface roughness and subdued specular reflections. Maintain clean, continuous coloration and soft optical transitions. Use extremely fine, understated epidermal detail that complements the simplified geometry. Preserve smooth, expressive forms without introducing photorealistic facial complexity, exaggerated pores or procedural skin artifacts.
Hair and fur: Preserve the original designed hair and fur masses, sculpted silhouettes and intentional shape groupings. Introduce fine, natural fiber detail within these established forms, using realistic roughness, subdued anisotropic reflections and soft highlights. Individual strands should enrich the designed shapes rather than replace them with naturalistic grooming.
Materials: Render textiles, leather, wood, foliage, metal, glass and other surfaces with convincing physical properties and tactile detail. Keep surface complexity proportional to the original degree of stylization. Material detail should enrich the design without overwhelming its graphic simplicity.
Final appearance: Use path-traced light transport, realistic camera optics, natural exposure and smooth highlight rolloff.
```

Only the section labels are new: the owner's headings, written as labels so the block drops into a sectioned prompt. The opening phrase is the owner's first sentence without "Recreate the reference as", which is reference-image's.

## In a reference sheet

A reference sheet takes the block without `Camera and optics:` and `Lighting:`, with `Skin and organic surfaces:` and `Hair and fur:` as the block says. Every view of a sheet must be sharp, which a shallow depth of field would undo, and the sheet's own presentation sets an even studio light, which the block's rims, scattering, and bloom would fight. This is untested: the sheets made before 2026-12-17 carried CG only through the style guide's words.

## A reference sheet's close-up

In the close-up view of a character's reference sheet, the face's surface, from the Jack Kennedy workflow's sheet prompt:

```text
soft subsurface skin with fine stylised texture
```

## Light in the scene

How a scene's own light is written in CG. The owner approved these on 2026-12-16, from the seedream-cinema skill they found, tried on two of prod_nano's night-time start frames: "Approve the change: add the light, atmosphere, and grounding rules to Media-Skills". They were first put in the rules, which made them apply to every medium, line art included; the owner, 2026-12-17: "I would have wanted them to go into what is now CG."

- **Light, by its source:** the thing that gives it, such as the window beside the door, its colour, where it falls, how hard its edges are, and what it leaves dark.
- **Shadows kept dark,** at night or in low light: the scene's light closes on `deep, un-lifted shadows and restrained exposure, with soft roll-off from light into dark; nothing is lit that no light falls on` (2026-12-16).
- **Light in the air, by what catches it:** blowing snow catching a window's glow, mist, woodsmoke, dust, a horse's breath. Never `volumetric light` or `volumetric haze`, which filled concept-artwork's place painting with fog (2026-12-16).
- **On the ground:** a figure shown down to the feet has its shoes, boots, or hooves named, and where they press, `her shoes planted in the snow`, and a long coat, cloak, or dress its hem clear of the ground, so the figure neither floats nor melts into it (2026-12-16).

## Handing it over

The reply holds the block as it goes in, with only the sections that apply. Nothing is saved or sent.

## What it carries from the basis

- **The Jack Kennedy workflow:** labelled sections in the look's place, before `Constraints:`.
- **The owner's ChatGPT prompt** of 2026-12-05, split with the series' style guide and reference-image.

**When it is used:** with interpret-media's template, reference-image, or any image prompt in the house look, in its `{{medium}}` slot. Not for which light is where or where the camera stands, which the interpretation or the task's own prompt says, or how shapes are designed, which is the series' style guide's.
