---
title: A model handing a task to another model must pass on the user's own words, not only its paraphrase
tags: [llm, agents, tool-calling, prompting]
added: 2026-12-05
updated: 2026-12-25
---

## Fact

When a chat model turns a request into a tool argument that a second model
(a designer, a coder, a planner) carries out, the paraphrase can hold a wrong
step, and the second model follows it faithfully. Asked to change a sign
from DAILY to DAISY, GLM-5.4 (at low effort) wrote "turn the I into an S,
and the L into a Y". The designer built DASYY. It had no way to know the
goal, because the goal was not in its prompt.

A compaction summary is such a hand-over, from a model to itself. Asked to add
a game, a 9B model quoted the request in its first summary and explained it
right below as "an extension of the existing speed game rather than a
standalone new game". Each later summary copied the guess with the request.

## Why it matters

Each model does its own part right, so the result looks like the second
model's failure ("it can't spell"), and nothing errors. Steps written by
the first model are worse than a plain request: they replace the goal with a
derivation that nobody checks.

## How to apply

- Pass the user's words through verbatim, next to the first model's
  summary, and say which one wins when they disagree.
- In a compaction summary, a quote alone is not enough: keep the user's words
  under their own heading, and the model's reading of them marked as such.
- Describe the tool argument as the outcome, not the steps: "what it
  becomes, not how to do it" ("spell DAISY instead of DAILY").
- For exact content (spelling, numbers, names), have the second model write
  out the target first and check its work against that.
