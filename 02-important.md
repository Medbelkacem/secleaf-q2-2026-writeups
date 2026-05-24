---
title: "Important"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: forensics
difficulty: easy
points: 100
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Important

## Summary

`Important.jpg` is not actually a JPEG — `file` reports it as a ZIP archive. Extension lying, content telling the truth.

## Solution

```bash
file chal_4_Important/Important.jpg
# Zip archive data, at least v2.0 to extract, compression method=deflate

unzip -p chal_4_Important/Important.jpg
# SecLeaf{extensions_can_lie}
```

The `actual.zip` next to it is a duplicate of the same archive — same content.

## Flag

```
SecLeaf{extensions_can_lie}
```
