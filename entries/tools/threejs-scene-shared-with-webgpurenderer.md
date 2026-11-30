---
title: A three.js scene drawn by both WebGLRenderer and WebGPURenderer needs its WebGL-only parts swapped out for each WebGPU frame
tags: [threejs, webgpu, tsl, shaders]
added: 2026-12-01
sources:
  - https://threejs.org/manual/en/webgpurenderer.html
---

## Fact

Nothing WebGL-specific in a scene carries over to `WebGPURenderer`. A GLSL
`ShaderMaterial` or `RawShaderMaterial` draws as a plain default material, with
only a console warning ("… is not compatible"), and `onBeforeCompile` never
runs. A texture the WebGL renderer drew into (a render target's, such as a PMREM
environment map) has no image to upload: its pixels exist only in the WebGL
context.

## Why it matters

Drawing an existing WebGL scene with a second, WebGPU renderer (one part of a
game on an overlay canvas, say) throws nothing and looks wrong: effects and
characters with custom shaders come out plain white, and reflections come from
an empty map. The manual covers porting a whole app to node materials, not
sharing one scene between the two renderers.

## How to apply

- Keep a TSL twin (a node material) for each GLSL material the shared scene can
  hold, made once and cached by material.
- Before each WebGPU render, traverse the scene: swap every GLSL material for
  its twin, hide what has no twin yet, and drop each `envMap` that is a render
  target's texture (`isRenderTargetTexture`, or `CubeUVReflectionMapping` from
  WebGL's PMREM) in favour of a `scene.environment` made by the WebGPU
  renderer's own `PMREMGenerator`.
- Put everything back right after, so the WebGL renderer draws the scene as
  before.
- Swap before `compileAsync` too, or it compiles the GLSL materials and warns.
