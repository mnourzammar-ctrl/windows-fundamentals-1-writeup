# Windows Fundamentals 1: Notes from a SOC Analyst's Perspective

My study notes for the TryHackMe room **Windows Fundamentals 1**. For every task I recorded what Windows does normally, why it matters for security, and what a SOC analyst would check during an investigation.

> **Core principle:** a suspicious indicator is a reason to investigate, not proof of malicious activity.

---

## Skills practised

- Windows editions and their security features (BitLocker, Group Policy)
- NTFS permissions (ACLs), ownership and Alternate Data Streams
- System32, environment variables, LOLBins and process masquerading
- Local users, groups and least privilege
- User Account Control (UAC), access tokens and integrity levels
- Windows Defender Firewall profiles, SMB and RDP
- Basic process triage: path, parent process and command line
- Windows CMD and PowerShell commands for host investigation

## Tasks

| # | Task | SOC focus |
|---|---|---|
| 1 | [Introduction](tasks/01-introduction.md) | Lab isolation and learning the normal baseline |
| 2 | [Windows Editions](tasks/02-windows-editions.md) | Which security controls a host should have |
| 3 | [Desktop (GUI)](tasks/03-desktop-gui.md) | Fast access to investigation tools and key folders |
| 4 | [The File System](tasks/04-file-system.md) | NTFS permissions, privilege escalation risk, ADS |
| 5 | [Windows\System32](tasks/05-system32-folder.md) | LOLBins vs. process masquerading |
| 6 | [User Accounts](tasks/06-user-accounts.md) | Privileged groups and least privilege |
| 7 | [User Account Control](tasks/07-user-account-control.md) | Elevation, integrity levels, UAC bypass |
| 8 | [Settings & Control Panel](tasks/08-settings-control-panel.md) | Firewall, SMB/RDP and lateral movement |
| 9 | [Task Manager](tasks/09-task-manager.md) | Process triage and suspicious parent-child chains |

## Investigation principles I took from this room

| Observation | Is not automatically | What I check next |
|---|---|---|
| Suspicious process name | Malicious | Path, signature, hash, parent, command line |
| Microsoft-signed binary | Harmless | How it was used (LOLBin abuse) |
| Open port 445 / 3389 | An attack | Source, account, time, business purpose |
| User in an admin group | Abuse of rights | Logs showing what the account actually did |
| Weak file permission | Proof of exploitation | Whether the file was changed, and by whom |

## Basic process triage

```text
Name → Path → Signature / Hash → User → Parent → Command line → Network and file activity → Verdict
```

Example: `svchost.exe` running from `C:\Users\Public\` uses a legitimate name in the wrong location. The real `svchost.exe` runs from `C:\Windows\System32` and is started by `services.exe`.

## Commands practised

```cmd
systeminfo
whoami /groups
whoami /priv
net user
net localgroup Administrators
icacls "C:\Program Files"
dir /r
tasklist /v
```

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
Get-LocalGroupMember Administrators
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name, CommandLine
```

## Note

These are my own notes and explanations. Room answers and flags are intentionally not published.

*Training material: TryHackMe, Windows Fundamentals 1.*
