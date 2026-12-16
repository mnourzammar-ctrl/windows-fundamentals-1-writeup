# Task 6: User Accounts, Profiles and Permissions

## What the room covers
Windows has two main account types: **Administrator** (can change system settings and manage users) and **Standard User** (can only change their own files and settings). Local users and groups are managed in **Local Users and Groups** (`lusrmgr.msc`). Each user gets a profile folder under `C:\Users\`.

## Key concepts

| Concept | Meaning |
|---|---|
| Group | A collection of users that share permissions, e.g. `Administrators`, `Remote Desktop Users` |
| Least privilege | Give each account only the rights it needs |
| Local account | Exists on one computer, stored in the **SAM** database |
| Domain account | Managed centrally by Active Directory |
| Guest | Built-in account for guest access, disabled by default |

## Why it matters for a SOC analyst
- **New admins are a red flag.** A user suddenly added to `Administrators` or `Remote Desktop Users` is a common sign of persistence or preparation for lateral movement. On Windows this creates event **4732** (member added to a security-enabled local group).
- **Disabled built-in accounts should stay disabled.** An enabled Guest account is a finding.
- **Group membership is capability, not activity.** Being in `Remote Desktop Users` means the user *can* log in via RDP. Logon events prove whether they *did*.

## Commands I practised

```cmd
net user                            :: list local users
net user <username>                 :: details for one user
net localgroup Administrators       :: who is a local admin?
whoami /priv                        :: privileges of the current session
```

```powershell
Get-LocalUser
Get-LocalGroupMember Administrators
```

## Going further
- **SAM** stores local account password hashes. **LSASS** is the process that handles logins and can hold credentials in memory, which is why attackers target it.
- **Password cracking** tries to recover the password from a hash. **Pass-the-Hash** reuses the hash directly to log in without knowing the password.

I will study both in more detail in the Active Directory lessons.

## Takeaways
- Review who is in privileged groups and why.
- Configuration shows what is possible; logs show what happened.
