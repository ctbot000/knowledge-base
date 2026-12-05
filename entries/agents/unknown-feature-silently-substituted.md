---
title: A model asked for a feature its tools never mention substitutes the nearest one, silently
tags: [llm, agents, tool-calling, prompting]
added: 2026-12-05
---

## Fact

An LLM agent asked for a feature that its tool schemas and instructions do
not describe does not refuse or ask. It does the nearest thing it can
express, then reports success in the user's own words. Asked to build
something "with micro bricks" (a finer building material added to a game
after its agent's design tool was written), GLM-5.4 designed an ordinary
block build, named it "made of micro bricks" and said it was done.

## Why it matters

Nothing fails. The tool call is valid, the result is plausible, and the
agent's reply echoes the request, so the feature looks supported until
someone looks closely at the result. Every feature added to a product after
its agent was built stays invisible to the agent, and users ask for exactly
the new ones.

## How to apply

- Ship a feature to the agent in the same change that ships it to people:
  a schema field or enum value, a guide section with an example, and a line
  in what the agent knows about the product, so it can talk about it.
- Say when to use it unasked, not only when asked ("small details always in
  micro bricks"). Otherwise it is used only when a user names it.
- Test by asking for the feature by name, and check the artefact, not the
  reply.
- A model relaying requests to another one carries a qualifier over into
  later, unrelated requests: after one micro-brick build, the next ask came
  through as "a robot, made of micro bricks". Word the field so the
  qualifier goes in only when this request has it.
- Related: [[pass-the-users-words-down-the-pipeline]],
  [[llm-designs-block-builds-as-shapes]].
