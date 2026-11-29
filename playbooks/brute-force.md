# Playbook: Brute Force (SSH / RDP)

Use this playbook when failed logon volume, lockouts, or a custom or built-in brute-force rule fires against SSH (Linux auth logs) or RDP (Windows Security / Sysmon).

## Severity

| Severity | When to assign |
| --- | --- |
| Low | Isolated failures, known user typo, or scanner noise already marked as a false positive |
| Medium | Repeated failures from one source against one host, no successful logon |
| High | Failures followed by a successful logon, activity against a privileged account, or the same source hitting more than one host |
| Critical | Successful logon after brute force plus new persistence, lateral movement, or data access |

## Triage

1. Confirm the alert is authentication failure or a correlated brute-force rule, not a single mistyped password.
2. Note the target host, target account, source IP, protocol (SSH or RDP), window of activity, and failure count.
3. Classify:
   - **False positive** — scheduled job, management jump host, or the account owner confirming a typo, with no success and no further suspicious activity.
   - **True positive** — unauthorised guessing, especially from an unexpected source, against a real or privileged account, or followed by a successful logon.
4. Enrich the source IP with `scripts/ioc_enrich.py` (VirusTotal and AbuseIPDB) and record the results in the ticket.
5. On the endpoint or SIEM, check for a successful logon from the same source immediately after the failures (Windows 4624 / 4625, Linux `sshd` accepted password or publickey).
6. For RDP (T1021.001), review logon type 10 events, source workstation name, and any new process activity after the session opens.

## Containment

- Block or restrict the source IP at the host firewall or lab gateway if the activity is unauthorised.
- Disable or reset the targeted account if a successful logon is confirmed or a privileged account was targeted.
- Disable the exposed SSH or RDP listener if the service is not required on that host.

## Escalation

Escalate to L2 / incident lead when any of the following is true:

- A successful logon follows the brute-force attempts
- A privileged or service account is targeted
- More than one host is targeted from the same source
- Containment cannot be completed with L1 access

Document the timeline, evidence, verdict and next steps in the incident report and, if the issue will outlive the shift, in the handover notes.
