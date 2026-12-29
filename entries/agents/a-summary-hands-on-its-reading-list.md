---
title: A summary that replaces the conversation hands its reading list on, so a small model can read for hours and never write
tags: [agent-design, context, compaction, local-inference, claude-code]
added: 2026-12-28
updated: 2026-12-29
---

## Fact

When a full window is replaced by a summary, the names of the files stay and
their text goes. A 9B model in Claude Code, in a window of 65,536 tokens, made
60 requests in 142 minutes and wrote nothing. 104 of the minutes went on 13
summaries. Eleven of the first twelve named something to read before the
writing could begin. Five in a row had the same sentence, word for word, and
none of the four files it named was opened: 27 of the last 29 reads went to
two files that had been read before.

A 30B model fared little better: its first file came after five summaries and 147
minutes, where another loop had it done in 29. Each summary took the last one along,
and they grew from 15,500 to 71,900 characters, until a single request filled the
window. One stated a guess as a fact ("all ids match the planned page"), and the page
written after it did not work.

## Why it matters

It looks like slow progress. Each step makes sense, and each summary says that
the writing is about to start, so neither the model nor the harness sees the
circle.

## How to apply

- To notice it, compare what two summaries in a row say to do next, and count
  the requests since the last change to a file.
- Stop, or ask the user, when the window has been full three times in a row with no
  file changed in between. No error will ever say so.
- In a loop of your own, ask for the next step while the files are still in
  the prompt: "say what you have learned, and take the first step", in one
  answer, and drop the old results after it. The same model, on the same task
  and in the same window, wrote at its fifth request that way. That is one
  run of each, so take it as a hint.
- Work out the room between two summaries: the point where one starts, less
  the prompt right after it. Here it was 36,000 less 20,000, or four requests.
  If the files that a task must copy from do not fit into that, take a larger
  window or another model.
- [Capping what one read returns](../tools/claude-code-reads-ignore-a-small-window.md)
  makes the summaries less frequent. It does not break the circle.
