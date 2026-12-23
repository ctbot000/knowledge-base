---
title: A sound loop repeats without a seam in every decoder when the file holds one period plus padding and the loop points are one period apart
tags: [web-audio, audio, mp3, safari, chrome]
added: 2026-12-23
sources:
  - https://webaudio.github.io/web-audio-api/#dom-audiobuffersourcenode-loopstart
---

## Fact

MP3 and AAC decoders disagree about the silence that the encoder puts around the
sound. Decoded by FFmpeg (Chrome) and by Core Audio (Safari), 8 of 20 MP3 files
came out 27 to 68 ms different in length. So `loop = true` over the whole buffer
clicks or gapes in one of them, and measured loop points fit only one.

It stops mattering when the signal itself is periodic. Cross-fade the recording
into one period of `n` seconds, and store the last 0.12 s of it, the period, and
its first 0.12 s. Any stretch of `n` seconds inside the file is then a whole
round, wherever the decoder makes the sound start.

## Why it matters

It works in the browser it was built in, and ticks once per round in another.

## How to apply

```js
src.loop = true; src.loopStart = PAD; src.loopEnd = PAD + n;   // PAD = .12
src.start(t, PAD + Math.random() * n);
```

- Keep `n` exact, from the sample count, in the data next to the file and do not
  take it from `buffer.duration`.
- `PAD` must be longer than the largest shift, so 0.1 s or more.
- Check both decoders: `ffmpeg` for Chrome, `afconvert -f WAVE -d LEF32` on a Mac
  for Safari. Compare the step at the seam with the usual step between samples.
