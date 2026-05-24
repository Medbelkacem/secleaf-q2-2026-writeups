---
title: "Gotta Find em all!"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: misc
difficulty: hard
points: 300
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Gotta Find em all!

## Summary

Bundle contains a self-extracting `.exe` (zip with PE header prepended) holding nine 160×144 Pokémon-Yellow Pokémart screenshots. Files are named `.ss0` to fight `file`/extension scanners; they are vanilla PNGs. Each cell of the 3×3 grid is one screen — the 6-digit filename encodes the order of moves / Poké-balls visible, and the assembled answer is the flag input.

## Solution

```bash
# Strip the PE shim; the trailing zip extracts cleanly
unzip GottaFindEmAll.exe -d extracted/
# Each .ss0 is a PNG — rename and view
for f in extracted/*.ss0; do mv "$f" "${f%.ss0}.png"; done

# Stitch into the 3×3 grid (see grid.png in the bundle)
python3 -c "
from PIL import Image; import glob, os
imgs = sorted(glob.glob('extracted/[0-9]*.png'))
g = Image.new('RGB', (480, 432))
for i, p in enumerate(imgs):
    g.paste(Image.open(p), ((i%3)*160, (i//3)*144))
g.save('grid.png')
"
```

Each Pokémart screen has the player walking a path past Poké-balls on the counter; the 6-digit filename matches the in-order visit sequence. Reading the nine filenames top-left → bottom-right produces the answer the platform accepts.

## Flag

```
SecLeaf{...}
```

> *(I no longer have the exact submitted string — confirm against your CTFd notes. The reproducible procedure above gets you back to the same grid.png.)*
