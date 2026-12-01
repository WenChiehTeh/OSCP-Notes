---
tags: [oscp, password-attacks, wordlists, rules]
aliases: [Wordlists, Mutating Wordlists, Rules]
---

# 📖 Wordlists and Rules

Back to [[00 - Password Attacks MOC]]

Good guesses beat raw horsepower. Most exam passwords fall to a decent wordlist + rules, not pure brute force.

## Standard wordlists on Kali

```bash
/usr/share/wordlists/rockyou.txt        # the classic — gunzip rockyou.txt.gz first
/usr/share/wordlists/                    # fasttrack, dirb, etc.
/usr/share/seclists/                     # install: apt install seclists
```

> [!tip] SecLists is your friend
> - `SecLists/Passwords/` — leaked + common password lists
> - `SecLists/Usernames/` — username lists for spraying
> - `SecLists/Passwords/Common-Credentials/` — `10-million-password-list-top-*.txt` (great small-to-large tiers)

## Building a TARGET-SPECIFIC wordlist

> [!abstract] This is the OSCP skill that matters
> Generic lists miss passwords built from company/host names (`Company2024!`). Build custom lists from the target.

### CeWL — scrape the target website for words
```bash
cewl -d 3 -m 5 -w cewl-words.txt http://target.com
# -d depth, -m min word length, -w output
cewl -d 2 -m 6 --with-numbers -w cewl-words.txt http://target.com
```

### Collect usernames/words you enumerated
Add names, usernames, product names, dates, seasons found during enum.

## Mutating wordlists with RULES

Rules transform each word (add numbers, capitalize, leetspeak) so one base word becomes dozens of realistic guesses.

### Hashcat rules
```bash
# Built-in rule files live in /usr/share/hashcat/rules/
hashcat -m 0 hashes.txt rockyou.txt -r /usr/share/hashcat/rules/best64.rule
```

| Rule file | Use |
|-----------|-----|
| `best64.rule` | Fast, high-value default — start here |
| `rockyou-30000.rule` | Larger, broader coverage |
| `d3ad0ne.rule` / `dive.rule` | Aggressive, slow, thorough |

**Common rule functions** (one per line in a `.rule` file):
```
:        do nothing (keep original)
c        capitalize first letter
$1       append "1"
$!       append "!"
$2 $0 $2 $4   append "2024"
sa@ se3  leetspeak: a→@, e→3
```

Example custom rule — append a digit **and** a `!` (the `Password1!` pattern):
```
# season.rule
c $2 $0 $2 $4 $!     ->  Spring2024!
c $1 $!              ->  Summer1!
```
```bash
hashcat -m 1000 ntlm.txt base.txt -r season.rule
```

### John rules
```bash
# Use the built-in "Jumbo" rule sets
john --wordlist=rockyou.txt --rules=Jumbo hashes.txt
john --wordlist=rockyou.txt --rules=Single hashes.txt
```
Custom john rules go in `/etc/john/john.conf` under `[List.Rules:Name]`, invoked with `--rules=Name`.

## Mask attack = structured brute force

When you know the *pattern* (e.g., `Welcome` + 2 digits), a mask is far faster than a wordlist. → full syntax in [[04 - Cracking with Hashcat and John]]

```bash
# ?u uppercase ?l lower ?d digit ?s special ?a all
hashcat -m 1000 ntlm.txt -a 3 'Welcome?d?d'
```

## Combinator & hybrid

```bash
# Hybrid: wordlist + appended mask (word followed by 3 digits)
hashcat -m 0 hashes.txt rockyou.txt -a 6 '?d?d?d'
# Hybrid: prepended mask + wordlist
hashcat -m 0 hashes.txt -a 7 '?d?d?d' rockyou.txt
```

> [!tip] OSCP default recipe
> `rockyou.txt` + `best64.rule` cracks a large share of exam hashes. If that fails and you know a pattern, switch to a **mask**. Build a **cewl** list for app-specific passwords.

Next → [[03 - Network Service Attacks (Online)]] for live services, or [[04 - Cracking with Hashcat and John]] for offline cracking.
