---
tags: [oscp, password-attacks, fundamentals, hashing]
aliases: [Hashing, Hash Identification]
---

# 🧱 Password Cracking Fundamentals

Back to [[00 - Password Attacks MOC]]

## Encryption vs Hashing vs Encoding

> [!abstract] Know the difference — it decides your attack
> | Type | Reversible? | Attack |
> |------|-------------|--------|
> | **Encoding** (Base64, hex, URL) | Yes, trivially | Just decode it |
> | **Encryption** (AES, RSA) | Yes, *with the key* | Find/crack the key |
> | **Hashing** (MD5, SHA, NTLM, bcrypt) | No (one-way) | Brute force / dictionary + compare |

- A **hash** is a one-way function: same input → same output, cannot be reversed.
- "Cracking" a hash = guessing inputs, hashing each guess, comparing to the target. You never *reverse* it.
- **Salt** = random value added before hashing so identical passwords produce different hashes. Defeats precomputed (rainbow) tables; you must crack each salted hash individually.

## How offline cracking actually works

```
guess ("password123")
  → apply same hash algo (+ salt if present)
  → compare to captured hash
  → match? → plaintext found
```

Two input sources for guesses:
- **Dictionary / wordlist** attack — try words from a list. Fast, catches human passwords. → [[02 - Wordlists and Rules]]
- **Brute force / mask** attack — try every combination in a keyspace. Slow, only viable for short/known-pattern passwords. → [[04 - Cracking with Hashcat and John]]

## Identifying a hash

Before cracking you **must** know the algorithm (it sets the hashcat `-m` / john `--format`).

> [!tip] Identification tools
> ```bash
> hashid '<hash>'
> hash-identifier            # interactive
> nth --text '<hash>'        # name-that-hash, gives hashcat/john modes directly
> ```
> `name-that-hash` (`nth`) is the best — it prints the likely hashcat mode numbers.

### Quick visual reference

| Looks like | Likely type | hashcat `-m` |
|------------|-------------|--------------|
| 32 hex chars | MD5 **or** NTLM | 0 / 1000 |
| 40 hex chars | SHA1 | 100 |
| 64 hex chars | SHA-256 | 1400 |
| `$1$...` | md5crypt | 500 |
| `$6$...` | sha512crypt (Linux `/etc/shadow`) | 1800 |
| `$2a$/$2b$/$2y$...` | bcrypt | 3200 |
| `user::DOMAIN:...:...:...` | Net-NTLMv2 | 5600 |
| `$krb5tgs$...` | Kerberos TGS-REP | 13100 |
| `aad3b435...:...` (two colons) | NTLM (from SAM dump) | 1000 |

> [!warning] MD5 vs NTLM ambiguity
> Both are 32 hex chars. Context decides: pulled from a **Windows SAM / secretsdump** → NTLM (`-m 1000`). From a **web app DB** → probably MD5 (`-m 0`). If unsure, try both.

## Linux `/etc/shadow`

Format: `username:$id$salt$hash:...`
- `$1$` md5crypt · `$5$` sha256crypt · `$6$` sha512crypt · `$y$` yescrypt
- To crack: combine `passwd` + `shadow` with **`unshadow`**, then feed to john:
```bash
unshadow /etc/passwd /etc/shadow > unshadowed.txt
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

## Where you find hashes/passwords on the exam

- Linux: `/etc/shadow` (need root), config files, `.bash_history`, DB dumps, backups
- Windows: SAM + SYSTEM hives, LSASS, `secretsdump`, LSA secrets, GPP `cpassword`
- Web: SQL injection dumps, `config.php`, `web.config`, `.env`, `wp-config.php`
- Anywhere: password-protected ZIP/PDF/Office, KeePass `.kdbx`, SSH private keys → [[06 - SSH Keys and Protected Files]]

Next: pick your guesses → [[02 - Wordlists and Rules]], then crack → [[04 - Cracking with Hashcat and John]].
