---
title: A link to a file that does not exist yet gets past a "stay inside this folder" check, and writing to it makes the file outside
tags: [security, paths, symlinks, node]
added: 2026-12-28
sources:
  - https://man7.org/linux/man-pages/man2/open.2.html
---

## Fact

`realpath` fails for a path that does not exist. So a check that has to allow
new files resolves the nearest parent that does, and adds the rest of the path.
A dangling symlink fails in the same way: the check sees a new file in a good
folder, while `writeFile` follows the link and makes the file where it points.

## Why it matters

The check passes its tests, since those have a link to an existing file and a
`../` path. A repository can carry a dangling link (git stores links as they
are), and whoever writes to that name writes outside the folder.

## How to apply

When `realpath` fails, look at the path itself before going up to its parent,
and refuse a link:

```js
catch {
  if (isLink(current)) throw new Error(`${path} is a link to a file that does not exist`)
  current = dirname(current)
}
```

`isLink` is `lstat(current).isSymbolicLink()`, false if `lstat` fails. Do this at
every step up: the dangling link can be a folder in the middle of the path. A
link whose target is missing is rarely one that somebody wants to write to, so
refusing costs less than working out where it leads.
