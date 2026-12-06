---
tags: [oscp, active-directory, bloodhound, tooling]
aliases: [BloodHound, BloodHound Usage, SharpHound, Collect BloodHound]
---

# :LiBone: BloodHound

Back to [[00 - AD Playbook (Assumed Breach)]]

Collect the whole domain and let it draw the shortest path from your account to Domain Admin. This note is the exam usage; how it actually models the domain is in [[BloodHound Explained]], and the one-time install is in [[98 - Installing BloodHound]].

## :LiDownload: Collect The Data

Run the collector from Kali with any valid credential. Use the **CE collector** for BloodHound CE.

```bash
:: With a password
bloodhound-ce-python -u $USER -p "$PASS" -d $DOMAIN -ns $DC -c all --zip

:: With an NT hash (leading : is the empty LM half)
bloodhound-ce-python -u $USER --hashes :$NTHASH -d $DOMAIN -ns $DC -c all --zip
```

> [!warning] Match The Collector To The Version
> CE needs `bloodhound-ce-python`; legacy needs the old `bloodhound-python`. Wrong collector = data that will not import.

## :LiUpload: Import

- Browse to `http://localhost:8080`, log in
- **Administration - File Ingest**, drag the `.zip` in (no need to unzip)
- Wait for it to finish processing

## :LiTarget: The Three Moves That Matter

- Search your user, then **Mark as Owned** #important
- Pathfinding: **Start = your user, End = Domain Admins**
- Click each **edge** on the path, read **Abuse Info - Linux Abuse**, copy the commands #important

## :LiListChecks: Queries To Run Every Time

- **Shortest Paths from Owned Principals** - what *you* can do next #important
- **Shortest Paths to Domain Admins**
- **Find Kerberoastable Accounts**
- **Find AS-REP Roastable Users**
- **Find Principals with DCSync Rights**

Mark every new account you compromise as **Owned** and re-run the paths - the route usually shortens.

## :LiGitFork: Reading The Graph (Quick)

- A node is a user, group, computer, GPO, OU, or domain
- An **edge (arrow) from A to B** means A has that power over B
- Common edges: `MemberOf`, `AdminTo`, `HasSession`, `GenericAll`, `GenericWrite`, `ForceChangePassword`, `WriteDacl`
- A path to DA is just a chain of these edges - abuse each one: [[03 - Privilege Escalation]]

## :LiTriangleAlert: Common Errors & Fixes

> [!bug] Graph imports empty
> Version mismatch (legacy collector into CE or vice-versa). Re-collect with the matching collector. Also confirm File Ingest finished, and that you marked a user **Owned** (the "from Owned" queries are empty otherwise).

> [!bug] Collection fails with a clock/skew error
> Kerberos is time-sensitive: `sudo ntpdate $DC`.

> [!bug] Collection fails on name resolution
> Pass `-ns $DC` and the real `-d $DOMAIN` FQDN, and add the DC to `/etc/hosts`.

## :LiRepeat: Next

- Abuse an edge it found: [[03 - Privilege Escalation]]
- Understand what the edges mean: [[AD Objects, Groups and Trusts]]
