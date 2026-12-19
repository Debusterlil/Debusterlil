# Vitalii Kukhol | Debusterlil

**Independent DFIR researcher focused on Windows forensics and threat detection**

I build reproducible Windows labs to study what remains after a program runs, a file disappears, or a persistence mechanism is removed. I correlate event logs with disk and memory artifacts, then turn those findings into PowerShell checks and Sigma rules.

I write about my investigations for [Forensic Focus](https://www.forensicfocus.com/articles/investigating-wmi-permanent-event-subscription-persistence/) and [Xakep](https://xakep.ru/author/debuster/).

## Selected publications

### [Investigating WMI Permanent Event Subscription Persistence](https://www.forensicfocus.com/articles/investigating-wmi-permanent-event-subscription-persistence/)
**Forensic Focus** · October 2026 · English

How can an investigator tell whether a registered WMI subscription actually fired? I trace the evidence from registration to script execution, examine what survives in memory, and verify that cleanup worked.

### [Echo of the Void: Recovering Traces of Deleted Files in Windows](https://xakep.ru/2026/08/28/windows-forensic-recovery/)
**Xakep** · August 2026 · Russian · Editor’s Choice

I follow a file through execution, deletion, Recycle Bin cleanup, and a reboot to see which Windows 11 artifacts still reveal its history.

### [Ghost Hunting: WMI Permanent Subscription Persistence in Windows](https://xakep.ru/2026/08/07/wmi-persistence/)
**Xakep** · August 2026 · Russian

I compare evidence from Windows event logs, the WMI repository, and memory to reconstruct a permanent subscription and identify detection opportunities.

## Featured projects

### [ActiveScriptEventConsumer · WMI persistence case study](https://github.com/Debusterlil/ActiveScriptEventConsumer-DFIR)

Follow the investigation through a sanitized timeline and an evidence matrix. The repository includes Sigma rules, a read-only hunting checklist, and steps to verify removal of the subscription.

### [T1070.004 · File deletion detection for Windows](https://github.com/Debusterlil/T1070.004-File-Deletion-Detection)

A PowerShell detector flags executables deleted shortly after launch. It matches Sysmon events 1 and 26 by full path and time window, then returns the source event record IDs for review.

## Achievements & platforms

- **Huntress CTF 2026** — placed 80th out of 1,500 entries.
- **[TryHackMe](https://tryhackme.com/p/Debuster)** — reached the top 3%.

## Toolkit

`PowerShell` · `Sysmon` · `Sigma` · `Volatility 3` · `Ghidra` · `GDB` · `tshark` · `bulk_extractor` · `MITRE ATT&CK`

I’m pursuing a bachelor’s degree in Information Systems and studying malware analysis, x86-64 assembly, and reverse engineering.

## Contact

I’m open to junior roles in DFIR, threat detection, and threat hunting. I also welcome research collaborations and technical writing opportunities.

[Email](mailto:haiserlil@outlook.com) · [Telegram](https://t.me/debusterlil) · [Forensic Focus article](https://www.forensicfocus.com/articles/investigating-wmi-permanent-event-subscription-persistence/) · [Xakep author page](https://xakep.ru/author/debuster/)
