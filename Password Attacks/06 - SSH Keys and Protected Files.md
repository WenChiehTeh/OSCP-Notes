---
tags: [oscp, password-attacks, ssh, john, protected-files]
aliases: [SSH Key Cracking, zip2john, KeePass, Protected Files]
---

# 🗝️ SSH Keys and Protected Files

Back to [[00 - Password Attacks MOC]]

Enumeration constantly turns up **password-protected artifacts**: an encrypted SSH key, a ZIP, a KeePass vault, an Office doc. The `*2john` tools convert them to crackable hashes. Core cracking syntax → [[04 - Cracking with Hashcat and John]].

## General workflow

```
protected file  →  <type>2john  →  hash file  →  john/hashcat  →  passphrase
```

## 🔐 Encrypted SSH private key

Found an `id_rsa` but it asks for a passphrase? Crack it.
```bash
ssh2john id_rsa > ssh.hash
john --wordlist=/usr/share/wordlists/rockyou.txt ssh.hash
john --show ssh.hash
```
Then use it:
```bash
chmod 600 id_rsa
ssh -i id_rsa user@10.10.10.10
# enter cracked passphrase when prompted
```
> [!warning] Permissions
> SSH refuses a key that's world-readable. Always `chmod 600 id_rsa` first.

> [!note] hashcat alternative
> `ssh2john` output works with hashcat `-m 22921` (RSA/DSA/EC/OpenSSH). john is usually simpler here.

## 📦 Archives

```bash
# ZIP
zip2john secret.zip > zip.hash
john --wordlist=rockyou.txt zip.hash
# hashcat: -m 13600 (WinZip) / -m 17200+ (PKZIP variants)

# RAR
rar2john secret.rar > rar.hash
john --wordlist=rockyou.txt rar.hash          # hashcat -m 13000 (RAR5)

# 7z
7z2john.pl archive.7z > 7z.hash
john --wordlist=rockyou.txt 7z.hash           # hashcat -m 11600
```
Extract once cracked: `unzip`, `unrar x`, `7z x`.

## 📄 Documents

```bash
# Office (docx/xlsx/pptx)
office2john report.docx > office.hash
john --wordlist=rockyou.txt office.hash       # hashcat -m 9400-9600 by version

# PDF
pdf2john file.pdf > pdf.hash
john --wordlist=rockyou.txt pdf.hash          # hashcat -m 10400-10700 by version
```

## 🔑 KeePass vault (.kdbx)

Password managers are a jackpot — one passphrase unlocks every stored credential.
```bash
keepass2john Database.kdbx > keepass.hash
john --wordlist=rockyou.txt keepass.hash      # hashcat -m 13400
```
> [!tip] If the DB uses a **key file** instead of/with a password
> `keepass2john -k <keyfile> Database.kdbx > keepass.hash`
> Open the vault with `kpcli` or the KeePassXC GUI, then **reuse every password inside** across all services.

## 🔏 GPG

```bash
gpg2john secret.gpg > gpg.hash
john --wordlist=rockyou.txt gpg.hash
```

## Shadow / local Linux hashes

```bash
unshadow /etc/passwd /etc/shadow > unshadowed.txt
john --wordlist=rockyou.txt unshadowed.txt
```

## 🧠 Decision reminder

> [!abstract] One mental model
> *"I have a file I can't open because of a password"* → find the `*2john` for its type → crack with `rockyou` (+rules) → use the passphrase → **reuse recovered passwords everywhere** ([[99 - Password Attacks Playbook]]).

Hash modes / john formats reference → [[04 - Cracking with Hashcat and John]].
