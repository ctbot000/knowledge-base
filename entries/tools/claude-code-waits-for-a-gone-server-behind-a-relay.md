---
title: To have Claude Code wait for a model server that is gone, hold its request in a relay on the same computer
tags: [claude-code, agent-sdk, local-inference, retries, proxy]
added: 2026-12-30
sources:
  - https://code.claude.com/docs/en/errors#tune-retry-behavior
---

## Fact

When the server behind `ANTHROPIC_BASE_URL` is gone, Claude Code tries eleven
times in seven to eight minutes and ends the turn. `CLAUDE_CODE_RETRY_WATCHDOG`
raises that to 300, but for every 5xx as well, also one that never gets better.
A small relay on the loopback address does better: while the server is gone it
keeps the request and sends nothing back, which to Claude Code is only a slow
answer. Tested with 2.1.358, which took an answer after 20 minutes.

## Why it matters

A model server on a computer that sleeps, or that is started again, is back
after some minutes with the turn already lost. And with the watchdog on, the
user waits for hours on an error such as "model does not fit into memory": the
SDK's `api_retry` messages give the status and a class, not the server's words.

## How to apply

- Turn off [the five limits on
  silence](claude-code-five-silence-limits-on-a-slow-model.md), or one of them
  ends the wait.
- Ask the server something cheap, such as `/v1/models`, to tell "gone" from
  "refused". Hold for a connection error and for 502, 503 and 504. Pass on
  every other answer as it is, streamed, and note its error text for the user.
- Pass on a connection that breaks in the middle of an answer, too. Claude Code
  sends the request again after a second, and the relay holds that one.
- Give up after a few losses in a row while the computer itself still answers:
  then it is the request that brings the server down.
- Keep the relay [out of the proxy](claude-code-sends-loopback-requests-to-the-proxy.md),
  and refuse requests with an `Origin` or a foreign `Host`, since any web page
  can call a port on this computer.
