---
title: A shadow map's constant bias is a fraction of the light camera's depth range, so a longer range lifts shadows off the feet that cast them
tags: [graphics, shadows, three.js]
added: 2026-12-25
---

## Fact

The bias is added to a depth that runs 0 to 1 from the light camera's near to
its far plane. For a directional (orthographic) light its size in the world is
`bias × (far − near)`: −0.0005 is 0.5 mm over a 1 m range and 16 cm over 320 m.

## Why it matters

A bias copied from an example, or tuned in a small test scene, turns into a
visible gap once the light has to cover a landscape: shadows start a hand's
width away from the feet, and small things seem to hover. It looks like a
modelling or placement fault, and moving the object down does not close it.

## How to apply

- Decide the gap in world units (a centimetre or two) and derive the bias:
  `bias = -gap / (far - near)`. Recompute it whenever the range changes.
- Fight acne mostly with an offset along the normal, sized in shadow texels
  (`normalBias` of 0.5–1 texel, texel = frustum width / map size). It scales
  with the thing that causes acne, which the depth range does not.
- Keep near and far tight around what casts and receives, for precision too.
- A perspective light's depth is not linear, so there the same bias is worth
  far more at a distance than close by.
