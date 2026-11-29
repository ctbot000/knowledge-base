---
title: A request the server checks against state that a throttled upload carries can overtake that upload and be refused
tags: [protocols, sync, race-conditions, client-server]
added: 2026-11-29
---

## Fact

When a client throttles how often it uploads some state (counters sent at
most every few seconds, say) and also sends a request the server checks
against that state ("only someone who finished level 3 may rate it"), the
request can leave before the change it depends on. The server then sees the
old state and refuses a request that was legitimate.

## Why it matters

The race opens only when the user acts inside the throttle window, for
example by skipping a cutscene and tapping at once. Slow manual testing never
hits it. A client that treats the refusal as final, which is right for a bad
request, then loses the user's input without telling anyone.

## How to apply

- Queue the request behind the state upload in the same ordered channel, and
  send it only after the upload is acknowledged.
- While such a request waits, let the upload skip its throttle: one extra
  condition in the "send the state now?" check.
- Give the refusal its own code ("not yet"), apart from "malformed", so the
  client can tell a missing precondition from a bad request.
- Test the bypass directly. Hold the throttle (mark the state as just sent),
  make a throttled change, and check that the next message is still the state
  upload once a dependent request is queued. Do it in one synchronous step, so
  no timer runs in between.
