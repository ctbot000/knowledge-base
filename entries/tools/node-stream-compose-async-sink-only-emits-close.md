---
title: A Node stream.compose() ending in an async function is neither readable nor writable, and only its 'close' says it has finished
tags: [node, streams]
added: 2026-12-21
sources:
  - https://nodejs.org/api/stream.html#streamcomposestreams
  - https://github.com/nodejs/node/blob/main/lib/internal/streams/compose.js
---

## Fact

`compose(readable, async (source) => { … })` returns a Duplex whose
`readable` and `writable` are both `false`. Piping it ends the destination on
the next tick, so the destination's `finish` and `unpipe` fire right away, long
before the function returns. The composed stream emits no `end` or `finish`.
It is destroyed when the function's promise settles, so `close` is the only
sign that the sink is done (after `error`, if the promise rejected). Checked on
Node 26.11.

## Why it matters

Code that waits on the piped destination to know the sink is done goes ahead
too early. Waiting before a `process.exit()`, it exits before the sink's last
write. A listener attached after that first tick never fires at all.
`.pipe(new PassThrough())` on such a stream neither drains it nor tracks it.

## How to apply

- Keep the composed stream itself. Wait for its `close`, and check
  `stream.closed` first in case it already happened.
- With no `error` listener, a rejection is thrown as an uncaught exception,
  and the `close` that would follow is never emitted. `finished(stream)` adds
  such a listener, so the rejection becomes one you must report yourself.
