---
tags: [oscp, password-attacks, moc]
aliases: [Password Attacks Index, Passwords MOC]
---

# 🔑 Password Attacks — Map of Content

Central index for the OSCP **Password Attacks** module. Start here and branch out.

## 📚 Notes in this module

| Note | What it covers |
|------|----------------|
| [[01 - Password Cracking Fundamentals]] | Hashing vs encryption, hash identification, cracking workflow |
| [[02 - Wordlists and Rules]] | `rockyou`, custom wordlists, `cewl`, hashcat/john rules, mutating |
| [[03 - Network Service Attacks (Online)]] | Online brute-forcing: SSH, RDP, HTTP, Hydra, medusa, patator |
| [[04 - Cracking with Hashcat and John]] | Offline cracking syntax, modes, masks, speed |
| [[05 - Windows Credentials and Hashes]] | NTLM, Net-NTLMv2, Pass-the-Hash, Responder, SAM/LSASS |
| [[06 - SSH Keys and Protected Files]] | Cracking SSH keys, ZIP, KeePass, documents (`*2john`) |
| [[99 - Password Attacks Playbook]] | Fast decision tree + copy-paste cheatsheet |

## 🧭 The two halves of password attacks

> [!abstract] Online vs Offline
> - **Online attacks** → guess credentials *against a live service* (SSH/RDP/HTTP). Loud, rate-limited, lockout risk. → [[03 - Network Service Attacks (Online)]]
> - **Offline attacks** → you already captured a *hash/encrypted blob*, crack it locally at full speed. → [[04 - Cracking with Hashcat and John]]

## 🎯 OSCP exam mindset

> [!tip] Where passwords fit in the kill chain
> 1. **Enumeration** finds services, usernames, hashes, password-protected files.
> 2. **Password attacks** turn those into valid credentials.
> 3. Credentials drive **initial access**, **lateral movement**, and **privilege escalation**.
>
> On the exam you rarely "just brute force the box." You crack a hash found via a misconfig, reuse a password you already looted, or spray a discovered password across services. **Credential reuse is king.**

> [!warning] Exam time management
> Online brute-forcing is slow and can burn hours. Enumerate thoroughly *first* — a password in a config file, backup, or database beats hours of Hydra. Set a time budget and move on if it stalls.

## 🔁 Credential reuse checklist

Whenever you obtain **any** password or hash, immediately try it against:
- [ ] SSH / RDP / WinRM / SMB on the same host
- [ ] Other hosts in scope (lateral movement)
- [ ] Web app logins and admin panels
- [ ] Database services (MySQL/MSSQL/Postgres)
- [ ] `su` / `sudo` to other local users
- [ ] Password manager vaults, config files

See the full flow in [[99 - Password Attacks Playbook]].
