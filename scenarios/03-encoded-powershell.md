# Encoded PowerShell

**ATT&CK:** [T1059.001](https://attack.mitre.org/techniques/T1059/001/) PowerShell, [T1027](https://attack.mitre.org/techniques/T1027/) Obfuscated Files or Information

On the Windows endpoint, run an encoded PowerShell command so the interpreter is launched with `-EncodedCommand` / `-e` and a Base64 payload. Atomic Red Team T1059.001 test 17 (PowerShell Command Execution), GUID `a538de64-1c74-46ed-aa60-b995ed302598`, uses this pattern and writes a benign host message.

```powershell
Invoke-AtomicTest T1059.001 -TestGuids a538de64-1c74-46ed-aa60-b995ed302598
```

Equivalent manual form:

```cmd
powershell.exe -e <base64-encoded-command>
```

Confirm Sysmon Event ID 1 for `powershell.exe` with an encoded switch, and that custom Wazuh rule **100100** fires. Review the parent process and the decoded command in the same event or in PowerShell script-block logging if it is enabled.
