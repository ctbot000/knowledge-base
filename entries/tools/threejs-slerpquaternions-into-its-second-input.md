---
title: Up to r188, three.js's Quaternion.slerpQuaternions written into its second input returns the first input unchanged
tags: [threejs, quaternion, aliasing, animation]
added: 2027-01-01
updated: 2027-01-02
sources:
  - https://github.com/mrdoob/three.js/blob/r188/src/math/Quaternion.js
  - https://github.com/mrdoob/three.js/pull/36235
---

## Fact

`q.slerpQuaternions(from, q, t)` gives `from` for every `t` (r188 and earlier).
The method was `this.copy(qa).slerp(qb, t)`, so when `this` is `qb` the target is
overwritten before it is read. Written into the first input it works. Pull
request 36235, merged for r189, fixes it.

## Why it matters

Nothing throws and the result is a valid rotation, so it reads as an easing that
never starts: a limb or a camera stays at its old angle until the blend is over,
then snaps. It is easy to assume the call is safe, because the sibling methods
are: `Vector3.lerpVectors`, `Color.lerpColors` and
`Quaternion.multiplyQuaternions` all take `this` as either input.

## How to apply

- To ease a freshly computed target from an old value, in place, go the other
  way: `target.slerp(from, 1 - t)`. It is the same rotation, but when the dot
  product of the two is negative all four numbers have the opposite sign, so
  compare results with `angleTo`, not `equals`.
- Or write into a third quaternion.
- When a blend seems stuck, look for a method that is given the object it is
  called on.
