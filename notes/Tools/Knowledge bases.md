A living index of external references, repos, and tools I use throughout my HTB journey. Each entry links out to the actual resource and has a short explanation of when and why to use it.

---
## Table of Contents
- [[Knowledge bases#PayloadsAllTheThings|PayloadsAllTheThings]]: Payload reference for common vuln types
- [[Knowledge bases#GTFOBins|GTFOBins]]: Unix binaries you can abuse for shells, file read/write and privesc when sudo, SUID or capabilities allow them

---
## PayloadsAllTheThings
**Link:** [github.com/swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)

A community-maintained repo of payloads and techniques for basically every common web and system vulnerability. Each folder is a vuln type with a README explaining the technique and listing ready-to-use payloads.

**When to use it:**

| You found...                        | Go to...                          |
| ----------------------------------- | --------------------------------- |
| XML input being parsed              | `XXE Injection/`                  |
| A template engine (Jinja2, Twig...) | `Server Side Template Injection/` |
| SQL input                           | `SQL Injection/`                  |
| File upload                         | `Upload Insecure Files/`          |
| Command injection point             | `Command Injection/`              |
| SSRF                                | `Server Side Request Forgery/`    |
| JWT token                           | `JSON Web Token/`                 |
| LFI/RFI                             | `File Inclusion/`                 |

> Always read the explanation, not just the payload — understanding why it works matters.

---
## GTFOBins
**Link:** [gtfobins.org](https://gtfobins.org/)

A curated list of Unix binaries that can be abused when they're reachable with more privilege than they should have: sudo rules, SUID/SGID bits, Linux capabilities, or restricted shells. Each page lists its techniques grouped by context (Sudo, SUID, Capabilities, Shell, File read, File write...), with the exact command for each.

**When to use it:**

| You found...                              | Go to...                                              |
| ----------------------------------------- | ----------------------------------------------------- |
| A binary in `sudo -l`                     | `gtfobins.org/gtfobins/<binary>/` → **Sudo**          |
| A SUID/SGID binary (`find / -perm -4000`) | `gtfobins.org/gtfobins/<binary>/` → **SUID**          |
| A binary with caps (`getcap -r /`)        | `gtfobins.org/gtfobins/<binary>/` → **Capabilities**  |
| A restricted shell or limited commands    | `gtfobins.org/gtfobins/<binary>/` → **Shell**         |

**Example ([[Backfire]]):** `sudo -l` showed `(root) NOPASSWD: /usr/sbin/iptables-save`. The GTFOBins page for `iptables-save` lists a **File write** technique: add a rule with a comment containing your data, then `iptables-save -f /path/to/output-file` writes the rules (and that comment) to any path. Pointed at `/root/.ssh/authorized_keys`, it becomes a root SSH key drop, see [[SSH key dropping]].

> Check that the technique applies to the privilege you actually have. Under `sudo`, the privileges are not dropped, so the file write runs as root.