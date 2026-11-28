---
title: A disguised object in a networked game stays secret only if clients get exactly the real object's data until the reveal
tags: [game-design, networking, multiplayer]
added: 2026-11-28
---

## Fact

A decoy (a treasure chest that is really a monster, an impostor among props)
is only undetectable if every client receives it as the genuine object — the
same type id, through the same messages — while the "fake" flag lives only on
the authoritative server. A lookalike entity that merely renders the same is
told apart through every path where the client treats entities and objects
differently.

## Why it matters

Paths that betray a lookalike: the entity list on the wire or in client state
(its kind is right there), minimap dots, health bars and name tags, the
interaction prompt the real object shows, draw distance (entities are culled
sooner than world geometry), shadows (moving things often cast shadow-map
shadows that static props do not, or get blob shadows), idle sounds and
collision. Each needs a special case, and the one that is missed gives it away.

## How to apply

- Keep the secret as a flag on the server's placement record; send clients
  the genuine object's id and nothing else.
- Reveal in one server tick: remove the object and spawn the entity at the same
  spot and facing, sending the entity before the removal, so no client draws a
  frame with neither (a frame with both is invisible if they match).
- Build the revealed entity's model from the real object's own geometry and
  materials, and test the swap by comparing bounding boxes in every facing.
- Check the flag on the server before any interaction consumes something (a
  key, a charge); the client cannot know, so it must not decide.
- Close anything the client opened for the object when the reveal arrives: it
  may have been opened in the lag before the server saw the player near.
- Place decoys after the genuine objects, from a random stream of their own,
  so adding them moves nothing already placed
  ([[new-generated-content-goes-last-on-its-own-rng]]).
