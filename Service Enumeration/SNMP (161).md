---
tags: [oscp, services, snmp]
aliases: [SNMP, Port 161, snmpwalk]
---

# :LiSatelliteDish: SNMP (161/UDP)

Back to [[00 - Service Enumeration MOC]]

Simple Network Management Protocol — **UDP 161**. Frequently overlooked (it's UDP!) but a goldmine: with a valid **community string** (often `public`) you can read processes, users, installed software, network info, and sometimes **passwords in process arguments**.

## :LiSearch: Find community strings

```bash
:: version/community discovery
nmap -sU -p161 --script snmp-info $TARGET

:: brute community strings
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt $TARGET

:: default strings to try: public, private, community, manager
```

## :LiFootprints: snmpwalk — pull everything

```bash
:: v2c with community 'public'
snmpwalk -v2c -c public $TARGET

:: specific useful OIDs:

:: Windows users
snmpwalk -v2c -c public $TARGET 1.3.6.1.4.1.77.1.2.25

:: running processes
snmpwalk -v2c -c public $TARGET 1.3.6.1.2.1.25.4.2.1.2

:: process paths
snmpwalk -v2c -c public $TARGET 1.3.6.1.2.1.25.4.2.1.4

:: installed software
snmpwalk -v2c -c public $TARGET 1.3.6.1.2.1.25.6.3.1.2

:: TCP local ports
snmpwalk -v2c -c public $TARGET 1.3.6.1.2.1.6.13.1.3

:: system processes
snmpwalk -v2c -c public $TARGET 1.3.6.1.2.1.25.1.6.0
```

Faster bulk walk:

```bash
snmpbulkwalk -v2c -c public <TARGET>
```

## :LiMedal: snmp-check

```bash
snmp-check $TARGET -c public
```
> [!important] Gives a nicely formatted dump: users, processes, software, network, devices.

## :LiTarget: Valuable Information

- **Usernames:** feed to brute/spray/Kerberos.
- **Process arguments:** passwords passed on command lines (e.g. `mysql -u root -pPASSWORD`).
- **Installed software + versions:** Known exploits and vulnerabilities.
- **Listening ports:** Internal services to pivot to.
- **Network interfaces / routes:** Pivot targets.

## :LiTriangleAlert: Common errors & fixes

> [!bug] `Timeout: No Response from <TARGET>`
> - It's **UDP** — easy to miss. Confirm with `nmap -sU -p161`.
> - Wrong community string. Brute with `onesixtyone`. Try `public`, `private`.
> - Wrong version — try `-v1` and `-v2c`. (`-v3` needs user auth, different flow.)

> [!bug] snmpwalk returns only one line / minimal data
> You have the right community but limited view, or need a specific OID. Try `snmp-check` or `snmpbulkwalk`, and query the OIDs above directly.

> [!bug] onesixtyone finds nothing
> SNMP may be filtered or on a non-default port. Re-scan UDP broadly (`nmap -sU --top-ports 100`).

## :LiWrench: Tools

`snmpwalk`, `snmpbulkwalk`, `snmp-check`, `onesixtyone`, `nmap -sU` NSE, `braa` (fast OID brute).

## :LiRepeat: Next

- Usernames/passwords, refer to [[00 - Password Attacks MOC|Password Attacks]].
- Software versions `searchsploit`.
- Internal ports to pivot.
