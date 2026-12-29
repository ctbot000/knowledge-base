---
title: A computer asleep on Wi-Fi still answers pings, in bunches about 300 ms apart, while its servers do not answer
tags: [networking, wifi, macos, debugging, local-inference]
added: 2026-12-29
updated: 2026-12-30
sources:
  - https://en.wikipedia.org/wiki/Traffic_indication_map
  - https://support.apple.com/guide/mac-help/set-sleep-and-wake-settings-mchle41a6ccd/mac
---

## Fact

A Wi-Fi card that saves power listens only at some of the access point's beacons, so
pings sent ten times a second are answered in bunches. Measured on a laptop whose
model server had stopped answering: bunches every 300 ms or so (three beacons of
102.4 ms), and single replies after 7 to 320 ms. Connections to the server timed out.
When the laptop woke up in the middle of the measurement, each reply took about 6 ms,
and the server answered at once, with its cache intact. The process had never stopped.

Work does not keep a Mac awake. Unless something holds a power assertion, it goes to
sleep in the middle of an answer that a local server is writing.

## Why it matters

A plain `ping` succeeds, so the computer looks fine, and the search goes to the
server, the firewall or the network. The client only sees refused or silent
connections for some minutes, and then all is well again.

## How to apply

- Run `ping -c 80 -i 0.1 <host>`. Low and steady times mean awake; a saw-tooth of up
  to about 300 ms means that it dozes. Ping another computer on the same Wi-Fi at the
  same time to rule out the network.
- On a Mac, start the server as `caffeinate -i <command>`, or turn on "Prevent
  automatic sleeping on power adapter when the display is off". `pmset -g log` on that
  Mac lists when it slept and woke.
- Let clients of such a server retry for ten minutes or more before they give up. Four
  naps timed so far lasted three to eight minutes.
- Afterwards, [the server's counters](a-servers-counters-tell-sleep-from-a-restart.md)
  tell whether it slept, and for how long.
