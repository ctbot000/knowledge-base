---
title: llama.cpp's server, and so Ollama, keeps earlier prompts in RAM, up to 8 GiB; going back to one is cheap, and the memory counts
tags: [ollama, llama-cpp, local-inference, kv-cache, memory]
added: 2026-12-27
sources:
  - https://github.com/ggml-org/llama.cpp/blob/b13085/tools/server/README.md
  - https://github.com/ggml-org/llama.cpp/blob/b13368/tools/server/README.md
  - https://github.com/ggml-org/llama.cpp/pull/16391
---

## Fact

When a prompt comes in that shares too little with the one in the slot,
llama-server saves the slot's state in host memory before it reads the new
one, and restores a saved state when a prompt with the same start comes back.
The limit is `--cache-ram`, 8,192 MiB by default. Ollama 0.40.25 starts its
`llama-server` without that flag, so the default holds there as well.

Measured with a 9B model and a 64K window on a 16 GB Mac: a prompt of 52,000
tokens, left for another one, was back in 4.2 s, where reading it took two to
three and a half minutes. Five saved prompts held 5.4 GB. With a 28B model on
another machine, one of 113,000 tokens had taken 17.5 minutes to read. After two
other conversations it was back in about 5 s.

## Why it matters

The usual advice, that every change of prompt costs a full read, is out of
date for clients that go back and forth. Two agents that take turns on one
slot, or one agent and a side request, each find their prompt again. And a
machine that is short of memory may be so because of prompts nobody will send
again: `ollama ps` does not list them.

## How to apply

- See what it holds in the server's log: `cache state: 5 prompts, 5437.619 MiB
  (limits: 8192.000 MiB, …)`, and `prompt cache restore took …` for a hit.
- Expect a miss for the first prompt after a model is loaded again (another
  `num_ctx`, or `keep_alive` run out): the saved states go with the process.
- In a comparison of prompts, send the ones with the same start one after the
  other all the same. A restore is cheap, not free, and old states are dropped
  when the limit is reached.
- When you run `llama-server` yourself on a small machine, lower `--cache-ram`
  (0 turns it off).
