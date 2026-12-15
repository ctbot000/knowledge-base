---
title: A light shared by three.js's WebGLRenderer and WebGPURenderer needs its WebGL shadow map put back after each WebGPU render
tags: [threejs, webgpu, shadows]
added: 2026-12-15
sources:
  - https://github.com/mrdoob/three.js/blob/r186/src/nodes/lighting/ShadowNode.js
  - https://github.com/mrdoob/three.js/blob/r186/src/renderers/webgl/WebGLShadowMap.js
  - https://github.com/mrdoob/three.js/issues/34301
---

## Fact

WebGPURenderer's `ShadowNode` (r186) stores its own shadow render target in
`light.shadow.map` when it first builds the light's shadow. After that it draws
with its own reference and never reads the property. WebGLRenderer takes any
non-null `light.shadow.map` for its own and draws into it, which marks the
target's depth texture `needsUpdate`. WebGPURenderer then makes that GPU texture
again while its cached render pass still holds the old one.

## Why it matters

The scene renders fine until it is drawn by WebGPU, then by WebGL with shadows,
then by WebGPU again. From then on, every WebGPU frame fails with `Destroyed
texture [ShadowDepthTexture] used in a submit`, and the scene looks as if
everything is in shadow. It happens only when both renderers use the same shadow
size. Code that disposes `shadow.map` on a size change hides the bug, because
`dispose()` takes the clean path. three.js does not support `needsUpdate` on a
render target texture (issue 34301), so the fix belongs in the app.

## How to apply

- Read `light.shadow.map` before each WebGPURenderer `render()` or
  `compileAsync()`, and put it back afterwards: back to null when it is not an
  `isWebGLRenderTarget`.
- Do not dispose `shadow.map` from the WebGPU side when `mapSize` changes.
  `ShadowNode` resizes its own target from `shadow.mapSize` every frame.
- To test, check that `light.shadow.map` is never a plain `RenderTarget` after a
  WebGPU frame. That check works even where no validation error is logged.
