---
title: OpenRouter streams a model's reasoning in pieces that often share one index, so join them by type, and stop at a signature
tags: [agent-design, llm, openrouter, streaming]
added: 2027-01-01
sources:
  - https://openrouter.ai/docs/guides/best-practices/reasoning-tokens
  - https://github.com/OpenRouterTeam/ai-sdk-provider/blob/main/src/chat/index.ts
---

## Fact

OpenRouter, and gateways that share its format such as Kilo, hand out what a
model thought as `reasoning_details`, a list of typed pieces:
`reasoning.text` (some with a `signature`), `reasoning.summary` and
`reasoning.encrypted`. In a tool loop the list must go back unmodified with
the assistant message.

In a stream each block arrives in many fragments, and their `index` does not
say which belong together: it is frequently 0 for all of them.

## Why it matters

Joined by `index`, separate blocks run into one, and a signature then stands
under a text that it does not sign. Not joined at all, the list has one entry
per fragment. Either way the next request carries something other than what
the model produced, and only some providers say so.

## How to apply

Do what OpenRouter's own client does, piece by piece, looking only at the
last entry so far:

- Same type, text or summary: append the text to it. Take over fields that it
  lacks, such as `signature` and `format`.
- The last text already has a signature: start a new entry.
- Encrypted: always a new entry, as it came.
- Leave out fields that are undefined.

Keep the list with the message when you save the conversation, and send it
only to the gateway that it came from.
