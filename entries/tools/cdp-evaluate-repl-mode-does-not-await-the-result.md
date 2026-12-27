---
title: The DevTools protocol's Runtime.evaluate in replMode answers {} for a script that ends in a promise, awaitPromise or not
tags: [devtools-protocol, chromium, automation, javascript]
added: 2026-12-28
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#method-evaluate
---

## Fact

With `replMode: true` a script may use `await` at its top level, and `awaitPromise`
waits for that. But when the last expression is itself a promise, as in
`async function run() { … } run()`, the result is the promise: an object that
`returnByValue` turns into `{}`, before the function is done.

## Why it matters

The caller gets a result that looks like an empty answer, not like an error, and
reads the page before the script has changed it. It is the usual shape of scripts
that people and language models write.

## How to apply

- Leave `returnByValue` out. If the result has `subtype: 'promise'`, wait for it
  with `Runtime.callFunctionOn`, its `objectId`, `awaitPromise: true` and
  `functionDeclaration: 'async function () { return await this }'`.
- `timeout` ends only work without a pause, such as an endless loop, which then
  comes back as "Internal error". For a script that waits forever, race the
  command against a timer of your own.
- `Runtime.terminateExecution` frees a page that is stuck in a loop, and the page
  can be read afterwards.
- An error that a later `catch` takes care of is announced first and withdrawn by
  `Runtime.exceptionRevoked`; drop it from your list then.
