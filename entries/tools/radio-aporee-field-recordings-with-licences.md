---
title: The Internet Archive's radio aporee collection holds 81,000 field recordings, each with its own licence to filter by
tags: [audio, licences, internet-archive, assets]
added: 2026-12-23
sources:
  - https://archive.org/details/radio-aporee-maps
  - https://archive.org/advancedsearch.php
---

## Fact

`collection:radio-aporee-maps` is a sound map: streets, brooks, bells, trains,
weather, with place and date in the title. The licence is set per item, in
`licenseurl`, and ranges from public domain and CC BY to CC BY-SA and
non-commercial ones.

## Why it matters

Large sound libraries ask for an account, or forbid passing the files on, which
rules them out for an open-source repository. Here search, licence, checksum and
download work without an account.

## How to apply

```bash
curl -G https://archive.org/advancedsearch.php \
  --data-urlencode 'q=collection:radio-aporee-maps AND title:bells' \
  -d 'fl[]=identifier' -d 'fl[]=title' -d 'fl[]=licenseurl' -d rows=50 -d output=json
```

- Drop `by-nc` and `by-nd` items before listening to anything. Pieces cut from
  `by-sa` recordings stay under `by-sa`.
- `https://archive.org/metadata/<identifier>` lists the files with `md5`, and the
  `creator` to credit.
- For single birds, Wikimedia Commons has the British Library's wildlife
  recordings, mostly CC BY-SA 4.0, with the recordist named on the file page.
