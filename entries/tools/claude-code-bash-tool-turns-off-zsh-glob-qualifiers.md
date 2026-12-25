---
title: Claude Code's Bash tool turns off zsh glob qualifiers, so *(.N) reports no matches found
tags: [claude-code, zsh, shell]
added: 2026-12-25
sources:
  - https://zsh.sourceforge.io/Doc/Release/Options.html#index-BAREGLOBQUAL
  - https://zsh.sourceforge.io/Doc/Release/Expansion.html#Glob-Qualifiers
---

## Fact

Where the user's shell is zsh, Claude Code starts every Bash tool command with
a `setopt` that switches off `EXTENDED_GLOB` and `BARE_GLOB_QUAL`, among others
(seen in 2.1.339, in the tool shell's own command line). A qualifier such as
`(.)`, `(N)` or `(om[1])` is then an ordinary group of characters to match, so
`src/*.js(.N)` fails with `no matches found` however many files are there.

## Why it matters

The message reads as "there are no such files", and the `N` that would have
silenced a true miss is itself switched off. The same line works when the user
pastes it into their own terminal, and inside a `#!/bin/zsh` script, so it looks
right on review.

## How to apply

- Use `find dir -type f -name '*.js'`, which works in every shell.
- For the qualifiers themselves, start the command with
  `setopt bare_glob_qual;`, or put them in a zsh script and run that.
- Before believing `no matches found` for a pattern with parentheses, `ls` the
  folder.
