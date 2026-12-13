# Unit 3: Cloud Security, Monitoring and Cost Management (PPT-based notes)

**Course:** 23CSE3014 - Cloud Foundation and Deployment
**Unit:** III - Cloud Security, Monitoring and Cost Management (8 hours) | **CO3**
**Source:** `Unit III .pptx` (49 slides) ONLY - OCR-reconstructed from the professor's slides.

> **Note:** This version deliberately follows the PPT only. The deck is AWS-flavored (IAM, CloudWatch, SNS, CloudTrail) for the monitoring half, and vendor-neutral theory (CIA triad, infrastructure security, data security, CSAs) for the first half. Slide 13 is an image whose OCR was unreadable; it is marked inline. The professor's own 10 review questions (slide 49) are folded into the practice section.

---

## 0. How to use these notes

1. Sections 1-2 = fundamentals: authentication vs authorization and the full slide-5 comparison table (a guaranteed exam table).
2. Section 3 = the **CIA triad** with the concrete techniques the PPT names (AES, DES, VPN, SHA, MD5, hash H1/H2 check).
3. Sections 4-8 = infrastructure security (host/application/network), data security + jurisdiction, IAM, CSAs, and the cost-management slide.
4. Sections 9-11 = the monitoring block: CloudWatch (metrics, dashboards, logs, alarms, events), SNS, CloudTrail - this is where Q5A/Q5B live.
5. Section 12 lists the professor's 10 authentication questions; Section 15 answers them plus the end-sem CO3 questions.

**End-sem CO3 questions vs PPT coverage (be honest about this in prep):**

| End-sem question | PPT support | Where to build the answer |
|---|---|---|
| Q5A: importance of real-time monitoring | **Covered** | Slides 33-40: Basic vs Detailed monitoring (5 min vs 1 min), dashboards, alarms, events |
| Q5B: log management + security-threat detection | **Covered** | Slides 37-38 (CloudWatch Logs, log groups/streams), slides 46-48 (CloudTrail audit trail), slide 16 (IDS for threat detection) |
| Q6A: encryption contribution + methods | **Covered** | Slide 8 (encryption protects confidentiality: AES, DES, VPN), slide 10 (hash functions SHA/MD5 protect integrity), slide 9 (secret-key illustration) |
| Q6B: DDoS attack + mitigation | **Thin - flagged** | Slide 12 only says DoS/DDoS "render a network unavailable as resources get exhausted" and "proper measures should be taken"; slide 18 adds network-level traffic policy. The PPT does NOT give detailed mitigation techniques (no scrubbing/rate-limiting detail) - answer from slides 12 + 18 and say so. |

---

## 1. What the unit covers (slides 1-2)

Slide 1: course 23CSE3014 - Cloud Foundation & Deployment, Class T.Y. AIEC (SEM-I), **Unit III - Cloud Security, Monitoring and Cost Management**, MIT Art Design and Technology University, MIT School of Computing, Pune, AY 2026-27 SEM-I, Prof. Rupesh Hushangabade.

Slide 2 syllabus (8 hours):

| Block | Topics listed on the slide |
|---|---|
| **Fundamentals** | Authentication and Authorization; CIA (Confidentiality, Integrity, Availability) of security; Trust, Reputation, Risk |
| **Infrastructure Security** | Network level security, Host level security, Application level security |
| **Data security and Storage** | Data privacy and security issues; Jurisdictional issues raised by data location; Identity & Access Management (IAM); Access control (roles and policies); Various authentication mechanisms in cloud computing |
| **Cloud service agreements (CSAs)** | (see slides 28-31) |
| **Commercial and business considerations** | Strategies, budgeting and optimization, cost estimations, billing & accounting |
| **Monitoring and Troubleshooting** | Tools and best practices for monitoring health, performance, event logging, alerting and troubleshooting issues |

> **PPT gap flag:** the syllabus line names **Trust, Reputation, Risk**, but no later slide develops them in this deck (the CIA slides are the closest treatment of risk). Do not over-invest here from the PPT alone.

---

## 2. Authentication and Authorization (slides 3-5)

### 2.1 The one-line picture (slide 4)

Slide 4 is a two-question diagram - memorize it as the fastest definition:

| Question | Process |
|---|---|
| **"Who are you?"** | Authentication |
| **"What permissions do you have?"** | Authorization |

Slide 3 adds the framing: authentication and authorization are used in respect of information security to permit the security of an (automated data) system.

### 2.2 The full comparison table (slide 5) - the highest-value table in the unit

| Authentication | Authorization |
|---|---|
| In authentication, the **identity of users is checked** for providing access to the system | In authorization, the **person's or user's authorities are checked** for accessing resources |
| Users or persons are **verified** | Users or persons are **validated** |
| Done **before** the authorization process | Done **after** the authentication process |
| Needs usually the user's **login details** | Needs the user's **privilege or security levels** |
| Determines whether the person **is a user or not** | Determines **what permission the user has** |
| Transmits information through an **ID Token** | Transmits information through an **Access Token** |
| **OpenID Connect (OIDC)** protocol is generally in charge of the user authentication process | **OAuth 2.0** protocol governs the overall system of the user authorization process |
| Credentials **can be changed in part** by the user as and when required | Permissions **cannot be changed by the user** - granted by the owner of the system, only he/she can change them |
| **Visible** at the user end | **Not visible** at the user end |
| Identified with **username, password, face recognition, retina scan, fingerprints**, etc. | Carried out through **access rights to resources using pre-defined roles** |
| Example: employees must **authenticate through the network before accessing company email** | Example: **after successful authentication**, the system determines what information the employee is allowed to access |

### 2.3 Techniques named on slide 5

| Popular Authentication techniques | Popular Authorization techniques |
|---|---|
| Password-based authentication | Role-Based Access Controls (RBAC) |
| Passwordless authentication | JSON Web Token (JWT) authorization |
| 2FA / MFA (Two-Factor / Multi-Factor Authentication) | SAML authorization |
| Single sign-on (SSO) | OpenID authorization |
| Social authentication | OAuth 2.0 authorization |

Exam tip: pair each side with its protocol (OIDC -> authentication, OAuth 2.0 -> authorization) and its token (ID Token vs Access Token). Those pairs are classic MCQ traps.

---

## 3. The CIA triad (slides 6-13)

### 3.1 Overview (slides 6-7)

When talking about network security, the **CIA triad** is one of the most important models, designed to **guide policies for information security within an organization**. CIA stands for:

1. **C**onfidentiality
2. **I**ntegrity
3. **A**vailability

Slide 7 is the classic triangle diagram (Confidentiality / Integrity / Availability around "Network Security").

### 3.2 Confidentiality (slides 8-9)

- Confidentiality means that **only authorized individuals/systems can view sensitive or classified information**.
- Data sent over the network should **not be accessed by unauthorized individuals**.
- The attacker may try to **capture the data using tools available on the Internet** and gain access to your information.
- Primary defense: **encryption** - even if the attacker gains access to your data, he/she will not be able to decrypt it.
- Encryption standards named on the slide: **AES (Advanced Encryption Standard)** and **DES (Data Encryption Standard)**.
- Second defense: a **VPN tunnel**. VPN = **Virtual Private Network**; it helps data move securely over the network.

Slide 9 illustration: Bob sends the message "Hello Alice!"; encryption turns it into ciphertext (a hex-looking string such as 6B69570...); **Alice holds the secret key** needed to decrypt - i.e., a shared secret-key encryption picture.

### 3.3 Integrity (slides 10-11)

- Integrity = making sure that **data has not been modified**.
- **Corruption of data is a failure to maintain data integrity.**
- Tool: a **hash function**. Two common types: **SHA (Secure Hash Algorithm)** and **MD5 (Message Digest 5)**. **MD5 is a 128-bit hash; SHA is a 160-bit hash.**

The H1/H2 check (slide 10's worked example - reproduce it in the exam):

1. Host A wants to send data to Host B while maintaining integrity.
2. A hash function runs over the data and produces an arbitrary hash value **H1**, which is **attached to the data**.
3. When Host B receives the packet, it runs the **same hash function** over the data, giving hash value **H2**.
4. If **H1 = H2**, the data's integrity has been maintained and the contents were not modified.

Slide 11 illustration: input data -> cryptographic hash function -> a fixed-length digest (hex strings such as DCD 2454 BBEA 7884 751A...), with two different inputs giving different digests.

### 3.4 Availability (slides 12-13)

- Availability means the **network should be readily available to its users** - this applies to systems and to data.
- To ensure availability, the network administrator should:
  - **maintain hardware**,
  - make **regular upgrades**,
  - have a **plan for fail-over**,
  - **prevent bottlenecks** in the network.
- **Attacks such as DoS or DDoS may render a network unavailable as the resources of the network get exhausted.**
- The impact may be significant for companies and users who rely on the network as a business tool - thus **proper measures should be taken to prevent such attacks**.

[slide 13: OCR unclear - image not readable; it follows the DoS/DDoS discussion, so treat slides 12 as the content source for this block]

**CIA summary table (build this from slides 8/10/12):**

| Property | Question it answers | Techniques on the slides | Threat named |
|---|---|---|---|
| Confidentiality | Who can VIEW the data? | Encryption: AES, DES; VPN tunnel | Attacker capturing data with Internet tools |
| Integrity | Was data MODIFIED? | Hash functions: SHA (160-bit), MD5 (128-bit); H1 = H2 check | Data corruption / modification |
| Availability | Is the network UP? | Hardware maintenance, upgrades, fail-over plan, bottleneck prevention | DoS / DDoS exhausting resources |

---

## 4. Cloud infrastructure security (slides 14-18)

### 4.1 The framework (slide 14)

**Cloud infrastructure security** is a framework for **safeguarding cloud resources against internal and external threats**. It protects computing environments, applications, and sensitive data from unauthorized access by **centralizing authentication** and **limiting authorized users' access to resources**.

Three protection levels named on slide 14:

1. **Host Level Protection**
2. **Application Level Protection**
3. **Network Level Protection**

### 4.2 Host level protection (slides 15-16)

Slide 15 (banner slide): minimize risk with **fine-grained network segmentation** - you can scale the setup and assure consistent protection across the organization.

Slide 16 - key practices for cloud host security (learn all five):

| Practice | What the slide says |
|---|---|
| **Host hardening** | Turn off unused services, close default ports, remove unnecessary software to reduce possible entry points for attackers |
| **Patch management** | Install regular security updates and software fixes for the OS and apps to stop hackers from using known flaws |
| **Access controls** | Require multi-factor authentication (MFA), use strong SSH keys instead of simple passwords, limit user permissions |
| **Intrusion Detection Systems (IDS)** | Run monitoring tools to watch host activities and spot strange behaviors or signs of a break-in |
| **Antivirus and endpoint protection** | Install advanced security software to scan, block, and remove malicious files or ransomware on the virtual server |

### 4.3 Application level protection (slide 17)

Protect against **web-based attacks targeted at your applications**.

### 4.4 Network level protection (slide 18)

Protect against **malicious activity by enforcing security policy of traffic flowing in and out of your virtual networks**.

---

## 5. Data security and storage (slides 19-20)

### 5.1 Data privacy vs data security (slide 19)

| Data privacy (information privacy) | Data security |
|---|---|
| Revolves around the **proper handling, processing, storage, and usage of personal information** | Focused on **protecting personal data from unauthorized third-party access, malicious attacks, and exploitation** |
| All about the **rights of individuals** concerning their personal information | Set up to protect personal data using **different methods and techniques to ensure data privacy** |

Read the arrow direction carefully: security is the toolkit that DELIVERS privacy.

### 5.2 Jurisdictional issues raised by data location (slide 20)

- Jurisdictional issues are mostly related to the **location of data and the specific laws that apply in that location**.
- Cloud service providers locate their datacenters **to reduce their operational costs**.
- The placement of datacenters is influenced by the desire to **optimally serve customers on a global scale**.

Consequence to state in answers: your data may physically sit in a country whose laws differ from yours - the provider's cost/site optimization decides the law that governs your data.

---

## 6. Identity and Access Management - IAM (slides 21-27)

### 6.1 IAM introduction (slides 22-23)

Slide 22:

- Manage **IAM users/groups and their access**.
- Users must be **created with proper permissions**.
- **Policies are written in JSON** (JavaScript Object Notation).
- **Root account should never be used (and shared).**

Slide 23:

- Root in AWS is the same as **root in Windows/Linux**.
- **Password policies**.
- **Manage access keys**.
- **Fine-grained control** of users, groups, roles, and permissions to resources.
- IAM has a **global view** (service is global, not per-region).
- **MFA (Multi-Factor Authentication)** can be set up.
- IAM has predefined **"managed policies"**.

### 6.2 IAM federation (slide 24)

- Big enterprises usually **integrate their own repository of users with IAM**.
- This way, one can **log in to AWS using their company credentials**.
- **Identity Federation uses the SAML standard** (e.g., Active Directory).

### 6.3 Policies (slide 25)

**Policies (JSON documents) define what each of the above - users, groups, roles - can and cannot do.**

### 6.4 IAM features (slide 26)

| Feature | Meaning |
|---|---|
| Shared access to your AWS account | Grant others access without sharing your own credentials |
| Granular permissions | Control down to fine-grained actions/resources |
| Multi-factor authentication (MFA) | Extra verification factor for accounts |
| Free to use | IAM carries no charge |

### 6.5 IAM brain dump (slide 27) - the best-practice list to quote verbatim

1. **Never use ROOT IAM credentials.**
2. **One IAM user per PHYSICAL PERSON.**
3. **One IAM role per application.**
4. IAM credentials should **NEVER BE SHARED**.
5. Never use the root account **except for initial setup**.
6. **Never write IAM credentials in code.**

---

## 7. Cloud service agreements - CSAs (slides 28-31)

### 7.1 Why CSAs matter (slide 28)

Slide 28 titles the topic **"Cloud Service Level Agreements"** - a cloud service agreement (CSA) is also called a cloud **service level agreement (SLA)**: the contract between the customer and the cloud service provider.

Cloud service agreements matter because they are **at the front line of protecting the privacy and security of personal data**.

### 7.2 Consumer protection (slide 29)

- Many organizations use cloud services to **store personal data**. The people to whom this personal data pertains are **often not direct parties to these contracts**.
- These people supply their data to an organization and have **no involvement in the agreements** that the organization makes with cloud service providers.
- Even so, the privacy and security of their personal data is **only as strong as that provided by the cloud service provider**.
- If an organization has an **inadequate CSA** with a provider, then **customer data will not be sufficiently protected**.

### 7.3 Lawsuits and regulatory sanctions (slide 30)

- The **negligence and other wrongdoing of cloud service providers** can lead to **violations of law and data breaches**.
- An organization will be **liable for the failings of its cloud service providers**.
- Thus, adequate CSAs are essential for: protecting personal data, complying with privacy and security laws, and following regulatory obligations.

### 7.4 Problems with CSAs (slide 31)

Unfortunately, many CSAs are not adequate. The three common problems on the slide:

1. **Lack of knowledge** - organizations do not know what to demand from the agreement.
2. **Lack of bargaining power** - little leverage to negotiate terms with the provider.
3. **Lack of internal coordination** - teams inside the organization do not align on requirements.

(Slide 31 also carries a "link for reference" pointer - not exam content.)

---

## 8. Strategies, budgeting, optimization, cost estimation, billing & accounting (slide 32)

- The cloud lets you **trade fixed expenses (such as data centers and physical servers) for variable expenses**, and **pay for IT only as you consume it**.
- Because of **economies of scale**, the variable expenses are **much lower than what you would pay to do it yourself**.
- Whether you were **born in the cloud** or are just starting your **migration journey**, AWS has a set of solutions to help you **manage and optimize your spend**.

Key terms for the exam: fixed expense -> variable expense trade; pay-as-you-consume; economies of scale; born-in-the-cloud vs migration.

---

## 9. Monitoring and troubleshooting - CloudWatch (slides 33-40)

Slide 33 is the syllabus restatement: **tools and best practices for monitoring health, performance, event logging, alerting and troubleshooting issues.** The AWS answer to every part of that line is CloudWatch + SNS + CloudTrail.

### 9.1 CloudWatch monitoring intervals (slide 34)

| Mode | Interval | Notes |
|---|---|---|
| **Basic monitoring** | EC2 instance metrics every **5 minutes** | Default |
| **Detailed monitoring** | Data/metrics every **1 minute** | For a cost |
| Free tier allowance | **10 detailed monitoring metrics** | AWS Free Tier |

### 9.2 CloudWatch custom metrics (slide 35)

- Possibility to **define and send your own custom metrics** to CloudWatch.
- Use **dimensions (attributes)** to segment metrics, e.g. `Instance.id`, `Environment.name`.
- Use the **API call `PutMetricData`**.

```text
PutMetricData  (CloudWatch API)
  - sends your custom metric
  - dimensions segment it, e.g. Instance.id, Environment.name
```

### 9.3 CloudWatch dashboards (slide 36)

- Great way to set up dashboards for **quick access to key metrics**.
- Dashboards are **global**.
- Dashboards can include **graphs from different regions**.
- You can change the **time zone & time range** of the dashboards.
- You can set up **automatic refresh: 10s, 1m, 2m, 5m, 15m**.

### 9.4 CloudWatch logs (slide 37)

- Applications can send logs to CloudWatch **using the SDK**.
- CloudWatch can collect logs from:

| Source | What it is |
|---|---|
| **VPC Flow Logs** | VPC-specific logs |
| **CloudTrail** | (API-call audit logs - Section 11) |
| **CloudWatch log agents** | For example on EC2 machines |
| **AWS Lambda** | Collection from function logs |

### 9.5 Log streams and log groups (slide 38)

Logs storage architecture:

- **Log group**: arbitrary name, **usually representing an application**.
- **Log stream**: instances within the application / log files / containers. **A stream must exist in only one log group.**

### 9.6 AWS CloudWatch alarms (slide 39)

- Alarms are used to **trigger notifications for any metric**.
- Alarms can go to: **SNS notifications, Auto Scaling, EC2 Actions**.
- **Alarm states** (learn all three):

| State | Meaning (slide wording) |
|---|---|
| **OK** | The metric or expression is **within** the defined threshold |
| **INSUFFICIENT_DATA** | The alarm has just started, the metric is not available, or not enough data is available for the metric to determine the alarm state |
| **ALARM** | The metric or expression is **outside** of the defined threshold |

### 9.7 AWS CloudWatch events (slide 40)

- Pattern: **Source + Rule => Target**.
- **Schedule:** cron jobs.
- **Event pattern:** event rules to react to a service doing something - e.g., **trigger a resource on S3 bucket/object event**.
- Triggers to **Lambda functions, SQS/SNS**, etc.
- CloudWatch Events creates a **small JSON document** to give information about the change.

---

## 10. Amazon SNS - alerting fan-out (slides 41-45)

### 10.1 The problem SNS solves (slides 41-42)

"What if you want to send **one message to many receivers**?"

- Slide 41 (**direct integration**): the producer must wire itself to every receiver separately - Email notification, Fraud Service, Buying Service, Shipping Service, SQS Queue.
- Slide 42 (**pub/sub**): an **SNS Topic** sits in the middle; producer publishes once, all subscribers receive.

### 10.2 AWS SNS facts (slide 43)

- The **"event producer" only sends messages to one SNS topic**.
- As many **"event receivers" (subscriptions)** as we want can listen to the SNS topic notifications.
- **Each subscriber to the topic will get all the messages.**
- **Up to 10,000,000 subscriptions per topic.**
- **100,000 topics limit.**
- Subscribers can be: **SQS, HTTP/HTTPS, Lambda, Email, SMS messages, Mobile Notifications**.

### 10.3 SNS integration (slide 44)

Some services can **send data directly to SNS** for notifications:

- **CloudWatch** (for alarms),
- **Auto Scaling Groups** notifications,
- **Amazon S3** (on bucket events),
- **CloudFormation** (upon state changes => failed to build, etc).

### 10.4 AWS SNS publish (slide 45)

Two publish styles (write both as step lists):

```text
Topic Publish (within your AWS account - using the SDK):
  1. Create a topic
  2. Create a subscription (or many)
  3. Publish to the topic

Direct Publish (for mobile apps SDK):
  1. Create a platform application
  2. Create a platform endpoint
  3. Publish to the platform endpoint
```

---

## 11. AWS CloudTrail - who did what (slides 46-48)

### 11.1 What CloudTrail is (slide 46)

- AWS **CloudTrail is a web service that records AWS API calls** for your account and **delivers log files to you**.
- Recorded information includes: **identity of the API caller, time of the API call, source IP address of the API caller, request parameters, and response elements** returned by the AWS service.
- We can view **Event history only for the last 90 days**; for more, we need to **create a trail**.

### 11.2 Using CloudTrail (slide 47)

1. **View event history** for your AWS account - view and search the **last 90 days** of events in the CloudTrail console or using the **AWS CLI**.
2. **Download events** - download a **CSV or JSON file** containing up to the past 90 days of CloudTrail events.
3. **Create a trail** - a trail enables CloudTrail to **deliver log files to your Amazon S3 bucket**. By default, a trail created in the console **applies to all regions**: it logs events from all regions in the AWS partition and delivers the log files to the S3 bucket you specify.

### 11.3 CloudTrail operational steps (slide 48)

1. **Create and subscribe to an Amazon SNS topic** - to receive notifications about log file delivery to your bucket; SNS can notify in multiple ways, including programmatically with Amazon SQS. Note: for notifications about log file deliveries from **all regions, specify only one SNS topic** for your trail.
2. **View your log files** - use **Amazon S3** to retrieve log files.
3. **Manage user permissions** - use **IAM** to manage which users can create/configure/delete trails, start/stop logging, and access buckets that have log files.

**CloudTrail vs CloudWatch Logs one-liner (safe synthesis from slides 37 + 46):** CloudTrail records **API calls** (who did what, from where, when); CloudWatch Logs collects **operational/application logs** (VPC Flow, agents, Lambda). Both feed the monitoring story of Q5B.

---

## 12. The professor's own questions (slide 49)

The deck closes with 10 review questions, all on authentication:

1. Define authentication in the context of computer security.
2. Explain the difference between authentication and authorization.
3. What are the three main factors commonly used for multi-factor authentication?
4. Discuss the significance of strong password policies in authentication.
5. Explain the concept of biometric authentication and provide examples.
6. What is Single Sign-On (SSO), and how does it enhance user authentication?
7. Discuss the challenges and considerations in implementing two-factor authentication.
8. How does token-based authentication work, and what are its advantages?
9. Explain the concept of federated authentication and its benefits.
10. Discuss common threats and vulnerabilities related to authentication mechanisms.

Q1, Q2, and Q9 are answered fully by slides 5 and 24 (Sections 2 and 6.2). Q3-Q8, Q10 need the authentication-technique list from slide 5 (password-based, passwordless, 2FA/MFA, SSO, social) expanded with standard textbook detail - the PPT names the techniques but does not define each one.

---

## 13. Common exam mistakes (Unit 3, PPT scope)

1. Swapping the protocols: OIDC = **authentication**, OAuth 2.0 = **authorization** (slide 5). Reversing them is the classic trap.
2. Swapping the tokens: authentication uses an **ID Token**, authorization an **Access Token**.
3. Saying authorization comes first - the slide is explicit: authentication is done **before** authorization.
4. Mixing verify/validate: authentication = users are **verified**; authorization = users are **validated**.
5. Wrong hash sizes: **MD5 = 128-bit, SHA = 160-bit** per slide 10 - not the other way.
6. Treating hashing as encryption: hashing (SHA/MD5) protects **integrity**; encryption (AES/DES) protects **confidentiality**. Do not cross-label them.
7. Forgetting the H1/H2 story: hash of sender (H1) attached to data, receiver recomputes H2, **H1 = H2 proves integrity**.
8. Writing "DDoS" when the slide says both **DoS or DDoS** - and forgetting they attack **availability** by exhausting resources.
9. Listing only three host practices - slide 16 has **five**: hardening, patching, access controls, IDS, antivirus/endpoint protection.
10. Saying IDS *prevents* intrusions - the slide says IDS **watches host activities and spots strange behaviors** (detection, not prevention).
11. Forgetting IAM policies are **JSON documents** (slides 22 and 25).
12. Missing the SAML link: identity federation uses the **SAML standard** (slide 24) - not OAuth.
13. Omitting an IAM brain-dump rule (slide 27 has six, including "never write IAM credentials in code").
14. Getting monitoring intervals wrong: basic = **5 minutes**, detailed = **1 minute** (and 10 detailed metrics free).
15. Missing an alarm state: OK, **INSUFFICIENT_DATA**, ALARM - students usually drop the middle one.
16. Confusing log group and log stream: group = application-level name; stream = instance/log file/container **inside one group**.
17. Wrong SNS numbers: **10,000,000 subscriptions per topic**, **100,000 topics** - and each subscriber gets **all** messages.
18. Saying CloudTrail keeps events forever: event history is **90 days**; beyond that you need a **trail** to S3.
19. Forgetting the CSA problem list (knowledge, bargaining power, internal coordination) or inventing extra items not on slide 31.
20. Ignoring the flagged gaps: DDoS mitigation detail and Trust/Reputation/Risk are barely developed in this PPT - do not pad answers with material the slides never taught.

---

## 14. Rapid revision

### 14.1 One-line definitions (PPT scope)

| Term | One-line definition |
|---|---|
| Authentication | Checking the identity of users (who are you?) before granting access; verified via login details; ID Token; OIDC |
| Authorization | Checking what authorities/permissions a user has (what can you do?); validated via pre-defined roles; Access Token; OAuth 2.0 |
| 2FA / MFA | Two-factor / multi-factor authentication - additional verification factors beyond the password |
| SSO | Single sign-on - one authentication grants access across systems |
| RBAC | Role-Based Access Control - authorization through pre-defined roles |
| JWT | JSON Web Token - authorization token format |
| SAML | Standard used for identity federation (e.g., Active Directory -> AWS) |
| CIA triad | Model guiding information-security policies: Confidentiality, Integrity, Availability |
| Confidentiality | Only authorized individuals/systems can view sensitive information; encryption (AES, DES) + VPN |
| Integrity | Data has not been modified; hash functions SHA (160-bit) / MD5 (128-bit); H1 = H2 |
| Availability | Network readily available; maintain hardware, upgrade, fail-over plan, prevent bottlenecks; DoS/DDoS are the threats |
| VPN | Virtual Private Network - moves data securely over the network |
| IDS | Intrusion Detection System - watches host activity and spots strange behavior or break-in signs |
| Host hardening | Turn off unused services, close default ports, remove unnecessary software |
| Patch management | Regular security updates/fixes for OS and apps to close known flaws |
| Data privacy | Proper handling, processing, storage, usage of personal information; rights of individuals |
| Data security | Protecting personal data from unauthorized third-party access, malicious attacks, exploitation |
| Jurisdictional issue | Data location decides which specific laws apply; datacenters placed for cost and global service |
| IAM | Manage users/groups and their access; policies in JSON; global service; MFA-capable; free |
| IAM policy | JSON document defining what a user/group/role can and cannot do |
| IAM federation | Integrating the enterprise user repository so staff log in with company credentials (SAML) |
| Root account | Cloud superuser - never use (except initial setup), never share |
| CSA | Cloud service agreement - front line of protecting privacy and security of personal data |
| Fixed vs variable expense | Cloud trades fixed datacenter costs for pay-as-you-consume variable costs; cheaper via economies of scale |
| CloudWatch | AWS monitoring service: metrics, dashboards, logs, alarms, events |
| Basic vs detailed monitoring | EC2 metrics every 5 minutes (basic) vs every 1 minute (detailed, paid; 10 metrics free) |
| Custom metric | User-defined metric sent via the PutMetricData API; segmented with dimensions (Instance.id, Environment.name) |
| Dashboard | Global CloudWatch page of key-metric graphs; cross-region; refresh 10s/1m/2m/5m/15m |
| Log group / log stream | Group = application-level name; stream = instance/log file/container within one group |
| Alarm | Notification trigger on any metric; states OK / INSUFFICIENT_DATA / ALARM; routes to SNS, Auto Scaling, EC2 Actions |
| CloudWatch Events | Source + Rule => Target; cron schedules or event patterns; emits a small JSON document |
| SNS | Pub/sub messaging: one producer topic, many subscribers (SQS, HTTP/HTTPS, Lambda, Email, SMS, mobile); 10,000,000 subs/topic, 100,000 topics |
| CloudTrail | Web service recording AWS API calls (caller identity, time, source IP, request parameters, response elements); 90-day event history; trails deliver logs to S3 |
| Trail | CloudTrail config delivering log files (all regions by default) to your S3 bucket |

### 14.2 Mnemonics

- **CIA:** **C**onfidentiality (crypto: AES/DES/VPN), **I**ntegrity (hash: SHA/MD5, H1=H2), **A**vailability (uptime: maintenance, fail-over; enemy: DoS/DDoS).
- **AuthN vs AuthZ:** "AuthenticatioN = ideNtity; AuthorizatioN = permissioNs."
- Host security five: **"Hard Patch Access Inspect Anti-malware"** (hardening, patching, access controls, IDS, antivirus).
- CSA problems: **K-B-C** - Knowledge, Bargaining power, Coordination.
- Alarm states: **O-I-A** - OK, INSUFFICIENT_DATA, ALARM.
- CloudWatch log sources: **V-C-A-L** - VPC Flow, CloudTrail, Agents, Lambda.
- SNS subscribers: **"SQS, HTTP(S), Lambda, Email, SMS, Mobile push"** - six kinds.
- IAM brain dump: **"No root, no sharing, no credentials in code; one person = one user; one app = one role."**

### 14.3 Quick-reference block

```text
CIA triad
  Confidentiality -> AES, DES encryption; VPN tunnel
  Integrity       -> SHA (160-bit), MD5 (128-bit); sender hash H1 vs receiver hash H2
  Availability    -> maintain hardware, upgrades, fail-over, no bottlenecks; DoS/DDoS exhaust resources

Infrastructure security levels (slide 14)
  Host        -> hardening, patching, MFA + SSH keys, IDS, antivirus/endpoint
  Application -> protect against web-based attacks
  Network     -> enforce security policy on traffic in/out of virtual networks

IAM (AWS)
  Users/Groups/Roles + JSON policies; global; MFA; free
  Federation via SAML (Active Directory)
  Never: root for daily work, shared credentials, credentials in code

CloudWatch
  Basic = 5 min | Detailed = 1 min (10 metrics free)
  Custom metric: API PutMetricData, dimensions = Instance.id, Environment.name
  Alarm states: OK / INSUFFICIENT_DATA / ALARM -> SNS, Auto Scaling, EC2 Actions
  Events: Source + Rule => Target (cron | event pattern) -> JSON doc -> Lambda/SQS/SNS

SNS
  Topic Publish: create topic -> create subscription(s) -> publish
  Direct Publish (mobile): platform application -> platform endpoint -> publish
  Limits: 10,000,000 subscriptions/topic; 100,000 topics

CloudTrail
  Records AWS API calls: caller identity, time, source IP, request params, response elements
  Event history = 90 days (console/CLI, CSV/JSON download)
  Trail -> S3 bucket, all regions by default; SNS topic for delivery notifications; IAM controls access
```

---

## 15. Practice questions

### 15.1 MCQs

1. Which question corresponds to authentication (slide 4)?
   - A) What permissions do you have?
   - B) Who are you?
   - C) What do you know?
   - D) Where are you from?

2. Which protocol "governs the overall system of user authorization" (slide 5)?
   - A) OpenID Connect
   - B) SAML
   - C) OAuth 2.0
   - D) JWT

3. Authentication transmits information through a:
   - A) Access Token
   - B) ID Token
   - C) Session cookie
   - D) Digital certificate

4. Per slide 10, MD5 and SHA hash lengths are:
   - A) MD5 160-bit, SHA 128-bit
   - B) MD5 128-bit, SHA 160-bit
   - C) both 128-bit
   - D) both 256-bit

5. Encryption standards named for confidentiality (slide 8):
   - A) SHA and MD5
   - B) AES and DES
   - C) RSA and ECC
   - D) TLS and SSL

6. VPN stands for:
   - A) Virtual Protected Network
   - B) Virtual Private Network
   - C) Verified Private Node
   - D) Virtual Public Network

7. Data integrity is maintained when (slide 10):
   - A) H1 > H2
   - B) H1 < H2
   - C) H1 = H2
   - D) H1 xor H2 = 1

8. DoS and DDoS attacks primarily threaten which CIA property (slide 12)?
   - A) Confidentiality
   - B) Integrity
   - C) Availability
   - D) Authenticity

9. IAM policies are written in (slide 22):
   - A) XML
   - B) YAML
   - C) JSON
   - D) CSV

10. Identity Federation with a corporate user repository uses the standard (slide 24):
    - A) OAuth 2.0
    - B) SAML
    - C) Kerberos
    - D) RADIUS

11. Detailed monitoring in CloudWatch provides metrics every (slide 34):
    - A) 1 minute
    - B) 5 minutes
    - C) 15 minutes
    - D) 1 hour

12. An alarm is in which state when the metric is OUTSIDE the defined threshold (slide 39)?
    - A) OK
    - B) INSUFFICIENT_DATA
    - C) ALARM
    - D) PENDING

13. Maximum subscriptions per SNS topic (slide 43):
    - A) 10,000
    - B) 100,000
    - C) 1,000,000
    - D) 10,000,000

14. CloudTrail Event history can be viewed for the last (slide 46):
    - A) 30 days
    - B) 60 days
    - C) 90 days
    - D) 365 days

15. A log stream must exist in (slide 38):
    - A) every log group
    - B) only one log group
    - C) at least two log groups
    - D) no log group

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Slide 4: "Who are you?" = Authentication |
| 2 | C | Slide 5: OAuth 2.0 governs authorization |
| 3 | B | Slide 5: authentication -> ID Token |
| 4 | B | Slide 10: MD5 = 128-bit, SHA = 160-bit |
| 5 | B | Slide 8: AES and DES encryption standards |
| 6 | B | Slide 8: Virtual Private Network |
| 7 | C | Slide 10: H1 = H2 means integrity maintained |
| 8 | C | Slide 12: resources exhausted -> network unavailable |
| 9 | C | Slide 22: policies in JSON |
| 10 | B | Slide 24: SAML standard (Active Directory) |
| 11 | A | Slide 34: detailed = every 1 minute |
| 12 | C | Slide 39: outside threshold = ALARM |
| 13 | D | Slide 43: up to 10,000,000 subscriptions per topic |
| 14 | C | Slide 46: only last 90 days |
| 15 | B | Slide 38: a stream must exist in only one log group |

### 15.2 Short-answer questions (with answers)

**S1. Define authentication and authorization in one line each (slide 4-5).**
Answer: Authentication checks **who the user is** (identity verified with login details, done first, ID Token, OIDC). Authorization checks **what the user is allowed to do** (permissions validated against pre-defined roles, done after authentication, Access Token, OAuth 2.0).

**S2. What is MFA and where does the PPT mention it? (slides 16, 23, 26)**
Answer: Multi-Factor Authentication - additional verification factors beyond the password. The PPT lists it as a host-level access control (require MFA), as an IAM capability that can be set up, and as an IAM feature.

**S3. How do encryption and hashing differ in the CIA triad? (slides 8, 10)**
Answer: Encryption (AES/DES, plus VPN tunnels) protects **confidentiality** - unauthorized viewers cannot decrypt captured data. Hashing (SHA/MD5) protects **integrity** - the receiver recomputes the hash and compares H1 = H2 to detect modification. Encryption is reversible with a key; a hash is a fixed-length digest used only for comparison.

**S4. Explain the H1/H2 integrity check (slide 10).**
Answer: Host A runs a hash function over the data producing H1 and attaches it. Host B runs the same function on receipt, producing H2. If H1 = H2, the data was not modified in transit; corruption would make H1 differ from H2.

**S5. What are jurisdictional issues raised by data location? (slide 20)**
Answer: Jurisdictional issues relate to **where data physically resides and which specific laws apply there**. Providers place datacenters to reduce operational costs and serve global customers, so a tenant's data may fall under another jurisdiction's laws.

**S6. What is IAM federation? (slide 24)**
Answer: Big enterprises integrate their own repository of users with IAM so employees can **log in to AWS using company credentials**; identity federation uses the **SAML standard** (e.g., Active Directory).

**S7. Distinguish a log group from a log stream (slide 38).**
Answer: A **log group** has an arbitrary name, usually representing an application. A **log stream** represents instances within the application / log files / containers, and **must exist in only one log group**.

**S8. What does CloudTrail record and for how long can you view Event history? (slide 46)**
Answer: CloudTrail records **AWS API calls**: identity of the API caller, time of the call, source IP address, request parameters, and response elements returned by the service. Event history is viewable for the **last 90 days**; beyond that, create a **trail** delivering logs to S3.

### 15.3 Long-answer questions (with answer pointers)

**L1 (End-sem Q5A). Discuss the importance of real-time monitoring of cloud resources. (slides 33-40)**

Answer framework:
1. Why it matters: monitoring health, performance, event logging, alerting, and troubleshooting (slide 33) - problems must be seen before users feel them; alarms convert metric breaches into notifications and actions (slide 39).
2. Intervals: basic monitoring = 5-minute EC2 metrics; detailed = 1-minute data for a cost; Free Tier allows 10 detailed metrics (slide 34) - finer granularity = faster detection.
3. Custom metrics + dimensions (`Instance.id`, `Environment.name`) via `PutMetricData` let you watch what matters for YOUR app (slide 35).
4. Dashboards give quick access to key metrics: global, cross-region graphs, adjustable time zone/range, auto-refresh 10s-15m (slide 36).
5. Alarms trigger on any metric; states OK / INSUFFICIENT_DATA / ALARM; route to SNS notifications, Auto Scaling, EC2 Actions - i.e., monitoring drives automated response (slide 39).
6. Events: Source + Rule => Target with cron schedules or event patterns (e.g., react to S3 bucket events), emitting a small JSON document to Lambda/SQS/SNS - event-driven operations (slide 40).
7. Close: real-time monitoring shortens detection and repair time and underpins alerting (SNS, Section 10) and audit (CloudTrail, Section 11).

**L2 (End-sem Q5B). Explain log management in the cloud and its role in detecting security threats. (slides 37-38, 46-48, 16)**

Answer framework:
1. Log collection: applications send logs to CloudWatch via the SDK; sources = VPC Flow Logs (VPC-specific), CloudTrail, CloudWatch log agents (e.g., on EC2), AWS Lambda function logs (slide 37).
2. Storage architecture: log group = application-level name; log stream = instance/log file/container within one group (slide 38) - organize logs so they can be searched.
3. Audit logging: CloudTrail records AWS API calls with caller identity, time, source IP, request parameters, response elements (slide 46) - the "who did what" record.
4. Retention and delivery: 90-day event history in console/CLI, CSV/JSON download, trails deliver all-region logs to S3 with SNS delivery notifications and IAM-controlled permissions (slides 47-48).
5. Threat detection link: IDS watches host activities for strange behavior/break-in signs (slide 16); VPC Flow Logs + CloudTrail expose suspicious traffic and API misuse; logs are the evidence base for diagnosing breaches.
6. Close: log management = collect -> organize (groups/streams) -> retain (90 days/trail) -> review/alert (alarms + SNS).

**L3 (End-sem Q6A). Explain the contribution of encryption to data security and the methods used. (slides 8-11)**

Answer framework:
1. Contribution: encryption is the primary way to achieve **confidentiality** - even if an attacker captures data using Internet tools, he/she cannot decrypt it (slide 8).
2. Methods: encryption standards **AES (Advanced Encryption Standard)** and **DES (Data Encryption Standard)**; **VPN tunnels** move data securely over the network (slide 8).
3. Secret-key picture: Bob encrypts "Hello Alice!" into ciphertext; only Alice, holding the secret key, decrypts (slide 9).
4. Companion control: hashing protects integrity - SHA (160-bit) and MD5 (128-bit); H1 = H2 check between sender and receiver (slide 10) - encryption hides data, hashing proves it was unchanged.
5. Close: together they implement the C and I of CIA; availability is separate (maintenance/fail-over, slide 12).

**L4 (End-sem Q6B). What is a DDoS attack and how can it be mitigated? (slides 12, 18 - THIN coverage, say so)**

Honesty note first: the PPT covers DDoS only as an availability threat; it does not teach detailed mitigation techniques. Build the answer like this:
1. Definition from the slide: attacks such as **DoS or DDoS** may **render a network unavailable as the resources of the network get exhausted** (slide 12); DDoS = distributed form (many sources - standard expansion, not slide text).
2. Impact: significant for companies and users who rely on the network as a business tool (slide 12).
3. Mitigation anchors actually in the PPT: "proper measures should be taken to prevent such attacks" (slide 12); **network-level protection** enforces security policy on traffic flowing in and out of virtual networks (slide 18); **fine-grained network segmentation** minimizes risk at host level (slide 15); availability practices - hardware maintenance, upgrades, fail-over plans, preventing bottlenecks (slide 12).
4. Then state plainly: detailed DDoS mitigation (traffic scrubbing, rate limiting, CDN absorption) is beyond this deck's slides.

**L5. Differentiate authentication and authorization in full. (slide 5)**
Answer pointer: give the 11-row table of Section 2.2 (verify vs validate, before vs after, login details vs privileges, ID Token vs Access Token, OIDC vs OAuth 2.0, changeable vs owner-granted, visible vs invisible, identifiers vs roles) plus the two examples (company email authentication; post-authentication access determination) and the technique lists of Section 2.3.

**L6. Explain the CIA triad with techniques and threats for each property. (slides 6-13)**
Answer pointer: definition (model guiding information-security policies, slide 6); then the three-row summary table of Section 3 (view/modify/up questions; AES-DES-VPN, SHA-MD5 H1/H2, maintenance-fail-over-bottlenecks; capture attacks, corruption, DoS/DDoS); work the H1/H2 example explicitly.

**L7. Describe IAM concepts, access-control roles and policies, and best practices. (slides 21-27)**
Answer pointer: IAM manages users/groups and their access; users created with proper permissions; policies are JSON documents defining what each principal can and cannot do (slides 22, 25); fine-grained control of users, groups, roles, permissions; global view; MFA; managed policies; password policies and access keys (slide 23); federation via SAML with corporate credentials (slide 24); features - shared access, granular permissions, MFA, free (slide 26); the six brain-dump rules (slide 27).

**L8. Why do CSAs matter, and what problems do they face? (slides 28-31)**
Answer pointer: CSAs are the front line of protecting personal-data privacy/security (slide 28); consumer protection - data subjects are not parties to the contract, yet their protection is only as strong as the provider's, and an inadequate CSA leaves customer data insufficiently protected (slide 29); lawsuits and regulatory sanctions - provider negligence causes violations and breaches, and the organization is liable for its provider's failings; adequate CSAs support legal compliance (slide 30); three problems - lack of knowledge, lack of bargaining power, lack of internal coordination (slide 31).

---

## 16. Glossary (PPT scope)

| Term | Meaning |
|---|---|
| Authentication | Verifying a user's identity ("who are you?"); login details; ID Token; OIDC |
| Authorization | Validating a user's permissions ("what can you do?"); pre-defined roles; Access Token; OAuth 2.0 |
| ID Token / Access Token | Token types used by authentication / authorization respectively (slide 5) |
| OIDC | OpenID Connect - protocol generally in charge of user authentication |
| OAuth 2.0 | Protocol governing the user authorization process |
| RBAC | Role-Based Access Controls - authorization via pre-defined roles |
| JWT | JSON Web Token - authorization technique |
| SAML | Standard behind identity federation (Active Directory -> cloud login) |
| SSO | Single sign-on - authenticate once, access multiple systems |
| 2FA / MFA | Two-factor / multi-factor authentication |
| Biometric authentication | Identity via face recognition, retina scan, fingerprints (slide 5 examples) |
| CIA triad | Confidentiality, Integrity, Availability - model guiding security policies |
| AES / DES | Advanced / Data Encryption Standard - confidentiality encryption standards |
| VPN | Virtual Private Network - secure data movement over the network |
| SHA / MD5 | Secure Hash Algorithm (160-bit) / Message Digest 5 (128-bit) - integrity hashes |
| H1 / H2 | Sender-computed and receiver-computed hashes; equality proves integrity |
| Fail-over | Pre-planned switch to backup so the network stays available |
| Bottleneck | Network constriction to prevent for availability |
| IDS | Intrusion Detection System - spots strange host behavior or break-in signs |
| Host hardening | Disabling unused services, closing default ports, removing unneeded software |
| Patch management | Regular OS/app security updates to close known flaws |
| SSH keys | Strong key-based host access replacing simple passwords |
| Data privacy | Proper handling, processing, storage, and usage of personal information; individual rights |
| Data security | Protecting personal data from unauthorized access, attacks, exploitation |
| Jurisdictional issue | Legal consequences of the country/location where data resides |
| IAM | Identity and Access Management - users/groups, permissions, JSON policies, global, free |
| Root account | Cloud superuser account - never used/shared except initial setup |
| Managed policy | Predefined IAM policy provided by the cloud provider |
| Federation | Logging in with company credentials via the enterprise user repository (SAML) |
| CSA / SLA | Cloud service agreement, titled "Cloud Service Level Agreements" on slide 28 - contract front line for personal-data protection |
| Fixed vs variable expense | Owning datacenters vs paying only for consumed IT |
| Economies of scale | Provider scale makes variable costs lower than do-it-yourself |
| Born in the cloud | Organizations that started on cloud rather than migrating |
| CloudWatch | AWS monitoring service for metrics, dashboards, logs, alarms, events |
| Basic / Detailed monitoring | EC2 metrics every 5 minutes / every 1 minute (10 detailed metrics free) |
| Custom metric | User-defined metric sent via PutMetricData, segmented by dimensions |
| Dimension | Metric attribute such as Instance.id or Environment.name |
| PutMetricData | CloudWatch API call to send custom metrics |
| Log group / Log stream | Application-level log container / instance-log-container stream inside one group |
| VPC Flow Logs | VPC-specific logs collected by CloudWatch |
| Alarm | Metric-threshold trigger with states OK / INSUFFICIENT_DATA / ALARM |
| CloudWatch Events | Source + Rule => Target scheduling/reacting service; emits a JSON document |
| SNS | Simple Notification Service - pub/sub topic fan-out to subscribers |
| Topic / Subscription | SNS channel the producer publishes to / a receiver's registration on it |
| SQS | Simple Queue Service - queue-based subscriber of SNS notifications |
| CloudTrail | Web service recording AWS API calls and delivering log files |
| Trail | CloudTrail configuration delivering all-region logs to an S3 bucket |
| Event history | CloudTrail's 90-day viewable record of account events |

---

## 17. Unit 3 checklist (PPT scope)

- [ ] Recite slide 4's pairing: "Who are you?" = authentication, "What permissions do you have?" = authorization.
- [ ] Write the full authentication-vs-authorization table (verify/validate, before/after, ID Token/Access Token, OIDC/OAuth 2.0, visible/hidden, examples).
- [ ] List five authentication techniques and five authorization techniques from slide 5.
- [ ] Define the CIA triad and give techniques + a threat for each letter.
- [ ] Name the encryption standards (AES, DES) and the VPN purpose for confidentiality.
- [ ] Give MD5 = 128-bit, SHA = 160-bit, and walk through the H1 = H2 integrity check.
- [ ] List the four availability practices and name DoS/DDoS as the availability threat.
- [ ] State the three infrastructure-security levels and what each protects (web attacks; traffic policy; host practices).
- [ ] List all five host-security key practices (hardening, patching, access controls, IDS, antivirus/endpoint).
- [ ] Contrast data privacy vs data security from slide 19.
- [ ] Explain jurisdictional issues: data location decides applicable laws; datacenter placement follows cost and global service.
- [ ] Present IAM: users/groups, JSON policies, root warnings, global view, MFA, managed policies, SAML federation.
- [ ] Recite the six IAM brain-dump rules (never root, never share, never in code, one user per person, one role per app, root only for setup).
- [ ] Argue why CSAs matter (consumer protection, lawsuits/regulatory sanctions) and list the three CSA problems.
- [ ] State the fixed-to-variable expense trade and economies-of-scale point from slide 32.
- [ ] Give basic vs detailed monitoring intervals and the 10-metric free allowance.
- [ ] Describe custom metrics, dimensions, and the PutMetricData API.
- [ ] List dashboard properties (global, cross-region, time zone/range, refresh 10s/1m/2m/5m/15m).
- [ ] Name the four CloudWatch log sources and define log group vs log stream.
- [ ] Write the three alarm states and their meanings; name the three alarm targets (SNS, Auto Scaling, EC2 Actions).
- [ ] Explain CloudWatch Events (Source + Rule => Target; cron; event pattern; JSON document).
- [ ] Give SNS facts: one topic per producer, all subscribers get all messages, 10,000,000 subscriptions/topic, 100,000 topics, six subscriber types.
- [ ] Write both SNS publish styles (topic publish and direct publish) as step lists.
- [ ] State what CloudTrail records and the 90-day history limit; describe trail creation, CSV/JSON download, SNS notifications, and IAM permissions.
- [ ] Know the flagged gaps: DDoS mitigation detail and Trust/Reputation/Risk are NOT developed in this PPT.

---

*Source: Unit III .pptx (49 slides) ONLY - OCR-reconstructed from the professor's slides.*
