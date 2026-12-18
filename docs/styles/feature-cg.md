# Feature CG

Feature CG renders an image with physical materials, light, and optics on stylized shapes. It has three parts: a prompt for when an image of the subject is sent, a prompt for a character brief, and the words a template's `{{medium}}` takes.

It is written for Seedream 5.5. Another model gets its own block.

## With a reference

When an image of the subject is sent. The image carries the design, so send no style guide and no description of what it shows. Its words recreate an illustration, its light included.

The owner's drawing-to-CG prompt, word for word.

```text
Recreate the reference as a high-fidelity stylized CG feature-film still, combining expressive animated character design with sophisticated physical materials, lighting and photographic optics. Preserve the stylization rather than pursuing photorealism in the character design itself.

**Shape language and stylization**

Treat the original design as locked geometry. Preserve the exact silhouettes, exaggerated proportions, facial construction, expressive features, poses, gestures and composition.

Maintain bold, simplified primary forms, clearly defined secondary shapes and intentional anatomical exaggeration. Preserve the graphic appeal and visual clarity of the original illustration. Do not introduce realistic anatomical complexity, conventional human proportions or lifelike facial construction where the reference is deliberately stylized.

The characters should retain the expressive appeal of feature-animation character design while exhibiting the material sophistication of high-end cinematic CG.

**Color and tone**

Preserve the original color script, saturation, color relationships, value grouping and emotional atmosphere. Maintain intentional stylized coloration rather than substituting naturalistic colors or imposing a generic cinematic grade.

**Camera and optics**

Use a full-frame camera with a 50mm spherical lens at f/1.8 as a baseline, adapting focal length to preserve the original perspective and field of view. Emphasize shallow depth of field, selective focal clarity and soft, progressive focus falloff toward peripheral and receding surfaces.

**Lighting**

Translate the reference's lighting into identifiable, spatially coherent sources. Establish soft directional illumination, continuous tonal gradients and pronounced distance-dependent light attenuation.

Maintain soft local contrast and strong global luminance hierarchy. Where appropriate, use independent environmental rim lighting, delicate directional volumetric scattering and slight optical bloom without excessive haze or lifted black levels.

Lighting should reveal and enhance the original stylized forms rather than introduce additional anatomical definition.

**Skin and organic surfaces**

Use physically based skin materials with rich subsurface scattering, thickness-dependent transmission, high surface roughness and subdued specular reflections.

Maintain clean, continuous coloration and soft optical transitions. Use extremely fine, understated epidermal detail that complements the simplified geometry. Preserve smooth, expressive forms without introducing photorealistic facial complexity, exaggerated pores or procedural skin artifacts.

**Hair and fur**

Preserve the original designed hair and fur masses, sculpted silhouettes and intentional shape groupings. Introduce fine, natural fiber detail within these established forms, using realistic roughness, subdued anisotropic reflections and soft highlights. Individual strands should enrich the designed shapes rather than replace them with naturalistic grooming.

**Materials**

Render textiles, leather, wood, foliage, metal, glass and other surfaces with convincing physical properties and tactile detail. Keep surface complexity proportional to the original degree of stylization. Material detail should enrich the design without overwhelming its graphic simplicity.

**Final appearance**

Use path-traced light transport, realistic camera optics, natural exposure and smooth highlight rolloff.

Achieve a deliberate balance between stylized geometry and physical rendering fidelity: exaggerated, expressive shapes with sophisticated materials, convincing spatial illumination and photographic depth.

The result should feel like a beautifully art-directed animated feature film, not a live-action adaptation of an illustrated character. Realism belongs primarily to the materials, lighting and optics; stylization belongs to the shapes, colors and visual storytelling.
```

## Without a reference

When no image of the subject is sent: a character brief in words. Untested.

```text
**Camera**

{{camera}}

**Brief**

{{brief}}

**Medium**

{{medium}}

**Constraints**

No text.
```

- `{{camera}}`: [camera's block](camera.md#the-block), with the animated feature [option](camera.md#camera-options) unless the request or the series' brief names another.
- `{{brief}}`: as [photoreal's](photoreal.md#filling-the-brief) says.
- `{{medium}}`: [the block](#the-block), with the sections that apply.

## In a template

What a template's `{{medium}}` takes, under the template's own **Medium** label, with the template's `{{camera}}` giving the camera, from [camera](camera.md), with the animated feature option unless the request or the series' brief names another.

### What it says, and what it leaves to the prompt

The medium says how surfaces and materials render; the lens and how light behaves, its gradients, falloff, rims, and bloom, are camera's. Which light is where, its colour, the palette, and where the camera stands belong to the prompt it goes into, such as an interpretation from interpret-media. The owner's sentences that need an image sent, such as "Translate the reference's lighting into identifiable, spatially coherent sources", stay in the block with a reference.

### The block

Every section is the owner's, word for word. Put in every section that applies, in this order:
- **Always:** the opening, **Materials**, and **Final appearance**.
- **Only when the image has characters:** **Skin and organic surfaces**.
- **Only when a character has hair or fur:** **Hair and fur**.

Long prompts lose parts, so a place with no one in it carries no skin or hair.

```text
A high-fidelity stylized CG feature-film still, combining expressive animated character design with sophisticated physical materials, lighting and photographic optics.

**Skin and organic surfaces**

Use physically based skin materials with rich subsurface scattering, thickness-dependent transmission, high surface roughness and subdued specular reflections.

Maintain clean, continuous coloration and soft optical transitions. Use extremely fine, understated epidermal detail that complements the simplified geometry. Preserve smooth, expressive forms without introducing photorealistic facial complexity, exaggerated pores or procedural skin artifacts.

**Hair and fur**

Preserve the original designed hair and fur masses, sculpted silhouettes and intentional shape groupings. Introduce fine, natural fiber detail within these established forms, using realistic roughness, subdued anisotropic reflections and soft highlights. Individual strands should enrich the designed shapes rather than replace them with naturalistic grooming.

**Materials**

Render textiles, leather, wood, foliage, metal, glass and other surfaces with convincing physical properties and tactile detail. Keep surface complexity proportional to the original degree of stylization. Material detail should enrich the design without overwhelming its graphic simplicity.

**Final appearance**

Use path-traced light transport, realistic camera optics, natural exposure and smooth highlight rolloff.
```

The headings and paragraphs are the owner's, as in the block with a reference, without the camera and the lighting, which are camera's animated feature option. The opening is the owner's first sentence without "Recreate the reference as", which needs an image sent.

### In a reference sheet

A reference sheet takes the block with **Skin and organic surfaces** and **Hair and fur** as the block says, and its template has no `{{camera}}`. Every view of a sheet must be sharp, which a shallow depth of field would undo, and the sheet's own presentation sets an even studio light, which the camera's rims, scattering, and bloom would fight. Untested on reference sheets.

### A reference sheet's close-up

In the close-up view of a character's reference sheet, the face's surface:

```text
soft subsurface skin with fine stylised texture
```

### Light in the scene

How a scene's own light is written in feature CG.

- **Light, by its source:** the thing that gives it, such as the window beside the door, its colour, where it falls, how hard its edges are, and what it leaves dark.
- **Shadows kept dark,** at night or in low light: the scene's light closes on `deep, un-lifted shadows and restrained exposure, with soft roll-off from light into dark; nothing is lit that no light falls on`.
- **Light in the air, by what catches it:** blowing snow catching a window's glow, mist, woodsmoke, dust, a horse's breath. Never `volumetric light` or `volumetric haze`, which filled concept-artwork's place painting with fog.
- **On the ground:** a figure shown down to the feet has its shoes, boots, or hooves named, and where they press, `her shoes planted in the snow`, and a long coat, cloak, or dress its hem clear of the ground, so the figure neither floats nor melts into it.

## Handing it over

The reply holds the block as it goes in, with only the sections that apply. Nothing is saved or sent.
