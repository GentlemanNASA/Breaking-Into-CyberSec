# Phase 4 — Offensive Security / Red Team (Days 61–80)

> **Goal:** Learn to *attack* — ethically and only in authorized labs. You'll run a full pentest methodology: recon, scanning, exploitation, privilege escalation, and professional reporting.
>
> Warning: **Golden rule:** You only ever attack systems you own or that explicitly permit it (your VMs, TryHackMe, Hack The Box, PortSwigger, VulnHub). See [`../appendices/ETHICS-AND-LAW.md`](../appendices/ETHICS-AND-LAW.md).
>
> **Milestone project:** Project 5 — Full pentest-style report on a vulnerable VM (Day 77).

---

## Day 61 — Pentest methodology & rules of engagement

- **Objective:** Explain the pentest lifecycle and scope.
- **Time:** ~2 hrs · *Minimum viable day:* list the 5 methodology phases (~20 min).
- **Learn:** [TryHackMe — pentest methodology rooms](https://tryhackme.com) [Free tier] · *Alt:* [Professor Messer — Pentesting](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) [Free].
- **Hands-on:** Write a sample **Rules of Engagement (RoE)** for a lab pentest: scope, authorized targets, out-of-scope, testing window, and what to do if you find something critical.
- **Proof of work:** RoE document committed.
- **Key terms:** methodology, scope, RoE, authorization, PTES, OWASP Testing Guide, rules of behavior.

---

## Day 62 — Recon & OSINT

- **Objective:** Gather information on a target (authorized lab only).
- **Time:** ~2 hrs · *Minimum viable day:* run `whois` + DNS enumeration on a lab target (~30 min).
- **Learn:** [TryHackMe — recon rooms](https://tryhackme.com) [Free tier] · *Alt:* [theHarvester](https://github.com/laramies/theHarvester) [Free].
- **Hands-on:** On a **lab target only**: run `whois`, DNS enumeration (`dig`, `nslookup`), and `theHarvester` for emails/subdomains. Build a recon report.
- **Proof of work:** Recon report in `notes/day-62-recon.md`.
- **Key terms:** recon, OSINT, footprinting, enumeration, theHarvester, whois, subdomain.

---

## Day 63 — Nmap deep dive

- **Objective:** Master Nmap scan types and scripts.
- **Time:** ~2 hrs · *Minimum viable day:* 5 scan types on your lab VM (~30 min).
- **Learn:** [Nmap documentation](https://nmap.org/docs.html) [Free] · *Alt:* [TryHackMe — "Nmap" room](https://tryhackme.com) [Free tier].
- **Hands-on:** On your **own lab VM**: SYN scan (`-sS`), connect scan (`-sT`), UDP scan (`-sU`), service/version (`-sV`), and default scripts (`-sC`). Save each output.
- **Proof of work:** Nmap scan outputs in notes.
- **Key terms:** SYN scan, connect scan, UDP scan, `-sV`, `-sC`, NSE scripts, service version, OS detection.

---

## Day 64 — Vulnerability scanning (Nessus / OpenVAS)

- **Objective:** Run a vulnerability scanner and interpret results.
- **Time:** ~2 hrs · *Minimum viable day:* run a scan + interpret 3 findings (~45 min).
- **Learn:** [Greenbone / OpenVAS](https://www.greenbone.net) [Free] · *Alt:* [TryHackMe — vuln scanning rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Install/run OpenVAS (or Nessus Essentials, free for home use) against a **lab target**. Interpret the findings: match CVEs, read CVSS scores, and note false positives.
- **Proof of work:** Vulnerability scan report in notes.
- **Key terms:** CVE, CVSS, vulnerability scan, OpenVAS, Nessus, false positive, severity rating.

---

## Day 65 — Recon/scanning consolidation + Week 10 Checkpoint

- **Objective:** Consolidate recon and scanning skills.
- **Time:** ~2 hrs · *Minimum viable day:* Week 10 quiz (~30 min).
- **Learn:** Review Day 61–64 notes [Free].
- **Hands-on:** Practical challenge: scan a lab VM and list every open port, service, and CVE. Week 10 quiz (below).
- **Proof of work:** Quiz + scan findings in notes.
- **Key terms:** (review) — focus on Nmap flags and CVE/CVSS.

### Week 10 Checkpoint (Days 61–65)

**Quiz:**

1. List the 5 phases of pentest methodology.
2. What's the difference between a SYN scan and a connect scan?
3. What does `-sV` do? `-sC`?
4. What is a CVE? What is CVSS?
5. What must be in a Rules of Engagement?

<details><summary>Answers</summary>

1. Recon → Scanning/Enumeration → Exploitation → Post-exploitation (privesc, persistence) → Reporting.
2. **SYN scan** is stealthy (half-open, doesn't complete the handshake). **Connect scan** completes the full TCP handshake (noisier, works without root).
3. `-sV` = detect service/version. `-sC` = run default NSE scripts.
4. **CVE** = a unique ID for a known vulnerability. **CVSS** = a 0–10 severity score for that vulnerability.
5. Scope (in/out), authorized targets, testing window, prohibited actions, and escalation/contact procedure.

</details>

**Mini-project:** Turn your Day 62–64 recon + scan into a one-page **"attack surface summary."** Commit it.

**Reflection prompt:** Which scan type do you reach for first, and why?

**Rest/light day:** Re-run your Nmap scans and tidy outputs. No new material.

---

## Day 66 — Metasploit intro

- **Objective:** Use the Metasploit framework basics.
- **Time:** ~2 hrs · *Minimum viable day:* launch Metasploit + search a module (~30 min).
- **Learn:** [Metasploit documentation](https://www.metasploit.com) [Free] · *Alt:* [TryHackMe — "Metasploit" room](https://tryhackme.com) [Free tier].
- **Hands-on:** In your lab, start `msfconsole`. `search`, `use`, `show options`, `set`, `run` a module against **Metasploitable** (a deliberately vulnerable VM you run locally). Get a shell.
- **Proof of work:** Metasploit session notes + screenshot.
- **Key terms:** payload, exploit, module, meterpreter, listener, Metasploitable, `msfconsole`.

---

## Day 67 — Burp Suite intro

- **Objective:** Set up Burp Suite and intercept traffic.
- **Time:** ~2 hrs · *Minimum viable day:* install Burp + intercept one request (~45 min).
- **Learn:** [PortSwigger — Burp Suite docs](https://portswigger.net/burp) [Free] · *Alt:* [TryHackMe — Burp rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Install Burp Suite Community. Configure your browser to proxy through Burp. Intercept a request, modify a parameter, and forward it. Use Repeater to replay it.
- **Proof of work:** Burp screenshots in notes.
- **Key terms:** proxy, intercept, Repeater, Intruder, Burp Community, request/response.

---

## Day 68 — OWASP Top 10

- **Objective:** Explain the OWASP Top 10.
- **Time:** ~2 hrs · *Minimum viable day:* list the Top 10 from memory (~30 min).
- **Learn:** [OWASP Top 10](https://owasp.org/www-project-top-ten/) [Free] · *Alt:* [PortSwigger Web Security Academy](https://portswigger.net/web-security) [Free].
- **Hands-on:** For each Top 10 item, write a one-line definition and one example. Start the PortSwigger Academy.
- **Proof of work:** Top 10 table in `notes/day-68-owasp.md`.
- **Key terms:** OWASP Top 10, broken access control, cryptographic failures, injection, insecure design, SSRF.

---

## Day 69 — Web app attacks: SQL injection & XSS

- **Objective:** Exploit SQL injection and XSS in a lab.
- **Time:** ~2 hrs · *Minimum viable day:* complete 2 PortSwigger labs (~45 min).
- **Learn:** [PortSwigger — SQL injection labs](https://portswigger.net/web-security/sql-injection) [Free] · [PortSwigger — XSS labs](https://portswigger.net/web-security/cross-site-scripting) [Free].
- **Hands-on:** Complete PortSwigger SQLi and XSS labs (all authorized). Note the payloads you used and why they worked.
- **Proof of work:** Lab completions + payload notes.
- **Key terms:** SQL injection, XSS (stored/reflected/DOM), payload, sanitization, input validation.

---

## Day 70 — Web app attacks: auth & access control

- **Objective:** Exploit broken access control and authentication flaws.
- **Time:** ~2 hrs · *Minimum viable day:* complete 2 PortSwigger labs (~45 min).
- **Learn:** [PortSwigger — access control labs](https://portswigger.net/web-security/access-control) [Free] · [PortSwigger — authentication labs](https://portswigger.net/web-security/authentication) [Free].
- **Hands-on:** Complete PortSwigger access-control and authentication labs. Document IDOR and auth bypass techniques.
- **Proof of work:** Lab completions + notes.
- **Key terms:** IDOR, broken access control, authentication bypass, session management, privilege escalation (web).

---

## Day 71 — Web exploitation consolidation + Week 11 Checkpoint

- **Objective:** Consolidate web exploitation skills.
- **Time:** ~2 hrs · *Minimum viable day:* Week 11 quiz (~30 min).
- **Learn:** Review Day 66–70 notes [Free] · [PortSwigger Academy](https://portswigger.net/web-security) [Free].
- **Hands-on:** Solve one PortSwigger lab end-to-end without hints. Week 11 quiz (below).
- **Proof of work:** Quiz + lab write-up in notes.
- **Key terms:** (review) — focus on SQLi/XSS/access-control payloads.

### Week 11 Checkpoint (Days 66–71)

**Quiz:**

1. What's the difference between a payload and an exploit?
2. What's the difference between stored, reflected, and DOM XSS?
3. What is IDOR?
4. What does Burp's Repeater do? Intruder?
5. Give one example each of SQLi and XSS payloads (conceptual).

<details><summary>Answers</summary>

1. A **payload** is the malicious input/data you send. An **exploit** is the code/technique that uses the payload to achieve the attack.
2. **Stored** = saved on the server, runs for other users. **Reflected** = reflected in the immediate response. **DOM** = runs in the browser via client-side JS.
3. **Insecure Direct Object Reference** — accessing objects (files, records) by changing an ID you shouldn't be able to.
4. **Repeater** manually replays/modifies a single request. **Intruder** automates sending many requests (e.g., brute-forcing parameters).
5. SQLi: `' OR '1'='1` (conceptual). XSS: `<script>alert(1)</script>` (conceptual). *(Learn these in labs, not against real sites.)*

</details>

**Mini-project:** Write a one-page **"web attack cheat sheet"** (payload concepts + when to use them). Commit it.

**Reflection prompt:** Which web vuln class clicked fastest? Which needs more lab time?

**Rest/light day:** Re-solve one PortSwigger lab. No new material.

---

## Day 72 — Password attacks

- **Objective:** Explain password attack types and crack a lab hash.
- **Time:** ~2 hrs · *Minimum viable day:* crack one lab hash with John (~45 min).
- **Learn:** [TryHackMe — password attack rooms](https://tryhackme.com) [Free tier] · *Alt:* [Hashcat](https://hashcat.net) [Free] · *Alt:* [John the Ripper](https://www.openwall.com/john/) [Free].
- **Hands-on:** Use John or Hashcat on a **lab hash file** (provided by your course/lab). Explain dictionary vs. brute-force vs. rainbow-table attacks.
- **Proof of work:** Cracked hash + attack-type notes.
- **Key terms:** dictionary attack, brute force, rainbow table, hash, salting, John, Hashcat, wordlist.

---

## Day 73 — Linux privilege escalation

- **Objective:** Escalate privileges on a Linux lab box.
- **Time:** ~2 hrs · *Minimum viable day:* enumerate a lab box with `sudo -l` + `find` (~45 min).
- **Learn:** [TryHackMe — privesc rooms](https://tryhackme.com) [Free tier] · *Alt:* [HackTricks — Linux privesc](https://hacktricks.wiki) [Free].
- **Hands-on:** On a **vulnerable lab VM** (VulnHub/HTB): enumerate (`sudo -l`, `find / -perm -4000`, cron jobs), then escalate to root. Document the exact path.
- **Proof of work:** Privesc write-up in `notes/day-73-linux-privesc.md`.
- **Key terms:** privilege escalation, SUID, sudo abuse, kernel exploit, enumeration, linPEAS, cron.

---

## Day 74 — Windows privilege escalation

- **Objective:** Escalate privileges on a Windows lab box.
- **Time:** ~2 hrs · *Minimum viable day:* enumerate with `whoami /priv` + `systeminfo` (~45 min).
- **Learn:** [TryHackMe — Windows privesc rooms](https://tryhackme.com) [Free tier] · *Alt:* [HackTricks — Windows privesc](https://hacktricks.wiki) [Free].
- **Hands-on:** On a **Windows lab VM**: enumerate (`whoami /priv`, `systeminfo`, `net user`, service configs), then escalate. Document the path.
- **Proof of work:** Privesc write-up in notes.
- **Key terms:** privilege escalation, token, SeImpersonate, UAC bypass, winPEAS, service misconfiguration, registry.

---

## Day 75 — Active Directory attacks

- **Objective:** Explain common AD attack techniques.
- **Time:** ~2 hrs · *Minimum viable day:* explain Kerberoasting + AS-REP Roasting (~30 min).
- **Learn:** [TryHackMe — AD attack rooms](https://tryhackme.com) [Free tier] · *Alt:* [HackTricks — AD attacks](https://hacktricks.wiki) [Free].
- **Hands-on:** In an **authorized lab only**, study and (where safe) demonstrate Kerberoasting and AS-REP Roasting concepts. Map the attack path with BloodHound concepts. Document — don't attack anything real.
- **Proof of work:** AD attack notes in `notes/day-75-ad-attacks.md`.
- **Key terms:** Kerberoasting, AS-REP Roasting, Pass-the-Hash, BloodHound, lateral movement, golden ticket.

---

## Day 76 — Pentest report writing

- **Objective:** Write a professional pentest report.
- **Time:** ~2 hrs · *Minimum viable day:* draft the executive summary + one finding (~45 min).
- **Learn:** [TryHackMe — reporting rooms](https://tryhackme.com) [Free tier] · *Alt:* [PTES — Penetration Testing Execution Standard (documentation mirror)](https://pentest-standard.readthedocs.io/en/latest/) [Free] · [Public pentest reports to study](https://github.com/juliocesarfort/public-pentesting-reports) [Free].
- **Hands-on:** Build a report template: executive summary, scope, methodology, findings (with CVSS), and remediation. Write one full finding end-to-end.
- **Proof of work:** Report template committed.
- **Key terms:** executive summary, finding, CVSS, remediation, risk rating, evidence.

---

## Day 77 — Project 5: Full pentest-style report on a vulnerable VM

- **Objective:** Run a full pentest on a vulnerable VM and report it.
- **Time:** ~2 hrs · *Minimum viable day:* complete recon + scanning sections (~45 min).
- **Learn:** Review Day 61–76 notes [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md) · [VulnHub](https://www.vulnhub.com) [Free] · [Hack The Box](https://www.hackthebox.com) [Free tier].
- **Hands-on:** Complete ** Project 5**: pick a VulnHub/HTB VM, run the full methodology (recon → scan → exploit → privesc), and write a professional report. Push to GitHub.
- **Proof of work:** **Milestone 5 complete** — public repo with full report.
- **Key terms:** (project) — be able to explain every step and finding.

---

## Day 78 — Offensive consolidation + Week 12 Checkpoint

- **Objective:** Consolidate offensive skills.
- **Time:** ~2 hrs · *Minimum viable day:* Week 12 quiz (~30 min).
- **Learn:** Review Day 66–77 notes [Free].
- **Hands-on:** Practical challenge: given a lab target, produce a 5-step attack plan. Week 12 quiz (below).
- **Proof of work:** Quiz + attack plan in notes.
- **Key terms:** (review) — focus on privesc and AD attacks.

### Week 12 Checkpoint (Days 72–78)

**Quiz:**

1. What's the difference between a dictionary attack and brute force?
2. Name 3 Linux privesc vectors.
3. Name 3 Windows privesc vectors.
4. What is Kerberoasting?
5. What sections belong in a pentest report?

<details><summary>Answers</summary>

1. **Dictionary** tries likely passwords from a wordlist. **Brute force** tries every combination. (Dictionary is faster but limited; brute force is exhaustive but slow.)
2. SUID binaries, sudo misconfigurations, cron jobs (any 3).
3. Service misconfigurations, weak registry permissions, SeImpersonate/impersonation tokens (any 3).
4. Requesting Kerberos service tickets for accounts and cracking them offline to get passwords.
5. Executive summary, scope, methodology, findings (with CVSS + evidence), remediation, appendix.

</details>

**Mini-project:** Project 5 (above) — your fifth portfolio piece.

**Reflection prompt:** Red or blue — which side of security energizes you? (This informs your Phase 6 track.)

**Rest/light day:** Tidy your pentest report and notes. Preview Phase 5.

---

## Day 79 — Spaced repetition: offensive review

- **Objective:** Re-test offensive skills from memory.
- **Time:** ~2 hrs · *Minimum viable day:* Nmap + privesc enumeration drill (~45 min).
- **Learn:** Review notes [Free] · [HackTricks](https://hacktricks.wiki) [Free].
- **Hands-on:** Timed drill: run a full Nmap scan and a privesc enumeration on a lab VM from memory. Note what you forgot.
- **Proof of work:** Drill scores in notes.
- **Key terms:** (review) — note anything you had to look up.

---

## Day 80 — Phase 4 checkpoint + self-assessment

- **Objective:** Assess Phase 4 and plan Phase 5.
- **Time:** ~2 hrs · *Minimum viable day:* complete the self-assessment (~45 min).
- **Learn:** Review Phase 4 goals [Free] · Preview [Phase 5](phase-5-cloud-devsecops.md).
- **Hands-on:** Re-open your **Day 60 self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md) and re-rate the offensive-security rows (the full Day 90 assessment comes on Day 90). Note which Phase 6 track you're leaning toward.
- **Proof of work:** Updated self-assessment committed.
- **Key terms:** (phase review) — be able to explain every term from Days 61–79.

---

## Phase 4 exit criteria

You can, without notes:
- [ ] Run a scoped pentest methodology (recon → scan → exploit → privesc → report) in a lab.
- [ ] Use Nmap, a vuln scanner, Metasploit, and Burp Suite.
- [ ] Explain and demonstrate SQLi, XSS, and access-control flaws in PortSwigger labs.
- [ ] Escalate privileges on Linux and Windows lab boxes.
- [ ] Explain Kerberoasting and AS-REP Roasting.
- [ ] Show a public repo with a full pentest report (Project 5).

**Next:** [Phase 5 — Cloud, DevSecOps & Modern Security →](phase-5-cloud-devsecops.md)
