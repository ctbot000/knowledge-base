---
title: Retries in the SDK and in the agent loop multiply, so one failed step can cost nine requests
tags: [agent-design, rate-limits, openai-api, retries]
added: 2026-12-25
sources:
  - https://github.com/openai/openai-node#retries
---

## Fact

The OpenAI SDK sends a request that got 429 or a 5xx twice more by itself
(`maxRetries: 2` is its default). A loop with two retries of its own around
that call sends 3 x 3 = 9 requests for one step that fails, as measured
against an overloaded model. The code shows three.

## Why it matters

On a free or low tier with a cap of requests per minute or day, a short
overload uses up the allowance meant for the task. Where refused requests
count too, the burst also keeps the limit from clearing.

## How to apply

- Retry in one place. Set `maxRetries: 0` on the client when the loop
  retries, since only the loop can tell the user and wait for longer.
- Honour `retry-after`, and do not retry a limit that lasts hours or days.
- Count requests, not steps, when checking whether a task fits a quota.
- A server you run can stop the SDK's part with `x-should-retry: false`.
