# Security Write-ups

Write-ups from my work in OSINT and cyber threat intelligence: Trace Labs OSINT CTF cases, my investigation workflow, and malware and campaign analysis with detections.

**Result:** 1st place (team), Trace Labs Global OSINT Search Party, October 2026: 17 submissions, 2,720 points · [verify badge](https://factory.cancred.ca/obv3/credentials/03a0ae2697c7f00f07e7cbaa3d649894b800cc5c)

<p>
  <a href="https://factory.cancred.ca/obv3/credentials/03a0ae2697c7f00f07e7cbaa3d649894b800cc5c"><img src="assets/badge-gold.png" width="110" alt="Gold Badge – 1st place"></a>
  <a href="https://factory.cancred.ca/obv3/credentials/0c596b0d27f597f254a0feef14528ef6ccdb6128"><img src="assets/badge-oct.png" width="110" alt="Participant – October 2026"></a>
  <a href="https://factory.cancred.ca/obv3/credentials/3200f37b64d1690ae2f5a26352e1569ccef5d3f6"><img src="assets/badge-defcon.png" width="110" alt="Participant – DEF CON 34"></a>
  <a href="https://factory.cancred.ca/obv3/credentials/c730de217d8825a9b82d27f45168162831e5be46"><img src="assets/badge-june.png" width="110" alt="Participant – June 2026"></a>
</p>

## OSINT

Trace Labs runs these CTFs to collect open-source intelligence on real missing-persons cases and hands the findings to law enforcement.

| Document | What it shows |
|---|---|
| [1st-place write-up (October 2026)](osint/2026-10-search-party-1st-place.md) | Finding gaps in a case brief, pivoting from a verified email to new accounts, decoding timestamps from public image URLs, distance analysis, and an open lead from an undocumented 5-day gap |
| [Network analysis on a low-footprint subject](osint/network-analysis-low-footprint-subject.md) | Pivoting to family and associate networks when the subject is offline, and combining weak data points into one tested route hypothesis |
| [Search Party investigation workflow](osint/search-party-workflow.md) | My end-to-end method: ROE gate, evidence logging with hashes, competing hypotheses, bias checks, flag template and tool matrix |

## Cyber threat intelligence

| Document | What it shows |
|---|---|
| [Fake-interview keylogger and C2: static analysis](cti/fake-interview-keylogger-c2-analysis.md) | A North Korea-linked (per Apiiro) "Contagious Interview" C2: per-victim payload staging, decoy behavior, operator mistakes, ATT&CK mapping, careful attribution and 4 Sigma rules |

## Badges

[Trace Labs CTF credentials](badges.md), with verification links.

## Ethics and data handling

- **OSINT:** all collection is passive, under the Trace Labs Search Party Rules of Engagement. No contact with any person. Every write-up uses placeholders for all persons, accounts, places and case IDs. Findings go to law enforcement through Trace Labs only.
- **CTI:** static analysis only. No malware is run, no attacker infrastructure is contacted, and no leaked credentials are used. Indicators are defanged.

## Methods used across these documents

Evidence capture with SHA-256 and UTC timestamps · separation of fact, inference and assumption · analysis of competing hypotheses · standard confidence language (Almost certain → Remote) · attribution with at least two independent links · MITRE ATT&CK mapping · Sigma detections
