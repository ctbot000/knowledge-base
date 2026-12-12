---
title: A listener that ends the session from inside the emitter's update leaves that update running on what it disposed
tags: [game-loop, events, frontend]
added: 2026-12-12
---

## Fact

An event dispatched synchronously from a per-frame update runs its listener
before the update finishes. A listener that ends the session there (disposes
the game, swaps the world, opens another level) returns into an update that goes
on using what was just disposed.

## Why it matters

The same action wired to a button works, because a click arrives between
frames. Fired by walking into a trigger, it throws or quietly corrupts state,
depending on what the rest of the frame touches, and a test that steps frames
in a tight loop may never show it.

## How to apply

- Defer the teardown out of the emitter's stack:
  `queueMicrotask(() => session.game === game && leave())` in the listener, or
  a flag the loop reads between frames. Guard the deferred call against the
  session having changed meanwhile.
- Make the trigger fire once, with an armed flag that resets only after the
  body steps back out, so the frames before the deferred call do not fire it
  again.
