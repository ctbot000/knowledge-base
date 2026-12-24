---
title: A small model fills in every field of a JSON schema, even when it wants nothing done
tags: [llm, structured-output, local-inference, agent-design]
added: 2026-12-25
---

## Fact

With tools, a model that wants nothing done makes no call. With structured
output it must write every field the schema has, each time. A small model
then does two things a large one with tools does not: it writes "none" or
"nothing" into free-text fields, and it repeats in an action field what is
already happening, because the sentence it is writing mentions it.

## Why it matters

Measured with a game character whose schema has `say`, `action`, `build`
and `remember`, on 51 recorded requests: asked "what are you making?"
while a build was under way, Gemma 4 at 12B and at about 4B both answered
rightly ("a big red rocket!") and named the rocket in `build` again. Read
as an order, that stopped the work and started it over. The smaller one
also ordered a new castle while showing off the one it had just finished.
Every answer was valid JSON and sounded right, so the logs looked fine.

## How to apply

- Read "none", "nothing", "n/a" and their translations as empty in every
  optional field.
- Take an action that repeats what is under way as no action.
- Honour actions only in answers to a request. In answers the program
  itself asked for ("you just finished X, tell them"), use the words only.
- Say in the prompt what cannot be done, and check it in code too: when an
  answer promises it anyway, do not say that answer, ask for an apology.
- Judge a model by what the program would do with its answers, not by how
  they read.
