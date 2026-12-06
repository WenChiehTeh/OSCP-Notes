---
tags:
  - oscp
  - active-directory
  - bloodhound
  - tooling
  - enumeration
aliases:
  - BloodHound
  - BloodHound CE
  - SharpHound
  - BloodHound Guide
created: 2026-12-05
---

# BloodHound — A First-Timer's Guide

> [!abstract] What this note is
> A from-zero walkthrough of the one tool that turns "I have no idea what to do in this domain" into "do X, then Y, then you're Domain Admin." If you've never opened BloodHound, start here. It assumes you understand *why* it matters from [[AD Concepts and Attack Flow]] §5 — this note is the *how*.
> The raw one-line commands also live in [[Active Directory Playbook]] §5; this note is the full guided version. The permissions BloodHound draws (the "edges") are explained in [[AD Objects, Groups and Trusts]] §4.

---

## 1. What BloodHound actually does (30 seconds)

BloodHound has two halves:
- A **collector** (SharpHound, or `bloodhound-python`) that logs into the domain with your creds and vacuums up **every object and every permission** — who's in what group, who can reset whose password, who's admin where.
- A **graph app** that loads that data and lets you ask *"draw me the shortest path from the account I control to Domain Admin."*

> [!important] Why it's your single most important AD tool as a beginner
> AD attacks are about spotting a chain of misconfigured permissions. An expert sees them by reading raw output; you don't have that eye yet. **BloodHound draws the chain for you** and even hands you the exact command for each step. Your job shrinks to: collect data → mark what you own → read the path → execute each edge.

---

## 2. Two versions exist — know which you're running

This trips up every beginner reading older writeups.

> [!warning] Legacy BloodHound vs BloodHound CE — they are NOT interchangeable
> - **BloodHound CE (Community Edition)** — the **current** version. Runs as a set of Docker containers; you use it in your **web browser** at `http://localhost:8080`. This is what you should install.
> - **Legacy BloodHound (v4.x and earlier)** — the old desktop app you launched by typing `bloodhound`, backed by a local neo4j. Most YouTube videos and writeups from before ~2024 show this one.
> - **The data formats differ.** A collector built for legacy produces JSON that **CE will reject**, and vice-versa. If your graph imports empty or errors, this mismatch is the first thing to check (see §9).
> This guide uses **CE** as primary and notes the legacy equivalent where it matters.

---

## 3. Install (BloodHound CE via Docker)

The official, reliable way is Docker Compose — it brings up the database, the API, and the web UI together.

```bash
:: Make sure Docker is present (ships on recent Kali; install if missing)
sudo apt install -y docker.io docker-compose-v2

:: Pull and launch the official BloodHound CE stack (grabs the compose file and starts it)
curl -L https://ghst.ly/getbhce | docker compose -f - up
```

> [!important] Grab the first-run admin password
> On the **very first** startup, CE prints a **randomly generated admin password** into the log output — it scrolls past in the terminal you ran the command in. Look for a line like `Initial Password Set To: <password>`. Copy it. Then browse to `http://localhost:8080` and log in as `admin` with that password (it forces you to set a new one).

> [!tip] Kali package alternative
> Recent Kali has a `bloodhound` meta-package that installs CE. Docker Compose is still the most predictable across machines, so prefer it if the package version gives you trouble.

> [!note] If your course/labs use legacy BloodHound
> Install with `sudo apt install bloodhound neo4j` (older repos), run `sudo neo4j console` (set the `neo4j/neo4j` password on first login at `http://localhost:7474`), then launch the `bloodhound` desktop app and connect to `bolt://localhost:7687`. Everything about *reading* the graph below still applies — only the install and the data-upload step differ.

---

## 4. Collect the data (run a collector against the domain)

You feed BloodHound data by running a collector with a valid domain credential. Two collectors; use whichever fits where you are.

### 4a. From Kali — `bloodhound-python` (no shell on a Windows box needed)
This is the usual OSCP move: you have creds, run the collector remotely from Kali.

```bash
:: Collect everything remotely using your low-priv creds (-c all = all collection methods)
bloodhound-ce-python -u $USER -p "$PASS" -d $DOMAIN -ns $DC_IP -c all --zip
```

> [!warning] Use a CE-compatible collector for CE
> For BloodHound **CE**, use `bloodhound-ce-python` (or a current `bloodhound-python` that advertises CE output). For **legacy** BloodHound, use the older `bloodhound-python`. Wrong collector = data that won't import. On Kali: `pipx install bloodhound-ce` if `bloodhound-ce-python` isn't already present.

### 4b. From a Windows foothold — SharpHound
If you already have a shell on a domain-joined box, run SharpHound there — it sees more (sessions, local admin) and uses your current context.

```powershell
:: Upload SharpHound.exe to the target, then collect all methods into a zip in the current dir
.\SharpHound.exe -c All

:: Or the PowerShell module version (import, then invoke)
Import-Module .\SharpHound.ps1
Invoke-BloodHound -CollectionMethod All
```

> [!important] Match the SharpHound version to your BloodHound version
> Use the **SharpHound that ships with your BloodHound CE** (download it from the CE web UI → it offers the matching collector) for CE, and the old SharpHound for legacy. Same format-mismatch trap as the Python collector.

Either way you end up with a **`.zip`** of JSON files — that's what you upload.

---

## 5. Load the data into BloodHound

> [!example] BloodHound CE (web UI)
> 1. Browse to `http://localhost:8080`, log in.
> 2. Go to the **gear/Administration** menu → **File Ingest** (or the upload button).
> 3. **Drag the `.zip` in** (upload the whole zip — no need to unzip). Wait for it to finish processing; a big domain can take a minute or two.
> 4. The graph is now queryable.

> [!example] Legacy BloodHound (desktop app)
> Just **drag the `.zip` onto the app window**. It ingests directly into neo4j.

---

## 6. The first thing you do after loading: mark what you own

This is the step beginners skip, and without it the best queries return nothing useful.

> [!important] Mark your starting principals
> - Search for **your user** (top search bar) → click it → in its node panel, **right-click → Mark as Owned** (CE: the node menu has "Mark as Owned").
> - Mark any other account/computer you've compromised as **Owned** too, as you go.
> - Optionally **Mark as High Value** the things you're aiming at (BloodHound already flags Domain Admins etc. as high value by default).
> "Owned" is what powers the killer query *"shortest path **from the stuff I control** to Domain Admin."*

---

## 7. Reading the graph (what the dots and arrows mean)

> [!note] Nodes (the circles) = principals and objects
> Different icons for **users**, **groups**, **computers**, **GPOs**, **OUs**, **domains**. Colour/label tells you the type. A node tagged high-value (e.g. Domain Admins) is what you're pathing toward.

> [!note] Edges (the arrows) = a permission or relationship, in a direction
> An arrow **from A to B** means *A has this power over B* (or A relates to B this way). Examples:
> - `MemberOf` — A is a member of group B.
> - `AdminTo` — A is local admin on computer B.
> - `HasSession` — a user is logged into computer B (so B holds that user's creds).
> - `GenericAll`, `ForceChangePassword`, `WriteDacl`, `AddMember` — A can abuse B (these are the ACL edges from [[AD Objects, Groups and Trusts]] §4).
> **A path to Domain Admin is just a chain of these arrows** from a node you own to the Domain Admins group.

> [!tip] The node info panel is full of answers
> Click any node and read its panel tabs:
> - **Outbound Object Control** — what *this* principal can abuse (your moves if you own it).
> - **Inbound Object Control** — who can abuse *this* principal (how you might take it over).
> - **Group Membership**, **Local Admin Rights**, **Sessions** — fast answers to "where can this account get me?"

---

## 8. The queries to run, in order

CE ships a **pre-built query library** (the folder/Cypher icon); legacy has them under the **Analysis** tab. Run these roughly in this order on every domain.

> [!example] Your opening sequence
> 1. **Shortest Paths to Domain Admins** — the headline: how does *anyone* reach DA?
> 2. **Shortest Paths from Owned Principals** (after §6) — how do *you specifically* reach DA from what you control. *This is the one that tells you what to do next.*
> 3. **Find Kerberoastable Accounts** — accounts with SPNs to roast ([[Kerberos Authentication]] §5).
> 4. **Find AS-REP Roastable Users** — pre-auth-disabled accounts ([[Kerberos Authentication]] §4).
> 5. **Find Computers where Domain Users are Local Admin** / **Find Workstations where Domain Users can RDP** — cheap lateral-movement wins.
> 6. **Find Principals with DCSync Rights** — who can dump the domain (your endgame target).

> [!tip] Pathfinding between two specific nodes
> Use the **path icon** between the two search boxes: set **Start = your owned user**, **End = "Domain Admins"**, and BloodHound draws the shortest route if one exists. Do this whenever you gain a new owned principal.

> [!note] A couple of handy custom Cypher queries
> You don't need Cypher to pass, but two are worth pasting into the raw query box:
> ```cypher
> :: Every account that has an SPN (Kerberoastable), listed plainly
> MATCH (u:User) WHERE u.hasspn=true RETURN u
>
> :: Users whose password never expires (often stale service accounts worth targeting)
> MATCH (u:User) WHERE u.pwdneverexpires=true RETURN u
> ```

---

## 9. Turning an edge into an actual exploit (the payoff)

This is the feature that makes BloodHound more than a pretty picture.

> [!important] Click the edge → read Abuse Info
> Click any **arrow** on a path. The Edge Information panel has tabs:
> - **General** — what the permission is.
> - **Abuse Info** — **the exact commands** to exploit *this specific edge* in your situation (it even fills in the names). Copy, adapt your variables, run.
> - **Opsec** — how loud it is (ignore for OSCP).
> - **References** — further reading.
> Walk the path edge by edge: for each arrow, open Abuse Info, run the step, then (if you gained a credential or a session) **mark the new principal Owned and re-path**.

> [!example] What walking a path feels like
> Path shown: `YOU --ForceChangePassword--> SVC_BACKUP --MemberOf--> Backup Operators --(can read NTDS)--> DC`
> 1. Click the `ForceChangePassword` edge → Abuse Info gives you the `net rpc password ...` command → reset SVC_BACKUP's password.
> 2. You now control SVC_BACKUP → mark it Owned.
> 3. It's in Backup Operators → that group can read the DC's files → dump `NTDS.dit` → DCSync territory. Done.
> No exploit, no cracking — just three edges walked. The quick-reference abuse table is in [[Active Directory Playbook]] §10.

---

## 10. Troubleshooting (the stuff that wastes your first hour)

> [!failure] Graph is empty / nothing imports
> - **Version/format mismatch** — legacy collector into CE, or vice-versa. Re-collect with the matching collector (§4). Most common cause.
> - **Did you actually ingest?** CE: check File Ingest shows the upload as finished, not pending/failed.
> - **Did you mark Owned?** "From Owned" queries are empty until you do §6.

> [!failure] Collection itself fails
> - **Clock skew** — `bloodhound-python` uses Kerberos; sync to the DC: `sudo ntpdate $DC_IP`.
> - **Name resolution** — pass `-ns $DC_IP` and the real `-d $DOMAIN` FQDN; a bare IP or wrong domain name fails.
> - **Bad creds / locked account** — validate first with `nxc smb $DC_IP -u $USER -p "$PASS"`.

> [!failure] CE won't start / can't log in
> - Docker not running, or port 8080 in use. `docker ps` to check containers are up.
> - Lost the first-run password → re-check the startup logs (`docker compose logs | grep -i password`) or reset the stack.

---

## 11. Exam-day BloodHound workflow (the compressed version)

> [!success] Do this the moment your given creds work
> 1. `bloodhound-ce-python -u $USER -p "$PASS" -d $DOMAIN -ns $DC_IP -c all --zip`
> 2. Upload the zip to CE (`http://localhost:8080` → File Ingest).
> 3. **Mark your user Owned.**
> 4. Run **Shortest Paths from Owned Principals** and **Shortest Paths to Domain Admins**.
> 5. Run **Kerberoastable** + **AS-REP Roastable** + **DCSync Rights** queries — note the targets.
> 6. Pick the shortest path; **click each edge → Abuse Info → execute**; mark new principals Owned; re-path.
> 7. Every new credential from elsewhere (roast, loot, spray) → mark Owned and re-run the paths — the route often shortens.

> [!warning] Don't let BloodHound become the whole game
> It maps **permission-based** paths brilliantly, but it won't show you a password sitting in a share, a GPP `cpassword`, or a cred cached in LSASS. BloodHound is one input to the loop in [[AD Concepts and Attack Flow]] §6 — keep roasting, spraying, looting, and sweeping alongside it.

---

### Related notes
- [[AD Concepts and Attack Flow]]
- [[AD Objects, Groups and Trusts]]
- [[Kerberos Authentication]]
- [[AD Enumeration Methodology]]
- [[Active Directory Playbook]]
