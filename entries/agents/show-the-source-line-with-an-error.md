---
title: Put the source line, and what was null in it, under an error that a model is to repair; given only file and line number, it guesses and edits the wrong thing
tags: [agent-design, llm, tools, debugging, javascript]
added: 2026-12-28
---

## Fact

A tool that ran a web page told a 35B model: "Uncaught TypeError: Cannot read
properties of null (reading 'querySelector') (js/game.js:186 in startMode)". The
model had written that file itself a few steps before. The same moment, sampled
with more or less under the error:

| Under the error | Edited something that was not broken |
|---|---|
| nothing | 5 of 6 |
| `186: el.card.querySelector('form').hidden = false;` | 1 of 14 |
| the line, and "Here el.card is null." | 0 of 8 |

## Why it matters

The model believes that it remembers the file, so it does not read it again. And
it takes V8's message to say that `querySelector` returned null, while it was
`el.card` that was null. So it gave an id to a form that had one already. A wrong
repair costs a step, and close to a turn's limit that is the end.

## How to apply

- Print the line of the innermost frame that is in the project, cut around the
  column where it is long: a minified file is one line.
- Name what was null. It stands before the column: of the property for a read, of
  the `=` for an assignment (`Cannot set properties of null`). Firefox says it by
  itself ("el.card is null"), V8 does not.
- Read the line only from files that the program was given. A script can name
  itself with `//# sourceURL=../../secret.txt`, and the tool would print that.
- The same goes for compilers, linters and test runners whose output a model
  reads: prefer the format that quotes the code.
