---
title: Changing the reasoning effort in mid-conversation can cost a local model its whole prompt cache
tags: [local-inference, prompt-cache, reasoning, agent-design]
added: 2026-12-27
updated: 2026-12-29
sources:
  - https://huggingface.co/Qwen/Qwen4-35B-A3B
---

## Fact

A chat template may write the reasoning level at the very start of the prompt,
before the system message; Qwen4's does. Another level is then another first
line, and nothing after it can come from the prefix cache. Measured on
Qwen4-35B-A3B with a conversation of 15,500 tokens: 2.7 s for one more message
at the same level, 51.7 s at another one, as long as reading it afresh.

Other templates write it after the instructions and the tools (Muse Glimmer 1.5's
does). Those stay cached at another level, but the conversation behind them does
not, and in a long one that is nearly everything.

## Why it matters

Agent loops like to turn thinking down for a summary, a title or a retry. On a
local model each such request can cost a minute. It looks like a slow server,
not like a setting.

## How to apply

- Keep one level from a conversation's first request to its last. To get a
  short answer, ask for one in the last message.
- Check the template: ask for the rendered prompt at two levels, and see where
  the two texts part. Behind the last message, a level is free to change.
- `usage.prompt_tokens_details.cached_tokens` shows it: 0 after a change.
