---
title: "Double Trouble"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: crypto
difficulty: medium
points: 300
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Double Trouble

## Summary

Three layers: hex → base64 → ROT13. The "trouble" doubles because the layer-2 output `FrpYrns{...}` looks like a broken flag and tempts you to stop early.

## Solution

```python
import base64, codecs
data = open('encrypted.txt').read().strip().replace('\n', '')
print(codecs.encode(base64.b64decode(bytes.fromhex(data)).decode().strip(), 'rot_13'))
# SecLeaf{0n3_l4y3r_w4snt_3n0ugh}
```

The trap: after `hex → bytes → base64-decode` you get `FrpYrns{0a3_y4l3e_j4fag_3a0htu}`. The `{}` and `_` make it shaped like the flag — but every letter is shifted by 13.

## Flag

```
SecLeaf{0n3_l4y3r_w4snt_3n0ugh}
```
