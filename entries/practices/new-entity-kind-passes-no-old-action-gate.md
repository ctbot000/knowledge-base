---
title: A new kind of game entity can look hittable on every client while the server silently drops each hit
tags: [game-design, networking, multiplayer, testing]
added: 2026-11-29
---

## Fact

Server handlers for player actions often admit only the entity categories
that existed when they were written ("hits count on camp monsters, marching
monsters, or roaming ones where roaming is on"). An entity of a new category,
such as one spawned by a trap or a script, fits none of the clauses, so the
server ignores every action on it without an error. Meanwhile the client plays
its own feedback (swing, flash, sound) and the entity looks hittable.

## Why it matters

The new enemy cannot be beaten, and nothing looks broken. Tests miss it when
they spawn the entity and remove it through internal calls (`kill()`, "stage
won" cleanup, loot tables) instead of sending the player's action through the
server's message handler.

## How to apply

- When adding an entity category, search the server for every guard on the
  actions players take on entities (hit, land on, grab, talk) and check that
  each one admits it.
- Test at least one defeat through the real message path: send the action
  message to the room or session handler and assert the pop, the loot and the
  stats.
- Once, play it in a real client with real input (key presses, not internal
  calls) until it is beaten. The server's state is the referee, not the
  client's effects.
- Related: [[disguised-object-is-the-real-one-on-the-client]].
