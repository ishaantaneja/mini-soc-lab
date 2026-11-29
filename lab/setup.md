# Lab setup

Isolated virtual lab: Kali (attacker), a Windows endpoint with Sysmon, an Ubuntu endpoint hosting DVWA, a Suricata NDR sensor, and a Wazuh all-in-one stack (manager, indexer, dashboard). Use hostnames, not public addressing. Keep the lab off any production network.

## Wazuh SIEM

Install the Wazuh indexer, manager and dashboard on a dedicated Linux VM using the current official all-in-one guide: [Wazuh installation](https://documentation.wazuh.com/current/installation-guide/index.html).

Confirm the dashboard is reachable on the lab network and that the manager is accepting agent enrollment.

## Windows endpoint (EDR-style telemetry)

1. Install the Wazuh agent and point it at the manager. Enroll the agent and confirm it is Active.
2. Install [Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon).
3. Apply a maintained Sysmon configuration — [SwiftOnSecurity/sysmon-config](https://github.com/SwiftOnSecurity/sysmon-config) or [olafhartong/sysmon-modular](https://github.com/olafhartong/sysmon-modular):

```cmd
sysmon.exe -accepteula -i sysmonconfig.xml
```

4. In the agent `ossec.conf`, collect the Sysmon Operational channel and Windows Security events:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

<localfile>
  <location>Security</location>
  <log_format>eventchannel</log_format>
</localfile>
```

5. Restart the agent. Confirm Sysmon Event ID 1 and 13 events, plus Security logons, appear in Wazuh.

## Ubuntu endpoint and DVWA

1. Install the Wazuh agent, enroll it, and confirm Linux authentication logs (`/var/log/auth.log` or `/var/log/secure`) are being ingested.
2. Deploy [DVWA](https://github.com/digininja/DVWA) on this host (PHP web app with a local database). Bind it to the lab network only.
3. Set the DVWA security level as required for the web-attack scenario and keep default lab credentials off any shared or public interface.

## Suricata (NDR) and Wazuh integration

1. Install Suricata on the sensor (a dedicated VM, or the Ubuntu host if the NIC can see lab traffic). Run it in IDS mode on the lab span or bridge interface.
2. Enable JSON output (`eve.json`), typically at `/var/log/suricata/eve.json`.
3. Load the signatures in [detection/suricata/](../detection/suricata/).
4. Install a Wazuh agent on the sensor (if it is not already the Ubuntu agent) and add:

```xml
<localfile>
  <location>/var/log/suricata/eve.json</location>
  <log_format>json</log_format>
</localfile>
```

5. Restart the agent. Confirm Suricata alerts decode in Wazuh (built-in Suricata rules plus the local scan signatures).

## Custom Wazuh rules

Deploy [detection/wazuh/local_rules.xml](../detection/wazuh/local_rules.xml) on the manager and restart `wazuh-manager`.

## Kali attacker

Install Kali on the isolated lab network. Use Hydra (or a similar tool) for SSH/RDP password guessing, Nmap for discovery, and a browser or sqlmap against DVWA. On the Windows endpoint, use [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) (`Invoke-AtomicTest`) for encoded PowerShell, persistence and ingress-tool-transfer tests, as listed in [scenarios/](../scenarios/).

## IOC enrichment

On the analyst workstation, copy `.env.example` to `.env`, add `VT_API_KEY` and `ABUSEIPDB_API_KEY`, and install Python dependencies:

```bash
pip install -r requirements.txt
python scripts/ioc_enrich.py --help
```

Never commit `.env` or API keys.
