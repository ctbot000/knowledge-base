---
title: Every three.js Skeleton keeps a bone texture on the GPU that disposing of its mesh's geometry and material does not free
tags: [threejs, gpu-memory, leak, skinned-mesh]
added: 2027-01-01
sources:
  - https://github.com/mrdoob/three.js/blob/r188/src/objects/Skeleton.js
  - https://github.com/mrdoob/three.js/blob/r188/src/renderers/WebGLRenderer.js
---

## Fact

The renderer makes a `boneTexture` for each `Skeleton` the first time it draws
something bound to it. Only `skeleton.dispose()` frees it: `SkinnedMesh` has no
`dispose()`, and its geometry's and material's do not touch the skeleton.

## Why it matters

A character made of several skinned parts has several skeletons, such as one for
the body and one for each hand, tail or cape. Freeing the body's alone looks
complete, and each character that comes and goes leaves the others behind. The
textures are small, so memory graphs hardly move, but their number climbs for as
long as the page is open.

## How to apply

- Free them all when a model goes:
  `root.traverse((o) => o.skeleton?.dispose())`. It is safe for a skeleton that
  several meshes share, or that is drawn again later: the texture is remade.
- To find such a leak, open and close the thing a few times and compare
  `renderer.info.memory.textures` after each round. It should return to one
  number.
- To see whose they are, wrap `gl.createTexture` and `gl.deleteTexture`, and keep
  the stack trace of each texture still alive. Skeletons show up as uploads from
  a uniform being set, with no material of yours in the trace.
