# Web attack on DVWA

**ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) Exploit Public-Facing Application

From Kali, attack the DVWA instance on the Ubuntu endpoint. This is a manual web-application test rather than an Atomic Red Team test.

```bash
# Discover the app and common paths
nmap -sV -p 80,443 <ubuntu-endpoint>
# Authenticated tests against DVWA (SQL injection, command injection, file upload)
sqlmap -u "<dvwa-url>" --forms --batch --level=1 --risk=1
```

Use a browser on Kali for the DVWA modules (SQL injection, command injection, file inclusion or upload) at the security level set in [lab/setup.md](../lab/setup.md). Watch Apache/Nginx and application logs on Ubuntu, Suricata HTTP alerts, and Wazuh alerts for web or command-injection activity. Do not target anything outside the lab DVWA instance.
