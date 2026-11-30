---
title: A permission exemption for one kind of edit must re-derive the whole edit and match it exactly
tags: [multiplayer, security, validation]
added: 2026-11-30
---

## Fact

When a server refuses a player's edits but exempts one narrow kind (picking up
a collectable where only the owner may build), checking only that the target
is of that kind lets anything else ride along in the same message. Recompute
the edit the exempt action would make from its target, with the same function
the client uses, and accept only an exact match.

## Why it matters

Edit messages in block or map games are batches of cell changes, and even the
legitimate action can span several cells: water flowing into the hole, things
it held up falling. A check on "the first cell is an item being cleared"
passes a batch that also clears the wall beside it. A check that is merely
similar on client and server disagrees on edge cases, and with an optimistic
client that pays out at once (the item into an inventory), every case the
server refuses leaves the reward kept for an edit that never happened.

## How to apply

- Put the predicate in shared code: `isExemptEdit(world, kind, cells)` derives
  the canonical cells from the target (the first cell) and compares the whole
  array, so extra, missing or altered cells all fail.
- Call it on the client before applying anything, and on the server before the
  permission check, both against the world as it stands before the edit.
- Keep stricter refusals (read-only worlds, protected regions) ahead of the
  exemption, so it lifts only the one rule it is meant to.
- Test the refusals too: the target with a neighbour added, the target turned
  into something else, and the same cells sent under another edit kind.
