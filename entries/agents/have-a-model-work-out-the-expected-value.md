---
title: A small model reads a wrong value off its own test and calls the work done; ask under the result what each value should be
tags: [agent-design, llm, testing, prompts]
added: 2026-12-28
---

## Fact

A test script that returns values instead of comparing them leaves the judging
to the model, and it often does not judge. Shown that its converter made 20 °C
of 32 °F, a 35B model wrote "typing 32 in Fahrenheit shows 20 in Celsius" into
its summary and was done in 5 tries of 6. One sentence under the result changed
that: with "Work out what each value should be, and compare." it went after the
fault in 5 of 6, with "Is each value what it should be?" in 4 of 6.

## Why it matters

The evidence of the bug is in the transcript, reported as proof that the work is
right, so a person who reads the summary quickly believes it, too. More tests do
not help while nobody compares what they return.

## How to apply

- Put the sentence in the tool's result, right under the values. In the system
  prompt or in the tool's description it is far from the moment it is for.
- Leave it out where the script returned nothing or did not finish: there is
  nothing to compare, and the result should say that instead.
- It does no harm to right work: after a right result the same model changed
  nothing in 6 tries of 6, and tested a little more in 2.
- Reading such a transcript yourself, check the numbers in the summary, not the
  adjectives.
