---
title: "needle_in_context"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: forensics
difficulty: medium
points: 250
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# needle_in_context

## Summary

311 log files. 300 are noise: `auth_*.log` each contain a `possible flag: SecLeaf{temporary_NNNNN}` decoy plus random `fragment: <hex>` lines. The real flag is split across seven log **categories** (1 file each) — each holds one hex chunk. Assemble in the order the chunk names imply.

## Solution

```python
import os
chunks = {}
for f in os.listdir('chal_9_needle_in_context/logs'):
    if f.startswith('auth_') or f.startswith('notes'):
        continue
    p = open(f'chal_9_needle_in_context/logs/{f}').read()
    # Each unique-prefix log has exactly one hex chunk on the marker line
    for line in p.splitlines():
        for marker in ('cache fragment:', 'recovered chunk:', 'possible recovery:',
                       'fragment recovered:', 'orphan data:', 'sync failed:', 'last chunk:'):
            if marker in line:
                chunks[f.split('_')[0]] = bytes.fromhex(line.split(':')[1].strip())

# Assemble in the semantic order implied by the chunks
order = ['debug', 'error', 'final', 'recovered', 'cache', 'archive', 'temp']
flag = b''.join(chunks[k] for k in order)
print(flag.decode())
# SecLeaf{context_is_the_real_enemy}
```

How the order was found: decoding each chunk individually gives `SecL`, `eaf{`, `cont`, `ext_`, `is_t`, `he_r`, `eal_enemy}`. Only one ordering reads as English.

## Flag

```
SecLeaf{context_is_the_real_enemy}
```
