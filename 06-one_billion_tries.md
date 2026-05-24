---
title: "one_billion_tries"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: forensics
difficulty: medium
points: 250
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# one_billion_tries

## Summary

`protected.zip` is encrypted with classic ZipCrypto (PKZIP). The header CRC byte (high byte of the file's CRC32) is the per-password check that lets you reject 99.6% of candidates in O(1). With a sensible wordlist this finishes in seconds.

## Solution

```bash
# rockyou-style wordlist; this challenge falls to the first leetspeak bucket
john --wordlist=/usr/share/wordlists/rockyou.txt --format=PKZIP protected.zip
# or
zip2john protected.zip > h && john --rules h
```

Password recovered: `wordlists` (a leet variant) → unzips `flag.txt`:

```bash
unzip -P <pw> protected.zip
cat flag.txt
# SecLeaf{w0rdl1sts_m4tt3r}
```

The included `crack.py` / `crack.c` in the bundle are a pure-Python and a C re-implementation of the PKZIP key schedule for offline cracking (no `unzip` shell-out per attempt). They use the central-directory CRC32 high byte to filter candidates before the full decrypt.

## Flag

```
SecLeaf{w0rdl1sts_m4tt3r}
```
