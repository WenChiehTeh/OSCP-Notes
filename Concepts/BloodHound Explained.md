---
tags: [oscp, active-directory, concepts, bloodhound]
aliases: [BloodHound Explained, How BloodHound Works, BloodHound Concept, Nodes and Edges]
---

# :LiBone: BloodHound Explained

Back to [[00 - Concepts MOC]]

What BloodHound actually is and how it finds a path to Domain Admin. This is the "why"; the exam commands (collect, import, read) are in [[06 - BloodHound]].

## :LiBrain: The Idea In 30 Seconds

AD attacks are about spotting a chain of misconfigured permissions. An expert reads them from raw output; a beginner cannot yet. **BloodHound collects every object and permission in the domain, stores them as a graph, and draws the shortest chain from an account you control to Domain Admin.** Your job shrinks to: collect, mark what you own, read the path, abuse each step.

## :LiDownload: Two Halves - Collector And Graph

- **Collector** - logs in with your creds and vacuums up every object and permission. From Kali that is `bloodhound-python` / `bloodhound-ce-python`; from a Windows foothold it is `SharpHound`.
- **Graph app** - loads that data and answers path questions in your browser (CE, at `http://localhost:8080`).

> [!warning] CE vs legacy
> BloodHound CE (current, Docker, browser) and legacy BloodHound (old desktop app) use **different data formats**. The collector must match the version or the graph imports empty.

## :LiCircleDot: Nodes - The Circles

A node is a principal or object: **user, group, computer, GPO, OU, domain**. Icons and colour show the type. High-value targets (like Domain Admins) are flagged by default - that is what you path toward.

## :LiSpline: Edges - The Arrows (This Is The Key Part)

An **edge from A to B means A has that power over B**. A path to Domain Admin is just a chain of these arrows.

- `MemberOf` - A is in group B
- `AdminTo` - A is local admin on computer B
- `HasSession` - a user is logged into computer B (so B holds that user's creds)
- `GenericAll`, `GenericWrite`, `ForceChangePassword`, `WriteDacl`, `AddMember` - A can abuse B

The meaning of each ACL edge is in [[AD Objects, Groups and Trusts]].

## :LiTarget: Owned And High Value

- **Owned** - accounts/computers you control. You mark these yourself, and it powers the query "shortest path **from what I control** to Domain Admin". Beginners skip this and get empty results. #important
- **High Value** - the targets; Domain Admins and similar are pre-flagged.

## :LiGitFork: How Pathfinding Works

You set a **start** (your owned user) and an **end** (Domain Admins), and BloodHound walks the edges to draw the shortest route if one exists. Each new account you compromise, you mark **Owned** and re-path - the route usually shortens.

## :LiWrench: From Edge To Exploit

Click any edge and read **Abuse Info**, which gives the exact commands for that specific edge in your situation. Walk the path one edge at a time: abuse it, mark the new principal Owned, re-path.

## :LiCircleAlert: What It Does Not See

BloodHound maps **permission-based** paths brilliantly, but it will not show you a password sitting in a share, a GPP `cpassword`, or a cred cached in LSASS. It is one input to the loop, alongside roasting, spraying, looting, and the sweep ([[00 - AD Playbook (Assumed Breach)]]).

## :LiRepeat: Next

- Collect, import, and read it on the exam: [[06 - BloodHound]]
- Install it: [[98 - Installing BloodHound]]
- What the edges mean: [[AD Objects, Groups and Trusts]]
