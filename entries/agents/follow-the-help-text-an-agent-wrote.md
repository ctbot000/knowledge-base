---
title: An agent's tests check that a help text is there, not that it is right, so do what the text says, to the letter
tags: [agents, llm, testing, code-review]
added: 2026-12-30
---

## Fact

What an LLM agent writes for users to read (a rule, a hint, a how-to) can be
wrong beside code that is right, and all its tests pass. Two models each built a
game that drills addition. Both games add correctly, and both explain carrying
with the two digits the wrong way round: "when it goes over 10, write only the
tens digit and carry 1". Of one game's 2,214 tests, one looked at that hint. It
asked whether the word "carry" is in it.

## Why it matters

Nothing compares the sentence with the code: no test, no type check, and no
script that plays the page, since it reads the result and not the help. A few
lines further down, the page worked an example out correctly, so a reviewer who
skims takes the rule for right, too. It is the part that users learn from.

## How to apply

- List the sentences that tell a user what to do, and carry each one out by
  hand, on an ordinary input and on an awkward one. By that rule 47 + 38 is 81.
- One input is not enough, since a wrong rule can fit by chance: 47 + 34 is 81
  by the wrong rule and by the right one.
- Where the code knows the rule, let the code write the example ("7 + 8 = 15:
  write 5, carry 1"), and test that text against the function.
