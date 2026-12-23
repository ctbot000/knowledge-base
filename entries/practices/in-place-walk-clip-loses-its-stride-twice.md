---
title: Taking the forward motion out of a walk that was recorded in place makes the walker slide back and jump once per stride
tags: [animation, graphics, skinning]
added: 2026-12-23
---

## Fact

Walk cycles come in two kinds: the root travels, or it stays on the spot. Code
that places a character by its own speed must remove the travel from the first
kind, usually by subtracting `speed × t` from the root. Done to the second kind,
it adds a backward drift of one full stride that snaps back when the clip loops.

The clip's metadata does not settle which kind it is. A stated walking speed
exists for both, because it is needed to match steps to ground covered.

## Why it matters

Single frames look right, since every pose is valid. In motion the walker
stutters by a metre or more per cycle, which reads as a timing or interpolation
bug in the code that moves the character, and that code is fine.

## How to apply

- Measure before removing: the range of the root's forward coordinate over one
  cycle is near zero for an in-place clip and near `speed × duration` for a
  travelling one.
- Check the result by foot slip. While a foot is planted, its velocity in the
  character's frame plus the walking speed should be about zero.
- Put the first measurement in a test over all clips, so that a new clip of the
  other kind fails there and not on screen.
