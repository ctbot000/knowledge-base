---
title: A cape drapes over moving legs without a cloth simulation when each length of it takes the largest angle among straight down and the tangents past what lies below
tags: [animation, cloth, skinning, procedural]
added: 2027-01-01
---

## Fact

Seen from the side, hanging cloth is a string pulled taut by its own weight. So
go once down its chain of joints, and give each length the angle furthest out
behind among: straight down, the tangent past each ball of the body below that
joint, and the angle that keeps its end off the floor.

## Why it matters

A cape that only follows the back's line stands out like a board when its wearer
bends, and a wide step puts the leg through it. A particle cloth costs far more,
jitters and needs tuning. This is a few hundred additions a frame, with no
iterations, and cannot blow up.

## How to apply

- Work in the torso's frame, in the plane seen from the side, with "down" turned
  into that frame, so the cloth hangs plumb however far the torso leans.
- Put balls along the legs, seat, back and heels. For one `a` below the joint
  and `b` ahead of it, with radius `r` and a little clearance, the angle needed
  is `asin(r / hypot(a, b)) - atan2(b, a)`.
- Look at every ball further down, not only those within this length's reach.
  That is what keeps the string taut, so no length ever ends inside a ball.
- Fade a ball out as it passes the cloth's side edge, or the cloth jumps when a
  leg steps out from under it.
- Smooth the angle with a critically damped spring, then take the larger of that
  and what is needed: the cloth falls back gently and is never late for a leg.
- To test it, count the skinned mesh's points inside capsules round the leg
  bones through every pose. It should be zero.
