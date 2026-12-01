---
tags: [oscp, privesc, linux, enumeration, linpeas]
aliases: [Reading linPEAS, linPEAS triage]
---

# :LiBean: Reading linPEAS Output (Cut Through the Noise)

Back to [[00 - Linux PrivEsc MOC]] · [[01 - Linux Enumeration Methodology]]

linPEAS prints hundreds of lines. This is the filter: **colours, the sections that win OSCP boxes, and what to skip**.

## :LiPalette: linPEAS colour code (memorise this)

> [!abstract] The one that matters most
> - :LiCircleAlert: **Red + :LiCircleDot: Yellow highlight** → **"95% a PE vector"**. This exact combo is linPEAS screaming *look here*. Chase these first.
> - :LiCircleAlert: **Red** → interesting / likely important.
> - :LiCircleDot: **Yellow** → could be interesting.
> - :LiCircleCheck: **Green** → defensive/expected, usually ignore.
>
> linPEAS prints this legend at the very top — scroll back to it.

> [!warning] No colour over a dumb shell?
> ANSI codes render as garbage or vanish. Fixes:
> - Run and save: `./linpeas.sh -a > /tmp/lp.txt` then read locally, or
> - Upgrade the shell to a TTY first (`python3 -c 'import pty;pty.spawn("/bin/bash")'`), or
> - Pipe to `aha`/`ansi2html` to make an HTML report you can open.

## :LiTarget: Sections that actually win OSCP boxes (in order)

1. **"Sudo -l" / "Sudoers"** — can you run anything as root? → **GTFOBins** → [[03 - Sudo and SUID SGID]]
2. **"SUID / SGID"** — look for **non-standard** SUID (highlighted) → GTFOBins → [[03 - Sudo and SUID SGID]]
3. **"Capabilities"** — `cap_setuid`, `cap_dac_read_search` on an interpreter → [[05 - Linux Credentials and Capabilities]]
4. **"Cron jobs"** — root jobs calling **writable scripts** or using relative PATH → [[04 - Cron PATH and Writable Files]]
5. **"Interesting writable files" / "Writable files owned by me"** — `/etc/passwd`, service files, scripts
6. **"Credentials" sections** — passwords in files/history/configs, SSH keys, `.ssh`, DB configs → [[05 - Linux Credentials and Capabilities]]
7. **"Readable /etc/shadow"** — jackpot if readable → crack → [[00 - Password Attacks MOC|Password Attacks]]
8. **"Container / Docker / LXD"** — are you in the `docker`/`lxd` group? → [[06 - Kernel NFS Docker and Misc]]
9. **"NFS" / /etc/exports** — `no_root_squash` → [[06 - Kernel NFS Docker and Misc]]
10. **Kernel / "CVEs"** (linPEAS runs a mini exploit-suggester) — **last resort** only.

## :LiBan: What to (mostly) ignore / deprioritise
- The huge "System Information" dump (kernel line is enough).
- Network interfaces/routes unless pivoting.
- "Protections" (AppArmor/SELinux/ASLR) — context, not a path.
- The full environment + installed-packages lists (skim for app names/versions only).
- Green "looks fine" lines.
- Mounted filesystems list unless `/etc/exports` or creds appear.

> [!tip] Noise-reduction flags
> ```bash
> :: see options
> ./linpeas.sh -h
>
> :: "superfast" / stealth, less noise
> ./linpeas.sh -s
>
> :: pick modules
> ./linpeas.sh -o SysI,Devs,AvaSof,ProCronSrvcsTmrsSocks,Net,UsrI,SudoCreds,CapsFiles,Fls
>
> :: save for re-reading
> ./linpeas.sh -a 2>/dev/null | tee /tmp/lp.txt
> ```
> Then re-read `/tmp/lp.txt` and `grep` for what you care about:
> ```bash
> grep -iE "sudo|SUID|cap_|passw|/etc/passwd|no_root_squash|docker" /tmp/lp.txt
> ```

## :LiWrench: Lighter alternatives when linPEAS is too much
- **lse.sh** (linux-smart-enumeration): levelled output — start at `-l1` (only likely findings), go `-l2` for more.
  ```bash
  ./lse.sh -l1
  ```
- **pspy** — not an enumerator but the best way to *see* cron/root processes live (no root needed). Run it alongside.
  ```bash
  ./pspy64
  ```

## :LiRepeat: Suggested triage workflow
1. Run **lse.sh -l1** first for a short, high-signal list.
2. Run **linPEAS**, jump straight to the red+yellow highlights.
3. Cross-check highlights against the category notes above.
4. Run **pspy** for a few minutes to catch cron/root activity linPEAS can't show.
5. Manual enumeration ([[01 - Linux Enumeration Methodology]]) and kernel suggester last.

## :LiLibrary: References
- PEASS-ng (linPEAS/winPEAS): `https://github.com/peass-ng/PEASS-ng`
- linux-smart-enumeration: `https://github.com/diego-treitos/linux-smart-enumeration`
- pspy: `https://github.com/DominicBreuker/pspy`
- GTFOBins: `https://gtfobins.github.io`
