---
tags: [oscp, privesc, windows, services, index]
aliases: [Service Misconfigs Index, Windows Service PrivEsc]
---

# :LiSettings: Service Misconfigurations — Index

Back to [[00 - Windows PrivEsc MOC]]

Windows services usually run as **SYSTEM**. If you can influence *what a service runs* or *how it starts*, you get SYSTEM. This folder splits each technique into its own note with detailed steps + error handling.

## :LiLibrary: Techniques

| Note | Misconfig | Detect with |
|------|-----------|-------------|
| [[Weak Service Permissions]] | You can reconfigure a service (`binPath`) | `accesschk -uwcqv`, `Get-ModifiableService` |
| [[Unquoted Service Path]] | Space in path, no quotes, writable prefix dir | `wmic service ... findstr` |
| [[Weak Service Binary and Registry Perms]] | Service **exe** or its **registry key** is writable | `accesschk -quvw`, `accesschk -kvuqsw` |
| [[AlwaysInstallElevated]] | Both MSI policy keys = 1 → any MSI runs as SYSTEM | `reg query ... Installer` |
| [[DLL Hijacking]] | Service/app loads a missing DLL from a writable path | ProcMon, `-NAME NOT FOUND` |

## :LiCompass: Triage order (fastest wins first)

> [!abstract] Check in this order
> 1. **[[AlwaysInstallElevated]]** — two `reg query` commands; instant SYSTEM if set.
> 2. **[[Weak Service Permissions]]** — `accesschk` for `SERVICE_CHANGE_CONFIG`; most common.
> 3. **[[Unquoted Service Path]]** — quick `wmic`/`findstr`; only exploitable if a prefix dir is writable.
> 4. **[[Weak Service Binary and Registry Perms]]** — replace the exe or edit `ImagePath`.
> 5. **[[DLL Hijacking]]** — more setup; last of this group.

## :LiHammer: The one tool you need: accesschk.exe

Sysinternals `accesschk.exe` checks object permissions. Transfer it to the target first.
```cmd
:: services your user can modify
accesschk.exe /accepteula -uwcqv %username% *

accesschk.exe /accepteula -uwcqv "Authenticated Users" *

:: perms on a file
accesschk.exe /accepteula -quvw "C:\path\service.exe"

:: perms on a directory (writable?)
accesschk.exe /accepteula -uwdq "C:\Program Files\App\"

:: perms on a registry key
accesschk.exe /accepteula -kvuqsw "HKLM\System\CurrentControlSet\Services\<svc>"
```
> [!tip] No accesschk? Use **PowerUp.ps1** `Invoke-AllChecks`, or icacls: `icacls "C:\path\service.exe"` (look for `(F)`/`(M)`/`(W)` for your user/`Users`/`Everyone`/`Authenticated Users`).

## :LiRepeat: After editing a service — making it run
Most techniques need the service to restart to trigger your payload:
```cmd
sc stop <service> & sc start <service>

:: can't stop/start? check if it auto-starts at boot:
:: START_TYPE : 2 AUTO_START
sc qc <service>

:: a boot-start service → your payload fires on reboot (if you can trigger one)
:: alternative
net stop <service> & net start <service>
```
Common errors for restart are covered in each note.

See also the condensed cheatsheet in [[99 - Windows PrivEsc Playbook]].
