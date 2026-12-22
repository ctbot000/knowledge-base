---
title: An obstacle that can move must push the player out, because rejecting moves into it freezes a player it lands on
tags: [game-design, collision, simulation]
added: 2026-12-22
---

## Fact

The simplest walking collision tests the next position and refuses the step if
it lies inside an obstacle. That is only sound while the player can never start
a step inside one. Once an obstacle moves, lands or spawns on top of the
player, every small step still ends inside it, so every step is refused and the
player cannot move in any direction. Measured with a circle of radius 1 placed
around a standing player: eight seconds of walking in all four directions moved
them 0.000 m.

## Why it matters

Static scenery hides it: the rule works for trees and walls for as long as
nothing moves, then a vehicle, a lift, a door or another character is added to
the same obstacle list and the player is stuck for good, with no error. It
needs an unlucky position, so it surfaces as a rare report of frozen controls.

## How to apply

- Keep reject-the-step for what never moves. For anything that moves, separate
  the two after the step: move the player out along the line from the nearest
  point of the obstacle, and skip the push if it would end inside static
  scenery. The player is then never blocked, only displaced.
- Use a capsule (nearest point on a segment, plus a radius) for long bodies.
  A row of circles has dents where the push direction flips.
- Cap the push per frame, a little above the player's top speed. A full
  correction in one frame looks like a teleport; a cap below top speed lets the
  player walk through.
- Test it by standing on the landing spot, the doorway and the path on purpose,
  then walking away.
