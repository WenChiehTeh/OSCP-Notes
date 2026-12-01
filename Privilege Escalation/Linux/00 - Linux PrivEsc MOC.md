---
tags: [oscp, privesc, linux, moc]
aliases: [Linux PrivEsc Index, LinPE MOC]
---

# :LiTerminal: Linux Privilege Escalation — Map of Content

Central index for the OSCP **Linux Privilege Escalation** module. You have a low-priv shell (often `www-data` or a service user); the goal is **root**.

## :LiLibrary: Notes in this module

| Note | What it covers |
|------|----------------|
| [[01 - Linux Enumeration Methodology]] | **Start here** — manual + automated enum, ordered approach |
| [[02 - Reading linPEAS Output]] | Cut through linPEAS noise: colours, key sections, what to ignore |
| [[03 - Sudo and SUID SGID]] | `sudo -l`, GTFOBins, SUID binaries, LD_PRELOAD/LD_LIBRARY_PATH |
| [[04 - Cron PATH and Writable Files]] | Cron jobs, PATH hijack, writable scripts, `/etc/passwd`, wildcards |
| [[05 - Linux Credentials and Capabilities]] | Capabilities, cred hunting, SSH keys, history, DB creds |
| [[06 - Kernel NFS Docker and Misc]] | Kernel exploits, NFS no_root_squash, docker/lxd group, misc |
| [[99 - Linux PrivEsc Playbook]] | Decision tree + copy-paste cheatsheet |

## :LiCompass: The core loop

> [!abstract] Enumerate → Identify → Exploit → Verify
> 1. **Enumerate** user, system, sudo, SUID, cron, files → [[01 - Linux Enumeration Methodology]]
> 2. **Identify** a misconfig (the notes above are the categories)
> 3. **Exploit** to run as root
> 4. **Verify** `id` → `uid=0(root)`, grab the flag

## :LiTarget: First five commands on every Linux shell

```bash
id

sudo -l

uname -a

cat /etc/passwd

find / -perm -4000 -type f 2>/dev/null
```
> [!tip] These reveal: who you are + groups, what you can sudo, kernel version, users, and SUID binaries — four of the most common root paths in one glance. Full flow → [[01 - Linux Enumeration Methodology]].

## :LiKey: High-probability OSCP wins (check these first)

> [!tip] Where exam escalations usually live
> 1. **`sudo -l`** → a command you can run as root → **GTFOBins** → [[03 - Sudo and SUID SGID]]
> 2. **SUID binary** that's abusable (GTFOBins) → [[03 - Sudo and SUID SGID]]
> 3. **Cron job** running a writable script / PATH hijack → [[04 - Cron PATH and Writable Files]]
> 4. **Writable `/etc/passwd`** or **`/etc/shadow`** readable → [[04 - Cron PATH and Writable Files]] / crack
> 5. **Credentials** in config/history/`.ssh` → reuse / `su root` → [[05 - Linux Credentials and Capabilities]]
> 6. **Capabilities** (`getcap`) e.g. `cap_setuid` on python → [[05 - Linux Credentials and Capabilities]]

## :LiGlobe: GTFOBins — your best friend

> [!abstract] [gtfobins.github.io](https://gtfobins.github.io)
> For almost any binary you can run via **sudo** or that's **SUID**, GTFOBins gives the exact one-liner to pop a root shell / read files / write files. Whenever enumeration surfaces a binary, check GTFOBins first. Covered throughout [[03 - Sudo and SUID SGID]].

## :LiShell: Shell stability

> [!tip] Upgrade your shell early
> ```bash
> python3 -c 'import pty; pty.spawn("/bin/bash")'
>
> :: then: Ctrl-Z ; stty raw -echo; fg ; export TERM=xterm
> ```
> A proper TTY is needed for `sudo`, `su`, and interactive editors.

Cross-module: cracked `/etc/shadow` or SSH keys → [[00 - Password Attacks MOC|Password Attacks]].
