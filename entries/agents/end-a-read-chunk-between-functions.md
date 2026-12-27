---
title: A file read that stops inside a function makes a small model invent the other half
tags: [agent-design, tools, context, llm, local-inference]
added: 2026-12-27
updated: 2026-12-27
---

## Fact

A read tool that returns as many lines as fit will, sooner or later, stop in
the middle of a function. A small model that writes new code after that file
copies the lines it was shown almost word for word, and makes up the ones it
was not. It does not say that something was missing.

## Why it matters

A 9B model wrote a new game after three others of the same project. The reads
of all three had ended inside the same function, and the new game broke there.
Asked again 16 times to write just that function: with the pattern in pieces,
12 to 25 of its 38 to 57 lines were its own, and all eight went wrong, each in
another way. With the pattern whole, 2 to 9 lines were, and two of its three
cases worked all eight times.

Trimming old results makes it more likely, since the part that would close the
gap is gone. Notes the model wrote before the trim do not help: they keep facts
(names, steps, what is done), not code.

## How to apply

- End a chunk early, before the least indented line among the last fifth of the
  lines that fit, after a blank line where several are indented as little. Skip
  lines that only close something (`}`, `)`, `</div>`). That needs no parser,
  and the next offset then begins with a whole function.
- Measured on 1,704 files of JavaScript, TypeScript and Python, with reads of
  some 18,000 characters: 60 reads in 100 ended inside a function that would
  have fit whole; with this rule 7 do, for 2% more reads. Looking back over a
  tenth only leaves 16, and going by blank lines alone 30, since people leave
  them inside functions too.
- Return exactly the lines a call asks for with its own limit.
- Before a model writes after a pattern, have the pattern in the prompt, whole.
- Do not expect a whole pattern to fit by itself. In the third case all eight
  failed the same way, where the copy called a helper that the model itself had
  written with another signature, and that was in the prompt too. Only running
  the result shows this.
