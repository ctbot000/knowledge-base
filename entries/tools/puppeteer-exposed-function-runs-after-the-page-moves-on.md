---
title: A page's call to a Puppeteer exposeFunction runs in Node after the page has moved on, so a screenshot it asks for shows a later state unless awaited
tags: [puppeteer, automation, testing, cdp, javascript]
added: 2026-12-05
sources:
  - https://pptr.dev/api/puppeteer.page.exposefunction
  - https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#method-addBinding
  - https://tc39.es/ecma262/#sec-await
---

## Fact

A function exposed with `page.exposeFunction` is a CDP binding: the page's call
only posts a message and gets a promise back, and the Node side runs when that
message arrives. Page code that does not await it carries on at once. So a
`shot()` helper that calls `page.screenshot()` from Node photographs whatever the
page did next (a dialog closed, the camera turned), and if the script that
called it returns first and the caller then closes the browser, the picture is
never taken and no error says so.

## Why it matters

Helpers like this are handed to scripts that someone else writes, a person or a
model, who will write `shot('x'); closeDialog();` and then hunt for why the
dialog is missing from the picture, or why there is no picture at all.

## How to apply

- In the page, keep every call's promise and `await Promise.allSettled(...)` on
  them in a `finally` before the evaluated function returns, so none is lost.
- To name the calls that were not awaited, return a thenable rather than the
  promise: `await` calls a thenable's `then`, which can mark the call awaited.
  Overriding `then` on a native promise does not work, because `await` skips
  `then` for a native promise.
- Give that thenable `catch` and `finally` too (built on its `then`): with
  `then` alone, `shot('x').catch(...)` throws a TypeError.
- Document the helper as `await shot(...)`.
