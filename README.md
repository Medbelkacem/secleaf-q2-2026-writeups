# SecLeaf Q2 CTF 2026 — Writeups

21 solves. Event ran 23-24 May 2026 on `play.secleaf.tech`.

| # | Challenge | Category | Points | Flag |
|---|-----------|----------|-------:|------|
| 1 | [Forgotten_snapshot](01-forgotten_snapshot.md) | Forensics | 100 | `SecLeaf{metadata_never_lies}` |
| 2 | [Important](02-important.md) | Forensics | 100 | `SecLeaf{extensions_can_lie}` |
| 3 | [Almost there](03-almost-there.md) | Forensics | 150 | `SecLeaf{repair_the_archive}` |
| 4 | [Force-push-wont-save-you](04-force-push.md) | Forensics | 250 | `SecLeaf{fake_dangling_flag}` |
| 5 | [needle_in_context](05-needle_in_context.md) | Forensics | 250 | `SecLeaf{context_is_the_real_enemy}` |
| 6 | [one_billion_tries](06-one_billion_tries.md) | Forensics | 250 | `SecLeaf{w0rdl1sts_m4tt3r}` |
| 7 | [vaultcore](07-vaultcore.md) | Misc | 100 | `SecLeaf{str1ngs_1s_4ll_y0u_n33d}` |
| 8 | [wrong_turn](08-wrong_turn.md) | Misc | 300 | `SecLeaf{hardcoded_secrets_again}` |
| 9 | [The Invoice Incident](09-invoice_incident.md) | Misc | 200 | `SecLeaf{finance.aarti}` * |
| 10 | [Gotta Find em all!](10-gottafindemall.md) | Misc | 300 | `SecLeaf{...}` * |
| 11 | [military_grade_encryption](11-military_grade.md) | Crypto | 98 | `SecLeaf{b45364_1s_n0t_3ncrypt10n}` |
| 12 | [Double Trouble](12-double_trouble.md) | Crypto | 300 | `SecLeaf{0n3_l4y3r_w4snt_3n0ugh}` |
| 13 | [ret2win](13-ret2win.md) | Pwn | 200 | `SecLeaf{sm4sh_th3_st4ck}` |
| 14 | [View](14-view.md) | Hardware | 200 | `SecLeaf{NH3_g3rB3r_v13w_}` |
| 15 | [Backup_leak](15-backup_leak.md) | Web | 150 | *(notes only — files not in repo)* |
| 16 | [Hidden_panel](16-hidden_panel.md) | Web | 100 | *(notes only — files not in repo)* |
| 17 | [follow_the_signal](17-follow_the_signal.md) | Community | 50 | *(community)* |
| 18 | [SanityFlag](18-sanityflag.md) | Misc | 1 | *(intro flag)* |
| 19 | [Event FeedBack](19-event_feedback.md) | Feedback | 50 | *(survey)* |
| 20 | [Apology Theme](20-apology_theme.md) | Community | 5 | *(community)* |
| 21 | [Chaos Theme](21-chaos_theme.md) | Community | — | *(community)* |

\* Two flags are best-guess reconstructions because the event ended before this writeup pass and the CTFd API no longer returns scoreboard data. Confirm against your submitted value.

## Quick run

Most solves are one-liners. The `solve.sh` (if any) inside a writeup runs end-to-end from the challenge artifact to the flag — no remote service required.
