---
title: With speculative decoding a model writes code much faster than reasoning, so one tokens-per-second figure does not describe it
tags: [local-inference, llama-cpp, performance, benchmarking, reasoning]
added: 2026-12-29
updated: 2026-12-29
sources:
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/README.md
---

## Fact

With a drafter, each pass of the large model yields one token plus the guesses that
were right. The passes come at a steady rate, and the text decides how many tokens
each brings. Measured on a dense 28B model in llama.cpp, with six guesses a pass,
over 32 answers of an agent: always 7.6 to 8.4 passes a second, but 24 to 53 tokens
a second. A JavaScript file came at 5.4 tokens a pass (42 a second), and a long
stretch of reasoning at 3.5 (27 a second).

## Why it matters

A benchmark on code overstates the speed of a model that thinks for long, and one
on prose understates a model that mostly writes files. A server that seems to slow
down in the middle of a turn may only have got to a part that is hard to guess.

## How to apply

- Measure with the kind of text the model will write, thinking included.
- llama.cpp's `timings` (in the last chunk) has `predicted_n`, `draft_n` and
  `draft_n_accepted`. Passes are about `predicted_n - draft_n_accepted`; compare
  passes a second to see whether the machine got slower, and tokens a pass to see
  whether the text got harder.
- Without those counts, look at the speed of reading the prompt, which does not depend
  on the text. When reading and writing both fell to a quarter, it was the computer.
- To warn of a slow machine, compare an answer with the median of the last eight. Under
  two fifths of it, twice in a row, gave no false alarm in 59 answers; under half,
  once, gave one.
- Less reasoning saves time twice: fewer tokens, and the slow ones go first.
