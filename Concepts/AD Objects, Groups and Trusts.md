---
tags: [oscp, active-directory, concepts, theory, acl, trusts]
aliases: [AD Objects, Privileged Groups, SID RID, ACL Abuse, BloodHound Edges, Delegation, AD Trusts]
---

# :LiBoxes: AD Objects, Groups And Trusts

Back to [[00 - Concepts MOC]]

The building blocks named in every tool and BloodHound graph: objects, how privilege is assigned, why permissions become attack edges, and how domains connect. Abuse commands: [[03 - Privilege Escalation]].

## :LiBox: The Objects

- **User** - a person's account; has a hash, groups, and attributes (description, SPN, pre-auth flag)
- **Computer** - every domain-joined machine has an account ending in `$`; it is a principal too, with its own hash and permissions (matters for RBCD)
- **Group** - a container of principals you grant rights to in bulk; the main vehicle of privilege
- **GPO** - policy/scripts linked to OUs and domains
- **OU** - a folder for organising objects and targeting GPOs

> [!tip] The attacker's reframe
> Read every object as "a thing that might hold a credential, a permission, or a path" - not as IT inventory.

## :LiFingerprint: SIDs, RIDs And Well-Known IDs

Windows tracks identity by **SID** (e.g. `S-1-5-21-...-512`). The last number is the **RID**.

| RID | Principal | Why You Care |
| --- | --- | --- |
| 500 | Administrator | Keys to the kingdom |
| 502 | krbtgt | Its key signs every TGT (Golden Ticket) |
| 512 | Domain Admins | Full control of the domain |
| 513 | Domain Users | Every user - your start |
| 519 | Enterprise Admins | Full control of the whole forest |

Normal accounts start at RID 1000 and are sequential, so **RID cycling** can enumerate users even on a low session.

## :LiShieldHalf: Privileged Groups

> [!warning] Tier 1 - domain/forest ownership
> **Domain Admins**, **Enterprise Admins** (forest-wide), built-in **Administrators**, **Schema Admins**.

> [!warning] Tier 2 - "not DA, but one step away"
> - **Account Operators** - modify most accounts/groups
> - **Backup Operators** - read any file, including the registry hives / `NTDS.dit` #important
> - **Server Operators** - manage services on DCs (run code as SYSTEM)
> - **DnsAdmins** - historically load a malicious DLL into the DNS service on the DC
> - **Remote Management Users** - not privileged, but gives a WinRM shell on that host

**Protected Users** is a *defensive* group - members resist PtH and delegation. Recognise it so you do not waste time.

## :LiNetwork: ACLs - Why Permissions Become Edges

Every object has a **DACL** (a list of **ACEs**: "who can do what"). An over-granted ACE is a step, and this is exactly what **BloodHound edges** represent.

| Edge | Plain Meaning | How You Abuse It |
| --- | --- | --- |
| **GenericAll** | Full control | Reset pw, add to group, set SPN then roast |
| **GenericWrite** | Write attributes | Set a fake SPN then Kerberoast |
| **ForceChangePassword** | Reset pw without the old one | Log in as that user |
| **AddMember** | Add to a group | Add yourself to a privileged group |
| **WriteDACL** | Rewrite the permission list | Grant yourself GenericAll or DCSync |
| **WriteOwner** | Become owner | Then rewrite the DACL |
| **GenericAll on a computer** | Control the machine account | RBCD or Shadow Credentials |

> [!important] The chain is the game
> Example: ForceChangePassword over Bob, Bob is in Backup Operators, Backup Operators can read `NTDS.dit`. No exploit - three permissions chained. BloodHound finds these; you walk them.

## :LiFileCog: GPOs And GPP

- **GPO abuse** - if you can edit a GPO, you push a script/scheduled task that runs as SYSTEM on every affected machine
- **GPP cpassword** - old Group Policy Preferences stored a local password in SYSVOL's Groups.xml, encrypted with a key Microsoft **published**. Anyone can decrypt it. Always check SYSVOL. #important

## :LiTag: SPNs - The Link To Kerberoasting

A **Service Principal Name** marks an account as running a service. **Any account with an SPN is Kerberoastable.** If you have GenericWrite over a user, set an SPN on them yourself (targeted Kerberoast). Detail: [[Kerberos Authentication]].

## :LiUserCog: Delegation (Recognise The Three Kinds)

- **Unconstrained** - the server can impersonate a user to anything; capture a DA's TGT if you can make them authenticate to it
- **Constrained** - impersonate to specific services only
- **Resource-Based (RBCD)** - the target resource decides who may delegate to it; if you have write over a computer object you configure RBCD to impersonate an admin onto it (the common "GenericAll on a computer" payoff)

## :LiGitMerge: Domains, Forests And Trusts

- A **domain** is one boundary; a **forest** is one or more domains sharing a schema - the real security boundary
- A **trust** lets one domain's principals authenticate in another; has **direction** and **transitivity**
- Parent-child trusts inside a forest are two-way and transitive, which is why owning a child domain can lead to the forest root
- For OSCP you mostly work a single domain - know the words so a multi-domain lab does not confuse you

## :LiRepeat: Next

- Abuse these edges: [[03 - Privilege Escalation]]
- How BloodHound draws them: [[BloodHound Explained]]
