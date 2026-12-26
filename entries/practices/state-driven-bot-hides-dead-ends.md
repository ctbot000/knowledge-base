---
title: A simulated player that derives its buttons from game state walks out of dead ends a person gets stuck in
tags: [game-design, simulation, testing, input]
added: 2026-12-26
---

## Fact

A test pilot is usually written as a function of state: `jump = !flying`,
`fire = enemyInRange`. Such a pilot presses the button again on the very tick
the state is lost, so any state that needs a second press to leave is left at
once and never shows up in the results.

A person presses once, sees it work, and lets go. If the game then drops them
back into the earlier state, they are holding the wrong thing and do not know
it.

## Why it matters

The runs come back clean, lap after lap, on every seed and every vehicle, while
the first person to try it fails in the first seconds. The typical case is a
transition that can undo itself just after it succeeds: a take-off that touches
the ground again, a grab that slips, a dash that is cancelled by the wall it
started beside. The pilot repeats the transition within one tick; nothing in its
log looks unusual, because the log records the laps and not the presses.

## How to apply

- Drive at least one run with real input events: hold the key, release it once
  the state is reached, and never press it again.
- Count the pilot's presses. More than one press per intended action is a dead
  end it is papering over, not a detail of the pilot.
- Prefer to fix the game rather than the pilot: where only one action makes
  sense (falling off an edge on something that flies), take it for the player.

Related: [[identical-skill-profiles-mean-a-blind-bot]],
[[bot-camping-on-target-inflates-difficulty]],
[[track-vehicle-camera-relative-input-reverses]].
