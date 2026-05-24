---
title: "military_grade_encryption"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: crypto
difficulty: easy
points: 98
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# military_grade_encryption

## Summary

Plain Base64 — the "encryption" is encoding. Title is the joke.

## Solution

```bash
base64 -d encrypted.txt
# SecLeaf{b45364_1s_n0t_3ncrypt10n}
```

## Flag

```
SecLeaf{b45364_1s_n0t_3ncrypt10n}
```
