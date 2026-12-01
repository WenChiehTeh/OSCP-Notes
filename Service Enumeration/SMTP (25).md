---
tags: [oscp, services, smtp]
aliases: [SMTP, Port 25, SMTP enumeration]
---

# :LiMail: SMTP (25)

Back to [[00 - Service Enumeration MOC]]

Mail transfer. Main OSCP value: **username enumeration** (feeds other attacks) and occasionally **open relay** / version exploits. Ports 25, 465 (SMTPS), 587 (submission).

## :LiSearch: Enumerate
```bash
nmap -p25,465,587 -sV -sC <TARGET>

nmap -p25 --script smtp-commands,smtp-open-relay,smtp-enum-users <TARGET>
```

## :LiPlug: Banner grab / manual interaction
```bash
nc -nv <TARGET> 25

:: or
telnet <TARGET> 25
```
Then speak SMTP:
```
HELO x

:: lists supported commands
EHLO x

:: verify a user exists
VRFY root

VRFY bob

:: expand a mailing list
EXPN <list>

:: some servers reveal validity here
RCPT TO:<user>

QUIT
```
- `252`/`250` on `VRFY` → user likely exists; `550` → no such user.

## :LiUser: Username enumeration (the main use)
```bash
smtp-user-enum -M VRFY -U users.txt -t <TARGET>

smtp-user-enum -M RCPT -U users.txt -t <TARGET>

smtp-user-enum -M EXPN -U users.txt -t <TARGET>
```
> [!tip] Valid usernames → feed into SSH/FTP/SMB brute, Kerberos user-enum, password spraying. This is why SMTP matters even when you can't "exploit" it.

## :LiSend: Open relay (send mail as anyone)
```bash
nmap -p25 --script smtp-open-relay <TARGET>

:: manual test: MAIL FROM a foreign domain, RCPT TO a foreign domain — if accepted, it's an open relay
```
Useful for phishing in some labs; rarely the direct OSCP win.

## :LiBomb: Version exploits
```bash
:: e.g. Exim, Postfix, Haraka
searchsploit <mail software>

:: Exim has had several RCE CVEs — check the exact version.
```

## :LiTriangleAlert: Common errors & fixes

> [!bug] `VRFY` returns `252` for everything
> The server returns 252 ("cannot verify but will accept") regardless → VRFY is useless here. Switch to `RCPT TO` method (`smtp-user-enum -M RCPT`).

> [!bug] Connection closes immediately after commands
> Some servers rate-limit or require `EHLO` first. Always `EHLO x` before other verbs; slow down requests.

> [!bug] Enumeration gives huge false positives
> The server accepts all recipients. Cross-validate found users against another service before trusting them.

## :LiWrench: Tools
`nc`/`telnet`, `smtp-user-enum`, `nmap` NSE, `swaks` (send test mail), `searchsploit`.

## :LiRepeat: Next
Valid usernames → [[00 - Password Attacks MOC|Password Attacks]], [[Kerberos (88)]] user-enum, SSH/SMB brute. Version RCE → foothold.
