---
title: Trimming old tool results in a small context window recurs every few requests, each time costing a local model its whole prompt
tags: [agent-design, context, local-inference, ollama, llm]
added: 2026-12-16
updated: 2026-12-22
sources:
  - https://docs.ollama.com/api/usage
---

## Fact

A loop that turns its oldest tool results into stubs near the end of the
window trims every few requests when the window is small and one result can
fill a large share of it: with a 32K window and results capped at 15% of it,
the prompt and three file reads cross a 70% trigger. Each trim rewrites the
early part of the conversation, so a local server (Ollama, llama.cpp) can no
longer reuse the prompt it has processed and evaluates all of it again
([on hybrid models, back to a saved snapshot](../tools/ollama-prompt-cache-resumes-at-snapshots.md)).

## Why it matters

Measured with a 9B model on a 16 GB Mac: the first token came about 50 s
after a request that followed a trim, about 11 s otherwise, and 10 trims in
40 requests stubbed 54 of 62 tool results. The stubs said to run the tool
again if needed, so the model re-read the same files (one of them 10 times)
and never reached an edit: the trimming cost the time and fed a loop that
cost the result. A hosted model with prompt caching pays for each trim the
same way, in cache misses.

## How to apply

- Size tool results to the window, not to a fixed line count: in a 32K
  window, a few hundred lines a read leaves room for several files.
- Trim well below the trigger in one go (to 30% rather than 50%), so trims,
  and full re-processing, come less often.
- Put in each stub what it replaced (the file and line range, the search),
  and notice a stubbed call run again, or many requests with no edit, and
  tell the model.
- [Estimate the prompt from the server's last count](estimate-prompts-from-the-last-count.md).
  A loop that counted thinking it never sent back was 21% over by its 40th
  request, and part of that no trim can remove, so trims kept coming.
- Let one answer's results share a fixed part of the window (half, say): a
  model may ask for eight files at once, and the trim spares the newest.
- Before blaming a local model for slowness, check how often its prompt
  prefix changed. Ollama's last chunk gives the whole prompt as
  `prompt_eval_count` and the reused part as `prompt_eval_cached_count`: a
  cached count that falls to about the system prompt's size marks a full
  re-read, and a client that reads only the first counts cache as new input.
