---
tags:
  - oscp
  - active-directory
  - concepts
  - theory
  - acl
  - trusts
aliases:
  - AD Objects
  - Privileged Groups
  - SID RID
  - ACL Abuse
  - BloodHound Edges
  - Delegation
  - AD Trusts
created: 2026-12-03
---

# AD Objects, Groups, ACLs & Trusts

> [!abstract] What this covers
> The building blocks you'll see named in every tool and every BloodHound graph: **what the objects are, how privilege is assigned (groups, SIDs), why permissions (ACLs) become attack edges, what delegation is, and how trusts connect domains.** This is the "who can do what, and why that's exploitable" note.
> Big picture: [[AD Concepts and Attack Flow]]. The protocols: [[Kerberos Authentication]], [[NTLM Authentication]]. Commands: [[Active Directory Playbook]].

---

## 1. The objects

> [!note] What lives in the directory
> - **User** — a person's account. Has a password hash, group memberships, and attributes (description, SPN, flags like "pre-auth not required").
> - **Computer** — every domain-joined machine has its own account, named with a trailing `$` (e.g. `WS01$`). **A computer account is a principal too** — it has a password/hash and can hold permissions. This matters for delegation and RBCD.
> - **Group** — a container of principals you assign rights to collectively. The primary vehicle of privilege.
> - **GPO (Group Policy Object)** — policy/scripts linked to OUs/domains.
> - **OU** — a folder for organising objects and targeting GPOs.

> [!tip] The attacker's reframe
> Don't read these as "IT inventory." Read every object as **"a thing that might hold a credential, a permission, or a path."** A computer account, a service user, a group — each can be a step.

---

## 2. SIDs, RIDs and well-known IDs

Windows tracks identity and permissions by **SID**, not by name. A SID looks like `S-1-5-21-1004336348-1177238915-682003330-512`. The **domain** part is constant across the domain; the last number (the **RID**) identifies the specific principal.

> [!note] Well-known RIDs worth memorising
> | RID | Principal | Why you care |
> |---|---|---|
> | `500` | Built-in **Administrator** | The local/domain admin account; its hash is the keys to the kingdom. |
> | `501` | Guest | Usually disabled. |
> | `502` | **krbtgt** | Its key signs every TGT → Golden Ticket. See [[Kerberos Authentication]]. |
> | `512` | **Domain Admins** | Full control of the domain. |
> | `513` | Domain Users | Every user — your starting group. |
> | `516` | Domain Controllers | The DC computer accounts. |
> | `519` | **Enterprise Admins** | Full control of the whole **forest** (all domains). |
> | `520` | Group Policy Creator Owners | Can craft GPOs. |

> [!info] RID cycling
> Because RIDs are sequential from `1000` for normal accounts, you can sometimes enumerate every user by walking RIDs even with minimal access (`nxc ... --rid-brute`). Covered in [[AD Enumeration Methodology]].

---

## 3. Privileged groups — the ones that end games

Membership in any of these is effectively a win or a near-win. When you enumerate groups, these are the names you're hunting for — and the targets BloodHound paths toward.

> [!danger] Tier 1 — domain/forest ownership
> - **Domain Admins** (`512`) — full control of the domain. The usual goal.
> - **Enterprise Admins** (`519`) — full control of *every* domain in the forest.
> - **Administrators** (built-in) — admin on the DCs; practically equivalent to DA.
> - **Schema Admins** — can alter the forest schema; rare but total.

> [!warning] Tier 2 — "not DA, but trivially becomes DA"
> These look harmless to admins but hand you the domain:
> - **Account Operators** — can modify most non-protected accounts/groups → add yourself around.
> - **Backup Operators** — can read any file including the registry hives / `NTDS.dit` → dump all hashes.
> - **Server Operators** — can manage services on DCs → run code as SYSTEM on a DC.
> - **DnsAdmins** — historically could load a malicious DLL into the DNS service (runs on the DC as SYSTEM).
> - **Print Operators** — can load drivers / log on to DCs.
> - **Remote Management Users** — not privileged, but lets you get a **WinRM shell** (evil-winrm) on that host — your foothold mechanism.

> [!note] Protected Users & other defensive groups
> **Protected Users** is a *defensive* group — members get hardened Kerberos handling and can't use NTLM/delegation. If your target is in it, some attacks (PtH, delegation) won't work against them. Recognise it so you don't waste time.

---

## 4. ACLs — why permissions become attack edges

Every object carries a **DACL**: a list of **ACEs** (access control entries) saying which principals may do what to it. Most are benign. But admins fat-finger permissions, and a single over-granted ACE becomes a step. **This is exactly what BloodHound's arrows (edges) represent** — "principal A has permission X over object B."

> [!important] The mindset
> An ACL edge isn't "a bug." It's a **legitimate permission pointed at the wrong principal.** Your job is to recognise that a permission you hold over another object is a move toward Domain Admin — then chain enough of them together.

> [!example] The edges you'll actually see, and what each lets you do
> | Edge (permission) | Plain meaning | How you abuse it |
> |---|---|---|
> | **GenericAll** | Full control of the object | Do anything: reset its password, add it to a group, set an SPN then Kerberoast it. |
> | **GenericWrite / WriteProperty** | Write the object's attributes | Set a fake **SPN** on a user → Kerberoast them; or set logon script. |
> | **ForceChangePassword** | Reset the target's password without knowing the old one | Reset a privileged user's password and log in as them. |
> | **AddMember / WriteOwner on a group** | Add members / take ownership | Add **yourself** to a privileged group. |
> | **WriteDACL** | Rewrite the object's own permission list | Grant yourself **GenericAll**, or grant yourself **DCSync** on the domain. |
> | **WriteOwner** | Become the object's owner | Owner can rewrite the DACL → then grant yourself anything. |
> | **AllExtendedRights** | All "extended" rights incl. password reset & replication | On the *domain object* this includes **DCSync**. |
> | **GenericAll on a computer** | Control the machine account | **RBCD** or shadow-credentials takeover of that host. |

> [!tip] You don't memorise the commands — you recognise the edge
> In BloodHound, click any edge → **Help → Abuse Info** gives the exact commands for your situation. The skill is *reading the graph* and knowing "this arrow is a step." The quick-abuse commands are tabulated in [[Active Directory Playbook]] §10.

> [!danger] The ACL chain is the whole game sometimes
> A real path: *you have ForceChangePassword over Bob → Bob has AddMember on "Backup Operators" → Backup Operators can read NTDS.dit.* No exploit, no crack — just three permissions chained. BloodHound finds these; your job is to walk them.

---

## 5. GPOs and GPP — policy as an attack surface

> [!note] GPO abuse
> A **GPO** pushes settings/scripts to every object in the OUs it's linked to. If you can **edit a GPO** (an ACL edge), you can push a scheduled task or script that runs as SYSTEM on every affected machine — instant mass code execution. BloodHound shows GPO control edges too.

> [!danger] GPP cpassword — a classic freebie
> Old **Group Policy Preferences** could set local passwords, storing them in an XML file on the **SYSVOL** share (readable by every domain user) encrypted with a key **Microsoft published**. So the "encryption" is reversible by anyone.
> ```bash
> :: Find and decrypt any GPP cpassword left in SYSVOL (every domain user can read SYSVOL)
> nxc smb $DC_IP -u $USER -p $PASS -M gpp_password
> ```
> Always check SYSVOL. Finding a GPP password early can short-circuit the whole set.

---

## 6. SPNs — the link to Kerberoasting

A **Service Principal Name** is an attribute marking an account as running a service, e.g. `MSSQL/db01.corp.com`. It exists so Kerberos knows which account's key to encrypt a service ticket with.

> [!important] Why SPNs matter to you
> - **Any account with an SPN is Kerberoastable** (request its TGS, crack offline — see [[Kerberos Authentication]]).
> - If you hold **GenericWrite/GenericAll over a user**, you can **set an SPN on them yourself** ("targeted Kerberoasting") and then roast them — turning a write permission into a crackable hash.
> ```bash
> :: List accounts that have an SPN (your Kerberoast targets)
> impacket-GetUserSPNs $DOMAIN/$USER:$PASS -dc-ip $DC_IP
> ```

---

## 7. Delegation — when a service can act "as you" (concept)

Delegation lets a service impersonate users to *other* services (so a web app can reach a database "as" the logged-in user). Misconfigured, it's a takeover path. For OSCP, recognise the three kinds; deep exploitation is lab-level.

> [!note] The three flavours
> - **Unconstrained delegation** — the server can impersonate a user to **anything**. If you can make a Domain Admin (or the DC computer account) authenticate to such a server, you capture their TGT and reuse it. Very powerful.
> - **Constrained delegation** — the server may impersonate users to **specific services** only. Abusable if you control that server's account.
> - **Resource-Based Constrained Delegation (RBCD)** — the *target resource* decides who may delegate to it. If you have **write over a computer object**, you can configure RBCD to impersonate an admin onto that machine. This is the common modern "I have GenericAll on a computer" payoff.

> [!tip] OSCP framing
> You likely won't *need* delegation on the exam, but if BloodHound flags "unconstrained" or you hold write over a computer object, know these are real paths — don't ignore the edge.

---

## 8. Domains, forests & trusts (concept)

> [!note] The hierarchy
> - A **domain** is one management/database boundary (`corp.com`).
> - A **forest** is one or more domains that share a schema and trust each other. The **forest is the real security boundary** — "owning the domain" and "owning the forest" differ when multiple domains exist.

> [!info] Trusts — letting one domain's users be recognised in another
> A **trust** is a configured relationship so principals in domain A can be authenticated/authorised in domain B.
> - **Direction** — one-way or two-way (does A trust B, B trust A, or both).
> - **Transitivity** — transitive trusts chain (if A↔B and B↔C, then A↔C); non-transitive don't.
> - **Parent-child** trusts inside a forest are two-way and transitive by default — which is why compromising a **child domain** can often lead to the **forest root** (e.g. via the krbtgt / SID history).
> For OSCP you mostly work a **single domain**; know the vocabulary so a multi-domain lab doesn't confuse you, and so you understand why Enterprise Admins (forest-wide) outranks Domain Admins (one domain).

---

## 9. Mental summary

> [!success] The "who can do what" checklist
> - Privilege flows through **group membership**; Windows checks **SIDs**, and **well-known RIDs** (500, 502, 512, 519) are fixed.
> - Beyond Domain/Enterprise Admins, watch for **Account/Backup/Server Operators, DnsAdmins** — all "become DA" in one step.
> - **ACL edges** (GenericAll, WriteDACL, ForceChangePassword, AddMember…) are legitimate permissions pointed at the wrong principal — **chain them** to DA; BloodHound draws them.
> - **SPN** on an account = Kerberoastable; **write over a user** = set an SPN and roast them.
> - **GPP cpassword** in SYSVOL is a reversible freebie — always check.
> - **Delegation** (unconstrained/constrained/RBCD) and **trusts** are real paths; know the words even if you don't need them on exam day.

---

### Related notes
- [[AD Concepts and Attack Flow]]
- [[Kerberos Authentication]]
- [[NTLM Authentication]]
- [[AD Enumeration Methodology]]
- [[Active Directory Playbook]]
