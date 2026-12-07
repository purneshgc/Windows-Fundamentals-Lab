<p align="center">
  <img src="docs/windows fundamentals banner.png" alt="Windows Fundamentals Lab" width="100%">
</p>

# 🪟 Windows Fundamentals Lab

> A hands-on walkthrough of Windows 11 internals from a security perspective: folder structure, NTFS permissions, user and group management, UAC, Task Manager, System Configuration, Windows Security, and network troubleshooting.

![Platform](https://img.shields.io/badge/platform-Windows%2011%20Pro-0078D4)
![Shell](https://img.shields.io/badge/shell-PowerShell-5391FE)
![Type](https://img.shields.io/badge/type-lab%20report-informational)

---

## 📌 Overview

This repository documents a practical lab on **Windows administration and security fundamentals**. Each section explains a concept, shows the GUI and command-line steps used to explore it, and explains why it matters for defenders and administrators.

**Who is this for?** Beginners in IT support, system administration, cybersecurity (SOC / blue team) and anyone preparing for entry-level certifications.

## 🎯 Objectives

- Understand the layout of the Windows file system and what each top-level folder is for.
- Understand NTFS permissions, inheritance and precedence rules (Deny beats Allow).
- Create and manage local users and groups using both the GUI and PowerShell.
- Control file and folder permissions with `icacls`.
- Explain how User Account Control (UAC) limits privilege abuse.
- Use Task Manager and System Configuration (`msconfig`) to monitor and troubleshoot.
- Navigate Windows Security and explain each major protection feature.
- Diagnose basic network and DNS problems from the terminal.

## 🧪 Lab Environment

| Item | Details |
|---|---|
| OS | Windows 11 Pro |
| Environment | Virtual machine |
| Account | Local administrator account (`admin`) |
| Shell | Windows Terminal / PowerShell (run as Administrator where noted) |
| Test accounts | `john`, `austin`, `bill` (created for the lab, then removed) |

> ⚠️ **Safety note:** Do all of this in a VM or a test machine. Never edit or delete `C:\Windows\System32`. Use strong passwords, even in a lab. The passwords shown in examples are placeholders only.

## 💻 Key Learnings

1. Windows separates the OS (`Windows`), apps (`Program Files`, `Program Files (x86)`) and user data (`Users`). Knowing the normal layout helps detect abnormal files.
2. **NTFS** adds journaling and per-object ACLs, which make fine-grained access control possible.
3. Permissions **inherit** from folder to file, and an **explicit Deny overrides Allow**.
4. Windows controls access through **groups**; membership changes apply at next logon.
5. Users can be managed via **GUI or PowerShell**. Password parameters need a **SecureString**.
6. `icacls` flags such as `(I)`, `(OI)` and `(CI)` determine inheritance; granting without `OI/CI` doesn't reach files inside the folder. The GUI applies inheritance by default, the CLI does not.
7. Follow **least privilege**: daily accounts should be standard users, not administrators.
8. **UAC** requires administrator credentials for elevation. It limits what a compromised standard account can do, and attackers try to bypass or disable it.
9. **Task Manager** is the first stop for triage: look at processes, startup items, services and users, and verify suspicious items.
10. **msconfig** helps isolate startup problems (diagnostic startup, safe boot, disabling non-Microsoft services).
11. **Windows Security** is layered: antivirus, ransomware protection, firewall, app reputation and hardware-backed security (TPM, Secure Boot, BitLocker).
12. The **firewall profile** (Domain/Private/Public) changes how exposed the device is on a network.
13. **Network troubleshooting follows layers**: test IP connectivity first (`ping <IP>`), then DNS (`ping <name>`, `nslookup`), and read the configuration with `ipconfig /all`.
14. `ipconfig /release` and `/renew` refresh a DHCP lease, which helps with stale or conflicting IPs.
15. Always work in a **test environment** and clean up afterwards.

---

## Command Cheat Sheet

| Task | Command |
|---|---|
| List local users | `Get-LocalUser` |
| Create user | `$p = Read-Host -AsSecureString; New-LocalUser -Name "user" -Password $p` |
| Delete user | `Remove-LocalUser -Name user` |
| List group members | `Get-LocalGroupMember -Name Administrators` |
| Add / remove group member | `Add-LocalGroupMember -Group Administrators -Member user` / `Remove-LocalGroupMember ...` |
| Show permissions | `icacls <path>` |
| Grant with inheritance | `icacls <path> /grant "user:(OI)(CI)RW"` |
| Remove user's entries | `icacls <path> /remove user` |
| Open Computer Management | `compmgmt.msc` |
| Local Users and Groups | `lusrmgr.msc` |
| Services | `services.msc` |
| System Configuration | `msconfig` |
| Firewall (advanced) | `wf.msc` |
| Task Manager | `Ctrl + Shift + Esc` |
| IP details | `ipconfig /all` |
| Refresh DHCP lease | `ipconfig /release` then `ipconfig /renew` |
| Flush DNS cache | `ipconfig /flushdns` |
| Test connectivity / DNS | `ping 1.1.1.1` / `ping google.com` / `nslookup google.com` |

---

## References

- Microsoft Learn: `icacls` command: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls
- Microsoft Learn: `ipconfig` command: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig
- Microsoft Learn: `ping` command: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping
- Microsoft Learn: Microsoft.PowerShell.LocalAccounts module: https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/
- Microsoft Learn: User Account Control overview: https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/
- Microsoft Support: Windows Security and Microsoft Defender documentation: https://support.microsoft.com/windows
- Youtube : https://youtube.com/playlist?list=PLsep1uQfemNFvT57-DOjzSnGspJv8efpS&si=V2FWawVHaV0DpcNo

---

## 📁 Suggested Repository Structure

```
windows-fundamentals-lab/
├── README.md
├── docs/
    └── Windows_fundamentals_lab.pdf
```

## 📜 License

Released for educational use.
