---
title: "Force-push-wont-save-you"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-23
category: forensics
difficulty: medium
points: 250
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# Force-push-wont-save-you

## Summary

A scrubbed git repo still keeps deleted secrets as **dangling** objects until they are GC'd. `git fsck` exposes them. The repo plants several decoys to distract — the only blob that is unreachable from every ref or reflog entry is the real one.

## Solution

```bash
cd force-push-wont-save-you
git fsck --unreachable --dangling --no-reflogs
# unreachable blob 6d7e0a0d704b9b770f663cfea9487d43d7b5ebc3

git cat-file -p 6d7e0a0d
# SecLeaf{fake_dangling_flag}
```

Three decoys clutter the repo so a careless `git log -p | grep SecLeaf` lands on the wrong one:

| Blob | Reachable from | Content |
|---|---|---|
| `738689a` (`.env` in commit `0fbc9b5`) | reflog | `SecLeaf{not_the_real_flag}` |
| `24dab13` (`secrets.txt` in commit `a197682`) | reflog (branch `backup/recovery` was deleted) | `SecLeaf{still_fake}` |
| `6d7e0a0` | **nothing** — only `--dangling` finds it | `SecLeaf{fake_dangling_flag}` ← real |

The lesson the challenge title teases: deleting a file, rewriting history, and force-pushing does not remove the underlying object. Until `gc.pruneExpire` fires, anyone with the repo can `git fsck` and recover it.

## Flag

```
SecLeaf{fake_dangling_flag}
```
