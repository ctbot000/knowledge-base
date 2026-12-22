---
title: The sunlight baked into an aerial photo can be divided out, because a terrain model predicts it
tags: [graphics, terrain, relighting, gis]
added: 2026-12-23
---

## Fact

An aerial photo is ground colour times the light at the moment it was taken.
With a height model of the same area that light can be computed: shade the
surface for a grid of sun positions and keep the one whose shading correlates
best with the photo's linear brightness. Dividing the photo by
`1 + shade × sun:sky ratio` leaves something close to plain ground colour.

## Why it matters

Used as it is, the photo keeps its noon shadows at sunset, slopes facing away
from that day's sun stay dark forever, and every shadow the scene casts appears
beside a second, wrong one.

## How to apply

- Work in linear light, and subtract the haze first: it is an added offset,
  strongest in blue.
- Use a different ratio for each colour channel, because skylight is blue.
- Divide out the terrain's shading only, blurred a little. Shadows of single
  trees and houses never line up with the model and leave bright edges.
- Fit each flight strip by itself: neighbours were flown at another hour or on
  another day, and the seam shows only after relighting.
