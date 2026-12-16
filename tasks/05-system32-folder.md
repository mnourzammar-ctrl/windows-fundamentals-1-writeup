# Task 5: The Windows\System32 Folder

## What the room covers
`C:\Windows` holds the operating system, and `C:\Windows\System32` contains the core binaries and libraries Windows needs to run. Environment variables such as `%windir%` point to these locations so that paths do not have to be hard-coded.

## Key concepts

| Concept | Meaning |
|---|---|
| `%windir%` | Environment variable for the Windows folder (usually `C:\Windows`) |
| System32 | Core 64-bit system binaries such as `cmd.exe`, `svchost.exe`, `whoami.exe` |
| SysWOW64 | 32-bit binaries on 64-bit Windows |
| LOLBins | Legitimate Windows binaries that attackers misuse ("Living off the Land") |
| Masquerading | Malware that copies the **name** of a real binary, but runs from another path |

## Why it matters for a SOC analyst
- **LOLBins:** attackers often use built-in tools such as `powershell.exe`, `certutil.exe` or `rundll32.exe` because they are signed by Microsoft and already installed. The binary is real; the **behaviour** is what makes it suspicious.
- **Masquerading:** a file called `svchost.exe` outside `System32` is a fake name in the wrong place.
- **Difference:** LOLBin abuse = real tool, bad use. Masquerading = fake tool, real-looking name.
- **Deleting System32 files breaks Windows.** Never "clean up" system folders during an investigation.

## Commands I practised

```cmd
echo %windir%
set
```

```powershell
Get-ChildItem Env:
```

## Going further
**DLL hijacking:** programs load helper libraries (DLLs). If Windows searches a folder the attacker can write to before the real location, a malicious DLL can be loaded instead. I will revisit this when studying endpoint detection.

## Takeaways
- A Microsoft signature does not automatically mean harmless behaviour.
- Always check the full path, not just the process name.
