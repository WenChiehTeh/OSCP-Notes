---
tags:
  - oscp
  - cheatsheet
  - tooling
  - checklist
aliases:
  - OSCP Toolkit
  - Web Server Loadout
  - Tools to Download
  - Exam Prep Checklist
created: 2026-11-30
---

# OSCP — Toolkit & Web Server Checklist

> [!abstract] What this note is for
> Two checklists to get your Kali ready *before* the exam so you never lose time hunting a tool mid-box:
> 1. **[[#1. Tools to download]]** — things not bundled (or not current) in default Kali. Grab them once.
> 2. **[[#3. Web server loadout]]** — the exact files to pre-stage in your HTTP folder so a target can pull them instantly.
>
> Tick the `- [ ]` boxes in Obsidian as you collect each one. For *how* to serve and transfer these, see [[Shells, Transfers and Commands Cheatsheet]].

---

## 1. Tools to download

> [!tip] One-time Kali prep
> Make a staging folder and keep everything in it so your web server and these checklists point at the same place.
> ```bash
> :: Make a single tools folder you'll host from
> mkdir -p ~/oscp/www && cd ~/oscp/www
>
> :: Most of these ship with Kali — install any that are missing
> sudo apt install -y netexec impacket-scripts bloodhound neo4j evil-winrm enum4linux-ng kerbrute seclists john hashcat proxychains4 responder freerdp2-x11 ftp
>
> :: bloodhound-python collector (runs from Kali)
> pipx install bloodhound
> ```

### 1a. Pivoting / tunnelling
- [ ] **ligolo-ng** — `proxy` (Kali) + `agent.exe`/`agent` (target). `github.com/nicocha30/ligolo-ng`
- [ ] **chisel** — `chisel` linux + `chisel.exe` windows binaries. `github.com/jpillora/chisel`
- [ ] **plink.exe** — PuTTY link for SSH tunnels from Windows (in `/usr/share/windows-resources` on Kali, confirm it's there)
- [ ] **socat** — static binary for dropping on targets that lack it

### 1b. Windows privilege escalation
- [ ] **winPEAS** — `winPEASx64.exe`, `winPEASany.exe`, and `winPEAS.bat`. `github.com/peass-ng/PEASS-ng`
- [ ] **PrivescCheck.ps1** — PowerShell-native, quieter than winPEAS. `github.com/itm4n/PrivescCheck`
- [ ] **Seatbelt.exe** — Ghostpack host survey. `github.com/GhostPack/Seatbelt`
- [ ] **SharpUp.exe** — Ghostpack privesc finder
- [ ] **Watson.exe** — missing-KB / patch-level exploit suggester
- [ ] **accesschk.exe** — Sysinternals, for service permission checks (get the older `accesschk-xp` build too)
- [ ] **wesng (`wes.py`)** — Windows Exploit Suggester, runs on Kali against `systeminfo`. `github.com/bitsadmin/wesng`

### 1c. The "Potato" family (SeImpersonate / SeAssignPrimaryToken → SYSTEM)
- [ ] **PrintSpoofer64.exe** — first thing to try on modern Windows. `github.com/itm4n/PrintSpoofer`
- [ ] **GodPotato** — `GodPotato-NET4.exe` etc. (pick the .NET version on the box). `github.com/BeichenDream/GodPotato`
- [ ] **SigmaPotato** — modern all-in-one GodPotato fork. `github.com/tylerdotrar/SigmaPotato`
- [ ] **JuicyPotato.exe** — older boxes. `github.com/ohpe/juicy-potato`
- [ ] **JuicyPotatoNG.exe** — updated Juicy. `github.com/antonioCoco/JuicyPotatoNG`
- [ ] **RoguePotato.exe** — when JuicyPotato is patched
- [ ] **RunasCs.exe** — run commands as another user with creds (no full logon). `github.com/antonioCoco/RunasCs`

### 1d. Credential dumping / AD
- [ ] **mimikatz** — `mimikatz.exe` x64 + x86. `github.com/gentilkiwi/mimikatz`
- [ ] **Rubeus.exe** — Kerberos abuse (roasting, tickets). `github.com/GhostPack/Rubeus`
- [ ] **SharpHound** — `SharpHound.exe` + `SharpHound.ps1` collector (runs on the Windows target). `github.com/BloodHoundAD/SharpHound`
- [ ] **PowerView.ps1** — AD enumeration from a shell. `github.com/PowerShellMafia/PowerSploit`
- [ ] **PowerUp.ps1** — PowerShell privesc checks (same repo)
- [ ] **Certify.exe** — AD CS abuse (ESC1 etc.). `github.com/GhostPack/Certify`
- [ ] **Snaffler.exe** — hunts creds across shares. `github.com/SnaffCon/Snaffler`

### 1e. Linux privilege escalation
- [ ] **linPEAS** — `linpeas.sh`. `github.com/peass-ng/PEASS-ng`
- [ ] **LinEnum.sh** — classic enum script. `github.com/rebootuser/LinEnum`
- [ ] **linux-exploit-suggester (`les.sh`)** — kernel exploit matcher. `github.com/The-Z-Labs/linux-exploit-suggester`
- [ ] **pspy** — `pspy64` + `pspy32`, watch processes/cron without root. `github.com/DominicBreuker/pspy`
- [ ] **GTFOBins** — not a file, a site: `gtfobins.github.io` (bookmark it for SUID/sudo abuse)

### 1f. Shells / transfer helpers
- [ ] **nc.exe** + **nc64.exe** — Windows netcat (in `/usr/share/windows-resources/binaries`, confirm)
- [ ] **Invoke-ConPtyShell.ps1** — fully interactive Windows PTY. `github.com/antonioCoco/ConPtyShell`
- [ ] **powercat.ps1** — netcat-style PowerShell shells. `github.com/besimorhino/powercat`
- [ ] **uploadserver** — the HTTP server with uploads you use: `pipx install uploadserver` (or `pip install --break-system-packages uploadserver`)
- [ ] **updog** — alternative upload-capable HTTP server: `pipx install updog`

### 1g. Wordlists (confirm present / unpacked)
- [x] **rockyou.txt** — unzip it once: `sudo gzip -d /usr/share/wordlists/rockyou.txt.gz`
- [x] **SecLists** — `sudo apt install seclists` (lands in `/usr/share/seclists`)

---

## 2. Quick sanity check — can I run these?

> [!tip] Confirm the Kali-bundled tools actually launch before exam day
- [ ] `nxc` (netexec) runs
- [ ] `impacket-secretsdump -h` runs
- [ ] `evil-winrm` runs
- [ ] `bloodhound` + `neo4j console` start, and `bloodhound-python -h` runs
- [ ] `hashcat -I` sees your device (CPU is fine if no GPU)
- [ ] `proxychains4` config points at your intended SOCKS port
- [ ] `xfreerdp` / `freerdp` launches

---

## 3. Web server loadout

> [!abstract] Pre-stage these in `~/oscp/www`
> These are the files you'll pull onto targets constantly. Having them already sitting in your HTTP root means transfer is one `certutil`/`wget` away. Serve with `python3 -m http.server 80` (or `python3 -m uploadserver 8000` to also receive loot) — see [[Shells, Transfers and Commands Cheatsheet#5. File transfer — hosting a server on Kali]].

### 3a. Windows privesc (host-ready)
- [ ] `winPEASx64.exe`
- [ ] `winPEASany.exe` (fallback when arch/.NET is uncertain)
- [ ] `winPEAS.bat` (when no .NET at all)
- [ ] `PrivescCheck.ps1`
- [ ] `Seatbelt.exe`
- [ ] `SharpUp.exe`
- [ ] `Watson.exe`
- [ ] `accesschk.exe` (+ the XP-era build)

### 3b. Potato / SYSTEM
- [ ] `PrintSpoofer64.exe`
- [ ] `GodPotato-NET4.exe` (and other .NET versions)
- [ ] `SigmaPotato.exe`
- [ ] `JuicyPotato.exe`
- [ ] `JuicyPotatoNG.exe`
- [ ] `RoguePotato.exe`
- [ ] `RunasCs.exe`

### 3c. Credential dumping / AD
- [ ] `mimikatz.exe` (x64 + x86)
- [ ] `Rubeus.exe`
- [ ] `SharpHound.exe`
- [ ] `SharpHound.ps1`
- [ ] `PowerView.ps1`
- [ ] `PowerUp.ps1`
- [ ] `Certify.exe`
- [ ] `Snaffler.exe`

### 3d. Linux privesc
- [ ] `linpeas.sh`
- [ ] `LinEnum.sh`
- [ ] `les.sh` (linux-exploit-suggester)
- [ ] `pspy64`
- [ ] `pspy32`

### 3e. Shells / transfer / pivot
- [ ] `nc.exe`
- [ ] `nc64.exe`
- [ ] `Invoke-ConPtyShell.ps1`
- [ ] `powercat.ps1`
- [ ] `chisel` (linux) + `chisel.exe` (windows)
- [ ] `agent.exe` / `agent` (ligolo-ng)
- [ ] `socat` (static)

> [!warning] Keep filenames exact and short
> Half your commands will hardcode these names (`certutil ... http://KALI/winPEASx64.exe`). Decide on the exact filename now and don't rename later — a typo at 2am costs more than the download did.

---

### Related notes
- [[Shells, Transfers and Commands Cheatsheet]]
- [[Active Directory Playbook]]
- [[OSCP Preperation]]
