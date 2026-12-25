---
title: In Chrome, an instant scroll made during a smooth scroll ends off its target
tags: [javascript, dom, scrolling, chrome]
added: 2026-12-25
sources:
  - https://issues.chromium.org/issues/40722572
  - https://issues.chromium.org/issues/41287425
---

## Fact

While `scrollTo` or `scrollIntoView` with `behavior: 'smooth'` is under way,
an instant scroll of the same container (`scrollTo({ behavior: 'instant' })`,
`scrollTop = …` or an instant `scrollIntoView()`) lands beside its target in
Chrome. The animation is cancelled, but its last step on the compositor thread
is still added on top. Known since 2016, and still so in Chrome 160 (2026);
Firefox lands exactly.

`scrollTop` read right after the jump gives the right value. The error comes
with the next frame: one step of the animation, about 10 px near its ends and
up to 100 px in the middle of a long one.

## Why it matters

A list that glides to an item and is then redrawn, filtered or switched to
another tab "sometimes" opens a little scrolled, only when the user is quick.
A check made in the same turn passes, so the scroll code looks right.

## How to apply

- Make the jump again in the next frame:

  ```js
  const jump = () => box.scrollTo({ top, behavior: 'instant' });
  jump();
  requestAnimationFrame(jump);
  ```

- Repeating it in the same turn, or turning `overflow` off and on around it,
  does not help. Scrolling smoothly to the new place does: that retargets the
  scroll under way.
- To reproduce: start a smooth scroll, jump after 100 ms, and read `scrollTop`
  a second later.
