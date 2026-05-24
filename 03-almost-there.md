---
title: "Almost there"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: forensics
difficulty: easy
points: 150
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Almost there

## Summary

The backup is "almost" a zip — first four bytes of the local-file-header signature were zeroed. Patch them back to `PK\x03\x04` and unzip.

## Solution

```bash
xxd chal_13_Almost_there_/backup.zip | head -1
# 00000000: 0000 0304 0a00 0000 0000 fd6b b45c 1192  ...........k.\..
```

```python
data = open('chal_13_Almost_there_/backup.zip','rb').read()
open('fixed.zip','wb').write(b'PK\x03\x04' + data[4:])
```

```bash
unzip -p fixed.zip
# SecLeaf{repair_the_archive}
```

## Flag

```
SecLeaf{repair_the_archive}
```
