---
title: A way past the world's edge walls added in shared physics lets every mover through unless each body opts in
tags: [game-design, simulation, physics]
added: 2026-12-12
---

## Fact

A hook in the shared physics step that lifts the world's edge clamps in some
region (a bridge out past the map, a corridor to a portal) applies to every body
that steps through that function: animals, monsters, pets and mounts as well as
the player it was meant for.

## Why it matters

The other movers' code assumes positions inside the world: grid and height
lookups, spawn and pathing checks, the server's own position clamp. An animal
that wanders into the region and out past the edge breaks or corrupts state far
from the new feature, and only when one happens to wander there, so it rarely
shows in a quick test.

## How to apply

- Make the exception opt-in per body: a flag set where the player's body is
  made, and the hook answers "not mine" for any other body, so the old clamps
  apply to it unchanged.
- Give the server's position check for that player the same flag.
- Test it with a non-player body walking the player's path, and assert it
  stops at the old wall and actually reached it, not that it stalled earlier
  on a step.
