---
tags: [oscp, active-directory, concepts, authentication, kerberos]
aliases: [Kerberos, TGT, TGS, Kerberoasting, AS-REP Roasting, Golden Ticket, Silver Ticket]
---

# :LiTicket: Kerberos Authentication

Back to [[00 - Concepts MOC]]

Kerberos is AD's default auth protocol and the source of your best low-priv attacks: AS-REP roasting, Kerberoasting, and (post-DA) Golden/Silver tickets. Understand the ticket flow once and you can derive every one of them. Commands: [[02 - Credential Access]].

## :LiHelpCircle: The Problem It Solves

NTLM makes every server check with the DC on each connection. Kerberos is smarter: **prove yourself to the DC once, get a reusable pass (a ticket), and show that pass to services** - which trust it without calling the DC.

> [!info] The theme-park analogy
> Show ID at the gate, get a **wristband** (the **TGT**). At each ride, show the wristband for a **ride ticket** (a **TGS**, good for one service). Hand the ride ticket to the operator (the service). The gate and ticket booth are the **DC**.

## :LiUsers: The Cast

- **KDC** - runs on the DC. Two parts: the **AS** (gate, issues TGTs) and the **TGS** (booth, trades a TGT for service tickets)
- **Client** - you
- **Service** - what you want to reach, named by its **SPN** (e.g. `MSSQL/db01.corp.local`)

> [!important] The secret sauce - long-term keys
> Every account has a key derived from its password hash, and the KDC knows them all. Your TGT is encrypted with the **krbtgt key** (only the KDC can read it); each TGS is encrypted with the **service account's key**. Every roasting attack is just grabbing one of these blobs and brute-forcing the password behind the key that sealed it.

## :LiListOrdered: The Flow

1. **AS-REQ** - you ask the AS to let you in, proving it is you with a **timestamp encrypted with your key** (this is **pre-authentication**)
2. **AS-REP** - the AS returns a **TGT** (encrypted with the krbtgt key) and a session key
3. **TGS-REQ/REP** - you present the TGT and name an **SPN**; the TGS returns a **TGS ticket** encrypted with that service account's key
4. **AP-REQ** - you hand the TGS to the service, which decrypts it and logs you in, never contacting the DC

Two facts fall out: your **clock** must match the DC (timestamps), and tickets are for **hostnames/SPNs, not IPs**.

## :LiTimer: AS-REP Roasting (Abuses Step 1)

Pre-auth stops strangers requesting login material. If an account has **pre-auth disabled**, the AS hands you its AS-REP blob (encrypted with that account's key) **without you proving anything**. Crack it offline.

- Needs only a **username list**, no creds #important
- hashcat mode **18200**
- In one line: pre-auth off means the KDC gives crackable material to an unauthenticated stranger

## :LiTicketCheck: Kerberoasting (Abuses Step 3)

Any authenticated user may request a service ticket, and that TGS is **encrypted with the service account's key**. Take it offline and brute-force the password.

- Needs **any valid login**; targets accounts with an **SPN** (service accounts - often weak and over-privileged) #important
- hashcat mode **13100**
- In one line: any user can harvest a crackable hash of any service account

| | AS-REP Roasting | Kerberoasting |
| --- | --- | --- |
| Abuses | pre-auth disabled | any user can request a TGS |
| Needs creds? | No (just usernames) | Yes (any login) |
| Targets | pre-auth-off accounts | accounts with an SPN |
| hashcat | 18200 | 13100 |

## :LiTicketsPlane: Pass-The-Ticket

A ticket can be reused like a hash. Steal a TGT/TGS (or a `.ccache`) and inject it:

```bash
export KRB5CCNAME=/path/ticket.ccache
impacket-psexec -k -no-pass $DOMAIN/$USER@$DCHOST
```

NTLM has pass-the-hash; Kerberos has pass-the-ticket. Both reuse derived material, not plaintext.

## :LiCrown: Golden And Silver Tickets (Post-Compromise)

- **Golden Ticket** - with the **krbtgt** hash you hold the key that seals every TGT, so you forge a TGT for anyone. Total, persistent control.
- **Silver Ticket** - with one **service account's** key you forge a TGS for that one service, skipping the KDC. Narrower but stealthier.

Roasting cracks a key out of a ticket; forging uses a key to mint one.

## :LiTriangleAlert: Common Errors As Hints

> [!bug] `KRB_AP_ERR_SKEW` / clock skew
> Your clock differs from the DC. `sudo ntpdate $DC`.

> [!bug] `KDC_ERR_C_PRINCIPAL_UNKNOWN`
> Wrong username, or you used an IP where a hostname is required. Check `/etc/hosts`.

> [!bug] `KDC_ERR_PREAUTH_REQUIRED`
> That account requires pre-auth, so it is **not** AS-REP roastable. Normal for most accounts.

## :LiSummary: In Short

- Authenticate once (TGT), trade it for per-service tickets (TGS)
- Every ticket is encrypted with some account's password-derived key
- AS-REP roast (18200): pre-auth off, needs only usernames
- Kerberoast (13100): any login, targets SPN accounts
- Golden/Silver: hold the krbtgt/service key and forge tickets
- Clock sync and hostnames in `/etc/hosts` or none of it works

## :LiRepeat: Next

- Do the roasting: [[02 - Credential Access]]
- Hashes and pass-the-hash: [[NTLM Authentication]]
