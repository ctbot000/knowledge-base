---
title: A grid laid out as seen from the front is left-handed, so turning it round to face a viewer mirrors its text
tags: [3d, graphics, geometry, voxel]
added: 2026-12-05
---

## Fact

The natural way to describe a build, a stamp or a sprite sheet in 3D is as
seen from its front: `x` runs left to right, `y` up, `z` from the front (where
the viewer stands) to the back. With `y` up, that frame is **left-handed**. A
right-handed world (three.js, OpenGL, most engines) can only take it by a
**reflection**: a placement matrix with determinant −1, such as
`(x, z) → (x0 + x, z0 − z)` to face a viewer on `+z`.

Any proper rotation is the wrong one. Turning the grid 180° about `y` with
`(x0 − x, z0 − z)` does put its front towards the viewer, but text on it
reads backwards.

## Why it matters

Nothing errors, and symmetric things look right: a house, a face, an animal
or a castle seen from the front. Only lettering or a deliberately one-sided
detail shows it. A tool or test that places builds by "turning them round"
mirrors every sign, and a picture of a word then reads backwards. That looks
like a model that cannot spell, so time goes into fixing the prompt instead
of the transform.

## How to apply

- Give every placement of front-described content one function with
  determinant −1. Never give a preview, a test harness or a screenshot
  script a turn of its own.
- Write down the handedness next to the grid's description. "x left to right
  as seen from the front" is a promise that needs a reflection.
- Test placement with an asymmetric glyph (an `F`, or the word `LEFT`) from
  the side the viewer stands on, at every facing. Symmetric test builds hide
  it.
- Related: [[xz-plane-yaw-is-mirrored]], the same handedness trap in yaw
  angles.
