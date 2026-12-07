---
title: An agent loop that stops on "no tool call" takes a model's announced next step for its final answer
tags: [agent-design, llm, tool-calling, local-inference]
added: 2026-12-08
---

## Fact

Small models often end a reply with what they are about to do, such as "I'll
fix the function now.", and make no tool call. A loop whose stop condition is
"the answer has no tool calls" ends the turn there. The user sees a promise
and an idle agent.

## Why it matters

It reads as the agent having finished or hung, and gets misdiagnosed as a
stuck loop or a missing capability. It is neither: the model planned the step
in words and the loop, correctly by its own rule, treated words as the end.
Seen with a 7B coding model right after it had read the file it meant to
change.

## How to apply

- When an answer has no tool call, check its last sentence or two for
  first-person intent ("I'll", "I will", "Let me", "I'm going to", "Next, I")
  that is not a question.
- Then either tell the user plainly that the model announced an action without
  taking it, or re-prompt once ("Go ahead: make the call.") and count such
  nudges so the loop cannot spin.
- Keep the stop condition itself: continuing whenever text sounds unfinished
  makes every chatty model loop.
