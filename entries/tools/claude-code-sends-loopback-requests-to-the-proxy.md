---
title: Claude Code sends requests for 127.0.0.1 to HTTP_PROXY too, unless NO_PROXY names that address
tags: [claude-code, agent-sdk, proxy, local-inference]
added: 2026-12-30
sources:
  - https://code.claude.com/docs/en/network-config
---

## Fact

With `HTTP_PROXY` in its environment, Claude Code makes no exception for the
computer it runs on: a request to `ANTHROPIC_BASE_URL=http://127.0.0.1:…` goes
to the proxy as well. Tested with 2.1.358 and a proxy that does not exist: the
turn failed, and went through with `NO_PROXY=127.0.0.1`.

## Why it matters

A local model server, gateway or relay then works on every machine but the ones
behind a company proxy. To a proxy that address means itself, so the request
fails there although the server is up, and nothing points at the proxy.

## How to apply

- A program that starts Claude Code against a loopback address should add that
  address to `NO_PROXY` and `no_proxy`, after what the user has there.
- Do not drop `HTTP_PROXY` instead: the commands that the session runs need it.
