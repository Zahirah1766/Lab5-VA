# Lab 5: Simple CTF (Individual)

**Name:** Zahirah
**Class:** IKB21004 / IKB21403 — Vulnerability Analysis (L01-B04)
**Target:** TryHackMe "Simple CTF" room (deployed machine; deliberately vulnerable training target)
**Attacker:** TryHackMe browser-based AttackBox (`root@ip-10-48-130-206`)

> **Scope and safety:** All testing was done against a machine deployed specifically for this TryHackMe room. No real or production system was targeted.

---

## Table of Contents
- [Summary](#summary)
- [Target Setup (Victim)](#target-setup-victim)
- [Own Host Setup (Attacker)](#own-host-setup-attacker)
- [Methodology](#methodology)
- [Findings & Evidence](#findings--evidence)
- [Limitations / Interpretation](#limitations--interpretation)
- [Conclusion](#conclusion)

---

## Summary

| # | Stage | Tool | Evidence |
|---|-------|------|----------|
| 1 | Host/port discovery | `nmap` | Figures 1–3 |
| 2 | Service enumeration | `nmap -sV`, directory brute force | Figures 4–6 |
| 3 | CMS fingerprinting & vulnerability research | Page footer, Google | Figures 7–8 |
| 4 | Exploitation (CMS SQL injection, CVE-2019-9053) | *(your commands — see note)* | Figures 9–10 |
| 5 | Initial foothold as `mitch` | *(your commands — see note)* | Figure 11 |
| 6 | Privilege escalation | `sudo -l`, `vim` (GTFOBins) | Figure 12 |
| 7 | Root flag captured | `cat root.txt` | Figure 13 |

---

## Target Setup (Victim)

The "Simple CTF" room was deployed from TryHackMe, which assigns the target machine its own IP address on the TryHackMe lab network.

<!-- NOTE TO ZAHIRAH: add a line or screenshot here showing the "Deploy" step
     and the IP TryHackMe actually gave you, if you have one. -->

---

## Own Host Setup (Attacker)

Unlike Lab 4, this attack was carried out from TryHackMe's own browser-based **AttackBox** (hostname `ip-10-48-130-206`) rather than a locally hosted Kali VM, so no separate VPN or network setup was needed on my end — TryHackMe placed the AttackBox on the same network as the target.

---

## Methodology

### Stage 1: Host and port discovery

The first scan was run against `10.48.130.90`:

```bash
nmap -sC -sV -oN initial_scan.txt 10.48.130.90
```

![nmap -sC -sV scan reporting the host as down](./screenshots/01-nmap-initial-scan-down.png)

*Figure 1: Nmap reports "Host seems down" and 0 hosts scanned.*

A follow-up all-ports scan with ping disabled was tried against the same address:

```bash
nmap -Pn -p- 10.48.130.90
```

![nmap -Pn -p- scan, also reporting 0 hosts up](./screenshots/02-nmap-pn-allports-down.png)

*Figure 2: Still 0 hosts up even with `-Pn`, which strongly suggested the wrong IP address was being scanned rather than a genuinely firewalled host.*

<!-- NOTE TO ZAHIRAH: what was the correct IP, and how did you find it
     (re-checked the room page, redeployed, etc.)? The gobuster scan below
     was run against 10.48.176.226, so that appears to be the real target —
     worth a sentence here confirming that. -->

Scanning the correct target address returned three open ports:

```
PORT STATE SERVICE
21/tcp  open  ftp
80/tcp  open  http
2222/tcp open  EtherNetIP-1
```

![Port scan results showing 21/ftp, 80/http, 2222/EtherNetIP-1](./screenshots/03-nmap-ports-21-80-2222.png)

*Figure 3: Three open ports. Nmap's generic guess of "EtherNetIP-1" for port 2222 turned out to be wrong, confirmed in the next step.*

A version scan against port 2222 identified it correctly as SSH, not EtherNet/IP:

```bash
nmap -sV -p 2222 <target-ip>
```

![Version scan identifying 2222/tcp as OpenSSH 7.2p2 Ubuntu](./screenshots/04-nmap-sV-ssh-2222.png)

*Figure 4: Port 2222 is actually `OpenSSH 7.2p2 Ubuntu`. SSH was moved off the default port 22, which is why Nmap's quick guess missed it.*

**Interpretation:** FTP (21), HTTP (80), and an SSH service on a non-standard port (2222) make up the full attack surface. The web service on port 80 was investigated next, since it's usually the richest target.

### Stage 2: Service enumeration

Port 80 served the Apache default placeholder page rather than a custom site:

![Apache2 Ubuntu default page](./screenshots/05-apache-default-page.png)

*Figure 5: The default "It works!" Apache page — nothing custom is visible at the web root, so hidden directories needed to be found.*

A directory brute-force scan was run against the web root:

```bash
gobuster dir -u http://10.48.176.226/ -w <wordlist> -x php,aspx,jsp,html,js -t 25
```

![Gobuster output showing /simple discovered and /server-status returning 403](./screenshots/06-gobuster-simple-found.png)

*Figure 6: `/simple` returns a 301 redirect to `/simple/`, revealing a hidden application directory. `/server-status` returns 403 (forbidden, but present).*

### Stage 3: CMS fingerprinting and vulnerability research

Visiting `/simple/` led to a CMS-powered site. The page footer disclosed the CMS name and version:

![CMS Made Simple footer showing the version string](./screenshots/07-cms-footer-version.png)

*Figure 7: The footer reads "This site is powered by CMS Made Simple version [x.x.x]", directly disclosing the CMS and its version to any visitor.*

Searching for that exact version turned up a known vulnerability:

![Google search for the CMS version returning an Exploit-DB result for CVE-2019-9053](./screenshots/08-google-search-cve.png)

*Figure 8: CMS Made Simple versions before 2.2.10 are affected by **CVE-2019-9053**, a SQL injection vulnerability (Exploit-DB listing shown).*

### Stage 4: Exploitation — CMS Made Simple SQL Injection (CVE-2019-9053)

<!-- NOTE TO ZAHIRAH: this is the section I can't write for you — I don't know
     which tool you used to run the exploit. Please fill in:
     - The exact command (e.g. `searchsploit -m 46635` then `python3 46635.py <target> 10`,
       or a Metasploit module name/options if you used msfconsole)
     - What the exploit actually returned (e.g. an admin username + salted
       password hash dumped from the database)
     - Whether you cracked the hash (tool + wordlist, e.g. hashcat/john), and
       what the cracked credential was used for next
     Once I have that, I'll write this section properly instead of leaving
     this note in the final report. -->

The CMS admin login page was reached at `/simple/admin/login.php`:

![CMS Made Simple admin login page](./screenshots/09-cms-login-page.png)

*Figure 9: The CMS Made Simple admin login prompt.*

Using the credentials obtained above, the admin dashboard was accessed successfully:

![CMS Made Simple admin dashboard after successful login](./screenshots/10-cms-admin-dashboard.png)

*Figure 10: Authenticated access to the CMS Made Simple admin panel, confirming the credentials recovered via the SQL injection were valid.*

### Stage 5: Initial foothold on the host

<!-- NOTE TO ZAHIRAH: same gap as above — how did admin-panel access (or the
     cracked credential) turn into an actual shell on the box as the user
     "mitch"? Common paths here are (a) the CMS admin panel's file manager
     used to upload a PHP web shell, or (b) the cracked CMS password reused
     to log in directly over SSH on port 2222 as mitch
     (`ssh -p 2222 mitch@<target-ip>`). Tell me which one it was (and whether
     the FTP port 21 you found in Stage 1 played a role, e.g. an anonymous
     login with a hint file) and I'll write the real steps here. -->

Once on the box as `mitch`, the user flag was retrieved:

```bash
ls
cat user.txt
```

![Terminal showing user.txt retrieved: "G00d j0b, keep up!"](./screenshots/11-user-flag.png)

*Figure 11: `user.txt` successfully read, confirming a valid foothold as `mitch`.*

### Stage 6: Privilege escalation

Checking what the current user could run as root:

```bash
sudo -l
```

![sudo -l output showing mitch can run /usr/bin/vim as root with NOPASSWD](./screenshots/12-sudo-l-vim.png)

*Figure 12: `mitch` can run `/usr/bin/vim` as root with `NOPASSWD`, meaning no password is required. `vim` is a well-known GTFOBins entry: because it can execute shell commands, this is a direct path to a root shell.*

This was escalated using vim's `:!` command to spawn a shell as root:

```bash
sudo vim -c ':!/bin/bash'
```

### Stage 7: Root flag

```bash
cd /root
ls
cat root.txt
```

![Root shell reading root.txt: "W3ll d0n3. You made it!"](./screenshots/13-root-flag.png)

*Figure 13: Root access confirmed, with `root.txt` successfully read.*

---

## Findings & Evidence

### Finding 1 — CMS version disclosure leading to a known SQL injection (CVE-2019-9053)

| | |
|---|---|
| **Risk** | High |
| **CWE** | CWE-89 (SQL Injection), CWE-200 (Information Exposure) |

**Evidence:** The CMS footer (Figure 7) discloses the exact product and version running on the server to any unauthenticated visitor. That version is affected by a public, pre-authentication SQL injection vulnerability (Figure 8), which was used to recover admin credentials.
**Impact:** Version disclosure removes the need for an attacker to guess or blind-test the software version — it hands them the exact CVE to look up. Combined with an outdated, vulnerable CMS version, this gave full admin-level access to the site.
**Remediation:** Update CMS Made Simple past 2.2.10, remove or genericize version strings from public-facing templates, and apply a web application firewall rule against SQL injection patterns as defense in depth.

### Finding 2 — Credential reuse / weak foothold credential

<!-- NOTE TO ZAHIRAH: fill in once Stage 4/5 is confirmed — was the same
     password used for both the CMS admin account and the mitch SSH account?
     That's the usual story in this room and would be Finding 2 if so. -->

### Finding 3 — Dangerous `sudo` configuration (GTFOBins: vim)

| | |
|---|---|
| **Risk** | High |
| **CWE** | CWE-250 (Execution with Unnecessary Privileges) |

**Evidence:** `sudo -l` (Figure 12) shows `mitch` can run `/usr/bin/vim` as root without a password. `vim` supports executing arbitrary shell commands via `:!`, so this is equivalent to granting `mitch` unrestricted root access.
**Impact:** Any account compromised as `mitch` — regardless of how it was obtained — leads directly and trivially to full root compromise.
**Remediation:** Never grant `NOPASSWD` sudo rights to an editor, interpreter, or any binary listed on GTFOBins. If `vim` access is genuinely required, restrict it with a wrapper that disables shell escapes, or use `sudoedit` instead of `sudo vim`.

---

## Limitations / Interpretation

- **Initial IP was wrong.** The first two Nmap scans (Figures 1–2) targeted `10.48.130.90` and found nothing, even with `-Pn`. The working scans were against a different address, so the first attempts cost time rather than revealing anything about the target itself.
- **Service misidentification by Nmap.** Nmap's default guess for port 2222 ("EtherNetIP-1") was wrong; a targeted `-sV` scan was needed to correctly identify it as SSH (Figure 4). This is a reminder not to trust Nmap's fast guesses on non-standard ports without confirming.
- **Exploitation and foothold steps are not fully documented here yet.** <!-- remove this bullet once the two NOTE sections above are filled in --> The move from "admin panel access" to "shell as mitch" needs to be written up from what was actually run, rather than assumed.
- **FTP (port 21) was discovered but its role isn't established above.** If it was used (e.g. an anonymous login revealing a hint), it belongs in Stage 1 or Stage 5 rather than being left as an unused finding.
- **No automated vulnerability scanner was run** (e.g. no Nikto/WPScan-equivalent pass) — enumeration relied on manual inspection (footer text) and a single directory brute-force pass, so other hidden paths may exist that weren't found.

---

## Conclusion

Starting from a three-port attack surface (FTP, HTTP, and SSH on a non-standard port), directory brute-forcing uncovered a CMS Made Simple installation whose footer disclosed a version vulnerable to a known, pre-authentication SQL injection (CVE-2019-9053). <!-- finish this sentence once Stages 4-5 are confirmed --> This was used to [gain admin access / recover credentials], which led to a foothold as the user `mitch`. A dangerously permissive `sudo` rule then allowed immediate escalation to root via `vim`, completing full compromise of the machine and both flags.
