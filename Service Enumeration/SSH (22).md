---
tags: [oscp, services, ssh]
aliases: [SSH, Port 22, SSH enumeration]
---

# :LiLock: SSH (22)

Back to [[00 - Service Enumeration MOC]]

Secure Shell. Rarely the *initial* exploit, usually your **way in once you have creds or a key**. Also key for **tunneling/pivoting**.

## :LiSearch: Enumerate

```bash
nmap -p22 -sV -sC $TARGET

nmap -p22 --script ssh2-enum-algos,ssh-auth-methods,ssh-hostkey $TARGET

:: which auth methods are allowed
nmap -p22 --script ssh-auth-methods --script-args="ssh.user=root" $TARGET
```
> [!important] Check for SSH vulnerabilities
`searchsploit openssh <version>`

## :LiPlug: Connect and Use

```bash
:: Default port
ssh user@$TARGET

:: Non-default port
ssh user@$TARGET -p 2222

:: Key-based
ssh -i id_rsa user@$TARGET

:: Force password authentication
ssh user@$TARGET -o PreferredAuthentications=password

:: legacy server, "no matching host key" errors:
ssh -o HostKeyAlgorithms=+ssh-rsa -o PubkeyAcceptedKeyTypes=+ssh-rsa user@<TARGET>
```

## :LiTarget: Attack Vectors

- **Reused credentials** - a password/looted key from elsewhere.
- **Private key found** (`id_rsa`) on another service/box. `chmod 600` first.
- **Weak password + valid user** limited brute force.
- **Username enumeration** on old OpenSSH (CVE-2018-15473).

## :LiKeyRound: Key Handling

```bash
chmod 600 id_rsa

ssh -i id_rsa user@$TARGET

:: Crack encrypted key
ssh2john id_rsa > h ; john --wordlist=rockyou.txt h

:: Generate own SSH key pair and add it to the server
ssh-keygen -t ed25519
echo "<your_pub>" >> ~/.ssh/authorized_keys
```

## :LiKey: Password Attacks

```bash
hydra -l <user> -P rockyou.txt -t 4 ssh://<TARGET>

nxc ssh <TARGET> -u users.txt -p passwords.txt
```
> [!warning] Keep `-t` low (≤4); SSH drops too-many parallel connections. Try known/looted creds manually first.

## :LiGlobe: Tunneling / Pivoting

```bash
:: Local port forward: reach TARGET's internal service on your box
ssh -L 8080:127.0.0.1:8080 user@<TARGET>

:: Dynamic (SOCKS proxy) for proxychains
:: then set socks5 127.0.0.1 1080 in /etc/proxychains4.conf
ssh -D 1080 user@<TARGET>

:: Remote forward: expose your box's port on the target
ssh -R 9001:127.0.0.1:9001 user@<TARGET>
```

## :LiTriangleAlert: Common errors & fixes

> [!bug] `Permissions 0644 for 'id_rsa' are too open`
> `chmod 600 id_rsa`.

> [!bug] `no matching host key type found` / `no matching key exchange method`
> Old server. Add `-o HostKeyAlgorithms=+ssh-rsa -o KexAlgorithms=+diffie-hellman-group14-sha1` (adjust to the error).

> [!bug] Key rejected / falls back to password
> Wrong key for that user, or server disallows pubkey. Confirm the key's user, check `ssh -v` output. The matching `authorized_keys` must contain this key's public half.

> [!bug] `Connection refused` on 22 but nmap saw it
> SSH may be on a **non-standard port** — re-check your scan; use `-p <port>`.

## :LiWrench: Tools

`ssh`, `ssh2john`, `hydra`, `nxc ssh`, `nmap` NSE, `proxychains`.

## :LiRepeat: Next

- In as a user → [[00 - Linux PrivEsc MOC|Linux PrivEsc]]. Found keys/creds → reuse everywhere.
