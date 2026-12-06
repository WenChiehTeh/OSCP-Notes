---
tags:
  - oscp
  - active-directory
  - concepts
  - theory
aliases:
  - AD Concepts
  - AD Big Picture
  - AD Attack Flow
  - What is Active Directory
created: 2026-12-03
---

# Active Directory — Concepts & the Attack Flow

> [!abstract] What this note is (and what it isn't)
> This is the **mental model** — *what Active Directory actually is, why it exists, and why the attacks work.* It answers "what do I need to understand before I can attack AD?" and "what am I actually doing, start to finish, to go from a given login to owning the whole domain?"
> It is **not** the copy-paste command sheet — that's [[Active Directory Playbook]]. Read this note first to understand the game; use the Playbook on the clock to actually play it.
> The two deep protocol notes — [[NTLM Authentication]] and [[Kerberos Authentication]] — explain the plumbing that most AD attacks abuse. Read those next.

---

## 1. What Active Directory *is*, in one picture

Imagine a company with 5,000 employees and 3,000 computers. Without a central system, every single machine would need its own copy of every user account and password. Changing one person's password would mean touching thousands of machines. That doesn't scale.

**Active Directory (AD) is Microsoft's solution: one central database of every user, every computer, and every permission on the network, managed from a single place.** You log in once with your company account and that identity works on every machine you're allowed to touch.

> [!info] The directory analogy
> AD is a **directory** in the phone-book sense: a structured, searchable database of "objects" (users, computers, groups, printers) and their attributes (username, password hash, group memberships, which machine an account can log into). Everything in AD is an object with attributes and permissions.

The server that holds this database and answers "is this login valid?" is the **Domain Controller (DC)**. There can be several DCs for redundancy, but they all sync the same database.

> [!important] The single sentence the whole exam set rests on
> **The DC holds every account and every password hash in the domain. Own the DC and you own everything.** Your entire job in the AD set is to turn the low-privilege login you were handed into Domain Admin, then read the DC's database.

---

## 2. The vocabulary you must own

You cannot read a BloodHound graph or a tool's output without these. Learn them cold. Deeper treatment of objects/groups lives in [[AD Objects, Groups and Trusts]].

> [!note] Core structural terms
> - **Domain** — one management boundary with its own database of users/computers/policies (e.g. `corp.com`). The default unit you attack.
> - **Domain Controller (DC)** — the server running AD. Holds the database (`NTDS.dit`), runs the login services (Kerberos, LDAP), and enforces policy. The crown you're after.
> - **Forest** — one or more domains that trust each other and share a schema. The **true** security boundary. One forest can contain several domains (e.g. `corp.com`, `eu.corp.com`).
> - **Tree** — domains sharing a contiguous namespace (`corp.com` → `eu.corp.com`). Mostly a naming detail; don't over-think it for OSCP.
> - **OU (Organizational Unit)** — a folder inside a domain used to group objects so policy can be applied to them (e.g. an "HR" OU). Matters because **GPOs** attach to OUs.
> - **GPO (Group Policy Object)** — a bundle of settings/scripts pushed down to users/computers. A misconfigured or writable GPO = code execution across many machines.

> [!note] Identity & permission terms
> - **Object** — anything in the database: a user, computer, group, GPO.
> - **SID (Security Identifier)** — the unique ID of a principal, like `S-1-5-21-...-1103`. Windows checks permissions by SID, not by name.
> - **RID** — the last chunk of a SID. Well-known RIDs are fixed: `500` = built-in Administrator, `512` = Domain Admins. (Full list in [[AD Objects, Groups and Trusts]].)
> - **Security group** — a collection of principals you grant rights to all at once (e.g. `Domain Admins`). **Group membership is the main way privilege flows.**
> - **ACL / DACL / ACE** — the list of "who can do what" attached to every object. One entry (ACE) might say "user Bob can reset Alice's password." **Misconfigured ACEs are the exact edges BloodHound draws.**
> - **Service Principal Name (SPN)** — a label marking an account as running a service (e.g. `MSSQL/db01.corp.com`). The thing that makes an account **Kerberoastable**.

> [!note] Credential terms
> - **NT hash** — the stored form of a user's password. Windows authenticates with the hash, so the hash *is* the credential. See [[NTLM Authentication]].
> - **Ticket (TGT / TGS)** — Kerberos's proof-of-identity tokens. See [[Kerberos Authentication]].
> - **krbtgt** — the special account whose key encrypts every Kerberos TGT. Steal its hash and you can forge tickets for anyone (Golden Ticket).

---

## 3. Why AD is attackable — the three root causes

Almost every OSCP AD compromise comes down to one of these. Keep them in mind; they tell you *what to look for*.

> [!danger] Root cause 1 — Credential reuse
> People (and admins) reuse passwords. The password you crack off a service account is often the local admin password on three other machines. **The exam's central theme.** Every credential you obtain gets tried *everywhere*.

> [!danger] Root cause 2 — Misconfigured permissions (ACLs)
> Someone granted "Help Desk" the right to reset any password, or a normal user ended up with write access to a group or a GPO. These stack into a chain: *reset this password → that account can add me to this group → that group can DCSync.* **BloodHound exists to find these chains.**

> [!danger] Root cause 3 — Protocol design & legacy features
> Kerberos and NTLM were built for convenience and backwards-compatibility. Features like "any user can request a service ticket" (→ Kerberoasting) or "this account has pre-auth disabled" (→ AS-REP roasting) are *working as designed* — the design just happens to leak crackable material. These aren't bugs you patch; they're behaviours you abuse.

> [!tip] The mindset this produces
> When stuck, you are almost never missing an exploit. You are missing a **credential you already have but haven't tried in the right place**, or a **permission you haven't noticed**. The fix is enumerate more and re-try what you own — not download another exploit.

---

## 4. How authentication works (the 60-second version)

You'll abuse authentication constantly, so hold the shape of it even before the deep dives. Windows has **two** auth protocols:

> [!example] NTLM — the old challenge-response
> The server sends a random challenge; the client proves it knows the password by encrypting that challenge with the **NT hash**. The plaintext password is never sent, and often never needed — which is exactly why **pass-the-hash** works: the hash alone authenticates you. Full detail: [[NTLM Authentication]].

> [!example] Kerberos — the ticket system (the default in AD)
> Instead of proving yourself to every server, you prove yourself **once** to the DC and get a **TGT** (a master ticket). You then trade the TGT for per-service **tickets (TGS)**. Tickets are encrypted with the *target account's* key — and that's the seam: a service ticket is encrypted with the service account's password-derived key, so you can request one and **crack it offline** (Kerberoasting) without ever touching that account. Full detail: [[Kerberos Authentication]].

> [!warning] Why this matters operationally
> - Kerberos ties identity to **hostnames/SPNs, not IPs**, and uses **timestamps**. So Kerberos attacks fail against a bare IP and fail on clock skew. (Add names to `/etc/hosts`, sync your clock to the DC.)
> - Because the hash authenticates, **you rarely need to crack a password to use it** — pass-the-hash and pass-the-ticket move you laterally with the hash/ticket as-is.

---

## 5. The overall flow — from given creds to owning the DC

This is the answer to "what am I actually *doing*, beginning to end?" Read it as a story first; the loop in §6 is the same thing compressed.

> [!abstract] The exam scenario ("assumed breach")
> You're handed **one low-privilege domain username + password**. You are not breaking in from the internet — you start as a normal employee. There are typically **two client machines and one DC**. The clients may be reachable only by **pivoting** through each other. Your goal: become Domain Admin and read `proof.txt` on the DC.

### Stage 0 — Orient
Find the DC and the other hosts. A DC announces itself by its open ports (Kerberos 88, LDAP 389/636, DNS 53, SMB 445, Global Catalog 3268). Learn the domain name and DC hostname and put them in `/etc/hosts` immediately — Kerberos needs names. *(Methodology: [[AD Enumeration Methodology]].)*

### Stage 1 — Enumerate with what you were given
Validate the creds, then pull the **full picture**: all users, all groups (who's in Domain Admins?), readable shares, and the password/lockout policy. Save the user list — you'll reuse it in every roast and spray. The lockout policy decides whether you can spray safely.

### Stage 2 — Map the terrain with BloodHound
Feed your creds to a collector; it reads every object and permission in the domain and **draws you the shortest path from your user to Domain Admin.** As a beginner this is your compass: it turns "I have no idea what to do" into "reset this user's password, which lets me do X, which gets me DA."

### Stage 3 — Harvest more credentials (still low-priv)
Three techniques need nothing but your normal login:
- **Kerberoasting** — request service tickets and crack the service accounts' passwords offline. *(Why it works: [[Kerberos Authentication]].)*
- **AS-REP roasting** — grab crackable material from any account with pre-auth disabled. *(Same note.)*
- **Password spraying** — take a password you know/cracked and try it against every user, because of credential reuse.

Also **loot every machine you can read**: shares, GPP `cpassword` in SYSVOL, PowerShell history, config files.

### Stage 4 — The sweep (find where your creds are admin)
Throw **every** credential you now hold at **every** host. A tool marking a host `(Pwn3d!)` means that credential is local admin there. This is how you discover the next machine. **Re-run this sweep every single time you gain a new credential** — it's the heartbeat of lateral movement.

### Stage 5 — Land on a new machine and loot it
Where you're admin, get a shell (WinRM / psexec / wmiexec / RDP, or pass-the-hash). Then **dump its secrets** — the local SAM hashes and, crucially, the hashes/passwords of **other users who are logged into that box** (LSASS). A regular user's laptop often has an admin's session cached on it. Those new creds go back into Stage 4's sweep.

### Stage 6 — Escalate along the path to Domain Admin
Keep following BloodHound's path. Sometimes the step is a credential (Stage 3–5 loop). Sometimes it's a **permission abuse**: an ACE that lets you reset a privileged user's password, add yourself to a privileged group, or grant yourself replication rights. *(Which edge does what: [[AD Objects, Groups and Trusts]].)*

### Stage 7 — Take the domain (DCSync) and own the DC
Once you hold Domain Admin (or an account with replication rights), you ask the DC to **replicate** — i.e. hand over — **every password hash in the domain**, including the built-in `Administrator` and `krbtgt`. That's **DCSync**. Then log into the DC with the Administrator hash (pass-the-hash) and grab `proof.txt`. **Domain owned.**

> [!success] The shape in one breath
> *Find the DC → enumerate with my creds → let BloodHound draw the path → roast & spray for more creds → sweep every cred against every host → land on a box, dump its logged-in users' creds → repeat until a cred is Domain Admin → DCSync the DC → done.*

---

## 6. The loop that generates all of the above

Stages 1–7 aren't really linear — they're a loop you run on every credential and every host until one credential is Domain Admin. This is the single most important thing to internalise.

> [!example] The AD attack loop
> 1. **I hold a credential** (password, NT hash, or ticket).
> 2. **Enumerate** the domain / the host with it.
> 3. **Harvest** more credentials (roast, spray, loot, dump LSASS/SAM).
> 4. **Sweep** every credential I own against every host → find where I'm admin.
> 5. **Admin somewhere new?** Land, loot, and feed what I find back to step 1.
> 6. **Is any credential Domain Admin / can it DCSync?** → take the DC. Else loop.

> [!tip] Why thinking in a loop beats a checklist
> Each new credential re-opens *every* earlier step: a password cracked in step 3 makes the step-4 sweep find a new box, whose step-3 loot is a Domain Admin's cached hash. If a branch gives nothing, take another — **never grind one technique for an hour.** The loop always has another edge to try.

---

## 7. Where privilege actually lives (what "owning" means)

"Become admin" is vague. Concretely, any **one** of these ends the game — BloodHound will tell you which is reachable:

> [!note] Routes to domain compromise
> - Membership in **Domain Admins** / **Enterprise Admins** / built-in **Administrators**.
> - **Local admin on the DC** (lets you dump `NTDS.dit` directly).
> - **DCSync rights** (replication: `DS-Replication-Get-Changes` + `-All`) on the domain — you don't need to *be* an admin, just to hold this one permission.
> - The **krbtgt** hash → forge a Golden Ticket as any user (usually a post-exploitation flex, not the intended exam path).
> - Control of an account/group that controls one of the above (the ACL chain).

> [!info] Partial credit is real now
> The AD set is 40 points (two clients at 10 each, DC at 20) out of the 70 you need to pass. Partial credit applies, so **popping even one client scores** — getting stuck before the DC is no longer a zero. Grab points as you go and screenshot everything.

---

## 8. The traps that waste beginners' hours

> [!failure] Read this before you start, and again when you're stuck
> - **Not re-sweeping after a new cred.** The #1 miss. Every new password/hash → re-run the sweep against all hosts.
> - **Spraying into a lockout policy.** Check the policy first; locking every account costs hours.
> - **Using an IP where Kerberos needs a hostname.** Roasting/psexec-with-ticket fail silently against bare IPs. Populate `/etc/hosts`.
> - **Clock skew.** Kerberos rejects tickets if your clock drifts from the DC. Sync it (`ntpdate`/`rdate`).
> - **Ignoring logged-in sessions.** The box you're on may hold a *more* privileged user's cached credentials — always dump LSASS.
> - **Rabbit-holing a single exploit.** AD is reuse + misconfig, not 0-days. If a path is dry after ~30 min, switch branches.
> - **Forgetting to pivot.** A "dead" host may just be unreachable directly — route through the box you own.

---

## 9. Suggested reading order

> [!todo] Learn the concepts in this order
> - [ ] **This note** — the big picture and the flow (you're here).
> - [ ] [[NTLM Authentication]] — hashes, pass-the-hash, Responder/relay.
> - [ ] [[Kerberos Authentication]] — tickets, and why roasting works. The deep one; take your time.
> - [ ] [[AD Objects, Groups and Trusts]] — SIDs, privileged groups, ACL edges, delegation, trusts.
> - [ ] [[AD Enumeration Methodology]] — how to turn creds into a full map, systematically.
> - [ ] Then move to the hands-on [[Active Directory Playbook]] and drill real boxes.

---

### Related notes
- [[Active Directory Playbook]]
- [[NTLM Authentication]]
- [[Kerberos Authentication]]
- [[AD Objects, Groups and Trusts]]
- [[AD Enumeration Methodology]]
- [[OSCP Preperation]]
