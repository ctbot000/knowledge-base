---
title: A script run as a Function body cannot declare one of the function's parameters again with let or const, unless the body is wrapped in a block
tags: [javascript, eval, scripting]
added: 2026-12-05
sources:
  - https://tc39.es/ecma262/#sec-function-definitions-static-semantics-early-errors
---

## Fact

`new Function('kw', src)` (or an `AsyncFunction`) fails to compile when `src`
declares `const kw` or `let kw` at its top level: a parameter name may not also
be a lexical declaration in the function's own body (`SyntaxError: Identifier
'kw' has already been declared`). Inside a nested block the same declaration is
an ordinary shadow, so wrapping the body as `{\n${src}\n}` lets it compile, and
a `return` inside the block still returns from the function.

## Why it matters

A tool that runs scripts with names passed in as parameters (`page`, `game`,
`log`) sees scripts fail when the writer, a person or a model, follows habit and
starts with `const game = window.game;`. The script never runs, and the writer
spends an attempt working out why.

## How to apply

- Build the function as `new AsyncFunction(...names, `{\n${src}\n}`)`. The
  newlines keep a trailing `//` comment in the script from swallowing the
  closing brace.
- Error line numbers move down one, for the line the brace adds.
