---
tags: [oscp, password-attacks, hashcat, john, offline]
aliases: [Hashcat, John the Ripper, Offline Cracking]
---

# ⚡ Cracking with Hashcat and John

Back to [[00 - Password Attacks MOC]]

Offline cracking of a captured hash. Full speed, no lockout, no network noise. Identify the hash first → [[01 - Password Cracking Fundamentals]].

## HASHCAT

### Syntax
```bash
hashcat -m <mode> -a <attack> <hashfile> <wordlist/mask> [-r rules] [options]
```
- `-m` hash mode (algorithm) · `-a` attack mode · `-o out.txt` write results · `--show` display already-cracked · `--force` ignore warnings (VM) · `-O` optimized kernel · `-w 3` workload.

### Attack modes (`-a`)
| `-a` | Attack | Example |
|------|--------|---------|
| 0 | Straight (wordlist) | `hashcat -m 1000 h.txt rockyou.txt` |
| 0 + `-r` | Wordlist + rules | `... rockyou.txt -r best64.rule` |
| 3 | Brute force / mask | `hashcat -m 0 h.txt -a 3 '?l?l?l?l?d?d'` |
| 6 | Hybrid wordlist + mask | `... rockyou.txt -a 6 '?d?d?d'` |
| 7 | Hybrid mask + wordlist | `... -a 7 '?d?d?d' rockyou.txt` |

### Common hash modes (`-m`)
| Mode | Algorithm |
|------|-----------|
| 0 | MD5 |
| 100 | SHA1 |
| 1400 | SHA-256 |
| 1700 | SHA-512 |
| 500 | md5crypt `$1$` |
| 1800 | sha512crypt `$6$` (Linux shadow) |
| 3200 | bcrypt `$2*$` |
| 1000 | **NTLM** |
| 5600 | **Net-NTLMv2** (Responder) |
| 13100 | Kerberoast TGS-REP |
| 18200 | AS-REP roast |
| 2500 | WPA/WPA2 (old) · 22000 new |
| 13400 | KeePass |

### Mask charsets (`-a 3`)
```
?l = a-z     ?u = A-Z     ?d = 0-9
?s = symbols ?a = all     ?b = 0x00-0xff
```
Custom charset + length range:
```bash
hashcat -m 1000 h.txt -a 3 -1 ?l?u '?1?1?1?1?d?d'   # -1 defines custom set ?1
hashcat -m 0 h.txt -a 3 '?d?d?d?d' --increment       # try lengths 1..4
```

### Essential runtime keys
- `s` status · `p` pause · `r` resume · `q` quit
- Re-show cracked: `hashcat -m 1000 h.txt --show`
- Potfile (already-cracked cache): `~/.local/share/hashcat/hashcat.potfile`

> [!warning] In a VM / no GPU
> Add `--force`. CPU cracking is slow — keep wordlists tight and lean on rules + masks rather than huge keyspaces.

## JOHN THE RIPPER

### Syntax
```bash
john [--format=<fmt>] [--wordlist=<list>] [--rules=<set>] <hashfile>
```

### Core usage
```bash
# Auto-detect format, wordlist mode
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt

# With rules
john --wordlist=rockyou.txt --rules=Jumbo hashes.txt

# Force a format
john --format=nt --wordlist=rockyou.txt ntlm.txt     # NTLM
john --format=sha512crypt --wordlist=rockyou.txt shadow.txt

# Show cracked
john --show hashes.txt
john --show --format=nt ntlm.txt

# Incremental (pure brute force, last resort)
john --incremental hashes.txt
```

### The `*2john` family — convert files to crackable hashes
> [!abstract] Huge for OSCP — turns protected files into john hashes
> ```bash
> ssh2john id_rsa > ssh.hash          # encrypted SSH private key
> zip2john secret.zip > zip.hash
> rar2john secret.rar > rar.hash
> office2john doc.docx > office.hash   # Word/Excel/PPT
> pdf2john file.pdf > pdf.hash
> keepass2john db.kdbx > keepass.hash
> gpg2john file.gpg > gpg.hash
> ```
> Then: `john --wordlist=rockyou.txt ssh.hash`
> Full workflow → [[06 - SSH Keys and Protected Files]]

### unshadow (Linux shadow)
```bash
unshadow /etc/passwd /etc/shadow > unshadowed.txt
john --wordlist=rockyou.txt unshadowed.txt
```

## Hashcat vs John — which to use?

> [!tip] Rule of thumb
> - **Hashcat** → raw speed, GPU, masks/rules at scale, Net-NTLMv2/Kerberos. Preferred when you have a GPU.
> - **John** → best for the `*2john` conversions and odd formats; great on CPU-only boxes; auto-detects format.
> - Both read the same `rockyou.txt`. Learn both; the exam machine may only have one handy.

Next → turn cracked creds into access & lateral movement: [[05 - Windows Credentials and Hashes]] and [[99 - Password Attacks Playbook]].
