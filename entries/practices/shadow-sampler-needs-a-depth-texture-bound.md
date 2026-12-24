---
title: A WebGL2 shader with a shadow sampler draws nothing at all while no comparing depth texture is bound to it, even on a path it never takes
tags: [webgl, shaders, shadows, three.js]
added: 2026-12-25
sources:
  - https://github.com/mrdoob/three.js/pull/34687
---

## Fact

`sampler2DShadow` must have a depth texture with a compare mode bound to its
unit. If the unit holds a colour texture instead, Chrome (ANGLE) refuses the
whole draw call: `GL_INVALID_OPERATION: Mismatch between texture format and
sampler type`. Whether the shader ever reads the sampler makes no difference.

## Why it matters

A material that takes its shadow map later, or not at all at the low quality
setting, is not drawn unshadowed. It is not drawn. No shader error is raised,
the mesh, material and matrices all look right, and the message is one console
line among the renderer's other warnings.

Libraries fall into it as well: three.js r186 answers a `null` shadow uniform
with a placeholder it never uploads, so a 1×1 RGBA texture is bound. Later
releases upload it.

## How to apply

- Give the uniform a real placeholder, never `null`: a 1×1 depth texture with a
  compare function, uploaded. In three.js:

  ```js
  const noShade = new THREE.DepthTexture(1, 1);
  noShade.compareFunction = THREE.AlwaysCompare;
  noShade.needsUpdate = true;
  ```

- An uploaded depth texture without data holds 0, which a less-or-equal test
  reads as all in shadow. Comparing with "always" makes the placeholder read as lit.
- When something is missing with no error, read the console for
  `GL_INVALID_OPERATION` before looking at the geometry.
