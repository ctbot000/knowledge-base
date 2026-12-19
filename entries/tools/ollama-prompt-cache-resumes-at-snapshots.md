---
title: On models with linear-attention or sliding-window layers, Ollama resumes a cached prompt only at a saved snapshot, not at the first changed token
tags: [ollama, local-inference, context, kv-cache]
added: 2026-12-19
sources:
  - https://github.com/ollama/ollama/blob/v0.40.22/mlxrunner/prefix_cache.go
---

## Fact

A full-attention layer keeps a key and a value for every token, so a cache
can be cut back to any point. A linear-attention (recurrent) layer keeps
one running state, and a sliding-window layer drops what falls out of its
window; neither can be rewound. So when a prompt changes, Ollama resumes at
the deepest point where it saved the whole state, at or before the change
(`prefix_cache.go`), and it saves those only at some points, such as the
end of an earlier request.

## Why it matters

Measured with Ollama 0.40 on Apple silicon: changing one line of a raw
10,000-token prompt, early or late, left 0 tokens reused, both on a 9B
hybrid model (8 of 32 layers full attention) and on gemma3:4b (sliding
windows of 1,024 tokens). In a 40-request agent chat on the hybrid model,
every trim of old tool results fell back to the same 2,153 tokens, the
first request's prompt, however far in the trim began. Any edit to what was
already sent costs a re-read from far back.

## How to apply

- Keep what was sent unchanged and append to it; a stable prefix is the
  only one these models reuse.
- When something must change (trimming old results), change it rarely and
  in one go: where the change starts barely matters.
- Read `prompt_eval_cached_count` after a change: a count that equals an
  earlier request's prompt is a snapshot, not a broken cache.
- Check the model's layers before assuming prefix reuse (`ollama show -v`
  lists the full-attention interval or sliding window).
