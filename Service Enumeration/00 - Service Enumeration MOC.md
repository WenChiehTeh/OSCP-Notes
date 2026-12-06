---
tags: [oscp, services, enumeration, moc]
aliases: [Service Enumeration Index, Services MOC, Ports MOC]
---

# :LiSatelliteDish: Service Enumeration Map of Content

Central index for enumerating and attacking network services on the OSCP. **Enumeration is where most of the exam is won** - the more thorough you are here, the fewer "stuck" moments later.

## :LiLibrary: Notes in this folder

| Note                                          | Port(s)             | Focus                                               |
| --------------------------------------------- | ------------------- | --------------------------------------------------- |
| [[01 - Nmap and Initial Scanning]]            | -                   | Find what's running, in what order to scan          |
| [[02 - netexec (nxc) Cheatsheet]]             | -                   | The multi-protocol swiss-army tool (SMB/WinRM/etc.) |
| [[FTP (21)]]                                  | 21                  | Anonymous login, file up/down, exploits             |
| [[SSH (22)]]                                  | 22                  | Enumeration, auth, key reuse, tunneling             |
| [[SMTP (25)]]                                 | 25                  | User enumeration, open relay                        |
| [[DNS (53)]]                                  | 53                  | Zone transfer, subdomain enum                       |
| [[HTTP and HTTPS (80-443)]]                   | 80/443              | Pointer to web enum (big topic)                     |
| [[Kerberos (88)]]                             | 88                  | User enum, AS-REP roast, Kerberoast                 |
| [[POP3 and IMAP (110-143)]]                   | 110/143             | Mail retrieval                                      |
| [[SNMP (161)]]                                | 161/udp             | Community strings, snmpwalk goldmine                |
| [[LDAP and Active Directory (389-636)]]       | 389/636/3268        | Domain enumeration                                  |
| [[SMB (139-445)]]                             | 139/445             | Shares, users, null sessions, exploits              |
| [[RDP (3389)]]                                | 3389                | Access, brute force, BlueKeep                       |
| [[WinRM (5985-5986)]]                         | 5985/5986           | Remote PowerShell with creds                        |
| [[Databases (MySQL MSSQL PostgreSQL Oracle)]] | 3306/1433/5432/1521 | DB access, command execution                        |
| [[NFS (2049)]]                                | 2049                | Exports, mounting, no_root_squash                   |

## :LiCompass: General methodology for ANY service

> [!abstract] The repeatable loop
> 1. **Identify** — nmap version scan (`-sV`) tells you the service + version.
> 2. **Search the version** — `searchsploit <service> <version>`, Google "`<service> <version>` exploit". A known-vuln version can be an instant win.
> 3. **Enumerate** — pull everything the service will give *unauthenticated* (anon login, null session, zone transfer, community strings, user lists).
> 4. **Credentials** — default creds, then any creds you've already looted (reuse!).
> 5. **Exploit / access** — log in, read files, run commands, or fire a known exploit.
> 6. **Loot** — grab creds, config, hashes, keys → feed back into other services and [[00 - Password Attacks MOC|Password Attacks]].

## :LiTarget: OSCP enumeration mindset

> [!tip] Rules that save you
> - **Enumerate every open port** — don't tunnel-vision on 80/443. The box's foothold is often on an "boring" port (FTP, SMB, SNMP).
> - **Version numbers matter** — always get `-sV`; a specific version → `searchsploit`.
> - **Reuse credentials everywhere** — a password from one service unlocks others.
> - **UDP too** — SNMP (161), DNS (53), TFTP (69), SNMP especially is often missed.
> - **Note everything** — every username, share, version, path goes in your notes for later.

## :LiRepeat: Where services connect
- Creds/hashes found → [[00 - Password Attacks MOC|Password Attacks]]
- Shell obtained → [[00 - Windows PrivEsc MOC|Windows PrivEsc]] / [[00 - Linux PrivEsc MOC|Linux PrivEsc]]
- AD services (Kerberos/LDAP/SMB) → domain attacks (see [[Kerberos (88)]], [[LDAP and Active Directory (389-636)]])
