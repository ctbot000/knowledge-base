---
title: Owned items saved as a count along an ordered list change meaning when the list changes, so save them as stable keys
tags: [persistence, schema-evolution, sync, data-modeling]
added: 2026-12-05
sources:
  - https://protobuf.dev/programming-guides/dos-donts/
---

## Fact

A save that says "owns the first n items" (or "picked item i") of a list in
the code is only as stable as that list's order. Putting a new item anywhere
but the end silently changes what every stored number means. Renumbering the
saved data to make up for it breaks every client still running the old code,
such as an open tab or an app not yet updated: it reads the new numbers the old
way, and saving back shifts them again.

## Why it matters

Players are given items they never bought, or lose ones they did. A strict
progression also puts everything after the inserted item behind its price.

## How to apply

- Save the set of owned keys, and the pick as a key. A new item is then one
  more entry, placed wherever it belongs.
- Read old saves by converting the count into keys through a frozen copy of
  the old order, never the current list.
- While old clients may still run, also write the old field, computed from
  the keys (the longest owned run from the start of the frozen order), so
  they read something true.
- Ownership only grows, so merge two copies of a profile by the union of
  their keys, not by taking the newer copy. Otherwise an old client that
  cannot see a new item drops it on its next save.
