# Phase 3 — Defensive Security / Blue Team (Days 41–60)

> **Goal:** Learn to *defend* — analyze network traffic, build detections in a SIEM, hunt threats with MITRE ATT&CK, investigate phishing, and run incident response. This is the most hireable skill set for entry-level SOC roles.
>
> **Milestone projects:** Project 3 (SIEM dashboard, Day 53) · Project 4 (packet-capture write-up, Day 46) · Project 6 (phishing investigation, Day 58).

---

## Day 41 — Wireshark intro

- **Objective:** Capture and read packets in Wireshark.
- **Time:** ~2 hrs · *Minimum viable day:* capture + follow one TCP stream (~30 min).
- **Learn:** [Wireshark documentation](https://www.wireshark.org/docs/) [Free] · *Alt:* [TryHackMe — "Wireshark" room](https://tryhackme.com) [Free tier].
- **Hands-on:** Install Wireshark on your VM. Capture traffic on your lab interface for 2 minutes. Filter by protocol. Right-click a packet → **Follow → TCP Stream** and read the conversation.
- **Proof of work:** Capture file (`.pcap`) + notes in `notes/day-41-wireshark.md`.
- **Key terms:** pcap, capture filter, display filter, TCP stream, packet, frame, interface.

---

## Day 42 — Wireshark filters & analysis

- **Objective:** Use display filters to isolate interesting traffic.
- **Time:** ~2 hrs · *Minimum viable day:* 5 filters from memory (~30 min).
- **Learn:** [Wireshark display filter reference](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html) [Free] · *Alt:* [TryHackMe — Wireshark rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Practice filters: `ip.addr == 192.168.1.1`, `tcp.port == 80`, `http.request`, `dns`, `icmp`. Find a full TCP handshake (SYN → SYN-ACK → ACK). Export an HTTP object.
- **Proof of work:** Filter cheat-list in `notes/day-42-filters.md`.
- **Key terms:** display filter, `ip.addr`, `tcp.port`, `http.request`, follow stream, handshake, export objects.

---

## Day 43 — tcpdump & packet analysis

- **Objective:** Capture packets from the command line with tcpdump.
- **Time:** ~2 hrs · *Minimum viable day:* capture to a file + open in Wireshark (~30 min).
- **Learn:** [tcpdump man page](https://www.tcpdump.org/manpages/tcpdump.1.html) [Free] · *Alt:* [TryHackMe — traffic rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** `sudo tcpdump -i eth0 -w capture.pcap`. Capture with a filter (`tcp port 80`). Stop it, then open `capture.pcap` in Wireshark. Read it back with `tcpdump -r capture.pcap`.
- **Proof of work:** tcpdump commands + pcap committed.
- **Key terms:** tcpdump, `-i` interface, `-w` write, `-r` read, BPF filter, pcap.

---

## Day 44 — Zeek & Suricata intro

- **Objective:** Explain what Zeek and Suricata do and read their logs.
- **Time:** ~2 hrs · *Minimum viable day:* run Zeek on a sample pcap + read `conn.log` (~45 min).
- **Learn:** [Zeek documentation](https://docs.zeek.org) [Free] · [Suricata documentation](https://docs.suricata.io) [Free] · *Alt:* [TryHackMe — IDS rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Run Zeek on a sample pcap (`zeek -r capture.pcap`) and read `conn.log` and `dns.log`. Write a simple Suricata rule (e.g., alert on a specific User-Agent) and run it.
- **Proof of work:** Zeek/Suricata log notes in `notes/day-44-ids.md`.
- **Key terms:** Zeek, Suricata, IDS/IPS, `conn.log`, `dns.log`, rule, signature, detection.

---

## Day 45 — Traffic analysis + Week 7 Checkpoint

- **Objective:** Consolidate traffic analysis and start Project 4.
- **Time:** ~2 hrs · *Minimum viable day:* Week 7 quiz (~30 min).
- **Learn:** Review Day 41–44 notes [Free] · *Alt:* [TryHackMe — traffic analysis rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Analyze a provided/sample pcap: find the DNS queries, HTTP requests, and any suspicious beaconing. Start ** Project 4** notes. Week 7 quiz (below).
- **Proof of work:** Pcap analysis notes (Project 4 started).
- **Key terms:** (review) — note any filter you had to look up.

### Week 7 Checkpoint (Days 41–45)

**Quiz:**

1. What's the difference between a capture filter and a display filter?
2. Write a Wireshark filter for all HTTP requests to a specific IP.
3. What does `tcpdump -i eth0 -w out.pcap` do?
4. What's the difference between Zeek and Suricata?
5. What is beaconing, and how would you spot it in a pcap?

<details><summary>Answers</summary>

1. A **capture filter** decides what packets are captured (set before/at capture). A **display filter** decides which *already-captured* packets are shown.
2. `http.request && ip.addr == 192.168.1.1`
3. Captures on interface `eth0` and writes packets to `out.pcap`.
4. **Zeek** is a network *analysis* framework that logs rich metadata (great for hunting). **Suricata** is an *IDS/IPS* that matches traffic against rules/signatures and can block.
5. Beaconing is malware contacting its server at regular intervals. Spot it by plotting connection times — regular, machine-like intervals.

</details>

**Mini-project:** Project 4 (packet-capture write-up) — started today, finished Day 46.

**Reflection prompt:** Which tool (Wireshark, tcpdump, Zeek, Suricata) feels most natural? Why?

**Rest/light day:** Re-open your pcap and re-read the streams. No new material.

---

## Day 46 — Project 4: Packet-capture analysis write-up

- **Objective:** Produce a professional packet-capture analysis report.
- **Time:** ~2 hrs · *Minimum viable day:* write the findings section (~45 min).
- **Learn:** Review Day 41–45 notes [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md).
- **Hands-on:** Complete ** Project 4**: pick a pcap (your own capture or a training sample), document the hosts, protocols, the "story" of the traffic, and any malicious indicators. Write it up like an analyst report. Push to GitHub.
- **Proof of work:** **Milestone 4 complete** — public repo with write-up + pcap.
- **Key terms:** (project) — be able to explain every filter and finding.

---

## Day 47 — Network forensics & protocol deep dive

- **Objective:** Analyze DNS tunneling and HTTP exfiltration patterns.
- **Time:** ~2 hrs · *Minimum viable day:* spot DNS tunneling indicators (~30 min).
- **Learn:** [TryHackMe — network forensics rooms](https://tryhackme.com) [Free tier] · *Alt:* [Wireshark docs](https://www.wireshark.org/docs/) [Free].
- **Hands-on:** In a sample pcap, identify DNS tunneling (long subdomains, high query volume, TXT records). Measure beaconing intervals between connections.
- **Proof of work:** Forensics notes in `notes/day-47-netforensics.md`.
- **Key terms:** DNS tunneling, beaconing, exfiltration, C2 (command & control), data staging.

---

## Day 48 — Logging fundamentals

- **Objective:** Explain centralized logging and log sources.
- **Time:** ~2 hrs · *Minimum viable day:* list 8 log sources (~20 min).
- **Learn:** [Professor Messer — Logging & monitoring](https://www.youtube.com/@ProfessorMesser) [Free] · *Alt:* [TryHackMe — logging rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** List log sources (Windows Security, Linux auth.log, firewall, web server, DNS, proxy). Sketch a log pipeline: source → forwarder → SIEM → dashboard.
- **Proof of work:** Log-sources diagram in notes.
- **Key terms:** log source, syslog, Windows Event Forwarding, log pipeline, retention, timestamp, NTP.

---

## Day 49 — Sysmon

- **Objective:** Install and use Sysmon for endpoint telemetry.
- **Time:** ~2 hrs · *Minimum viable day:* install Sysmon + read 3 events (~45 min).
- **Learn:** [SwiftOnSecurity Sysmon config](https://github.com/SwiftOnSecurity/sysmon-config) [Free] · *Alt:* [TryHackMe — Sysmon rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Install Sysmon on your Windows VM with a community config. Generate events (run a process, open a network connection). Read Event IDs 1 (process create), 3 (network), 11 (file create).
- **Proof of work:** Sysmon events explained in notes.
- **Key terms:** Sysmon, Event ID 1/3/11, telemetry, config file, endpoint detection.

---

## Day 50 — SIEM intro: Splunk free

- **Objective:** Install Splunk free and ingest logs.
- **Time:** ~2 hrs · *Minimum viable day:* install Splunk + ingest one log (~45 min).
- **Learn:** [About Splunk Free (official docs)](https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.0/configure-splunk-licenses/about-splunk-free) [Free] (the Free licence indexes up to 500 MB/day on a single instance; downloading the installer needs a free Splunk account) · *Alt:* [TryHackMe — Splunk rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Install Splunk Free on Ubuntu. Create an index, ingest a sample log file, and run your first searches (`search index=main`).
- **Proof of work:** Splunk search screenshots in notes.
- **Key terms:** SIEM, Splunk, index, search, SPL, sourcetype, forwarder.

---

## Day 51 — Splunk SPL & detection

- **Objective:** Write SPL queries to detect attacks.
- **Time:** ~2 hrs · *Minimum viable day:* 3 detection searches (~45 min).
- **Learn:** [Splunk SPL Search Reference](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference) [Free] · *Alt:* [TryHackMe — Splunk rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Write SPL to find: failed logins (`EventCode=4625`), brute-force bursts (many failures from one IP), and rare processes. Use `stats`, `where`, `timechart`.
- **Proof of work:** SPL queries in `notes/day-51-spl.md`.
- **Key terms:** SPL, `stats`, `where`, `timechart`, detection, use case, false positive.

---

## Day 52 — Wazuh / Elastic alternative

- **Objective:** Compare SIEM options and try Wazuh or Elastic.
- **Time:** ~2 hrs · *Minimum viable day:* deploy Wazuh single-node + view dashboard (~45 min).
- **Learn:** [Wazuh documentation](https://documentation.wazuh.com) [Free] · *Alt:* [Elastic Security docs](https://www.elastic.co/docs) [Free].
- **Hands-on:** Deploy Wazuh (single node) or Elastic on a VM. Ingest Windows logs via an agent. View the dashboard and find a test alert.
- **Proof of work:** Dashboard screenshot in notes.
- **Key terms:** Wazuh, Elastic, Kibana, agent, manager, indexer, dashboard.

---

## Day 53 — Project 3: SIEM dashboard detecting simulated attacks

- **Objective:** Build a dashboard that detects simulated attacks.
- **Time:** ~2 hrs · *Minimum viable day:* build 2 detection panels (~45 min).
- **Learn:** Review Day 48–52 notes [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md).
- **Hands-on:** Complete ** Project 3**: in Splunk or Wazuh, build a dashboard with detections for brute-force logins, suspicious processes, and network anomalies. Simulate the attacks in your lab (failed logins, etc.) and show the dashboard catching them. Document and push to GitHub.
- **Proof of work:** **Milestone 3 complete** — public repo with dashboard + write-up.
- **Key terms:** (project) — be able to explain each detection.

---

## Day 54 — SIEM/logging consolidation + Week 8 Checkpoint

- **Objective:** Consolidate logging and SIEM skills.
- **Time:** ~2 hrs · *Minimum viable day:* Week 8 quiz (~30 min).
- **Learn:** Review Day 48–53 notes [Free].
- **Hands-on:** Practical challenge: given a scenario ("10 failed logins from one IP in 2 minutes"), write the SPL/KQL and explain the detection. Week 8 quiz (below).
- **Proof of work:** Quiz + detection write-up in notes.
- **Key terms:** (review) — focus on SPL and Event IDs.

### Week 8 Checkpoint (Days 48–54)

**Quiz:**

1. What does Sysmon Event ID 1 tell you? Event ID 3?
2. Write SPL to count failed logins per IP.
3. What's the difference between a SIEM and a log aggregator?
4. What is a false positive, and how do you reduce them?
5. Name 3 log sources you'd forward to a SIEM.

<details><summary>Answers</summary>

1. **ID 1** = process creation (what ran, parent, command line). **ID 3** = network connection (destination IP/port).
2. `index=main EventCode=4625 | stats count by src_ip | sort -count` (adapt field names to your data).
3. A **log aggregator** just collects/stores logs. A **SIEM** adds correlation, detection rules, alerting, and dashboards.
4. A false positive is an alert that isn't a real attack. Reduce them with tuning, allow-lists, and better detection logic.
5. Windows Security log, Linux auth.log, firewall logs (any 3).

</details>

**Mini-project:** Project 3 (above) — your third portfolio piece.

**Reflection prompt:** Splunk or Wazuh — which would you pick for a small company, and why?

**Rest/light day:** Re-run your SPL queries and tidy your notes. No new material.

---

## Day 55 — MITRE ATT&CK

- **Objective:** Use ATT&CK to map techniques to an attack.
- **Time:** ~2 hrs · *Minimum viable day:* map one technique (~30 min).
- **Learn:** [MITRE ATT&CK](https://attack.mitre.org) [Free] · *Alt:* [TryHackMe — ATT&CK rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Pick a sample attack (e.g., phishing → execution → persistence). Map each step to ATT&CK tactics and techniques. Use the ATT&CK Navigator to visualize it.
- **Proof of work:** ATT&CK mapping in `notes/day-55-attack.md`.
- **Key terms:** tactic, technique, procedure, ATT&CK Navigator, Cyber Kill Chain, TTP.

---

## Day 56 — Threat intelligence & OSINT

- **Objective:** Use OSINT and threat-intel sources to investigate indicators.
- **Time:** ~2 hrs · *Minimum viable day:* investigate one IP on 3 sources (~30 min).
- **Learn:** [VirusTotal](https://www.virustotal.com) [Free] · [AbuseIPDB](https://www.abuseipdb.com) [Free] · [urlscan.io](https://urlscan.io) [Free] · *Alt:* [TryHackMe — OSINT rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Investigate a suspicious IP, file hash, and domain across VirusTotal, AbuseIPDB, and urlscan. Record the IOCs and verdicts in a mini intel report.
- **Proof of work:** Intel report in notes.
- **Key terms:** IOC (indicator of compromise), OSINT, VirusTotal, AbuseIPDB, urlscan, MISP, STIX/TAXII.

---

## Day 57 — Phishing analysis

- **Objective:** Analyze a phishing email end-to-end.
- **Time:** ~2 hrs · *Minimum viable day:* analyze headers of one sample (~45 min).
- **Learn:** [TryHackMe — phishing rooms](https://tryhackme.com) [Free tier] · *Alt:* [Professor Messer — Phishing](https://www.youtube.com/@ProfessorMesser) [Free].
- **Hands-on:** Analyze a **training** phishing sample: sender, Reply-To, SPF/DKIM/DMARC results, URLs, attachments. Start ** Project 6** notes. (Never click links in real suspicious mail.)
- **Proof of work:** Phishing analysis notes (Project 6 started).
- **Key terms:** SPF, DKIM, DMARC, header analysis, BEC, spear phishing, lookalike domain.

---

## Day 58 — Project 6: Phishing email investigation report

- **Objective:** Produce a phishing email investigation report.
- **Time:** ~2 hrs · *Minimum viable day:* write the verdict + IOCs section (~45 min).
- **Learn:** Review Day 57 notes [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md).
- **Hands-on:** Complete ** Project 6**: full investigation report — headers, infrastructure, IOCs, verdict, and recommended actions. Push to GitHub.
- **Proof of work:** **Milestone 6 complete** — public repo with report.
- **Key terms:** (project) — be able to explain SPF/DKIM/DMARC.

---

## Day 59 — Incident response lifecycle

- **Objective:** Run the incident response lifecycle (NIST 800-61).
- **Time:** ~2 hrs · *Minimum viable day:* list the 4 phases + one action each (~30 min).
- **Learn:** [NIST SP 800-61 Rev. 3 (April 2025 — the current version)](https://csrc.nist.gov/pubs/sp/800/61/r3/final) [Free] · *Background:* [NIST SP 800-61 Rev. 2 (2012, superseded — but its four-phase lifecycle is still the one most courses and interviewers use)](https://csrc.nist.gov/pubs/sp/800/61/r2/final) [Free] · *Alt:* [TryHackMe — IR rooms](https://tryhackme.com) [Free tier].
- **Hands-on:** Walk a simulated incident through Preparation → Detection → Analysis → Containment → Eradication → Recovery → Lessons Learned. Draft a one-page IR playbook for "phishing reported by user."
- **Proof of work:** IR playbook draft committed.
- **Key terms:** preparation, detection & analysis, containment, eradication, recovery, lessons learned, playbook, SLA.

---

## Day 60 — Digital forensics intro + Phase 3 checkpoint

- **Objective:** Intro to disk/memory forensics and complete Phase 3.
- **Time:** ~2 hrs · *Minimum viable day:* recover one deleted file in your lab (~45 min).
- **Learn:** [TryHackMe — forensics rooms](https://tryhackme.com) [Free tier] · *Alt:* [Autopsy (free forensics tool)](https://www.autopsy.com) [Free].
- **Hands-on:** In your lab, create a disk image, delete a file, and recover it with Autopsy or `extundelete`. Note the chain-of-custody concept. Complete the **Day 60 self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md). Week 9 quiz (below).
- **Proof of work:** Forensics notes + self-assessment committed.
- **Key terms:** disk image, chain of custody, volatile data, Autopsy, timeline, write-blocker.

### Week 9 Checkpoint (Days 55–60)

**Quiz:**

1. Map "phishing email with malicious attachment" to 2 ATT&CK techniques.
2. What does SPF check? DKIM? DMARC?
3. List the 4 phases of the classic NIST SP 800-61 (Rev. 2) incident-response lifecycle, in order. What changed in Rev. 3?
4. What is an IOC? Give 3 examples.
5. What's chain of custody and why does it matter?

<details><summary>Answers</summary>

1. **T1566 Phishing** (Initial Access) and **T1204.002 Malicious File** / **T1059 Command and Scripting Interpreter** (Execution). (Accept reasonable mappings.)
2. **SPF** checks the sending server is authorized for the domain. **DKIM** checks a cryptographic signature on the email. **DMARC** tells receivers what to do if SPF/DKIM fail.
3. **Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity** (lessons learned). **Rev. 3 (2025)** supersedes Rev. 2 and re-frames incident response around the six NIST CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover) — know the classic four phases *and* that the current revision maps to CSF 2.0.
4. An IOC is a artifact indicating compromise: malicious IP, file hash, domain, URL, registry key, etc.
5. Chain of custody documents who handled evidence and when, so it's admissible and trustworthy.

</details>

**Mini-project:** Projects 3, 4, 6 (above) — three portfolio pieces.

**Reflection prompt:** Rate your Wireshark, SIEM, and IR skills 1–5. Which is strongest? Which needs work?

**Rest/light day:** Tidy all Phase 3 repos and notes. Preview Phase 4.

---

## Phase 3 exit criteria

You can, without notes:
- [ ] Analyze pcaps in Wireshark/tcpdump and explain Zeek/Suricata logs.
- [ ] Write SPL/KQL detections and build a SIEM dashboard.
- [ ] Map attacks to MITRE ATT&CK and investigate IOCs with OSINT.
- [ ] Analyze a phishing email (headers, SPF/DKIM/DMARC) and write an IR playbook.
- [ ] Show public repos for Projects 3, 4, and 6.

**Next:** [Phase 4 — Offensive Security / Red Team →](phase-4-red-team.md)
