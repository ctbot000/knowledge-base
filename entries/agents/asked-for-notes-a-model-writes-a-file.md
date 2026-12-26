---
title: Asked to "write notes", a small coding model writes a NOTES.md into the project; ask it to "first say" what it learned
tags: [agent-design, llm, context, local-inference]
added: 2026-12-27
---

## Fact

Before a loop removes old tool results, it can ask the model to put into words
what it needs of them. The word "notes" decides where that goes: a coding model
thinks of a file, or of a tool. Asked at the first trim of two turns to "write
notes for yourself", a 9B model wrote a `NOTES.md` into the project or to the
top of the disk, or called `TodoWrite`, or a `NoteWrite` that does not exist, in
16 tries of 16, and said nothing in its answer. Asked to "first say, before any
tool call and in at most 200 words: what you learned", it said it in the answer
in 32 tries of 32. Later in a turn "notes" went into a file in only 3 of 24, so
a test at that one moment would have passed.

## Why it matters

The file ends up in the user's change. The loop takes it for progress, so a
count of requests without an edit starts anew. The model takes it for the first
step of the task, and goes back to reading. In none of the 16 tries did it begin
the work; with the other words it did in 15 of 32.

## How to apply

- Ask for words, and say when: "first say, before any tool call". Telling it
  where notes go ("right here") did not keep them out of a file.
- Ask for the next step in the same answer, before the results go: "Then, in
  the same answer, take the first of these steps: call Write or Edit to begin
  the change itself". Handed the same notes after the trim, or only told to
  start, however firmly, the model never began.
- Turn thinking off for that request when a model's thinking is not sent back
  to it. What it only thinks is lost with the results.
- Do not remove the results until some text came. Ask once more, then go on.
