---
title: Starlette's and FastAPI's TestClient want httpx2, and warn when only httpx is installed
tags: [python, fastapi, starlette, httpx]
added: 2026-12-29
sources:
  - https://github.com/pydantic/httpx2
---

## Fact

`httpx2` is a continuation of httpx by Pydantic with the same API under a new import name.
Starlette 1.x imports it first and calls `httpx` with its test client deprecated. httpx itself
still has releases, so both exist side by side.

## Why it matters

A test suite that turns warnings into errors fails on an upgrade of Starlette alone, and
installing the newest httpx does not help. The exceptions of the two packages are different
classes, so `except httpx.HTTPError` does not catch what an `httpx2` client raises.

## How to apply

- Use one of them in a project, for its own requests and for the tests: `import httpx2`.
- When switching, rename the imports, the `except` clauses and the logger (`"httpx2"`).
