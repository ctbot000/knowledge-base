---
title: content-visibility auto does not make a long list cheap, and it sends scroll-to-end short
tags: [css, performance, frontend, react]
added: 2026-12-18
sources:
  - https://developer.mozilla.org/en-US/docs/Web/CSS/content-visibility
  - https://developer.mozilla.org/en-US/docs/Web/CSS/contain-intrinsic-size
  - https://tanstack.com/virtual/latest/docs/api/virtualizer
---

## Fact

`content-visibility: auto` skips the rendering of an element's contents while
it is off screen, but every row is still created: a framework still builds
all of them and the DOM still holds them all. Rows that were never on screen
take their `contain-intrinsic-size` placeholder height, so the list's height
changes as rows render, and `scrollTop = scrollHeight` lands short of the
end. In a list of 3,000 variable-height rows, adding it made the first draw
slower, not faster (about 1 s became 2.4 s), while virtualizing brought it
under 0.1 s.

## Why it matters

A log, trace or chat view that grows without bound gets slower every time it
is opened, and "follow the newest entry" stops working, so the newest entry
is hidden below the fold.

## How to apply

- Virtualize lists that can reach thousands of rows: render only the rows in
  view and measure each one as it mounts (TanStack Virtual's `measureElement`
  handles variable and changing heights).
- Scroll to the end with the virtualizer (`scrollToIndex(last, { align:
  'end' })`), and only while the user is already near the end.
- Keep per-row UI state, such as which rows are expanded, outside the row
  component: a row scrolled out of view is unmounted and forgets it.
- When an ancestor scrolls and content sits above the list (sticky filters),
  pass the list's offset as the scroll margin and translate rows by
  `start - scrollMargin`.
