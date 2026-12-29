---
title: A server's own counters tell, hours later, whether its computer slept or the server restarted
tags: [debugging, observability, macos, linux, local-inference]
added: 2026-12-30
sources:
  - https://man7.org/linux/man-pages/man2/clock_gettime.2.html
  - https://github.com/ggml-org/llama.cpp/blob/b13368/ggml/src/ggml.c
---

## Fact

When a server was out of reach for some minutes, its totals say why. A restart sets them
to zero; a sleep leaves them as they were. On a Mac they also hold the length of the nap:
`CLOCK_MONOTONIC` there runs on while the computer sleeps (`man clock_gettime`), so
whatever the server was timing has grown by it. On Linux the same clock stands still, and
`CLOCK_BOOTTIME` is the one that includes the sleep.

Measured with llama.cpp's server on a Mac: `/metrics` counted 472 s of writing for an
answer of which the client had seen 241 s, and hardly a token more than the client had
got. So the Mac had slept for just under four minutes, in the middle of the answer.

## Why it matters

A sleep, a crash and a network fault look the same to the client. The logs that would
tell are on the other computer, and a server that was asleep has nothing to log. Its
averages, such as tokens per second, are also wrong from then on.

## How to apply

- Compare the totals, the process id or the start time with those from before the gap.
- Subtract the time the client measured from the time the server counted.
- Choose the clock on purpose in your own code. On a Mac, `CLOCK_UPTIME_RAW` stops during
  sleep. On Linux, `CLOCK_BOOTTIME` does not.
- While it is still out of reach, look at the network instead:
  [pings in bunches](pings-in-bunches-show-a-sleeping-computer.md),
  [refused connections](a-refused-connection-means-the-computer-is-on.md).
