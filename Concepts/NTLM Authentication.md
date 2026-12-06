---
tags: [oscp, active-directory, concepts, authentication, ntlm]
aliases: [NTLM, NT hash, Pass-the-Hash, NetNTLM, Responder]
---

# :LiHash: NTLM Authentication

Back to [[00 - Concepts MOC]]

NTLM is the old Windows authentication protocol. Understanding it unlocks pass-the-hash, cracking captured hashes, and relay. It all rests on one idea: in Windows, the password's hash is the credential. Commands: [[02 - Credential Access]], [[04 - Lateral Movement]].

## :LiKey: The One Idea - The Hash Is The Password

Windows does not store your password; it stores the **NT hash** (MD4 of the password). Because authentication proves you know the hash, not the plaintext, **holding the NT hash is as good as the password.** You authenticate with it directly and never crack it. That is **pass-the-hash**.

- **NT hash** - the modern stored hash, unsalted, fast to attack (hashcat `1000`). This is what you pass and crack.
- **LM hash** - ancient, broken, disabled. `aad3b435b51404ee...` is the empty placeholder - ignore it.
- A dump reads `LMhash:NThash` - you only care about the right-hand side.

## :LiDatabase: Where The Hashes Live

- **SAM** (`C:\Windows\System32\config\SAM`) - **local** account hashes on one machine. Gets you local admin, often reused elsewhere.
- **LSASS** (memory) - hashes/tickets/plaintexts of **everyone logged into this box**. The gold: a normal workstation may hold a Domain Admin's session. #important
- **NTDS.dit** (DC only) - the **entire domain's** hashes. Reach it via DCSync or a backup.

## :LiHandshake: The Challenge-Response

Your plaintext (and even your NT hash) never crosses the wire:

1. **Negotiate** - client: "let me use NTLM"
2. **Challenge** - server: "here is a random number"
3. **Response** - client encrypts that challenge with its **NT hash** and sends it back; the server (or DC) checks it

The response is called **NetNTLM** (v1 rare, v2 normal). This is **not** the NT hash.

> [!warning] NT hash vs NetNTLMv2 - do not confuse them
> The **NT hash** can be passed (pass-the-hash) and cracks fast (`1000`). **NetNTLMv2** is per-session (hash + the server's challenge): it **cannot be passed**, only **cracked** (`5600`) or **relayed**.

## :LiSatelliteDish: Capturing NetNTLMv2 (Responder)

When a machine fails to resolve a name it broadcasts (LLMNR/NBT-NS/mDNS) asking who that host is. **Responder** answers "that's me", the victim authenticates to you, and you capture its NetNTLMv2 - with no creds to start.

```bash
sudo responder -I tun0
```

Then **crack** it (`5600`) or **relay** it. You cannot pass-the-hash a NetNTLMv2.

## :LiArrowLeftRight: NTLM Relay

Forward a captured authentication straight to another server in real time; the far server authenticates the victim's session for you.

```bash
impacket-ntlmrelayx -tf targets.txt -smb2support
```

> [!warning] SMB signing must be OFF on the target
> DCs enforce signing; many member servers do not. Find unsigned hosts: `nxc smb targets.txt --gen-relay-list relay.txt`. On OSCP, relay is rarely the intended path, but know why it works.

## :LiKeyRound: Pass-The-Hash

Because the hash is the credential, almost every tool takes a hash:

```bash
nxc smb targets.txt -u Administrator -H <NTHASH> --continue-on-success

evil-winrm -i $TARGET -u Administrator -H <NTHASH>

impacket-psexec Administrator@$TARGET -hashes :<NTHASH>
```

- Have an NT hash and just need access: **pass it** #important
- Need the plaintext (web login, RDP, spraying): crack it (`1000`)
- Have a NetNTLMv2: crack (`5600`) or relay

## :LiSummary: In Short

- Windows stores the **NT hash**, so the hash is the credential (pass-the-hash)
- Remote auth is a **challenge-response**; the per-session **NetNTLMv2** crosses the wire, not the hash
- NetNTLMv2 cannot be passed - crack or relay
- Hashes live in **SAM** (local), **LSASS** (logged-in users), **NTDS.dit** (whole domain)

## :LiRepeat: Next

- Tickets and roasting: [[Kerberos Authentication]]
- Dumping and passing creds: [[02 - Credential Access]], [[04 - Lateral Movement]]
