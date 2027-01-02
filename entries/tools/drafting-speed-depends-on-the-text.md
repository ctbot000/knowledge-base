---
title: With speculative decoding a model writes code much faster than reasoning, so one tokens-per-second figure does not describe it
tags: [local-inference, llama-cpp, performance, benchmarking, reasoning]
added: 2026-12-29
updated: 2027-01-02
sources:
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/README.md
---

## Fact

With a drafter, each pass of the large model yields one token plus the guesses that
were right. At one prompt length the passes come at a steady rate, and the text
decides how many tokens each brings. Measured on a dense 28B model in llama.cpp, with
six guesses a pass, over 32 answers of an agent: 7.6 to 8.4 passes a second, but 24 to
53 tokens a second. A JavaScript file came at 5.4 tokens a pass (42 a second), and a
long stretch of reasoning at 3.5 (27 a second).

The rate falls as the prompt grows, and so does the speed of reading. The same in two
runs 20 hours apart: 9.0 passes a second at 3,000 tokens, 7.4 at 35,000 and 5.6 from
73,000 on, with 154, 142 and about 100 tokens read a second.

## Why it matters

A benchmark on code overstates the speed of a model that thinks for long, and one
on prose understates a model that mostly writes files. A server that seems to slow
down in the middle of a turn may only have got to a part that is hard to guess.

## How to apply

- Measure with the kind of text the model will write, thinking included, and with a
  prompt as long as it will have.
- llama.cpp's `timings` (in the last chunk) has `predicted_n`, `draft_n` and
  `draft_n_accepted`. Passes are about `predicted_n - draft_n_accepted`; compare
  passes a second, at about the same prompt length, to see whether the machine got
  slower, and tokens a pass to see whether the text got harder.
- Without those counts, look at the speed of reading the prompt, which depends on its
  length but not on the text. When reading and writing both fell to a quarter, it was
  the computer.
- To warn of a slow machine, compare an answer with all tokens of the last eight over
  all of their time. Under two fifths of that, twice in a row, gave no false alarm in
  209 answers, and found the machine that was slow. The median of the eight speeds did
  not do: after three short answers, mostly tool calls, two long thoughts looked slow.
- Less reasoning saves time twice: fewer tokens, and the slow ones go first.
