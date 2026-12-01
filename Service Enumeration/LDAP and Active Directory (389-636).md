---
tags: [oscp, services, ldap, active-directory]
aliases: [LDAP, Active Directory, Port 389, Port 636, Port 3268, AD enumeration]
---

# :LiBuilding: LDAP & Active Directory (389 / 636 / 3268)

Back to [[00 - Service Enumeration MOC]]

LDAP (**389**, **636** LDAPS, **3268** Global Catalog) is how you read the AD directory: users, groups, computers, descriptions, and attack paths. Open 389 + 88 + 445 = **Domain Controller**.

> [!info] Resolvable names first
> `/etc/hosts`: `<DC_IP> domain.local dc01.domain.local`. Many tools want the FQDN.

## :LiSearch: Enumerate (unauthenticated where allowed)
```bash
nmap -p389 -sV -sC <TARGET>

nmap -p389 --script "ldap-rootdse,ldap-search" <TARGET>

:: rootDSE often leaks the naming context / domain without creds
ldapsearch -x -H ldap://<TARGET> -s base namingcontexts

ldapsearch -x -H ldap://<TARGET> -b "DC=domain,DC=local"
```

## :LiKey: Authenticated enumeration (any valid creds)
```bash
:: netexec — fast structured pulls
nxc ldap <TARGET> -u user -p pass --users

nxc ldap <TARGET> -u user -p pass --groups

nxc ldap <TARGET> -u user -p pass --password-not-required

:: user descriptions → passwords hide here!
nxc ldap <TARGET> -u user -p pass -M get-desc-users

:: protected/admin users
nxc ldap <TARGET> -u user -p pass --admin-count

:: ldapsearch for everything
ldapsearch -x -H ldap://<TARGET> -D 'user@domain.local' -w 'pass' -b "DC=domain,DC=local" "(objectClass=user)" sAMAccountName description
```

## :LiGlobe: BloodHound (map attack paths)
```bash
:: collect remotely with the python ingestor
bloodhound-python -u user -p pass -d domain.local -ns <DC_IP> -c all

:: or the nxc module
nxc ldap <TARGET> -u user -p pass --bloodhound --collection All --dns-server <DC_IP>
```
Import the JSON/zip into the BloodHound GUI → find paths to Domain Admin (Kerberoastable users, ACL abuses, admin-of relationships).

## :LiAppWindow: windapsearch / enum4linux-ng
```bash
:: users
windapsearch -d domain.local --dc-ip <DC_IP> -u user@domain.local -p pass -U

:: groups
windapsearch -d domain.local --dc-ip <DC_IP> -u user@domain.local -p pass -G

enum4linux-ng -A <TARGET>
```

## :LiTarget: What to look for
- **User list** → spraying, roasting ([[Kerberos (88)]]).
- **Descriptions / notes** fields → plaintext passwords (classic).
- **`password-not-required`** / `PASSWD_NOTREQD` accounts.
- **Kerberoastable** (SPN) and **AS-REP roastable** users → [[Kerberos (88)]].
- **Group memberships / ACLs** (BloodHound) → privilege paths.

## :LiTriangleAlert: Common errors & fixes

> [!bug] `ldapsearch` → `Operations error` / "In order to perform this operation a successful bind must be completed"
> Anonymous bind is disabled. Supply creds with `-D 'user@domain.local' -w pass`. Get a first cred from another service.

> [!bug] Wrong base DN
> Derive it from the domain: `domain.local` → `DC=domain,DC=local`. Or read `namingcontexts` from rootDSE (above).

> [!bug] `bloodhound-python` fails to resolve / connect
> Use `-ns <DC_IP>` to force the nameserver and ensure `/etc/hosts` has the DC FQDN. Clock skew can also break it (`ntpdate <DC>`).

> [!bug] LDAPS (636) certificate errors
> Use `ldap://` (389) for enumeration, or add `-H ldaps://` with cert checks disabled in the tool. 389 is usually enough for OSCP.

## :LiWrench: Tools
`nxc ldap` (primary), `ldapsearch`, `windapsearch`, `bloodhound-python` + BloodHound GUI, `enum4linux-ng`, `nmap` ldap scripts.

## :LiRepeat: Next
Users → [[Kerberos (88)]] roasting + spraying. Descriptions → creds → reuse. BloodHound path → targeted privilege escalation across the domain.
