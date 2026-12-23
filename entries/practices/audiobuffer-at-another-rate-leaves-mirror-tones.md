---
title: An AudioBuffer with another sample rate than its context plays with mirror tones, because Chrome only interpolates linearly
tags: [web-audio, audio, chrome]
added: 2026-12-23
sources:
  - https://webaudio.github.io/web-audio-api/#AudioBufferSourceNode
---

## Fact

`decodeAudioData` resamples a file properly, to the rate of its context. A buffer
source that then plays a buffer made for another rate interpolates in a straight
line between samples. In Chrome 159 a 9 kHz tone stored at 24 kHz and played at
48 kHz lost 3 dB and gained a mirror tone at 15 kHz, only 7 dB below it. A 5 kHz
tone had its mirror 19 dB below, a 2 kHz tone 35 dB.

## Why it matters

Decoding through a low-rate `OfflineAudioContext` looks like an easy way to halve
the memory of sound on phones. Rustling, birds and cymbals come out harsh, and a
filter in the graph cannot tell the mirror from the sound.

## How to apply

- To save memory, give the whole context the lower rate:
  `new AudioContext({ sampleRate: 32000 })`. Files are then decoded to that rate,
  and the browser resamples the finished mix with a proper filter.
- Keep filter frequencies below half that rate, or Chrome warns that the value is
  "outside nominal range".
- Storing files at 24 or 32 kHz is fine, as `decodeAudioData` does the rest.
