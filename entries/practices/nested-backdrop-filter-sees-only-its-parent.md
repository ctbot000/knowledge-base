---
title: A backdrop-filter does not blur the page when an ancestor has opacity, a filter or a backdrop-filter of its own
tags: [css, frontend, backdrop-filter]
added: 2026-12-23
sources:
  - https://drafts.csswg.org/filter-effects-2/#BackdropRootTriggers
---

## Fact

`backdrop-filter` samples only what is painted since the nearest *backdrop
root*. An ancestor with `opacity` below 1, `filter`, `backdrop-filter`, a mask,
`clip-path`, a blend mode or `will-change` for one of these is such a root, so
the page behind that ancestor is out of reach. Over sharp stripes, a child with
`blur(20px)` erased them; inside a parent with `opacity: .99`, a no-op `filter`
or a 1 px backdrop blur, it left them exactly as sharp as outside (Chrome 159).

## Why it matters

A frosted menu that opens from a frosted toolbar comes out as clear glass, with
the page's text showing through its own. The computed style still reports the
blur, and a menu inside a panel that fades in is clear only while it fades.

## How to apply

- Render the popup outside the frosted element (the top layer via `popover` or
  `<dialog>`, or a sibling), or give it an almost opaque background.
- Put the parent's frost on a `::before` pseudo-element, so the parent itself
  is not an ancestor with a filter.
- Animate a frosted panel's background or `transform`, not its `opacity`.
