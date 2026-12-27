---
title: In Electron, window.close() in a page destroys the window without its close event, so preventDefault cannot keep it open
tags: [electron, windows, lifecycle]
added: 2026-12-28
sources:
  - https://github.com/electron/electron/issues/28215
---

## Fact

`BrowserWindow.close()`, and the user's close button, emit `close` on the window,
and `event.preventDefault()` keeps it. When the page itself calls
`window.close()`, a sandboxed window, which is the default, is destroyed at once:
no `close` event, only `closed`. Open since 2021, and still so in Electron 45.8.

## Why it matters

What hangs on the `close` event never happens: "hide instead of quit", saving the
window's place, asking about unsaved work. Code that goes on with the window
fails with "Object has been destroyed", and only for pages that close themselves.

## How to apply

- For a window that shows code of others, take the function away before the page's
  scripts run: `window.close = () => {}`, set by a preload script or by
  `Page.addScriptToEvaluateOnNewDocument`.
- `webContents` does emit a `close` event of its own then, undocumented, and too
  late to stop it.
- Clean up in `closed`, which always comes, and check `isDestroyed()` after every
  `await` on the window.
