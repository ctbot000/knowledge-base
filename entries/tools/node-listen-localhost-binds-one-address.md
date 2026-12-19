---
title: Node's server.listen(port, 'localhost') listens on one address, so 127.0.0.1 can be refused
tags: [node, networking, ipv6, dev-server]
added: 2026-12-19
sources:
  - https://nodejs.org/api/net.html#serverlistenport-host-backlog-callback
  - https://nodejs.org/api/dns.html#dnslookuphostname-options-callback
---

## Fact

Node resolves a host name given to `listen()` with `dns.lookup` and binds the
first address only. Lookups keep the system's order since Node 17, and macOS
(like many Linux hosts) lists `::1` first, so the server listens on `[::1]`
alone and `127.0.0.1:PORT` answers `ECONNREFUSED`. `ipv6Only: false` does not
help: dual-stack applies only to `::`.

## Why it matters

Browsers, and Node clients since 20, try both addresses for `localhost`, so the
app looks fine and its banner says `http://localhost:PORT`. Everything that
writes `127.0.0.1` fails: `curl http://127.0.0.1:PORT`, proxy and tunnel
configs, `ssh -L`, container host mappings, health checks. Nothing in the
error points at the address family.

## How to apply

- `lsof -nP -iTCP:PORT -sTCP:LISTEN` showing `[::1]:PORT` and nothing else is
  this.
- To serve both loopbacks, run a second server on the same handler for the
  other address (`127.0.0.1` and `::1`), or bind the literal address clients
  use. `::` serves both families, but also the whole network.
- To probe one family from Node, connect with `autoSelectFamily: false`.
