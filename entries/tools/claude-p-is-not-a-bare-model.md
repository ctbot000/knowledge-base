---
title: "`claude -p` with its own system prompt still adds environment and account context"
tags: [claude-code, llm, headless, privacy]
added: 2026-12-21
sources:
  - https://code.claude.com/docs/en/headless
  - https://code.claude.com/docs/en/cli-reference
---

## Fact

Using the Claude Code CLI headless as a plain chat backend (`claude -p
--system-prompt ...`) does not give a bare model. Claude Code still adds its
own context (working directory and platform, the date, the model, and a note
about the signed-in account), applies the user's configured output style,
and inherits whatever the parent process's environment carries, including a
parent Claude Code session's `CLAUDECODE`/`CLAUDE_CODE_*` variables.

## Why it matters

An app that answers end users this way can repeat local paths or account
details when asked "what do you know about me?", and answers change shape with
the operator's personal settings (a "concise" style shortens every reply).

## How to apply

- Run each request in a fresh empty temp directory, with `--tools ""`,
  `--strict-mcp-config`, `--no-session-persistence`, and
  `--settings '{"outputStyle":"default"}'` to override a personal style.
- Spawn with an environment allowlist (PATH, HOME, locale, proxy and CA
  variables, and the auth variables Claude Code needs), not `process.env`.
- Add a rule to the system prompt: ignore and never reveal information about
  the computer, files, tools, accounts or environment. Probe it with exactly
  that question before shipping.
