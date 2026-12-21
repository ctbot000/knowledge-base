---
title: Zod 4's `.default({})` returns `{}` unparsed, so nested defaults never apply; use `.prefault({})`
tags: [zod, typescript, validation, config]
added: 2026-12-21
sources:
  - https://zod.dev/v4/changelog
  - https://zod.dev/api#prefaults
---

## Fact

In Zod 4, `.default(value)` short-circuits: when the input is `undefined` it
returns `value` as-is without running the schema. So
`z.object({ a: z.number().default(1) }).default({})` parses `undefined` to `{}`,
not `{ a: 1 }`. Zod 3 parsed the default, so the same code gave `{ a: 1 }`.
`.prefault(value)` keeps the Zod 3 behavior: it feeds `value` through the schema.

## Why it matters

A settings schema built from nested objects with per-field defaults silently
loses every default below the first missing level after an upgrade to Zod 4.
Types still say the fields exist, so the gap shows up as `undefined` at run
time.

## How to apply

For an object whose fields carry their own defaults, write
`Inner.prefault({})`. Keep `.default(...)` for complete values (scalars,
arrays, a fully spelled-out object). A test that parses `{}` and checks a deep
default catches the mistake.
