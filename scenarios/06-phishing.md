# Phishing

**ATT&CK:** [T1566.001](https://attack.mitre.org/techniques/T1566/001/) Spearphishing Attachment, [T1204.002](https://attack.mitre.org/techniques/T1204/002/) User Execution: Malicious File

Deliver a lab phishing message with a benign lure attachment or link to a mailbox under your control. Analyse the message before any endpoint execution.

1. Review headers, SPF, DKIM and DMARC using [phishing/analysis-checklist.md](../phishing/analysis-checklist.md).
2. Submit URLs to URLScan and review the message in PhishTool.
3. Enrich sender IPs, domains and attachment hashes with `scripts/ioc_enrich.py`.
4. If the lab case includes opening the attachment on the Windows endpoint, treat that as T1204.002 and continue with [playbooks/malware-execution.md](../playbooks/malware-execution.md).

Triage and response follow [playbooks/phishing.md](../playbooks/phishing.md).
