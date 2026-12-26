---
title: Claude Code's Read returns up to 25,000 tokens whatever the window, so on a small one a single file sets off compaction after compaction
tags: [claude-code, context, compaction, local-inference, ollama]
added: 2026-12-25
updated: 2026-12-27
sources:
  - https://code.claude.com/docs/en/env-vars
  - https://code.claude.com/docs/en/tools-reference
---

## Fact

The limit on one Read is at least 25,000 tokens by Claude Code's own
estimate, and does not shrink with the model's window. In a window of 65,536
with 16,384 kept for the answer, compaction starts at some 36,000. The
instructions take 10,000 of those, so one long file fills what is left. A
compaction keeps no file text, so the model reads the file again, and the
window is full again. After three rounds the turn ends with "Autocompact is
thrashing".

## Why it matters

It looks as if the window were too small for Claude Code, and it is only too
small for its reads. On a slow local model the three summaries are what
costs: 16 minutes of a 32-minute turn, for no edit. The estimate makes it
worse: code with Korean in it took a local model's tokenizer twice the tokens
that Claude Code counted, 30,797 against 15,487.

## How to apply

- For a model with a small window, set `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`
  to about a tenth of the window. Read then returns a first page, with a note
  of the lines it shows and the `offset` for the next (tested in 2.1.358).
  Go lower for text that the model's tokenizer splits finer: at 6,500, a page
  of code with Korean in it was 9,755 tokens by the model's own count.
- That note is a system message after the result. A chat template that skips
  later system messages, as ornith-1.5's does, leaves it out, and nothing says
  that the file goes on
  ([the same trap](claude-code-on-a-local-model-loses-the-task-silently.md)).
  In the Agent SDK, a `PostToolUse` hook on `Read` can write it into the
  result itself: return `updatedToolOutput` with a line at the end of
  `file.content` when `file.truncatedByTokenCap` is set.
- Name the limit in that line, not only the offset. A Read with just an
  offset asks for the rest of the file, and is an error when that is over the
  limit too.
- Judge the room by what is left between two compactions: the point where
  one starts, less the instructions and the summary.
- "Autocompact is thrashing" on a local model points at one large result, not
  at the model: look at the last Read before each compaction.
