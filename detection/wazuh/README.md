# Custom Wazuh rules

Copy `local_rules.xml` to `/var/ossec/etc/rules/local_rules.xml` on the Wazuh manager (or merge with any rules already in that file). Restart the manager:

```bash
sudo systemctl restart wazuh-manager
```

Confirm the rules loaded under Server management → Rules, or with `/var/ossec/bin/wazuh-logtest` where the log format allows it.

| Rule ID | Detects | Parent / match | ATT&CK |
| --- | --- | --- | --- |
| 100100 | Encoded PowerShell (`-enc`, `-encodedcommand`, `-e`) | Sysmon Event ID 1, rule 61603 | T1059.001, T1027 |
| 100101 | Registry Run / RunOnce value set | Sysmon Event ID 13, rule 61615 | T1547.001 |
| 100102 | SSH brute force, 8 failures in 120 seconds from one source IP | Rule 5716, frequency correlation | T1110, T1110.001 |

Rule IDs sit in Wazuh's custom range (100000–120000). Rule 100102 tightens correlation for the lab; built-in SSH rules continue to apply as well.
