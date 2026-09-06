# Vitalii | Debusterlil

**Independent DFIR researcher focused on Windows forensics and threat detection.**

I build reproducible Windows labs, investigate endpoint artifacts, and turn
forensic findings into practical detection logic. I am a published author at
[Xakep.ru](https://xakep.ru/author/debuster/) and currently deepen my skills in
malware analysis, x86-64 assembly, and reverse engineering.

## Research focus

- Windows artifact correlation and timeline reconstruction
- Detection engineering with Sysmon and PowerShell
- WMI persistence and defensive analysis
- Memory forensics and network evidence reconstruction
- Malware analysis and x86-64 reverse engineering — currently studying

## Featured project

### [T1070.004 File Deletion Detection for Windows](https://github.com/Debusterlil/T1070.004-File-Deletion-Detection)

A focused DFIR lab and PowerShell proof of concept that correlates Sysmon
`ProcessCreate` (Event ID 1) and `FileDeleteDetected` (Event ID 26) events by
full path and time window. The project includes a minimal Sysmon configuration,
an event-correlation script, investigative output, and documented limitations.

[View the repository](https://github.com/Debusterlil/T1070.004-File-Deletion-Detection)
·
[Read the accompanying research](https://xakep.ru/2026/08/28/windows-forensic-recovery/)

## Publications

- **[Echo of the Void: Recovering Traces of Deleted Files in Windows](https://xakep.ru/2026/08/28/windows-forensic-recovery/)**
  A Windows 11 forensic study of traces that remain after execution, file
  deletion, Recycle Bin cleanup, and reboot. *Editor's Choice; published in
  Russian.*

- **[Ghost Hunting: WMI Permanent Subscription Persistence in Windows](https://xakep.ru/2026/08/07/wmi-persistence/)**
  A hands-on examination of WMI persistence across event logs, on-disk
  artifacts, and memory, with practical detection and defensive measures.
  *Published in Russian.*

[View all publications on Xakep.ru](https://xakep.ru/author/debuster/)

## Toolkit

`PowerShell` · `Sysmon` · `Volatility 3` · `Ghidra` · `GDB` · `tshark` ·
`bulk_extractor` · `MITRE ATT&CK`

## Current direction

- Building a public portfolio of reproducible DFIR research and detection tools
- Studying x86-64 assembly and reverse engineering
- Completing a bachelor's degree in Information Systems
- ## Platforms
TryHackMe:
https://tryhackme.com/p/Debuster

## Contact

Open to junior DFIR, threat detection, threat hunting, research collaboration,
and technical publication opportunities.

- Telegram: [@debusterlil](https://t.me/debusterlil)
- Email: [haiserlil@outlook.com](mailto:haiserlil@outlook.com)
- Publications: [Xakep.ru author page](https://xakep.ru/author/debuster/)
