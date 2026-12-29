---
title: A refused connection proves that the computer is on; a timeout can mean a computer that is off or a server that is stuck, and a bare TCP connect tells which
tags: [networking, node, error-messages, local-inference]
added: 2026-12-30
updated: 2026-12-30
sources:
  - https://www.rfc-editor.org/rfc/rfc9293#section-3.10.7.1
  - https://support.apple.com/guide/mac-help/mh17133/mac
---

## Fact

A computer answers a connection to a port where nothing listens with a reset, so
"refused" can only come from one that is on. Measured with Node 26 on macOS, over Wi-Fi:

| What is wrong | `fetch` | `net.connect` right after it |
|---|---|---|
| computer off, same network | silence until your own time limit | `EHOSTDOWN` in 1 ms |
| computer asleep | silence | silence, though it answers pings |
| computer on, server off | `ECONNREFUSED` in 0.3 s | the same |
| server stuck | silence | connects in 1 ms |

## Why it matters

"Not reachable. Is it running, and are you in its network?" leaves the user to find out
what the program could have told them. And a message that goes by the timeout alone calls
a busy server a computer that is off.

## How to apply

- Refused: say that the computer is on and its server is off, or listens only on
  127.0.0.1 or another port.
- Timeout: `net.connect({ host, port, timeout: 1500 })`. If it connects, the server is
  stuck or busy. If not, the computer is off, asleep or in another network.
- Trust the code of your own connect, not another program's message. Claude Code 2.1.358
  reports a connection that timed out as `ECONNREFUSED`, and only its debug log says so.
- Do not say just "off". A Mac in stealth mode stays silent instead of refusing.
- Ask again by itself while the message is on the screen, and when the window gets the
  focus. A 503 from llama.cpp's server means that its model is still loading.
- Whether a silent computer sleeps: [pings in bunches](pings-in-bunches-show-a-sleeping-computer.md).
