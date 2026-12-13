---
title: A wait for an effect that more than one cause produces can pass on the wrong cause and race the right one
tags: [testing, flaky-tests, async, simulation]
added: 2026-12-14
---

## Fact

A test that triggers an action and waits for its effect (a sound played, a log
line, an event) also passes when something else produces the same effect: an
idle animation, a periodic grumble, another actor's timer. The test moves on
while the action it triggered is still pending, and that action lands in the
middle of the next step.

## Why it matters

The failure shows in a later assertion that looks unrelated to the wait, and
only when the other cause happens to come first. Typical chain: a forced attack
is still winding up, the test resets health and stages the next hit, both hits
land, the player is knocked out and respawned with full health, and the
assertion reads "the hit took nothing".

## How to apply

- Before choosing an effect as a wait condition, search for every place that
  emits it. A sound, toast or event shared by two code paths is not evidence of
  either.
- Wait on state only the intended cause changes, ideally state that stays
  changed: a move counter advanced past the forced move and the move slot empty,
  the id of the event, a field the action sets.
- Put what the assert reads, as it changed, into the assert message (every
  health value taken, with the message that carried it), so the next failure
  names the extra cause instead of only the wrong number.
