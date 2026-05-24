---
title: "vaultcore"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: misc
difficulty: easy
points: 100
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# vaultcore

## Summary

Static x86-64 ELF with no section headers. Flag is sitting in the rodata as a literal string — `strings` finds it on the first pass.

## Solution

```bash
strings vaultcore | grep -i secleaf
# SecLeaf{str1ngs_1s_4ll_y0u_n33d}
```

## Flag

```
SecLeaf{str1ngs_1s_4ll_y0u_n33d}
```
