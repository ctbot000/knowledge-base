---
title: An Electron renderer behind a narrow preload API can be published as a static web page by serving that API from a recording
tags: [electron, vite, static-site, frontend]
added: 2026-12-18
sources:
  - https://www.electronjs.org/docs/latest/api/context-bridge
  - https://www.electronjs.org/docs/latest/tutorial/installation
  - https://docs.npmjs.com/cli/commands/npm-ci#ignore-scripts
---

## Fact

When an Electron page reaches the main process only through one object that
the preload script exposes (`contextBridge.exposeInMainWorld`), the same
renderer, built by Vite as an ordinary web page, runs in any browser once it is
handed a stand-in object that answers the reads from a saved snapshot and
refuses the writes. It looks exactly like the app because it is the app's own
components.

## Why it matters

A separate HTML report or a set of screenshots of a recorded run drifts from
the app as the app changes and loses the interaction: expanding an item,
switching tabs, reading a diff. A second renderer for the web doubles the UI to
maintain.

## How to apply

- Add a second Vite config whose root is the renderer, with `base: './'` and
  its own HTML entry. That entry fetches the snapshot, assigns the stand-in to
  the global the preload would have set, then renders the root component.
- Type the stand-in as the bridge's interface, so the compiler lists any method
  it misses. Reads come from the snapshot; every write rejects with a clear
  message.
- Add a read-only flag to the app's state and hide what would run, change or
  delete through the app's own conditionals, not an overlay.
- Store in the snapshot whatever main computed on demand (diffs, file lists):
  the page cannot run git or read files.
- Scrub before publishing: home path, user name, host name, git email, auth
  headers, cookies. Then search the output for each value, JSON-escaped forms
  included, and refuse to write it if any survives.
- In CI that only builds the page, `npm ci --ignore-scripts` skips Electron's
  binary download, which is a postinstall script; Vite still builds, since its
  native parts arrive as optional dependency packages.
