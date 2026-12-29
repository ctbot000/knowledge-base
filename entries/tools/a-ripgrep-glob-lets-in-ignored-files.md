---
title: A ripgrep glob lets in the hidden and ignored files it matches, so `--glob '**/*'` searches .git and node_modules
tags: [ripgrep, shell, agent-design]
added: 2026-12-29
sources:
  - https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#manual-filtering-globs
---

## Fact

A `--glob` that names what to search overrides every other filter for what it
matches. `*.js` brings in `.hidden.js` and an ignored `skipped.js`. `*`, `**`
and `**/*` match folders as well, so they bring in `.git`, `node_modules` and
all that `.gitignore` leaves out (seen with 15.2.0; `rg --help` says that a glob
"always overrides any other ignore logic"). Globs that start with `!` only
leave out.

## Why it matters

A glob that looks as if it changed nothing turns the ignore rules off. A search
tool for agents that hands the model's glob to ripgrep then reads dependencies,
build output and copies of the project in hidden folders, though its
description says that it respects `.gitignore`.

## How to apply

- To search a folder, give it as a path: `rg x src`, not `--glob 'src/**'`.
- To list files by name, filter the plain list: `rg --files | grep '\.js$'`.
  It takes no longer, since ripgrep walks the same folders either way.
- `--type js` keeps to `.gitignore`, but it lets in hidden files, too.
- In a tool that takes a glob from its caller, list the files twice, with the
  glob and without. Leave out what only the first list has, as `!/path` globs
  after the caller's (the later one wins), whole folders at once where the
  second list has nothing in them. Over 117 repositories that was right in all
  of 2,106 searches; handing the glob on was wrong in 469. Both lists take
  about 11 ms.
- Strip a leading `./` from a glob: with it, ripgrep matches nothing.
