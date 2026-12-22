---
title: An aerial photo draped over terrain smears into streaks on cliffs, so steep faces need a material of their own
tags: [graphics, terrain, textures, gis]
added: 2026-12-23
---

## Fact

An orthophoto holds one pixel per patch of level ground. On a face of slope θ
that pixel is pulled out to 1/cos θ of its length: 2× at 60°, almost 6× at 80°,
and a vertical wall has no pixels at all. No higher resolution fixes it, because
the camera looked along the wall.

## Why it matters

Mountains look convincing from above and turn into vertical smears from the
valley floor, which is where people stand. The eye goes to the cliffs first, so
the whole landscape reads as a stretched picture.

## How to apply

- Fade the photo out by slope, from about 50° to 65°, into rock that is mapped
  on the face itself: a triplanar texture, or beds and ledges computed from
  world height.
- Keep the photo's blurred colour as a tint, so the rock still matches the
  ground around it.
- Take the slope from the normal at the terrain's full resolution. A coarse
  level of detail flattens the cliff and brings the smear back.
