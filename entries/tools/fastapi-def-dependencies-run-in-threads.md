---
title: A FastAPI dependency written with plain def runs in a worker thread even when the endpoint is async
tags: [python, fastapi, sqlite, threads]
added: 2026-12-29
---

## Fact

FastAPI chooses for each function on its own: `async def` runs on the event loop, `def` in a
thread pool. A one-line `def` dependency that only returns something from `request.app.state`
therefore runs in another thread, under an endpoint that is `async def`.

## Why it matters

Whatever belongs to one thread breaks there. A `sqlite3` connection used in it raises
`SQLite objects created in a thread can only be used in that same thread`, and with
`check_same_thread=False` two requests can interleave inside one transaction.

## How to apply

- With state that lives on the event loop, make every dependency `async def`, including those that
  await nothing, and leave a comment, since a linter or a reader may want to "simplify" them.
- Send slow work to `asyncio.to_thread` explicitly, and pass it plain data.
- Keep `check_same_thread` on: it is what reveals the mistake.
