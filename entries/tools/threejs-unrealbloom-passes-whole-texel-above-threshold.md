---
title: three.js's UnrealBloomPass blooms a pixel's whole colour once it crosses the threshold, so a large surface just above it hazes the screen
tags: [threejs, webgl, postprocessing, bloom]
added: 2026-11-30
updated: 2026-12-14
sources:
  - https://github.com/mrdoob/three.js/blob/dev/examples/jsm/shaders/LuminosityHighPassShader.js
---

## Fact

The high pass in UnrealBloomPass (LuminosityHighPassShader) is a step, not a knee:
`mix(black, texel, smoothstep(threshold, threshold + smoothWidth, luminance))`,
with `smoothWidth` 0.01. A pixel 2% over the threshold feeds its entire colour into
the blur, not the 2% it is over by.

## Why it matters

Bloom is usually tuned on small hot things (sparks, rims, lamps), and looks right
until a large, evenly lit surface facing the camera — a card, a sign, a wall —
sits a little above the threshold. All of its area is blurred through five mip
levels and comes back as a white haze over much of the frame, while the surface
rendered without bloom looks fine. A flat surface also reflects one direction of
the environment across its whole face, so turning it toward a bright part of the
environment can push all of it over the threshold at once, and the haze comes
and goes as it turns.

## How to apply

- Set the pass's `strength` to 0 to tell bloom haze from an overexposed material.
- A glossy flat surface (low roughness or a clear coat) mirrors the environment
  map's brightest spot in one fixed view direction, because the map is at
  infinity: any camera looking that way sees a hot spot on it, wherever it
  stands. Moving the camera does not clear it; turning it or roughening the
  surface does.
- Keep large surfaces clearly under the threshold (matte, little specular), or
  raise `bloomPass.threshold` while such a surface is on screen — the pass reads
  it on every render — and make what should glow brighter than the new value.
- For a soft knee, use your own high pass that blooms only the excess, such as
  `max(texel.rgb - threshold, 0.0)`, instead of the stock shader.
