---
title: When an edit's old text is not in the file, show the agent the closest text there; "not found" alone sends it back to reading
tags: [agent-design, tools, llm, local-inference]
added: 2026-12-23
updated: 2026-12-23
sources:
  - https://github.com/robertknight/approx-string-match-js
  - https://github.com/openai/codex/blob/685270a56a/codex-rs/apply-patch/src/seek_sequence.rs
---

## Fact

A model writes the text an edit should replace from memory, and its misses
are near misses. All eight that a 9B model made on one task were close to
text in the file: four had two extra spaces in front (it took one long line
for a wrapped, indented list), two began with "..." for words left out, one
had other spaces inside, one was a line blended from two. An approximate
search that ignores whitespace finds the text meant: the right place for
95% of 4,400 snippets with words changed, dropped or made up, and something
"close" for only 2% of 5,000 snippets from other files.

## Why it matters

The model was put back at four of those misses, five times each. Told only
"not found, read the file again", its next request got the edit in 1 time
in 20, and the average miss took 67 seconds. Shown the closest text, 10 in
20, and 33 seconds. It does not fix carelessness: 36 of 42 failed retries
kept the very spaces the message said to leave out.

## How to apply

- Search with whitespace removed from both texts, then map back:
  `approx-string-match` (Myers' algorithm) takes about 5 ms a file. Allow
  40% of the characters to differ, 20% in very short texts, and drop an end
  that is mostly mismatch ("...", an invented comment).
- Say what is wrong and where the text is, then give the text to copy last.
- Do not apply the closest match: it may be the wrong place.
- Forgive one slip: wrong whitespace *around* the text. If the trimmed text
  is there exactly once, as whole words, and the new text has the same outer
  whitespace, leave what the file lacks out of both. Refuse if it indents
  the first of several new lines, or is a line break where the file's line
  goes on. That covers four of the eight misses and at least 30 of the 42
  failed retries. Codex's patch tool ignores the indentation of every line.
