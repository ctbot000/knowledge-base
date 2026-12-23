---
title: Puppeteer's evaluate counts as a user gesture, so a test of "sound starts with the first click" passes without a click
tags: [testing, automation, puppeteer, web-audio, chrome]
added: 2026-12-23
sources:
  - https://github.com/puppeteer/puppeteer/blob/main/packages/puppeteer-core/src/cdp/ExecutionContext.ts
  - https://developer.mozilla.org/en-US/docs/Web/API/UserActivation
---

## Fact

`page.evaluate()` sends `userGesture: true` to Chrome, and so does everything
built on it: `waitForFunction()`, `$()`, `title()`. After the first such call the
page has had its "user activation": `navigator.userActivation.hasBeenActive` is
true and a new `AudioContext` runs instead of being suspended. Seen with
puppeteer-core 26.3 and Chrome 159; without any call the context stays
suspended, in headless mode too.

## Why it matters

Waiting for the page with `waitForFunction()` already switches off what the test
wants to see: the autoplay rule, a "Click for sound" hint, a video that may not
start by itself. The test passes and says nothing about a real visitor.

## How to apply

Let the page report its state by itself, and call nothing before the real click:

```js
await page.evaluateOnNewDocument(() => setInterval(() =>
  console.debug('ST ' + JSON.stringify({ audio: window.ctx?.state })), 150));
page.on('console', m => { if (m.text().startsWith('ST ')) state = JSON.parse(m.text().slice(3)); });
await page.goto(url);            // then wait for `state`, not with waitForFunction
await page.mouse.click(x, y);
```

A bare `Runtime.evaluate` through `page.createCDPSession()` does not activate
the page either.
