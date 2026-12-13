---
title: A minimum-gap filter keeps only every other item of an even run spaced just under the gap
tags: [algorithms, game-design, rate-limiting]
added: 2026-12-14
---

## Fact

Greedily filtering an evenly spaced stream (spacing `s`) with a minimum gap `g`
keeps every `ceil(g/s)`-th item, so the rate that survives is
`1 / (s · ceil(g/s))` — a sawtooth in `s`, not a smooth cap. Just under the gap
(`g/2 < s < g`) every other item goes: about `1/(2g)`, half of what a run just
*over* the gap keeps.

## Why it matters

The output is not monotonic in the input's speed. A note chart thinned by a
"shortest playable gap" comes out *sparser* for a slightly faster tempo:
sixteenths at 92 bpm (163 ms apart) under a 170 ms gap lose every other note,
while at 84 bpm (179 ms) all of them stay — so the hardest setting can chart
easier than the one before it, and a test that only checks the minimum spacing
passes on the halved output. The same aliasing turns a 170 ms throttle on
events arriving every 163 ms into a 326 ms one.

## How to apply

- Compare the spacings the source actually contains (tempo × note length,
  event period) with the gap: keep `s ≥ g` where the run should survive whole,
  and thin deliberately (a pattern, every other beat) where it cannot, instead
  of leaving the choice to the greedy filter.
- Check difficulty or load per setting by the busiest window of the output, not
  by its minimum spacing or its mean rate.
- See also [[min-gap-sets-density-not-bounds-it]]: on dense, irregular
  candidates the same rule converges on `1/gap` instead.
