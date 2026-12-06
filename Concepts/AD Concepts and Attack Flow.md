---
tags: [oscp, active-directory, concepts, theory]
aliases: [AD Concepts, AD Big Picture, AD Attack Flow, What is Active Directory]
---

# :LiNetwork: AD Concepts And Attack Flow

Back to [[00 - Concepts MOC]]

The mental model: what Active Directory is, why it exists, and what you are actually doing from a given login to owning the whole domain. The commands live in the [[00 - AD Playbook (Assumed Breach)]] and its action notes.

## :LiBuilding: What Active Directory Is

A company with thousands of users and machines cannot store accounts on each machine separately. **Active Directory is Microsoft's central database of every user, computer, group, and permission on the network.** You log in once with your domain account and it works on every machine you are allowed to use.

The server holding this database and answering "is this login valid?" is the **Domain Controller (DC)**. There can be several, but they all sync the same database.

> [!important] The sentence the whole AD set rests on
> The DC holds every account and every password hash in the domain. **Own the DC and you own everything.** Your job is to turn one low-priv login into Domain Admin, then read the DC's database.

## :LiBookA: The Vocabulary

- **Domain** - one management boundary with its own database (e.g. `corp.local`)
- **Domain Controller (DC)** - the server running AD; holds `NTDS.dit`, runs Kerberos and LDAP
- **Forest** - one or more domains that trust each other; the true security boundary
- **OU** - a folder for objects, used to target GPOs
- **GPO** - settings/scripts pushed to users and computers; a writable one means code execution
- **Object** - a user, computer, group, or GPO in the database
- **SID** - the unique ID of a principal; Windows checks permissions by SID, not name
- **RID** - the last chunk of a SID; well-known RIDs are fixed (500 = Administrator, 512 = Domain Admins)
- **Group** - how privilege flows; membership grants rights in bulk
- **ACL / ACE** - the "who can do what" list on every object; a misconfigured ACE is a BloodHound edge
- **SPN** - a label marking an account as running a service; makes it Kerberoastable
- **NT hash** - the stored form of a password; the hash *is* the credential ([[NTLM Authentication]])
- **TGT / TGS** - Kerberos tickets ([[Kerberos Authentication]])
- **krbtgt** - the account whose key signs every TGT; its hash forges Golden Tickets

## :LiBug: Why AD Is Attackable (Three Root Causes)

- **Credential reuse** - the same password works somewhere it should not. The exam's central theme; try every credential everywhere. #important
- **Misconfigured permissions (ACLs)** - an over-granted right lets you reset a password, join a group, or get replication rights. These chain together; BloodHound finds the chain. #important
- **Protocol design** - Kerberos and NTLM leak crackable material by design (any user can request a service ticket, pre-auth can be off). Not bugs you patch, behaviours you abuse. #important

> [!tip] The mindset this produces
> When stuck, you are rarely missing an exploit. You are missing a credential you already have but have not tried in the right place, or a permission you have not noticed. Enumerate more and re-try what you own.

## :LiLockKeyhole: How Authentication Works (60 Seconds)

- **NTLM** - the server sends a challenge; the client proves it knows the password by using the **NT hash**. The plaintext is never sent and often not needed, which is why **pass-the-hash** works. Detail: [[NTLM Authentication]].
- **Kerberos** - you prove yourself to the DC once and get a **TGT**, then trade it for per-service tickets (**TGS**). Tickets are encrypted with the target account's key, which is the seam roasting abuses. Detail: [[Kerberos Authentication]].

Kerberos ties identity to **hostnames, not IPs**, and uses **timestamps**, so its attacks fail on a bare IP or with clock skew. Add names to `/etc/hosts` and sync your clock to the DC.

## :LiRoute: The Overall Flow (Given Creds To The DC)

1. **Orient** - find the DC (ports 88 + 389 + 445 + 53) and name it in `/etc/hosts`
2. **Enumerate** with your creds - users, groups, shares, policy ([[01 - AD Enumeration]])
3. **Map** with BloodHound - the shortest path to Domain Admin ([[06 - BloodHound]])
4. **Harvest** more creds - Kerberoast, AS-REP roast, spray, loot ([[02 - Credential Access]])
5. **Sweep** every cred against every host - find where you are admin
6. **Land and loot** a new host - dump its logged-in users' creds, feed them back
7. **Escalate** along the path - abuse an ACL edge if needed ([[03 - Privilege Escalation]])
8. **Take the domain** - DCSync, then log into the DC ([[05 - Domain Dominance]])

> [!abstract] The shape in one breath
> Find the DC, enumerate with your creds, let BloodHound draw the path, roast and spray for more creds, sweep every cred against every host, land on a box and dump its cached creds, repeat until a cred is Domain Admin, then DCSync the DC.

## :LiRefreshCw: The Loop That Generates All Of It

1. I hold a credential
2. Enumerate with it
3. Harvest more creds (roast, spray, loot)
4. Sweep every cred against every host
5. Admin somewhere new? Land, loot, back to step 1
6. Domain Admin or DCSync rights? Take the DC. Else loop.

Each new credential re-opens every earlier step. If a branch is dry, take another - never grind one technique for an hour.

## :LiCrown: Where Privilege Lives (What "Owning" Means)

Any one of these ends the game:

- Membership in **Domain Admins / Enterprise Admins / Administrators**
- **Local admin on the DC** (dump `NTDS.dit`)
- **DCSync rights** (replication) - just this one permission
- The **krbtgt** hash (Golden Ticket - usually persistence, not the way in)

## :LiInfo: Scoring Reality

The AD set is 3 machines (10 + 10 + 20 points). **Partial credit applies**, so popping even one client scores - getting stuck before the DC is not a zero. Screenshot every flag with `whoami` and `ipconfig` visible.

## :LiRepeat: Next

- Start attacking: [[00 - AD Playbook (Assumed Breach)]]
- The protocols: [[NTLM Authentication]], [[Kerberos Authentication]]
- Groups and ACL edges: [[AD Objects, Groups and Trusts]]
