# Unit 1: Introduction to Cloud Deployment (PPT-based notes)

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** I - Introduction to Cloud Deployment (8 hours) | **CO1**  
**Source:** `Unit I.pptx` (60 slides) ONLY - content recovered from the professor's slides (image-heavy deck, OCR-reconstructed). Slides 3-40 are AWS-marketing/AWS-DevOps oriented; slides 41-60 carry the syllabus theory (deployment models, roadmap, service models).

> **Note:** This version deliberately follows the PPT only. The PPT does NOT cover VPC, subnets, CDN, NLB, or community-cloud detail (those appear in the syllabus and in the separate PDF notes). Slide 41 lists the professor's own review questions - they are folded into the practice section.

---

## 0. How to use these notes

1. Sections 1-3 = what the PPT teaches about cloud basics, providers, and the market (AWS-heavy - quote these examples in exams).
2. Section 4 = the **DevOps block** (slides 22-40): problems, definition, practices, benefits, Agile relation.
3. Sections 5-6 = deployment models + roadmap, then service models (IaaS/PaaS/SaaS/FaaS, microservices, serverless) - the core theory.
4. Slide 41's questions are answered in the practice section (Section 8).
5. Use Section 10 for revision.

---

## 1. What is cloud computing? (slides 3-5)

### 1.1 Definition (slide 4)

**Cloud computing** is "the practice of using a network of remote servers hosted on the Internet to store, manage, and process data, rather than a local server or a personal computer."

Plain-language version from the slide: **"Using someone else's computer to do your job."**

### 1.2 Why cloud? A deep-dive (slide 5) - what works vs the challenges

| What works (advantages) | Challenges |
|---|---|
| No capital investment in hardware | Data privacy may be compromised (depends on type of cloud) |
| No need for managing the hardware | Compliance and cross-border data storage issues |
| Still accessible from anywhere | Elaborate access control is required (with type of cloud) |
| No risk of data loss due to any calamity (like fire) due to multiple backups | Enterprise paradigm shift needed (e.g., DevOps) |
| Pay per use and stop anytime | |

This two-column table is the fastest way to answer "why cloud?" - give both sides for balance.

---

## 2. Cloud deployment models - first look (slide 6)

| Model | Key points from the slide |
|---|---|
| **Public cloud** | Introductory type; available for general public at very cheap cost; data stored in the **provider's environment**; insecurity or *perception* of insecurity |
| **Private cloud** | Uses advanced computing and resources; hardware and software **dedicated to the tenant**; data stored behind a dedicated firewall; more expensive than public but secure |
| **Hybrid cloud** | Benefits of public AND private; some services on public cloud for lower cost; other sensitive data and operations managed on private; introduces the concept of **cloud bursting** |

(Slide 42-47 later repeat these with cleaner definitions - Section 5 below.)

---

## 3. Cloud providers, success stories, and the market (slides 7-21)

### 3.1 The trinity of cloud providers (slide 7)

**AWS, Microsoft Azure, Google Cloud (GCP)** - the three leading hyperscale providers.

### 3.2 AWS success stories (slides 8-10) - usable as exam examples

| Story | Point |
|---|---|
| Amazon's own migration | ~50 petabytes of data migrated; shutting down the last of 5,000 Oracle databases |
| HPC for COVID-19 research | Instant access to virtually unlimited compute/storage/network capacity |
| AWS in India's public sector | Thousands of Indian customers use AWS for flexibility, scalability, reliability |
| **Netflix on AWS** | Nearly all computing and storage needs: databases, analytics, recommendation engines, video transcoding - **more than 100,000 server instances** |
| Airbnb, US FDA, Star TV, NDTV, The Hindu (KSL) | Enterprise migrations |
| Shaadi.com | Doubled algorithm testing using AWS |
| Chai Point | Scaled to 150,000 cups of chai daily |
| Faasos | Grew business up to 30% using AWS |
| Start-ups on AWS | Dropbox, Spotify, Tumblr, Reddit, Foursquare, Shazam, SmugMug, Hungama and many more |

### 3.3 Enabling digital transformation (slide 11)

Cloud capabilities: **fast deployments** (infrastructure in minutes), **low cost / pay-as-you-go**, **elastic** (easily add or remove capacity), **globally accessible** (support customers worldwide), **secure** (tools to protect data and privacy), **scalable** (effectively limitless capacity).

### 3.4 AWS platform and global infrastructure (slides 12-13)

- Building and managing cloud **since 2006**; **165+ services**; over 1,957 significant features launched in 2018; continuous price reductions; thousands of partners.
- Global infrastructure: **69 Availability Zones, 187 points of presence**; regions with AZ counts - e.g., **Mumbai (3)**, N. Virginia (6), Tokyo (4), Ireland (3), Singapore (3), Sao Paulo (3), Beijing (2)/Ningxia (3) for mainland China.

### 3.5 Shared responsibility (slides 14-15)

The deck poses: "Who is responsible for the security of the cloud?" - the answer is the **shared responsibility model**: the provider secures the cloud itself (hardware, facilities), while **customers secure what they put IN the cloud** (data, identities, configuration). "What do customers do?" - configure services, manage data, users, and compliance.

### 3.6 Market intelligence (slides 16-20)

| Item | Point |
|---|---|
| Research firms | **IDC, Forrester, Gartner** - premier market-intelligence/advisory firms tracking cloud |
| Gartner Magic Quadrant for Cloud IaaS (2018/2019) | **Leaders: AWS, Microsoft, Google**; Visionaries/other: Alibaba Cloud, Oracle, IBM |
| Flexera State of the Cloud (2020) | Public cloud adoption across enterprises; AWS the most widely adopted |
| Oracle prediction | By **2025, 80% of the IT sector will move to the cloud** |

### 3.7 AWS certifications (slide 21)

Foundational (Cloud Practitioner) -> Associate (Solutions Architect, Developer, SysOps Administrator) -> Professional (Solutions Architect, DevOps Engineer) -> Specialty (Security, Advanced Networking, Machine Learning, Database, Data Analytics, Alexa Skill Builder).

---

## 4. DevOps and CI/CD (slides 22-40)

### 4.1 Dev/OPS problems and delivery challenges (slides 23-25)

Typical finger-pointing issues: "Few days after deployment, the server experiences high load"; "deployed to test but cannot log in"; "**it works on my machine**"; "it's not the environment, it's your code."

**Challenges in software/IT service delivery:**

- Difficulties in developing new products.
- UI changes happen at different intervals with back-and-forth.
- No tools for continuous development and testing.
- Software must run on a server to become a service - delivering a service from inception to users is **too slow and error-prone**.
- Requirement changes happen concurrently.
- **Manual deployment and roll-out** of code.
- A major feature release takes **2 complete days**.

**Symptoms:** defects released into production causing outages; problems in some environments only; long delays while Dev/QA wait on other teams' resources or responses.

### 4.2 What is DevOps? (slide 26)

A **combination of cultural philosophies, practices, and tools** that increases an organization's ability to deliver applications and services at **high velocity** - evolving and improving products faster to serve customers and compete more effectively. Built around a **delivery pipeline + feedback loop** between YOUR COMPANY and CUSTOMERS.

### 4.3 How DevOps works (slide 27)

Under DevOps, development and operations teams **no longer work independently** - sometimes merged into one team working across the entire application lifecycle (dev and test to deployment and operations). They **automate processes that were historically manual and slow**, using a technology stack and tooling to operate and evolve applications quickly and reliably.

**Lifecycle (slide 28):** Development -> Test -> Deploy -> Operate -> Monitor (continuous loop).

### 4.4 The three DevOps pillars (slide 29)

1. **Infrastructure as Code**
2. **Continuous Delivery**
3. **Culture of Collaboration**

### 4.5 Benefits of DevOps (slide 30)

| Benefit | Meaning |
|---|---|
| **Speed** | Move at high velocity; innovate faster; adapt to change |
| **Rapid Delivery** | Increase the frequency and pace of releases |
| **Reliability** | Ensure quality of application updates and infrastructure changes |
| **Scale** | Operate infrastructure and development processes at scale |
| **Improved collaboration** | Ownership and accountability in the team |

### 4.6 DevOps practices (slides 31-32)

| Practice | Slide definition |
|---|---|
| **Continuous Integration** | Developers regularly merge code changes into a central repository, after which automated builds and tests are run |
| **Continuous Delivery** | Code changes are automatically built, tested, and prepared for release to production; expands CI by deploying all code changes to a testing and/or production environment after the build stage |
| **Security** | Move quickly while retaining control and preserving compliance |
| **Microservices** | Design approach building a single application as a set of small services |
| **Infrastructure as Code** | Infrastructure provisioned and managed using code and software-development techniques (version control, CI) |
| **Monitoring and Logging** | Capture, categorize, analyze logs generated by applications and infrastructure to understand impact of changes and find root causes |

**CI/CD pipeline (slide 33):** Commit code -> Continuous Integration server -> kick off automation (test suites) -> deploy to environments -> acceptance tests -> deploy to production (continuous deployment).

**TTM/TTR (slide 34):** IaC automates provisioning (repeatable, reliable deployments); Continuous Delivery improves **TTM (Time To Market)**, lowers **TTR (Time To Repair/Resolution)**, and enables **zero-downtime deployments**; collaboration culture drives continuous improvement and operational efficiency - "operators are the other users of the IS."

### 4.7 How DevOps relates to Agile (slide 35)

| Agile | CI | DevOps |
|---|---|---|
| Focuses on **processes**, highlighting **change** | Focuses on **software-defined** delivery, emphasizing **automation** | Focuses on **life cycles and culture**, highlighting **roles**, accelerating **responsiveness** |

**Evolution (slide 36):** Development process: Waterfall -> Agile -> DevOps; Application architecture: Monolithic -> Microservices; Deployment/packaging: physical servers -> virtual servers -> containers; Infrastructure: data centre -> hosted -> cloud. Outcomes shift from control toward speed and agility.

### 4.8 Market forecast and "Why AWS for DevOps?" (slides 37-38)

Gartner forecast (July 2020, millions USD): SaaS 102,064 (2019) -> 140,629 (2022); IaaS 44,457 -> 80,980; PaaS 37,512 -> 72,022 - the fastest-growing segments.

**Why AWS for DevOps:** get started fast; pay-as-you-go; fully managed services; built for scale; programmable automation; secure; large partner ecosystem.

**Surveys (slides 39-40):** container tools used - Docker dominates (Docker Enterprise, Swarm, GKE, Azure Container Service, Rancher, Mesosphere); configuration-management tools compared (RightScale/Flexera 2019 State of the Cloud).

---

## 5. Cloud deployment models and roadmap (slides 42-49)

### 5.1 What is cloud deployment? (slide 43)

**Cloud deployment models define where cloud infrastructure is located, who owns it, and who can access it.** Four models: Public, Private, Hybrid, Community.

### 5.2 The models (slides 44-46 + 6)

| Model | Definition (slide 43-44) | Advantages | Limitations | Examples |
|---|---|---|---|---|
| **Public** | Owned by third-party providers (AWS, Azure, GCP); Internet-based access; pay-as-you-go | Scalability, low cost | Less control | AWS, Azure, GCP |
| **Private** | Dedicated to one organization; on-premises or hosted | High security, compliance | Higher cost, management overhead | VMware/OpenStack-based |
| **Hybrid** | Combination of public + private; enables workload portability | Flexibility, disaster recovery, cost optimization | Complexity | **Azure Stack, AWS Outposts** |
| **Community** | Shared by organizations with common concerns | Shared governance | - | Government/education consortia |

**Comparison one-liner (slide 47):** Public = lowest cost, highest scalability; Private = highest control/security; Hybrid = best flexibility; Community = shared governance.

### 5.3 Roadmap for cloud deployment (slide 48) - 8 steps

1. Assess business needs
2. Choose deployment model
3. Select cloud provider
4. Plan migration
5. Implement security & IAM
6. Migrate workloads
7. Monitor & optimize
8. Govern and improve

**Best practices (slide 49):** follow the shared responsibility model; use IAM and MFA; encrypt data; monitor with cloud tools; optimize cost.

---

## 6. Cloud service models (slides 50-60)

### 6.1 Overview (slide 51)

- **IaaS** provides virtual infrastructure.
- **PaaS** provides a managed development platform.
- **SaaS** delivers ready-to-use applications.
- **FaaS** executes code in response to events.

### 6.2 The four models (slides 52-55)

| Model | Provides | Customer manages | Benefits | Use cases | Examples |
|---|---|---|---|---|---|
| **IaaS** | Virtual machines, storage, networking, virtualization | OS, middleware, runtime, applications | Scalability, flexibility, complete infrastructure control | Web hosting, testing environments, disaster recovery | AWS EC2, Azure Virtual Machines, Google Compute Engine |
| **PaaS** | Development tools and runtime environment; provider manages infrastructure, OS, middleware | Application development only | Faster development; focus on code | Web apps, APIs, DevOps pipelines | Azure App Service, Google App Engine, AWS Elastic Beanstalk |
| **SaaS** | Complete software through a web browser | Nothing (just use it) | No installation/maintenance; subscription pricing | Email, CRM, collaboration, ERP | Gmail, Microsoft 365, Salesforce, Zoom |
| **FaaS** | Executes individual functions triggered by events; auto-scales up/down | Function code | Pay only for execution time | Event-driven logic | AWS Lambda, Azure Functions, Google Cloud Functions |

**Common FaaS triggers:** HTTP requests, file uploads, database changes.

### 6.3 Responsibility layers (slide 56)

Traditional on-premises: you manage everything (applications -> runtime -> OS -> virtualization -> storage -> networking). IaaS: provider takes virtualization/storage/networking; PaaS: provider adds runtime + OS; SaaS: provider manages everything.

### 6.4 Microservices architecture (slide 57)

- Application split into **small independent services**.
- Each service has its **own database** and business logic.
- Services communicate through **REST APIs or messaging**.
- Enables **independent deployment, scaling, and fault isolation**.

### 6.5 Serverless architecture (slide 59)

- Server management is **completely handled by the cloud provider**.
- Applications are built using **managed cloud services**.
- Highly scalable and cost-efficient for **variable workloads**.
- Suitable for APIs, IoT, automation, and event-driven applications.

### 6.6 Advantages and limitations (slide 60)

| Model | Advantage | Limitation |
|---|---|---|
| IaaS | Flexible | Requires administration |
| PaaS | Faster development | Less infrastructure control |
| SaaS | Easy to use | Limited customization |
| FaaS | Cost-efficient | May experience cold starts |
| Microservices | Improve agility | Distributed complexity |
| Serverless | Reduces operational overhead | Provider dependence |

---

## 7. Common exam mistakes (Unit 1, PPT scope)

1. Giving only advantages of cloud - the slide explicitly pairs them with challenges (privacy, compliance, paradigm shift).
2. Confusing the deployment-model one-liners: public = lowest cost/highest scalability; private = highest control; hybrid = flexibility; community = shared governance.
3. Forgetting "cloud bursting" belongs to the HYBRID model (slide 6).
4. Listing the roadmap steps out of order - security/IAM comes at step 5, AFTER choosing model and provider.
5. Mixing CI with continuous delivery: CI = merge + automated build/test; CD = automatically built, tested, AND prepared for release.
6. Forgetting the three DevOps pillars: IaC, Continuous Delivery, Culture of Collaboration.
7. Missing TTM (Time To Market) and TTR (Time To Repair/Resolution) definitions.
8. Saying DevOps replaced Agile - the slide shows Agile (process/change), CI (automation), DevOps (lifecycle/culture/roles) as complementary.
9. Quoting FaaS as always cheapest - the slide lists cold starts as its limitation.
10. Forgetting concrete examples: EC2 (IaaS), Elastic Beanstalk/App Service (PaaS), Gmail/Salesforce (SaaS), Lambda (FaaS).

---

## 8. Rapid revision

### 8.1 One-line definitions (PPT scope)

| Term | Slide definition |
|---|---|
| Cloud computing | Using a network of remote servers hosted on the Internet to store, manage, process data (not local servers/PCs) |
| Public cloud | Provider-owned (AWS/Azure/GCP), Internet access, pay-as-you-go; scalability + low cost, less control |
| Private cloud | Dedicated to one organization; high security + compliance; higher cost + management overhead |
| Hybrid cloud | Public + private combination; workload portability; flexibility, DR, cost optimization (Azure Stack, AWS Outposts) |
| Community cloud | Shared governance for organizations with common needs |
| Roadmap (8 steps) | Assess -> choose model -> choose provider -> plan migration -> security & IAM -> migrate -> monitor & optimize -> govern |
| IaaS | VMs + storage + networking; customer manages OS upward; EC2/Azure VM/GCE |
| PaaS | Managed dev platform + runtime; customer writes apps only; App Service/App Engine/Beanstalk |
| SaaS | Ready-to-use software via browser; subscription; Gmail/M365/Salesforce/Zoom |
| FaaS | Functions triggered by events (HTTP, file upload, DB change); pay per execution; Lambda/Functions/Cloud Functions |
| Microservices | Small independent services, own database + logic, REST/messaging |
| Serverless | Provider handles all server management; scalable, cost-efficient for variable loads |
| DevOps | Cultural philosophies + practices + tools for high-velocity delivery |
| CI | Regularly merge changes to a central repo; automated builds and tests run |
| Continuous Delivery | Changes automatically built, tested, prepared for release to production |
| DevOps practices | CI, CD, Security, Microservices, IaC, Monitoring and Logging |
| DevOps pillars | IaC, Continuous Delivery, Culture of Collaboration |
| TTM / TTR | Time To Market / Time To Repair-Resolution |
| DORA-style benefits | Speed, rapid delivery, reliability, scale, improved collaboration |

### 8.2 Mnemonics

- Roadmap: **"Assess, Choose, Select, Plan, Secure, Migrate, Monitor, Govern."**
- DevOps practices: **"CI-CD-Sec-Micro-IaC-Monitor."**
- Cloud benefits (slide 11): **"Fast, Cheap, Elastic, Global, Secure, Scalable."**
- Service-model ladder: **"IaaS -> PaaS -> SaaS -> FaaS = manage less, less, less, code-only."**

---

## 9. Practice questions

### 9.1 The professor's own review questions (slide 41) - with answer pointers

| # | Question | Where the answer lives |
|---|---|---|
| 1 | Define cloud computing and explain its key characteristics | Section 1.1 definition + Section 3.3 benefits/characteristics (elastic, pay-as-you-go, global, secure, scalable) |
| 2 | Differentiate traditional IT vs cloud computing | Section 1.2 table (CapEx vs pay-as-you-go, slow vs fast provisioning...) - also Assignment 1 Q1 |
| 3 | Essential characteristics of cloud computing | Slide 11: fast deployments, low cost, elastic, globally accessible, secure, scalable |
| 4 | Define and describe IaaS | Section 6.2 IaaS row |
| 5 | Explain PaaS with examples | Section 6.2 PaaS row (App Service, App Engine, Beanstalk) |
| 6 | SaaS model and advantages | Section 6.2 SaaS row (Gmail, M365, Salesforce, Zoom) |
| 7 | Public cloud + provider examples | Section 5.2 (AWS, Azure, GCP) |
| 9 | Private cloud model and benefits | Section 5.2 (security, compliance) |
| 10 | Hybrid cloud model and use cases | Section 5.2 (flexibility, DR, cost optimization; Azure Stack, AWS Outposts) |

### 9.2 MCQs

1. "Using someone else's computer to do your job" describes:
   - A) grid computing
   - B) cloud computing
   - C) client-server
   - D) time-sharing

2. Which deployment model stores data behind a dedicated firewall?
   - A) public
   - B) private
   - C) hybrid
   - D) community

3. Cloud bursting belongs to which model?
   - A) public
   - B) private
   - C) hybrid
   - D) community

4. In the Gartner Magic Quadrant for Cloud IaaS (2019), the LEADERS were:
   - A) IBM, Oracle, Rackspace
   - B) AWS, Microsoft, Google
   - C) Alibaba, Tencent, AWS
   - D) VMware, Red Hat, Dell

5. Oracle predicted that by 2025 this share of IT will move to the cloud:
   - A) 50%
   - B) 60%
   - C) 80%
   - D) 100%

6. Netflix on AWS uses more than how many server instances?
   - A) 1,000
   - B) 10,000
   - C) 100,000
   - D) 1,000,000

7. TTR stands for:
   - A) Time To Release
   - B) Time To Repair/Resolution
   - C) Total Test Rate
   - D) Time To Recover

8. Which DevOps practice merges code into a central repository with automated builds and tests?
   - A) continuous delivery
   - B) continuous integration
   - C) infrastructure as code
   - D) monitoring

9. "Operators are the other users of the IS" belongs to which DevOps pillar?
   - A) infrastructure as code
   - B) continuous delivery
   - C) culture of collaboration
   - D) microservices

10. In the roadmap, security & IAM is implemented at step:
    - A) 2
    - B) 3
    - C) 5
    - D) 8

11. Which model is "dedicated to one organization"?
    - A) public
    - B) private
    - C) hybrid
    - D) community

12. AWS's global infrastructure counts 69:
    - A) regions
    - B) availability zones
    - C) edge locations
    - D) services

13. FaaS commonly triggers on:
    - A) HTTP requests, file uploads, DB changes
    - B) cron only
    - C) manual clicks
    - D) batch windows

14. Agile focuses on process/change; DevOps focuses on:
    - A) tools only
    - B) life cycles and culture, accelerating responsiveness
    - C) testing only
    - D) documentation

15. Per Gartner (2020), the largest public cloud segment by revenue is:
    - A) IaaS
    - B) SaaS
    - C) PaaS
    - D) BPaaS

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Slide 4 definition |
| 2 | B | Dedicated firewall = private |
| 3 | C | Slide 6: cloud bursting = hybrid |
| 4 | B | Magic Quadrant leaders |
| 5 | C | Oracle prediction: 80% by 2025 |
| 6 | C | Netflix case: 100,000+ instances |
| 7 | B | Slide 34 definitions |
| 8 | B | CI definition (slide 31) |
| 9 | C | Third pillar wording |
| 10 | C | Roadmap step 5 |
| 11 | B | Private = one organization |
| 12 | B | 69 AZs, 187 PoPs |
| 13 | A | Slide 55 triggers |
| 14 | B | Slide 35 comparison |
| 15 | B | SaaS = 140,629M by 2022 (largest row) |

### 9.3 Long-answer questions

**Q1. Define cloud computing and explain why organizations adopt it, giving both advantages and challenges (slide 4-5; also Assignment Q1).**

**Answer:** Slide 4 definition + Section 1.2 table: no capital investment, no hardware management, anywhere access, backup protection, pay-per-use vs privacy, compliance/cross-border, access control, and the enterprise paradigm shift (DevOps). Add one success story (Netflix: 100,000+ instances on AWS).

---

**Q2. Explain the cloud deployment models with advantages, limitations, and the comparison (slides 43-47).**

**Answer:** Definition of a deployment model (where infrastructure lives, who owns, who accesses); the four-model table from Section 5.2; the comparison one-liners (public = cost/scalability, private = control/security, hybrid = flexibility, community = shared governance); close with the hybrid examples (Azure Stack, AWS Outposts) and cloud bursting.

---

**Q3. Describe the roadmap for cloud computing deployment and the best practices (slides 48-49).**

**Answer:** The 8 steps in order (assess -> choose model -> select provider -> plan migration -> security & IAM -> migrate -> monitor & optimize -> govern & improve) + the 5 best practices (shared responsibility, IAM + MFA, encryption, monitoring, cost optimization).

---

**Q4. Explain IaaS, PaaS, SaaS, and FaaS with benefits, use cases, and examples (slides 51-55).**

**Answer:** The overview one-liners + the four-model table (Section 6.2) with examples; end with the advantages/limitations line per model (slide 60).

---

**Q5. What is DevOps, how does it work, and what are its practices and benefits? (slides 26-32).**

**Answer:** Definition (culture + practices + tools, high velocity); the DEV/OPS problems it solves ("works on my machine", manual deployments, 2-day releases); how it works (merged teams across the lifecycle, automation); practices (CI, CD, security, microservices, IaC, monitoring/logging); benefits (speed, rapid delivery, reliability, scale, collaboration); pillars (IaC, CD, collaboration culture) with TTM/TTR.

---

**Q6. How does DevOps relate to Agile, and how did development evolve to DevOps? (slides 35-36).**

**Answer:** The three-column comparison (Agile = process/change; CI = automation; DevOps = lifecycle/culture/roles) + the evolution rows: Waterfall -> Agile -> DevOps; Monolithic -> Microservices; physical -> virtual -> containers -> cloud; outcomes: control -> speed/agility.

---

## 10. Glossary (PPT scope)

| Term | Meaning |
|---|---|
| Pay-as-you-go | Billing only for consumed capacity; stop anytime |
| Elastic | Easily add or remove capacity |
| Cloud bursting | Overflowing workloads from private to public cloud on demand |
| AZ / PoP | Availability Zone / point of presence in the provider's global infrastructure |
| Shared responsibility | Provider secures the cloud; customers secure what they put in it |
| Magic Quadrant | Gartner's leader/challenger/visionary/niche placement of providers |
| DevOps | Culture + practices + tools uniting development and operations for high-velocity delivery |
| Delivery pipeline + feedback loop | Company-to-customer flow with monitoring data returning as input |
| TTM / TTR | Time to market / time to repair-resolution |
| Zero-downtime deployment | Releasing without service interruption (continuous delivery goal) |
| Microservices | Single application built as a set of small independent services |
| Serverless | Provider-managed compute; build from managed services; scale with load |
| IaC | Infrastructure provisioned and managed through code and version control |
| Monitoring and logging | Capturing/analyzing app and infrastructure logs to find root causes |

---

## 11. Unit 1 checklist (PPT scope)

- [ ] Quote the cloud definition ("remote servers hosted on the Internet...").
- [ ] Give BOTH sides of "Why cloud?" (works vs challenges).
- [ ] Describe public/private/hybrid from the slide 6 quick view and slides 43-46 full view.
- [ ] Recite the comparison one-liners (public/private/hybrid/community).
- [ ] Write the 8-step roadmap and the 5 best practices.
- [ ] Define IaaS, PaaS, SaaS, FaaS with benefits, use cases, and examples.
- [ ] Explain microservices and serverless from slides 57/59.
- [ ] Give the advantages-and-limitations line for each model (slide 60).
- [ ] Define DevOps and list its problems, practices, benefits, and pillars.
- [ ] Distinguish CI vs continuous delivery; define TTM and TTR.
- [ ] State the Agile vs CI vs DevOps comparison.
- [ ] Quote one AWS success story (Netflix, Amazon's 50 PB migration, Chai Point) and the market facts (Gartner leaders, Oracle's 80%-by-2025 prediction).

---

**Next:** say **"unit 2 ppt"** and I'll rebuild Unit 2 from `Unit II .pptx` (72 slides) the same way - and continue for Units 3-5 so the whole CFD course becomes PPT-based.
