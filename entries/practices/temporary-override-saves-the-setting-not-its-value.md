---
title: A temporary override must save the setting it replaces, not the value that setting resolved to
tags: [state, ui, settings]
added: 2026-12-13
---

## Fact

Code that swaps a user's selection for a while and puts it back later (a tool
or weapon equipped for a situation, a theme forced for a screen, sound muted
for a call) has to snapshot the stored selection, "auto" and "none" included,
not the item that selection resolved to at that moment. And it stops owning
the slot the moment the user changes it themselves.

## Why it matters

Writing back the resolved value quietly turns an automatic choice into a fixed
one: "the best one I have" becomes "this one", so the next upgrade is no longer
picked up, and "follow the system theme" becomes "dark" for good. A revert that
still fires after the user picked something else in the meantime undoes their
choice, which reads as the app fighting them.

## How to apply

- Save the raw fields that define the selection (`{ pick: '', off: false }`),
  not `resolve(selection)`, and write them back as they were; check only that
  what they refer to still exists.
- Remember what the override put in place. Before reverting, check the current
  selection is still that; if it is not, drop the pending revert.
- When the revert waits for a condition to end (an enemy leaving range), use a
  wider radius to keep the override than to start it, plus a short grace
  period, so it does not flap at the edge.
- Related: a restore level read from the live value latches an override that
  is already in place (see the duck-and-restore entry under web front end).
