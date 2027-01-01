---
title: The public PeerJS server disconnects a peer that sends "a=candidate:" ICE candidates
tags: [webrtc, peerjs, node-datachannel, signaling]
added: 2027-01-01
---

## Fact

`node-datachannel` (libdatachannel) hands `onLocalCandidate` the SDP line,
`a=candidate:…`. Browsers' `RTCIceCandidate.candidate` has no `a=`. The public
PeerJS signaling server (`0.peerjs.com`) closes the WebSocket of whoever sends
the prefixed form, with code 1008 and an empty reason. Observed 2027-01-01; it
had relayed them before.

## Why it matters

A Node peer registers, looks online and may even get its answer delivered, yet
nobody can connect: its socket is closed at its first candidate. With automatic
reconnects it shows only as a signaling server that "went away" now and then.

## How to apply

- Strip the prefix before signaling: `candidate.replace(/^a=/, '')`. The
  receiving side accepts the plain form.
- Log the WebSocket close code; 1008 means a message was refused, not that the
  network failed.
- Check a peer's health by connecting to it from outside, not by its own
  "online" state.
