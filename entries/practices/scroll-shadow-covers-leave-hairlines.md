---
title: Scroll shadows made of backgrounds show a hairline when the box is a fraction of a pixel in size
tags: [css, scrolling, backgrounds]
added: 2026-12-29
---

## Fact

The script-free scroll shadow paints covers with `background-attachment: local` over shades with
`scroll`. The two are snapped to device pixels separately, so when the box starts or ends
between pixels a cover can miss the outermost row or column, and the shade shows there as a
thin line at an end where nothing more can be scrolled.

## Why it matters

It appears only at some widths, zoom levels and densities, and looks like a stray border on
tables that do not scroll at all.

## How to apply

Keep the shades 2px away from every edge, along the edge as well as across it:

```css
background:
  linear-gradient(to left, var(--page) 40%, transparent) right / 2rem 100% local,
  linear-gradient(to left, transparent 2px, var(--shade) 2px, transparent)
    right / 0.625rem calc(100% - 4px) scroll;
background-repeat: no-repeat;
```

Shades for the other three sides need the same; otherwise the ends of one show at the corners.
