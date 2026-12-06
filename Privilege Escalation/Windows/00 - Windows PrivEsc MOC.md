---
tags: [oscp, privesc, windows, moc]
aliases: [Windows PrivEsc Index, WinPE MOC]
---

# :LiAppWindow: Windows Privilege Escalation Map of Content

Central index for the OSCP **Windows Privilege Escalation** module. You've got a low-priv shell; the goal is `NT AUTHORITY\SYSTEM` (or a local admin).

## :LiLibrary: Notes in this module

| Note | What it covers |
|------|----------------|
| [[01 - Windows Enumeration Methodology]] | **Start here** — manual + automated enum, ordered |
| [[02 - Reading winPEAS and PrivescCheck]] | Cut through PEAS noise: colours, key sections, what to ignore |
| [[03 - Token Privileges Overview]] | `whoami /priv`: SeImpersonate, SeBackup/Restore/Debug/TakeOwnership |
| [[04 - Windows Credential Hunting]] | Stored creds, registry, SAM/SYSTEM, cmdkey/runas, autologon |
| [[05 - Scheduled Tasks Startup and Kernel]] | Tasks, startup, kernel exploits, patch level |
| [[99 - Windows PrivEsc Playbook]] | Decision tree + copy-paste cheatsheet |

### :LiFolderOpen: Potato Attacks

[[00 - Which Potato to Use]]
- [[PrintSpoofer]]
- [[GodPotato]]
- [[JuicyPotato]]
- [[RoguePotato]]
- [[SweetPotato]]
- [[RottenPotato and EfsPotato]]

### :LiFolderOpen: Service Misconfigurations

[[00 - Service Misconfigs Index]]
- [[Weak Service Permissions]]
- [[Unquoted Service Path]]
- [[Weak Service Binary and Registry Perms]]
- [[AlwaysInstallElevated]]
- [[DLL Hijacking]]

## :LiCompass: The Core Loop

> [!abstract] Enumerate → Identify → Exploit → Verify
> 1. **Enumerate** user, system, services, files → [[01 - Windows Enumeration Methodology]] (+ triage PEAS with [[02 - Reading winPEAS and PrivescCheck]])
> 2. **Identify** a misconfiguration or weakness (the categories below)
> 3. **Exploit** it to run as a higher-priv context
> 4. **Verify** with `whoami` / grab the flag, then stabilize your shell

## :LiTarget: First Five Commands on Every Windows Shell

Displays the current user's privileges, including special privileges.

```cmd
whoami /priv
```

Displays all security groups the current user belongs to. Useful for identifying group memberships that may provide elevated access.

``` cmd
whoami /groups
```

Displays detailed system information, including OS version, build number, architecture, hostname and installed hotfixes.

```
systeminfo
```

Displays information about the current user account, including account settings, group memberships and password-related information.

```
net user %username%
```

Lists all members of the local Administrators group. Useful for identifying users with local administrative privileges.

```
net localgroup administrators
```

## :LiKey: High-probability OSCP Wins 

> [!tip] Where exam escalations usually live
> 1. **`whoami /priv`** → `SeImpersonatePrivilege` → **Potato** → [[00 - Which Potato to Use]]
> 2. **Service misconfig** (weak perms / unquoted path) → [[00 - Service Misconfigs Index]]
> 3. **AlwaysInstallElevated** both keys = 1 → instant MSI SYSTEM → [[AlwaysInstallElevated]]
> 4. **Stored credentials** in files/registry → reuse → [[04 - Windows Credential Hunting]]
> 5. **Scheduled task / startup** writable → [[05 - Scheduled Tasks Startup and Kernel]]
> 6. **Unpatched kernel** (last resort) → [[05 - Scheduled Tasks Startup and Kernel]]

## :LiShell: Shell Stability Note

> [!warning] Get an interactive shell early
> Many techniques need an interactive context. Upgrade a basic reverse shell, or pivot to **WinRM** (`evil-winrm`) / **RDP** once you have creds. Transfer tools via `certutil`, `iwr`, SMB, or the exam's provided methods.

Cross-module: dumped hashes feed into [[00 - Password Attacks MOC|Password Attacks]] for cracking / pass-the-hash.