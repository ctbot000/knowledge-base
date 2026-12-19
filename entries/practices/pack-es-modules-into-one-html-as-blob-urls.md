---
title: An ES module graph packs into one HTML file without a bundler, as blob URLs created leaves first
tags: [javascript, browser, modules, debugging, testing]
added: 2026-12-20
sources:
  - https://developer.mozilla.org/en-US/docs/Web/API/URL/createObjectURL_static
  - https://html.spec.whatwg.org/multipage/webappapis.html#fetch-a-single-module-script
---

## Fact

Each module of a graph can become a `blob:` URL whose import specifiers are
rewritten to its dependencies' blob URLs. Created in dependency order (leaves
first), the whole graph loads from one inline `<script type="module">` with
`await import(entryUrl)`. Every file stays a real module, with its own scope,
strict mode and live bindings, and the page opens from `file://` with no
server, where separate module files would be blocked.

## Why it matters

A repro that needs a checkout and a static server gets tried less often. A
bundler changes the code it packs: it merges modules into one scope, renames
bindings, and can turn module scope into function scope. Those are just the
changes that make an engine bug, a JIT one say, stop reproducing.

## How to apply

- Walk the static imports from the entry, resolve each relative specifier,
  and replace it with a placeholder for that dependency's index. Emit the
  sources as JSON. At run time, for each module in order, swap placeholders
  for `JSON.stringify(urls[i])`, then push
  `URL.createObjectURL(new Blob([text], { type: 'text/javascript' }))`.
- Import cycles cannot work: a module's text needs its dependencies' URLs
  first. Detect cycles while walking and fall back to a server for those.
- Escape `</script` inside the JSON. Computed `import()` specifiers and
  `import.meta.url`-relative fetches need handling of their own.
- Check that the packed file still reproduces the bug before sending it.
