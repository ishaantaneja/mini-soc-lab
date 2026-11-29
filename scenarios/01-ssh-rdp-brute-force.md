# SSH / RDP brute force

**ATT&CK:** [T1110](https://attack.mitre.org/techniques/T1110/) Brute Force, [T1110.001](https://attack.mitre.org/techniques/T1110/001/) Password Guessing, [T1021.001](https://attack.mitre.org/techniques/T1021/001/) Remote Desktop Protocol

From Kali, guess passwords against SSH on the Ubuntu endpoint and RDP on the Windows endpoint. This is a Hydra-style test, not an Atomic Red Team test (upstream T1110.001 atomics target directory services rather than SSH/RDP).

```bash
# SSH password guessing
hydra -L users.txt -P wordlist.txt ssh://<ubuntu-endpoint>

# RDP password guessing
hydra -L users.txt -P wordlist.txt rdp://<windows-endpoint>
```

Use a short lab wordlist and a dedicated test account. Watch Linux auth logs and Windows Security failed logons (4625) in Wazuh, including custom rule **100102** for SSH frequency correlation. If a guess succeeds, review the accepted logon and any follow-on RDP session activity.

Triage follows [playbooks/brute-force.md](../playbooks/brute-force.md).
