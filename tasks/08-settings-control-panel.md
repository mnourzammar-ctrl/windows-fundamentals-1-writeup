# Task 8: Settings and the Control Panel

## What the room covers
Windows has two places to change settings: the modern **Settings** app and the older **Control Panel**, which still holds many advanced options such as **Windows Defender Firewall**.

## Key concepts

| Concept | Meaning |
|---|---|
| Firewall profile | Rules depend on the network type: **Domain**, **Private** or **Public** |
| Inbound / outbound | Traffic coming to the host / leaving the host |
| SMB (TCP 445) | Windows file sharing |
| RDP (TCP 3389) | Remote Desktop |

## Why it matters for a SOC analyst
- **SMB and RDP are normal in companies,** but attackers also use them to move from one computer to another (**lateral movement**).
- **An open port is not an attack.** The questions are: who connected, from where, with which account, and is that expected?
- **A disabled firewall profile** on a managed host is a finding.
- **Do not change the firewall during an investigation without approval.** Blocking a port can break business services; containment is a decision for the incident process.

## Commands I practised

```cmd
control                 :: open Control Panel
firewall.cpl            :: open Windows Defender Firewall
```

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-NetFirewallRule -Enabled True -Direction Inbound | Select-Object DisplayName, Profile, Action
```

## Investigation example
A workstation receives RDP connections from another workstation at night. RDP itself is legitimate, so I would check: the source host, the account used (logon events **4624** with logon type **10**), whether that user normally uses RDP, and what happened after the login.

## Takeaways
- Ports and protocols give context; the verdict comes from correlated evidence.
- Firewall configuration shows exposure, logs show activity.
