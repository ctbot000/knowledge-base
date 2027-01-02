---
title: The DevTools protocol can have a minute of a live page's timers run at once, with Emulation.setVirtualTimePolicy
tags: [testing, automation, chromium, cdp, timers]
added: 2027-01-02
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Emulation/#method-setVirtualTimePolicy
  - https://playwright.dev/docs/clock
---

## Fact

`Emulation.setVirtualTimePolicy` with a `budget` in milliseconds gives a page so
much time at once. Chromium runs every timer that is due in it, in order, and
`Date` and `performance.now()` move along. `Emulation.virtualTimeBudgetExpired`
says when it is used up. It works on a page that is already open, at any moment,
and the page needs no hook (Chromium 156, in Electron).

## Why it matters

A countdown, a time-out or a session that expires is tested at its start, since
nobody waits for its end. Fake timers such as Playwright's `page.clock` have to be
in the page before its own code runs.

## How to apply

- Send `{ policy: 'pauseIfNetworkFetchesPending', budget: 60_000 }`, and wait for
  the event. Put a limit on that wait: a page with too much to do in that time
  does not get there.
- When the budget is used up, the clock of the page **stands still**, and its
  timers with it. To go on in real time, give it the time that has gone by, every
  25 ms or so.
- `requestAnimationFrame` still passes the old, real time. A loop that compares it
  with `performance.now()` sees a jump back, so hand it `performance.now()` once
  the two are far apart.
- Code in the page can ask for it through `Runtime.addBinding`.
