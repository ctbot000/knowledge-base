---
title: Chrome can start a buffer source one sample before the gain event set for the same time, so noise clicks
tags: [web-audio, audio, chrome]
added: 2026-12-23
---

## Fact

A `GainNode` starts at gain 1. The usual envelope sets it at the moment the
source starts:

```js
g.gain.setValueAtTime(0.0001, t);
g.gain.exponentialRampToValueAtTime(level, t + attack);
src.start(t);
```

When `t` lands on a sample frame except for floating-point rounding, Chrome can
place the source on one frame and the gain event on the next. That one sample
goes out at gain 1. In an `OfflineAudioContext` it happened for 23 of 400 buffer
sources with `t` on a frame, and for none with `t` between frames (Chrome 159).

An oscillator does not show it: its first sample is 0. Noise or any other buffer
that begins away from zero does.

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
