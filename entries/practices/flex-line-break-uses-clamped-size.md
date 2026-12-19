---
title: A flex item's max-width also caps the size used for line breaking, so flex-basis:100% stops forcing its own line
tags: [css, flexbox, layout]
added: 2026-12-19
sources:
  - https://www.w3.org/TR/css-flexbox-1/#algo-line-break
  - https://www.w3.org/TR/css-flexbox-1/#hypothetical-main-size
---

## Fact

In a wrapping flex container, items are collected into lines by their outer
**hypothetical main size**: the flex base size clamped by `min-width` and
`max-width`. An item with `flex: 1 1 100%; max-width: 420px` therefore counts
as 420px, not as the whole line, and in a container wider than that the next
item joins its line.

## Why it matters

The usual way to put one wide figure above a row of small ones is to give it
`flex-basis: 100%`. With a cap on the same element the figure ends up beside
one of the small items instead. It only shows when the container is wider than
the cap, so a phone-width check passes and the desktop layout is wrong.

## How to apply

Keep the cap off the flex item. Wrap the figure in an item that takes the whole
line and let the inner element carry the limit:

```css
.wide { flex: 0 0 100%; display: flex; justify-content: center; }
.wide > svg { max-width: 420px; width: 100%; }
```

Alternatively, force the break with an empty `flex-basis: 100%` element after
the figure. Check the layout at a width above the cap, not only on a phone.
