# Camera

Camera describes how the image is captured: lens and focal length, focus and depth of field, exposure, colour response, and optical effects. The prompt's scene description sets shot size, viewpoint, camera position, and framing; those choices can change with the shot. Medium text describes materials. A template's `{{camera}}` takes this reusable block when a camera look is needed. Copy the block and one applicable camera option verbatim for every render; do not rewrite or tailor the wording per request. The request or brief selects an existing option, but its text stays fixed.

## The block

```text
**Color response**

Preserve the design's color script, saturation, color relationships, and value grouping. Maintain intentional stylized coloration.

{{camera_option}}
```

## Camera options

Put one option in `{{camera_option}}`: the one named by the request or series brief; otherwise, the one named by the medium.

### 35mm film still

```text
**Camera and optics**

Still photographed on fine-grain, daylight-balanced colour-negative motion-picture film with a 50mm spherical lens. Keep the subject in clear focus with natural depth-of-field falloff. Fine film grain, gentle halation on bright highlights, and slight optical edge softness.

**Lighting**

Light comes from identifiable, spatially coherent sources, with soft directional illumination, natural falloff, restrained exposure, and authentic highlight roll-off.

Light reveals the established forms and materials with their design intact.
```

### Animated feature

```text
**Camera and optics**

Use a full-frame camera with a 50mm spherical lens at f/1.8 as a baseline, adapting focal length to preserve the original perspective and field of view. Emphasize shallow depth of field, selective focal clarity, and soft, progressive focus falloff toward peripheral and receding surfaces.

**Lighting**

Establish soft directional illumination, continuous tonal gradients, and pronounced distance-dependent light attenuation.

Maintain soft local contrast and strong global luminance hierarchy. Where appropriate, use independent environmental rim lighting, delicate directional volumetric scattering, and slight optical bloom without excessive haze or lifted black levels.

Light reveals the established forms and materials with their design intact.
```

### Cinema camera

```text
**Camera and optics**

A full-frame cinema camera with a 50mm spherical lens on fine-grain colour-negative motion-picture film. Focus on the principal subject, with a natural transition into softer focus at other distances.

**Lighting**

Light comes from identifiable, spatially coherent sources, with soft directional illumination, natural falloff, restrained exposure, and authentic highlight roll-off.

Light reveals the established forms and materials with their design intact.
```

## Light in the scene

A scene's light comes from real sources such as the sky, sun, windows, lamps, and fire. Name each source, where its light falls, and what it leaves dark. Describe how steam, dust, snow, or other matter catches the light.
