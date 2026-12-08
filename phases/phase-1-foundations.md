# Phase 1 — Foundations (Days 1–20)

> **Goal:** Understand how networks and attacks work, and build the vocabulary every security job assumes you have. By the end you can explain networking and core security concepts and map them to CompTIA Security+ objectives (SY0-701 and its successor, SY0-801 — see the version note on Day 14).
>
> **Milestone project:** Project 1 — Home lab with documented network diagram (Day 20).

---

## Day 0 — Setup (do this before Day 1)

- **Objective:** Build your lab, accounts, and note system so Day 1 is friction-free.
- **Time:** ~2–3 hrs · *Minimum viable day:* accounts + VirtualBox installed (~45 min).
- **Learn:** [VirtualBox download & install guide](https://www.virtualbox.org) [Free] · [Kali Linux](https://www.kali.org) [Free] · [Ubuntu](https://ubuntu.com) [Free] · [Obsidian](https://obsidian.md) [Free] (offline notes).
- **Hands-on:**
  1. Install **VirtualBox**. Create 3 VMs: **Kali Linux** (attacker), **Ubuntu** (target/server), **Windows 10/11 Evaluation** (download the free eval ISO from Microsoft). Give each 2 GB RAM / 20 GB disk to start.
  2. Create accounts: **GitHub**, **TryHackMe**, **Hack The Box**, **PortSwigger Web Security Academy** (all free tiers).
  3. Install **Obsidian** (or Notion). Create a vault/folder structure: `notes/`, `labs/`, `projects/`.
  4. **Fork this repo** on GitHub and open [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md).
  5. Read [`../appendices/ETHICS-AND-LAW.md`](../appendices/ETHICS-AND-LAW.md) — know what "authorized" means.
- **Proof of work:** Screenshot of your 3 VMs listed in VirtualBox; GitHub fork created; tracker opened.
- **Key terms:** hypervisor, virtual machine (VM), snapshot, NAT, host-only networking, ISO image.

> **Low-spec tip:** If your laptop has <8 GB RAM, run only **one VM at a time** and use cloud free tiers (TryHackMe/HTB) for the rest. **Low-bandwidth tip:** download ISOs once on Wi-Fi; prefer text labs (OverTheWire, PortSwigger) over video.

---

## Day 1 — What cybersecurity actually is + the CIA triad

- **Objective:** Explain what cybersecurity is and the CIA triad in plain English.
- **Time:** ~2 hrs · *Minimum viable day:* watch the intro + write your one-paragraph definition (~30 min).
- **Learn:** [Professor Messer — Security+ SY0-701 playlist](https://www.youtube.com/@ProfessorMesser) [Free] (start with the intro videos) · *Alt:* [TryHackMe — "Intro to Cybersecurity" path](https://tryhackme.com) [Free tier] (free rooms) · *Alt:* [Google Cybersecurity Certificate](https://www.coursera.org/professional-certificates/google-cybersecurity) [Free tier] (audit free).
- **Hands-on:** Complete the TryHackMe "Intro to Cyber Security" room (free). In your notes, write a one-paragraph definition of cybersecurity **in your own words** and one real-world example of each CIA element.
- **Proof of work:** Notes file `notes/day-01-cia-triad.md` + TryHackMe room completion screenshot.
- **Key terms:** confidentiality, integrity, availability (CIA triad), threat, vulnerability, risk, asset, attack surface.

---

## Day 2 — How computers & networks connect

- **Objective:** Describe how a request travels from your browser to a server.
- **Time:** ~2 hrs · *Minimum viable day:* draw the diagram + run `ping` (~30 min).
- **Learn:** [NetworkChuck — Networking fundamentals](https://www.youtube.com/@NetworkChuck) [Free] · *Alt:* [Cisco NetAcad — Intro to Networking](https://www.netacad.com) [Free] · *Alt:* [TryHackMe — "Intro to Networking" room](https://tryhackme.com) [Free tier].
- **Hands-on:** On your Ubuntu VM run `ip addr`, `ping 8.8.8.8`, `traceroute 8.8.8.8`. Sketch your home network (router → devices → internet) in Obsidian or on paper.
- **Proof of work:** Network sketch committed to GitHub (`projects/home-network-diagram/` — start of Project 1).
- **Key terms:** client, server, LAN, WAN, packet, protocol, bandwidth, latency, IP address.

---

## Day 3 — The OSI model

- **Objective:** Name the 7 OSI layers and give one real example per layer.
- **Time:** ~2 hrs · *Minimum viable day:* memorize the 7 layers + one example each (~30 min).
- **Learn:** [Professor Messer — OSI model](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — "OSI Model" room](https://tryhackme.com) [Free tier].
- **Hands-on:** Complete the TryHackMe OSI room. Build a 7-row table in your notes: Layer | Name | Example | Device.
- **Proof of work:** OSI table in `notes/day-03-osi.md`.
- **Key terms:** physical, data link, network, transport, session, presentation, application, encapsulation, decapsulation.

---

## Day 4 — TCP/IP, IPv4 & IPv6

- **Objective:** Explain IP addressing and the difference between IPv4 and IPv6.
- **Time:** ~2 hrs · *Minimum viable day:* identify your own IP + one example of each version (~30 min).
- **Learn:** [NetworkChuck — IP addressing & IPv4/IPv6](https://www.youtube.com/@NetworkChuck) [Free] · *Alt:* [TryHackMe — "Intro to Networking" room](https://tryhackme.com) [Free tier].
- **Hands-on:** On Ubuntu: `ip addr`, `ping`, `tracert` (Windows) / `traceroute` (Linux). Find your private IP and your public IP (search "what is my ip"). Note both.
- **Proof of work:** Screenshot of `ipconfig`/`ip addr` output (redact if needed) in notes.
- **Key terms:** IPv4, IPv6, octet, private vs. public IP, TCP, UDP, three-way handshake, port.

---

## Day 5 — Subnetting & CIDR

- **Objective:** Calculate subnets and CIDR notation by hand.
- **Time:** ~2 hrs · *Minimum viable day:* 10 practice problems (~30 min).
- **Learn:** [Professor Messer — Subnetting](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* free subnetting practice (search "subnet practice problems") [Free].
- **Hands-on:** Work 20 subnetting problems (network address, broadcast, usable hosts, CIDR). Build a quick-reference table for /8, /16, /24, /25–/30.
- **Proof of work:** Practice worksheet scored ≥90% in `notes/day-05-subnetting.md`.
- **Key terms:** subnet mask, CIDR notation (/24), network address, broadcast address, usable hosts, VLSM, /8 /16 /24.

---

## Day 6 — Common ports & protocols

- **Objective:** List the top 20 ports and what they do.
- **Time:** ~2 hrs · *Minimum viable day:* memorize the top 10 ports (~30 min).
- **Learn:** [TryHackMe — "Common Ports" room](https://tryhackme.com) [Free tier] · *Alt:* [Nmap documentation](https://nmap.org/docs.html) [Free] · *Alt:* [`../appendices/CHEATSHEETS.md`](../appendices/CHEATSHEETS.md) ports table [Free].
- **Hands-on:** On Ubuntu: `ss -tuln` and `netstat -tuln`. Run your **first Nmap scan against your own Ubuntu VM only**: `nmap <vm-ip>`. Save the output.
- **Proof of work:** Ports table in notes + first Nmap scan output committed.
- **Key terms:** port, TCP vs. UDP, HTTP/HTTPS (80/443), DNS (53), SSH (22), FTP (21), SMTP (25), RDP (3389), SMB (445).

---

## Day 7 — DNS & DHCP + Week 1 Checkpoint

- **Objective:** Explain how DNS resolves names and DHCP assigns addresses.
- **Time:** ~2 hrs · *Minimum viable day:* run `nslookup` + `dig` and note the records (~30 min).
- **Learn:** [NetworkChuck — DNS & DHCP](https://www.youtube.com/@NetworkChuck) [Free] · *Alt:* [TryHackMe — DNS room](https://tryhackme.com) [Free tier].
- **Hands-on:** `nslookup google.com`, `dig google.com`, `ipconfig /all` (Windows) to see your DHCP lease. Complete the TryHackMe DNS room.
- **Proof of work:** DNS lookup screenshots in notes.
- **Key terms:** DNS, A / AAAA / CNAME / MX records, resolver, authoritative server, DHCP, lease, DORA (Discover-Offer-Request-Ack).

### Week 1 Checkpoint (Days 1–7)

**Quiz — answer from memory, then check:**

1. What does CIA stand for, and give a one-line example of each?
2. Name the 7 OSI layers in order (bottom to top).
3. What's the difference between a private and public IP? Give an example of each.
4. What does `/24` mean in CIDR, and how many usable hosts does it give?
5. List 5 common ports and their protocols.
6. What does DNS do, and what does DHCP do?
7. What's the difference between TCP and UDP?

<details><summary>Answers</summary>

1. **Confidentiality** (only authorized people see it — encrypted email), **Integrity** (data isn't tampered with — a checksum), **Availability** (systems are up when needed — backups/redundancy).
2. Physical → Data Link → Network → Transport → Session → Presentation → Application.
3. Private IPs are used inside a LAN and aren't routable on the internet (e.g., 192.168.1.5). Public IPs are globally routable (e.g., 93.184.216.34).
4. `/24` = 24 network bits, 8 host bits → 2⁸ − 2 = **254 usable hosts**.
5. 80/HTTP, 443/HTTPS, 53/DNS, 22/SSH, 21/FTP (any 5).
6. DNS translates domain names → IP addresses. DHCP automatically assigns IP addresses to devices on a network.
7. TCP is connection-oriented and reliable (guaranteed delivery, ordered). UDP is connectionless and faster but unreliable (no delivery guarantee).

</details>

**Mini-project:** Finish the **home network diagram** (Project 1, part 1) — label every device, its IP, and how it connects. Commit it.

**Reflection prompt:** What clicked this week? What felt fuzzy? Write 3 bullets in your notes.

**Rest/light day:** Take the evening off or re-do one weak topic. Burnout is the #1 reason people quit — protect your streak by resting.

---

## Day 8 — Routing, NAT & firewalls

- **Objective:** Explain routing, NAT, and what a firewall does.
- **Time:** ~2 hrs · *Minimum viable day:* run `tracert` and note the hops (~30 min).
- **Learn:** [Professor Messer — Routing & NAT](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — "Firewalls" room](https://tryhackme.com) [Free tier].
- **Hands-on:** `tracert 8.8.8.8` and note each hop. Log into your home router's admin page and find the NAT/DHCP settings. On Windows, open Windows Firewall and view the rules.
- **Proof of work:** Traceroute output + firewall rules screenshot in notes.
- **Key terms:** router, routing table, default gateway, NAT, PAT, firewall, ACL, stateful vs. stateless firewall.

---

## Day 9 — The threat landscape: actors & attack types

- **Objective:** Classify threat actors and common attack types.
- **Time:** ~2 hrs · *Minimum viable day:* build the actor table (~30 min).
- **Learn:** [Professor Messer — Threat actors & attack types](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [MITRE ATT&CK — intro](https://attack.mitre.org) [Free].
- **Hands-on:** Pick 5 real breaches (Equifax 2017, Colonial Pipeline 2021, SolarWinds 2020, Target 2013, MOVEit 2023). For each, note the actor type and primary technique. Build a table.
- **Proof of work:** Threat-actor table in `notes/day-09-threat-landscape.md`.
- **Key terms:** threat actor, nation-state, insider threat, hacktivist, APT, ransomware, phishing, DDoS, supply-chain attack.

---

## Day 10 — Malware & social engineering

- **Objective:** Distinguish malware types and social-engineering tactics.
- **Time:** ~2 hrs · *Minimum viable day:* list the malware types + 3 SE tactics (~30 min).
- **Learn:** [Professor Messer — Malware & social engineering](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — "Malware" room](https://tryhackme.com) [Free tier].
- **Hands-on:** Look up a known malicious file hash on [VirusTotal](https://www.virustotal.com) [Free] and note what engines flag. Examine the headers of a **training** phishing sample (use a sample from your course, never a real one you received — and never click links in suspicious mail).
- **Proof of work:** Malware-type table + VirusTotal findings in notes.
- **Key terms:** virus, worm, trojan, ransomware, spyware, rootkit, logic bomb, pretexting, vishing, smishing, spear phishing.

---

## Day 11 — Cryptography basics

- **Objective:** Explain hashing, symmetric/asymmetric encryption, and PKI.
- **Time:** ~2 hrs · *Minimum viable day:* hash a file with `sha256sum` (~20 min).
- **Learn:** [Professor Messer — Cryptography](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — "Cryptography" room](https://tryhackme.com) [Free tier].
- **Hands-on:** On Ubuntu: `echo hello | sha256sum`. Encrypt/decrypt a file with `openssl enc -aes-256-cbc`. In your browser, open the padlock and inspect a site's TLS certificate.
- **Proof of work:** Hash + openssl commands and outputs in notes.
- **Key terms:** hashing, encryption, symmetric, asymmetric, public/private key, digital signature, PKI, certificate, TLS, plaintext/ciphertext.

---

## Day 12 — Authentication, MFA & IAM

- **Objective:** Explain authentication factors, MFA, and IAM basics.
- **Time:** ~2 hrs · *Minimum viable day:* enable MFA on GitHub (~15 min).
- **Learn:** [Professor Messer — Authentication & IAM](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — "Authentication" room](https://tryhackme.com) [Free tier].
- **Hands-on:** Enable **MFA on your GitHub account** (authenticator app). Test a password's strength with a zxcvbn demo. Write out the 3 authentication factors with examples.
- **Proof of work:** MFA-enabled screenshot (redact secrets) in notes.
- **Key terms:** authentication, authorization, AAA, MFA/2FA, password policy, IAM, least privilege, SSO, biometrics.

---

## Day 13 — Security controls & zero trust

- **Objective:** Classify security controls and explain zero trust and defense in depth.
- **Time:** ~2 hrs · *Minimum viable day:* list 2 examples of each control type (~30 min).
- **Learn:** [Professor Messer — Security controls & zero trust](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [NIST Zero Trust overview](https://www.nist.gov/publications/zero-trust-architecture) [Free].
- **Hands-on:** Audit your home setup: list your firewall, MFA, auto-updates, and backups. Classify each as technical/managerial/operational/physical and preventive/detective/corrective.
- **Proof of work:** Controls classification table in notes.
- **Key terms:** technical/managerial/operational/physical controls, preventive/detective/corrective/deterrent, zero trust, defense in depth, segmentation, micro-segmentation.

---

## Day 14 — Security+ objectives map + Week 2 Checkpoint

- **Objective:** Know the five Security+ exam domains (SY0-701 and its successor SY0-801) and where you stand.
- **Time:** ~2 hrs · *Minimum viable day:* download the objectives PDF and self-rate (~30 min).
- **Learn:** [CompTIA Security+ page — SY0-701 exam objectives (PDF)](https://www.comptia.org/en-us/certifications/security/) [Free] · [CompTIA Security+ V8 page — SY0-801 objectives](https://www.comptia.org/en-us/certifications/security/v8/) [Free] · [Professor Messer — SY0-701 playlist](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Download the official objectives PDF **for the version you plan to sit** (see the version note below). For each of the 5 domains, rate yourself 1–5 and note one topic to revisit. Start a "weak topics" list you'll update weekly.
- **Proof of work:** Annotated objectives PDF + self-rating in `notes/day-14-secplus-map.md`.
- **Key terms:** SY0-701 / SY0-801, domain weights (SY0-701: 12/22/18/28/20% · SY0-801: 16/24/19/27/14%), PBQ (performance-based question), passing score 750/900.

> **Version note (checked 8 Dec 2026):** CompTIA launched **Security+ V8 (SY0-801)** on 17 Nov 2026. **SY0-701** stays bookable until **11 June 2027** (English), so for now both exams exist and both give the same certification. The format is unchanged (max 90 questions, 90 minutes, pass 750/900). SY0-801 re-weights the domains, renames Domain 2 to *Threats, Vulnerabilities, and Attacks*, and adds an objective on AI-related threats (you meet those on Day 92).
>
> **Which one should you study for?** If you will sit the exam before SY0-701 retires *and* your study material is SY0-701 (most free material still is), stay with SY0-701. If your exam date is after June 2027 — or you have not started yet and can find SY0-801 material — study for SY0-801. About everything in this phase applies to both. Always confirm dates and prices on CompTIA's own page before you book.

### Week 2 Checkpoint (Days 8–14)

**Quiz:**

1. What's the difference between NAT and a firewall?
2. Name 4 types of threat actors and one example of each.
3. What's the difference between a virus, a worm, and a trojan?
4. Explain hashing vs. encryption in one sentence each.
5. What are the 3 authentication factors? Give an example of each.
6. What is zero trust, in one sentence?
7. List the 5 Security+ domains.

<details><summary>Answers</summary>

1. **NAT** translates private IPs to a public IP so many devices share one connection. A **firewall** enforces rules about what traffic is allowed/denied. (They often live in the same box but do different jobs.)
2. Nation-state (SolarWinds/Russian SVR), insider threat (disgruntled employee), hacktivist (Anonymous), organized crime (ransomware gangs).
3. **Virus** needs a host file to spread. **Worm** self-propagates over networks without a host. **Trojan** disguises itself as legitimate software.
4. **Hashing** is one-way (can't reverse it) — used to verify integrity. **Encryption** is reversible with a key — used for confidentiality.
5. Something you **know** (password), something you **have** (token/phone), something you **are** (fingerprint).
6. "Never trust, always verify" — verify every user/device/request regardless of network location.
7. General Security Concepts; Threats, Vulnerabilities & Mitigations; Security Architecture; Security Operations; Security Program Management & Oversight. (SY0-801 keeps the same five and renames the second to *Threats, Vulnerabilities, and Attacks*.)

</details>

**Mini-project:** Write a one-page **"threat actor briefing"** — pick one actor type and explain who they are, what they want, and how they attack. Commit it.

**Reflection prompt:** Which Security+ domain feels weakest? Add it to your weak-topics list.

**Rest/light day:** Skim your notes and re-read your weak-topics list. No new material.

---

## Day 15 — Security frameworks: NIST CSF & CIS Controls

- **Objective:** Explain the NIST CSF functions and the CIS Controls.
- **Time:** ~2 hrs · *Minimum viable day:* list the 6 CSF functions (~20 min).
- **Learn:** [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) [Free] · [CIS Controls](https://www.cisecurity.org/controls) [Free] · *Alt:* [Professor Messer — Frameworks](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Map 5 controls from your home lab to specific CIS Controls v8 Safeguards. Note which CSF function each supports.
- **Proof of work:** Mapping table in notes.
- **Key terms:** NIST CSF (Govern, Identify, Protect, Detect, Respond, Recover), CIS Controls, safeguard, framework, baseline.

---

## Day 16 — Risk management

- **Objective:** Explain risk assessment, qualitative vs. quantitative, and risk responses.
- **Time:** ~2 hrs · *Minimum viable day:* list the 4 risk responses (~20 min).
- **Learn:** [Professor Messer — Risk management](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [NIST risk overview](https://csrc.nist.gov) [Free].
- **Hands-on:** Do a mini risk assessment of your home network: list 5 risks, rate likelihood (1–5) and impact (1–5), and pick a response (accept/mitigate/transfer/avoid) for each.
- **Proof of work:** Mini risk register in `notes/day-16-risk-register.md`.
- **Key terms:** risk, threat, vulnerability, likelihood, impact, qualitative vs. quantitative, accept/mitigate/transfer/avoid, residual risk, risk matrix.

---

## Day 17 — Governance, compliance & policy

- **Objective:** Explain governance, compliance, and common policies.
- **Time:** ~2 hrs · *Minimum viable day:* define governance vs. compliance (~20 min).
- **Learn:** [Professor Messer — Governance & compliance](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [ISO/IEC 27001 overview](https://www.iso.org/standard/27001) [Free].
- **Hands-on:** Draft a one-page **Acceptable Use Policy** for your home lab (what's allowed, what's not, consequences). Keep it simple and realistic.
- **Proof of work:** Policy draft committed to GitHub.
- **Key terms:** governance, compliance, policy, standard, procedure, guideline, ISO 27001, SOC 2, GDPR, data classification.

---

## Day 18 — Spaced repetition: networking review

- **Objective:** Re-test networking fundamentals from memory (spaced repetition).
- **Time:** ~2 hrs · *Minimum viable day:* 10 subnetting problems + OSI recall (~30 min).
- **Learn:** Revisit your Day 2–8 notes [Free] · *Alt:* [TryHackMe — networking rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Timed drill: 10 subnetting problems, list the OSI layers, list 10 ports — all from memory. Re-study anything you missed.
- **Proof of work:** Drill scores in notes; weak spots added to weak-topics list.
- **Key terms:** (review) — note whichever terms you got wrong.

---

## Day 19 — Security+ practice & domain review

- **Objective:** Attempt practice questions and identify weak domains.
- **Time:** ~2 hrs · *Minimum viable day:* 15 practice questions (~30 min).
- **Learn:** [Professor Messer — SY0-701 practice](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* free practice quizzes for your exam version (search "Security+ SY0-701 practice test free" or "SY0-801 practice test free") [Free].
- **Hands-on:** Take a 30-question practice quiz. Log every wrong answer by domain in your weak-topics list.
- **Proof of work:** Quiz score + weak-domain list updated.
- **Key terms:** (review) — focus on the domains you scored lowest in.

---

## Day 20 — Phase 1 checkpoint + Project 1

- **Objective:** Finalize your home lab documentation and reflect on Phase 1.
- **Time:** ~2 hrs · *Minimum viable day:* finish the diagram + write the README (~45 min).
- **Learn:** Review Phase 1 goals [Free] · Preview [Phase 2](phase-2-os-scripting.md).
- **Hands-on:** Complete ** Project 1 — Home lab with documented network diagram**:
  - Final network diagram (every VM, IP, subnet, connection).
  - A `README.md` using [`../templates/project-readme-template.md`](../templates/project-readme-template.md): what you built, what you learned, what broke and how you fixed it.
  - Push to a public GitHub repo.
- **Proof of work:** **Milestone 1 complete** — public repo with diagram + README.
- **Key terms:** (phase review) — be able to explain every term from Days 1–19.

### Week 3 Checkpoint (Days 15–20)

**Quiz:**

1. List the 6 NIST CSF functions.
2. What's the difference between qualitative and quantitative risk assessment?
3. Name the 4 risk responses.
4. What's the difference between a policy, a standard, and a procedure?
5. What is a risk matrix used for?

<details><summary>Answers</summary>

1. Govern, Identify, Protect, Detect, Respond, Recover.
2. **Qualitative** uses descriptive scales (low/medium/high). **Quantitative** uses numbers (e.g., Annualized Loss Expectancy in dollars).
3. Accept, Mitigate, Transfer, Avoid.
4. **Policy** = what must be done (rules). **Standard** = how it must be done (technical specs). **Procedure** = step-by-step instructions.
5. To plot likelihood vs. impact so you can prioritize which risks to treat first.

</details>

**Mini-project:** Project 1 (above) — your first portfolio piece.

**Reflection prompt:** Look at your Day 14 self-rating. Which domains improved? Which are still weak? Set one Phase 2 goal.

**Rest/light day:** Celebrate. You now understand networking and security fundamentals. Preview Phase 2 and rest.

---

## Phase 1 exit criteria

You can, without notes:
- [ ] Explain the CIA triad, OSI model, TCP/IP, subnetting, ports, DNS/DHCP, routing/NAT/firewalls.
- [ ] Classify threat actors, malware types, and security controls.
- [ ] Explain hashing vs. encryption, MFA, zero trust, NIST CSF, and risk management.
- [ ] Show a public GitHub repo documenting your home lab (Project 1).

**Next:** [Phase 2 — Operating Systems & Scripting →](phase-2-os-scripting.md)
