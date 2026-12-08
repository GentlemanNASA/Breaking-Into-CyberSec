# Phase 2 — Operating Systems & Scripting (Days 21–40)

> **Goal:** Become fluent in the two operating systems you'll live in — Linux and Windows — plus Active Directory, and start automating with Bash and Python. By the end you can work the CLI, read logs, and write useful scripts.
>
> **Milestone project:** Project 2 — Python port scanner **or** log parser (Day 35–38).

---

## Day 21 — Linux intro & the CLI

- **Objective:** Navigate the Linux filesystem and run core commands.
- **Time:** ~2 hrs · *Minimum viable day:* `pwd, ls, cd, man` practice (~30 min).
- **Learn:** [TryHackMe — "Intro to Linux" room](https://tryhackme.com) [Free tier] · *Alt:* [Linux Journey (now hosted by LabEx)](https://labex.io/linuxjourney) [Free] · *Alt:* [Professor Messer — Linux basics](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Boot your Ubuntu/Kali VM. Practice: `pwd`, `ls -la`, `cd`, `man <cmd>`, `<cmd> --help`. Explore `/etc`, `/var`, `/home`, `/usr`. Find 3 config files in `/etc`.
- **Proof of work:** Command log in `notes/day-21-linux-cli.md`.
- **Key terms:** CLI, shell (bash), filesystem hierarchy, root, sudo, man page, `/etc` `/var` `/home` `/usr`.

---

## Day 22 — Linux file & text operations

- **Objective:** Create, edit, search, and pipe files like a pro.
- **Time:** ~2 hrs · *Minimum viable day:* `cat, grep, cp, mv, rm` practice (~30 min).
- **Learn:** [TryHackMe — Linux fundamentals rooms](https://tryhackme.com) [Free tier] · *Alt:* [Linux Journey — text processing (now hosted by LabEx)](https://labex.io/linuxjourney) [Free].
- **Hands-on:** Practice `cat`, `less`, `grep`, `find`, `cp`, `mv`, `rm`, `touch`, and a text editor (`nano`). Try piping and redirection: `ls | grep txt`, `grep pattern file > out.txt`.
- **Proof of work:** Exercise outputs in notes.
- **Key terms:** pipe (`|`), redirection (`>` `>>`), grep, find, glob, text editor, stdin/stdout.

---

## Day 23 — Linux permissions, users & processes

- **Objective:** Manage permissions, users, and processes.
- **Time:** ~2 hrs · *Minimum viable day:* decode `ls -l` output + `chmod` practice (~30 min).
- **Learn:** [TryHackMe — "Linux Fundamentals" rooms](https://tryhackme.com) [Free tier] · *Alt:* [Professor Messer — Linux permissions](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Decode `ls -l`. Practice `chmod 755/644`, `chown`, `whoami`, `id`, `ps aux`, `top`, `kill`. Create a user with `useradd` (in your VM).
- **Proof of work:** Permission exercises in notes.
- **Key terms:** rwx permissions, chmod, chown, UID/GID, process, PID, signal, cron, `sudo`.

---

## Day 24 — Linux services, logs & networking

- **Objective:** Manage services and read system logs.
- **Time:** ~2 hrs · *Minimum viable day:* `systemctl status` + read one log file (~30 min).
- **Learn:** [TryHackMe — Linux services & logs rooms](https://tryhackme.com) [Free tier] · *Alt:* [systemd / journalctl docs](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) [Free].
- **Hands-on:** `systemctl status ssh`, `journalctl -u ssh`, `tail -f /var/log/auth.log`. Start/stop a service. Run `ss -tuln` and `ip addr`.
- **Proof of work:** Log-reading notes with 3 interesting log lines explained.
- **Key terms:** systemd, service, journal, syslog, `/var/log`, daemon, `auth.log`, `syslog`.

---

## Day 25 — Linux scripting intro (Bash)

- **Objective:** Write your first Bash script.
- **Time:** ~2 hrs · *Minimum viable day:* write + run a 5-line script (~30 min).
- **Learn:** [TryHackMe — "Bash scripting" room](https://tryhackme.com) [Free tier] · *Alt:* [freeCodeCamp — Bash scripting](https://www.youtube.com/@freecodecamp) [Free].
- **Hands-on:** Write `sysinfo.sh` that prints hostname, date, IP, and disk usage, then appends it to a log file. `chmod +x sysinfo.sh` and run it.
- **Proof of work:** `sysinfo.sh` committed to GitHub.
- **Key terms:** shebang (`#!/bin/bash`), variable, conditional (`if`), loop, exit code, `chmod +x`, `$()` command substitution.

---

## Day 26 — Linux consolidation + Week 4 Checkpoint

- **Objective:** Consolidate Linux skills and start OverTheWire Bandit.
- **Time:** ~2 hrs · *Minimum viable day:* Bandit levels 0–3 (~30 min).
- **Learn:** Review your Day 21–25 notes [Free] · [OverTheWire — Bandit](https://overthewire.org/wargames/bandit/) [Free].
- **Hands-on:** SSH into Bandit and complete levels 0–5. Week 4 quiz (below).
- **Proof of work:** Bandit progress + quiz answers in notes.
- **Key terms:** (review) — note any command you had to look up.

### Week 4 Checkpoint (Days 21–26)

**Quiz:**

1. What does `ls -la` show that `ls` doesn't?
2. Decode `-rwxr-xr-x` — who can do what?
3. What's the difference between `>` and `>>`?
4. What command restarts a service with systemd?
5. Where are most Linux log files stored?
6. What does a shebang do?

<details><summary>Answers</summary>

1. `-a` shows hidden files (starting with `.`); `-l` shows long format (permissions, size, date).
2. Owner: read/write/execute. Group: read/execute. Others: read/execute.
3. `>` overwrites the file. `>>` appends to it.
4. `sudo systemctl restart <service>`
5. `/var/log` (e.g., `/var/log/auth.log`, `/var/log/syslog`).
6. It tells the system which interpreter to use to run the script (e.g., `#!/bin/bash`).

</details>

**Mini-project:** Turn `sysinfo.sh` into a small **system-audit script** (checks open ports, failed logins, disk). Commit it.

**Reflection prompt:** Which Linux commands still feel shaky? Add them to a "commands to drill" list.

**Rest/light day:** Re-run your audit script and read its output. No new material.

---

## Day 27 — Linux hardening & common services

- **Objective:** Secure a Linux box and understand SSH and web services.
- **Time:** ~2 hrs · *Minimum viable day:* disable SSH password auth (~30 min).
- **Learn:** [TryHackMe — "Linux Hardening" room](https://tryhackme.com) [Free tier] · *Alt:* [Mozilla OpenSSH security guidelines](https://infosec.mozilla.org/guidelines/openssh) [Free] · [`sshd_config` manual page](https://man.openbsd.org/sshd_config) [Free].
- **Hands-on:** Harden SSH in your Ubuntu VM: disable password auth (key-only), change the port, disable root login. Check open ports with `ss -tuln` before and after.
- **Proof of work:** Hardening checklist in notes.
- **Key terms:** SSH, key-based auth, hardening, attack surface, least privilege, `sshd_config`.

---

## Day 28 — Windows internals intro

- **Objective:** Navigate Windows and understand its architecture.
- **Time:** ~2 hrs · *Minimum viable day:* explore Task Manager + Control Panel (~30 min).
- **Learn:** [TryHackMe — "Windows Fundamentals" room](https://tryhackme.com) [Free tier] · *Alt:* [Microsoft Learn — Windows basics](https://learn.microsoft.com) [Free].
- **Hands-on:** Boot your Windows eval VM. Explore File Explorer, Task Manager (processes, startup), Control Panel, and Settings. Note running processes and startup items.
- **Proof of work:** Notes + Task Manager screenshot.
- **Key terms:** kernel, NTFS, Task Manager, Control Panel, services, startup items, Explorer.

---

## Day 29 — Windows registry, services & Event Logs

- **Objective:** Read the registry and Windows Event Logs.
- **Time:** ~2 hrs · *Minimum viable day:* open Event Viewer and find 3 events (~30 min).
- **Learn:** [TryHackMe — Windows rooms](https://tryhackme.com) [Free tier] · *Alt:* [Microsoft — Event Viewer docs](https://learn.microsoft.com) [Free].
- **Hands-on:** Open `regedit` and explore the hives. Open `services.msc`. Open **Event Viewer** → Windows Logs → Security; find logon/logoff events. Note the Event IDs.
- **Proof of work:** Event Viewer screenshots + Event ID notes.
- **Key terms:** registry, hive (HKLM/HKCU), Event Viewer, Security/System/Application logs, Event ID, `services.msc`.

---

## Day 30 — PowerShell essentials

- **Objective:** Use PowerShell cmdlets to administer Windows.
- **Time:** ~2 hrs · *Minimum viable day:* run 5 `Get-*` cmdlets (~30 min).
- **Learn:** [Microsoft Learn — PowerShell](https://learn.microsoft.com) [Free] · *Alt:* [TryHackMe — PowerShell room](https://tryhackme.com) [Free tier].
- **Hands-on:** Run `Get-Process`, `Get-Service`, `Get-ChildItem`, `Get-EventLog`. Write `audit.ps1` that lists running services and recent logon events. Check `Get-ExecutionPolicy`. ** Also today (15 min):** fill in the **Day 30 skills self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md).
- **Proof of work:** `audit.ps1` committed to GitHub + Day 30 self-assessment filled in.
- **Key terms:** cmdlet, pipeline (`|`), `Get-*`, execution policy, module, `Select-Object`, `Where-Object`.

---

## Day 31 — Active Directory basics

- **Objective:** Explain AD architecture: domains, OUs, GPOs, users/groups.
- **Time:** ~2 hrs · *Minimum viable day:* draw the AD hierarchy from memory (~30 min).
- **Learn:** [TryHackMe — "Active Directory" rooms](https://tryhackme.com) [Free tier] · *Alt:* [Microsoft Learn — Active Directory](https://learn.microsoft.com) [Free].
- **Hands-on:** Study the AD hierarchy. On your Windows VM run `whoami`, `nltest /dsgetdc:`, `net user`. Draw the domain → OU → user/group structure.
- **Proof of work:** AD concepts diagram in notes.
- **Key terms:** domain, forest, OU (organizational unit), GPO, ADUC, LDAP, DNS in AD, group types.

---

## Day 32 — AD authentication: Kerberos, LDAP, NTLM

- **Objective:** Explain how Kerberos and LDAP authenticate users.
- **Time:** ~2 hrs · *Minimum viable day:* trace the Kerberos flow on paper (~30 min).
- **Learn:** [TryHackMe — AD authentication rooms](https://tryhackme.com) [Free tier] · *Alt:* [Professor Messer — Kerberos & LDAP](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Draw the Kerberos ticket flow (client → AS → TGS → service). On a lab machine run `klist` to see your tickets. Note what LDAP is used for.
- **Proof of work:** Kerberos flow diagram in notes.
- **Key terms:** Kerberos, TGT, TGS, AS, LDAP, NTLM, SPN, ticket, KDC.

---

## Day 33 — Windows/AD consolidation + Week 5 Checkpoint

- **Objective:** Consolidate Windows and AD skills.
- **Time:** ~2 hrs · *Minimum viable day:* Week 5 quiz (~30 min).
- **Learn:** Review Day 28–32 notes [Free] · [TryHackMe — Windows/AD rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Practical challenge: in Event Viewer, find a failed logon event (Event ID 4625) and explain what it means. Week 5 quiz (below).
- **Proof of work:** Quiz + challenge write-up in notes.
- **Key terms:** (review) — focus on Event IDs and AD terms.

### Week 5 Checkpoint (Days 28–33)

**Quiz:**

1. What are the 5 main registry hives? Name 2.
2. What does Event ID 4625 mean? Event ID 4624?
3. What's the difference between a domain, a forest, and an OU?
4. In Kerberos, what is a TGT?
5. What does LDAP do?
6. Write a PowerShell cmdlet to list running services.

<details><summary>Answers</summary>

1. HKLM, HKCU, HKU, HKCR, HKCC. (Any 2.)
2. **4625** = failed logon. **4624** = successful logon.
3. A **domain** is a group of computers under one admin. A **forest** is a collection of domains. An **OU** is a container *inside* a domain for organizing users/computers.
4. **Ticket-Granting Ticket** — proof you authenticated, used to request service tickets.
5. LDAP is the protocol AD uses to look up and authenticate users/computers in the directory.
6. `Get-Service | Where-Object {$_.Status -eq 'Running'}`

</details>

**Mini-project:** Extend `audit.ps1` to export results to a CSV and email-ready summary. Commit it.

**Reflection prompt:** Windows or Linux — which feels more natural? Why? (This hints at your track.)

**Rest/light day:** Re-read your Event ID notes. No new material.

---

## Day 34 — Python for security intro

- **Objective:** Write Python scripts for security tasks.
- **Time:** ~2 hrs · *Minimum viable day:* install Python + run "hello world" + one script (~30 min).
- **Learn:** [freeCodeCamp — Python course](https://www.youtube.com/@freecodecamp) [Free] · *Alt:* [Python docs — tutorial](https://docs.python.org/3/tutorial/) [Free].
- **Hands-on:** Install Python on your VM. Write scripts using `os`, `sys`, and `requests`. Read a text file and print lines containing a keyword.
- **Proof of work:** Python scripts committed to GitHub.
- **Key terms:** interpreter, variable, function, module, `pip`, virtualenv, `requests`, file I/O.

---

## Day 35 — Python: sockets & networking

- **Objective:** Build a simple TCP client and a port scanner.
- **Time:** ~2 hrs · *Minimum viable day:* write a socket client that connects to a port (~45 min).
- **Learn:** [Python `socket` docs](https://docs.python.org/3/library/socket.html) [Free] · *Alt:* [TryHackMe — Python rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Write a TCP socket client. Then build a **basic port scanner** (Project 2 start) that checks a range of ports on **your own VM** and prints open ones.
- **Proof of work:** Port scanner script committed. Project 2 started.
- **Key terms:** socket, TCP/UDP, port scan, banner grabbing, `connect_ex`, timeout, threading (preview).

---

## Day 36 — Python: parsing logs & automation

- **Objective:** Parse logs and automate repetitive tasks.
- **Time:** ~2 hrs · *Minimum viable day:* count failed logins in a sample log (~45 min).
- **Learn:** [Python docs — regex & file handling](https://docs.python.org/3/library/re.html) [Free] · *Alt:* [TryHackMe — Python rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Write a **log parser** that reads a sample auth log and counts failed logins per IP, then prints the top offenders. Add basic error handling.
- **Proof of work:** Log parser committed to GitHub.
- **Key terms:** parsing, regex, CSV/JSON, automation, error handling (`try/except`), dictionaries.

---

## Day 37 — Git & GitHub workflow

- **Objective:** Use Git/GitHub to version and share your work.
- **Time:** ~2 hrs · *Minimum viable day:* `init → commit → push` your scripts (~30 min).
- **Learn:** [GitHub Skills — intro to GitHub](https://skills.github.com) [Free] · *Alt:* [Git docs](https://git-scm.com/docs) [Free].
- **Hands-on:** `git init`, `add`, `commit`, `push`, `pull`, `clone`, `branch`. Push your Bash + Python scripts to a public repo. Write a good README.
- **Proof of work:** Public GitHub repo with your Phase 2 scripts.
- **Key terms:** repo, commit, branch, merge, clone, push, pull, README, `.gitignore`.

---

## Day 38 — Polish Project 2

- **Objective:** Turn your scripts into a polished portfolio piece.
- **Time:** ~2 hrs · *Minimum viable day:* add a README + comments (~45 min).
- **Learn:** Review README best practices [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md).
- **Hands-on:** Finalize ** Project 2** (port scanner **or** log parser): add a clear README (what it does, how to run it, example output), comments, and a demo. Push to GitHub.
- **Proof of work:** **Milestone 2 complete** — polished public repo.
- **Key terms:** documentation, open source, portfolio, code quality.

---

## Day 39 — Spaced repetition: OS & scripting review

- **Objective:** Re-test Linux/Windows/Python from memory.
- **Time:** ~2 hrs · *Minimum viable day:* Bandit 6–10 + command drill (~45 min).
- **Learn:** Review notes [Free] · [OverTheWire — Bandit levels 6–10](https://overthewire.org/wargames/bandit/) [Free].
- **Hands-on:** Timed drill: 10 Linux commands, 5 PowerShell cmdlets, write a 5-line Python script — from memory. Complete Bandit 6–10.
- **Proof of work:** Drill scores + Bandit progress in notes.
- **Key terms:** (review) — note anything you had to look up.

---

## Day 40 — Phase 2 checkpoint + self-assessment

- **Objective:** Assess Phase 2 readiness and plan Phase 3.
- **Time:** ~2 hrs · *Minimum viable day:* re-rate your Day 30 self-assessment + take the Week 6 quiz (~45 min).
- **Learn:** Review Phase 2 goals [Free] · Preview [Phase 3](phase-3-blue-team.md).
- **Hands-on:** Re-open the **Day 30 skills self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md) and re-rate every Phase 2 row — note what moved and what is still weak. Then take the Week 6 quiz (below).
- **Proof of work:** Updated self-assessment committed.
- **Key terms:** (phase review) — be able to explain every term from Days 21–39.

### Week 6 Checkpoint (Days 34–40)

**Quiz:**

1. What's the difference between a socket and a port?
2. What does `connect_ex` return, and why is it useful for scanning?
3. What's the difference between `git push` and `git pull`?
4. Write a Python one-liner to count lines in a file containing "failed".
5. What is a virtualenv and why use one?

<details><summary>Answers</summary>

1. A **socket** is a programming endpoint for sending/receiving data. A **port** is a logical number identifying a service on a host.
2. It returns an error code (0 = open/success). It lets you test ports without raising an exception, so you can scan many quickly.
3. **Push** sends your local commits to the remote repo. **Pull** fetches and merges remote changes into your local repo.
4. `sum(1 for line in open('file.log') if 'failed' in line)` (or with a loop).
5. A virtualenv isolates a project's dependencies so different projects can use different package versions without conflicts.

</details>

**Mini-project:** Project 2 (above) — your second portfolio piece.

**Reflection prompt:** Rate your Linux, Windows, and Python skills 1–5. Which needs the most work before Phase 3?

**Rest/light day:** Push all your work to GitHub and tidy your notes. Preview Phase 3.

---

## Phase 2 exit criteria

You can, without notes:
- [ ] Use the Linux CLI (files, permissions, processes, services, logs) and write Bash scripts.
- [ ] Use PowerShell cmdlets and read Windows Event Logs + registry.
- [ ] Explain AD, Kerberos, LDAP, and NTLM.
- [ ] Write Python scripts (sockets, log parsing, automation) and use Git/GitHub.
- [ ] Show a public GitHub repo with your port scanner or log parser (Project 2).

**Next:** [Phase 3 — Defensive Security / Blue Team →](phase-3-blue-team.md)
