---
title: "wrong_turn"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: misc
difficulty: medium
points: 300
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# wrong_turn

## Summary

UPX-packed ELF with the magic disguised. After unpacking the flag is in plaintext as the success message — no anti-debug/crypto actually checks the password.

## Solution

```bash
# Header marker is `UPX!`; default upx -d unpacks
upx -d wrong_turn -o wrong_turn.bin

# Run the unpacked binary; "Decrypting…" → prompt → it prints the flag regardless of input
echo anything | ./wrong_turn.bin
# Debugger check complete...
# Decrypting secure vault...
# Enter password: Access granted
# SecLeaf{hardcoded_secrets_again}
```

The "Debugger check" and "Decrypting" lines are flavour — control flow falls through to `puts(flag)` either way. `strings` on the unpacked binary also yields the flag directly.

## Flag

```
SecLeaf{hardcoded_secrets_again}
```
