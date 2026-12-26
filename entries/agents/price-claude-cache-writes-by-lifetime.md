---
title: Price Claude's cache writes by their lifetime, since an hour costs twice the input price and five minutes 1.25 times
tags: [claude, prompt-caching, cost, claude-code, agent-design]
added: 2026-12-24
updated: 2026-12-27
sources:
  - https://platform.claude.com/docs/en/build-with-claude/prompt-caching
---

## Fact

`usage.cache_creation_input_tokens` is a sum. What it cost depends on
`usage.cache_creation`, which splits it into `ephemeral_5m_input_tokens`
(1.25 times the input price) and `ephemeral_1h_input_tokens` (2 times).
Claude Code writes its prompts for an hour (seen in 2.1.337 on a claude.ai
login), so a meter that knows only the five-minute price is wrong for every
request it makes.

## Why it matters

In a short session, writing the cache is most of the bill: a turn of four
requests came to $0.24, $0.15 of it cache writes, and a meter with the
five-minute price said $0.19. The longer the session, the smaller the error,
so a test on a long one does not show it.

## How to apply

- Price the two counts apart, and fall back to the sum at 1.25 times only when
  the split is missing.
- Price each request on its own, never a turn's sum. Some models cost more for
  a long prompt (Haiku 5.5: five times as much for a request over 100,000
  tokens), and four requests of 40,000 are not one of 160,000: in one lane
  that was $0.144 for a bill of $0.029.
- Check a meter against `total_cost_usd` in the Agent SDK's `result` message.
