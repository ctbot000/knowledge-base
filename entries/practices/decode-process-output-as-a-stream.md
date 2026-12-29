---
title: Reading a child process's output with chunk.toString() garbles a character at every 64 KB border
tags: [node, unicode, child-process]
added: 2026-12-29
sources:
  - https://nodejs.org/api/stream.html#readablesetencodingencoding
---

## Fact

`child.stdout.on('data', (chunk) => (out += chunk.toString()))` decodes each
chunk by itself. A long output is read in chunks of 64 KB, and one that ends in
the middle of a multi-byte character turns both halves into U+FFFD. In ordinary
Korean text, where a letter takes three bytes, that hit 24 of 49 borders.

## Why it matters

The usual tests do not show it. ASCII is never cut, a short output fits into one
chunk, and a program that prints line by line mostly sends whole lines. It takes
a program that writes a lot at once, such as `cat`, or `grep` on one big file.
The result is one wrong character in thousands of good ones, in text that a
person or a model may copy.

## How to apply

- `child.stdout.setEncoding('utf8')`, and take the chunks as strings. The same
  for stderr, sockets and request bodies.
- Where the raw bytes are needed as well, keep a `StringDecoder` from
  `node:string_decoder` beside them, or `new TextDecoder()` with
  `decode(chunk, { stream: true })`.
- Test with more than 64 KB of non-ASCII text, written at once.
