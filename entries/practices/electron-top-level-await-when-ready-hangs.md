---
title: In an ES-module main file, a top-level await app.whenReady() hangs Electron forever
tags: [electron, esm, javascript]
added: 2026-12-29
sources:
  - https://www.electronjs.org/docs/latest/tutorial/esm
---

## Fact

Electron emits `ready` only after the main file has been evaluated, its top-level awaits
included. `await app.whenReady()` at the top level of an ES module therefore waits for
an event that waits for it. There is no error and no window, and the process stays.

## Why it matters

The docs ask to await generously before `ready`, for what has to be done by then, and
the same line reads naturally with `whenReady()` itself. It works in a CommonJS main
file inside an async function, so moving a small script or a test harness to ES modules
is what breaks it.

## How to apply

- Write `void app.whenReady().then(async () => { … })`, or call an async function
  without awaiting it at the top level.
- Await only what has to be done before `ready`, such as imports that call
  `app.setPath`.
- Give a harness its own time limit (`setTimeout(() => app.exit(1), …)` before the first
  await), or it blocks whoever started it.
