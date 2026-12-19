---
title: Chromium's new-issue form needs a person to finish it, for its reCAPTCHA and its attach button
tags: [chrome, chromium, bug-reports, browser-automation, agents]
added: 2026-12-20
sources:
  - https://issues.chromium.org/issues/new
---

## Fact

issues.chromium.org files a new issue through a wizard: role, category,
details, then extra information. That last step puts an "I'm not a robot"
reCAPTCHA before Submit. Its "Add attachments" button opens the system file
picker only on a real click: the page holds no file input to set, and
synthetic clicks or drop events on the form do nothing.

## Why it matters

An agent can fill in the whole form but cannot send it, and must not solve the
CAPTCHA. A plan that promises the issue is "filed" ends half done, and the
repro file is left off unless someone attaches it.

## How to apply

- Fill in every field, then hand over three steps: attach the file, tick the
  box, Submit. Give the attachment's full path. In the macOS picker,
  Cmd+Shift+G takes a pasted path, even one inside a hidden folder.
- Limits: the one-line summary takes 100 characters; steps and description
  take 5000 each. The category chooses the component, so name the component
  you expect under "Additional comments".
- The first step asks you to confirm you searched existing issues: search
  `issues.chromium.org/issues?q=...` first.
