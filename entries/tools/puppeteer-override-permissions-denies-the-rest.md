---
title: Puppeteer's overridePermissions denies every permission left off its list, so granting only clipboard-read breaks the page's copy button
tags: [puppeteer, testing, clipboard, permissions]
added: 2026-12-23
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Browser/#method-grantPermissions
  - https://pptr.dev/api/puppeteer.browsercontext.overridepermissions
---

## Fact

`context.overridePermissions(origin, list)` is the protocol call
`Browser.grantPermissions`, which rejects everything not in the list, including
what a page may do by default. Headless Chrome allows
`navigator.clipboard.writeText()` after a click and refuses `readText()`. Grant
`clipboard-read` alone, to check what was copied, and `writeText` now fails
with "Write permission denied" while `readText` resolves to `""`.

Adding `clipboard-write` does not help: plain-text `writeText` is
`clipboard-sanitized-write` (Chrome 159, Puppeteer 26).

## Why it matters

The test reads an empty clipboard and blames a copy button that works for every
visitor. If the page catches the failure and falls back, no error shows either.
Any other permission granted for a test takes the clipboard away the same way.

## How to apply

```js
await context.overridePermissions(origin, ['clipboard-read', 'clipboard-sanitized-write'])
```

- List every permission the page uses, not just the one the test adds.
- Before calling an empty clipboard a bug, check that the write resolved.
