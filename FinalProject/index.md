# OSYS1200 – Final Practical Assessment: Preparation Guide

**Date:** Monday, December 14, 2026 (In-Class Synchronous Practical)  
**Weight:** 20% of Final Course Grade (20 points)  
**Environment:** A **fresh Proxmox Windows 11 VM** provisioned specifically for the assessment (pre-staged with required starter files)

---

## Format & Rules
- This is an **in-class, hands-on Windows 11 administration practical**—no take-home scripting project.
- You will receive a list of **administrative tasks** and a starter file (`C:\sysinfo.txt`) at the start of the session.
- **Allowed Resources:**
  - Your **OSYS1200 Lab Documentation** (Notion Course Hub & GitHub)
  - **[Microsoft Learn Documentation](https://learn.microsoft.com/en-ca/docs/)**
  - Built-in PowerShell/CLI help (`Get-Help`, `/?`) and your **own personal notes**
- **Verification:** Your VM state and `C:\sysinfo.txt` will be checked at the end of the session using an automated verification script (**Grade-A-Tron**).

> **Important:** Exact account names, folder paths, registry values, ports, and file names will **only** be provided at the start of the assessment on **December 14**. Prepare by practicing the underlying concepts and commands—not by memorizing or pre-scripting fixed names.

---

## What to Review & Practice (5 Skill Domains)

| Domain | Course Reference | Skills & Tools to Practice |
| :--- | :--- | :--- |
| **1. System Reconnaissance** | Labs 1, 2, 7 | Querying OS Edition/Version/Build (`winver`, `Get-ComputerInfo`), local users (`Get-LocalUser`), network gateway (`ipconfig` / `Get-NetRoute`), and filtering Event Viewer / `Get-WinEvent` for specific Event IDs (e.g., shutdown/restart events). |
| **2. Users, Groups & Profiles** | Lab 3 | Creating/configuring local user accounts (`lusrmgr.msc` / `New-LocalUser`), adding users to built-in groups (`Add-LocalGroupMember`), initializing user profiles, and managing profile/public folders. |
| **3. Storage, NTFS & SMB Shares** | Labs 4-1, 4-2 | Creating/initializing/formatting a **VHDX** in Disk Management (`diskmgmt.msc`) or PowerShell, disabling NTFS inheritance (converting vs. stripping), setting explicit NTFS permissions (`icacls` / Security tab), and sharing folders over SMB using the **Golden Rule**. |
| **4. Security & Registry** | Labs 5, 6 | Configuring **Account / Password Policies** in `secpol.msc` (or `net accounts`), inspecting/backing up/modifying **Windows Registry** keys and `DWORD` values (`regedit` / `reg.exe` / `Set-ItemProperty`). |
| **5. Software, Firewall & Servicing** | Labs 6, 7, 8 | Installing packages via **`winget --source winget`**, removing pre-installed UWP/AppX packages via PowerShell (`Get-AppPackage` / `Remove-AppPackage`), creating inbound **Windows Firewall** rules (`wf.msc` / `New-NetFirewallRule`), running **`DISM /Online /Cleanup-Image`**, and running a **Windows Defender** scan (`Start-MpScan`). |

---

## Pre-Assessment Checklist
1. Verify you can sign into the **NSCC Lab Portal** and connect via **Virt-Viewer** or **Guacamole**.
2. Review your **PowerShell** and **GUI** workflows for each of the 5 domains above.
3. Know where to check **Event Viewer** logs and how to run **PowerShell as Administrator**.
