---
tags: [oscp, services, nmap, scanning]
aliases: [Nmap, Port Scanning, Initial Scanning]
---

# :LiMap: Nmap & Initial Scanning

Back to [[00 - Service Enumeration MOC]]

Every box starts here: find the open ports and what's running on them. **Thorough scanning early saves hours later.**

## :LiListOrdered: The OSCP scanning sequence

### 1. Fast All-ports Scan

Scan all 65535 ports to see which services are open first

```bash
nmap -p- --min-rate 1000 -T4 $TARGET -oN nmap/allports.txt
```

### 2. Aggressive Scan on Active Services

```bash
:: take the open ports from step 1, e.g. 21,22,80,445
nmap -p 21,22,80,445 -sV -sC -oN nmap/services.txt $TARGET
```

- `-sV` → version detection (**critical** — versions drive exploits)
- `-sC` → default NSE scripts (safe enum)
- `-oN` / `-oA` → save output (always save!)

### 3. UDP Scan

```bash
nmap -sU --top-ports 100 -oN nmap/udp.txt <TARGET>
```

Common UDP services of interest: 
- 53 (DNS)
- 69 (TFTP)
- 161 (SNMP)
- 123 (NTP)
- 500 (IKE)
### 4. Targeted Deep Scans

```bash
:: Vuln scripts
nmap -p <ports> --script "vuln" <TARGET>

:: SMB (445)
nmap -p445 --script smb-vuln-ms17-010 <IP>

:: FTP (21)
nmap -p21 --script ftp-vuln* <IP>

:: HTTP (80,443,8080)
nmap -p80,443,8080 --script http-vuln* <IP>

:: SSL/TLS (443)
nmap -p443 --script ssl-enum-ciphers <IP>

:: RDP (3389)
nmap -p3389 --script rdp-vuln-ms12-020 <IP>

:: VNC (5900)
nmap -p5900 --script realvnc-auth-bypass <IP>
```

## :LiClipboardList: Ports and Services Table

| Port | Service | Note |
|------|---------|------|
| 21 | FTP | [[FTP (21)]] |
| 22 | SSH | [[SSH (22)]] |
| 25 | SMTP | [[SMTP (25)]] |
| 53 | DNS | [[DNS (53)]] |
| 80/443 | HTTP(S) | [[HTTP and HTTPS (80-443)]] |
| 88 | Kerberos | **AD!** [[Kerberos (88)]] |
| 110/143 | POP3/IMAP | [[POP3 and IMAP (110-143)]] |
| 111/2049 | RPC/NFS | [[NFS (2049)]] |
| 135/139/445 | MSRPC/NetBIOS/SMB | [[SMB (139-445)]] |
| 161 | SNMP (UDP) | [[SNMP (161)]] |
| 389/636/3268 | LDAP | **AD!** [[LDAP and Active Directory (389-636)]] |
| 1433 | MSSQL | [[Databases (MySQL MSSQL PostgreSQL Oracle)]] |
| 1521 | Oracle | [[Databases (MySQL MSSQL PostgreSQL Oracle)]] |
| 3306 | MySQL | [[Databases (MySQL MSSQL PostgreSQL Oracle)]] |
| 3389 | RDP | [[RDP (3389)]] |
| 5432 | PostgreSQL | [[Databases (MySQL MSSQL PostgreSQL Oracle)]] |
| 5985/5986 | WinRM | [[WinRM (5985-5986)]] |

> [!tip] Spotting a Windows **Domain Controller**: open **88 (Kerberos) + 389 (LDAP) + 445 (SMB) + 53 (DNS)** together = almost certainly a DC. Pivot to AD enumeration.

## :LiSettings: Tasklist After Scanning

> [!abstract] What to hit first
> 1. **Version-specific exploits** - `searchsploit` every versioned service.
> 2. **Web (80/443)** - usually the richest attack surface → [[HTTP and HTTPS (80-443)]].
> 3. **SMB (445)** - shares/null sessions → [[SMB (139-445)]].
> 4. **FTP (21)** - anonymous login → [[FTP (21)]].
> 5. **SNMP (161)** - community strings → [[SNMP (161)]].
> 6. Everything else, systematically.

## :LiSearch: Using Searchsploit

```bash
searchsploit <product> <version>

:: View an exploit
searchsploit -x <path>

:: Copy exploit to current working directory
searchsploit -m <path>

:: Update database
searchsploit --update
```

## :LiTriangleAlert: Common Pitfalls

> [!bug] "Nothing's open" / filtered
> - Host may drop pings → add `-Pn` (skip host discovery).
> - Slow network → lower `--min-rate`, or scan in smaller port ranges.
> - Try `-sT` (full connect) if `-sS` (SYN) behaves oddly without root.

> [!bug] Service detected but version unknown
> Add `--version-intensity 9`, or banner-grab manually: `nc <TARGET> <port>`, `curl -I`, or protocol-specific tools in the per-service notes.

## :LiLibrary: References

- Nmap NSE scripts: `https://nmap.org/nsedoc/`
- searchsploit / Exploit-DB: `https://www.exploit-db.com/searchsploit`
