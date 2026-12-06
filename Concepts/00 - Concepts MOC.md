---
tags: [oscp, active-directory, concepts, moc]
aliases: [Concepts Index, AD Concepts MOC, Concepts Map of Content]
---

# :LiBrain: Concepts Map Of Content

The "why" behind Active Directory attacks. Read these to understand what is happening; use the [[00 - AD Playbook (Assumed Breach)]] and its action notes to actually do it on the exam.

## :LiLibrary: Notes In This Folder

| Note | What It Explains |
| --- | --- |
| [[AD Concepts and Attack Flow]] | What AD is, the vocabulary, and the full attack flow from given creds to Domain Admin |
| [[NTLM Authentication]] | How NTLM works, why the hash is the password, pass-the-hash, relay |
| [[Kerberos Authentication]] | Tickets (TGT/TGS), and why AS-REP roasting and Kerberoasting work |
| [[AD Objects, Groups and Trusts]] | SIDs, privileged groups, ACL edges, delegation, trusts |
| [[BloodHound Explained]] | How BloodHound models the domain and finds paths to Domain Admin |

## :LiListOrdered: Suggested Reading Order

1. [[AD Concepts and Attack Flow]] - the big picture first
2. [[NTLM Authentication]] - hashes and pass-the-hash
3. [[Kerberos Authentication]] - tickets and roasting (the heavy one)
4. [[AD Objects, Groups and Trusts]] - groups and ACL edges
5. [[BloodHound Explained]] - how the graph ties it together

## :LiRepeat: Next

- Ready to attack: [[00 - AD Playbook (Assumed Breach)]]
