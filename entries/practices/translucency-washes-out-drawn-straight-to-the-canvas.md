---
title: A see-through material tuned in a post-processing buffer washes out when drawn straight to the canvas, because the GPU then blends encoded colours
tags: [graphics, webgl, color, transparency]
added: 2026-12-24
---

## Fact

Blending works on whatever numbers the framebuffer holds. A post-processing
chain blends linear light in a float target. The same material drawn straight
to the canvas has been encoded to sRGB in its own shader first, so the GPU adds
and multiplies encoded numbers.

A faint linear highlight of 0.05 is 0.25 once encoded. Laid over a mid tone it
is fog, not a glint: glass, glazes and sugar shells go milky, syrup and jelly
go bright and pale.

## Why it matters

Many renderers drop the composer at their low quality setting, so the best
setting looks right and the one phones get does not. It reads as a badly tuned
material, and retuning it there breaks the other settings.

## How to apply

- **Added light** (premultiplied glass, additive glow): leave the encode out of
  that one material. Over a backdrop of 0.3, a highlight of 0.05 should show as
  0.63; written unencoded it gives 0.63, encoded 0.83.
- **Light added and multiplied** (`ONE, SRC_COLOR`: a jelly that tints what is
  behind it): scale the encoded output by about 0.7. The exact factor runs from
  0.82 over a dark backdrop to 0.68 over a white one.
- In three.js the shader can tell which case it is in, at no cost, since the
  compiler folds it: `linearToOutputTexel(vec4(0.5)).r > 0.6` holds only where
  the output is encoded.
- An sRGB texture target (`SRGB8_ALPHA8`) blends in linear light, so a thumbnail
  rendered into one matches the composer, not the canvas.
- Look at every quality setting side by side, not only the best one.

Related: [[shader-output-needs-srgb-encode]].
