---
title: A Chromium page that may not send a request can still have names looked up, through link rel=dns-prefetch
tags: [electron, chromium, security, sandbox, dns]
added: 2026-12-28
sources:
  - https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/dns-prefetch
---

## Fact

`<link rel="dns-prefetch" href="//secret-text.example.com">` makes Chromium
resolve that name, and the lookup reaches the name server of whoever owns the
domain. It is not a request, so what blocks requests does not see it: in Electron
45 the lookups went out with a proxy that leads nowhere, with offline emulation
on, and with a `webRequest` filter that cancels everything. Only the switch
`--host-resolver-rules="MAP * ~NOTFOUND, EXCLUDE localhost"` stopped them.

## Why it matters

A window that runs untrusted or generated code, "without network", still has a
way out for some 200 characters per name, any number of times. Tests of the seal
that watch for requests all pass.

## How to apply

- Set the resolver rules for the whole program, before it is ready
  (`app.commandLine.appendSwitch('host-resolver-rules', …)` in Electron, a
  command-line argument in Chrome). They cannot be set for one session or window.
- Keep the names out that the program needs itself: `EXCLUDE localhost`, and
  `EXCLUDE 127.0.0.1`. Requests that Node makes are not concerned.
- Test the seal at the resolver: have the page prefetch a fresh name, and look
  for that name in Chromium's own network log (`--log-net-log`).
- WebRTC is a second way around: set the policy `disable_non_proxied_udp`.
