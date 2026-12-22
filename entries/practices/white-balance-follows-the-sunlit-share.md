---
title: White balance taken from the sun alone turns a shaded landscape blue or purple; weight it by how much of the view is sunlit
tags: [graphics, lighting, colour, exposure]
added: 2026-12-23
---

## Fact

Sunlit ground gets sun and sky; shade gets the sky alone, which is far bluer. A
renderer that neutralises the sun's colour whenever the sun is up is right for
a sunny view and wrong for one that lies in shadow. A low, warm sun makes it
worse: the correction adds blue to a scene that is blue already, and snow turns
purple.

## Why it matters

It shows up in exactly the views where people expect white: a valley in winter,
a north face, a street between houses. It looks like a fault in the sky or the
snow material, and tinting either one breaks the sunny views.

## How to apply

- Estimate the light that falls on what is in view: skylight plus sunlight times
  the share of visible ground that is lit. A handful of ground points ahead of
  the camera, each tested for terrain between it and the sun, is enough.
- Correct only part of the way, about half, as cameras do. Shade should stay
  cool, not become grey.
- Ease the result over a second or so, or turning the camera makes the colours
  jump.
