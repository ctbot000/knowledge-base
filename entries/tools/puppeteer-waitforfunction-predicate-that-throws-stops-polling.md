---
title: A Puppeteer waitForFunction predicate that throws is never polled again, and the wait ends in a bare TimeoutError
tags: [testing, automation, puppeteer]
added: 2026-11-29
sources:
  - https://github.com/puppeteer/puppeteer/blob/main/packages/puppeteer-core/src/injected/Poller.ts
  - https://github.com/puppeteer/puppeteer/blob/main/packages/puppeteer-core/src/common/WaitTask.ts
---

## Fact

`page.waitForFunction(fn)` starts an in-page poller with `void poller.start()`.
If `fn` throws — say `document.querySelector('#card').querySelector('button')`
before `#card` exists — the rejection goes nowhere: polling stops, the result
never settles, and the wait ends only at its timeout with `TimeoutError: Waiting
failed: Nms exceeded`, never the predicate's own error. A throw on the first call
stops every polling mode; on a later call it stops the default `raf` mode, while
`polling: 100` or `'mutation'` keep going. Seen in puppeteer-core 25.12; main
still had the same code in 25.19.

## Why it matters

A helper that waits for a button inside a scope element works whenever the
scope is already there and times out whenever it shows up a moment later (after
a server round trip), even though the condition became true at once. The error
names no cause, so it reads as a slow page or a missing element, and adding time
does nothing.

## How to apply

- Never let a predicate throw while it waits: `document.querySelector(scope)?.…`,
  `?? []`, or wrap the body in `try { … } catch { return false; }`.
- Make shared click/wait helpers guard their scope lookup the same way.
- A TimeoutError on a condition you can see is true points here: run the
  predicate once with `page.evaluate` to see whether it throws.
