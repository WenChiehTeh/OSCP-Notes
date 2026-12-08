---
tags: [oscp, active-directory, playbook, methodology]
aliases: [AD Playbook, Assumed Breach, AD Mindmap, AD Decision Tree]
---

# :LiWorkflow: AD Playbook (Assumed Breach)

The decision-tree for the OSCP AD set. You start with **one low-privilege domain credential** and work your way to **Domain Admin** across 3 machines. This note is the "what to do and when"; the step-by-step commands live in the linked notes.

## :LiLibrary: Notes in This Folder

| Note | Use It For |
| --- | --- |
| [[01 - AD Enumeration]] | What to run with a credential, and what to look for |
| [[02 - Credential Access]] | Roasting, spraying, looting - turning access into more creds |
| [[03 - Privilege Escalation]] | Abusing BloodHound ACL edges to control a better account |
| [[04 - Lateral Movement]] | Getting a shell, passing creds, pivoting to unreachable hosts |
| [[05 - Domain Dominance]] | DCSync and owning the DC |
| [[06 - BloodHound]] | Collecting, importing, and reading the graph on the exam |
| [[07 - Persistence and Re-Access]] | Add an admin account, enable RDP/WinRM for easy re-entry |
| [[98 - Installing BloodHound]] | One-time BloodHound CE setup |

Concepts (the "why") live in the `Concepts` folder: [[AD Concepts and Attack Flow]], [[NTLM Authentication]], [[Kerberos Authentication]], [[AD Objects, Groups and Trusts]], [[BloodHound Explained]].

## :LiCompass: The One Rule

> [!abstract] The Loop
> Enumerate, grab a credential, then **re-enumerate as the new identity** and **sweep it against every host**. Repeat until one credential is Domain Admin. Every new credential re-opens the whole map - this is the single most important habit.

## :LiGitFork: The Decision Map

```mermaid
flowchart TD
    A["Given low-priv creds"] --> B["Validate + read password policy"]
    B --> C["Enumerate: users, groups, shares"]
    C --> I["BloodHound: mark owned, path to DA"]
    C --> J["Sweep creds vs ALL hosts"]

    C -->|"password in description/share"| E["New credential"]
    C -->|"account has SPN"| F["Kerberoast"]
    C -->|"pre-auth disabled"| G["AS-REP roast"]
    C -->|"readable custom share"| H["Loot: configs, GPP, ntds.dit"]

    F --> M["Crack offline"]
    G --> M
    M --> E
    H -->|"ntds.dit + SYSTEM"| N["secretsdump = all hashes"]
    I -->|"ACL edge from owned"| O["Abuse edge"]
    O --> E
    J -->|"(Pwn3d!)"| K["Shell + dump SAM/LSASS"]
    K --> E

    E --> L["RE-ENUMERATE as new identity"]
    L --> Q{"Domain Admin / DCSync rights?"}
    Q -->|"No"| C
    Q -->|"Yes"| P["DCSync + PtH the DC"]
    N --> P
    P --> Z["Grab proof.txt on all 3 hosts"]
```

## :LiRocket: Step 0 - Setup

```bash
:: Set your target vars once
export DC=10.10.x.x

export DOMAIN=corp.local

export USER=given.user

export PASS='GivenPass123'

:: Find the hosts, identify the DC (88 + 389 + 445)
nmap -p- --min-rate 2000 10.10.x.0/24 -oN allports.txt

:: Names into /etc/hosts (Kerberos needs names, not IPs)
:: <ip>  corp.local  DC01.corp.local  DC01

:: Two files you keep filling as you go
touch users.txt targets.txt
```

## :LiSearch: Step 1 - First Plays

Run these in order with the given creds. Each line's result tells you where to go next (see the matrix below). Full detail: [[01 - AD Enumeration]].

```bash
:: Validate the cred
nxc smb $DC -u $USER -p "$PASS"

:: Lockout policy BEFORE spraying - None means spray freely
nxc smb $DC -u $USER -p "$PASS" --pass-pol

:: Users (read descriptions!) + groups + shares
nxc smb $DC -u $USER -p "$PASS" --users

nxc ldap $DC -u $USER -p "$PASS" --groups

nxc smb $DC -u $USER -p "$PASS" --shares

:: Is this cred admin anywhere? (Pwn3d!) means yes
nxc smb targets.txt -u $USER -p "$PASS" --continue-on-success
```

Then collect the graph: [[06 - BloodHound]].

## :LiListChecks: Indicators And Next Actions

| If You See / Get | Do This Next | Detail |
| --- | --- | --- |
| Password in a user **description** | Validate it, re-enumerate as that user | [[01 - AD Enumeration]] |
| Account with an **SPN** | Kerberoast, crack offline | [[02 - Credential Access]] |
| User with **pre-auth disabled** | AS-REP roast, crack offline | [[02 - Credential Access]] |
| **Readable custom share** | Loot: configs, backups, Groups.xml, ntds.dit | [[01 - AD Enumeration]] |
| **ntds.dit + SYSTEM** backup | secretsdump LOCAL for every domain hash | [[05 - Domain Dominance]] |
| **(Pwn3d!)** on a host | Shell in, dump SAM + LSASS | [[04 - Lateral Movement]] |
| **Lockout threshold = None** | Safe to password-spray a found password | [[02 - Credential Access]] |
| Any **new password or hash** | Re-sweep every host, re-run BloodHound | this note |
| BloodHound **ACL edge** from owned | Abuse the edge | [[03 - Privilege Escalation]] |
| Host reachable **only from a shell** | Pivot through that host | [[04 - Lateral Movement]] |
| **Domain Admin / DCSync rights** | DCSync, then PtH the DC | [[05 - Domain Dominance]] |

## :LiApple: Low-Hanging Fruit (Check These First)

- Read every user **description** for passwords and hints #important
- **AS-REP roast** - needs only a username list, no password required #important
- **GPP cpassword** in SYSVOL (Groups.xml) - instant decrypt
- **Readable custom shares** - configs, backups, keys, ntds.dit
- **Password reuse** - spray any found password at all users (if lockout is safe) #important
- **Cached creds** on any host you are admin on - dump LSASS #important

## :LiTriangleAlert: Stuck? Run This Checklist

- [ ] Did I try **every** credential against **every** host? (the #1 miss)
- [ ] Did I read **every user description** and check **every readable share**?
- [ ] Did I **Kerberoast** and **AS-REP roast**?
- [ ] Did I run **BloodHound** with `-c all` and mark my user **owned**?
- [ ] Is it **clock skew**? `sudo ntpdate $DC` (breaks Kerberos silently)
- [ ] Am I using the **hostname** not the IP for Kerberos? (`/etc/hosts`)
- [ ] Do I need to **pivot** to reach the host at all?

## :LiRepeat: Next

- Start here: [[01 - AD Enumeration]]
- The "why" behind all of this: [[AD Concepts and Attack Flow]]
