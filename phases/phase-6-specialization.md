# Phase 6 — Specialization & Capstone (Days 96–110)

> **Goal:** Pick **one** track, go deep for eight days, then build a capstone that proves you can do the job. This is where you become hireable for a specific role.
>
> **Milestone project:** Project 8 — Capstone (Day 109), specific to your track.
>
> **Golden rule:** every lab here is your own machine, a purpose-built practice platform, or a public training dataset. Nothing in this phase touches a system you do not own or have written permission to test. See [`../appendices/ETHICS-AND-LAW.md`](../appendices/ETHICS-AND-LAW.md).

---

## Pick your track

| Track | Role target | Pick it if you… | Phase you enjoyed most |
|---|---|---|---|
| **A — SOC Analyst / IR** | SOC Tier 1–2, Incident Responder | like investigating and staying calm under pressure | Phase 3 |
| **B — Junior Pentester / Red Team** | Junior Pentester, Security Consultant | love puzzles, breaking things legally, and writing it up | Phase 4 |
| **C — Cloud Security** | Cloud Security Associate | like infrastructure, automation and policy as code | Phase 5 |
| **D — GRC / Compliance** | GRC Analyst, Risk or Compliance Associate | are organised, like writing, and enjoy asking "how do we know?" | Days 15–19 |
| **E — Malware Analysis / DFIR** *(stretch)* | Junior DFIR or Malware Analyst | want the deepest technical work and have patience | Day 60 |

**How to decide:** compare your Day 60 and Day 90 self-assessments. Choose the area where you scored well **and** had the most fun. Entry-level openings are most common for Track A and Track D; Tracks B and E have fewer junior roles and more competition. You can change direction later — the core skills carry over.

**How each day works:** every day has one shared objective. Do **only your track's line**. Each line gives a task, a primary resource and an alternative. Platform rooms change often, so where a platform is named without a specific lab, search it for the topic.

---

## Day 96 — Choose your track & plan

- **Objective:** Commit to one track and write a plan for the next 14 days.
- **Time:** ~2 hrs · *Minimum viable day:* choose a track and write three goals (~30 min).
- **Learn:** the table above · [`../appendices/CERTIFICATIONS.md`](../appendices/CERTIFICATIONS.md) (your track's certification path) [Free] · *Alt:* [NICCS Cyber Career Pathways Tool](https://niccs.cisa.gov/tools/cyber-career-pathways-tool) [Free] · [CyberSeek career pathway](https://www.cyberseek.org/pathway.html) [Free].
- **Hands-on:** Read three real job adverts for your target role and list the ten skills they repeat. In `notes/day-96-track-choice.md` write your track, your reasons, three measurable goals for Day 110, and the certification you will aim for next. If you chose Track E, build your isolated analysis VM today (see Day 97).
- **Proof of work:** Track-choice note committed.
- **Key terms:** specialization, job description, required vs. preferred skills, target certification.

---

## Days 97–104 — Track deep-dive

### Day 97 — Core tooling

- **Objective:** Become fluent in the main tool of your track.
- **Time:** ~2 hrs · *Minimum viable day:* complete one lab or one case (~45 min).
- **Learn / Hands-on (your track only):**
  - **A — SOC/IR:** Solve the beginner KC7 case and save five KQL queries with a comment explaining each. *Learn:* [KC7](https://kc7cyber.com) [Free] · *Alt:* [KQL tutorial — common operators](https://learn.microsoft.com/en-us/kusto/query/tutorials/learn-common-operators) [Free] · [Splunk SPL Search Reference](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference) [Free].
  - **B — Pentest:** Solve three PortSwigger labs from a topic you have not touched (SSRF, file upload or path traversal). *Learn:* [PortSwigger learning paths](https://portswigger.net/web-security/learning-paths) [Free] · *Alt:* [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) [Free] run locally.
  - **C — Cloud:** Draw a secure landing zone for a 20-person company: identity, network segments, logging, guardrails. *Learn:* [Azure landing zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/) [Free] · *Alt:* [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) [Free].
  - **D — GRC:** Invent a 20-person company (you will reuse it all phase). Write a one-page NIST CSF 2.0 profile: current and target state for each of the six functions. *Learn:* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) [Free] · *Alt:* [CIS Controls](https://www.cisecurity.org/controls) [Free] · [Simply Cyber (YouTube)](https://www.youtube.com/@SimplyCyber) [Free].
  - **E — DFIR/Malware:** Build an isolated analysis VM (host-only network, no shared folders, snapshot taken). Triage one training sample statically: hashes, `file`, `strings`, packer check. *Learn:* [PMAT-labs training samples](https://github.com/HuskyHacks/PMAT-labs) [Free] · *Alt:* [REMnux](https://remnux.org) [Free] · [FLARE-VM](https://github.com/mandiant/flare-vm) [Free] · [RE101 workshop](https://malwareunicorn.org/workshops/re101.html) [Free].
- **Proof of work:** `track/day-97.md` with what you did, screenshots and three things you learned.
- **Key terms:** A: KQL/SPL, pivot, time window · B: SSRF, path traversal · C: landing zone, guardrail · D: profile, current vs. target state · E: static analysis, hash, packer.

> **Track E safety rules:** training samples are real malware. Never open them on your host, never bridge the VM to your home network, keep them in password-protected archives, and restore the snapshot after every session.

### Day 98 — Detection, attack paths and analysis

- **Objective:** Go one level deeper: from using the tool to reasoning with it.
- **Time:** ~2 hrs · *Minimum viable day:* the first half of your track's task (~45 min).
- **Learn / Hands-on:**
  - **A:** Read five Sigma rules for techniques you have seen, then write your own rule for a suspicious encoded PowerShell command and map it to ATT&CK. *Learn:* [Sigma](https://sigmahq.io) [Free] · *Alt:* [Atomic Red Team](https://atomicredteam.io) [Free] (to generate test events in your own VM) · [MITRE CAR](https://car.mitre.org) [Free].
  - **B:** Map attack paths in your own AD lab with BloodHound and explain the shortest path to Domain Admin. *Learn:* [BloodHound docs](https://bloodhound.specterops.io) [Free] · *Alt:* [GOAD lab](https://github.com/Orange-Cyberdefense/GOAD) [Free] (heavy; use the light variant) · [HackTricks](https://hacktricks.wiki) [Free].
  - **C:** Analyse the public flaws.cloud CloudTrail dataset with `jq` or Python: top event names, source IPs, error codes, signs of enumeration. *Learn:* [flaws.cloud CloudTrail dataset](https://summitroute.com/blog/2020/10/09/public_dataset_of_cloudtrail_logs_from_flaws_cloud/) [Free] · *Alt:* [Stratus Red Team](https://github.com/DataDog/stratus-red-team) [Free] (which logs each attack technique produces).
  - **D:** Build a ten-row risk register for your company: asset, threat, vulnerability, likelihood, impact, treatment, owner, residual risk. *Learn:* [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) [Free] · *Alt:* [FAIR Institute](https://www.fairinstitute.org) [Free] · [CISO Assistant (open-source GRC tool)](https://github.com/intuitem/ciso-assistant-community) [Free].
  - **E:** Analyse a practice memory image with Volatility 3: `windows.info`, `windows.pstree`, `windows.cmdline`, `windows.netscan`, `windows.malfind`. *Learn:* [Volatility 3](https://github.com/volatilityfoundation/volatility3) [Free] · *Alt:* [MemLabs images](https://github.com/stuxnet999/MemLabs) [Free].
- **Proof of work:** `track/day-98.md` plus the artefact (rule, graph screenshot, queries, register or plugin output).
- **Key terms:** A: Sigma, detection logic, false positive · B: attack path, ACL abuse, Kerberoasting · C: CloudTrail, enumeration · D: inherent vs. residual risk, risk owner · E: process tree, injected code.

### Day 99 — A realistic scenario

- **Objective:** Apply your track skill to a complete, realistic scenario.
- **Time:** ~2 hrs · *Minimum viable day:* work the scenario for 45 minutes and write what you found.
- **Learn / Hands-on:**
  - **A:** Solve one free blue-team challenge end to end and write a timeline, an IOC list and an ATT&CK mapping. *Learn:* [CyberDefenders](https://cyberdefenders.org/blueteam-ctf-challenges/) [Free tier] · *Alt:* [Blue Team Labs Online](https://blueteamlabs.online) [Free tier] · [LetsDefend](https://letsdefend.io) [Free tier].
  - **B:** Test an API you are allowed to test. *Learn:* [PortSwigger — API testing](https://portswigger.net/web-security/api-testing) [Free] · *Alt:* [OWASP crAPI](https://github.com/OWASP/crAPI) [Free] run locally · [OWASP API Security Top 10](https://owasp.org/API-Security/) [Free].
  - **C:** Work three scenarios in a vulnerable Kubernetes lab, or run a benchmark scan of your kind cluster, and map each finding to the OWASP Kubernetes Top Ten. *Learn:* [Kubernetes Goat](https://github.com/madhuakula/kubernetes-goat) [Free] · *Alt:* [kube-bench](https://github.com/aquasecurity/kube-bench) [Free] · [Killercoda](https://killercoda.com) [Free tier].
  - **D:** Map ten of your company's controls across frameworks: NIST CSF subcategory ↔ NIST SP 800-53 control ↔ CIS Control. *Learn:* [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) [Free] · *Alt:* [AICPA SOC overview](https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services) [Free] · [ISO/IEC 27001](https://www.iso.org/standard/27001) [Paid] (the standard is paid; summaries of its control titles are free).
  - **E:** Open a beginner crackme or training sample in Ghidra: find `main`, rename three functions, and explain the logic in plain English. *Learn:* [Ghidra](https://github.com/NationalSecurityAgency/ghidra) [Free] · *Alt:* [crackmes.one](https://crackmes.one) [Free] (user-submitted binaries — VM only).
- **Proof of work:** `track/day-99.md` written as a short report, not as raw notes.
- **Key terms:** A: timeline, IOC, pivot · B: BOLA, mass assignment · C: workload hardening, admission control · D: control mapping, common control · E: disassembly, decompiler, control flow.

### Day 100 — Timed challenge

- **Objective:** Perform under time pressure: **90 minutes on the clock**, then 30 minutes to write up.
- **Time:** ~2 hrs · *Minimum viable day:* 45 minutes timed plus a five-line write-up.
- **Learn / Hands-on:**
  - **A:** 90 minutes on a challenge you have not seen. Then pick one CISA tabletop scenario and write your decision at each step. *Learn:* [CISA Tabletop Exercise Packages](https://www.cisa.gov/resources-tools/services/cisa-tabletop-exercise-packages) [Free] · *Alt:* [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) [Free].
  - **B:** 90 minutes on one easy practice machine with no walkthrough. Then write one client-ready finding with a CVSS score. *Learn:* [Hack The Box](https://www.hackthebox.com) [Free tier] · *Alt:* [VulnHub](https://www.vulnhub.com) [Free] (download once, works offline) · [CVSS calculator](https://www.first.org/cvss/calculator/3.1) [Free].
  - **C:** 90 minutes on flAWS 2, attacker or defender path. *Learn:* [flAWS 2](http://flaws2.cloud) [Free] · *Alt:* [Pwned Labs](https://pwnedlabs.io) [Free tier] · [CloudGoat](https://github.com/RhinoSecurityLabs/cloudgoat) [Free] (runs in your own AWS account and uses credits — destroy it afterwards).
  - **D:** 90 minutes: for five controls (start with "MFA is enforced for all administrator accounts"), write the test procedure, evidence required, sample size and pass/fail criteria. Then write one audit finding. *Learn:* [CISA Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) [Free] · *Alt:* [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) [Free].
  - **E:** 90 minutes: triage an unseen training sample and write a YARA rule for it. Test the rule against the sample and against clean files. *Learn:* [YARA documentation](https://virustotal.github.io/yara/) [Free] · *Alt:* [YARA-X](https://virustotal.github.io/yara-x/) [Free] · [capa](https://github.com/mandiant/capa) [Free].
- **Proof of work:** `track/day-100-timed.md`: what you finished, where you got stuck, what you would do differently.
- **Key terms:** A: inject, escalation, decision log · B: foothold, CVSS vector · C: role assumption, credential exposure · D: test of design vs. operating effectiveness, sampling · E: YARA string, condition, false positive.

### Day 101 — Automation & efficiency

- **Objective:** Automate or systematise one repetitive task in your track.
- **Time:** ~2 hrs · *Minimum viable day:* a working first version, however small (~45 min).
- **Learn / Hands-on:**
  - **A:** Write a Python script that takes an IP, domain or hash and returns a reputation summary from a free API. Keep the API key in an environment variable. *Learn:* [VirusTotal](https://www.virustotal.com) [Free tier] · *Alt:* [Shuffle](https://github.com/Shuffle/Shuffle) [Free] · [n8n](https://n8n.io) [Free tier].
  - **B:** Run an enumeration script on your own Linux and Windows lab VMs, then reproduce its three best findings by hand. *Learn:* [PEASS-ng](https://github.com/peass-ng/PEASS-ng) [Free] · *Alt:* [GTFOBins](https://gtfobins.org) [Free] · [LOLBAS](https://lolbas-project.github.io) [Free].
  - **C:** Run Checkov or Prowler from a scheduled GitHub Actions workflow, with every action pinned to a commit SHA. *Learn:* [Prowler docs](https://docs.prowler.com) [Free] · *Alt:* [Microsoft Defender for Cloud docs](https://learn.microsoft.com/en-us/azure/defender-for-cloud/) [Free].
  - **D:** Draft an Acceptable Use Policy and an Access Control Policy for your company: purpose, scope, statements, roles, enforcement, review date. *Learn:* [SANS policy templates](https://www.sans.org/information-security-policy/) [Free] · *Alt:* [CISA Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) [Free].
  - **E:** Compare your static findings with a public sandbox report for the same training sample, then observe it in your isolated VM. *Learn:* [Hybrid Analysis](https://www.hybrid-analysis.com) [Free tier] · *Alt:* [ANY.RUN](https://any.run) [Free tier] · [Triage](https://tria.ge) [Free tier].
- **Proof of work:** The script, workflow, policy or comparison in your track folder.
- **Key terms:** A: enrichment, SOAR, playbook · B: enumeration, SUID, misconfigured service · C: CSPM, scheduled scan · D: policy vs. standard vs. procedure · E: dynamic analysis, sandbox, behavioural indicator.

> **Never upload confidential files to public scanning services.** Anything you submit to a public sandbox or reputation site may become visible to others. Look up hashes instead.

### Day 102 — How the job really works + Week 16 Checkpoint

- **Objective:** Practise the unglamorous part of your role, then test the week.
- **Time:** ~2 hrs · *Minimum viable day:* the Week 16 quiz for your track (~30 min).
- **Learn / Hands-on:**
  - **A:** Write a shift-handover note and an escalation ticket for your Day 99 investigation. Then extract the timeline from one published intrusion report. *Learn:* [The DFIR Report](https://thedfirreport.com) [Free] · *Alt:* [Traffic Light Protocol](https://www.first.org/tlp/) [Free].
  - **B:** Read three bug-bounty programme policies and list scope, exclusions and safe-harbour terms. Read five disclosed reports. **Do not test anything today.** *Learn:* [Hacker101](https://www.hacker101.com) [Free] · *Alt:* [Bugcrowd University](https://www.bugcrowd.com/hackers/bugcrowd-university/) [Free] · [HackerOne Hacktivity](https://hackerone.com/hacktivity) [Free].
  - **C:** Start your target certification's free training and take one practice assessment. *Learn:* [Microsoft Learn — Azure Fundamentals](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/) [Free] · *Alt:* [AWS Skill Builder](https://skillbuilder.aws/) [Free tier].
  - **D:** Assess a real SaaS vendor using only public information (trust page, published certifications, registry entries). Write a one-page vendor-risk summary and a ten-question questionnaire. *Learn:* [CSA STAR registry](https://cloudsecurityalliance.org/star) [Free] · *Alt:* [Cloud Controls Matrix](https://cloudsecurityalliance.org/research/cloud-controls-matrix) [Free].
  - **E:** Examine a public practice disk image and build a timeline of user activity. *Learn:* [NIST CFReDS](https://cfreds.nist.gov) [Free] · *Alt:* [Autopsy](https://www.autopsy.com) [Free] · [Eric Zimmerman's tools](https://ericzimmerman.github.io) [Free] · [SANS DFIR posters](https://www.sans.org/posters/) [Free].
- **Proof of work:** The handover note, policy summary, practice score, vendor summary or timeline + quiz score in `notes/week-16-checkpoint.md`.
- **Key terms:** A: handover, escalation, MTTD/MTTR · B: scope, safe harbour, duplicate · C: exam objective, practice assessment · D: third-party risk, attestation, due diligence · E: artefact, timeline, chain of custody.

#### Week 16 Checkpoint (Days 96–102)

**Quiz — everyone answers 1–3, then your own track's three questions:**

1. Which three skills appeared most often in the job adverts you read on Day 96?
2. What is the difference between a tool's output and a finding?
3. Explain your Day 100 timed result to a non-technical person in three sentences.

- **A:** (a) What is a Sigma rule and why is it vendor-neutral? (b) What makes a detection noisy? (c) What must a handover note contain?
- **B:** (a) What does BloodHound show that a port scan cannot? (b) What is BOLA? (c) Why must you read a programme's scope before testing?
- **C:** (a) What is recorded in CloudTrail or the Azure activity log? (b) What is a guardrail? (c) Why run posture scans on a schedule?
- **D:** (a) Inherent vs. residual risk? (b) Policy vs. standard vs. procedure? (c) What is good audit evidence?
- **E:** (a) Static vs. dynamic analysis? (b) Why analyse memory as well as disk? (c) What makes a YARA rule too broad?

<details><summary>Answers</summary>

1–3 are your own. For 2: output is raw data; a **finding** is a verified issue with evidence, impact and a recommendation.

- **A:** (a) A detection written in a generic YAML format that converts to many SIEM query languages. (b) Logic that matches normal activity, causing false positives. (c) Open cases and their status, what was done, what is pending, who owns it, anything time-critical.
- **B:** (a) Relationships and permissions between AD objects that chain into a route to high privilege. (b) Broken Object Level Authorization: reading or changing another user's object by changing an identifier. (c) Testing outside scope is unauthorized access, whatever your intent.
- **C:** (a) Management actions: who did what, when, from where. (b) A preventive rule (policy) that stops unsafe configuration from being created. (c) Configuration drifts; a scan is only true for the moment it ran.
- **D:** (a) Risk before controls vs. risk remaining after them. (b) What must be done / the specific required measure / the step-by-step method. (c) Relevant, reliable, dated, from the system of record, covering the audit period.
- **E:** (a) Examining a file without running it vs. observing it run in isolation. (b) Memory holds running processes, injected code, keys and network connections that never touch disk. (c) Strings or conditions common to legitimate software, so it matches clean files.

</details>

**Mini-project:** Turn your best lab of the week into a 400-word public write-up.

**Reflection prompt:** Are you still happy with your track? If not, switch today — you lose five days, not a career.

**Rest / light day:** If you are tired, do only the quiz and take the rest of the day off.

### Day 103 — Full-length scenario

- **Objective:** Work one larger scenario from start to finish without a walkthrough.
- **Time:** ~2–3 hrs · *Minimum viable day:* the first 60 minutes, with notes.
- **Learn / Hands-on:**
  - **A:** Investigate a multi-stage intrusion and draft an incident report. *Learn:* an intermediate [KC7](https://kc7cyber.com) case [Free] · *Alt:* [malware-traffic-analysis.net exercises](https://www.malware-traffic-analysis.net) [Free] · [Splunk BOTS v3 dataset](https://github.com/splunk/botsv3) [Free] (large download).
  - **B:** Take a harder practice machine as far as you can alone for 90 minutes, then use a video walkthrough of a retired machine to fill the gaps. *Learn:* [Hack The Box](https://www.hackthebox.com) [Free tier] · *Alt:* [IppSec walkthrough search](https://ippsec.rocks) [Free] · [OffSec Proving Grounds](https://www.offsec.com/products/proving-grounds/) [Free tier].
  - **C:** Run one attack-and-defend scenario and document the attack path, the log evidence and the fix. *Learn:* [flAWS 2](http://flaws2.cloud) defender path [Free] · *Alt:* [CloudFoxable](https://github.com/BishopFox/cloudfoxable) [Free] or [AzureGoat](https://github.com/ine-labs/AzureGoat) [Free] (both deploy into your own account — destroy afterwards).
  - **D:** Assess your company against CIS Controls Implementation Group 1: mark each safeguard implemented, partial or missing, and list the ten biggest gaps. *Learn:* [CIS Controls](https://www.cisecurity.org/controls) [Free] (registration required) · *Alt:* [CISA Cybersecurity Performance Goals](https://www.cisa.gov/cross-sector-cybersecurity-performance-goals) [Free].
  - **E:** Produce a first full analysis of one training sample: static, dynamic, IOCs, ATT&CK mapping. *Learn:* [PMAT-labs](https://github.com/HuskyHacks/PMAT-labs) [Free] · *Alt:* [MITRE ATT&CK](https://attack.mitre.org) [Free] · [FLOSS](https://github.com/mandiant/flare-floss) [Free].
- **Proof of work:** `track/day-103.md` as a draft report.
- **Key terms:** A: kill chain, scope of compromise · B: lateral movement, pivoting · C: detection gap, remediation · D: gap assessment, safeguard · E: capability, persistence mechanism.

### Day 104 — Capstone planning

- **Objective:** Scope Project 8 so that it is finishable in five days.
- **Time:** ~2 hrs · *Minimum viable day:* a one-page scope with success criteria (~45 min).
- **Learn:** the capstone table below · [`../templates/project-readme-template.md`](../templates/project-readme-template.md) [Free] · *Alt:* [public pentest reports](https://github.com/juliocesarfort/public-pentesting-reports) [Free] (to see what professional reports look like, whatever your track).
- **Hands-on:** Write `capstone/PLAN.md`: goal, scope, what is out of scope, an authorization statement (even for your own lab — it is a habit), tools, day-by-day plan for Days 105–109, deliverables and three success criteria.
- **Proof of work:** `capstone/PLAN.md` committed.
- **Key terms:** scope, deliverable, success criterion, rules of engagement, out of scope.

| Track | Capstone (Project 8) | Required deliverables |
|---|---|---|
| **A** | Simulate a three-to-five-step attack in your own lab, detect it in your SIEM and investigate it | Incident report (summary, timeline, scope, IOCs, ATT&CK mapping, containment, recovery, lessons learned) + two detection rules |
| **B** | Full penetration test of a vulnerable VM or lab network you have not reported on before | Report: executive summary, scope and rules of engagement, method, findings with CVSS, attack narrative, remediation, evidence |
| **C** | Build a small insecure environment as code, audit it, harden it, and prove the difference | Architecture diagram, before/after scan results, hardened code, pipeline check, findings report |
| **D** | Complete GRC package for your fictional company | Scope statement, asset inventory, gap assessment, 15-row risk register, two policies, vendor assessment, remediation roadmap, one-page executive summary |
| **E** | Full malware analysis report, or a forensic investigation of a public disk or memory image | Report: summary, method, findings, timeline or behaviour, IOCs, YARA rule or artefact list, conclusions |

> **Publishing rule for Track B:** only publish write-ups of machines the platform allows — on Hack The Box that means **retired** machines. VulnHub VMs and your own lab are always safe to write about.

---

## Days 105–109 — Capstone build

Work in short loops: do, capture evidence, write two sentences, commit. Do not leave the writing until Day 109.

### Day 105 — Capstone build 1: set up and baseline

- **Objective:** Build the environment and record its starting state.
- **Time:** ~2 hrs · *Minimum viable day:* environment running and one baseline artefact captured (~45 min).
- **Learn / Hands-on:** A: lab and log sources confirmed working · B: target deployed, scope written, first enumeration · C: insecure version deployed or written, first scan saved · D: scope statement and asset inventory · E: sample or image hashed, lab snapshotted. *Learn:* your own Phase 3–5 notes · *Alt:* the track resources above.
- **Proof of work:** `capstone/day-105.md` + baseline evidence.
- **Key terms:** baseline, evidence, reproducibility.

### Day 106 — Capstone build 2: core work

- **Objective:** Do the central piece of the work.
- **Time:** ~2 hrs · *Minimum viable day:* one complete step with evidence (~45 min).
- **Learn / Hands-on:** A: run the simulated attack and capture the logs · B: gain a foothold · C: triage findings and choose what to fix · D: gap assessment · E: static analysis or first-pass artefact review. *Learn:* your notes · *Alt:* [MITRE ATT&CK](https://attack.mitre.org) [Free] for naming what you see.
- **Proof of work:** `capstone/day-106.md` with screenshots or output.
- **Key terms:** finding, evidence, attack technique.

### Day 107 — Capstone build 3: go deeper

- **Objective:** Complete the analysis.
- **Time:** ~2 hrs · *Minimum viable day:* one further step with evidence (~45 min).
- **Learn / Hands-on:** A: investigate, build the timeline, write detections · B: escalate privileges, collect proof · C: implement fixes and re-scan · D: risk register and policies · E: dynamic analysis or timeline reconstruction. *Learn:* your notes · *Alt:* [`../appendices/CHEATSHEETS.md`](../appendices/CHEATSHEETS.md) [Free].
- **Proof of work:** `capstone/day-107.md`.
- **Key terms:** root cause, impact, remediation.

### Day 108 — Capstone build 4: finish and draft

- **Objective:** Stop doing new technical work and draft the whole report.
- **Time:** ~2 hrs · *Minimum viable day:* an executive summary and a findings list (~45 min).
- **Learn / Hands-on:** Fill every section of your report, even roughly. Write the executive summary for a reader with no technical background. Check that each finding has evidence, impact and a recommendation. *Learn:* [TCM Security sample pentest report](https://github.com/hmaverickadams/TCM-Security-Sample-Pentest-Report) [Free] · *Alt:* [The DFIR Report](https://thedfirreport.com) [Free] (for incident-style writing).
- **Proof of work:** Complete first draft in `capstone/REPORT.md`.
- **Key terms:** executive summary, severity, recommendation.

### Day 109 — Capstone polish: Project 8

- **Objective:** Turn the draft into a portfolio piece a stranger can follow.
- **Time:** ~2 hrs · *Minimum viable day:* proofread the report and write the README (~45 min).
- **Learn / Hands-on:** Proofread aloud. Redact names, IPs, keys and anything personal. Write the README from the template. Ask one person to read the summary and tell you what they understood. Push to a public repo. *Learn:* [`../templates/project-readme-template.md`](../templates/project-readme-template.md) [Free] · *Alt:* [GitHub Markdown guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) [Free].
- **Proof of work:** **Milestone 8 complete** — public capstone repo with report, evidence and README.
- **Key terms:** redaction, reproducible, portfolio piece.

---

## Day 110 — Present the capstone + Week 17 / Phase 6 Checkpoint

- **Objective:** Explain your capstone clearly and assess the phase.
- **Time:** ~2 hrs · *Minimum viable day:* record a three-minute walkthrough and take the quiz (~45 min).
- **Learn:** the exit criteria below · preview [Phase 7](phase-7-career-launch.md) · *Alt:* [`../appendices/INTERVIEW-PREP.md`](../appendices/INTERVIEW-PREP.md) (the "tell me about a project" question) [Free].
- **Hands-on:** Record a three-to-five-minute walkthrough of the capstone, or write a 500-word summary post. Draft the **Day 120 self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md) in pencil — you will finalise it on Day 120. Take the quiz.
- **Proof of work:** Walkthrough or post linked from the capstone README + draft self-assessment.
- **Key terms:** be able to explain your capstone end to end without notes.

### Week 17 / Phase 6 Checkpoint (Days 103–110)

**Quiz:**

1. What makes a project portfolio-worthy?
2. What is the difference between a finding and a recommendation?
3. Explain your capstone to a hiring manager in 60 seconds.
4. What was out of scope in your capstone, and why does stating it matter?
5. Which certification will you pursue next, and why that one?
6. What is your biggest remaining skill gap?

<details><summary>Answers</summary>

1. It is complete, documented and reproducible, and a stranger can understand what you did and verify it.
2. A **finding** is what you discovered, with evidence and impact. A **recommendation** is what should be done about it.
3. Problem → what you did → what you found → what you would do next → how it relates to the job. Practise it aloud.
4. Your answer. Stating scope shows you understand authorization and prevents readers assuming you tested more than you did.
5. Your answer — check it against [`../appendices/CERTIFICATIONS.md`](../appendices/CERTIFICATIONS.md).
6. Your answer. Be honest: it becomes your plan after Day 120.

</details>

**Mini-project:** Project 8 — your capstone.

**Reflection prompt:** Look at all eight projects. Which one best represents the job you want? That is the one you lead with.

**Rest / light day:** Rest. You have built a real portfolio.

---

## Phase 6 exit criteria

You can, without notes:

- [ ] Explain your track's core skills and tools, and where they fit in a security team.
- [ ] Complete a realistic scenario in your track under time pressure.
- [ ] Present a capstone that proves your skill (Project 8).
- [ ] Name your next certification and why.

**Next:** [Phase 7 — Career Launch →](phase-7-career-launch.md)
