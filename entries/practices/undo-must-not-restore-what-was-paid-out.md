---
title: An undo that restores an edit's before-state hands back what the edit already paid out
tags: [game-design, undo, state]
added: 2026-12-01
---

## Fact

When an edit has a side effect the undo system does not track (an item into
an inventory, coins, a score), replaying its recorded before-state puts the
source back while the reward stays: edit, undo, repeat is a duplication loop.
Record each rewarded cell as it would be with the reward taken (emptied), not
as it was.

## Why it matters

The loop is silent: every step looks like normal play, and nothing breaks
until an economy fills up. The blunt fix, refusing undo for any edit that
rewarded something, makes big edits (a structure placed over a field with a
few pickups in it) impossible to take back. Merely dropping the rewarded
cells from the undo record is not enough either: when the same edit put
something else in such a cell, undo leaves that piece behind.

## How to apply

- Make the reward explicit in the edit's plan (which cells it collected),
  and pass it to wherever the undo record is built.
- For those cells, record the emptied value (air, or the fluid that would
  flow in) as the before-state; drop a cell whose emptied value equals what
  the edit left, and drop the whole record when nothing remains.
- Test the loop directly: collect, undo, and check the inventory kept its
  gain and the item did not come back, through every edit kind that can
  collect (direct pick, pick of what held it, a structure placed over it).
- In a randomly generated world, a test of a large edit must expect every
  collectable in its footprint to come back emptied, not only the one the
  test planted.
