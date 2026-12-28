---
title: Vite's import.meta.glob leaves out the file it is written in
tags: [vite, esm, bundler]
added: 2026-12-28
sources:
  - https://github.com/vitejs/vite/blob/main/packages/vite/src/node/plugins/importMetaGlob.ts
---

## Fact

A module that calls `import.meta.glob('./**/*.ts')` is not in the result, even
where the pattern matches it, and with `query: '?raw'` too. The plugin drops
the importing file from the matches (`.filter((file) => file !== id)`), in dev
and in the build. The documentation's page on glob imports does not say so.
Seen with Vite 8.4.1.

## Why it matters

A glob used as a list of files, such as "every source file, as text", is short
by exactly one, the file that makes the list. Nothing warns: a lookup of that
one path returns `undefined`.

## How to apply

Put the glob in a small module of its own that nobody needs to look up, and
export the result. Or import the one missing file by name.
