---
title: An ES module run as the entry deadlocks if it awaits, at top level, an import of a graph that imports it back
tags: [node, esm, modules, debugging]
added: 2026-12-05
---

## Fact

When the entry module (`node a.mjs`) awaits at top level, and what it awaits
imports a module graph that statically imports `a.mjs` itself, the cycle
never settles: the inner import waits for `a.mjs` to finish evaluating, and
`a.mjs` waits on that import. With nothing else alive, Node exits with code 13
and `Warning: Detected unsettled top-level await`. With anything keeping the
event loop alive (a timer, a listening server, a launched browser), it hangs
silently forever, with no warning and no error.

## Why it matters

The pattern is common in a file that is both a library and a runnable script
(`if (process.argv[1] === fileURLToPath(import.meta.url)) await main()`): it
works until some module the script loads starts importing the library half of
the same file, perhaps through several hops. The same script then hangs, but
only when it is run with this checkout's code; a copy of the file elsewhere
(another path, so another module) works, which hides the cause.

## How to apply

- In a dual-use file, start `main()` without a top-level `await`:
  `if (isMain) main().catch(...)` (and read inputs with `.then`, not `await`).
  The module finishes evaluating, so imports of it resolve.
- Or split the runnable part into its own file that nothing imports.
- A process that hangs right after a dynamic `import()`: suspect a cycle
  back to the entry; running the same code with nothing else alive shows the
  `unsettled top-level await` warning and the line.
