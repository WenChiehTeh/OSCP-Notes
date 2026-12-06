---
tags:
  - oscp
  - active-directory
  - methodology
  - enumeration
  - checklist
aliases:
  - AD Enumeration
  - AD Recon Methodology
  - Enumeration Methodology
created: 2026-12-03
---

# AD Enumeration — A Methodology (not just commands)

> [!abstract] The point of this note
> Enumeration isn't a one-time phase — it's the engine of the whole AD set. This note gives you a **repeatable method**: which layers to enumerate, *what each result means*, how to decide your next move from it, and how to turn findings into a target list. The copy-paste commands are in [[Active Directory Playbook]] §4; here we focus on *order, reasoning, and interpretation* so you're never staring at output wondering what it's telling you.
> Concepts behind the data: [[AD Concepts and Attack Flow]], [[Kerberos Authentication]], [[AD Objects, Groups and Trusts]].

---

## 1. The governing principle

> [!important] Enumerate continuously, with every credential, forever
> AD enumeration is not "do recon, then attack." It's **enumerate → act → re-enumerate** on a loop. Every new credential, hash, or shell *re-opens* the entire map because it sees things the previous identity couldn't. The single biggest beginner failure is enumerating once with the given creds and never again.

> [!tip] Two questions you're always answering
> 1. **What more can this identity see?** (users, groups, shares, permissions)
> 2. **Where can this identity get me?** (hosts I'm admin on, creds I can harvest, edges I can walk)

---

## 2. The layers (enumerate outside-in)

AD exposes itself through several network services. Work them in this order; each layer narrows the next.

> [!note] Layer 0 — Network: find the hosts and the DC
> Scan the subnet, then **identify the Domain Controller by its service fingerprint.** A box running this cluster of ports *is* a DC:
> | Port | Service | Meaning |
> |---|---|---|
> | 88 | Kerberos | **The** DC tell — only DCs run Kerberos. |
> | 389 / 636 | LDAP / LDAPS | The directory itself. |
> | 3268 / 3269 | Global Catalog | Forest-wide directory; DC-only. |
> | 53 | DNS | AD relies on DNS; usually on the DC. |
> | 445 / 139 | SMB | Shares, SYSVOL, remote exec. |
> | 464 | kpasswd | Kerberos password change; DC. |
> ```bash
> :: Fast sweep, then full scan the likely DC
> nmap -p- --min-rate 2000 $TARGET
> ```

> [!note] Layer 1 — SMB: the workhorse
> SMB gives you creds validation, user/group/share lists, and the password policy — mostly from one tool. It's where you spend most of your enumeration time.

> [!note] Layer 2 — LDAP: the directory, queried directly
> LDAP *is* the database. When a tool's canned output isn't enough, query LDAP yourself for specific attributes (descriptions with passwords in them, SPNs, pre-auth flags, `adminCount=1` accounts).

> [!note] Layer 3 — Kerberos: user existence & roasting
> Even with no creds, Kerberos leaks **whether a username exists** (the error differs for valid vs invalid users) — so you can validate/discover usernames. With creds it's your roasting surface.

> [!note] Layer 4 — DNS: hostnames for Kerberos
> You need **names, not IPs**, for Kerberos. DNS (or the SMB host enumeration) gives you the DC and host FQDNs → straight into `/etc/hosts`.

---

## 3. Unauthenticated enumeration (before/without creds)

On the exam you're usually *given* creds, but know what's possible with none — sometimes a null session or user-existence trick unblocks you.

> [!example] What to try with no credentials
> ```bash
> :: Null / guest session — sometimes lists shares or users
> nxc smb $DC_IP -u '' -p ''
> nxc smb $DC_IP -u 'guest' -p ''
>
> :: RID cycling — walk SIDs to enumerate users even on a null/low session
> nxc smb $DC_IP -u 'guest' -p '' --rid-brute
>
> :: Kerberos user enumeration — valid usernames return a different error
> kerbrute userenum -d $DOMAIN --dc $DC_IP /usr/share/seclists/Usernames/xato-net-10-million-usernames.txt
> ```

> [!info] Why user enumeration matters even when you have creds
> A complete, accurate **user list** feeds AS-REP roasting (needs only usernames), password spraying, and BloodHound sanity checks. Build it early and keep it.

---

## 4. Authenticated enumeration (the core routine)

Once a credential works, run this routine **in order**. Each step's output decides the next.

> [!example] Step 1 — Validate and read the rules
> ```bash
> :: Confirm the cred works at all
> nxc smb $DC_IP -u $USER -p $PASS
>
> :: Read the password/lockout policy BEFORE any spraying
> nxc smb $DC_IP -u $USER -p $PASS --pass-pol
> ```
> **Interpret:** lockout threshold > 0 means a careless spray locks accounts. Note the threshold and reset window; plan sprays under it.

> [!example] Step 2 — Pull users and groups
> ```bash
> :: Full user list (save it — you reuse it everywhere)
> nxc smb $DC_IP -u $USER -p $PASS --users
>
> :: Group memberships — find who is in the privileged groups
> nxc smb $DC_IP -u $USER -p $PASS --groups
> ```
> **Interpret:** Who's in **Domain Admins / Account Operators / Backup Operators**? Those names are your eventual targets. Check user **descriptions** — admins really do leave passwords there.

> [!example] Step 3 — Enumerate shares (free loot)
> ```bash
> :: List shares and your access level on each
> nxc smb $DC_IP -u $USER -p $PASS --shares
> ```
> **Interpret:** **SYSVOL/NETLOGON** (check for GPP `cpassword` and logon scripts), plus any custom share — read everything you can. Config files, scripts, backups, and `.xml` creds hide here.

> [!example] Step 4 — Roastable accounts (see [[Kerberos Authentication]])
> ```bash
> :: Accounts with an SPN (Kerberoastable)
> impacket-GetUserSPNs $DOMAIN/$USER:$PASS -dc-ip $DC_IP
>
> :: Accounts with pre-auth disabled (AS-REP roastable) — needs only the user list
> impacket-GetNPUsers $DOMAIN/ -dc-ip $DC_IP -usersfile users.txt -no-pass
> ```
> **Interpret:** any hit here is a potential credential — request and crack offline.

> [!example] Step 5 — Collect the whole graph with BloodHound
> ```bash
> :: Pull every object + relationship for offline analysis
> bloodhound-python -u $USER -p $PASS -d $DOMAIN -ns $DC_IP -c all --zip
> ```
> **Interpret:** mark your user **Owned**, run *Shortest Path from Owned → Domain Admins*. This converts raw enumeration into a route.

> [!example] Step 6 — Targeted LDAP (when you need a specific attribute)
> ```bash
> :: Example: dump raw directory objects to grep for secrets in descriptions/attributes
> ldapsearch -x -H ldap://$DC_IP -D "$USER@$DOMAIN" -w $PASS -b "dc=corp,dc=com" | tee ldap_dump.txt
> ```
> **Interpret:** grep the dump for `pass`, `pwd`, `cpassword`, `description`, SPNs, and `userAccountControl` flags.

---

## 5. On-host enumeration (once you have a shell)

A shell is a new vantage point — enumerate the *machine* and the *domain from inside it*.

> [!note] What the host can tell you
> - **Your privileges** (`whoami /priv`, `/groups`) — `SeImpersonate` = Potato privesc to SYSTEM; group memberships may differ from what you saw remotely.
> - **Logged-in users** — whose sessions/creds are cached here (dump LSASS). *This is how you find a more privileged credential.*
> - **Saved creds** — `cmdkey /list`, PowerShell history, config/XML files, DPAPI, browser/KeePass stores.
> - **Local SAM** — local admin hash, often reused elsewhere.
> Commands for all of this: [[Shells, Transfers and Commands Cheatsheet]] §9; the deeper domain-from-host view uses **PowerView/SharpHound**.

---

## 6. Turning enumeration into action

> [!important] Build and maintain two living files
> - **`users.txt`** — every username discovered. Fuels roasting and spraying.
> - **`targets.txt`** — every AD host IP. Fuels the sweep.
> Then the two actions that consume them:
> ```bash
> :: THE SWEEP — throw every credential you own at every host; (Pwn3d!) = local admin there
> nxc smb targets.txt -u $USER -p $PASS --continue-on-success
>
> :: Spray a known password across all users (mind the lockout policy from Step 1)
> nxc smb $DC_IP -u users.txt -p 'Cracked_Password1' --continue-on-success
> ```

> [!warning] Re-run the sweep after EVERY new credential
> This is the whole mechanism of lateral movement. New hash from LSASS? Sweep. Cracked a Kerberoast? Sweep. Found a password in a share? Sweep. The moment you stop re-sweeping, you stop finding boxes.

---

## 7. The enumeration decision tree

> [!example] After each result, ask:
> 1. **New credential?** → add to your cred set → **sweep all hosts** → re-roast/re-spray with it.
> 2. **New host I'm admin on?** → shell in → on-host enum (§5) → dump creds → back to 1.
> 3. **A privileged group member identified?** → is there a BloodHound path to control that account? → walk the ACL edges ([[AD Objects, Groups and Trusts]]).
> 4. **An ACL edge over another object?** → that's a step; use BloodHound Abuse Info → execute → re-enumerate as the new identity.
> 5. **Nothing new?** → switch layer (SMB→LDAP→Kerberos), re-check shares, or consider you need to **pivot** to reach an unseen host.

---

## 8. Methodology checklist (run top-to-bottom, then loop)

> [!todo] Per credential / per foothold
> - [ ] Scan network; identify the **DC** by its ports; names into `/etc/hosts`.
> - [ ] Validate creds; read the **password/lockout policy**.
> - [ ] Dump **users** → `users.txt`; dump **groups** → note privileged members.
> - [ ] Enumerate **shares**; read SYSVOL + customs; check **GPP cpassword**.
> - [ ] **Kerberoast** (SPNs) and **AS-REP roast** (pre-auth off); send hashes to crack.
> - [ ] Run **BloodHound** `-c all`; mark Owned; run shortest-path queries.
> - [ ] **Sweep** every cred vs `targets.txt`; note every `(Pwn3d!)`.
> - [ ] On any shell: `whoami /priv`, dump **LSASS** + **SAM**, loot saved creds.
> - [ ] **Feed every new cred back to the top** and loop.

---

## 9. Mental summary

> [!success] Enumeration in one paragraph
> Find the DC by its ports, name it in `/etc/hosts`, and with each credential pull **users, groups, shares, policy, roastable accounts, and the BloodHound graph** — always asking *what more can this identity see and where can it get me.* Convert findings into `users.txt` and `targets.txt`, then **sweep and spray**, and the instant you gain any new credential or shell, **enumerate again from the top.** The map redraws itself every time your identity changes — that redrawing *is* the path to the DC.

---

### Related notes
- [[AD Concepts and Attack Flow]]
- [[Active Directory Playbook]]
- [[AD Objects, Groups and Trusts]]
- [[Kerberos Authentication]]
- [[Shells, Transfers and Commands Cheatsheet]]
