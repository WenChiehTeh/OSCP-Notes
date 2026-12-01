---
tags: [oscp, services, http, web]
aliases: [HTTP, HTTPS, Port 80, Port 443, Web Enumeration]
---

# :LiGlobe: HTTP & HTTPS (80 / 443)

Back to [[00 - Service Enumeration MOC]]

Web is usually the **largest attack surface** on an OSCP box and really its own module. This note is the **enumeration starting point** — a map you expand into full web notes.

> [!note] Scope
> Web exploitation (SQLi, file upload, LFI/RFI, command injection, auth bypass, CMS exploits) is a big topic — keep dedicated notes for those. Here: how to enumerate a web service and decide where to dig.

## :LiSearch: First-pass enumeration
```bash
nmap -p80,443 -sV -sC <TARGET>

whatweb http://<TARGET>

:: headers: server, tech, redirects
curl -I http://<TARGET>

curl -sk https://<TARGET> | head
```
Note the **server + framework + versions** → `searchsploit`.

## :LiFolders: Directory & file brute forcing
```bash
feroxbuster -u http://<TARGET> -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt -x php,txt,html

gobuster dir -u http://<TARGET> -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -x php,txt,html

ffuf -u http://<TARGET>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

## :LiGlobe: Virtual hosts / subdomains
```bash
ffuf -u http://<TARGET> -H "Host: FUZZ.<domain>" -w subdomains.txt -fs <size_of_default>

gobuster vhost -u http://<domain> -w subdomains.txt --append-domain
```
> [!tip] If a site redirects to a hostname (e.g. `example.local`), add it to `/etc/hosts` and re-scan — vhost-only content is common.

## :LiWrench: Tech-specific
```bash
:: quick vuln/misconfig scan
nikto -h http://<TARGET>

:: CMS scanners
wpscan --url http://<TARGET> --enumerate u,ap,at

droopescan scan drupal -u http://<TARGET>

joomscan -u http://<TARGET>
```

## :LiTarget: What to look for
- **Login pages / admin panels** → default creds, SQLi, brute.
- **Upload features** → webshell (match server lang).
- **Parameters** → SQLi, LFI/RFI, command injection.
- **Version-specific CMS/plugin exploits** → `searchsploit`.
- **robots.txt, sitemap, comments, source** → hidden paths, creds.
- **Default/example pages** → framework identification.

## :LiTriangleAlert: Common errors & fixes

> [!bug] Dir brute returns everything as 200/301 (false positives)
> Filter by size/words/lines: ffuf `-fs <size>` / gobuster `--exclude-length`, or match codes with `-mc 200,301,302`. Calibrate against a known-404 first.

> [!bug] HTTPS cert errors with tools
> Add `-k` (curl), `--sslno-verify`/`-k` equivalents. For scanners, use the HTTP port if available.

> [!bug] Site needs a hostname (blank/forbidden by IP)
> Add the vhost to `/etc/hosts` and browse by name.

## :LiWrench: Tools
`feroxbuster`/`gobuster`/`ffuf`, `whatweb`, `nikto`, `wpscan`, `curl`, Burp Suite, `searchsploit`.

## :LiRepeat: Next
Creds found → reuse ([[00 - Password Attacks MOC|Password Attacks]], [[SSH (22)]], [[SMB (139-445)]]). Webshell/RCE → [[00 - Linux PrivEsc MOC|Linux PrivEsc]] / [[00 - Windows PrivEsc MOC|Windows PrivEsc]] (shell is often `www-data` / `iis apppool` → check `whoami /priv` for potatoes).
