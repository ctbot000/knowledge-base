---
title: Stock LibreOffice reads only Hangul 97 (HWP 3) files; HWP 5 and HWPX need the H2Orestart extension
tags: [libreoffice, hwp, hwpx, document-conversion]
added: 2026-12-17
sources:
  - https://www.libreoffice.org/bugzilla/show_bug.cgi?id=128907
  - https://www.libreoffice.org/bugzilla/show_bug.cgi?id=144747
  - https://github.com/ebandal/H2Orestart
  - https://extensions.libreoffice.org/en/extensions/show/27504
---

## Fact

LibreOffice ships an HWP import filter, but it covers only the HWP 3.x format of
Hangul 97. Every `.hwp` written by 한글 2002 or later is HWP 5.x, an OLE compound
file, and current 한글 also writes HWPX, which is zipped XML. Stock LibreOffice
opens neither properly. The H2Orestart extension adds import for both.

## Why it matters

LibreOffice lists HWP as an import format, so a conversion pipeline built on it
looks covered, yet it shows garbage for nearly every file in circulation
(tdf#144747).

## How to apply

- Install H2Orestart: `libreoffice-h2orestart` on Debian and Ubuntu, the AUR
  package, or the `.oxt` from the LibreOffice extension site. It runs on Java
  (JRE 8 or later), so the machine needs a Java runtime.
- Headless conversion then works unchanged:
  `soffice --headless --convert-to pdf document.hwp`. If saving a document with
  WMF/EMF pictures crashes LibreOffice, set `SAL_DISABLESKIA=1`.
- The import is one way: the result saves as ODT, DOCX or PDF, and H2Orestart's
  HWPX export is experimental. To edit a document and keep it as `.hwp`, use an
  HWP-native engine instead, such as rhwp (Rust/WASM) or hwplib and hwpxlib
  (Java).
