---
title: three.js's renderer.compile() saves nothing unless fog, environment, render target and lights are set as the real draw will have them
tags: [three.js, webgl, shaders, performance]
added: 2026-12-25
updated: 2026-12-25
sources:
  - https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices
---

## Fact

A program's cache key covers the state around the material: fog, the size of
the environment map, the number of lights and shadows, the output encoding and
tone mapping of the current render target, and flags such as `side` and
`alphaTest`. `compile()` builds for the state it is called in. If the draw's
state differs, the draw builds its own program and the first one is waste.

## Why it matters

Done right, it is worth seconds. Asking about a program's link status waits for
that link, so building programs one at a time is serial; issuing them all first
lets the driver work in parallel. About 110 programs took 4.4 s one by one and
1.1 s sent together. Done with the wrong state, it adds its time and saves none.

## How to apply

- Before `compile()`, set the fog, `scene.environment`, lights and render target
  that the frame will use. A composer's scene target encodes nothing; the canvas
  encodes and tone-maps.
- The shadow pass has programs of its own: it draws with no fog, in the depth
  material, whose `side`, `map` and `alphaTest` come from the object's material.
- Check with `renderer.info.programs.length` before and after the first real
  frame. Any growth is a mismatch; compare the new `cacheKey` with its twin.
- Whatever may appear a moment late need not stall at all: keep it hidden, ask
  each frame whether its programs report ready (`compileAsync()` does the asking
  for you), and show it then. Drawn any earlier, it waits for its link.
- The first draw with each program still costs some milliseconds in the driver,
  so spread first appearances out where they show.
