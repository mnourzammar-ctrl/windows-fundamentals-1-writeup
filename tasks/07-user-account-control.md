# Task 7: User Account Control (UAC)

## What the room covers
**UAC** (User Account Control) means that even an administrator works with normal rights by default. When a program needs admin rights, Windows shows a prompt: an administrator confirms it, and a standard user has to enter admin credentials.

## Key concepts

| Concept | Meaning |
|---|---|
| Access token | Describes who a process runs as: user, groups and privileges |
| Split token | An admin gets two tokens: a filtered (standard) one and a full admin one |
| Elevation | Switching to the full admin token after the UAC prompt |
| Integrity level | Low, Medium, High or System. Elevated processes run at **High** |

## Why it matters for a SOC analyst
- **UAC limits damage.** Malware started by an admin user still runs with standard rights unless it is elevated.
- **UAC bypass:** attackers use known techniques to get elevated without showing the prompt. Microsoft does not treat UAC as a strict security boundary, so these bypasses exist.
- **What to look for:** a process running at **High** integrity whose parent is an unusual program, or registry changes to UAC settings.

## Commands I practised

```cmd
whoami /groups        :: shows "Mandatory Label\High Mandatory Level" in an elevated shell
whoami /priv
reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v EnableLUA
```

`EnableLUA = 0x1` means UAC is enabled. A change to `0x0` on a managed host should be investigated.

## Takeaways
- Admin users still run with standard rights until they elevate.
- An elevated process is normal for admin work, but an elevated process with a strange parent is a lead.
