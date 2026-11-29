# Persistence

**ATT&CK:** [T1547.001](https://attack.mitre.org/techniques/T1547/001/) Registry Run Keys / Startup Folder, [T1053.005](https://attack.mitre.org/techniques/T1053/005/) Scheduled Task

On the Windows endpoint, establish two common persistence mechanisms, then remove them after evidence is collected.

Registry Run key — Atomic Red Team T1547.001 test 1 (Reg Key Run), GUID `e55be3fd-3521-4610-9d1a-e210e42dcf05`:

```powershell
Invoke-AtomicTest T1547.001 -TestGuids e55be3fd-3521-4610-9d1a-e210e42dcf05
```

Scheduled task — Atomic Red Team T1053.005 test 2 (Scheduled task Local), GUID `42f53695-ad4a-4546-abb6-7d837f644a71`:

```powershell
Invoke-AtomicTest T1053.005 -TestGuids 42f53695-ad4a-4546-abb6-7d837f644a71
```

Confirm Sysmon Event ID 13 (registry value set) on a `CurrentVersion\Run` or `RunOnce` path and custom rule **100101**. For the scheduled task, review `schtasks` / Task Scheduler events and the Sysmon process-creation event for `schtasks.exe` with `/Create`. Run the matching `Invoke-AtomicTest ... -Cleanup` commands after the review.
