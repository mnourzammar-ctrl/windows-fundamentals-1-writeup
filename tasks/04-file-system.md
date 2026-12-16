# Task 4: The File System (NTFS)

## What the room covers
**NTFS** (New Technology File System) is the file system of modern Windows. Compared with older systems such as FAT32, it supports file permissions, encryption, journaling, large files and **Alternate Data Streams (ADS)**.

## Key concepts

| Concept | Meaning |
|---|---|
| ACL (Access Control List) | The list of permissions on a file or folder |
| ACE (Access Control Entry) | One line in the ACL: *who* gets *which* permission |
| Inheritance | Files and subfolders take permissions from their parent folder |
| Owner | The account that owns the object and can change its permissions |
| ADS | A hidden extra data stream attached to a file |

Common NTFS permissions: **Full control**, **Modify**, **Read & execute**, **List folder contents**, **Read**, **Write**.

## Why it matters for a SOC analyst
- **Weak permissions can lead to privilege escalation.** If normal users can modify a program that runs as SYSTEM (for example a service binary), an attacker can replace it.
- **ADS can hide data.** Malware has used alternate data streams to hide payloads behind a normal-looking file. `dir /r` shows them.
- **Configuration is not activity.** A weak permission shows a risk. Logs are needed to prove that someone abused it.

## Commands I practised

```cmd
icacls "C:\Program Files"      :: show permissions (ACL)
dir /q                         :: show file owners
dir /r                         :: show alternate data streams
```

```powershell
Get-Acl "C:\Program Files" | Format-List
```

When reading `icacls` output, I ask: which account has the permission, on which object, and could that account modify something a privileged process uses?

## Takeaways
- Access is decided by identity, group membership and the ACL, not by the username alone.
- Writable files used by privileged processes are a classic escalation path.
- A misconfiguration is a finding to report, not proof that an attack happened.
