# Unit 3: Cloud Security, Monitoring and Cost Management

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** III - Cloud Security, Monitoring and Cost Management (9 hours) | **CO3**  
**Prepared from:** `CFD UNIT-III Notes.pdf` (38 pages), `Unit III.pptx` (49 slides), Assignments 1-2, and the end-semester question paper.

**Syllabus (Unit III):** fundamentals (authentication and authorization, CIA triad, trust, reputation, risk) - infrastructure security (network, host, application level) - data security and storage (privacy issues, protection techniques, jurisdictional issues) - Identity and Access Management (IAM), access control (roles and policies), authentication mechanisms - cloud service agreements (CSAs) - commercial and business considerations (strategies, budgeting, cost estimation, billing, accounting) - monitoring and troubleshooting (health, performance, event logging, alerting).

---

## 0. How to use these notes

1. The **AuthN vs AuthZ table**, **CIA triad table**, and **SG vs NACL table** are direct theory questions.
2. The **numericals are examinable**: ALE risk, SLA credits, cost estimation, chargeback, MTBF/MTTR availability - practise each solved example.
3. The end-sem paper asks: **real-time monitoring importance (Q5A)**, **log management + security threat detection (Q5B)**, **encryption contribution + methods (Q6A)**, **DDoS attack + mitigation (Q6B)** - Section 8 gives ready frameworks.
4. Assignment questions (authn vs authz, encryption for confidentiality, load balancing availability) are folded into Sections 1 and 6.

---

## 1. Fundamentals of cloud security

**Cloud security** is the set of policies, technologies, controls, and procedures protecting cloud data, applications, and infrastructure. Cloud security is both easier (providers invest in physical/platform security) and harder (misconfiguration, identity compromise, multi-tenancy create new risks). Industry reports: **most cloud breaches arise from customer-side misconfiguration and compromised credentials**, not provider hardware attacks.

### 1.1 The shared responsibility model

```text
Provider:  security OF the cloud (data centres, hardware, hypervisor, core services)
Customer:  security IN the cloud (data, identities, configuration,
           and - by service model - OS, network, applications)
IaaS -> customer manages the most; SaaS -> least, but accountability for
data and user access always remains.
```

### 1.2 Authentication vs Authorization (AAA) - Assignment Q1/Q2

- **Authentication (AuthN)** verifies WHO the user, device, or application is: something they **know** (password, PIN), **have** (hardware key, phone, smart card), or **are** (fingerprint, face).
- **Authorization (AuthZ)** determines WHAT the authenticated identity may do, based on roles, policies, and conditions.
- **Accounting/auditing** records what was done. Together: the **AAA framework**.

Flow: credentials (ideally MFA) -> identity provider -> token/session -> policy engine evaluates roles/policies/conditions (time, IP, device compliance) -> ALLOW (access) or **403 Forbidden**.

| Parameter | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What are you allowed to do? |
| Order | First | After authentication |
| Mechanisms | Passwords, MFA, biometrics, certificates, tokens, SSO | Roles, policies, ACLs, attributes, permissions |
| Visible to user | Yes (login prompt) | Generally no |
| Cloud examples | AWS console login with MFA; Entra ID sign-in | IAM policy allowing s3:GetObject on one bucket |
| Failure result | **401 Unauthorized** | **403 Forbidden** |

Key line: authentication can succeed while authorization fails - a valid employee trying to delete a finance bucket.

### 1.3 CIA triad

| Goal | Meaning | Typical threats | Cloud controls | Example |
|---|---|---|---|---|
| **Confidentiality** | Only authorised persons/systems access information | Data leaks, public buckets, stolen credentials, insider misuse | Encryption (at rest/in transit), IAM least privilege, MFA, private endpoints, DLP, key management | Hospital encrypts patient files with customer-managed keys - even provider staff cannot read them |
| **Integrity** | Data remains accurate, complete, unaltered | Tampering, malware, unauthorised changes, replay | Hashing (SHA-256), digital signatures, TLS, versioning, immutability (object lock), audit logs (CloudTrail) | Bank uses signatures + append-only logs so transactions cannot be silently modified |
| **Availability** | Authorised users have timely access | DDoS, hardware failure, ransomware, misconfiguration, region outage | Multi-AZ/region design, load balancing, auto scaling, backups, DDoS protection, DR plans | E-commerce stays online during a sale with CDN + WAF + multi-AZ |

(Extensions: authenticity, **non-repudiation** - a user cannot deny an action, via signatures + logs - and accountability. The goals can conflict: strong confidentiality controls can reduce availability.)

**Integrity check demo (SHA-256):**

```bash
$ echo "Salary: 50000" > payroll.txt
$ sha256sum payroll.txt        # a1c3f0...e92b
$ echo "Salary: 90000" > payroll.txt
$ sha256sum payroll.txt        # 7d5be4...04a7   (completely different -> tampering detected)
```

Cloud object stores (S3, Blob) support checksums; CloudTrail log-file validation uses hashes/signatures to detect tampering with audit logs.

### 1.4 Trust, reputation, and risk

- **Trust:** the customer's confidence that the provider behaves as promised. Built through **evidence**: audits and certifications (ISO/IEC 27001/27017/27018, SOC 2, PCI-DSS, CSA STAR), published SLAs, security whitepapers, right to audit. Technical mechanisms - **confidential computing**, customer-managed keys, hardware roots of trust - reduce required trust (**zero trust**: never trust, always verify).
- **Reputation:** the collective historical opinion about a provider's reliability/security - past outages, breaches, and how they were handled; sources: Gartner/Forrester, status history pages, incident post-mortems. Good reputation lowers perceived risk but does not guarantee future security.
- **Risk:** potential for loss when a threat exploits a vulnerability.

```text
Risk = Likelihood x Impact
SLE (Single Loss Expectancy) = Asset Value (AV) x Exposure Factor (EF)
ALE (Annualised Loss Expectancy) = SLE x ARO (Annualised Rate of Occurrence)
Return on security investment = (ALE before - ALE after) - annual cost of control
```

**Risk matrix:** scores 16-25 critical (treat immediately), 10-15 high, 5-9 medium, 1-4 low. Treatments: **mitigate** (controls), **transfer** (insurance/contract), **avoid** (do not use), **accept** (document + monitor).

**ALE numerical (solved):** database worth Rs 50,00,000 (AV); misconfigured public bucket exposes 40% (EF = 0.4), expected once in 4 years (ARO = 0.25).

```text
SLE = 50,00,000 x 0.4      = Rs 20,00,000
ALE = 20,00,000 x 0.25     = Rs 5,00,000 per year
Control (config scanning + access reviews) costs Rs 1,00,000/year, ARO -> 0.05:
New ALE = 20,00,000 x 0.05  = Rs 1,00,000
Net benefit = (5,00,000 - 1,00,000) - 1,00,000 = Rs 3,00,000/year -> worthwhile
```

### 1.5 Major cloud security threats and countermeasures

| Threat | Description | Countermeasure |
|---|---|---|
| Misconfiguration | Open buckets, permissive security groups, disabled logging | Config scanning (AWS Config, Azure Policy, Security Hub), IaC with policy checks |
| Compromised credentials | Phishing, leaked access keys in repos | MFA, short-lived credentials, secrets managers, key rotation |
| Insecure APIs | Weak auth on management/app APIs | API gateways, OAuth 2.0, rate limiting, input validation |
| Data breach/loss | Unauthorised access, accidental deletion, ransomware | Encryption, immutable backups, DLP, versioning |
| Multi-tenancy isolation failure | Side-channel/hypervisor escape | Provider isolation, dedicated hosts, confidential computing |
| Denial of Service | Flooding to exhaust resources | DDoS protection (Shield, Azure DDoS), CDN, auto scaling |
| Insider threat | Malicious/careless staff | Least privilege, separation of duties, monitoring, logging |
| Shadow IT | Unapproved cloud services | CASB, discovery tools, governance policy |
| Supply-chain risk | Compromised libraries/images | SBOM, image scanning, signed artefacts |

---

## 2. Infrastructure security (defence in depth)

Layers from inside out: **data -> application -> host -> network -> physical/perimeter**. An attacker must defeat each layer; the provider manages the physical layer, the customer the inner layers.

### 2.1 Network-level security

- **Segmentation:** separate VPCs/subnets for web, application, and database tiers; databases in private subnets without Internet routes.
- **Security Groups (SG):** stateful instance-level firewalls, allow rules only.
- **Network ACLs:** stateless subnet-level allow/deny rules evaluated in numeric order.
- **WAF:** inspects HTTP(S) to block SQL injection, XSS, bots (AWS WAF, Azure WAF, Cloud Armor).
- **DDoS protection:** absorb volumetric attacks at the edge (Shield, Azure DDoS Protection, Cloud Armor, Cloudflare).
- **Private connectivity + encryption in transit:** VPN, Direct Connect/ExpressRoute, PrivateLink endpoints (traffic never crosses the public Internet); TLS 1.2+ everywhere.
- **Monitoring:** VPC Flow Logs, IDS/IPS (GuardDuty, Defender for Cloud), DNS logs.
- **Zero-trust networking:** no implicit trust by network location; every request authenticated, authorised, encrypted (micro-segmentation, identity-aware proxies).

**SG vs NACL (exam table):**

| Parameter | Security Group | Network ACL |
|---|---|---|
| Level | Instance / network interface | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (return traffic needs its own rule) |
| Rule types | Allow only | Allow AND deny |
| Evaluation | All rules together | Numeric order; first match applies |
| Default | Deny all inbound, allow all outbound | Default NACL allows all; custom denies all |
| Use | Primary application firewall | Coarse filter / block specific IPs |

**Least-privilege SG pair (AWS CLI):**

```bash
SG_WEB=$(aws ec2 create-security-group --group-name web-sg \
  --description "Web tier" --vpc-id $VPC_ID --query GroupId --output text)
SG_DB=$(aws ec2 create-security-group --group-name db-sg \
  --description "DB tier" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG_WEB \
  --protocol tcp --port 443 --cidr 0.0.0.0/0        # HTTPS from anywhere
aws ec2 authorize-security-group-ingress --group-id $SG_DB \
  --protocol tcp --port 3306 --source-group $SG_WEB  # MySQL ONLY from web tier
```

(The DB accepts MySQL only from the web SG - even a public IP on the DB is unreachable from the Internet.)

### 2.2 Host-level security

- **Hardening:** remove unnecessary services, close unused ports, apply CIS baselines, disable password SSH and root login.
- **Patch management:** automated (SSM Patch Manager, Azure Update Manager); prefer immutable images rebuilt rather than patched.
- **Endpoint protection/monitoring:** anti-malware/EDR, file-integrity monitoring, host IDS (OSSEC/Wazuh), centralised logs.
- **Secure access:** SSH keys or Session Manager (no open port 22), bastion hosts, just-in-time access, MFA for admins.
- **Image security:** trusted golden images, vulnerability scans (Inspector, Trivy), signed images.
- **Hypervisor/isolation risks:** VM escape and side channels are the provider's mitigation; dedicated hosts/confidential VMs add isolation.
- **Container hosts:** non-root containers, restricted capabilities, read-only file systems, seccomp/AppArmor (Unit IV).

**Basic Linux hardening on a new cloud VM:**

```bash
sudo dnf update -y                                  # security patches
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart sshd                         # keys only, no root
sudo systemctl disable --now cups postfix           # remove unneeded services
sudo ss -tulpn                                      # verify only required ports listen
```

### 2.3 Application-level security

- **SSDLC / DevSecOps:** threat modelling, secure coding standards, code review, **SAST** (static analysis), **DAST** (dynamic testing), software composition analysis - integrated into CI/CD (Unit I).
- **OWASP Top 10:** broken access control, cryptographic failures, injection, insecure design, security misconfiguration, vulnerable/outdated components, authentication failures, integrity failures, logging/monitoring failures, SSRF.
- **Input validation + parameterised queries** (anti-injection); output encoding (anti-XSS).
- **API security:** OAuth 2.0/OIDC, API gateway with throttling, schema validation, mutual TLS.
- **Secrets management:** AWS Secrets Manager, Azure Key Vault, HashiCorp Vault - never in source code.
- **Runtime protection:** WAF, RASP, minimal function/container permissions.

**SQL injection - vulnerable vs safe:**

```python
# VULNERABLE: input concatenated into SQL
query = "SELECT * FROM users WHERE name = '" + name + "'"
cursor.execute(query)          # name = "x' OR '1'='1"  -> returns all rows

# SAFE: parameterised query - input treated purely as data
cursor.execute("SELECT * FROM users WHERE name = %s", (name,))
```

**Layer summary:**

| Layer | Main risks | Key controls | Responsibility (IaaS) |
|---|---|---|---|
| Network | Unauthorised access, DDoS, eavesdropping | VPC segmentation, SG/NACL, WAF, TLS, VPN, flow logs | Customer config; provider physical network |
| Host | Malware, unpatched OS, weak SSH | Hardening, patching, EDR, bastion/Session Manager | Customer |
| Application | Injection, broken access control, vulnerable libraries | SSDLC, SAST/DAST, WAF, secrets manager, API gateway | Customer |
| Data | Breach, loss, tampering | Encryption, key management, backups, DLP | Customer |

**Bank example:** mobile-banking API behind WAF + API gateway; app servers in private subnets accepting traffic only from the LB; automated patch pipeline; container images scanned in CI; DB credentials in a secrets manager rotating every 30 days; penetration test finds no directly reachable DB or admin port.

---

## 3. Data security and storage

### 3.1 Data privacy vs security issues

**Data security** protects data from unauthorised access, corruption, or loss; **data privacy** concerns proper handling of personal information per law and consent (what is collected, why, retention, sharing). Cloud-specific issues:

- Breaches/unauthorised access via misconfiguration or stolen credentials.
- **Data remanence:** residual data on shared storage after deletion -> mitigate with **cryptographic erasure** (destroy the key).
- Multi-tenancy co-mingling (leakage if isolation fails).
- Loss of control/transparency (sub-processors; cannot inspect physical controls).
- **Data-location uncertainty** and cross-border transfers (Section 3.3).
- Insider access with excessive rights.
- Backup/DR copies in other regions may break residency rules.
- Lock-in and data portability on exit.
- Government/legal access to provider-held data.

### 3.2 Data protection techniques

**Encryption:**

| Type | How |
|---|---|
| At rest | AES-256 on disks/buckets/DBs; default in managed services (S3 SSE, EBS encryption, Azure SSE, TDE) |
| In transit | TLS 1.2/1.3; IPsec VPN for site-to-site |
| In use | Confidential computing (Intel SGX/TDX, AMD SEV, Nitro Enclaves, Azure Confidential VMs) - data encrypted even in memory |
| Key management | KMS (AWS KMS, Azure Key Vault, GCP KMS) backed by FIPS 140-2/3 **HSMs**; options: provider-managed, **customer-managed (CMK)**, **BYOK**, **HYOK**; rotate keys; restrict key access |

**Envelope encryption (draw this):** (1) app asks KMS for a data encryption key (DEK); KMS returns plaintext DEK + DEK encrypted under the customer master key (CMK). (2) App encrypts data locally with the plaintext DEK. (3) Stores ciphertext + encrypted DEK; discards plaintext DEK. (4) To read, send the encrypted DEK to KMS - it decrypts only if the caller's IAM policy allows. **Disabling the CMK makes all its data unreadable (crypto-shredding).**

```bash
KEY_ID=$(aws kms create-key --description "college-data-key" --query KeyMetadata.KeyId --output text)
aws kms create-alias --alias-name alias/college-data --target-key-id $KEY_ID
aws kms enable-key-rotation --key-id $KEY_ID
aws s3 cp results.csv s3://college-data/results.csv --sse aws:kms --sse-kms-key-id alias/college-data
```

(Reading then requires both the bucket permission AND kms:Decrypt on the key - two independent checks.)

**Other measures:** data **classification** (public/internal/confidential/restricted); **DLP** (Amazon Macie, Microsoft Purview, Google Cloud DLP - detects Aadhaar/card numbers leaving); **masking, tokenisation, anonymisation**; immutable **backups** (versioning, cross-region, WORM object lock - survives ransomware); data-access logging (S3 access logs, CloudTrail data events); secure deletion (crypto-erasure + certificates of destruction).

### 3.3 Jurisdictional issues raised by data location

- **Data residency:** physical location of data. **Data sovereignty:** data subject to the laws of the country where stored. **Data localisation:** laws requiring certain data to stay within national borders.
- **Conflict of laws:** the **US CLOUD Act** can compel US providers to disclose data regardless of storage location.
- **Cross-border transfer restrictions:** GDPR allows transfers only with safeguards (Standard Contractual Clauses, Binding Corporate Rules; Schrems II tightened this). India's **DPDP Act 2023** permits transfers except to notified restricted countries; **RBI** requires payment-system data to be stored only in India.
- Multi-region replication/backups can silently break residency commitments; breach-notification duties vary (GDPR 72 hours).

| Regulation | Region/sector | Key cloud-relevant requirement |
|---|---|---|
| GDPR | EU | Lawful basis/consent, data-subject rights, 72-hour breach notification, transfer restrictions, DPAs |
| DPDP Act 2023 | India | Consent-based processing, fiduciary duties, breach reporting, notified transfer restrictions |
| RBI payment data directive | India - payments | Payment data stored only in India (processing abroad allowed with return of data in stipulated time) |
| HIPAA | USA - healthcare | PHI safeguards; business associate agreement with the CSP |
| PCI-DSS | Global - cards | Encryption, segmentation, logging, regular testing |
| CLOUD Act | USA | US providers may be compelled to provide data regardless of location |

**Mitigations:** in-jurisdiction regions + org policies denying other regions; keys in the same jurisdiction or on-premises (HYOK); Data Processing Agreements naming sub-processors/locations/notification; sovereign clouds; data inventory + flow mapping; review backup/DR replication targets.

**SCP preventing resources outside India:**

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Sid": "DenyOutsideIndiaRegions", "Effect": "Deny",
    "NotAction": ["iam:*", "organizations:*", "route53:*", "support:*"],
    "Resource": "*",
    "Condition": { "StringNotEquals": {
      "aws:RequestedRegion": ["ap-south-1", "ap-south-2"] } } }] }
```

**Healthcare analytics case study:** hospital group runs cloud AI on radiology images: (a) in-country region + second in-country region for DR, (b) customer-managed keys in an HSM, (c) pseudonymised patient identifiers for training, (d) DPA listing sub-processors + 72-hour notification, (e) org policy region restrictions -> DPDP-compliant elastic AI.

---

## 4. Identity and Access Management (IAM)

**IAM** ensures the **right identities have the right access to the right resources at the right time**. Central services: AWS IAM, Microsoft Entra ID + Azure RBAC, Google Cloud IAM.

### 4.1 Core entities

- **User/principal:** individual, application, or service with a unique identity.
- **Group:** collection of users sharing permissions (simplifies administration).
- **Role:** permissions assumable by trusted entities, giving **temporary credentials** (e.g., an EC2 instance assumes AppServerRole via STS - no stored keys).
- **Policy:** JSON/role-assignment document listing allowed/denied actions on resources, with optional conditions.
- **Federation/identity provider:** external identity sources (AD/Entra ID, Google, Okta) trusted via SAML or OIDC.
- **Least privilege:** only the permissions required, only for the time required, reviewed regularly.
- **Separation of duties + PAM:** no single person holds all critical rights; admin sessions time-bound and recorded.

### 4.2 Access control models (roles and policies)

| Model | Decision basis | Description | Cloud example |
|---|---|---|---|
| DAC - Discretionary | Owner's discretion | Resource owner decides access | Sharing a Google Drive file with named users |
| MAC - Mandatory | Security labels from an authority | System enforces classification levels | Government/military; SELinux |
| RBAC - Role-based | User's role | Permissions grouped into roles; users assigned | Azure RBAC (Owner/Contributor/Reader), AWS IAM groups |
| ABAC - Attribute-based | User/resource/environment attributes | Tags + conditions (department = finance AND time < 18:00) | AWS tag-based conditions, GCP IAM conditions |
| PBAC - Policy-based | Central declarative policies | Policy engine evaluates rules | Open Policy Agent, AWS Cedar, Azure Policy |

**IAM policy - read-only one bucket, TLS only, campus network only:**

```json
{ "Version": "2012-10-17",
  "Statement": [{ "Sid": "ReadCollegeData", "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": ["arn:aws:s3:::college-data", "arn:aws:s3:::college-data/*"],
    "Condition": {
      "Bool":      { "aws:SecureTransport": "true" },
      "IpAddress": { "aws:SourceIp": "203.0.113.0/24" } } }] }
```

**Evaluation logic:** (1) everything denied by default (implicit deny); (2) explicit Allow grants; (3) explicit **Deny always overrides** Allow.

```bash
aws iam create-group --group-name Developers
aws iam create-policy --policy-name CollegeDataRead --policy-document file://read-policy.json
aws iam attach-group-policy --group-name Developers \
  --policy-arn arn:aws:iam::123456789012:policy/CollegeDataRead
aws iam create-user --user-name asha
aws iam add-user-to-group --user-name asha --group-name Developers
```

(Permissions go to the GROUP; Asha inherits on joining.)

```bash
az role assignment create --assignee asha@college.edu --role "Storage Blob Data Reader" \
  --scope /subscriptions/<sub-id>/resourceGroups/rg-demo/providers/Microsoft.Storage/storageAccounts/collegedata
```

(Azure role assignment = who + what role + where (scope).)

**IAM across clouds:**

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Identity service | IAM / IAM Identity Center | Entra ID (Azure AD) | Cloud IAM / Identity |
| Permission document | JSON policy | Role definition + assignment | Role + policy binding |
| Workload identity | IAM role / instance profile | Managed identity | Service account |
| Guardrail | Service Control Policies | Azure Policy / management groups | Organization Policy |
| Conditional access | IAM conditions, Verified Access | Conditional Access | IAM Conditions, BeyondCorp |
| Privileged access | Identity Center, Session Manager | PIM | Privileged Access Manager |

### 4.3 Authentication mechanisms

| Mechanism | How it works | Strength | Weakness |
|---|---|---|---|
| Username + password | Shared secret | Simple alone | Phishing, reuse, brute force |
| **MFA** | Two+ factors (password + TOTP/push/hardware key) | Strong | Push fatigue; SMS OTP vulnerable to SIM swap |
| TOTP | Code from shared secret + time (RFC 6238), changes every 30 s | Good | Real-time phishing possible |
| **FIDO2 / WebAuthn / passkeys** | Public-key, device-bound private key, origin-bound | Very strong, phishing-resistant | Needs compatible devices |
| Biometrics | Fingerprint/face/iris | Convenient | Cannot be changed if compromised; usually a local factor |
| **SSO** | One IdP login -> many apps via SAML 2.0 / OIDC | Fewer passwords; central control | IdP becomes a critical target |
| **OAuth 2.0 + OIDC** | Delegated access via access tokens + ID tokens | Granular scopes; no password sharing | Token theft; implementation care |
| API keys / access keys | Static secret in calls | Simple | Easily leaked; prefer short-lived credentials |
| Certificates / mutual TLS | Both sides authenticate with X.509 | Strong for service-to-service | Certificate lifecycle management |
| Kerberos / directory | Ticket-based in Active Directory | Mature enterprise SSO | Mainly corporate networks |
| STS temporary credentials / managed identities | Short-lived tokens to workloads | Eliminates stored secrets | Needs correct role design |

**SSO sequence (SAML/OIDC):** app redirects to IdP -> user authenticates with MFA -> IdP returns signed assertion/ID token + access token -> app verifies the signature with the IdP's public keys -> session created. The application never sees the password; admin enforces MFA and revocation centrally.

**JWT structure:** three Base64URL parts - header (algorithm), payload (claims), signature.

```json
{ "iss": "https://login.college.edu", "sub": "asha@college.edu",
  "aud": "student-portal-api", "exp": 1793776800,
  "roles": ["Developer"], "amr": ["pwd", "mfa"] }
```

Validation: signature valid, `iss` trusted, `aud` matches the API, `exp` not passed - then use roles for authorisation; `amr: mfa` proves MFA.

**Conditional Access (Entra):** policy engine over signals (user, group, device compliance, location, sign-in risk) deciding allow / require MFA / block - e.g., "outside India or non-compliant device -> require MFA; high risk -> block."

**University SSO case study:** Entra ID federated with LMS, AWS console, Google Workspace; students in groups, faculty roles with more privileges; admins use MFA + PIM elevating for 2-hour windows; one disabled account removes access everywhere within minutes.

---

## 5. Cloud Service Agreements (CSAs)

A **CSA** is the set of contractual documents between provider and customer: Customer Agreement/Terms of Service, **SLA**, Acceptable Use Policy (AUP), Privacy Policy/**DPA**, and service-specific terms. Public cloud agreements are mostly standardised click-through; enterprises negotiate custom terms.

### 5.1 Key elements of a CSA (analyse each)

| Element | Covers | Points to analyse |
|---|---|---|
| Service description/scope | Services, features, regions, support | All needed services/regions included? Changes without notice? |
| SLA | Uptime %, measurement period, exclusions, maintenance | Per service or per region? What counts as downtime? Planned maintenance excluded? |
| Service credits/remedies | Compensation if SLA missed | Usually the SOLE remedy, claim within a time limit, capped at 100% of fee - not business-loss compensation |
| Data ownership/use | Customer owns data; provider's processing rights | Analytics/advertising use? Data location specified? |
| Security responsibilities | Shared responsibility, certifications, controls | Which standards? Audit/pen-test rights? |
| Privacy/compliance (DPA) | Personal-data handling, sub-processors, transfers | GDPR/DPDP compliance, sub-processor list, change notification |
| Incident/breach notification | Time limit to inform | 72 hours or less; contact process; forensic support |
| Backup/BC/DR | RPO, RTO, replication, backups | Who backs up? Same region? |
| Liability/indemnity | Liability limits, exclusions | Often capped at fees paid; consider cyber insurance |
| Pricing/billing | Price changes, egress, commitments | Notice period; transfer charges |
| Term/suspension/termination | Notice, suspension reasons, auto-renewal | Right to terminate on repeated SLA failure |
| Exit/data portability | Data return format, retrieval period, deletion certificate | Export tools/open formats? Retrieval window after termination? |
| Governing law | Jurisdiction, arbitration | Enforceable in the customer's country? |

**Lifecycle:** requirements + risk analysis -> review provider agreement -> negotiate (where possible) -> sign -> monitor SLA performance and audits -> claim credits/escalate -> renew, renegotiate, or exit with data portability.

### 5.2 SLA metrics and credit numerical (solved)

Metrics: availability (uptime %), durability (e.g., eleven nines for object storage), performance (latency, IOPS), support response (15 min critical on premium), RTO/RPO, notification time.

```text
Monthly Uptime % = ((Total minutes - Downtime minutes) / Total minutes) x 100
```

**Solved:** promised 99.9%; 30-day month = 43,200 minutes; actual downtime 150 minutes.

```text
Uptime = (43,200 - 150) / 43,200 x 100 = 99.653%  -> SLA broken (allowed: 43.2 min)
Credit table: >= 99.0% and < 99.9% -> 10% of monthly fee; < 99.0% -> 30%
Monthly fee Rs 1,00,000 -> credit = Rs 10,000
BUT the business loses Rs 5,00,000 per hour of downtime -> design for redundancy;
    credits are not compensation.
```

**Provider compute SLAs (verify current terms):** AWS EC2 99.99% regional (multi-AZ) / 99.5% single instance; Azure 99.99% for 2+ instances across AZs; GCP 99.99% regional. All pay tiered service credits, require claims with evidence within a stated window, and EXCLUDE force majeure, scheduled maintenance, customer misconfiguration, third-party failures - the architecture (multi-AZ) must qualify for the headline SLA.

**CSA evaluation checklist:** (1) list business requirements (availability, RPO/RTO, regulation, data location); (2) map each to a clause, find gaps; (3) check exclusions, credit caps, claim procedure; (4) verify certifications + right to audit (SOC 2, ISO 27001); (5) check data ownership, sub-processors, breach notification, deletion; (6) analyse exit provisions and portability; (7) assess financial terms (price changes, commitments, egress); (8) involve legal/security/finance/technical teams and record residual risks.

**Retail bank case study:** needs 99.99% for mobile banking, India residency, 4-hour RTO. All providers need multi-zone for 99.99%; one DPA allows metadata replication abroad, another offers in-country region pairs with contractual guarantees, a third has weak breach terms. Bank picks the in-country region provider, designs across three zones, negotiates 48-hour breach notification + right to audit + open-format exit plan.

---

## 6. Commercial and business considerations

### 6.1 Strategies and FinOps

- **Cloud-first / cloud-smart:** default to cloud for new workloads, retain on-prem where justified.
- **Build / buy / rent:** IaaS vs PaaS vs SaaS shifts cost and responsibility.
- **Single vs multi vs hybrid cloud:** single = simplicity + deeper discounts; multi = lower lock-in/concentration risk + best-of-breed, but complexity + skills cost.
- **Operating model:** CCoE defines standards, guardrails, training; business units own costs.
- **FinOps cycle:** **Inform** (visibility: tagging, allocation, dashboards, forecasts) -> **Optimise** (right-sizing, commitments, scheduling, tiering) -> **Operate** (budgets, policies, automation, accountability) -> repeat.

### 6.2 Cost estimation (numerical)

Tools: AWS Pricing Calculator, Azure Pricing/TCO Calculator, Google Cloud Pricing Calculator. Inputs: instance types/hours, storage GB/tier, **data transfer out (billed; inbound usually free)**, managed services, support, licences, region. Add **20-30% headroom**.

**Three-tier web app monthly estimate (illustrative):**

| Component | Assumptions | Price | Monthly |
|---|---|---|---|
| Web/app servers | 4 x t3.large x 730 h | $0.0832/h | $242.94 |
| Load balancer | 1 + 1 LCU | ~$22 | $22.00 |
| Database | db.m5.large Multi-AZ x 730 h | $0.342/h | $249.66 |
| Block storage | 500 GB gp3 | $0.08/GB | $40.00 |
| Object storage | 2 TB standard | $0.023/GB | $47.10 |
| Data transfer out | 1 TB | $0.09/GB | $92.16 |
| NAT gateway | 1 + 200 GB processed | $0.045/h + $0.045/GB | $41.85 |
| **Total** | | | **~$735.71** |

With a 1-year reservation (~35% off) on servers + DB: 492.60 -> ~320.19, saving ~$172/month (~$2,066/year).

### 6.3 Budgeting

Budgets per account/project/team/tag with alerts at 50%/80%/100% actual and 100% forecast; variance analysis against forecast; guardrails: quotas, service restrictions, cost anomaly detection, auto-shutdown of dev resources; **showback** (report) vs **chargeback** (bill teams).

```bash
aws budgets create-budget --account-id 123456789012 \
  --budget '{"BudgetName":"cse-dept-monthly",
             "BudgetLimit":{"Amount":"1000","Unit":"USD"},
             "TimeUnit":"MONTHLY","BudgetType":"COST"}' \
  --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL",
     "ComparisonOperator":"GREATER_THAN","Threshold":80},
     "Subscribers":[{"SubscriptionType":"EMAIL","Address":"finops@college.edu"}]}]'
```

### 6.4 Cost optimisation

Shut down idle/non-production resources (10 h x 5 days = 50 of 168 hours -> **70% saving**); spot for tolerant jobs + savings plans for baseline; storage tiers + delete orphaned disks/snapshots/IPs; reduce transfer costs (CDN, in-region, private endpoints); serverless/autoscaling for variable loads; ARM instances; evaluate managed vs self-managed including staff time.

### 6.5 Billing, accounting, and chargeback (numerical)

Billing is usage-based and itemised (compute hours, GB-months, requests, transfer GB, IOPS); monthly invoices + usage reports (Cost and Usage Report, Azure cost export, BigQuery export). Account structure: payer + member accounts (AWS Organizations), management groups/subscriptions (Azure), billing accounts/projects (GCP) for volume discounts and shared commitments. Cost allocation via tags/labels; cloud spend is mostly OpEx with amortised commitments; GST/VAT and currency conversion apply; tools: Cost Explorer, Azure Cost Management, GCP Billing reports.

**Chargeback numerical (solved):** shared Kubernetes platform costs Rs 6,00,000/month; usage: Team A 5,000 vCPU-h, B 3,000, C 2,000 (10,000 total).

```text
Rate = 6,00,000 / 10,000 = Rs 60 per vCPU-hour
A = 5,000 x 60 = Rs 3,00,000 | B = Rs 1,80,000 | C = Rs 1,20,000
(Each team now has a financial incentive to right-size.)
```

**SaaS start-up example:** bill rose 40% in a quarter while customers rose 10%; tags showed one analytics team's 30 forgotten instances + expensive-tier intermediate data; after tag enforcement, scheduling, and lifecycle rules the bill fell 28%, and monthly FinOps reviews with team budgets began.

---

## 7. Monitoring and troubleshooting

### 7.1 Monitoring vs observability

**Monitoring:** continuous collection/analysis of health, performance, and behaviour data. **Observability:** understanding internal state from outputs - the three pillars: **metrics, logs, traces**. Good monitoring meets SLAs, detects failure before users, plans capacity, controls cost, supports security investigations.

**Architecture:** sources (VMs, containers, apps, network/security logs, managed services) -> agents/collectors -> metrics store + log store + trace store -> dashboards; alert rules evaluate metrics/logs -> notifications (email/SMS/chat/paging) -> incident response with runbooks.

### 7.2 Tools

| Category | AWS | Azure | Google | Open source/3rd party |
|---|---|---|---|---|
| Metrics/alarms | CloudWatch | Azure Monitor | Cloud Monitoring | Prometheus, Grafana, Datadog |
| Logs | CloudWatch Logs, Logs Insights | Log Analytics (KQL) | Cloud Logging | ELK/OpenSearch, Loki, Splunk |
| Tracing/APM | X-Ray | Application Insights | Cloud Trace | OpenTelemetry, Jaeger, New Relic |
| Audit | CloudTrail | Activity Log | Cloud Audit Logs | SIEM tools |
| Network | VPC Flow Logs | NSG flow logs, Network Watcher | VPC Flow Logs | Wireshark, Zeek |
| Incidents | SNS, Incident Manager | Action Groups, Logic Apps | Notifications | PagerDuty, Opsgenie |
| Security | GuardDuty, Security Hub | Defender for Cloud, Sentinel | Security Command Center | Wazuh, Falco |

### 7.3 Best practices

- **Four golden signals (Google SRE):** latency, traffic, errors, saturation.
- **USE** (resources): Utilisation, Saturation, Errors. **RED** (services): Rate, Errors, Duration.
- Monitor at multiple levels: infrastructure, platform (restarts, connections), application (response time, business metrics), user experience (synthetic checks, real-user monitoring).
- Health checks (liveness/readiness, LB checks) + synthetic monitoring from multiple regions.
- Define SLIs/SLOs and track the **error budget** (99.9% SLO -> 43.2 minutes/month).
- Prefer **percentiles (p95, p99)** over averages - averages hide slow requests.
- Monitor cost and security metrics too; automate dashboards/alarms as code.

**MTBF/MTTR availability numerical (solved):**

```text
MTBF = 720 h (fails on average every 720 h); MTTR = 2 h
Availability = MTBF / (MTBF + MTTR) = 720 / 722 = 99.723%
With better monitoring, MTTR -> 0.5 h: 720 / 720.5 = 99.931%
(Fast detection and recovery are as valuable as failure prevention.)
```

### 7.4 Event logging (exam Q5B)

Logs = timestamped records. Types: application, system/OS, access (LB, web server), **audit** (who did what: CloudTrail, Azure Activity Log), security (firewall, WAF, IDS). Levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.

Best practices: **structured JSON logging** (timestamp, level, service, request_id); **centralisation** (never rely on ephemeral local files); **correlation/trace IDs** across microservices; retention per policy/law (~1 year audit) with tiering; tamper protection (log-file validation, WORM); **never log secrets or personal data in clear text**; NTP time synchronisation for ordering.

```python
import json, logging, time, uuid

class JsonFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({"ts": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
                           "level": record.levelname, "service": "order-service",
                           "request_id": getattr(record, "request_id", None),
                           "message": record.getMessage()})

h = logging.StreamHandler(); h.setFormatter(JsonFormatter())
log = logging.getLogger("orders"); log.addHandler(h); log.setLevel(logging.INFO)
log.info("payment failed", extra={"request_id": str(uuid.uuid4())})
# {"ts": "2026-11-04T09:15:02Z", "level": "INFO", "service": "order-service",
#  "request_id": "3f2b9c1e-...", "message": "payment failed"}
```

**CloudWatch Logs Insights - top errors in the last hour:**

```text
fields @timestamp, level, message
| filter level = "ERROR"
| stats count(*) as errors by message
| sort errors desc
| limit 5
```

### 7.5 Alerting

- **Alert on symptoms, not only causes:** page a human for user-visible problems (high error rate, latency, SLO burn); dashboards/tickets for causes (disk 70% full).
- Every alert actionable with a **runbook**; severity routing: critical -> page on-call, warning -> ticket/chat, info -> dashboard.
- **Avoid alert fatigue:** sensible thresholds, evaluation windows (e.g., 3 of 5 datapoints), deduplication, grouping, maintenance windows.
- Dynamic/anomaly alerts for seasonal metrics; **composite alarms** combine conditions; on-call rotations, escalation, post-incident reviews.

```bash
aws cloudwatch put-metric-alarm --alarm-name web-cpu-high \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=AutoScalingGroupName,Value=web-asg \
  --statistic Average --period 300 --evaluation-periods 3 \
  --datapoints-to-alarm 2 --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:ap-south-1:123456789012:ops-alerts
```

(2-of-3 datapoints above 80% pages - a single spike does not.)

```yaml
groups:
- name: web-alerts
  rules:
  - alert: HighErrorRate
    expr: |
      sum(rate(http_requests_total{status=~"5.."}[5m]))
        / sum(rate(http_requests_total[5m])) > 0.05
    for: 10m
    labels: { severity: critical }
    annotations:
      summary: "More than 5% of requests are failing"
      runbook: "https://wiki.college.edu/runbooks/high-5xx"
```

### 7.6 Troubleshooting workflow (7 steps)

1. **Triage:** confirm the problem, impact, severity; notify stakeholders; open an incident record.
2. **Dashboards:** golden signals + dependency health to isolate the failing component.
3. **Correlate:** logs, traces, and recent CHANGES (most incidents follow a deployment; check CloudTrail/audit).
4. **Hypothesise and test** (e.g., "DB connections exhausted"); if wrong, return to correlation.
5. **Mitigate first:** rollback, scale out, fail over, restart, block bad traffic - permanent fix later.
6. **Verify and communicate:** metrics confirm recovery; update status pages.
7. **Post-incident review:** blameless root-cause analysis; update runbooks, tests, alerts.

**Common problems table:**

| Symptom | Likely causes | Where to look | Fix |
|---|---|---|---|
| Cannot SSH/connect | SG/NACL, missing route/IP, key mismatch | Reachability Analyzer, flow logs, route tables | Correct SG/route; Session Manager |
| Application slow | CPU/memory saturation, slow queries, latency, cache misses | Golden-signal dashboards, APM, DB insights | Scale, tune queries, add cache/CDN |
| HTTP 5xx after deploy | Bad release, misconfig, dependency failure | Deployment history, error logs, LB metrics | Rollback or fix forward |
| "Access Denied" | Missing IAM permission, KMS policy, explicit deny, SCP | CloudTrail error codes, policy simulator | Correct policy; least privilege |
| Unexpected high bill | Forgotten resources, transfer spike, crypto-mining after key leak | Cost Explorer by tag, anomaly detection, CloudTrail | Terminate, rotate credentials, budgets |
| Intermittent failures under load | Slow autoscaling, connection-pool limits, throttling | Scaling activities, quota metrics | Raise limits, tune scaling, retries with back-off |

**Checkout slowdown case study:** 8 pm alert "p95 checkout latency > 2 s for 5 minutes"; dashboard shows normal traffic but DB CPU 95% and connections at limit; logs correlate to a deployment 30 minutes earlier introducing an unindexed per-checkout query; engineer ROLLS BACK (mitigate), latency returns to 400 ms in 3 minutes (verify), then adds the index, a slow-query alert, and pre-production load tests (post-incident). **MTTR 18 minutes** vs hours of manual investigation.

---

## 8. Exam scenario frameworks (end-sem CO3 questions)

### 8.1 Real-time monitoring importance (Q5A)

```text
1. Definition: continuous collection/analysis of health and performance data
   (observability = metrics + logs + traces).
2. Availability/reliability: detect failures BEFORE users; health checks +
   auto scaling + self-healing keep SLAs (99.9% -> only 43.2 min/month allowed).
3. Faster recovery: alert -> runbook -> rollback; MTTR example 720/720.5 = 99.93%.
4. Capacity and cost: saturation trends drive scaling and right-sizing.
5. Security: audit and security logs surface credential misuse and attacks early.
6. Tools: CloudWatch/Azure Monitor/Prometheus-Grafana; golden signals.
```

### 8.2 Log management and security-threat detection (Q5B)

```text
1. Definition: centralised collection, structuring, retention, and analysis of logs.
2. Types: application, system, access, AUDIT (CloudTrail/Activity Log), security logs.
3. Practices: structured JSON, correlation IDs, centralisation, retention + WORM,
   never log secrets/PII, NTP ordering.
4. Security detection: failed-login patterns, anomaly alerts, SIEM correlation,
   Insights queries (top ERROR messages), audit trails for forensics.
5. Example: JSON log + Insights query (Section 7.4); alert on 5xx > 5% for 10 min.
```

### 8.3 Encryption in cloud security (Q6A)

```text
1. Contribution: confidentiality at rest/in transit/in use; integrity via
   signatures/hashes; access control via key policies (two independent checks);
   crypto-shredding for secure deletion; compliance enablement (PCI/HIPAA/DPDP).
2. Methods: AES-256 at rest; TLS 1.2/1.3 in transit; confidential computing
   (SGX/SEV/Nitro Enclaves); envelope encryption with KMS DEK+CMK; key options
   provider-managed/CMK/BYOK/HYOK; rotation; FIPS-validated HSMs.
3. Example: KMS key + S3 SSE-KMS upload; reading requires kms:Decrypt.
```

### 8.4 DDoS attack and mitigation (Q6B)

```text
1. Definition: Distributed Denial of Service - many compromised machines flood a
   target to exhaust bandwidth, connections, or application resources.
2. Layers: volumetric (bandwidth), protocol (SYN floods), application (HTTP floods).
3. Cloud mitigation: edge absorption (AWS Shield/Azure DDoS/Cloudflare),
   CDN + caching, WAF for L7, auto scaling, NLB/Anycast spreading,
   rate limiting, CloudWatch/Sentry alarms, isolation of critical tiers.
4. Provider role: always-on detection, automatic mitigations at edge scale,
   response team (Shield Advanced), cost protection against scaling during attacks.
```

---

## 9. Common exam mistakes

1. Swapping 401/403: 401 = authentication failure, 403 = authorization failure.
2. Saying the provider is responsible for customer data security - the customer always owns data and identity accountability (shared responsibility).
3. Mixing up AF/PF-style details is Unit OS - here: quoting CIA without controls or examples.
4. ALE formula errors: ALE = SLE x ARO; SLE = AV x EF; ROI subtracts the control cost.
5. SG described as stateless (it is stateful); NACL as allow-only (it allows deny rules).
6. Forgetting that an explicit Deny overrides every Allow in IAM evaluation.
7. Envelope encryption: the plaintext DEK is discarded; the CMK never encrypts data directly.
8. Confusing data residency, sovereignty, and localisation.
9. SLA credit numericals: uptime % formula and tier lookup errors; forgetting credits are capped and not business-loss compensation.
10. Composite SLA added instead of multiplied.
11. MTBF/MTTR: availability = MTBF/(MTBF+MTTR), not MTBF/MTTR.
12. Recommending average latency instead of p95/p99.
13. In chargeback, forgetting to divide by total units before multiplying.
14. Troubleshooting answers that skip "mitigate first, root cause later."

---

## 10. Rapid revision

### 10.1 One-line definitions

| Term | Definition |
|---|---|
| Shared responsibility | Provider secures OF the cloud; customer secures IN the cloud |
| AuthN / AuthZ | Verifying identity / determining permitted actions (401 vs 403) |
| AAA | Authentication, Authorization, Accounting/auditing |
| CIA triad | Confidentiality, Integrity, Availability (+ authenticity, non-repudiation, accountability) |
| Non-repudiation | User cannot deny an action (signatures + logs) |
| Zero trust | Never trust, always verify - every request authenticated/authorised/encrypted |
| SLE / ALE | AV x EF / SLE x ARO (annualised loss expectancy) |
| Risk treatment | Mitigate, transfer, avoid, accept |
| Defence in depth | Independent security layers: data -> app -> host -> network -> physical |
| Security group | Stateful instance firewall, allow-only |
| NACL | Stateless subnet firewall, allow+deny, numeric order |
| WAF / DDoS protection | HTTP(S) attack filtering / edge volumetric absorption |
| Zero-trust networking | No location-based trust; micro-segmentation, identity-aware proxies |
| SSDLC / DevSecOps | Secure development lifecycle with security in CI/CD |
| SAST / DAST | Static / dynamic application security testing |
| OWASP Top 10 | Most critical web-app risk categories |
| Secrets manager | Vault for passwords/API keys (never in code) |
| Data remanence | Residual data after deletion; fixed by crypto-shredding |
| Envelope encryption | DEK encrypts data; CMK encrypts the DEK (KMS) |
| CMK / BYOK / HYOK | Customer-managed / bring-your-own / hold-your-own-key |
| DLP | Data loss prevention (Macie, Purview) |
| Data residency / sovereignty / localisation | Physical location / governing laws / keep-in-country requirement |
| CLOUD Act | US law compelling provider data disclosure |
| IAM | Right identities, right access, right resources, right time |
| Role (STS) | Temporary assumable credentials for workloads |
| Least privilege / SoD / PAM | Minimal rights / divided duties / managed privileged access |
| RBAC / ABAC / PBAC | Role / attribute / policy-engine-based access control |
| MFA / TOTP / FIDO2 | Multi-factor / time-based codes / phishing-resistant passkeys |
| SSO / SAML / OIDC | One login to many apps via assertions/ID tokens |
| JWT | header.payload.signature token; validate iss/aud/exp/signature |
| CSA / SLA / AUP / DPA | Agreement parts: terms, levels, acceptable use, data processing |
| Service credit | SLA-miss compensation, capped, sole remedy |
| FinOps | Inform -> optimise -> operate cloud-cost discipline |
| Showback / chargeback | Report costs to teams / actually bill teams |
| Golden signals | Latency, traffic, errors, saturation (SRE) |
| USE / RED | Resource and service monitoring methods |
| Error budget | Allowed unreliability (99.9% SLO = 43.2 min/month) |
| MTBF / MTTR | Mean time between failures / to repair |
| Structured logging | JSON logs with consistent searchable fields |
| Correlation ID | ID passed across services to trace one request |
| Runbook | Documented steps attached to an alert |

### 10.2 Mnemonics

- CIA controls: **C = Encrypt + least privilege; I = Hash + sign + lock; A = Multi-AZ + scale + DR.**
- AuthN factors: **K-H-A** = Know, Have, Are.
- Defence layers: **"Don't Ask Humans, Please"** = Data, Application, Host, network, Physical (inside out).
- IAM entities: **U-G-R-P-F** = User, Group, Role, Policy, Federation.
- CSA checklist: **"Requirements, clauses, exclusions, audits, data, exit, money, teams."**
- Troubleshooting: **"Triage, Dashboards, Correlate, Hypothesise, Mitigate, Verify, Review."**

### 10.3 Quick reference

```text
AuthN/AuthZ : 401 vs 403; MFA + least privilege + SoD
CIA         : encrypt | hash/sign/immutable | multi-AZ/scale/DR
Risk        : SLE = AV x EF; ALE = SLE x ARO; benefit = (ALEbefore - ALEafter) - cost
SG vs NACL  : stateful instance allow-only | stateless subnet allow+deny
KMS         : DEK encrypts data; CMK wraps DEK; deny key = data unreadable
Regions     : SCP denies non-approved regions (DPDP/RBI)
JWT         : header.payload.signature; check iss, aud, exp, signature
SLA         : uptime = (total - down)/total x 100; credits tiered, capped
Chargeback  : total cost / total units x team units
Monitoring  : golden signals; p95/p99; error budget 43.2 min at 99.9%
Availability: MTBF / (MTBF + MTTR)
Alerts      : symptom-based, runbook-linked, 2-of-3 datapoints
Troubleshoot: mitigate first; blameless post-incident review
```

---

## 11. Practice questions

### 11.1 MCQs

1. An authenticated user is denied a forbidden action with HTTP:
   - A) 401
   - B) 403
   - C) 404
   - D) 500

2. "Security OF the cloud" (hardware, hypervisor) belongs to:
   - A) the customer
   - B) the provider
   - C) both equally for SaaS
   - D) the regulator

3. Which control primarily supports INTEGRITY?
   - A) encryption at rest
   - B) digital signatures and hash validation
   - C) auto scaling
   - D) MFA

4. ALE equals:
   - A) AV x ARO
   - B) SLE x ARO
   - C) EF x ARO
   - D) SLE / ARO

5. Which is a stateful instance-level firewall?
   - A) NACL
   - B) security group
   - C) WAF
   - D) IDS

6. A NACL evaluates rules:
   - A) all together
   - B) in numeric order, first match
   - C) randomly
   - D) only outbound

7. Envelope encryption means:
   - A) data encrypted directly with the CMK
   - B) a DEK encrypts data and the CMK encrypts the DEK
   - C) no keys are used
   - D) keys stored in code

8. RBI's payment-data directive requires payment data to be stored:
   - A) anywhere in the EU
   - B) only in India
   - C) only in the US
   - D) encrypted abroad

9. Which authentication method is phishing-resistant?
   - A) SMS OTP
   - B) passwords
   - C) FIDO2/passkeys
   - D) security questions

10. In IAM policy evaluation, an explicit Deny:
    - A) is ignored
    - B) overrides any Allow
    - C) applies only to roles
    - D) applies only in VPC

11. SLA 99.9% with 150 minutes downtime in a 43,200-minute month gives uptime:
    - A) 99.9%
    - B) 99.653%
    - C) 99.35%
    - D) 98.9%

12. Monthly chargeback rate for Rs 6,00,000 across 10,000 vCPU-hours:
    - A) Rs 6
    - B) Rs 60
    - C) Rs 600
    - D) Rs 6,000

13. Availability with MTBF 720 h and MTTR 0.5 h is:
    - A) 99.723%
    - B) 99.93%
    - C) 99.5%
    - D) 100%

14. The four golden signals are:
    - A) CPU, memory, disk, network
    - B) latency, traffic, errors, saturation
    - C) rate, errors, duration, alarms
    - D) logs, metrics, traces, events

15. In troubleshooting, the first action after triage is usually:
    - A) write the post-mortem
    - B) mitigate to restore service
    - C) re-architect
    - D) delete logs

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | AuthZ failure = 403 Forbidden |
| 2 | B | Provider secures OF the cloud |
| 3 | B | Signatures/hashes prove unaltered data |
| 4 | B | ALE = SLE x ARO |
| 5 | B | SG = stateful, instance level |
| 6 | B | NACL rules run in numeric order |
| 7 | B | Envelope encryption definition |
| 8 | B | RBI localisation for payment data |
| 9 | C | FIDO2/passkeys are origin-bound |
| 10 | B | Explicit deny always wins |
| 11 | B | (43200-150)/43200 = 99.653% |
| 12 | B | 6,00,000/10,000 = 60 |
| 13 | B | 720/720.5 = 99.93% |
| 14 | B | Google SRE golden signals |
| 15 | B | Mitigate first, fix later |

---

### 11.2 Short-answer questions

**Q1. Differentiate authentication and authorization (Assignment Q1).**

**Answer:** AuthN verifies identity (who are you?) using knowledge/possession/inherence factors; AuthZ determines permitted actions (what may you do?) via roles/policies/ACLs after AuthN. Failures return 401 vs 403. Example: valid employee (AuthN OK) denied deleting a finance bucket (AuthZ fail).

---

**Q2. Explain the CIA triad with one cloud control per goal.**

**Answer:** Confidentiality: encryption + IAM least privilege + MFA (hospital CMK example). Integrity: hashing, signatures, versioning, immutable logs (bank append-only logs). Availability: multi-AZ, LB, autoscaling, backups, DDoS protection (sale-day site stays online).

---

**Q3. Compute the ALE before and after a control (Section 1.4 numbers).**

**Answer:** SLE = 50,00,000 x 0.4 = 20,00,000; ALE = 5,00,000; after control ARO 0.05 -> ALE 1,00,000; net benefit = (5,00,000 - 1,00,000) - 1,00,000 = Rs 3,00,000/year.

---

**Q4. Differentiate security groups and network ACLs (four points).**

**Answer:** SG: instance level, stateful, allow-only, all rules evaluated. NACL: subnet level, stateless, allow+deny, numeric first-match order.

---

**Q5. What is envelope encryption?**

**Answer:** KMS issues a DEK (plain + CMK-encrypted); data is encrypted locally with the DEK; ciphertext + encrypted DEK are stored and the plaintext DEK discarded; decryption asks KMS to unwrap the DEK under IAM control; disabling the CMK crypto-shreds the data.

---

**Q6. Differentiate data residency, sovereignty, and localisation.**

**Answer:** Residency = physical location of data; sovereignty = data subject to the laws where stored; localisation = legal requirement that certain data stay within national borders (e.g., RBI payment data in India).

---

**Q7. What is a JWT and how is it validated?**

**Answer:** Three Base64URL parts - header (algorithm), payload (claims: iss, sub, aud, exp, roles, amr), signature. The API verifies the signature with the IdP's public keys, checks issuer trust, audience match, and expiry before using role claims.

---

**Q8. Why are SLA credits usually insufficient compensation?**

**Answer:** Credits are tiered percentages of the monthly fee, capped (often 100% of the fee), claimable within a limited window, and explicitly the sole remedy - e.g., Rs 10,000 credit vs Rs 5,00,000/hour business loss - so customers must design redundancy rather than rely on credits.

---

### 11.3 Long-answer questions

**Q1. Explain the shared responsibility model and the CIA triad with cloud controls and examples.**

**Answer:** Section 1.1 (provider OF / customer IN, varying by IaaS/PaaS/SaaS) + Section 1.3 table with the hospital, bank, and e-commerce examples, plus the SHA-256 integrity demo.

---

**Q2. Explain network, host, and application-level security with controls and one code example each.**

**Answer:** Section 2: SG/NACL + WAF/DDoS/zero trust with the SG-pair CLI; hardening + patching + EDR with the Linux commands; SSDLC/OWASP/parameterised queries with the vulnerable-vs-safe SQL snippet; end with the layer-summary table and the bank example.

---

**Q3. Discuss data privacy issues in the cloud, protection techniques (including envelope encryption), and jurisdictional challenges with mitigations.**

**Answer:** Section 3: issues list (remanence, co-mingling, location uncertainty...), encryption table + envelope-encryption steps + KMS/S3 CLI, DLP/masking/WORM, the law table (GDPR/DPDP/RBI/HIPAA/PCI/CLOUD Act), mitigation strategies + SCP JSON + the healthcare analytics case study.

---

**Q4. Explain IAM components, access-control models, and authentication mechanisms in cloud computing.**

**Answer:** Section 4: entities (user/group/role/policy/federation), least privilege + SoD/PAM, DAC/MAC/RBAC/ABAC/PBAC table, the read-only policy JSON + evaluation logic + CLI, the cross-cloud table, the mechanisms table, SSO sequence, JWT validation, Conditional Access, university SSO case.

---

**Q5. Explain the key elements of a Cloud Service Agreement and how you would evaluate one before signing.**

**Answer:** The 13-element table (Section 5.1), the lifecycle, the SLA formula + credit numerical (99.653% -> 10% credit), the provider-SLA comparison lesson (architecture must qualify), and the 8-point evaluation checklist + retail-bank case study.

---

**Q6. Explain cloud business strategies, cost estimation, budgeting, and chargeback with numericals.**

**Answer:** Strategies + FinOps cycle; the three-tier estimate table (~$735.71; reservations save $172/mo); budget CLI + thresholds; optimisation levers; billing/accounting structure; the chargeback numerical (Rs 60/vCPU-h; A/B/C = 3,00,000/1,80,000/1,20,000); the SaaS start-up example.

---

**Q7. Discuss the importance of real-time monitoring in ensuring availability and reliability (exam Q5A).**

**Answer:** Monitoring vs observability + architecture; golden signals/USE/RED; error budgets; MTBF/MTTR numerical (99.723% -> 99.931% by cutting MTTR); health checks + synthetic monitoring; auto scaling + self-healing tie-in; tools table.

---

**Q8. Explain log management and its significance for detecting security threats (exam Q5B).**

**Answer:** Log types and levels; structured JSON + correlation IDs + centralisation + retention/WORM; audit logs for forensics; the Python JSON logging example; CloudWatch Insights query; alerting practices (symptom-based, runbooks, 2-of-3 alarms, Prometheus rule); how failed-login/error patterns reveal attacks.

---

**Q9. How does encryption contribute to cloud security, and which methods are commonly used (exam Q6A)?**

**Answer:** Contributions (confidentiality, integrity support, key-policy access control, crypto-shredding, compliance); methods (AES-256 at rest, TLS 1.2/1.3 in transit, confidential computing in use, envelope encryption, KMS/HSM, CMK/BYOK/HYOK, rotation); the KMS + S3 example.

---

**Q10. What is a DDoS attack and how can cloud providers mitigate its impact (exam Q6B)?**

**Answer:** Definition + three layers (volumetric/protocol/application); mitigation: edge absorption (Shield/Azure DDoS/Cloudflare), CDN caching, WAF, auto scaling, Anycast/NLB spreading, rate limiting, monitoring alarms; provider role (always-on detection, automatic mitigation at scale, cost protection); tie to the availability row of the CIA triad.

---

## 12. Glossary

| Term | Meaning |
|---|---|
| AAA | Authentication, Authorization, Accounting |
| Shared responsibility | Provider secures the platform; customer secures data/identity/config |
| Confidential computing | Data encrypted even during processing (SGX/SEV/Enclaves) |
| Crypto-shredding | Making data unreadable by destroying its encryption key |
| CASB | Cloud access security broker detecting shadow IT |
| SBOM | Software bill of materials for supply-chain transparency |
| CIS benchmark | Hardening baseline for OS configurations |
| EDR | Endpoint detection and response |
| RASP | Runtime application self-protection |
| SSRF | Server-side request forgery (OWASP risk) |
| DPA | Data processing agreement (privacy addendum) |
| SCP | AWS Service Control Policy (organisation guardrail) |
| PIM | Privileged Identity Management (time-bound admin elevation) |
| OIDC | OpenID Connect: identity layer over OAuth 2.0 |
| amr | JWT claim listing authentication methods used |
| Error budget | Tolerable unreliability before freezing releases |
| Golden signals | Latency, traffic, errors, saturation |
| Trace | End-to-end record of one request across services |
| Runbook | Documented response steps linked to alerts |
| Blameless post-mortem | Incident review focused on causes, not people |

---

## 13. Unit 3 checklist

- [ ] Explain the shared responsibility model across IaaS/PaaS/SaaS.
- [ ] Tabulate AuthN vs AuthZ (401 vs 403) and describe the AAA flow.
- [ ] Give the CIA triad with threats, controls, and examples; demo SHA-256 integrity.
- [ ] Compute SLE, ALE, and return on security investment.
- [ ] List the 9 major cloud threats with countermeasures.
- [ ] Compare SG vs NACL; write a least-privilege SG pair.
- [ ] Harden a Linux VM; list OWASP Top 10 and fix SQL injection with parameterised queries.
- [ ] Explain data-privacy issues and protection techniques incl. envelope encryption.
- [ ] Discuss jurisdiction (residency/sovereignty/localisation) with the law table and SCP example.
- [ ] Explain IAM entities, the five access-control models, and policy evaluation logic.
- [ ] Write an IAM policy with conditions; compare IAM across AWS/Azure/GCP.
- [ ] Tabulate authentication mechanisms; explain SSO, JWT validation, Conditional Access.
- [ ] List CSA key elements and the evaluation checklist; compute SLA credits.
- [ ] Explain FinOps, cost estimation (~$735.71 example), budgeting, and chargeback (Rs 60/vCPU-h).
- [ ] Describe monitoring pillars, tools, golden signals, and the MTBF/MTTR numerical.
- [ ] Apply structured logging, alerting best practices, and the 7-step troubleshooting workflow.

---

**Next chapter when you are ready:** Unit 4 - Containerization (VMs to containers, Docker and Kubernetes, orchestration, deployment and scaling, microservices and serverless).
