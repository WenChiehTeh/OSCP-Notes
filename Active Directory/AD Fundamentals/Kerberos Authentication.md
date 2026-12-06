---
tags:
  - oscp
  - active-directory
  - concepts
  - authentication
  - kerberos
aliases:
  - Kerberos
  - TGT
  - TGS
  - Kerberoasting concept
  - AS-REP Roasting concept
  - Golden Ticket
  - Silver Ticket
created: 2026-12-03
---

# Kerberos Authentication — The One Protocol to Actually Understand

> [!abstract] Read this slowly
> Kerberos is the authentication protocol AD uses by default, and it's the source of your best low-privilege attacks: **AS-REP roasting**, **Kerberoasting**, and (post-DA) **Golden/Silver tickets**. Every one of those is just a side effect of how the protocol is built. If you understand the ticket flow once, you'll never have to memorise those attacks — you'll *derive* them.
> This is the heaviest concept note in the set. Commands are in [[Active Directory Playbook]]; this is the mental model. NTLM (the other protocol) is in [[NTLM Authentication]].

---

## 1. The problem Kerberos solves

NTLM makes every server talk to the DC to verify you on *every* connection. Kerberos is smarter: **prove who you are to the DC once, get a reusable pass (a ticket), and show that pass to services.** The services can trust the pass without phoning the DC each time.

> [!info] The ticket analogy (hold onto this the whole way through)
> Think of a theme park:
> - You show **ID at the front gate** and get a **wristband** → that's the **TGT** (Ticket Granting Ticket): proof you're a legitimate visitor.
> - At each ride, you show the wristband and get a **ride-specific ticket** → that's a **TGS** (service ticket): permission for *one specific service*.
> - You hand the ride ticket to the **ride operator** to get on.
> The front gate and the ticket booth are both run by the **DC** (the KDC). The ride operator is the **service** (SMB, MSSQL, the file server).

---

## 2. The cast

> [!note] Who's who
> - **KDC (Key Distribution Center)** — runs *on the DC*. It has two jobs, split into two services:
>   - **AS (Authentication Service)** — the front gate. Issues TGTs.
>   - **TGS (Ticket Granting Service)** — the ticket booth. Trades a TGT for service tickets.
> - **Client** — you / the user account.
> - **Service** — the thing you want to reach, identified by its **SPN** (e.g. `CIFS/fileserver.corp.com`, `MSSQL/db01.corp.com`).

> [!important] The secret sauce: long-term keys
> Every account has a **long-term key derived from its password hash**. The KDC knows all of them (it has the database). This is the trick to the whole protocol:
> - **Your key** (from your hash) — the AS encrypts your TGT session material to it, proving it really came from the KDC and only you can open it.
> - The **krbtgt account's key** — the KDC encrypts the **TGT itself** with this. No normal account can read a TGT; only the KDC can (it's the only one with krbtgt's key).
> - The **service account's key** — the KDC encrypts each **TGS** with the target service's key, so only that service can open it.
>
> **Every roasting attack is just you obtaining one of these encrypted blobs and brute-forcing the password behind the key that sealed it.**

---

## 3. The full flow (four steps, two round-trips)

> [!example] Step 1 — AS-REQ (you → AS): "let me in"
> You send a request to the AS. To prove you're you (and not just someone typing a username), you include a **timestamp encrypted with your own key** (derived from your password hash). This proof is called **pre-authentication**.
> *(Remember this timestamp — it's why clock skew breaks Kerberos, and the lack of this step is what AS-REP roasting abuses.)*

> [!example] Step 2 — AS-REP (AS → you): "here's your wristband"
> The AS decrypts your timestamp with its copy of your key. If it works, you've proven you know your password. The AS sends back:
> - A **TGT**, encrypted with the **krbtgt key** (you can't read it — you just carry it).
> - A **session key**, encrypted with **your key** (you *can* read this; it's how you'll talk to the TGS).

> [!example] Step 3 — TGS-REQ / TGS-REP (you ↔ TGS): "trade wristband for a ride ticket"
> You present your TGT to the TGS and name the **SPN** of the service you want. The TGS validates the TGT (it can — it holds krbtgt's key) and issues a **TGS (service ticket)**, encrypted with **that service account's key**.
> *(This is the step Kerberoasting abuses: the TGS hands you a blob encrypted with the service account's password-derived key.)*

> [!example] Step 4 — AP-REQ (you → service): "let me on the ride"
> You send the TGS to the actual service. The service decrypts it with its own key (which it knows) and reads your identity and permissions from inside. You're authenticated — **the service never contacted the DC.**

> [!warning] Two operational facts fall straight out of this flow
> - **Timestamps everywhere** → your clock must be within ~5 minutes of the DC or every ticket is rejected. Sync it: `sudo ntpdate $DC_IP`.
> - **Tickets are issued for SPNs (hostnames), not IPs** → Kerberos attacks fail against a bare IP. Put the DC/host names in `/etc/hosts`.

---

## 4. AS-REP Roasting — abusing step 1

Pre-authentication (the encrypted timestamp in step 1) is what stops anyone from requesting login material for an account they don't own. But an account can have **"Do not require Kerberos pre-authentication"** set.

> [!danger] What that misconfiguration gives you
> With pre-auth off, you can skip straight to asking the AS for that account's **AS-REP** — and the AS will send back the session-key blob **encrypted with the account's own key** *without you proving anything first.* That blob is crackable offline: brute-force passwords until one decrypts it → you've recovered that account's password.
> - You only need a **username list** — no valid credentials at all for the targets.
> - hashcat mode **`18200`**.
> - *Why it works, in one line:* pre-auth off = the KDC hands crackable password material to an unauthenticated stranger.

```bash
:: Ask the AS for AS-REP blobs of any pre-auth-disabled accounts in the user list
impacket-GetNPUsers $DOMAIN/ -dc-ip $DC_IP -usersfile users.txt -no-pass -outputfile asrep.hash

:: Crack them offline
hashcat -m 18200 asrep.hash /usr/share/wordlists/rockyou.txt
```

---

## 5. Kerberoasting — abusing step 3

This is the big one, and it needs **only a normal valid login** — because requesting a service ticket is a thing *every* authenticated user is allowed to do.

> [!danger] The core abuse
> In step 3 the TGS hands you a service ticket **encrypted with the service account's key** (derived from its password). The protocol assumes only the service will try to open it — but nothing stops *you* from taking that blob offline and brute-forcing the password that made the key. Crack it → you have the **service account's plaintext password.**

> [!important] Why this is so productive on the exam
> You target accounts that have an **SPN** — i.e. accounts registered to run a service (SQL, web, etc.). Service accounts are juicy because:
> - They frequently have **weak, human-chosen passwords** that were set once and never rotated.
> - They're often **over-privileged** (sometimes Domain Admin).
> So one Kerberoast can jump you from "normal user" to "Domain Admin" in a single crack.
> - hashcat mode **`13100`**.
> - *Why it works, in one line:* any user can request a TGS, and a TGS is encrypted with the service account's password — so any user can harvest a crackable hash of any service account.

```bash
:: Request TGS tickets for all SPN accounts, as your low-priv user
impacket-GetUserSPNs $DOMAIN/$USER:$PASS -dc-ip $DC_IP -request -outputfile kerb.hash

:: Crack offline to recover the service account's password
hashcat -m 13100 kerb.hash /usr/share/wordlists/rockyou.txt
```

> [!note] AS-REP vs Kerberoast — tell them apart
> | | AS-REP Roasting | Kerberoasting |
> |---|---|---|
> | Abuses | Step 1 (pre-auth disabled) | Step 3 (anyone can request a TGS) |
> | Needs valid creds? | **No** (just usernames) | **Yes** (any domain login) |
> | Targets | Accounts with pre-auth off | Accounts with an SPN (service accounts) |
> | Blob encrypted with | The target user's key | The service account's key |
> | hashcat mode | `18200` | `13100` |

---

## 6. Pass-the-Ticket — using a ticket instead of a password

Just as the NT hash can be passed (see [[NTLM Authentication]]), a **ticket** can be reused. If you steal a TGT or TGS from a machine's memory (mimikatz, or a `.ccache` file on Linux), you can **inject it into your own session** and act as that user — no password needed.

```bash
:: Point Kerberos tools at a stolen/granted credential cache, then run impacket with -k
export KRB5CCNAME=/path/to/ticket.ccache
impacket-psexec -k -no-pass $DOMAIN/$USER@$DCHOST
```

> [!tip] The pattern to notice
> NTLM → pass-the-hash; Kerberos → pass-the-ticket. Both exist because Windows authenticates with *derived material*, not plaintext. Stealing the derived material (hash or ticket) is enough.

---

## 7. Golden & Silver tickets — forging your own passes (know they exist)

These are **post-compromise** techniques — you need to already hold a powerful key. For OSCP, understand the concept; you'll rarely *need* them, but they explain why `krbtgt` matters.

> [!example] Golden Ticket — forge any TGT
> The TGT is encrypted with the **krbtgt key**. If you've stolen the krbtgt hash (e.g. via DCSync), you hold the key the KDC uses to seal *every* TGT. So you can **forge a TGT for anyone — including a Domain Admin who doesn't even exist yet** — and the whole domain will honour it. It's total, persistent domain control. (You already own the domain by the time you can do this; it's persistence/flex, not the path in.)

> [!example] Silver Ticket — forge a TGS for one service
> If you've cracked/stolen a **single service account's key**, you can forge a **TGS for that one service** directly — skipping the KDC entirely (no step 1–3). Narrower than Golden (one service only) but stealthier, since the DC never sees the request.

> [!info] The through-line
> Golden = you hold the **krbtgt** key → forge the master ticket. Silver = you hold a **service** key → forge a service ticket. Same principle as roasting, run in reverse: roasting *cracks* a key out of a ticket; forging *uses* a key to mint a ticket.

---

## 8. Common Kerberos errors = concept reminders

> [!failure] When a Kerberos tool errors, read it as a hint
> - **`KRB_AP_ERR_SKEW` / clock skew too great** → your clock ≠ the DC's. `sudo ntpdate $DC_IP`. (Step 1 timestamps.)
> - **`KDC_ERR_C_PRINCIPAL_UNKNOWN`** → wrong username, or you used an IP where a hostname/SPN is required. Check `/etc/hosts`.
> - **`KDC_ERR_PREAUTH_REQUIRED`** → that account *does* require pre-auth (so it's **not** AS-REP roastable). Normal and expected for most accounts.
> - **`KDC_ERR_PREAUTH_FAILED`** → the password/hash you supplied is wrong.
> - **Kerberoast returns nothing** → no accounts have SPNs (or you lack a valid login). Not every domain is roastable.

---

## 9. Mental summary

> [!success] If you remember one thing, remember the keys
> - Kerberos = **authenticate once to the DC (get a TGT), trade it for per-service tickets (TGS)**.
> - Every ticket is **encrypted with some account's password-derived key**: TGT ← krbtgt key, TGS ← service account key, your proof ← your key.
> - **AS-REP roasting** (`18200`): pre-auth off → the KDC hands an unauthenticated you a blob encrypted with the *target's* key. Needs only usernames.
> - **Kerberoasting** (`13100`): any user may request a TGS → you get a blob encrypted with the *service account's* key. Needs any login; service accounts are weak and over-privileged.
> - **Golden/Silver**: hold the krbtgt/service key → *forge* tickets. Post-DA.
> - **Clock sync + hostnames in `/etc/hosts`** or none of it works.

---

### Related notes
- [[AD Concepts and Attack Flow]]
- [[NTLM Authentication]]
- [[AD Objects, Groups and Trusts]]
- [[Active Directory Playbook]]
