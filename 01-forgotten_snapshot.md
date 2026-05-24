---
title: "Forgotten_snapshot"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: forensics
difficulty: easy
points: 100
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Forgotten_snapshot

## Summary

A JPEG that looks innocuous carries the flag in the JFIF comment segment.

## Solution

The `file` command parses every JFIF marker, including `COM` (0xFFFE). That marker is where the flag was tucked.

```bash
file chal_2_Forgotten_snapshot/snapshot.jpg
# JPEG image data ... comment: "SecLeaf{metadata_never_lies}", ...
```

`exiftool` or `binwalk` would also surface it, and there is a second copy of the file inside the appended ZIP (`binwalk -e`) — same picture, no extra clue.

## Flag

```
SecLeaf{metadata_never_lies}
```
