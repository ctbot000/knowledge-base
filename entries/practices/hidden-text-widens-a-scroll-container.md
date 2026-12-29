---
title: Visually hidden text inside a horizontal scroller widens the whole page unless the scroller is positioned
tags: [css, overflow, accessibility]
added: 2026-12-29
---

## Fact

The usual `.visually-hidden` rule is `position: absolute`. A box with `overflow: auto` clips and
scrolls an absolutely positioned descendant only if it is, or contains, that element's
containing block. Without `position: relative` on the scroller, hidden text in a far column
stays at its place in the full-width table and counts towards the page's width.

## Why it matters

On a phone the page scrolls sideways although every visible element fits, and looking for the
wide element finds nothing. A table of eight 100px columns in a 320px window made the page 836px
wide; with the scroller positioned it was 320px.

## How to apply

```css
.scroller { overflow-x: auto; position: relative; }
```

- Test for it: `document.documentElement.scrollWidth <= innerWidth` at 320px, with tables open.
- The same goes for hidden captions, `sr-only` labels in cells and absolutely placed badges.
