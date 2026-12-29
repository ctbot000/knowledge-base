---
title: A coding agent's tests are built on the same guesses as its code
tags: [agents, llm, testing, code-review]
added: 2026-12-02
updated: 2026-12-30
---

## Fact

An LLM coding agent often asks itself the right question (what is this
constant, can the camera see that, is that part of the picture transparent) and
then answers it with a guess ("presumably ~5", "should be fine") instead of
reading the code. The tests it writes next rest on the same guess, so code and
tests agree, and they pass while the feature is wrong.

## Why it matters

A green run from the agent shows only that it was consistent. Reading its tests
or its PR description finds nothing. The bug shows up only where a real user
differs from the agent's guess: further away, on another input device, from
another viewpoint. A check can go wrong the same way. When several modules
export one name with different values, a search for the definition finds the
wrong one, and the agent reports the guess as confirmed.

## How to apply

- Reviewing an agent's change, search its reasoning for hedges ("presumably",
  "probably", "I haven't read", "should be fine") about facts the code defines,
  and check those first. Expect hundreds in a long run, so filter them by the
  feature's own nouns.
- Test from the edges the agent's tests skipped: the far end of a range, the
  other input device, the other player's view.
- Check a value through the binding in scope (the file's own import), not by
  searching for the name.
- When it changes what a test expects, ask where the new number comes from, and work one
  out by hand. An agent can fit a right test to code that it has just broken: the two
  agree again, and only other tests that need the same function still fail.
- In the agent's instructions, name the specific checks that reviews keep
  finding. Agents tend to follow a concrete check ("run it on touch too") where
  a general "read before you change" did not stop the guessing.
