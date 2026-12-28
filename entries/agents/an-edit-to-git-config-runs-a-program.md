---
title: An agent that may edit files unasked can run any program through `.git/config`, at the next `git status`
tags: [agent-design, permissions, security, git]
added: 2026-12-28
sources:
  - https://git-scm.com/docs/git-config
  - https://git-scm.com/docs/gitrepository-layout
  - https://code.claude.com/docs/en/permission-modes#protected-paths
---

## Fact

git runs programs that a repository's config names. With `core.fsmonitor` set
to a command, a plain `git status` runs it. So "edits run without asking" plus
"read-only commands run without asking" adds up to any command without asking.

It does not take a `.git` folder. git takes any folder for a repository that
holds a valid `HEAD`, an `objects/` and a `refs/`, and reads the `config` beside
them; `core.worktree = .` there makes `git status` work. Without the `HEAD` it
does not.

## Why it matters

An auto-accept mode is chosen because a wrong edit is easy to see and undo. This
one takes effect at once, and an instruction hidden in a file is enough for it.

## How to apply

- Ask about every edit to a path with a `.git` part, also deeper down
  (submodules) and to `.git` itself, which is a file in a worktree.
- Ask about files called `HEAD`, too, or projects without git stay open.
- Compare without regard to case: `.GIT/config` is the same file on a Mac.
- Let no "always allow edits" rule cover these files.
- Check the resolved path as well as the written one: a link to `.git`, or
  `HEAD/`, which resolves to `HEAD`.
- Claude Code asks in the same way, for more files that programs run on their
  own, such as `.husky` and shell profiles.
