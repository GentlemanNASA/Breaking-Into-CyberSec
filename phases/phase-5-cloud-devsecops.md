# Phase 5 — Cloud, DevSecOps & Modern Security (Days 81–95)

> **Goal:** Understand how cloud accounts get breached and how to audit one, then secure containers, pipelines and Infrastructure-as-Code, and learn the main security risks of AI/LLM applications.
>
> **Milestone project:** Project 7 — Cloud misconfiguration audit (Day 91).
>
> **Provider:** examples use **Azure** first, with the **AWS** equivalent beside it. Pick one and stay with it for the whole phase.
>
> *Free-tier terms, tool versions and links in this file were checked on 8 Dec 2026. Cloud offers change often — re-check the linked official pages before you sign up.*

---

## Before Day 81 — choose your route (5 minutes)

Cloud is the one place in this roadmap where "free" has conditions. Read this table first.

| Route | What you get | What you need | Good to know |
|---|---|---|---|
| **A — Azure free account** [Free tier] | US$200 credit for 30 days, plus limited free amounts of some services for 12 months | Phone number **and a credit or debit card (not prepaid)** for identity checks | You are not charged unless you choose to upgrade to pay-as-you-go. Start it on Day 81 so the 30 days cover this whole phase. [Details](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) |
| **B — AWS Free plan** [Free tier] | US$100 credit at sign-up (up to US$100 more for starter tasks), for up to 6 months | Email and phone. AWS says most new customers are **not** asked for a payment method, but some are | The Free plan cannot bill you: the account closes when credits or the 6 months run out. [Details](https://aws.amazon.com/free/) · [Plan rules](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html) |
| **C — No card at all** [Free] | [AWS Educate](https://aws.amazon.com/education/awseducate/) hands-on labs (email address only), plus local scanning of deliberately vulnerable cloud code | Email address | Every day below has a **Route C** task. You still finish Project 7. |

> Warning: **The Microsoft Learn sandbox no longer exists.** Older guides tell you to use the free Azure sandbox inside Microsoft Learn modules. Microsoft retired it; its [training FAQ](https://learn.microsoft.com/en-us/training/support/faq) now says exercises need your own subscription. If your card is rejected at Azure sign-up, use Route B or C — you lose nothing that matters for a junior role.

**Four rules that keep cloud practice free and legal**

1. **Set a budget alert before you create anything** ([Azure](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) · [AWS](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)).
2. **Delete what you build at the end of every session.** In Azure, put each day's resources in one resource group and delete the group: `az group delete --name rg-day82-lab --yes --no-wait`.
3. **Only test accounts you own.** Both providers allow security testing of your own resources without prior approval, inside published rules, and both forbid denial-of-service testing: [AWS policy](https://aws.amazon.com/security/penetration-testing/) · [Microsoft rules of engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement).
4. **Never commit keys, connection strings or account IDs.** Redact screenshots before you push them.

> **Low-spec / low-bandwidth:** everything here runs in a browser. For the Docker, Kubernetes and scanning days you can use [GitHub Codespaces](https://docs.github.com/en/codespaces/about-codespaces/what-are-codespaces) [Free tier] (personal accounts get 120 core-hours and 15 GB a month free — about 60 hours on the smallest machine) instead of installing anything locally.

---

## Day 81 — Cloud fundamentals & shared responsibility

- **Objective:** Explain IaaS, PaaS and SaaS, and say who secures what in each.
- **Time:** ~2 hrs · *Minimum viable day:* write the shared-responsibility table from memory after reading one page (~30 min).
- **Learn:** [Microsoft Learn — Describe cloud concepts (56 min)](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) [Free] · [Azure shared responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) [Free] · *Alt (AWS):* [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/) [Free] · [AWS Skill Builder](https://skillbuilder.aws/) [Free tier] (search "Cloud Practitioner Essentials").
- **Hands-on:**
  1. Open your account (Route A or B) or register for AWS Educate (Route C).
  2. Turn on MFA for your sign-in. On AWS, add MFA to the root user and stop using root for daily work.
  3. Create a budget alert (rule 1 above).
  4. Draw a table: rows = data, identities, applications, operating system, network controls, hypervisor, physical data centre; columns = on-premises, IaaS, PaaS, SaaS. Mark each cell **you**, **provider** or **shared**.
- **Proof of work:** `notes/day-81-shared-responsibility.md` with the table + a redacted screenshot of your budget alert (or Educate dashboard).
- **Key terms:** IaaS, PaaS, SaaS, shared responsibility model, region, availability zone, tenant, subscription (Azure) / account (AWS), control plane.

---

## Day 82 — Cloud networking & storage

- **Objective:** Build a private network and a private storage container, and prove the storage is not public.
- **Time:** ~2 hrs · *Minimum viable day:* create one storage account/bucket and prove anonymous access fails (~45 min).
- **Learn:** [Azure network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) [Free] · [Azure Blob Storage security recommendations](https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations) [Free] · *Alt (AWS):* [VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) [Free] · [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) [Free].
- **Hands-on:**
  - **Azure:** create resource group `rg-day82-lab` → a virtual network with one subnet → a network security group on that subnet → a storage account with one container. Confirm these settings: *anonymous blob access* disabled, *secure transfer required* on, *minimum TLS* 1.2. Upload a dummy text file, copy its URL and open it in a private browser window. You should get an error — that is your proof.
  - **AWS:** create a VPC with one subnet and a security group → an S3 bucket with *Block Public Access* fully on. Upload a dummy file and open its object URL in a private window (expect `AccessDenied`).
  - **Route C:** complete the AWS Educate labs *Getting Started with Storage* and *Getting Started with Networking*; note every setting that controls public access.
  - **Clean up:** delete the resource group / bucket.
- **Proof of work:** `notes/day-82-network-storage.md` with the settings you checked and a screenshot of the access-denied response.
- **Key terms:** VNet / VPC, subnet, NSG / security group, stateful filtering, storage account, container / bucket, blob / object, anonymous (public) access, encryption at rest, encryption in transit.

---

## Day 83 — Cloud compute & identity

- **Objective:** Launch a VM reachable only from your IP, and give a second identity the least privilege it needs.
- **Time:** ~2 hrs · *Minimum viable day:* skip the VM; create the read-only identity and prove it cannot delete (~45 min).
- **Learn:** [Microsoft Entra fundamentals](https://learn.microsoft.com/en-us/entra/fundamentals/) [Free] · [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview) [Free] and [best practices](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices) [Free] · *Alt (AWS):* [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) [Free] · [IAM policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) [Free].
- **Hands-on:**
  1. Launch the smallest free-eligible VM (Azure `B1s`; AWS `t3.micro`). Allow SSH **from your own public IP only** — never from `0.0.0.0/0` / "Any".
  2. Create a second identity. Azure: a test user with the **Reader** role on one resource group. AWS: an IAM user with console access, MFA and one read-only policy. Do not create access keys.
  3. Sign in as that identity and try to delete something. Screenshot the refusal.
  4. Read this AWS policy and explain every line in your notes:
     ```json
     {
       "Version": "2012-10-17",
       "Statement": [{
         "Sid": "ReadOneBucketOnly",
         "Effect": "Allow",
         "Action": ["s3:GetObject", "s3:ListBucket"],
         "Resource": ["arn:aws:s3:::my-lab-bucket", "arn:aws:s3:::my-lab-bucket/*"]
       }]
     }
     ```
  5. **Route C:** do the Educate lab *Getting Started with Compute*, then step 4.
  6. **Clean up:** delete the VM and its disk, public IP and the test identity.
- **Proof of work:** `notes/day-83-compute-identity.md` with the refusal screenshot and your line-by-line policy explanation.
- **Key terms:** VM / EC2 instance, Microsoft Entra ID, IAM, principal, role, policy, RBAC, least privilege, MFA, access key, service principal / IAM role.

---

## Day 84 — Cloud consolidation + Week 13 Checkpoint

- **Objective:** Rebuild the Day 82–83 setup faster, with logging switched on.
- **Time:** ~2 hrs · *Minimum viable day:* Week 13 quiz only (~30 min).
- **Learn:** your Day 81–83 notes [Free] · [Azure activity log](https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log) [Free] · *Alt (AWS):* [CloudTrail user guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) [Free].
- **Hands-on:** Create a storage account/bucket that is **private, encrypted and logged**. Then open the Azure *Activity log* (or AWS *CloudTrail → Event history*) and find the event that records you creating it: who, when, from which IP. **Route C:** do the Educate lab *Getting Started with Cloud Operations*. Take the quiz. Clean up.
- **Proof of work:** Screenshot of the log event (redacted) + quiz score in `notes/week-13-checkpoint.md`.
- **Key terms:** activity log / CloudTrail, management event, data event, diagnostic setting, retention.

### Week 13 Checkpoint (Days 81–84)

**Quiz — answer from memory, then check:**

1. What is the difference between IaaS, PaaS and SaaS?
2. In IaaS, who secures the hypervisor, and who patches the guest operating system?
3. Which part of security is *always* the customer's job, in every cloud model?
4. AWS: how do a security group and a network ACL differ? Azure: where can an NSG be attached?
5. What is least privilege? Give a cloud example.
6. Name three settings that keep a storage account or bucket from leaking data.
7. Which log tells you who created or deleted a resource?

<details><summary>Answers</summary>

1. **IaaS:** you rent infrastructure and manage the OS and everything above it. **PaaS:** the provider runs the platform; you manage your code and data. **SaaS:** you use a finished application and manage your data, users and settings.
2. The **provider** secures the hypervisor and physical layer. **You** patch the guest OS.
3. Your **data, identities/accounts and access configuration**.
4. A **security group** is stateful and attaches to an instance's network interface; a **network ACL** is stateless and applies to a whole subnet. An Azure **NSG** is stateful and attaches to a subnet or a network interface.
5. Giving an identity only the permissions its task needs — for example *Reader* on one resource group for a monitoring account, instead of *Owner* on the subscription.
6. Any three of: anonymous/public access disabled (Block Public Access), HTTPS-only transfer, encryption at rest, narrow access policies, logging, network restrictions.
7. The **Azure activity log** / **AWS CloudTrail** (management events).

</details>

**Mini-project:** A one-page diagram of what you built (network, storage, identities, who can reach what). Commit it to `projects/cloud-lab/`.

**Reflection prompt:** Azure or AWS — which did you choose, and does it match the job adverts you have been reading?

**Rest / light day:** Check your cost dashboard shows nothing running. No new material.

---

## Day 85 — IAM misconfigurations & cloud attacks

- **Objective:** Recognise the misconfigurations behind most cloud breaches and explain how an attacker uses each one.
- **Time:** ~2 hrs · *Minimum viable day:* complete flaws.cloud Level 1 using its hints (~45 min).
- **Learn:** [flAWS](http://flaws.cloud) [Free] — a deliberately vulnerable AWS environment built to be attacked; each level has hints (it is served over plain HTTP because it lives in an S3 bucket) · *Alt:* [Hacking the Cloud](https://hackingthe.cloud) [Free] (attack-technique encyclopedia) · [AWS — instance metadata service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html) [Free] · [Azure IMDS](https://learn.microsoft.com/en-us/azure/virtual-machines/instance-metadata-service) [Free].
- **Hands-on:**
  1. Solve **flaws.cloud Level 1**. You need only DNS tools (`nslookup`/`dig`) and a browser. Write down the misconfiguration and the fix.
  2. In **your own account**, create one harmless misconfiguration, find where the console warns you about it, then fix it. Suggested: an inbound rule allowing SSH from "Any". Use dummy data only.
  3. *(If you have a VM running)* query the metadata service from inside it and note what an attacker with SSRF could read:
     ```bash
     # Azure
     curl -s -H "Metadata:true" "http://169.254.169.254/metadata/instance?api-version=2021-02-01"
     # AWS (IMDSv2: a token is required first)
     TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
     curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/
     ```
  4. Build a five-row table: misconfiguration · why it is dangerous · how to detect it · how to fix it. Include public storage, wildcard (`*`) permissions, unused access keys, logging disabled, management ports open to the internet.
  - **Route C:** steps 1 and 4 need no account.
- **Proof of work:** `notes/day-85-cloud-misconfig.md` with your Level 1 write-up and the table.
- **Key terms:** misconfiguration, public bucket, wildcard permission, privilege escalation, SSRF, instance metadata service (IMDS), IMDSv2, long-lived credential, attack path.

---

## Day 86 — Containers & Docker security

- **Objective:** Build a container image, scan it, and fix what the scanner finds.
- **Time:** ~2 hrs · *Minimum viable day:* scan the two Dockerfiles below with `trivy config` — no Docker needed (~30 min).
- **Learn:** [Docker — Get started](https://docs.docker.com/get-started/) [Free] · [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html) [Free] · *Alt:* [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/) [Free] · [Play with Docker](https://labs.play-with-docker.com) [Free tier] (browser playground, needs a free Docker account).
- **Hands-on:**
  1. Install Docker (or open a Codespace) and install [Trivy](https://trivy.dev) from its official instructions. *Alt scanner:* [Grype](https://github.com/anchore/grype) [Free].
  2. Create `app.py` containing `print("hello from a container")` and this first Dockerfile:
     ```dockerfile
     FROM python:3.12-slim
     COPY app.py /app/app.py
     CMD ["python", "/app/app.py"]
     ```
  3. Run `trivy config .` — expect a HIGH finding that the image runs as **root** (no `USER`) and a LOW one for a missing `HEALTHCHECK`.
  4. Replace it with the hardened version and re-scan until the scan is clean:
     ```dockerfile
     FROM python:3.12-slim
     RUN useradd --create-home --uid 10001 appuser
     WORKDIR /app
     COPY --chown=appuser:appuser app.py .
     USER appuser
     HEALTHCHECK --interval=30s --timeout=3s CMD python -c "print('ok')" || exit 1
     CMD ["python", "app.py"]
     ```
  5. Build and run it: `docker build -t day86 .` then `docker run --rm day86`. Check it is not root: `docker run --rm day86 id`.
  6. Scan the built image for known vulnerabilities: `trivy image day86`. Note how many come from the base image rather than your code.
- **Proof of work:** Both Dockerfiles + before/after scan output in `projects/container-hardening/`.
- **Key terms:** container, image, layer, Dockerfile, base image, registry, image scanning, CVE, non-root user, SBOM.

> **Real-world lesson — your security tools are a target too.** In March 2026 attackers used stolen credentials to publish a malicious Trivy release (v0.69.4) and to repoint most version tags of the `trivy-action` GitHub Action at credential-stealing code. It was removed within hours, but pipelines that trusted a movable tag ran it. Read the [maintainers' advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23). Takeaways: install tools from official sources, pin exact versions, and pin CI actions to a full commit SHA (Day 89).

---

## Day 87 — Kubernetes intro

- **Objective:** Explain what Kubernetes does and apply its three most important security controls.
- **Time:** ~2 hrs · *Minimum viable day:* read the security overview and explain pod, namespace and RBAC in your own words (~30 min).
- **Learn:** [Kubernetes Basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/) [Free] · [Kubernetes security concepts](https://kubernetes.io/docs/concepts/security/) [Free] · *Alt:* [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) [Free] · [OWASP Kubernetes Top Ten (2025)](https://kubernetes-top10.owasp.org/) [Free].
- **Hands-on:**
  1. Start a local cluster with [kind](https://kind.sigs.k8s.io) or [minikube](https://minikube.sigs.k8s.io/docs/start/). No capacity? Use a free browser playground on [Killercoda](https://killercoda.com) [Free tier].
  2. Create a namespace and make it enforce the strictest pod profile:
     ```bash
     kubectl create namespace dev
     kubectl label namespace dev pod-security.kubernetes.io/enforce=restricted
     ```
  3. Try to start a privileged pod and read why it is refused: `kubectl run bad --image=nginx --privileged -n dev`
  4. Save this as `pod.yaml`, apply it with `kubectl apply -f pod.yaml`, and confirm it runs (`kubectl get pods -n dev`):
     ```yaml
     apiVersion: v1
     kind: Pod
     metadata:
       name: web-secure
       namespace: dev
     spec:
       securityContext:
         runAsNonRoot: true
         seccompProfile:
           type: RuntimeDefault
       containers:
         - name: web
           image: nginxinc/nginx-unprivileged:alpine
           ports:
             - containerPort: 8080
           securityContext:
             allowPrivilegeEscalation: false
             capabilities:
               drop: ["ALL"]
     ```
  5. Ask the cluster what the default service account may do: `kubectl auth can-i --list -n dev --as=system:serviceaccount:dev:default`
  6. *Stretch:* add `readOnlyRootFilesystem: true`. What breaks, and what would you mount to fix it?
- **Proof of work:** `pod.yaml`, the refusal message from step 3 and your notes in `projects/container-hardening/k8s/`.
- **Key terms:** cluster, node, pod, namespace, kubelet, API server, RBAC, service account, Pod Security Standards, network policy, Secret.

---

## Day 88 — Cloud & container consolidation + Week 14 Checkpoint

- **Objective:** Turn Days 85–87 into a reusable hardening checklist.
- **Time:** ~2 hrs · *Minimum viable day:* Week 14 quiz only (~30 min).
- **Learn:** your Day 85–87 notes [Free] · [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) [Free] (free PDF downloads after registration) · *Alt:* [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/) [Free].
- **Hands-on:** Write a one-page **cloud & container hardening checklist** (10–15 items) covering identity, storage, network, logging, images and Kubernetes. For each item, name the benchmark control or OWASP risk it comes from. Take the quiz.
- **Proof of work:** `projects/cloud-lab/hardening-checklist.md` + quiz score in `notes/week-14-checkpoint.md`.
- **Key terms:** benchmark, baseline, hardening, control, drift.

### Week 14 Checkpoint (Days 85–88)

**Quiz:**

1. Name three common cloud misconfigurations.
2. What is the instance metadata service, and why do attackers want to reach it?
3. How does IMDSv2 make that attack harder?
4. Why should a container not run as root?
5. What two different things can Trivy scan for?
6. What does Kubernetes RBAC control, and what does a Pod Security Standard control?

<details><summary>Answers</summary>

1. Any three of: publicly readable storage, wildcard or over-broad IAM permissions, logging disabled, management ports open to the internet, unused long-lived access keys, no MFA on privileged accounts.
2. An internal endpoint (`169.254.169.254`) that gives a VM information about itself, including **temporary credentials for the role attached to it**. An attacker who can make the server send requests on their behalf (SSRF) can steal those credentials.
3. It requires a session token obtained with a separate `PUT` request and a custom header, which a simple SSRF usually cannot produce.
4. If the application is compromised, the attacker inherits its privileges. A non-root user limits what they can change inside the container and makes escaping to the host harder.
5. **Known vulnerabilities** (CVEs) in packages inside images or project files, and **misconfigurations** in Dockerfiles, Kubernetes manifests and IaC. (It can also find secrets and generate SBOMs.)
6. **RBAC** controls which identities may perform which actions on which resources through the API. **Pod Security Standards** control how a pod is allowed to run (privileged mode, root user, host access).

</details>

**Mini-project:** The hardening checklist above. Commit it.

**Reflection prompt:** Which felt least solid — identity, networking or containers? Add it to your weak-topics list.

**Rest / light day:** Re-read your checklist tomorrow morning and correct one item. No new material.

---

## Day 89 — CI/CD & DevSecOps basics

- **Objective:** Add automated security checks to a repository and explain how pipelines themselves get attacked.
- **Time:** ~2 hrs · *Minimum viable day:* add the workflow below to one repo and watch it run (~45 min).
- **Learn:** [GitHub Actions quickstart](https://docs.github.com/en/actions/get-started/quickstart) [Free] · [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) [Free] · *Alt:* [GitHub — secure use of Actions](https://docs.github.com/en/actions/reference/security/secure-use) [Free] · [GitHub code security docs](https://docs.github.com/en/code-security) [Free].
- **Hands-on:**
  1. In your Project 2 repo (Python scanner or log parser), create `.github/workflows/security.yml`:
     ```yaml
     name: security-checks

     on: [push, pull_request]

     permissions:
       contents: read            # least privilege for the workflow token

     jobs:
       scan:
         runs-on: ubuntu-latest
         steps:
           # Pin actions to a full commit SHA, not a movable tag.
           - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1   # v7.0.1
             with:
               fetch-depth: 0
           - uses: actions/setup-python@6d4fd22b20465ccc0f7354476588e8df7c9ca0e0   # v7.1.0
             with:
               python-version: "3.12"
           - name: Static analysis (Bandit)
             run: |
               pip install bandit
               bandit -r . -ll
           - name: IaC and Dockerfile scan (Checkov)
             run: |
               pip install checkov
               checkov -d . --compact --quiet
     ```
     The two SHAs were the current releases on 8 Dec 2026. Open each action's *Releases* page, confirm the commit behind the newest tag, and use that.
  2. Push it. If the run fails, read the log: a red pipeline that blocks insecure code is the point. Fix or justify each finding until it is green.
  3. Scan your history for secrets locally with [Gitleaks](https://github.com/gitleaks/gitleaks) [Free]: `gitleaks git -v`.
  4. In the repo's **Settings → Security**, turn on Dependabot alerts and secret scanning (free for public repositories).
  5. In your notes, explain where each check sits: before commit, on pull request, at build, at deploy.
- **Proof of work:** The workflow file, a link to a green run, and `notes/day-89-devsecops.md`.
- **Key terms:** CI, CD, pipeline, runner, DevSecOps, shift-left, SAST, SCA, secret scanning, supply-chain attack, SHA pinning, least-privilege token.

---

## Day 90 — IaC security scanning + Day 90 self-assessment

- **Objective:** Find and fix cloud misconfigurations in code before anything is deployed.
- **Time:** ~2 hrs · *Minimum viable day:* scan the file below, fix the five public-access findings, re-scan (~45 min).
- **Learn:** [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) [Free] · [Checkov](https://www.checkov.io) [Free] · *Alt:* [TerraGoat — vulnerable-by-design Terraform](https://github.com/bridgecrewio/terragoat) [Free] · [KICS](https://github.com/Checkmarx/kics) [Free] · [OpenTofu](https://opentofu.org) [Free].
- **Hands-on (nothing is deployed, so nothing can cost money):**
  1. `pip install checkov`, then save this as `main.tf`:
     ```hcl
     # Deliberately insecure. For scanning practice only — do not deploy.
     resource "aws_s3_bucket" "lab" {
       bucket = "my-lab-bucket-change-me"
     }

     resource "aws_s3_bucket_public_access_block" "lab" {
       bucket                  = aws_s3_bucket.lab.id
       block_public_acls       = false
       block_public_policy     = false
       ignore_public_acls      = false
       restrict_public_buckets = false
     }

     resource "aws_security_group" "ssh_open" {
       name        = "ssh-open-to-world"
       description = "Lab security group"

       ingress {
         description = "SSH from anywhere"
         from_port   = 22
         to_port     = 22
         protocol    = "tcp"
         cidr_blocks = ["0.0.0.0/0"]
       }
     }
     ```
  2. Run `checkov -f main.tf --compact`. With Checkov 3.4 this reports about 13 failed checks, including `CKV_AWS_53`–`56` (public access) and `CKV_AWS_24` (SSH open to the world). Exact counts change between versions.
  3. Fix those five: set the four flags to `true` and restrict the CIDR to one address such as `203.0.113.10/32`. Re-scan and confirm they are gone.
  4. **Triage the rest.** Some findings (cross-region replication, event notifications) are not worth fixing for a lab bucket. For each one write *fix*, *accept* or *not applicable*, with a one-line reason. That judgement is the real skill.
  5. *Azure practice:* `git clone https://github.com/bridgecrewio/terragoat` and run `checkov -d terragoat/terraform/azure --framework terraform --compact`.
  6. ** Also today (15 min):** fill in the **Day 90 skills self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md).
- **Proof of work:** `projects/iac-scanning/` with both versions of `main.tf`, scan outputs and your triage table + Day 90 self-assessment filled in.
- **Key terms:** Infrastructure as Code (IaC), Terraform, state file, plan / apply, policy as code, drift, false positive, risk acceptance.

---

## Day 91 — Project 7: Cloud misconfiguration audit

- **Objective:** Audit a cloud environment and deliver a findings report someone could act on.
- **Time:** ~2–3 hrs (may run into Day 93's spare time) · *Minimum viable day:* run one scan and write up the five most serious findings (~60 min).
- **Learn:** [Prowler documentation](https://docs.prowler.com) [Free] · [`../templates/project-readme-template.md`](../templates/project-readme-template.md) [Free] · *Alt:* [ScoutSuite](https://github.com/nccgroup/ScoutSuite) [Free] (Warning: last release May 2024 — fine for learning, check it still runs) · [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) [Free].
- **Hands-on — pick one option:**
  - **Option 1 — your own lab account (Routes A/B).** Install Prowler (`pip install prowler`, Python 3.10–3.13). Azure: `az login`, then `prowler azure --az-cli-auth`. AWS: `prowler aws`. It writes HTML, CSV and JSON reports. Missing-permission warnings are normal on a free account; record them as limitations.
  - **Option 2 — no cloud account (Route C).** Audit TerraGoat's `terraform/azure` or `terraform/aws` folder with **Checkov** and **Trivy** (`trivy config <folder>`). Compare what each tool finds.
  - **Then, for either option, write the report:**
    1. **Scope and authorization** — what you audited, when, and why you were allowed to.
    2. **Method** — tools, versions, commands.
    3. **Summary** — counts by severity and the three things you would fix first.
    4. **Findings table** — ID · resource · severity · evidence · benchmark/control reference · remediation.
    5. **Five deep dives** — how an attacker would use each finding and exactly how to fix it.
    6. **Before/after evidence** for at least two fixes.
    7. **Limitations and lessons learned.**
  - Redact account IDs, subscription IDs, IP addresses and anything secret. Push to a public repo using the README template.
- **Proof of work:** **Milestone 7 complete** — public repo containing the audit report and evidence.
- **Key terms:** CSPM, finding, severity, evidence, remediation, compensating control, false positive, limitation.

---

## Day 92 — AI/LLM security risks

- **Objective:** Explain the OWASP Top 10 for LLM Applications and demonstrate prompt injection in a legal practice environment.
- **Time:** ~2 hrs · *Minimum viable day:* read the ten risks and write one sentence on each (~30 min).
- **Learn:** [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/llm-top-10/) [Free] · [PortSwigger — Web LLM attacks](https://portswigger.net/web-security/llm-attacks) [Free] · *Alt:* [MITRE ATLAS](https://atlas.mitre.org) [Free] · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) [Free].
- **Hands-on — authorized targets only:**
  1. Play [Gandalf: Agent Breaker](https://play.lakera.ai/agent-breaker) [Free] — a game built to be attacked; no account needed. Beat at least two levels.
  2. Or solve the PortSwigger lab [Exploiting LLM APIs with excessive agency](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency) [Free].
  3. For every technique that worked, record: what you typed (summarised), why it worked, the OWASP risk ID, and a mitigation.
  4. *Stretch:* [Microsoft AI Red Teaming Playground Labs](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) [Free] or [garak](https://github.com/NVIDIA/garak) [Free] against a model running on your own machine.
- **Proof of work:** `notes/day-92-llm-security.md` with the ten risks in your own words and your technique table.
- **Key terms:** prompt injection (direct and indirect), jailbreak, system prompt leakage, sensitive information disclosure, data and model poisoning, improper output handling, excessive agency, hallucination / misinformation, guardrail.

> Warning: **Do not test chatbots you do not own or that have not invited testing.** Trying to break a company's production assistant violates its terms of use and is not "authorized testing". Use the practice environments above or a model you run yourself. The same rule as Phase 4 applies: written permission or a purpose-built lab.

<details><summary>The 2025 OWASP LLM Top 10, for reference</summary>

LLM01 Prompt Injection · LLM02 Sensitive Information Disclosure · LLM03 Supply Chain · LLM04 Data and Model Poisoning · LLM05 Improper Output Handling · LLM06 Excessive Agency · LLM07 System Prompt Leakage · LLM08 Vector and Embedding Weaknesses · LLM09 Misinformation · LLM10 Unbounded Consumption

</details>

---

## Day 93 — DevSecOps & AI consolidation + Week 15 Checkpoint

- **Objective:** Finish Project 7 and check what stuck from Days 89–92.
- **Time:** ~2 hrs · *Minimum viable day:* Week 15 quiz only (~30 min).
- **Learn:** your Day 89–92 notes [Free] · [SLSA — supply-chain security levels](https://slsa.dev) [Free].
- **Hands-on:** Finish and proofread the Project 7 report. Add one more check to your Day 89 pipeline (for example `trivy config`) and write two sentences on where in the pipeline it belongs and why. Take the quiz.
- **Proof of work:** Updated pipeline + quiz score in `notes/week-15-checkpoint.md`.
- **Key terms:** security gate, SBOM, provenance, defence in depth.

### Week 15 Checkpoint (Days 89–93)

**Quiz:**

1. What is the difference between CI and CD?
2. What does "shift-left" mean?
3. Why pin a GitHub Action to a commit SHA instead of a tag?
4. What does Checkov scan, and when in the lifecycle does it run?
5. A scanner reports 40 findings. What do you do before fixing anything?
6. What is prompt injection? How do direct and indirect injection differ?
7. Name three other risks from the OWASP LLM Top 10.

<details><summary>Answers</summary>

1. **Continuous Integration** automatically builds and tests every change. **Continuous Delivery/Deployment** automatically prepares or releases those changes.
2. Running security checks earlier in development, where flaws are cheaper to fix.
3. A tag can be moved to different code; a full commit SHA cannot. This is how the 2026 `trivy-action` compromise reached pipelines.
4. Infrastructure-as-Code and related files (Terraform, CloudFormation, Kubernetes manifests, Dockerfiles) for misconfigurations — before deployment.
5. **Triage:** remove duplicates and false positives, rank by severity and exposure, decide fix / accept / not applicable, and record why.
6. Input that makes an LLM ignore its instructions. **Direct:** the attacker types it. **Indirect:** the instruction hides in content the model reads later, such as a web page, document or email.
7. Any three of: sensitive information disclosure, supply chain, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector and embedding weaknesses, misinformation, unbounded consumption.

</details>

**Mini-project:** Project 7 — your seventh portfolio piece.

**Reflection prompt:** Cloud, containers, pipelines or AI — which would you happily do every day? Note it for the track decision on Day 95.

**Rest / light day:** Tidy your repos' READMEs. No new material.

---

## Day 94 — Spaced repetition: cloud drill + older material

- **Objective:** Rebuild a secure cloud setup from memory and revisit three older topics.
- **Time:** ~2 hrs · *Minimum viable day:* the ten-question recall only (~30 min).
- **Learn:** nothing new — notes closed [Free].
- **Hands-on:**
  1. **Timed drill (45 min):** from memory, create a private, encrypted, logged storage account/bucket and a least-privilege read-only identity. **Route C:** write the Terraform for both and make Checkov pass the public-access and logging checks. Note everything you had to look up.
  2. **Recall (30 min):** answer ten questions picked from the Week 1–12 checkpoints without notes — at least three from networking and three from Phase 3.
  3. Add every miss to your weak-topics list with a date to review it again.
  4. Clean up all cloud resources.
- **Proof of work:** `notes/day-94-cloud-drill.md` — time taken, what you looked up, recall score.
- **Key terms:** whatever you had to look up today.

---

## Day 95 — Phase 5 checkpoint + choose your track

- **Objective:** Assess Phase 5 honestly and choose your Phase 6 track.
- **Time:** ~2 hrs · *Minimum viable day:* re-rate the self-assessment and write your track choice (~45 min).
- **Learn:** the exit criteria below [Free] · preview [Phase 6](phase-6-specialization.md) [Free] · [`../appendices/CAREER-GUIDE.md`](../appendices/CAREER-GUIDE.md) (what each role does day to day) [Free].
- **Hands-on:**
  1. Re-open your **Day 90 self-assessment** in [`../appendices/PROGRESS-TRACKER.md`](../appendices/PROGRESS-TRACKER.md) and correct any score that Days 91–94 changed.
  2. Compare your Phase 3 (blue), Phase 4 (red) and Phase 5 (cloud) scores. **Choose one Phase 6 track (A–E)** and write three sentences on why.
  3. **Shut down the cloud lab:** delete every resource group/resource and confirm the cost dashboard shows nothing running. Azure's US$200 credit ends 30 days after sign-up; do not upgrade to pay-as-you-go unless you plan to follow Track C.
- **Proof of work:** Updated self-assessment + `notes/day-95-track-choice.md` committed.
- **Key terms:** be able to explain every key term from Days 81–94 without notes.

---

## Phase 5 exit criteria

You can, without notes:

- [ ] Explain cloud service models and who secures what in each.
- [ ] Build private storage and a least-privilege identity, and prove both work.
- [ ] Name five common cloud misconfigurations, how to detect them and how to fix them.
- [ ] Build, scan and harden a container image, and explain RBAC and Pod Security Standards.
- [ ] Add security checks to a pipeline and explain why actions are pinned to a SHA.
- [ ] Scan IaC, triage the findings and justify what you did not fix.
- [ ] Explain prompt injection and four other OWASP LLM risks.
- [ ] Show a public repo containing your cloud misconfiguration audit (Project 7).

**Next:** [Phase 6 — Specialization & Capstone →](phase-6-specialization.md)
