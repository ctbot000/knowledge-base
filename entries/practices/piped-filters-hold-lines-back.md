---
title: Filters like cut and tr hold back a live pipeline's lines until their input ends
tags: [shell, pipes, buffering, monitoring, cli]
added: 2026-12-05
---

## Fact

A program writing to a pipe, not a terminal, buffers its output in blocks
(usually 4 KiB) through stdio. In a live watch such as `tail -f log | grep x |
cut -c1-200`, any stage that does not flush per line keeps the matches until
its buffer fills or its input ends. A quiet log does neither, so nothing
arrives. `cut` and `tr` behave this way and have no flag to change it.
`grep --line-buffered`, BSD `sed -l` (GNU `sed -u`), `awk` with `fflush()` and
`cat` pass each line on at once.

## Why it matters

The watch looks healthy: no error, a running process, and silence that reads as
"nothing happened yet". A watcher waiting for a rare event (a job's last line, an
error) misses it entirely, because a handful of lines never fills the buffer.
Making the first stage line-buffered is not enough when a later one is not. The
usual culprit is a cosmetic `| cut -c1-200` added at the end to shorten lines.

## How to apply

- Make every stage after the source flush per line: `grep --line-buffered`,
  `sed -l` / `sed -u`, `awk '{ print; fflush() }'`.
- Trim long lines inside a flushing stage instead of with `cut`:
  `awk '{ print substr($0, 1, 200); fflush() }'`.
- `stdbuf -oL cmd` (GNU coreutils) line-buffers a program that uses stdio's
  defaults. Stock macOS has no `stdbuf`.
- `head -n N` cannot help: it prints only once N lines have come or its input
  ends.
- Check a new watch before trusting it: `(echo x; sleep 3; echo y) | <stages>`
  should print `x` at once, not after three seconds.
