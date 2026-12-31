---
title: An error that arrives inside a stream has no HTTP status, so a retry rule that reads the status gives up on a rate limit
tags: [agent-design, errors, retries, streaming, openai-api]
added: 2026-12-31
sources:
  - https://openrouter.ai/docs/api_reference/errors-and-debugging
---

## Fact

A gateway such as OpenRouter answers `200 OK` as soon as a server behind it
takes the request. What fails after that comes as an event in the stream,
with the status it would have had as `error.code`. The OpenAI SDK for Node
(7.71) throws it as a plain `APIError`: `status` is undefined, `code` is 429.
It is no `RateLimitError`, and the SDK does not send the request again.

## Why it matters

A loop that retries on `status === 429 || status >= 500` takes a passing
overload for a fatal error and ends the task. Tests with a fake server that
answers 429 never show it, because there the status is set.

## How to apply

- Take the status from `error.status`, or else from a numeric `error.code`.
- Drop the part of the answer that had arrived, then send the request again.
- Test both ways to fail: a refused request, and an error event after some
  text with HTTP 200.
- Some servers send no error event at all, but
  [the error as text](a-servers-error-can-end-an-answer-as-text.md).
