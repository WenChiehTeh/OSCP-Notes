---
tags: [oscp, privesc, windows, enumeration, winpeas, privesccheck]
aliases: [Reading winPEAS, winPEAS triage, PrivescCheck]
---

# :LiBean: Reading winPEAS & PrivescCheck (Cut Through the Noise)

Back to [[00 - Windows PrivEsc MOC]] · [[01 - Windows Enumeration Methodology]]

winPEAS dumps a *lot*. This note is a triage filter: **what to read first, what the colours mean, what to ignore**, so you don't drown.

## :LiPalette: winPEAS colour code (learn this first)

> [!abstract] Colours = priority
> - :LiCircleAlert: **Red on …** → a known-vulnerable/misconfigured finding. **Read every red line.**
> - :LiCircleDot::LiCircleAlert: **Red/Yellow highlight** → high-interest item worth checking.
> - :LiCircleCheck: **Green** → defensive/info, usually fine as-is.
> - :LiInfo: **Blue** → informational.
>
> Run with the legend so you don't have to remember:
> ```cmd
> winPEASx64.exe
>
> :: show the colour key / help
> winPEASx64.exe --help
> ```

> [!warning] Colours may be gone over a basic reverse shell
> No ANSI support → everything is monochrome and unreadable. Fixes:
> - Run winPEAS and redirect to a file, then read it locally: `winPEASx64.exe > C:\Windows\Temp\wp.txt` and exfil, or
> - Use a PowerShell/WinRM shell that renders colour, or
> - Use the `.bat`/quiet variants, or pipe through `ansi2html`.

## :LiTarget: The sections that actually win OSCP boxes

Read these **first**, roughly in order:

1. **"Users & Current token" / Token privileges**
   - Look for `SeImpersonate`, `SeAssignPrimaryToken`, `SeBackup/Restore`, `SeDebug`, `SeTakeOwnership`.
   - → [[03 - Token Privileges Overview]] / [[00 - Which Potato to Use]]

2. **"Services Information"**
   - *Modifiable services* / *services with modifiable permissions* (red).
   - *Unquoted service paths*.
   - *Modifiable service binaries / registry*.
   - → [[00 - Service Misconfigs Index]]

3. **"Windows Credentials" / "Interesting files and registry"**
   - AutoLogon creds, `cmdkey` saved creds, Unattend/sysprep files, SAM backups, PuTTY/WinVNC/SNMP, stored PowerShell history.
   - → [[04 - Windows Credential Hunting]]

4. **"AlwaysInstallElevated"** (its own line)
   - Both `HKLM` and `HKCU` = `1` → instant MSI SYSTEM. → [[AlwaysInstallElevated]]

5. **"Scheduled Applications / Tasks"**
   - Tasks running as SYSTEM pointing at writable binaries/scripts. → [[05 - Scheduled Tasks Startup and Kernel]]

6. **"Looting" — passwords in files / registry**
   - Any grep hits for `password`, config files, web.config, wp-config.

7. **System info / hotfixes** (only if the above are dry)
   - Missing patches → kernel exploit (last resort).

## :LiBan: What to (mostly) ignore / deprioritise
- Long green "checks passed" blocks.
- UAC settings, defender config, audit policy (context, not a path).
- Huge environment-variable and installed-software dumps (skim for app names only).
- Network shares list unless a share is writable or holds creds.
- "Cloud credentials" sections on a lab box (rare in OSCP).

> [!tip] Noise-reduction trick
> Run a **targeted** winPEAS instead of everything:
> ```cmd
> winPEASx64.exe quiet servicesinfo
>
> winPEASx64.exe quiet windowscreds
>
> winPEASx64.exe quiet userinfo
>
> winPEASx64.exe quiet filesinfo
> ```
> `quiet` drops the banners; the module name limits output to one category.

## :LiWrench: PrivescCheck (itm4n) — quieter, structured alternative

PrivescCheck (PowerShell) is less noisy than winPEAS and groups findings by severity. Great when winPEAS overwhelms you.

```powershell
:: load + run
Set-ExecutionPolicy Bypass -Scope Process -Force

. .\PrivescCheck.ps1

:: concise
Invoke-PrivescCheck

:: more checks
Invoke-PrivescCheck -Extended

:: write a report to pull offline
Invoke-PrivescCheck -Report PrivescCheck_report -Format TXT,HTML
```

### Reading PrivescCheck output
> [!abstract] It flags severity per check
> - Focus on items marked **High** / **Medium** and anything with `Vulnerable: True`.
> - Key categories mirror the winPEAS ones: *USER > Privileges*, *SERVICES > Permissions / Unquoted path / Imagepath*, *APPS > Startup / Scheduled tasks*, *CREDS > WinLogon / Vault / SAM*, *HARDENING > UAC/LAPS*.
> - The **"CONFIG"** and **"HARDENING"** sections are usually informational — skip unless a path depends on them.

## :LiRepeat: Suggested triage workflow

1. Run **PrivescCheck** first for a clean severity-sorted list.
2. Cross-check its high findings against the category notes above.
3. If nothing pops, run targeted **winPEAS** modules (`servicesinfo`, `windowscreds`) for depth.
4. Still stuck → manual enumeration ([[01 - Windows Enumeration Methodology]]) and kernel suggester last.

## :LiLibrary: References

- PEASS-ng (winPEAS/linPEAS): `https://github.com/peass-ng/PEASS-ng`
- PrivescCheck (itm4n): `https://github.com/itm4n/PrivescCheck`
- PowerUp (quick PS checks): `https://github.com/PowerShellMafia/PowerSploit`
