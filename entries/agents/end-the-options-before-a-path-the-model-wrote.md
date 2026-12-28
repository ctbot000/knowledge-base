---
title: A path that a model wrote can be an option to the program behind a tool; ripgrep given `--pre=sh` runs each file as a script
tags: [agent-design, tools, security, ripgrep]
added: 2026-12-28
sources:
  - https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#preprocessor
  - https://cwe.mitre.org/data/definitions/88.html
---

## Fact

A search tool that starts ripgrep with an array of arguments, and no shell, is
still open to argument injection. Asked to search the path `--pre=sh`, ripgrep
takes that for its preprocessor option and runs `sh FILE` for every file that it
searches. Resolving the path first does not help: made relative to the working
directory again, it is `--pre=sh`.

## Why it matters

Tools that only read usually run without a question, in a planning mode too. This
turns one of them into a way to run any script in the folder.

## How to apply

- Put `--` before every value that the model wrote and that stands by itself:
  `rg --regexp PATTERN -- PATH`. A value after its own option (`--regexp`,
  `--glob`) is safe in ripgrep, even if it starts with a dash.
- Or pass paths that are absolute or start with `./`.
- Test each tool with a path that starts with a dash, and look for the effect,
  not only for an error.
