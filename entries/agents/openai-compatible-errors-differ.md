---
title: APIs that share OpenAI's format do not share its errors, so a client that reads only `error.message` hides the reason
tags: [agent-design, errors, openai-api, gemini, openrouter]
added: 2026-12-31
sources:
  - https://openrouter.ai/docs/api_reference/errors-and-debugging
---

## Fact

"OpenAI-compatible" covers the request and the answer, not the error body.
As answered in December 2026:

| API | Where the reason is |
|---|---|
| OpenAI, Z.ai | `error.message` |
| Google | `error.message`, but inside a list: `[{"error": {…}}]` |
| NVIDIA | `detail` and `title`, or plain text |
| OpenRouter | `error.message`; for a server behind it that is only "Provider returned error", and the reason is in `error.metadata.raw` |

## Why it matters

The OpenAI SDK reads `error.message` alone. For Google and NVIDIA its exception
has the whole JSON as its message, and for a server behind OpenRouter just
"Provider returned error". The user cannot tell a busy server from a used-up
day, and code that looks for `error.code` finds none.

## How to apply

- Read the error body yourself, in a `fetch` that wraps the SDK's, and look in
  all these places before you fall back on the status.
- Unwrap a list of one first.
- Send one request with a wrong key to each new API and look at the raw
  answer. It costs nothing and needs no account.
