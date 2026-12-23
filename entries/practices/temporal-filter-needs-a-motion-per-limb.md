---
title: Temporal anti-aliasing that reprojects from depth alone dissolves whatever the camera follows, unless it is told how each limb moved
tags: [graphics, webgl, anti-aliasing, animation]
added: 2026-12-23
---

## Fact

A temporal filter without motion vectors finds a pixel's history by taking its
world position from depth and projecting it with last frame's camera. That
assumes the world stands still. Something the camera follows moves with it, so
its history is fetched from the wrong place in every single frame.

Full motion vectors are not needed to fix it. A list of rigid motions is enough:
for each moving part a centre, a reach, and the matrix `before × inverse(now)`.
The filter picks the nearest part that reaches the pixel, applies its matrix to
the world position, then projects with last frame's camera.

## Why it matters

Thin parts suffer first: antlers, reins, spokes and fingers break up or vanish,
at 60 fps as well as at 12, and at every quality setting. It reads as too little
geometry or a bad alpha cutoff, and stills from a paused scene look perfect.

One motion for the whole object is only half a fix. The rigid part turns sharp,
while everything that swings against it, such as heads and legs of a galloping
team, still dissolves.

## How to apply

- Give each limb its own motion: trunk, neck, head, and the four lower legs do
  for an animal. Read them from the bone matrices the skinning already uses, and
  keep last frame's copy.
- With many bodies, look up in two steps: nearest body from a short uniform
  array, then its limbs from a small float texture. Test one bounding box first,
  so pixels elsewhere pay almost nothing.
- Put a body's centre where the whole silhouette is nearest to it, head included.
  Centred on the trunk, an animal's antlers belong to the one in front.
- Reset last frame's matrices to the current ones after a jump in time.
- Judge it on frames filmed in motion, never on a paused scene.
