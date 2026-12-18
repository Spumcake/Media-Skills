# Photoreal

Stylized designs photographed for real: every designed form kept exactly, with photographic materials, light, and optics. It has three parts: a prompt for when an image of the subject is sent, a prompt for a character brief, and the words a template's `{{medium}}` takes.

The first two sections are complete prompt templates for standalone image tasks. **With a reference** converts an existing character reference sheet; **Without a reference** builds an image prompt from a written character brief. **In a template** is only the reusable Medium block. When a skill already provides the task's prompt template, use that template and put this block in its `{{medium}}` slot; do not add either standalone prompt template.

## With a reference

**Use this full prompt template** to convert an existing character reference sheet while retaining its poses and layout. **Do not use it** to create a new scene or footage frame; those outputs have their own task templates.

When an image of the subject is sent. The image carries the design, so send no style guide and no description of what it shows. Its words convert a character reference sheet.

Put a scene's block, such as [studio's](../scenes/studio.md#the-block), before `**Material conversion**`. The scene brings the light and lens, so [camera](camera.md) is not added.

ChatGPT's fifth conversion prompt. Tested on one CG character reference sheet, on Seedream 5.5 edit, with the studio section in place: every form, the colouring, and the sheet held. The split into scene and closing is untested.

```text
Perform a material-only photographic conversion of the supplied character reference sheet.

**Locked character identity**

Preserve the original geometry, silhouettes, exaggerated proportions, facial construction, expressions, hairstyle, costume, poses and composition.

Treat the reference's shape language, surface coloration and facial styling as fixed design attributes. Preserve the original skin tone, blush placement, eyelid coloration, eyebrow shapes, lash lines, iris colors and scleral brightness.

**Eyes and facial styling**

Reproduce the original eyes exactly, including their exaggerated dimensions, iris-to-sclera ratio, eyelid contours, prominent eyelashes and surrounding simplified facial planes.

Preserve the clean, smooth periocular surfaces and intentional coloration around the eyes. Do not introduce realistic orbital anatomy, additional eyelid folds, under-eye bags, tear troughs, vascular discoloration or forehead wrinkles.

Apply photographic optical properties to the existing eye design without replacing its stylized construction or coloration.

**Skin materials**

Preserve the reference's art-directed skin pigmentation and apparent complexion. Do not substitute naturalistic human skin coloration.

Enhance the existing skin with rich subsurface scattering, physically convincing epidermal roughness, delicate surface microstructure and subdued specular reflections. Maintain smooth primary forms, clean coloration and soft tonal transitions.

Photographic fidelity should arise from the material's response to light rather than additional anatomical detail, pigmentation irregularities or changes to the original facial design.

**Hair and clothing**

Preserve the designed hair masses, hairstyle and color while introducing authentic human hair fibers, natural roughness and subdued sheen.

Render clothing and accessories with photographic material properties, authentic weave, grain and tactile detail without altering their construction or artistic coloration.

**Material conversion**

Convert the material response alone. Preserve the original stylization in geometry, facial styling and surface coloration. The result should possess the photographic fidelity of real materials without losing any of the original character's designed appeal.
```

## Without a reference

**Use this full prompt template** for direct image generation from an approved written character brief when no task-specific prompt template governs the output. **Do not use it** to construct a start frame or another output whose skill already supplies a prompt template; use that template with the Photoreal Medium block instead.

When no image of the subject is sent: a character brief in words, photographed as the baker girl was, the look the owner chose for photoreal. The baker girl's own prompt was one paragraph; split into a brief and a medium, it is untested.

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

`{{camera}}` takes [camera's block](camera.md#the-block), with the 35mm film still [option](camera.md#camera-options) unless the request or the series' brief names another.

### Filling the brief

`{{brief}}`: the character brief, written as the baker girl's prompt was, in this order:
- When the design comes from words, include its approved material appearance with the character description: complexion and eye appearance, hair qualities, and the materials and wear of clothing and objects. Keep those cues in `{{brief}}`, not in `{{medium}}`; do not add appearance details the brief does not establish.
- where and when: `Morning in a narrow cobbled market street.`
- what frames the shot in the foreground, out of focus: `Framed past an out-of-focus stack of wicker baskets and a flaking blue shutter in the foreground right,`
- the character, with each designed exaggeration sized against a real person: `a young baker girl: a large round head too big for her small body, enormous eyes twice the size of a real girl's, a tiny button nose, and a blunt short black bob.`
- what they do, with the hands and the eyes: `She walks mid-stride, glancing down at a wide wicker basket of crusty loaves on her hip, steadying it with one floury hand.`
- each garment and object with its material and its wear: `She wears a flour-dusted, creased linen apron over a faded striped cotton dress, sleeves rolled to the elbow, and scuffed leather shoes planted on the wet, uneven cobbles.`
- the place behind them: `Behind her a dented copper pot with green patina hangs outside a bakery with a blank, sun-faded wooden sign and peeling blue shutters.`
- the light: its source and direction, what it rims and lights, what stays in shade, and what in the air catches it: `Low morning sun from behind her rims her hair and lights the steam curling off the bread; the street ahead of her stays in cool shade, its far end soft and dim. Steam and fine flour dust drift in the backlight.`

## In a template

**Reusable Medium block:** copy this block into an existing task template's `{{medium}}` slot. It supplies the rendering treatment only; the task template supplies the full prompt structure.

What a template's `{{medium}}` takes, under the template's own **Medium** label: the character-brief block's medium, with the template giving the forms, the light, and the constraints, and its `{{camera}}` the camera, from [camera](camera.md), with the 35mm film still option unless the request or the series' brief names another. Untested.

Keep this block content-neutral. The reference or written brief supplies character identity and appearance; the scene description names the visible subjects, materials, surfaces, and light; [camera](camera.md) supplies optics. Do not use this block to invent scene contents or describe a particular character's skin, hair, costume, or props.

```text
Photograph the established design with physically credible materials and light. Preserve its identity, shapes, proportions, construction, and established colours. Photographic realism comes from material and light response while the design remains intact.

Give each surface a distinct, scale-appropriate photographic response. Fine irregular texture follows the form: weave follows cloth folds, wood grain follows its surface, stone keeps its natural unevenness, and metal reflects according to its finish. Surfaces have the appropriate roughness, diffuse and specular response, translucency, and reflections. Keep detail naturally varied, integrated with form, and less distinct with distance. Let wear follow the use established by the reference or scene description.

Light interacts coherently with those surfaces, producing natural highlights, shadows, reflected colour, and falloff. A photographed appearance emerges from believable surface response and illumination.
```

## A reference sheet's close-up

```text
photographic skin material over the designed facial forms, with soft subsurface scattering and fine surface texture
```

## Taking a design

It takes a design's shapes, proportions, and colours exactly, every exaggeration at its designed size, and photographs them. A style guide holds design only; one that names a medium is wrong, and is fixed in the guide, as [film style guides](../../.project/film-style-guides.md) says.
