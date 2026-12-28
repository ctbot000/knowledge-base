---
title: A local reasoning model may think at its highest level when a request names none, so name one
tags: [local-inference, reasoning, agent-design, llm]
added: 2026-12-29
sources:
  - https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
---

## Fact

What a model does without a `reasoning_effort` is up to its chat template, and the
default can be the top level. Muse Glimmer 1.5's is `xhigh`. One small coding task,
once at each level, in the same agent: 268 s at `xhigh`, 153 s at `high`, 66 s at
`low`. At `xhigh` one answer spent 94 s on reasoning, and then wrote a list of three
things to do. One try each says little about quality, but all three results worked.

## Why it matters

Nothing in the answer says which level was used. The model just seems slow, and is
compared at its most expensive setting with others at their middle one.

## How to apply

- Send a level with every request, also when it is the default, and record it with
  the results.
- Look the default up: `default(` next to `reasoning_effort` in the chat template,
  or the model card. Ask the server which levels exist, since an unknown one can be
  an error instead of being ignored.
- Start one step below the top for agent work, and go up only where a comparison on
  your own tasks shows a gain.
- Then keep that level for the whole conversation, or the prompt cache may go.
