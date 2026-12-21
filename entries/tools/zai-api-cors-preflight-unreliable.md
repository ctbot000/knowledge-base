---
title: Z.ai's GLM API fails most CORS preflights, so a browser cannot call it directly
tags: [z-ai, glm, cors, browser, api]
added: 2026-12-21
sources:
  - https://docs.z.ai/api-reference/introduction
---

## Fact

A browser `fetch` to Z.ai's OpenAI-compatible API (`api.z.ai/api/paas/v4`, the
coding endpoint too) needs a CORS preflight, and most `OPTIONS` responses come
back without `Access-Control-Allow-Origin`: about one in four succeeded on new
connections, and on a reused HTTP/2 connection every preflight after the first
failed. The `POST` responses themselves always carried the header. BigModel
(`open.bigmodel.cn`) preflights had no CORS headers at all.

## Why it matters

A browser-only GLM client works on the first try in testing, then fails most
requests with a bare "TypeError: Failed to fetch" and no status code. It looks
like a network fault or a bad key, and retrying only sometimes helps.

## How to apply

- Call GLM from a server or local proxy, not from page JavaScript. That also
  keeps the API key out of the browser.
- To check a provider before building a browser-direct client, send a dozen
  preflights (`curl -X OPTIONS -H 'Origin: https://example.com'
  -H 'Access-Control-Request-Method: POST'
  -H 'Access-Control-Request-Headers: authorization,content-type'`) and count
  how many return `access-control-allow-origin`, not just the first one.
