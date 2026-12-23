---
title: Node's fetch drops a response after five minutes without a byte, which a slow model writing one tool call reaches
tags: [node, undici, fetch, streaming, ollama, local-inference]
added: 2026-12-24
sources:
  - https://github.com/nodejs/undici/blob/main/docs/docs/api/Client.md
---

## Fact

Node's built-in `fetch` is undici, whose `bodyTimeout` is 300 seconds between
two pieces of a body, and `headersTimeout` the same until the headers. A
stream that goes quiet for longer fails with `TypeError: terminated`, and only
its `cause` says why (`UND_ERR_BODY_TIMEOUT`). Electron's main process does the
same (measured: 301 s in Node 26 and in Electron 45).

Ollama sends a tool call only once it is whole. A local model that writes a
long file in one call, at 10 to 20 tokens a second, is silent for all of it.

## Why it matters

The turn ends after five minutes of good work with a one-word error that reads
like a crash of the server. Short tests never show it, and neither does a
model that thinks first, since its thinking keeps the stream alive.

## How to apply

- Give such requests a dispatcher without the limits, taking both parts from
  the `undici` package, since the built-in `fetch` may be of another version:
  `fetch(url, { dispatcher: new Agent({ bodyTimeout: 0, headersTimeout: 0 }) })`.
  Or use `node:http`, which has no such timeout.
- Keep a way to stop by hand (an `AbortSignal`), since nothing else will end a
  request that hangs.
- When you see `terminated`, log `error.cause` before looking at the server.
