# Suricata local signatures

These rules flag common Nmap scan patterns (SYN, NULL, FIN, Xmas) for the lab NDR sensor. They are signed as `LOCAL` so they are easy to find in Wazuh after `eve.json` is ingested.

## Load the rules

1. Copy `local.rules` to the Suricata rules directory (often `/etc/suricata/rules/local.rules`).
2. In `suricata.yaml`, include the file under `rule-files`:

```yaml
rule-files:
  - local.rules
```

3. Validate and restart:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
sudo systemctl restart suricata
```

See [lab/setup.md](../../lab/setup.md) for shipping `/var/log/suricata/eve.json` to the Wazuh manager.
