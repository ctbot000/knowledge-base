---
title: Multisampling hands a fragment shader varyings from outside its triangle, so a depth can come in negative
tags: [graphics, shaders, antialiasing, webgl]
added: 2026-12-25
---

## Fact

With MSAA the shader runs once per pixel, at the pixel's centre, even when the
triangle covers only a corner sample. Varyings are then extrapolated past the
triangle's edge. On a large triangle seen edge-on that goes far: a view depth
interpolated between 240 and 300 can arrive as −1200.

## Why it matters

Any formula that is safe for every point of the surface can break there. A
water thickness `(sceneZ - z) / z` turns negative, `exp(-k * thickness)`
overflows to infinity, and infinity times zero is not a number. A final
`min(colour, limit)` does not remove it: GPUs may return the limit, so the
pixel comes out at full brightness, and bloom grows it into a glowing dot.
The dots are single, move with the camera and vanish with antialiasing off, so
they pass for sparkle.

## How to apply

- Clamp a varying to its valid range before dividing by it or putting it in an
  exponent: `float z = max(vViewZ, near);`.
- `centroid` interpolation keeps the point inside the triangle, but makes
  derivatives, and so mip levels, unreliable along edges.
- To find them, render to a half-float target **with samples**, read it back
  and count values over any plausible brightness. Without samples the count is
  zero. Then output each intermediate value in turn at that pixel.
