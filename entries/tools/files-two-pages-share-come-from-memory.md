---
title: When a window goes on to another page, the files both pages use come from Chromium's memory, and a request handler is not asked
tags: [chromium, electron, devtools-protocol, automation, cache]
added: 2026-12-29
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Network/#event-requestWillBeSent
  - https://www.electronjs.org/docs/latest/api/protocol#protocolhandlescheme-handler
---

## Fact

After a navigation in the same window, a script or stylesheet that the page before had
loaded too is taken from the renderer's memory. Electron's `protocol.handle` is not
called for it a second time. `Network.requestWillBeSent` of the DevTools protocol
reports it all the same.

## Why it matters

A list of what a page needs, kept by the handler that serves the files, is complete for
the first page and lacks the shared files of every next one. A tool that reloads or
retests pages by such a list then misses a change to exactly the files that matter to
several pages.

## How to apply

- Take what a page loaded from `Network.requestWillBeSent`, not from the server or an
  interception handler.
- Start a new list at `Page.frameNavigated` without a `parentId`. The page's own address
  was requested before that, so move it from the old list to the new one.
- What a worker loads by `importScripts` is not reported for a page. Only the handler
  sees it.
