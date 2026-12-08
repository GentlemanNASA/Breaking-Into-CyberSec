# Breaking into CyberSec

### A 120-day, hands-on roadmap from total beginner to job-ready junior cybersecurity professional.

> **Free-first. Lab-driven. Proof over theory.** Every day has a hands-on task and something you can show an employer. No prior knowledge assumed.

---

## Read this first — honest expectations

- **120 days will make you a *job-ready junior*, not a senior expert.** You will be competitive for entry-level roles (SOC Analyst Tier 1, Junior Security Analyst, Junior Pentester, Cloud Security Associate, GRC Associate) — not for senior or architect roles.
- **Results depend on consistency, hours invested, and how hard you network and apply.** The plan is ~2 hours/day. If you can only do 1 hour, use the **"minimum viable day"** option on each day — it keeps you moving.
- **There are no guarantees.** The cybersecurity job market is competitive, and entry-level postings are scarcer than senior ones. What *does* get people hired is demonstrable, documented skill. This roadmap is built to produce exactly that.
- **All offensive content is for authorized labs only.** You will only ever attack systems you own or that explicitly permit it (TryHackMe, Hack The Box, PortSwigger, VulnHub, your own VMs). See [`appendices/ETHICS-AND-LAW.md`](appendices/ETHICS-AND-LAW.md).

---

## Who this is for

- Complete beginners with **zero** IT/security background.
- Career changers, students, and self-taught learners who want a structured path instead of random tutorials.
- Anyone who learns best by **doing** — building, breaking, and documenting.

**You do not need:** a CS degree, expensive hardware, or paid courses. A basic laptop (8 GB RAM is comfortable; 4 GB works with care) and an internet connection are enough. Low-bandwidth and offline alternatives are flagged throughout.

---

## How to use this repo (the loop)

Every day follows the same loop. **Don't just read — do.**

1. ** Objective** — one sentence: what you'll be able to do by the end of the day.
2. ** Time** — ~2 hrs, plus a *minimum viable day* (~45 min) for busy days.
3. ** Learn** — one primary resource + alternatives, labelled [Free], [Free tier] or [Paid].
4. ** Hands-on** — a lab, room, or exercise. Never passive-only.
5. **Proof of work** — what to save, screenshot, or commit to GitHub.
6. ** Key terms** — terms you must be able to explain in plain English.

**Weekly checkpoints** (quiz + mini-project + reflection) turn knowledge into portfolio pieces. Track everything in [`appendices/PROGRESS-TRACKER.md`](appendices/PROGRESS-TRACKER.md).

> **Learning science built in:** spaced repetition (topics revisit at set intervals), active recall (weekly quizzes), and learning-by-building (8 portfolio projects).

---

## The 7 phases at a glance

| Phase | Days | Focus | You'll be able to… |
|---|---|---|---|
| [1 — Foundations](phases/phase-1-foundations.md) | 1–20 | Networking + core security concepts | Explain how networks & attacks work; map to Security+ objectives |
| [2 — OS & Scripting](phases/phase-2-os-scripting.md) | 21–40 | Linux, Windows, Active Directory, Python, Git | Work the CLI, read logs, automate with Python/Bash |
| [3 — Blue Team / Defense](phases/phase-3-blue-team.md) | 41–60 | Wireshark, SIEM, IR, MITRE ATT&CK, threat intel | Triage alerts, analyze packets, run an IR lifecycle |
| [4 — Red Team / Offense](phases/phase-4-red-team.md) | 61–80 | Pentest methodology, web, privesc, AD attacks | Run a scoped pentest and write a professional report |
| [5 — Cloud & DevSecOps](phases/phase-5-cloud-devsecops.md) | 81–95 | AWS/Azure, Docker, CI/CD, AI/LLM security | Audit a cloud account for misconfigurations |
| [6 — Specialization + Capstone](phases/phase-6-specialization.md) | 96–110 | Pick ONE track (A–E) and go deep | Complete a capstone portfolio piece |
| [7 — Career Launch](phases/phase-7-career-launch.md) | 111–120 | Resume, LinkedIn, portfolio, interviews, job search | Apply with confidence and a cert roadmap |

---

## The 5 specialization tracks (Phase 6)

You learn the shared core (Phases 1–5), then pick **one** track for Days 96–110:

| Track | Role target | Best if you… |
|---|---|---|
| **A — SOC Analyst / IR** | SOC Tier 1–2, Incident Responder | like monitoring, investigating, staying calm under pressure |
| **B — Junior Pentester / Red Team** | Junior Pentester, Security Consultant | love puzzles, breaking things (legally), and reporting |
| **C — Cloud Security** | Cloud Security Associate | want the fastest-growing, best-paid path |
| **D — GRC / Compliance** | GRC Analyst, Risk/Compliance Associate | are detail-oriented and a strong communicator |
| **E — Malware Analysis / DFIR** *(stretch)* | DFIR / Malware Analyst (junior) | want the deepest technical challenge |

Details, capstones, and timed challenges are in [`phases/phase-6-specialization.md`](phases/phase-6-specialization.md).

---

## The 8 milestone projects (your portfolio)

These are the pieces that make you hireable. Each has a README template in [`templates/`](templates/project-readme-template.md).

| # | Project | Built in |
|---|---|---|
| 1 | Home lab with documented network diagram | Phase 1 |
| 2 | Python port scanner **or** log parser | Phase 2 |
| 3 | SIEM dashboard detecting simulated attacks | Phase 3 |
| 4 | Packet-capture analysis write-up | Phase 3 |
| 5 | Full pentest-style report on a vulnerable VM | Phase 4 |
| 6 | Phishing email investigation report | Phase 3/6 |
| 7 | Cloud misconfiguration audit | Phase 5 |
| 8 | Capstone: IR **or** pentest portfolio piece | Phase 6 |

---

## How progress is measured

- **Daily:** proof of work committed to GitHub.
- **Weekly:** checkpoint quiz (5–10 Qs) + mini-project + reflection.
- **At Days 30 / 60 / 90 / 120:** skills self-assessment in [`appendices/PROGRESS-TRACKER.md`](appendices/PROGRESS-TRACKER.md).
- **End goal:** a public GitHub portfolio + a certification roadmap (see [`appendices/CERTIFICATIONS.md`](appendices/CERTIFICATIONS.md)).

---

## Free-first & low-cost philosophy

- **Every single day is completable at zero cost.** Paid options are flagged [Paid] and always have a [Free] alternative.
- **Low-spec friendly:** use free tiers (TryHackMe free rooms, Hack The Box free tier, PortSwigger — all free), cloud free tiers, and lightweight VMs.
- **Low-bandwidth friendly:** prefer text-based labs (OverTheWire, picoCTF, PortSwigger) and downloadable PDFs over streaming video where possible. Offline-capable options are noted.

---

## Start Here (Day 0 setup)

Do this **before** Day 1. Full checklist in [`phases/phase-1-foundations.md`](phases/phase-1-foundations.md) (Day 0).

1. **Create accounts:** GitHub, TryHackMe, Hack The Box, PortSwigger Web Security Academy.
2. **Set up a home lab:** VirtualBox (free) + Kali Linux, Ubuntu, and a Windows evaluation VM. (pfSense optional.)
3. **Pick a note system:** Obsidian (free, offline) or Notion.
4. **Set your schedule:** block ~2 hrs/day. Put it on your calendar like a job.
5. **Read the rules:** [`appendices/ETHICS-AND-LAW.md`](appendices/ETHICS-AND-LAW.md) — know what "authorized" means before you touch a single tool.
6. **Fork/clone this repo** and start ticking boxes in [`appendices/PROGRESS-TRACKER.md`](appendices/PROGRESS-TRACKER.md).

Then open [`phases/phase-1-foundations.md`](phases/phase-1-foundations.md) and start **Day 1**.

---

## Table of contents

- [The 7 phases](#the-7-phases-at-a-glance)
- [The 5 specialization tracks](#the-5-specialization-tracks-phase-6)
- [The 8 milestone projects](#the-8-milestone-projects-your-portfolio)
- [How progress is measured](#how-progress-is-measured)
- [Free-first & low-cost philosophy](#free-first--low-cost-philosophy)
- [Start Here (Day 0 setup)](#start-here-day-0-setup)

### Phase files
- [Phase 1 — Foundations (Days 1–20)](phases/phase-1-foundations.md)
- [Phase 2 — Operating Systems & Scripting (Days 21–40)](phases/phase-2-os-scripting.md)
- [Phase 3 — Defensive Security / Blue Team (Days 41–60)](phases/phase-3-blue-team.md)
- [Phase 4 — Offensive Security / Red Team (Days 61–80)](phases/phase-4-red-team.md)
- [Phase 5 — Cloud, DevSecOps & Modern Security (Days 81–95)](phases/phase-5-cloud-devsecops.md)
- [Phase 6 — Specialization & Capstone (Days 96–110)](phases/phase-6-specialization.md)
- [Phase 7 — Career Launch (Days 111–120)](phases/phase-7-career-launch.md)

### Appendices
- [`appendices/RESOURCES.md`](appendices/RESOURCES.md) — categorized mega-list with free alternatives
- [`appendices/CERTIFICATIONS.md`](appendices/CERTIFICATIONS.md) — cert roadmap by track, cost, and timing
- [`appendices/CHEATSHEETS.md`](appendices/CHEATSHEETS.md) — Linux, Nmap, Wireshark, event IDs, Splunk/KQL, Git, regex, ports, payloads, Python *(in progress)*
- [`appendices/GLOSSARY.md`](appendices/GLOSSARY.md) — 200+ terms in plain English *(in progress)*
- [`appendices/TOOLS.md`](appendices/TOOLS.md) — essential tools with install guides *(in progress)*
- [`appendices/INTERVIEW-PREP.md`](appendices/INTERVIEW-PREP.md) — question bank with model answers *(in progress)*
- [`appendices/CAREER-GUIDE.md`](appendices/CAREER-GUIDE.md) — roles, salaries (with sources), remote/global options
- [`appendices/PROGRESS-TRACKER.md`](appendices/PROGRESS-TRACKER.md) — 120-day checkbox tracker + self-assessments
- [`appendices/ETHICS-AND-LAW.md`](appendices/ETHICS-AND-LAW.md) — authorization, disclosure, bug bounties, legal risks
- [`appendices/CONTRIBUTING.md`](appendices/CONTRIBUTING.md) — how to contribute

### Templates
- [`templates/project-readme-template.md`](templates/project-readme-template.md) — copy for each milestone project

---

## Contributing & license

Contributions welcome — see [`appendices/CONTRIBUTING.md`](appendices/CONTRIBUTING.md). Licensed under [MIT](LICENSE).

---

## Sources & verification

Salary, demand, and exam details are cited in [`appendices/CAREER-GUIDE.md`](appendices/CAREER-GUIDE.md) and [`appendices/CERTIFICATIONS.md`](appendices/CERTIFICATIONS.md) (BLS, CyberSeek, ISC2, Robert Half, CompTIA). Resources were chosen for being current and free-first; anything possibly outdated is flagged. **Always verify prices and exam versions on the official vendor page before you pay.** Links and facts were last checked on 8 December 2026.

*Built as an open, free resource...most probably because I feel lazy to teach but If this helps you, star the repo and share the gospel😅.**
