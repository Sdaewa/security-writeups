# Static Analysis: A Fake-Interview Keylogger and Its C2 Server

**Type:** Static code analysis, CTI write-up
**Subject:** Public GitHub repository `headhunter705/log-server` (pinned at commit `45c093ec512f0c1e33db941d9290fe64caf32b9b`)
**Attribution:** North Korea-linked, per Apiiro as reported by Tom's Hardware. Not proven by this analysis (see section 6).
**Handling:** Static analysis only. No code was run, no payload was deobfuscated, and no attacker infrastructure was contacted. Indicators are defanged.

---

## 1. Summary

The repository holds the command-and-control (C2) server and payloads of a campaign that matches the "Contagious Interview" pattern: a fake job interview gives the victim a Node.js project, and running it installs a keylogger and what appears to be an infostealer (see section 4).

Key findings:

- The C2 server gives each victim IP a **state** (`S1`, `S2`, `S3`) that decides which payload it receives. The operator can send nothing, a default payload, or a richer variant to each victim.
- Requests without a secret header receive only a harmless IP-lookup response. The server **looks like a normal "IP check" API** to anyone who probes it.
- All infrastructure is on **trusted free-tier cloud platforms** (Vercel, Heroku, Firebase), so domain reputation alone does not catch the traffic.
- The **Windows keylogger** installs an npm package at runtime, records keystrokes to `%LOCALAPPDATA%\system_logs`, and reads the clipboard every second through PowerShell.
- The operators made **OPSEC mistakes**: a committed `.env` file, unauthenticated operator routes, and a list of their own machine hostnames.

## 2. Method

1. Read the server code through the GitHub API, file by file.
2. Cloned the repository at a pinned commit into an isolated workspace. No `npm install`, no execution.
3. Compared the 37 payload files by hash, and searched them for plaintext strings with `grep`.
4. Mapped observed behavior to MITRE ATT&CK and wrote detection rules for it.

This analysis was done with the help of an AI model.

Not done, on purpose: deobfuscation, execution, testing whether the Firebase database is open (unauthorized access, even against attacker infrastructure), and use of the keys in `.env`.

## 3. How the operation works

| Step | What happens |
|---|---|
| 1. Check-in | The victim's loader sends a POST to `/api/ipcheck/:version` with hostname, username, OS, platform and MAC addresses. The server logs it to Firestore and geolocates the IP. |
| 2. Staging | A new IP gets state `S2`. The operator changes it per IP through `/mine/update-state`. `S1` returns an empty file, `S2` the default payload, `S3` a `_3` variant. |
| 3. Delivery | The server returns JavaScript that the loader runs. Version `v1` returns a decoy: `console.log("Development server started...")`. |
| 4. Cover | Without the secret header, the response is an IP-lookup JSON only. Requests from Postman are filtered out. |
| 5. Operation | `/mine/list` serves a victim table. `/mine/hook-domain` returns the next-stage server, a Heroku app. |
| 6. Keylogging | The Windows keylogger sends its buffer to `/hook/keyboard-event` on a Vercel host on each Enter key or mouse click. |

## 4. Payloads

- **`5/` holds 37 files.** The main payloads (`1`, `2`, `4`–`12`, about 130–170 KB each) use string-array obfuscation (`_0x…` style). The `_3` files are different builds for the `S3` tier. Files `1` and `5_3` are byte-identical, so the numbering is reused.
- **`_a` files** (about 70 KB) are a second obfuscation family that loads `path`, `os`, `fs` and `child_process`. The server once appended them to the main payload; that code is commented out in the last version.
- **`0` and `10_a` are empty.** This is the `S1` response: "send nothing".
- **Plaintext strings** in the main payloads (capitalization varies): `chrome`, `exodus`, `keychain`, `wallet`, `child_process`. This matches an infostealer that targets browser data, crypto wallets and the macOS keychain. **This is a keyword match only. It does not prove behavior.** The strings `.ssh` and `.env` do not appear in plaintext in any payload.
- **The keylogger evolved.** `key_hook_origin.js` is the simple version. `key_hook_v2.js` adds `sqlite3`, `request` and an npm package `logs-bin` that starts a `KeyManager`. What `logs-bin` does was not analyzed.

## 5. MITRE ATT&CK mapping

| Technique | Evidence | Confidence |
|---|---|---|
| T1204.002 User Execution: Malicious File | Victim runs a project from a fake interview | Likely (from the campaign pattern, not from this repo) |
| T1059.007 Command and Scripting Interpreter: JavaScript | Server returns JavaScript that the loader runs | Almost certain |
| T1059.001 Command and Scripting Interpreter: PowerShell | `Get-Clipboard` through PowerShell | Almost certain |
| T1082 System Information Discovery | Check-in sends hostname, username, OS, platform | Almost certain |
| T1016 System Network Configuration Discovery | Check-in sends MAC addresses | Almost certain |
| T1480 Execution Guardrails | Hostname skip list, per-IP state | Almost certain |
| T1056.001 Input Capture: Keylogging | Global keyboard listener in `key_hook_origin.js` | Almost certain |
| T1115 Clipboard Data | Clipboard read every second | Almost certain |
| T1071.001 Application Layer Protocol: Web Protocols | HTTPS check-in and exfiltration | Almost certain |
| T1102 Web Service | C2 on Vercel, Heroku and Firebase | Almost certain |
| T1555.003 Credentials from Web Browsers | `chrome` and wallet strings in payloads | Roughly even (strings only) |

## 6. Attribution

**Assessment: North Korea-linked per Apiiro / Tom's Hardware. This repository alone does not prove it.**

- **Supports:** the delivery model matches "Contagious Interview", which a joint advisory from Japanese, US, Australian and German agencies attributes to North Korea (as "WaterPlum").
- **Weak or fakeable:** log timestamps in the Asia/Tokyo timezone, and the operator's hostname list. Both are easy to set on purpose.
- **Absent:** no Korean-language comments, no language markers, no state-sponsor markers in the code.
- **Not verified:** the Apiiro source page did not load during this analysis, so the link between this repo and their research is taken from the Tom's Hardware report.

## 7. Operator mistakes

- `.env` committed to a public repository: the Firebase project is identifiable.
- `/mine/*` operator routes have no authentication in the code.
- 11 of the operator's own machine hostnames are listed for self-exclusion. These are pivot points, but weak evidence alone.
- Commit history (Aug–Sep 2025) shows live iteration ("update vercel finally!"). Commit metadata can be a burner or stolen identity.

## 8. Detections

All rules are **experimental and not yet tested** in a lab. They are hunting leads, not high-fidelity alerts.

```yaml
title: Node.js Reads Clipboard Through PowerShell
id: 275675f8-13c4-4901-9e54-ef2ae707ba03
status: experimental
description: A Node.js process starts PowerShell to read the clipboard, as the fake-interview keylogger does every second.
tags:
  - attack.collection
  - attack.t1115
  - attack.execution
  - attack.t1059.001
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    ParentImage|endswith: '\node.exe'
    Image|endswith:
      - '\powershell.exe'
      - '\pwsh.exe'
    CommandLine|contains: 'Get-Clipboard'
  condition: selection
falsepositives:
  - Developer tools that read the clipboard through PowerShell (rare)
level: high
```

```yaml
title: Node.js Runs npm install at Runtime
id: 3fdc345f-2e20-4cd2-ae08-482f193b62e2
status: experimental
description: A running Node.js process installs an npm package, as the keylogger does to fetch its keyboard-hook module.
tags:
  - attack.execution
  - attack.t1059.007
logsource:
  category: process_creation
  product: windows
detection:
  selection:
    ParentImage|endswith: '\node.exe'
    CommandLine|contains: 'npm install'
  condition: selection
falsepositives:
  - Build tools and package managers started from Node (common on developer machines; tune by path and package name)
level: low
```

```yaml
title: Keylogger Output File in Local AppData
id: d3b2729f-2a3a-474b-9c5c-c3ec879a6e3d
status: experimental
description: Creation of the system_logs file that the fake-interview keylogger writes keystrokes to.
tags:
  - attack.collection
  - attack.t1056.001
logsource:
  category: file_event
  product: windows
detection:
  selection:
    Image|endswith: '\node.exe'
    TargetFilename|contains: '\AppData\Local\system_logs'
  condition: selection
falsepositives:
  - Unknown
level: high
```

```yaml
title: Fake-Interview C2 URL Paths
id: cb45ef42-3797-4908-b724-d8c31e7bd276
status: experimental
description: Web requests to the check-in and keylogger exfiltration paths of the fake-interview C2 on cloud hosting.
tags:
  - attack.command_and_control
  - attack.t1071.001
  - attack.t1102
logsource:
  category: proxy
detection:
  selection_path:
    c-uri|contains:
      - '/api/ipcheck/'
      - '/hook/keyboard-event'
  selection_host:
    cs-host|endswith:
      - '.vercel.app'
      - '.herokuapp.com'
  condition: selection_path and selection_host
falsepositives:
  - Legitimate apps on these platforms that use the same paths
level: medium
```

**Prevention at the root:** in a coding interview, read `package.json` scripts before you run anything, and run unknown projects only in a disposable VM.

## 9. Indicators (defanged)

| Type | Indicator | Note |
|---|---|---|
| Repository | hxxps://github[.]com/headhunter705/log-server | Pinned commit `45c093ec512f0c1e33db941d9290fe64caf32b9b` |
| URL path | `/api/ipcheck/<version>` | Victim check-in |
| URL path | `/hook/keyboard-event` | Keylogger exfiltration |
| URL path | `/mine/list`, `/mine/update-state`, `/mine/hook-domain` | Operator routes |
| File path | `%LOCALAPPDATA%\system_logs` | Keystroke log |
| npm package | `logs-bin` | Used by `key_hook_v2.js`; behavior not analyzed |

Infrastructure host names and payload hashes are not listed here. They are in the repository at the pinned commit.

## 10. Limits of this analysis

- Payloads were not deobfuscated, so their behavior is inferred from strings and file structure.
- Only `key_hook_origin.js` and `key_hook_v2.js` were read in plaintext.
- The detections are untested.
- **Next steps:** static deobfuscation (for example `webcrack` or `synchrony`) in an isolated VM, and testing the Sigma rules against lab telemetry from a safe re-creation of the behavior (PowerShell clipboard reads and file writes from Node, without the malware).

## References

- Tom's Hardware, 10 December 2026: [North Korean fake job interview hackers leave keylogger database open](https://www.tomshardware.com/tech-industry/cyber-security/north-korean-fake-job-interview-hackers-leave-keylogger-database-open-security-researchers-discover-github-containing-source-code-revealing-how-operation-worked) (credits Apiiro)
- Joint advisory on "WaterPlum" / Contagious Interview, 18 September 2026 (Japanese, US, Australian and German agencies): [PDF, ic3.gov](https://www.ic3.gov/CSA/2026/260918.pdf)
- MITRE ATT&CK: attack.mitre.org
