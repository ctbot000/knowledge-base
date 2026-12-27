---
title: A command of Electron's webContents.debugger waits for the window's first page, so awaiting one before loadURL hangs
tags: [electron, devtools-protocol, automation]
added: 2026-12-28
sources:
  - https://www.electronjs.org/docs/latest/api/debugger
---

## Fact

In a new `BrowserWindow`, `webContents.debugger.attach()` succeeds, but a command
for the page, such as `sendCommand('Runtime.enable')`, is answered only once the
window has loaded something, since there is no renderer before that. A main
process that awaits it and then calls `loadURL` never gets there: no answer, no
error. Commands for the browser itself (`Browser.getVersion`) answer at once
(Electron 45).

## Why it matters

The natural order, to attach and enable everything first and to load the page
after that, is the one that hangs. It looks like a deadlock in one's own code.

## How to apply

- `await webContents.loadURL('about:blank')` first. Then attach, enable the
  domains, add the scripts for new documents, and load the page. Nothing of the
  page is missed.
- Or send the commands without `await`, call `loadURL`, and await them after it.
- Put a time limit on every `sendCommand` in a tool that must not hang.
