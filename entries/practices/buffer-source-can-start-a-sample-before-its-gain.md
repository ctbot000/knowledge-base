---
title: Chrome can start a buffer source one sample before the gain event set for the same time, so noise clicks
tags: [web-audio, audio, chrome]
added: 2026-12-23
updated: 2026-12-23
sources:
  - https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/platform/audio/audio_utilities.cc
  - https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/modules/webaudio/audio_param_handler.cc
  - https://issues.chromium.org/issues/599952007
---

## Fact

A `GainNode` starts at gain 1. The usual envelope sets it at the moment the
source starts:

```js
g.gain.setValueAtTime(0.0001, t);
g.gain.exponentialRampToValueAtTime(level, t + attack);
src.start(t);
```

Chrome turns the two times into frames differently. A start allows for
floating-point round-off; an `AudioParam` event is a plain
`ceil(t * sampleRate)`. When `t` is on frame `n` but `t * sampleRate` comes out a
hair above `n`, the source starts at `n` and the gain changes at `n + 1`, so one
sample goes out at gain 1.

`t` alone decides it, not chance: of the frames in the first second at 44.1 kHz,
2,731 of 44,099 do it in Chrome 159 (13, 26 and 45 are the first) and none in
Firefox 161. A `t` between two frames is safe.

Reported as Chromium issue 599952007; see there for whether a later Chrome still
does it.

An oscillator does not show it: its first sample is 0. Noise, a
`ConstantSourceNode` or any buffer that begins away from zero does.

## Why it matters

A quiet sound gets a full-scale click now and then, which also makes a master
compressor duck everything for a moment. Rhythms hit it most, because beat
lengths like 0.27 s are whole numbers of samples at 44.1 kHz.

## How to apply

Shut the gain when the node is made, before scheduling anything:

```js
const g = ctx.createGain();
g.gain.value = 0.0001;
g.gain.setValueAtTime(0.0001, t);
```

To check a sound, render it in an `OfflineAudioContext` and look at the peak: a
peak many times the RMS and one sample wide is this.
