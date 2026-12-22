---
title: A browser pane can report itself visible and still get only one animation frame a second
tags: [testing, automation, browser, frontend]
added: 2026-12-22
---

## Fact

A page in a browser pane embedded in another app can have
`document.hidden === false` and `visibilityState === 'visible'` while
`requestAnimationFrame` fires about once a second. Timers keep their normal
rate. Measured in a Chromium-based pane over four seconds: 4 frames, and 250
ticks of a 16 ms interval. `document.hasFocus()` was `false`.

## Why it matters

The usual visibility check passes, so the slowness is blamed on the page. A loop
that clamps its time step (`dt = Math.min(dt, 0.05)`) then moves everything at a
twentieth of its speed, while whatever reads the real clock still goes off on
time. Speech, timeouts and daylight run far ahead of movement, which looks like
a logic bug.

## How to apply

- Count frames against a timer for two seconds before judging speed or timing.
- To run the page at full speed there, feed its frames from a timer:

  ```js
  window.requestAnimationFrame = cb => setTimeout(() => cb(performance.now()), 12);
  ```

  This also works on a page that is already running, as long as its loop looks
  the function up on `window` every frame, as three.js's `setAnimationLoop` does.
  Do it from the automation script or in a test copy, not in the shipped page.
- It does not help a page that is really hidden, where timers are throttled too:
  see [[hidden-surface-delivers-no-frames]].
- Take frame rates from an ordinary foreground browser window, not from a pane.
