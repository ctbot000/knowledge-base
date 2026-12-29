---
title: Tools that import the typescript package break with TypeScript 7, whose main entry exports only its version
tags: [typescript, npm, codegen]
added: 2026-12-29
---

## Fact

`require('typescript')` in 7.x returns `version` and `versionMajorMinor`, and nothing else:
`ts.factory`, `ts.createProgram` and `ts.SyntaxKind` are gone. `tsc` works as before.

## Why it matters

Code generators and linters built on the old API die at start-up with something like `Cannot
read properties of undefined (reading 'createKeywordTypeNode')` (openapi-typescript 7.13.0 with
TypeScript 7.1.2). `npm install` gives a peer dependency conflict first, which
`--legacy-peer-deps` hides.

## How to apply

- Before moving a project to TypeScript 7, list what imports it: `npm ls typescript`.
- Until those tools support it, pin the project to 5.x or 6.x, whichever their peer range takes.
- To type-check with 7 all the same, install it under another name:
  `npm i -D typescript7@npm:typescript@7`, then `node node_modules/typescript7/bin/tsc`.
