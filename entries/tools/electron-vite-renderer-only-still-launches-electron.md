---
title: electron-vite dev --rendererOnly still launches the Electron app; it only skips building main and preload
tags: [electron, vite, electron-vite, testing]
added: 2026-12-08
sources:
  - https://github.com/alex8088/electron-vite/blob/master/src/server.ts
---

## Fact

`electron-vite dev --rendererOnly`, whose help text reads "only dev server for
the renderer", still starts Electron. The flag only skips rebuilding the main
process and preload scripts and reuses the previous build (seen in
electron-vite 6.0; `startElectron` runs unconditionally in `createServer`).

## Why it matters

Starting "just the renderer server", say to drive the page from a browser or a
test, opens the real app on the person's screen, with the app's real data
folder and whatever the last main-process build does. An agent that runs it in
the background puts a window in front of the user and writes to their profile.

## How to apply

- Treat `--rendererOnly` as a faster restart after renderer-only changes, not
  as a way to serve the page without the app.
- For automated checks, skip the dev server: build once (`electron-vite build`)
  and launch the built app through a test driver such as Playwright's
  `_electron.launch`, pointing the app's data folder at a temporary directory
  (an environment variable the app passes to `app.setPath('userData', …)`).
