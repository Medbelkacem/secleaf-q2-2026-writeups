---
title: "View"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: hardware
difficulty: easy
points: 200
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# View

## Summary

Gerber-format PCB design files. The flag is silkscreened on the bottom layer as a base64 string. Render the bottom silkscreen, read the chars off the image, decode.

## Solution

```bash
# Render Gerbers with KiCad gerbview / gerber-viewer / online tools.
# Bottom silkscreen layer carries the text:
#   U2VjTGVhZntOSDNfZzNyQjNyX3YxM3defQ==

python3 -c "import base64; print(base64.b64decode('U2VjTGVhZntOSDNfZzNyQjNyX3YxM3defQ==').decode())"
# SecLeaf{NH3_g3rB3r_v13w_}
```

The bundle also contains pre-rendered PNGs of each layer (`Gerber_TopLayer.GTL.png`, …) plus zoomed strips (`text_left.png`, `text_right.png`, `text_end.png`) that show the string in chunks for OCR / manual transcription.

## Flag

```
SecLeaf{NH3_g3rB3r_v13w_}
```
