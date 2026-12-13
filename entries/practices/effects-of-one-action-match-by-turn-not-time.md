---
title: Effects of one user action matched by a time window come apart on a busy machine; match them by the event-loop turn
tags: [frontend, async, event-loop, flaky-tests]
added: 2026-12-14
---

## Fact

Code that decides "this notification came from the action that is opening this
screen" by checking it appeared within N ms works on an idle machine. When the
renderer is starved for CPU, the synchronous work between the two (closing a
dialog, building the screen) can take longer than N ms, so the notification is
treated as unrelated. Both happen in the same synchronous run of one handler,
and that is what identifies them, however long the run takes.

## Why it matters

It surfaces as a rare, load-dependent flake, or as misbehaviour only on slow
devices: a reward toast shown before the reveal it belongs to rather than after
it. Nothing reproduces on an idle machine.

## How to apply

- Stamp effects with a turn token: an object created on first use and cleared
  with `queueMicrotask`, so it lives exactly until the stack empties.

  ```js
  turn() {
    if (!this.turnNow) {
      this.turnNow = {};
      queueMicrotask(() => (this.turnNow = null));
    }
    return this.turnNow;
  }
  // effect:  el.turn = ui.turn();
  // screen:  adopt el if el.turn === ui.turnNow || began - el.at <= 900
  ```

- Keep the time window as a fallback for effects that legitimately arrive a
  moment earlier in a separate task. An `await` between the two ends the turn,
  so pass the token explicitly there.
- To prove the bug, stretch the gap: wrap a function the handler calls so it
  spins for longer than the window. It fails every time before the fix and
  passes after.
