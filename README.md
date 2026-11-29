# Mini 24/7 SOC: SIEM, EDR & NDR Detection and Investigation Lab

Wazuh, Sysmon, Suricata, Kali, Atomic Red Team, Python

Built an isolated SOC lab with Wazuh SIEM, Windows (Sysmon) and Ubuntu endpoints for EDR-style telemetry, and Suricata for network detection (NDR), ingesting Windows Event, Sysmon, Linux auth and IDS logs to monitor security alerts.

- Simulated 7 attack scenarios (SSH/RDP brute force, Nmap discovery, encoded PowerShell, persistence, web attack on DVWA, phishing, malware test sample) using Kali and Atomic Red Team, mapped to 12 MITRE ATT&CK techniques.
- Triaged and investigated 20+ alerts across SIEM, endpoint and network sources, classifying true/false positives, assigning severity and writing 7 incident reports with timelines, evidence, verdicts and escalation notes.
- Analysed phishing emails by reviewing headers (SPF/DKIM/DMARC), URLs and attachments with URLScan and PhishTool, and documented findings and response recommendations.
- Automated IOC enrichment (IPs, domains, hashes) with a Python script using VirusTotal and AbuseIPDB APIs, cutting manual lookup effort per alert.
- Wrote 3 incident response playbooks (brute force, malware execution, phishing), a shift handover template and 2 sample handover notes, plus 2-3 custom Wazuh detection rules.

## Architecture

```mermaid
flowchart LR
    Kali[Kali attacker] -->|attacks| Win[Windows + Sysmon]
    Kali -->|attacks| Ubu[Ubuntu + DVWA]
    Kali -->|scans| Sur[Suricata NDR sensor]
    Win -->|Windows Event, Sysmon| Mgr[Wazuh manager]
    Ubu -->|Linux auth logs| Mgr
    Sur -->|IDS alerts| Mgr
    Mgr --> Idx[Wazuh indexer]
    Idx --> Dash[Wazuh dashboard]
```

## Attack scenarios

| Scenario | ATT&CK techniques |
| --- | --- |
| SSH/RDP brute force | T1110, T1110.001, T1021.001 |
| Nmap discovery | T1046 |
| Encoded PowerShell | T1059.001, T1027 |
| Persistence | T1547.001, T1053.005 |
| Web attack on DVWA | T1190 |
| Phishing | T1566.001, T1204.002 |
| Malware test sample | T1105 |

## Repository

| Path | Contents |
| --- | --- |
| [playbooks/](playbooks/) | Incident response playbooks for brute force, malware execution and phishing |
| [templates/](templates/) | Shift handover and incident report templates |
| [detection/wazuh/](detection/wazuh/) | Custom Wazuh detection rules |
| [detection/suricata/](detection/suricata/) | Suricata local signatures for scan activity |
| [lab/setup.md](lab/setup.md) | Lab build and integration notes |
| [scenarios/](scenarios/) | Attack scenarios, commands and ATT&CK mapping |
| [phishing/analysis-checklist.md](phishing/analysis-checklist.md) | Phishing header, URL and attachment analysis checklist |
| [scripts/ioc_enrich.py](scripts/ioc_enrich.py) | IOC enrichment with VirusTotal and AbuseIPDB |

MIT License.
