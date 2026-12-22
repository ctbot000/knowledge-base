---
title: Estimate an agent's next prompt from the server's count of the last one, not from its characters alone
tags: [agent-design, context, llm, local-inference]
added: 2026-12-22
sources:
  - https://docs.ollama.com/api/usage
---

## Fact

Every answer reports the size of the prompt it answered, in the model's own
tokens. So the next prompt is that count plus an estimate of what changed
since, and only the change is guessed at. Against Ollama's counts in two
40-request agent runs with a 9B model, the average error was:

| Estimated from | Run 1 | Run 2 |
|---|---|---|
| all text at 3.5 characters a token, thinking included | 14% | 49% |
| only what is sent, at 3.5 | 22%, always low | 24%, always low |
| the last count, plus the change at 2.8 | 1.6% | 2.0% |

## Why it matters

Trimming, compaction and overflow checks all act on the estimate. The first
row had two errors that hid each other: it counted thinking that is never
sent back (too high), and took too many characters for a token (too low).
Fixing only the one that was noticed would have let prompts run into the
window. The right ratio is not a constant either: numbered code and command
output came to 2.8 characters a token with that model and 3.5 with GLM-5.4,
and dense text such as Korean to about 2.

## How to apply

- Keep the characters and the tokens of the last counted prompt. Estimate
  `tokens + (chars_now - chars_then) / ratio`, where the ratio is the lower
  of 2.8 and that prompt's own characters per token.
- Count what the request holds, provider by provider: some send reasoning
  back, some never do.
- Take the whole prompt: Anthropic's `input_tokens` leaves out cache reads
  and writes. Ignore a count that cannot be whole (over 8 characters a
  token).
- A "prompt too long" error that gives a size is a count as well.
- After compaction, start over: the last count is of another conversation.
