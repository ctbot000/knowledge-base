---
title: A test of a page's Content-Security-Policy passes vacuously through page.evaluate, and the console is silent about a refusal the page catches
tags: [testing, automation, playwright, csp, electron, chrome]
added: 2026-12-28
sources:
  - https://chromedevtools.github.io/devtools-protocol/tot/Runtime/#method-evaluate
  - https://developer.mozilla.org/en-US/docs/Web/API/Document/securitypolicyviolation_event
---

## Fact

Code run through Playwright's `page.evaluate()` may call `eval` and
`new Function` in a page whose policy forbids both, and so may the page's own
functions when they are called from there. (The DevTools protocol's
`Runtime.evaluate` lifts that part of the policy by default:
`allowUnsafeEvalBlockedByCSP`.) The same function, called by the page itself, is
refused with an `EvalError`. If the page catches that, nothing is written to the
console. Only the `securitypolicyviolation` event tells. Seen with Playwright
1.65 in Chrome 159 and in Electron.

## Why it matters

Libraries probe for `new Function` and carry on without it; Zod 4 does when it
builds an object schema. In an app with a strict policy that is a violation on
every start. A test that calls the library through `evaluate`, or that watches
the console for "Content Security Policy", finds nothing.

## How to apply

Listen for the event before the page does the thing, and let the page do it, by
a click or a load:

```js
const refused = await page.evaluateHandle(() => {
  const seen = [];
  document.addEventListener('securitypolicyviolation', (e) => seen.push(`${e.violatedDirective}: ${e.blockedURI}`));
  return seen;
});
// …click what runs the code…
expect(await refused.jsonValue()).toEqual([]);
```

To see that the listener works, provoke one from the page's own task:
`page.evaluate(() => { setTimeout(() => { try { new Function('') } catch {} }) })`.
For Zod, `z.config({ jitless: true })` before the first schema stops the probe.
