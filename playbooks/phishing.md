# Playbook: Phishing

Use this playbook when a suspicious email, attachment or link is reported or observed, including simulated phishing used in the lab (T1566.001, T1204.002).

## Severity

| Severity | When to assign |
| --- | --- |
| Low | Obvious spam, no link or attachment, or a known internal test already announced |
| Medium | Suspicious sender, lookalike domain, or a link/attachment that was not opened |
| High | User opened a link or attachment, entered credentials, or a payload executed |
| Critical | Credential use after disclosure, malware execution, or impact on more than one mailbox or host |

## Triage

1. Take a copy of the message (headers and body). Do not open attachments or links on an analyst workstation without a sandbox or isolated view.
2. Review headers using the [phishing analysis checklist](../phishing/analysis-checklist.md): From / Return-Path / Reply-To alignment, Received chain, and SPF, DKIM and DMARC results.
3. Extract URLs and attachment hashes. Submit URLs to URLScan. Review the message in PhishTool. Enrich IPs, domains and hashes with `scripts/ioc_enrich.py`.
4. Classify:
   - **False positive** — expected internal mail, a legitimate sender with aligned authentication, and a clean URL / attachment result.
   - **True positive** — spoofed or lookalike sender, failed or missing authentication where it should pass, a malicious or suspicious URL/attachment, or a credential or payload lure.
5. Determine user interaction: opened, clicked, downloaded, executed, or submitted credentials. Check the related endpoint for T1204.002 (malicious file execution) and follow the malware playbook if a file ran.

## Containment

- Remove or quarantine the message from the affected mailbox.
- Block the sender, domains, URLs and attachment hashes on lab mail and web controls.
- If credentials may have been entered, reset the account and review recent logons.
- If an attachment executed, isolate the host and continue with the malware execution playbook.

## Escalation

Escalate to L2 / incident lead when any of the following is true:

- A user clicked a link, opened an attachment, or submitted credentials
- The same lure reached more than one mailbox
- Endpoint execution or persistence is observed
- Header or intel review is inconclusive and business impact is possible

Document findings, verdict and response recommendations in the incident report.
