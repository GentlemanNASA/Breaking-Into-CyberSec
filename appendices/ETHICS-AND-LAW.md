# Ethics and Law

> Read this before Day 1 and again before Phase 4. **This is general information, not legal advice.** Laws differ by country and change; if you are unsure whether something is allowed, do not do it.

## The one rule

**You may only test systems you own, or systems whose owner has given you explicit permission — in writing, with a defined scope.**

Good intentions are not a defence. "I was only looking", "I wanted to help" and "the door was open" have all led to prosecutions.

## What counts as authorized

| Authorized | Why |
|---|---|
| Your own computers, virtual machines, home router and cloud accounts | You are the owner |
| Practice platforms (TryHackMe, Hack The Box, PortSwigger Academy, OverTheWire, picoCTF, VulnHub images you run yourself) | Built to be attacked — within each platform's rules |
| Deliberately vulnerable public training sites that state they may be attacked (for example flaws.cloud) | The owner says so, within the stated scope |
| A client's or employer's system with a signed scope document | Written permission from someone with authority to give it |
| A bug-bounty or vulnerability-disclosure programme, strictly inside its published scope | The policy is the permission |

## What is not authorized — even if it feels harmless

- Scanning or probing your employer's, school's, landlord's or neighbour's network.
- Testing a website "to see if it is secure" and telling the owner afterwards.
- Logging in with credentials you found, guessed or saw in a breach dump.
- Continuing past the agreed scope because you found something interesting.
- Connecting to open or weakly protected Wi-Fi that is not yours.
- Trying to make a company's chatbot ignore its rules.
- Looking up private details about real people "for OSINT practice".
- Running denial-of-service tests against anything you do not fully control.

## Before any test: the checklist

For real work this becomes a *rules of engagement* document. Practise writing one even for your own lab.

- [ ] **Scope:** exact hosts, addresses, applications or accounts
- [ ] **Out of scope:** what must not be touched
- [ ] **Time window:** dates and hours
- [ ] **Allowed techniques:** and anything forbidden (denial of service, social engineering, physical access)
- [ ] **Data handling:** what you may view, copy and keep, and when it is deleted
- [ ] **Contacts:** who to call if something breaks
- [ ] **Stop conditions:** what makes you halt immediately
- [ ] **Signature:** from someone who actually has authority over the systems

## Platform and provider rules

- **Practice platforms:** attack only the targets assigned to you, never the platform itself or other users. Publish write-ups only where allowed — on Hack The Box that means retired machines.
- **Cloud:** you may test your own resources inside the provider's published policy, without prior approval. Read it first: [AWS penetration testing policy](https://aws.amazon.com/security/penetration-testing/) · [Microsoft cloud penetration testing rules of engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement). Denial-of-service testing is not permitted under either.
- **Shared networks:** a lab VM in bridged mode is on your household or office network. Use NAT or host-only networking for offensive practice.

## Computer-crime laws to know

Almost every country criminalises unauthorized access, exceeding authorized access, and interfering with systems or data. Some also criminalise making or supplying tools for those purposes.

| Country / region | Main law |
|---|---|
| United States | [Computer Fraud and Abuse Act, 18 U.S.C. § 1030](https://www.law.cornell.edu/uscode/text/18/1030), plus state laws |
| United Kingdom | [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents) |
| European Union | Directive 2013/40/EU on attacks against information systems, implemented in each member state's law |
| Canada | Criminal Code, section 342.1 |
| Australia | Criminal Code Act 1995, Part 10.7 |
| India | Information Technology Act 2000 |
| Singapore | Computer Misuse Act 1993 |
| Ghana | Electronic Transactions Act 2008 (Act 772) and Cybersecurity Act 2020 (Act 1038); regulator: [Cyber Security Authority](https://www.csa.gov.gh) |
| Nigeria | Cybercrimes (Prohibition, Prevention, etc.) Act 2015 |
| Kenya | Computer Misuse and Cybercrimes Act 2018 |
| South Africa | Cybercrimes Act 19 of 2020 |

Things beginners often miss:

- **Where you sit and where the target sits both matter.** You can break another country's law from your bedroom.
- **Some countries regulate the profession.** Ghana's Act 1038, for example, provides for licensing of cybersecurity service providers and accreditation of professionals by the Cyber Security Authority. Check your regulator's current requirements before offering paid security services.
- **Prosecution policy is not the law.** In 2022 the US Department of Justice [announced](https://www.justice.gov/opa/pr/department-justice-announces-new-policy-charging-cases-under-computer-fraud-and-abuse-act) that it would not charge good-faith security research under the CFAA. That is a federal charging policy: it does not bind civil lawsuits, state prosecutors or any other country.
- **A criminal record can end a security career before it starts.** Many roles require background checks or clearance.

## If you find a vulnerability by accident

1. **Stop.** Do not explore further to see how bad it is.
2. Do not copy, download or share data. Note only what is needed to describe the issue.
3. Look for an official reporting channel: a `security.txt` file ([securitytxt.org](https://securitytxt.org)), a "report a vulnerability" page, or a bug-bounty policy.
4. If there is none, contact your national CERT/CSIRT and ask them to coordinate.
5. Report clearly: what, where, when, how to reproduce, and what you did not do.
6. Never ask for payment as a condition of disclosure. That can be treated as extortion.

## Coordinated disclosure in brief

- Report privately first and allow reasonable time to fix. Ninety days is a common convention, not a rule.
- Agree a publication date with the vendor where you can.
- Publish only what helps defenders; hold back working exploit detail until a fix is widely deployed.
- Further reading: [OWASP Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html) · [disclose.io](https://disclose.io) · [FIRST multi-party disclosure guidelines](https://www.first.org/global/sigs/vulnerability-coordination/multiparty/guidelines-v1.1).

## Bug bounties: what beginners should know

- Platforms: [HackerOne](https://www.hackerone.com) · [Bugcrowd](https://www.bugcrowd.com) · [Intigriti](https://www.intigriti.com).
- **Read the whole policy first:** in-scope assets, exclusions, banned techniques, rate limits and the safe-harbour statement.
- Out of scope means not authorized. A subdomain that is not listed is not yours to test.
- Start with programmes that offer recognition rather than money; competition is lower and so is the pressure.
- Expect duplicates and rejections. Bounty income is unreliable; treat it as practice, not a salary.
- Bounty payments are usually taxable income.

## Handling data responsibly

- **Packet captures and logs contain personal data.** Capture only your own traffic, and redact before publishing.
- **Malware samples:** keep them in password-protected archives inside an isolated VM. Never email them or store them on shared drives.
- **Public scanning services:** files you upload may become visible to other users. Look up a hash instead of uploading a confidential file.
- **Screenshots:** remove names, email addresses, public IP addresses, account IDs and tokens.
- **OSINT:** practise on organisations and on your own digital footprint. Never compile private information about individuals.

## Professional ethics

Certification bodies and employers expect you to act lawfully, honestly and within your competence, to protect the confidentiality of what you see, and to report conflicts of interest. If you hold a certification, breaking its code of ethics can cost you the credential.

A useful test: **would you be comfortable explaining exactly what you did, and why, to the system's owner?** If not, stop.
