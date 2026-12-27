---
title: A test that sets a field's value in one go passes on a page that nobody can type in
tags: [testing, automation, dom, forms, playwright]
added: 2026-12-28
sources:
  - https://playwright.dev/docs/input#text-input
  - https://testing-library.com/docs/user-event/utility/#type
---

## Fact

`field.value = '100'` with one `input` event, which is also what Playwright's
`fill()` does, shows a page one change. A person makes three, and the page sees
"1", "10" and "100". A handler that works once and then shuts itself (a guard
against two fields that update each other), one that rewrites the field after
each key, or one that turns away an unfinished value fails only from the second
key on. Of eight small unit converters written by a language model, three did,
and two of the three had passed a script that set the value.

## Why it matters

The test covers the arithmetic, which is seldom wrong, and skips the typing,
which is what the page is for. Agents that test their own pages write exactly
this kind of script, and report the page as verified.

## How to apply

- Type key by key: Playwright's `pressSequentially`, Puppeteer's `page.type`, or
  `user-event` of Testing Library, which also runs in a plain page as one bundled
  script (`userEvent.type(field, '100')`). Read the result after each key.
- In user-event 14, `type` clicks the field first and so adds to its text, even
  after `select()`; use `clear` before it. Its key events carry no `keyCode`, so
  a page that still reads that needs it added in a capturing listener.
- Then type into the other field, too, in the same page. A guard between two
  fields can shut one of them for good.
- In a hidden or background window no field gets its `focus` event; see
  [element.focus() in an unfocused view](focus-events-defer-in-an-unfocused-view.md).
  `Emulation.setFocusEmulationEnabled` over the DevTools protocol mends that.
