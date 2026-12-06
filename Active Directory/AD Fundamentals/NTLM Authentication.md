---
tags:
  - oscp
  - active-directory
  - concepts
  - authentication
  - ntlm
aliases:
  - NTLM
  - NT hash
  - Pass-the-Hash
  - NetNTLM
  - Responder
created: 2026-12-03
---

# NTLM Authentication — How It Works & Why It Leaks

> [!abstract] Why this note exists
> NTLM is the old Windows authentication protocol, and understanding it unlocks three of your most reliable AD moves: **pass-the-hash**, **cracking captured hashes**, and **NTLM relay**. The whole thing rests on one idea — *in Windows, the password's hash is the credential.* Get that and the rest follows.
> Commands live in [[Active Directory Playbook]] and [[Shells, Transfers and Commands Cheatsheet]]; this note is the *why*. Kerberos (the newer protocol) is in [[Kerberos Authentication]].

---

## 1. The one idea: the hash *is* the password

When you set a Windows password, Windows doesn't store the password. It stores the **NT hash** — the password put through a hash function (MD4 of the password encoded as UTF-16LE). Example: `Password1` → `64f12cddaa88057e06a81b54e73b949b`.

> [!important] The consequence that drives everything
> Because authentication is built around proving you know the hash (not the plaintext), **holding the NT hash is as good as holding the password.** You can authenticate with the hash directly and never need to crack it. This is **pass-the-hash**, and it's why "I only have a hash, not the password" is rarely a blocker.

> [!note] NT hash vs "NTLM" vs LM
> - **NT hash** (a.k.a. NTLM hash) — the modern stored hash. MD4-based, **unsalted**, fast to attack. This is what you pass and what you crack (hashcat mode `1000`).
> - **LM hash** — an ancient, badly-broken predecessor. Disabled on modern systems; if you ever see `aad3b435b51404ee...` it's the empty LM placeholder — ignore it.
> - A dumped credential is written `LMhash:NThash`, e.g. `aad3b435...:64f12cdd...`. You only care about the right-hand side.

---

## 2. Where the hashes live (your loot targets)

Knowing where hashes are stored tells you what to grab on each host.

> [!note] The three stores
> - **SAM** (`C:\Windows\System32\config\SAM`) — **local** account hashes on a single machine (the local Administrator, local users). Locked while Windows runs, so you save the registry hives and extract offline. Gets you *local* admin, often reusable elsewhere.
> - **LSASS** (a running process in memory) — the hashes/tickets/sometimes plaintexts of **everyone currently or recently logged into this box**. This is the gold: a normal workstation may hold a Domain Admin's session. Dumped with mimikatz/comsvcs/secretsdump.
> - **NTDS.dit** (on the DC only) — the **entire domain's** hashes. Reading this = domain over. You reach it via DCSync or by dumping the DC directly.

> [!tip] The looting instinct
> On any box you control: pull the **SAM** (local creds, likely reused) and dump **LSASS** (other users' creds — possibly more privileged than you). Every hash found → try it everywhere (the sweep in [[Active Directory Playbook]]).

---

## 3. The handshake: NTLM challenge-response

When you log into a remote service with NTLM, your plaintext (and even your stored NT hash) never crosses the wire. Instead a three-step **challenge-response** runs:

> [!example] The three messages
> 1. **NEGOTIATE** — client: "I'd like to authenticate with NTLM."
> 2. **CHALLENGE** — server: "Here's a random number (the challenge/nonce)."
> 3. **AUTHENTICATE (response)** — client encrypts/HMACs that challenge using its **NT hash** and sends the result back. The server (or the DC behind it) does the same calculation and compares. Match = you're in.

> [!info] Why it's built this way
> The random challenge changes every time, so the response is different every time — an attacker who sniffs one exchange can't simply replay it, and the NT hash itself is never transmitted. The server is really asking "prove you know the hash **without showing it to me**."

### The thing that goes over the wire: NetNTLM
The response in step 3 is called a **NetNTLM** message — **NetNTLMv1** (weak, rare) or **NetNTLMv2** (the norm). This is distinct from the NT hash:

> [!warning] NT hash vs NetNTLMv2 — do not confuse them
> - **NT hash** — the stored credential. Can be **passed** (pass-the-hash) and cracked fast (mode `1000`).
> - **NetNTLMv2** — a per-session response derived from the NT hash **plus** the server's random challenge. It **cannot be passed** (it's tied to that one challenge) and cracks slower (mode `5600`). You either **crack** it offline to recover the plaintext, or **relay** it live (see §5).

---

## 4. Capturing NetNTLMv2 — Responder & poisoning

You don't always have to be a man-in-the-middle to capture a response. Windows is chatty: when a machine fails to resolve a name (a typo'd share, a dead hostname), it falls back to broadcast protocols (**LLMNR / NBT-NS / mDNS**) asking "does anyone know who `\\fileshrv` is?"

> [!example] The poisoning move
> **Responder** answers "yes, that's me!" The victim then tries to authenticate to *you*, sending you a NetNTLMv2 response for whatever account it's running as. You now have crackable material — with zero credentials to start.
> ```bash
> :: Listen and answer LLMNR/NBT-NS/mDNS poisoning requests; captured hashes land in Responder's logs
> sudo responder -I tun0
> ```

> [!note] What you can and can't do with the capture
> - **Crack it** offline (mode `5600`) to recover the plaintext → then it's a normal credential.
> - **Relay it** (§5) without cracking, if the account is admin somewhere.
> - You **cannot** pass-the-hash a NetNTLMv2 — it's not an NT hash.

---

## 5. NTLM relay — using a response without cracking

If you can't (or don't want to) crack the captured response, you can **relay** it: forward the victim's authentication straight to *another* server in real time. You're a middleman who passes the proof along, and the far server authenticates *the victim's* session for you.

> [!example] The idea
> Victim authenticates to you → you immediately forward that live authentication to `TARGET` → `TARGET` accepts it → you get access **as the victim**, often admin, without ever knowing a password or hash.
> ```bash
> :: Relay captured auth to a list of targets; dumps SAM where the relayed account is local admin
> impacket-ntlmrelayx -tf targets.txt -smb2support
> ```

> [!danger] The one requirement: SMB signing must be OFF on the target
> Relay only works where the destination doesn't enforce **SMB signing**. DCs enforce it by default; many member servers don't. Find unsigned hosts first:
> ```bash
> :: Flag hosts where SMB signing is not required (relay candidates)
> nxc smb targets.txt --gen-relay-list relay_targets.txt
> ```
> Also: you can't usefully relay an account back to the same machine it came from (that's mitigated) — relay it *elsewhere*.

> [!info] OSCP relevance
> Responder + relay is more of a lab/AD-concept skill than a guaranteed exam path, but knowing *why* it works (unsigned SMB + NetNTLMv2 can't be passed, only cracked or relayed) is the kind of understanding that stops you reaching for the wrong tool.

---

## 6. Pass-the-hash — authenticating with the hash directly

Because the NT hash is the credential, almost every remote-access tool accepts a hash in place of a password:

> [!example] Pass-the-hash in practice
> ```bash
> :: Validate / sweep with a hash instead of a password (note the -H flag)
> nxc smb targets.txt -u Administrator -H 64f12cddaa88057e06a81b54e73b949b --continue-on-success
>
> :: Get a shell with the hash (WinRM)
> evil-winrm -i $TARGET -u Administrator -H 64f12cddaa88057e06a81b54e73b949b
>
> :: Impacket exec with the hash (the empty LM half + colon is fine)
> impacket-psexec Administrator@$TARGET -hashes :64f12cddaa88057e06a81b54e73b949b
> ```

> [!tip] When you'd crack vs pass
> - Have an **NT hash** and just need access → **pass it**, don't waste time cracking.
> - Need the **plaintext** (to spray against *other* accounts, or to RDP where only a password field exists, or because policy differs) → crack it (mode `1000`).
> - Have a **NetNTLMv2** capture → you have no choice: **crack** (mode `5600`) or **relay**.

---

## 7. Cracking reference (what mode for what)

> [!quote] hashcat modes you'll actually use with NTLM-family hashes
> | What you captured | hashcat mode | Notes |
> |---|---|---|
> | NT hash (from SAM/LSASS/NTDS) | `1000` | Fast. But usually you'd pass it, not crack it. |
> | NetNTLMv2 (Responder) | `5600` | Slower; the only option besides relay. |
> | NetNTLMv1 | `5500` | Rare; very weak, can even be downgraded to NT. |
> ```bash
> :: Crack an NT hash
> hashcat -m 1000 nt.hash /usr/share/wordlists/rockyou.txt
>
> :: Crack a captured NetNTLMv2
> hashcat -m 5600 netntlmv2.hash /usr/share/wordlists/rockyou.txt
> ```

---

## 8. Mental summary

> [!success] Hold these five facts and NTLM is yours
> 1. Windows stores the **NT hash**, not the password — so the **hash is the credential** (→ pass-the-hash).
> 2. Remote auth is a **challenge-response**; the hash never crosses the wire, the per-session **NetNTLMv2** response does.
> 3. A **NetNTLMv2 ≠ an NT hash**: it can't be passed, only **cracked** (5600) or **relayed**.
> 4. **Responder** harvests NetNTLMv2 by answering broadcast name lookups; **relay** reuses it live against **SMB-signing-off** hosts.
> 5. Hashes live in **SAM** (local), **LSASS** (logged-in users — the gold), and **NTDS.dit** (whole domain, on the DC).

---

### Related notes
- [[AD Concepts and Attack Flow]]
- [[Kerberos Authentication]]
- [[Active Directory Playbook]]
- [[Shells, Transfers and Commands Cheatsheet]]
