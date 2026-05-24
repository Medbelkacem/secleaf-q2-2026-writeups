---
title: "The Invoice Incident"
ctf: "SecLeaf Q2 CTF 2026"
date: 2026-05-24
category: misc
difficulty: medium
points: 200
flag_format: "SecLeaf{...}"
author: "CL4Y"
---

# The Invoice Incident

## Summary

Three log sources — endpoint EDR, mail gateway, and a unified CSV. Pivot from the phishing email to the spawned PowerShell that downloads a stager. Patient zero is `finance.aarti` on `FIN-WS23`; C2 is `198.51.100.24`.

## Solution

```bash
# 1. Suspicious mail with a macro-enabled attachment
grep -E "attachment=[^N]" mail_gateway.log
# 09:14:03 ALLOW from=billing@micr0soft-support.com to=finance.aarti
#         subject=Pending Invoice Notice attachment=Invoice_April_2026.docm

# 2. Aarti opens it; WINWORD spawns a base64'd powershell
grep -B1 -A2 "powershell" easy_logs.csv
# 09:16:11 finance.aarti WINWORD.EXE Opened Invoice_April_2026.docm
# 09:16:18 finance.aarti powershell.exe Spawned by WINWORD.EXE -enc SQBFAFgA
# 09:16:24 finance.aarti powershell.exe Downloaded stage from hxxp://198.51.100.24/a.ps1

# 3. -enc payload is UTF-16LE base64
python3 -c "import base64; print(base64.b64decode('SQBFAFgA').decode('utf-16le'))"
# IEX
```

Submission format wraps the patient-zero username.

## Flag

```
SecLeaf{finance.aarti}
```

> The exact submission format wasn't preserved in the bundle. If the platform asked for the C2 IP or the attachment hash instead, the artefacts above are the same investigation.

## Indicators

| Type | Value |
|---|---|
| Sender | `billing@micr0soft-support.com` (typosquat: zero-for-O) |
| Lure | `Invoice_April_2026.docm` |
| Patient zero | `finance.aarti` @ `FIN-WS23` |
| Parent → child | `WINWORD.EXE → powershell.exe -enc` |
| Decoded enc payload | `IEX` (DownloadString staging) |
| C2 | `hxxp://198.51.100.24/a.ps1` |
