---
title: Retries in the SDK and in the agent loop multiply, so one failed step can cost nine requests
tags: [agent-design, rate-limits, openai-api, retries]
added: 2026-12-25
updated: 2026-12-31
sources:
  - https://github.com/openai/openai-node#retries
  - https://openrouter.ai/docs/api_reference/errors-and-debugging
---

## Fact

The OpenAI SDK sends a request that got 429 or a 5xx twice more by itself
(`maxRetries: 2` is its default), and so does Anthropic's. A loop with two
retries of its own around that call sends 3 x 3 = 9 requests for one step that
fails, as measured against an overloaded model. The code shows three.

## Why it matters

On a free or low tier with a cap of requests per minute or day, a short
overload uses up the allowance meant for the task. Where refused requests
count too, the burst also keeps the limit from clearing.

## How to apply

- Retry in one place. Set `maxRetries: 0` on the client when the loop
  retries, since only the loop can tell the user and wait for longer.
- That switches them off for every call on that client. Send the ones beside
  the loop, such as the request for a summary, through the loop's retry too,
  or a single 429 there ends the task.
- Honour `retry-after`, and do not retry a limit that lasts hours or days.
  Some servers say it elsewhere: OpenRouter in `X-RateLimit-Reset`, in
  milliseconds since 1970, and Google in the body, as `retryDelay: "13s"`.
- Count requests, not steps, when checking whether a task fits a quota.
- A server you run can stop the SDK's part with `x-should-retry: false`.
