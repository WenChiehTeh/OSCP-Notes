---
tags: [oscp, services, dns]
aliases: [DNS, Port 53, Zone Transfer]
---

# :LiGlobe: DNS (53)

Back to [[00 - Service Enumeration MOC]]

Domain Name System. OSCP value: **zone transfers** (dump all records at once), subdomain/hostname discovery, and identifying the domain/DC. TCP 53 (zone transfer) + UDP 53 (queries).

## :LiSearch: Enumerate
```bash
nmap -p53 -sV -sC <TARGET>

nmap -p53 --script dns-nsid,dns-recursion <TARGET>
```

## :LiRepeat: Zone transfer (AXFR) — the big win
If the server allows AXFR, you get **every DNS record** (all hosts/subdomains).
```bash
:: find the nameserver / try transfer
dig axfr @<TARGET> <domain.local>

dig ns <domain.local> @<TARGET>

host -l <domain.local> <TARGET>

:: alternative tools
fierce --domain <domain.local>

dnsrecon -d <domain.local> -t axfr -n <TARGET>
```
> [!tip] On an internal/AD network, AXFR against the DC can reveal every host in the domain — a map of your targets.

## :LiSearch: Basic lookups
```bash
:: A record
dig @<TARGET> <domain.local>

dig @<TARGET> <domain.local> ANY

:: reverse (PTR)
dig -x <IP> @<TARGET>

nslookup
> server <TARGET>
> <domain.local>
```

## :LiSprout: Subdomain / hostname brute (when AXFR blocked)
```bash
dnsrecon -d <domain.local> -D /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t brt

gobuster dns -d <domain.local> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

:: vhost-style
ffuf -w subdomains.txt -u http://FUZZ.<domain.local>
```

## :LiCompass: Add discovered names to /etc/hosts
```bash
:: AD/web vhosts resolve by name — map them so your tools work
echo "<TARGET_IP> domain.local dc01.domain.local www.domain.local" | sudo tee -a /etc/hosts
```

## :LiTriangleAlert: Common errors & fixes

> [!bug] `Transfer failed` / `connection timed out; no servers could be reached`
> AXFR is usually disabled. Fall back to subdomain brute forcing. Make sure you query the **correct nameserver** (`dig ns` first) and use TCP.

> [!bug] You don't know the domain name to transfer
> Get it from: nmap `-sC` output, SMB (`nxc smb <IP>` shows domain), LDAP, or the DHCP/host naming. Then `dig axfr @<TARGET> <that-domain>`.

> [!bug] Names won't resolve for your other tools
> AD tooling needs name resolution — add entries to `/etc/hosts` (above) or point `/etc/resolv.conf` at the target DNS.

## :LiWrench: Tools
`dig`, `host`, `nslookup`, `dnsrecon`, `fierce`, `dnsenum`, `gobuster dns`, `nmap` NSE.

## :LiRepeat: Next
Hostnames → more targets to scan. Domain confirmed as AD → [[LDAP and Active Directory (389-636)]], [[Kerberos (88)]], [[SMB (139-445)]].
