---
title: An edit tool that demands a read first should accept an old text that is in the file word for word
tags: [agent-design, tools, llm]
added: 2026-12-29
---

## Fact

"Read a file before you edit it" keeps a model from changing text it has only
imagined. For an edit by exact replacement, the old text is the proof: if it is in
the file word for word, the model has seen it, if only in the output of a search. A
model that had found its lines with a search, and copied them without a mistake, was
refused for not having used the read tool. It was the last step it had.

## Why it matters

The refusal costs a step and the tokens of a whole file, which a small window may
not have. Models work this way on purpose: search, then change the line found.

## How to apply

- Exact replacement: let it through when the old text is there, read or not. When
  it is not there and the file was never read, say "read it first" instead of
  showing the closest text.
- Replacing a whole file: still demand a read. Nothing in such a call shows that
  the model knows what it overwrites, and an edit does not count as a read either.
- Keep the other half of the rule in both: refuse when the file has changed on disk
  since the model read it.
