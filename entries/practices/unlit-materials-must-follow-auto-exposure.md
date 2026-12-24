---
title: Under auto-exposure an unlit material has to be scaled with the exposure, or it is grey at noon and glaring at midnight
tags: [graphics, lighting, exposure, rendering]
added: 2026-12-25
---

## Fact

An unlit (basic) material puts out its colour as a fixed amount of light. Lit
surfaces get their brightness from lights that vary a hundredfold between noon
and night, and auto-exposure cancels that out before the picture is shown. It
does the same to the unlit colour, which had nothing to cancel.

## Why it matters

Labels, particles, health bars, sprites and sparks are tuned at one exposure
and are wrong at every other. Bloom makes the night side worse: a white puff of
dust becomes a lamp. It reads as a colour to retune, and retuning it moves the
fault to another time of day.

## How to apply

Two kinds of unlit things need two factors:

- **Glow and interface** (sparks, icons, text): multiply by `1 / exposure`, so
  they reach the screen as drawn.
- **Lit things drawn unlit for speed** (smoke, dust, spray, snow): multiply by
  the scene's own light, sun plus sky in the same units as the lit materials,
  so that they darken at dusk with everything around them.

Keep both in one shared uniform that is 1 where exposure is fixed; then the same
materials work in both kinds of scene. Check the picture at noon, at dusk and
at midnight, not at one of them.
