---
title: A shell command is not read-only by its name; an option can make it delete, write or run something
tags: [agent-design, permissions, security, shell]
added: 2026-12-28
sources:
  - https://git-scm.com/docs/git-diff
  - https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#preprocessor
---

## Fact

A gate that lets a list of "read-only" commands run unasked also lets these run,
if it goes by the name:

- `git branch -D main`, and `git branch new`, which makes one
- `git diff`, `log`, `show` or `blame` with `--output=FILE`. `git blame
  --output=FILE` empties the file even when it then fails on its usage
- `find` with `-delete`, `-exec`, `-ok`; GNU find also with `-fls`, `-fprint`
- `rg --pre=CMD` and `rg --hostname-bin=CMD`, which run a program
- `file -C`, `tree -o FILE`, and `date` with a time, for root

Looking for such options in the text is not enough. bash makes `-delete` of
`"-delete"`, `-d\elete`, `${x:--delete}`, `{-delete,-print}` and `a$IFS-delete`.

## Why it matters

This is the one path on which nobody is asked. A model that means well can write
`git branch -D`, and an instruction injected into a file needs only one of these.

## How to apply

- Split the command into words as the shell does, but only where that is
  certain: plain characters, quotes, backslashes. Ask about everything else: a
  `$`, a `#`, a wildcard or a brace that begins a word, control characters.
- Where most options change something, as with `git branch`, list the ones that
  are allowed, not the ones that are not.
- Refuse line breaks along with `;`, `|` and `&`.
- Test it against the real thing: random texts through
  `bash -c "printf '%s\0' …"` must give the same words, and random commands that
  the gate allows, run in a throwaway repository, must leave it unchanged.
