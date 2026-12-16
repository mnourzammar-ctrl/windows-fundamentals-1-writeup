# Task 9: Task Manager and Process Investigation

## What the room covers
**Task Manager** (`Ctrl + Shift + Esc` or `taskmgr`) shows running applications and processes, resource usage, startup programs and services.

## Key concepts

| Field | Why it matters |
|---|---|
| Process name | First impression, but easy to fake |
| PID | Unique ID of the running process |
| Path | Where the executable lives on disk |
| User | Which account started it |
| Parent process | Which process started it |
| Command line | The exact arguments it was started with |

## Why it matters for a SOC analyst
A process name alone is never enough. My basic triage order:

```text
Name → Path → Signature / Hash → User → Parent → Command line → Network and file activity → Verdict
```

**Suspicious parent-child chains:**

| Chain | Why it is suspicious |
|---|---|
| `WINWORD.EXE` → `powershell.exe` | A Word document should not start PowerShell (typical phishing macro) |
| `powershell.exe -enc <base64>` | Encoded commands hide what is being run |
| `svchost.exe` not started by `services.exe` | The real svchost is started by services.exe |

**Ending a process is a response action.** It can destroy evidence (for example memory) and should follow the incident process, not curiosity.

## Commands I practised

```cmd
tasklist /v
```

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
Get-CimInstance Win32_Process | Select-Object ProcessId, ParentProcessId, Name, CommandLine
```

`Get-Process` does not show the parent or the command line; `Get-CimInstance Win32_Process` does. For deeper analysis, Sysinternals **Process Explorer** shows the process tree and signature checks.

## Takeaways
- Investigate behaviour and context, not names.
- Suspicious does not automatically mean malicious: collect evidence first, then decide.
