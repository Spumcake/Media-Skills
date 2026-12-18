# Painting

The owner's gouache: bold, ultra-minimalist concept painting in loose, visible brushwork, for concept artwork. Each model has its own words, since wording tuned on one does worse on another.

## The opening

The first line of every painting, after its label:

```text
A bold, ultra-minimalist painting in a loose gouache technique{{what_it_shows}} through stylized shapes, dry-brush strokes, big simple shapes of light and shadow, and layered {{colours}} complementary colors.
```

- `{{what_it_shows}}`: what the painting is and shows, in the prompt's own words, such as `, a concept painting for an animated feature, shows {{premise}}` or ` reimagines the same empty {{place}} {{time}}`.
- `{{colours}}`: `muted`, or the prompt's own colour words.

## The painting, GPT Image 2.6

```text
It is fully painterly, every area built up from loose, visible, overlapping strokes with varied colour and value within each shape. The variation stays within each layer's own value range: the strokes of the shadowed middle ground stay dark, those of the background stay bright, and the foreground keeps the deepest darks of the picture, so the contrast between the layers stays strong, and where a light shape meets a dark one, the edge stays clear. The strokes are all one uniform size, made with a single broad brush throughout, and long wherever a shape allows, each a long, continuous sweep along the form rather than short dabs, loose and gently curving, following the curves of each form with a relaxed, hand-drawn movement, never ruler-straight or stiff.
```

## The painting, Seedream 5.5

```text
It is fully painterly, every area built up from loose, visible, overlapping strokes with slightly varied colour within each shape, its values kept close together. The variation stays within each layer's own value range: the strokes of the shadowed middle ground stay dark, those of the background stay bright, and the foreground keeps the darkest tones of the picture, so the layers stay apart, but the contrast stays low and gentle: the darkest tone is a mid-dark, never near black, and the brightest is a soft pale tone, never glaring white, and where a light shape meets a dark one, the edge stays clear. The strokes are all one uniform size, made with a single broad brush throughout, and long wherever a shape allows, each a long, continuous sweep along the form rather than short dabs, loose and gently curving, following the curves of each form with a relaxed, hand-drawn movement, never ruler-straight or stiff. Detail falls off with distance, all with that same brush: the foreground is the most detailed layer, its objects' parts and edges described by many strokes, the middle ground has less detail, and the background has the least, though it still shows its main parts and edges, each built from strokes of that same width. The rendering is flat and simple: each shape is painted in matte, opaque gouache with no gradient across it, and the light has no glow or bloom around it. Every surface, whatever it is made of, is painted matte in the same flat, opaque strokes as everything else, with no shine and nothing mirrored. Nothing is modelled in the round: each object is painted like a stage flat, its detail painted as shapes and edges, such as cracks, seams, and separate parts, never as shading.
```

## Words that stay out

On GPT Image 2.6, in ideation:
- digital strokes, `flat colour`, and `hard-edged` brushes, which made flat vector art.
- straight, stiff strokes, and a thin, even rim, which reads as an outline.

On Seedream 5.5:
- A list of materials, such as metal, glass, water, and wet ground: Seedream painted them in, a puddle in the junkyard and glass bottles in the night market.
- "a visible step from one stroke to the next": Seedream painted hard jumps and harsh contrast.
- "almost a silhouette" and "the deepest darks": near black.
- "one simple shape of paint" for each object: it forbade the foreground's detail.

On GPT Image 2.6, each tried in the place painting and failed:
- `impasto oil` and `visible paint ridges`, which made every model paint thick oil;
- `digital painting`, which confused the model;
- any length of brush stroke, long or short, which the model exaggerates;
- `grain`;
- `volumetric haze` and `atmospheric depth`, which filled the room with fog, and `volumetric light beams`, which looked wrong;
- a block of lighting lines, such as key, rim, and lifted shadows, which made the model render every form;
