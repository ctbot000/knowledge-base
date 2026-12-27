---
title: JavaScript's sin, cos, exp and hypot return different last bits in different engines
tags: [javascript, floating-point, multiplayer, determinism]
added: 2026-12-28
sources:
  - https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-function-properties-of-the-math-object
---

## Fact

`+ - * /` and `Math.sqrt` give the same bits in every JavaScript engine. The other
curves do not: the specification leaves `sin`, `cos`, `tan`, their inverses, `exp`,
`log`, `pow`, `cbrt` and `hypot` to the implementation. Over the same 20,000 random
inputs, V8 14.6 and the JavaScriptCore of macOS 27.2 disagreed on:

| function | results that differ |
| --- | --- |
| `hypot` | 38% |
| `cbrt` | 11% |
| `exp` | 10% |
| `sin`, `cos` | 4.6% |
| `atan2` | 2.8% |
| `pow` | none here, but not promised |
| `sqrt` | none |

## Why it matters

Anything that several browsers each compute for themselves and must agree on (a shared
simulation, a world grown from a seed, a hash of geometry) can drift apart between
Chrome and Safari. Tests do not show it, because every copy in them runs in one engine.
A difference in the last bit only matters where a result is then compared, floored or
fed back into itself, so it turns up rarely and cannot be reproduced on one machine.

## How to apply

- Send whole numbers: quantize an action before it is applied anywhere, the sender's own
  copy included, and let every copy compute from those.
- In the shared part, keep to arithmetic and `Math.sqrt`. Write `Math.hypot(x, y)` as
  `Math.sqrt(x * x + y * y)`; it is the easiest one to miss.
- Where a constant shape needs a sine, round it to a coarse grid once
  (`Math.round(v * 4096) / 4096`), and check that no value sits near a rounding edge.
- Store state in small integers rather than accumulating floats: an error that rounds
  away at every step cannot build up.
- Two engines are enough to test with: on macOS, compare `node` with the `jsc` helper
  inside the system's JavaScriptCore framework.
