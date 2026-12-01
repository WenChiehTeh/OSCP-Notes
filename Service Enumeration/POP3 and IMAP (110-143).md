---
tags: [oscp, services, pop3, imap]
aliases: [POP3, IMAP, Port 110, Port 143, Port 995, Port 993]
---

# :LiMailbox: POP3 & IMAP (110 / 143)

Back to [[00 - Service Enumeration MOC]]

Mail retrieval protocols. POP3 **110** (995 TLS), IMAP **143** (993 TLS). OSCP value: **read a user's mailbox once you have their creds** — mailboxes often contain passwords, onboarding info, and hints.

## :LiSearch: Enumerate
```bash
nmap -p110,143,993,995 -sV -sC <TARGET>

nmap -p110 --script pop3-capabilities,pop3-ntlm-info <TARGET>

nmap -p143 --script imap-capabilities,imap-ntlm-info <TARGET>
```
`*-ntlm-info` can leak the hostname/domain.

## :LiPlug: Connect / read mail (POP3)
```bash
nc -nv <TARGET> 110

:: or TLS:
openssl s_client -connect <TARGET>:995 -quiet
```
POP3 commands:
```
USER bob

PASS secret123

:: list messages
LIST

:: read message 1
RETR 1

:: headers of message 1
TOP 1 0

:: delete
DELE 1

QUIT
```

## :LiPlug: Connect / read mail (IMAP)
```bash
nc -nv <TARGET> 143

openssl s_client -connect <TARGET>:993 -quiet
```
IMAP commands (each line tagged, e.g. `a`):
```
a LOGIN bob secret123

a LIST "" "*"

a SELECT INBOX

a FETCH 1 BODY[]

a LOGOUT
```

## :LiKey: Credentials
Use **looted creds** (reuse) to log in. Brute only with a valid user + low lockout risk:
```bash
hydra -l bob -P rockyou.txt pop3://<TARGET>

hydra -l bob -P rockyou.txt imap://<TARGET>
```

## :LiTarget: What to look for
- Passwords / temp credentials in email bodies.
- Account provisioning / "your new password is…" messages.
- Internal hostnames, usernames, process hints.

## :LiTriangleAlert: Common errors & fixes

> [!bug] `-ERR` on login / commands rejected
> POP3 needs `USER` then `PASS` in order. IMAP needs a **tag** before each command (`a LOGIN ...`). Plaintext may be disabled → use the TLS port with `openssl s_client`.

> [!bug] Connection drops after a few tries
> Rate limiting. Slow down; reuse creds instead of brute.

## :LiWrench: Tools
`nc`, `openssl s_client`, `hydra`, `nmap` NSE, Thunderbird/`mutt` (GUI/TUI reading).

## :LiRepeat: Next
Creds/info from mail → reuse across services + [[00 - Password Attacks MOC|Password Attacks]].
