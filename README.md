# digital-forensics
Digital forensic investigation into insider data leakage - disk, memory, network, and email artefact analysis

# Digital Forensics Investigation

Forensic investigation into a suspected insider data leakage case involving a Windows 7 system.

## Scenario

Suspected: unauthorised data exfiltration by an insider, involving deleted project files and suspicious USB and email activity.

## Evidence Sources

| Artefact | Tool | Findings |
|----------|------|----------|
| Disk image | Autopsy | Windows accounts, LNK files, deleted files, Recycle Bin, USB artefacts |
| Memory dump | Volatility | Running processes, browser traces, suspicious file handles |
| Network capture | Wireshark | Gmail traffic, data transfer patterns, timing correlation |
| Email archives | Manual analysis | Outbound communications, attachment activity |
| Access gate logs | Timeline analysis | Physical presence correlation |

## Methodology

1. **Evidence acquisition** — SHA-256 hash verification at intake and throughout
2. **Disk analysis** — Autopsy: file system, deleted files, USB history, recent docs (LNK)
3. **Memory analysis** — Volatility: process list, network connections, pagefile strings
4. **Network analysis** — Wireshark: protocol filtering, Gmail HTTPS traffic correlation
5. **Timeline construction** — unified timeline linking all artefact sources
6. **Reporting** — structured forensic report with findings, evidence chain, recommendations

## Key Skills Demonstrated

- Evidence integrity verification (SHA-256)
- Windows artefact analysis (LNK, Prefetch, Registry, Recycle Bin)
- Memory forensics (process analysis, string extraction)
- Network traffic correlation
- Forensic report writing

## Tools

`Autopsy` · `Volatility` · `Wireshark` · `Linux CLI` · `Windows forensics`

> Note: Case details are sanitised. Full report available on request.
