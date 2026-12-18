---
title: A plain Node script can import a bundler-style project's TypeScript module only if that module's imports are all type-only
tags: [node, typescript, esm, scripts]
added: 2026-12-18
sources:
  - https://nodejs.org/api/typescript.html
---

## Fact

Node (22.18 and later, 23.6 and later) runs `.ts` files by stripping their
types, so an `.mjs` script can `import` a project's TypeScript module
directly. Stripping erases `import type` lines whole, path aliases included,
but every value import is resolved as plain ESM: it needs the file extension
(`./b.ts`) and a real path. Bundler-style projects write `./b` and `@shared/x`,
so such an import fails with `ERR_MODULE_NOT_FOUND`. Enums, namespaces and
parameter properties fail with `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` (seen with
Node 26).

## Why it matters

A build or export script often needs one piece of the app's logic. Copying it
into the script lets the two drift; compiling the project for the script, or
adding a TypeScript runner, costs a dependency and a step.

## How to apply

- Put the shared logic in a module whose imports are all `import type`, and
  import it from the script with its `.ts` extension.
- Say so in the module's header, so nobody later adds a value import that
  works in the app's bundler and breaks only the script.
- Cover the script with a test that runs it under plain `node`, since the
  app's own tests go through the bundler and never notice.
