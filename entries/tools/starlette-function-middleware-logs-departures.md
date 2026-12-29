---
title: Function middleware in Starlette and FastAPI can log a server error when a client leaves early
tags: [python, fastapi, starlette, middleware]
added: 2026-12-29
---

## Fact

`@app.middleware("http")` and `BaseHTTPMiddleware` raise `RuntimeError: No response returned.` when
the application inside ends without having sent anything. That happens when a client leaves
while a file is about to be sent through `GZipMiddleware`: the file response notices and stops,
and gzip was still holding back the start of the response (Starlette 1.8.0 to 1.11.2, under uvicorn).

## Why it matters

Every closed tab can add a traceback to the log that points at no code of the project. Real
errors drown in it, and alerts on server errors go off.

## How to apply

Write middleware that only looks at the request or adds headers as a plain ASGI class. It has
nothing to wait for, so there is nothing to fail:

```python
class Headers:
    def __init__(self, app): self.app = app
    async def __call__(self, scope, receive, send):
        async def send_with_headers(message):
            if message["type"] == "http.response.start":
                MutableHeaders(scope=message)["X-Content-Type-Options"] = "nosniff"
            await send(message)
        await self.app(scope, receive, send_with_headers)
```

A test client never leaves early. To see this, close a real connection before the answer.
