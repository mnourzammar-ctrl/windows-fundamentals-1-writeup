# Task 3: Desktop (GUI)

## What the room covers
The Windows desktop: Start menu, search, taskbar, notification area and the Run dialog (`Win + R`).

## Why it matters for a SOC analyst
The GUI is the fastest way to reach the tools used during a host investigation.

| Run command | Tool | What it shows |
|---|---|---|
| `taskmgr` | Task Manager | Running processes |
| `eventvwr.msc` | Event Viewer | Windows event logs |
| `services.msc` | Services | Installed and running services |
| `regedit` | Registry Editor | System and application settings |
| `msconfig` | System Configuration | Startup and boot settings |
| `powershell` / `cmd` | Shells | Queries and investigation commands |

Useful shortcuts: `Win + R` (Run), `Ctrl + Shift + Esc` (Task Manager), `Win + E` (File Explorer), `Win + X` (quick admin menu).

## Locations worth knowing

| Location | Contents | Analyst note |
|---|---|---|
| `C:\Windows\System32` | Core Windows binaries | Legitimate system files live here |
| `C:\Users\<name>` | User profiles (Desktop, Downloads, AppData) | Downloaded files and scripts often end up here |
| `C:\Users\Public` | Folder shared by all local users | An unexpected executable here deserves a closer look |
| `%TEMP%` | Temporary files | Installers use it, but so does malware |
| `C:\ProgramData` | Shared application data | Common for legitimate software, so context matters |

## Investigation example
A process named `svchost.exe` running from `C:\Users\Public\` has a legitimate name but an unusual path. Next steps: check the digital signature, the file hash, the parent process, the command line and any network activity before deciding.

## Takeaways
- Learn where Windows keeps evidence, not just how to use the desktop.
- A familiar process name in an unusual path is a strong lead, but still needs evidence.
