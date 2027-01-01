---
title: A random number from [0, 1) is sometimes exactly 0, and one such draw in a long Monte Carlo run can turn the whole average into NaN
tags: [monte-carlo, random, nan, path-tracing, numerics]
added: 2027-01-01
---

## Fact

A generator that scales 32 random bits into [0, 1) returns exactly 0 about once
in 4 billion draws. A run of a billion draws has roughly a one in five chance of
meeting it. Where 0 is a special case (`1 / u`, `log(u)`, a direction sampled as
exactly the surface's normal, whose other two components are then 0 and divided
by), the sample is infinite or NaN.

## Why it matters

Short test runs pass, and the long final run fails, which looks like a fault of
the settings that differ. One NaN is not averaged away: it makes the mean of its
pixel NaN, and any blur or sum afterwards spreads it. JavaScript writes NaN to an
8-bit pixel as 0, so the output is a plausible picture with a black patch, and
nothing reports an error.

## How to apply

- Draw from the open interval: `(bits + 0.5) / 2 ** 32` is never 0 and never 1.
- Check the result before writing it, and refuse to save one that is not finite.
  Check a sum of everything: a loop with `if (v > max) max = v` skips every NaN
  without a word, so its maximum looks fine.
- To confirm the cause, run again with the same seeds and only the half step
  added.
