# Nmap discovery

**ATT&CK:** [T1046](https://attack.mitre.org/techniques/T1046/) Network Service Discovery

From Kali, discover hosts and services on the isolated lab network. Equivalent Atomic Red Team coverage: T1046 test 2 (Port Scan Nmap), GUID `515942b0-a09f-4163-a7bb-22fefb6f185f`.

```bash
nmap -sS -sV <lab-subnet>
nmap -sN -sF -sX <target-host>
```

The SYN scan (`-sS`) plus service detection (`-sV`) is the primary run. NULL, FIN and Xmas scans are included so the local Suricata signatures in [detection/suricata/local.rules](../detection/suricata/local.rules) have matching traffic. Review Suricata `eve.json` alerts in Wazuh and any host firewall or auth noise caused by the scan.
