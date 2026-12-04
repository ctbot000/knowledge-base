---
title: When every client simulates an entity itself, only one client may decide what it does to shared state
tags: [multiplayer, simulation, networking, game-design]
added: 2026-12-05
---

## Fact

Some game entities are never sent over the wire: each client moves its own
copy from inputs it already has, like a pet trailing its owner as that client
sees the owner. That is fine for looks. It breaks once a copy decides an
action with a shared effect on its own, such as walking to a plate and eating
a piece, gated by a cooldown it keeps itself. The copies drift apart. A
client that joined late, or a background tab that stalled, has its timer at
another phase. Its copy acts when the authoritative one did not, and is
somewhere else when the shared change does land.

## Why it matters

Each client looks right alone and in a test where every page starts together,
so the drift shows only in play. Other players see the entity act with no
effect: it munches at a plate that stays full. Then the effect lands with no
action: a piece vanishes while the entity sits elsewhere. Gating each copy
more tightly (waiting until the owner looks still, say) makes it worse,
because the remote view of the owner jitters.

## How to apply

- Let one client decide: the owner's, or whichever owns the entity. Its copy
  alone runs the decision and the cooldown.
- Have it send the decision with its target the moment it is made ("off to
  dish D"). The server relays it, and every other client steers its copy
  there.
- Make the shared change a server operation from that client ("my pet ate at
  D"), and have the server compute the result. Don't take a client-described
  result with a flag that skips the usual accounting.
- Play the payoff on followers when the server's word arrives. If the copy is
  still on its way, play it on arrival. Give followers a timeout for when no
  word ever comes.
- Let lagging followers hurry (run instead of walk), since they start one
  network hop late.
