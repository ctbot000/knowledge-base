---
title: Ask git for a folder's path inside its repository instead of computing it from absolute paths
tags: [git, paths, macos, symlinks]
added: 2026-12-08
sources:
  - https://git-scm.com/docs/git-rev-parse#Documentation/git-rev-parse.txt---show-prefix
---

## Fact

`git rev-parse --show-prefix`, run in a folder, prints that folder's path
relative to the repository root (empty at the root, with a trailing slash
otherwise). Computing it as `relative(toplevel, folder)` breaks whenever the
two absolute paths reach the same place by different routes:
`--show-toplevel` returns the resolved path, while the folder may arrive
through a symlink, as macOS's `/var` → `/private/var` does for every temporary
directory.

## Why it matters

The computed path comes out as `../../../../var/folders/…/sub`, so whatever
is joined onto it (the same subfolder in a worktree or a clone) points
somewhere else entirely. Tests in a temporary directory on macOS hit it first;
real projects behind a symlinked home or workspace hit it too.

## How to apply

```sh
sub=$(git -C "$folder" rev-parse --show-prefix)   # "app/" or ""
sub=${sub%/}                                      # drop the trailing slash
```

Strip the slash before joining: `path.join` keeps it, and `"…/app/"` then fails
prefix checks such as `startsWith(root + '/')`.
