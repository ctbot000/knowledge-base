---
title: Masking the secrets that a pattern recognises prints the ones it misses, so print only the names
tags: [security, secrets, shell, agents]
added: 2027-01-03
---

## Fact

A command that shows a configuration file with its secrets cut out, such as
`sed -E 's/(export [A-Za-z_]+=).*/\1…/'`, prints every line that the pattern does
not match, whole. That pattern has no digits, so `SERVER_1_API_KEY` goes through
with its value. So do an assignment in front of a command, an `alias` with a
token inside, and an `Authorization` header.

The other way round fails safe. A command that prints only the name it found
leaves out a line that it does not know, instead of exposing it.

## Why it matters

A missed name is not an error: the output looks masked, with one value in the
middle of it. By then the secret is in the terminal's scrollback, a CI log or an
agent's transcript, which may be stored elsewhere and cannot be taken back.

On a made-up start file with seven secrets, the `sed` above showed four of them,
and the one below none.

## How to apply

- To see which variables a file sets, print the names alone:
  `sed -nE 's/^[[:space:]]*(export[[:space:]]+)?([A-Z_][A-Z0-9_]*)=.*/\2/p' file`.
  Keep it to capitals: the last line of a key that spans several often ends in
  `=`, and with small letters allowed it passes for a name.
- To see whether one is set, test it, and print a word of your own:
  `[ -n "$NAME" ] && echo set`.
- Try a filter on a made-up file with digits, quotes, aliases, headers and a key
  over several lines before a real one.
- When a value did get out, say so and have it replaced. Deleting the output does
  not undo it.
