# Task 2: Windows Editions

## What the room covers
Windows comes in several editions: **Home**, **Pro**, **Enterprise** and **Server**. Business editions add central management and security features.

## Key concepts

| Edition | Typical use | Security-relevant features |
|---|---|---|
| Home | Private users | Defender Antivirus, Firewall, Secure Boot. Cannot join an Active Directory domain. |
| Pro | Small businesses | Domain join, Group Policy, BitLocker, Remote Desktop host |
| Enterprise | Large organisations | Everything in Pro plus additional enterprise security and management |
| Server | Infrastructure | Runs services such as Active Directory, DNS, DHCP and file shares |

- **BitLocker** encrypts the disk and protects **data at rest**, for example on a stolen laptop.
- **Group Policy** lets administrators enforce the same security settings (passwords, firewall, audit policy) on many computers.

## Why it matters for a SOC analyst
- The edition and the system role tell you **which controls should exist** on a host.
- A compromised **server** (for example a domain controller) usually has a much bigger impact than a single workstation.
- A feature that exists is not the same as a feature that is **enabled and enforced**.

## Commands I practised

```cmd
systeminfo
```

```powershell
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

Both show the edition, version and build. The build number helps to decide whether patch status needs to be checked.

## Takeaways
- Identify the edition, build and role of a host early in an investigation.
- A host that does not match the expected baseline is a reason to investigate, not proof of compromise.
