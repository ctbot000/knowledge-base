---
title: To record what a page plays, tap it with an AudioWorklet; a ScriptProcessor tap adds clicks of its own when the page is busy
tags: [testing, web-audio, audio, automation, chrome]
added: 2026-12-23
sources:
  - https://developer.mozilla.org/en-US/docs/Web/API/ScriptProcessorNode
  - https://developer.mozilla.org/en-US/docs/Web/API/AudioWorkletProcessor
---

## Fact

A `ScriptProcessorNode` hands its blocks to the main thread. When a frame takes
longer than a block, blocks are lost, and the recording has a click at each gap
although the speakers got a clean signal. An `AudioWorkletNode` collects on the
audio thread and loses nothing.

## Why it matters

The clicks look like a bug in the page's own sound, and work goes into a defect
that no listener can hear.

## How to apply

- Find the page's last node by wrapping `connect` before the page loads, then
  connect the tap to it as well:

  ```js
  const connect = AudioNode.prototype.connect;
  AudioNode.prototype.connect = function (to, ...rest) {
    if (to instanceof AudioDestinationNode) window.lastNode = this;
    return connect.call(this, to, ...rest);
  };
  ```

- In the processor push `inputs[0][c].slice()` for every call and post the lot at
  the end. Loudness and peaks then come from `ffmpeg -i x.wav -af ebur128=peak=true`.
- A module loaded from a `blob:` address needs `page.setBypassCSP(true)` on a
  page with a strict policy. `--mute-audio` keeps the machine quiet.
- To tell the two cases apart, check whether the clicks sit on multiples of the
  block size, and read `underrunEvents` from Chrome's `AudioContext.playbackStats`.
