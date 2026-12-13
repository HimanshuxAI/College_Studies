# Unit 5: Backup and Restore within Cloud-Fog-Edge Computing (PPT-based notes)

**Course:** 23CSE3014 - Cloud Foundation and Deployment  
**Unit:** V - Backup and Restore (6 hours) | **CO5**  
**Source:** `Unit V.pptx` (16 slides) ONLY - OCR-reconstructed from the professor's slides.

> **Deck mismatch warning:** Slide 1 titles the unit "Cloud Fog Edge Computing" (Dr. Sumit Hirve, AY 2025-2026 SEM-I, MIT-ADT University, MIT School of Computing, Pune), but slide 2 heads the syllabus as **"Unit V - BACKUP AND RESTORE - 6 Hours"** and every content slide (3-16) is about backup, restoration, and AWS native services. These notes follow the deck's ACTUAL content.

> **Exam-coverage warning (read this first):** The end-sem CO5 questions - **Q9A** challenges to develop EDGE computing infrastructure, **Q9B** challenges to develop FOG computing infrastructure, **Q10A** challenges to develop CLOUD computing infrastructure, and **Q10B** advantages and disadvantages of fog computing - are **NOT covered anywhere in this deck**. The only fog/edge text in all 16 slides is the unit title on slide 1. There is no fog computing slide, no edge computing slide, no infrastructure-challenges slide, and no fog advantages/disadvantages slide. There is no IoT content either - the Internet of Things is never mentioned, even though fog computing is usually introduced in an IoT context. For those four questions you must study from the other Unit V material (professor's PDF/DOCX notes, class notes) - they cannot be answered from `Unit V.pptx`.

---

## 0. How to use these notes

1. **Q9A / Q9B / Q10A / Q10B status: NOT in this PPT.** Say this to yourself before the exam: the deck supplies ZERO content on fog/edge/cloud infrastructure challenges or fog pros/cons. There is no IoT content either - the Internet of Things (IoT) is never mentioned on any slide. The closest PPT topics are the backup-and-recovery approaches for on-premise, cloud and hybrid deployments (slides 6-7) and disaster recovery (named on slides 2 and 16) - use Sections 5 and 9 for those, and prepare the fog/edge answers from your other Unit V sources.
2. Sections 1-5 = the **backup/restore block** (AWS Backup, continuous backups + PITR, snapshots, designing backup and recovery solutions). Quote the exact numbers - 1 second, 35 days, every 1 hour, 100 years - they are easy marks.
3. Sections 6-7 = the **AWS native services / cloud-native block** (immutable infrastructure, microservices, API, service mesh, containers). The second scoring block.
4. Section 8 = the trends slide (slide 15): AI/ML, workforce development, research tools, HPC for humanities.
5. Section 9 maps the professor's own question bank (slide 16) to these notes - the best predictor of internal-exam questions.
6. Section 10 lists common mistakes; Section 11 is the last-minute revision sheet; Section 12 has 15 MCQs + 8 short + 8 long practice questions; Sections 13-14 are the glossary and checklist.
7. Where the PPT gives no verbatim definition (backup, restoration, disaster recovery), the notes say so and give the standard meaning flagged with a star (*). Everything else restates slide wording.

---

## 1. What the PPT actually covers: Unit V syllabus as printed (slides 1-2)

Slide 2 prints the unit syllabus (OCR header reads "Unit V - Syllabus") under the heading **Backup and Restore, 6 Hours**, in three blocks:

| Syllabus block | Slide wording | Slides that teach it |
|---|---|---|
| **Images and Backup** | "Introduction to backup and restoration. Creating, storing and managing customer images. Point in time snapshot and Restoration." | 3, 4, 5 |
| **Designing backup and recovery solution** | "Backup and recovery approaches for ON-premise, cloud and hybrid deployments. Disaster recovery. Introduction to AWS native services" | 6, 7, 8, 9, 10, 11, 12, 13, 14 |
| **Case studies, best practices and Emerging trends** | "Real world examples, latest innovations and trends (futuristic aspect)" | 15 |

Note the split: the exam's fog/edge questions (Q9A, Q9B, Q10A, Q10B) would belong to a *different* Unit V syllabus (fog computing, resource management, service placement) that this deck does not contain. Within THIS deck, "cloud" appears as the deployment environment for backup and for cloud-native applications - not as an infrastructure-challenges topic.

---

## 2. Images and Backup: AWS Backup (slide 3)

**AWS Backup** is a **fully-managed service** that makes it easy to **centralize and automate data protection** across AWS services, in the cloud, and on premises.

Key points from the slide:

- Configure **backup policies** and **monitor activity** for your AWS resources **in one place**.
- It lets you **automate and consolidate backup tasks** that were previously performed **service-by-service**.
- It **removes the need to create custom scripts and manual processes**.
- With **a few clicks in the AWS Backup console**, you can automate your data protection policies and schedules.

Exam framing: this slide answers "Introduction to backup and restoration" and "Describe AWS native services related to backup and restoration" (slide 16 Q7). The three benefit keywords are **centralize**, **automate**, **consolidate**.

---

## 3. Creating, storing and managing customer images; PITR (slide 4)

AWS Backup supports **continuous backups** and **point-in-time recovery (PITR)** **in addition to** snapshot backups.

### 3.1 How continuous backups work

- First a **full backup** of your resource is created.
- Then AWS Backup **constantly backs up your resource's transaction logs**.

### 3.2 How continuous restore works

- You **rewind the resource back to a specific time that you choose**, **within 1 second of precision**.
- You can go back a **maximum of 35 days**.

### 3.3 How PITR restore works

- **Access your full backup** and **replay the transaction log** to the time that you tell AWS Backup to recover.

Numbered facts to memorize: **1-second precision**, **35-day maximum look-back**, mechanism = full backup + continuous transaction-log backup, restore = full backup + log replay.

---

## 4. Point-in-time snapshots and restoration (slide 5)

Facts about **snapshot backups**:

- Can be taken **as frequently as every hour**.
- Can be stored for **up to a maximum of 100 years**.
- Snapshots **can be copied for full or incremental backups**.

### 4.1 The professor's recommendation (memorize)

"Because continuous and snapshot backups offer **different advantages**, we recommend that you protect your resources with **BOTH continuous and snapshot backup rules**."

### 4.2 Continuous backup vs snapshot backup (the deck's core comparison)

| Feature | Continuous backups (PITR) | Snapshot backups |
|---|---|---|
| Restore method | Rewind the resource to a chosen specific time | Restore from a stored snapshot copy |
| Precision | Within 1 second | Fixed at the snapshot moment |
| Look-back / retention | Maximum 35 days | Up to a maximum of 100 years |
| Mechanism | Full backup first, then constant transaction-log backup; restore = full backup + log replay | Taken as frequently as every hour; copied as full or incremental backups |
| Deck's advice | Use together with snapshots | Use together with continuous rules |

---

## 5. Designing backup and recovery solutions (slides 6-7)

### 5.1 Why AWS for backup storage (slide 6)

- Use AWS for **durable, offsite storage of your on-premises infrastructure backups**.
- By using AWS storage services, you can **focus on backup and archiving tasks**.
- You **don't have to worry about storage infrastructure provisioning, scaling, or infrastructure capacity** for your backup tasks.
- **Amazon S3** and **Amazon S3 Glacier** provide **extensive API operations and SDKs** for integrating these services into your **new and existing backup and recovery approaches**.

### 5.2 The deck's comparison frame: on-premise vs cloud vs hybrid (slide 16 Q5)

| Deployment | What the PPT actually says |
|---|---|
| **On-premise** | Back up on-premises infrastructure to AWS as **durable, offsite** storage; integrate with **Amazon S3 and S3 Glacier** via APIs/SDKs; no provisioning, scaling, or capacity worries |
| **Cloud** | **AWS Backup** centralizes and automates data protection **across AWS services, in the cloud**; policies, schedules, and activity monitoring from one console; continuous + snapshot rules |
| **Hybrid** | Named in the syllabus line (slide 2: "ON-premise, cloud and hybrid deployments") and for containerized applications (slide 14: deploy **on premises, on cloud infrastructure, or on hybrid clouds**); the deck has **no separate hybrid-backup slide** |

[slide 7: OCR unclear] Slide 7 is a diagram; only fragments survived OCR - "Corporate", "AWS Cloud", "Storage Gateway", "Amazon S3" - consistent with the slide 6 flow of on-premises backups landing in Amazon S3 through AWS Storage Gateway. Do not quote the diagram details in an exam; quote slide 6 instead.

### 5.3 Disaster recovery in this deck

Disaster recovery is **named** in the syllabus line (slide 2) and in the professor's question "Explain the role of disaster recovery in the overall backup strategy" (slide 16 Q6), but **no slide defines or explains it**. Answer from the design block: offsite durable storage (S3/Glacier), restore points from continuous + snapshot rules, and note the limitation honestly.

---

## 6. Introduction to AWS native services: cloud native (slides 8-9)

### 6.1 Cloud native (slide 8)

**Cloud native is the software approach of building, deploying, and managing modern applications in cloud computing environments.**

- Modern companies want to build **highly scalable, flexible, and resilient** applications that they can **update quickly to meet customer demands**.
- They use **modern tools and techniques that inherently support application development on cloud infrastructure**.
- These cloud-native technologies support **fast and frequent changes to applications without impacting service delivery**, providing adopters with an **innovative, competitive advantage**.

### 6.2 The five named AWS native services (slide 9)

1. **Immutable infrastructure**
2. **Microservices**
3. **API**
4. **Service mesh**
5. **Containers**

---

## 7. The five cloud-native building blocks (slides 10-14)

| Building block | Slide definition | Key point / benefit |
|---|---|---|
| **Immutable infrastructure** (slide 10) | Servers for hosting cloud-native applications **remain unchanged after deployment**; if the application requires more computing resources, the **old server is discarded** and the app is **moved to a new high-performance server** | By **avoiding manual upgrades**, immutable infrastructure makes cloud-native deployment a **predictable process** |
| **Microservices** (slide 11) | **Small, independent software components** that collectively perform as **complete cloud-native software**; each microservice focuses on a **small, specific problem**; they are **loosely coupled** (independent components that communicate with each other) | Developers make changes by **working on individual microservices**; the application **continues to function even if one microservice fails** |
| **API** (slide 12) | Application Programming Interface: **a method that two or more software programs use to exchange information**; the API tells you **what data the microservice wants and what results it can give you**, instead of specifying the steps to achieve the outcome | Cloud-native systems use APIs to **bring the loosely coupled microservices together** |
| **Service mesh** (slide 13) | A **software layer in the cloud infrastructure** that **manages the communication between multiple microservices** | Developers use the service mesh to **introduce additional functions without writing new code** in the application |
| **Containers** (slide 14) | The **smallest compute unit** in a cloud-native application; software components that **pack the microservice code and other required files** in cloud-native systems | Containerized apps **run independently of the underlying operating system and hardware**, so they deploy **on premises, on cloud infrastructure, or on hybrid clouds**; containers package microservices with their **dependencies** (resource files, libraries, scripts) |

Memory aid: **build** with microservices and containers, **connect** with APIs, **manage** traffic with the service mesh, **deploy** on immutable infrastructure.

---

## 8. Case studies, best practices and emerging trends (slide 15)

The slide lists four trend lines (matching the syllabus phrase "Real world examples, latest innovations and trends (futuristic aspect)"):

1. **AI and ML continue to expand in application.**
2. **The cloud offers an opportunity for workforce development.**
3. **Building tools for research: Gateways, workbenches, and workflows.**
4. **Beyond science: HPC for humanities.**

(The slide also carried a "Link" line - a URL reference only, no further content.) These trends are research/HPC-oriented; write exactly these four in a "trends" answer rather than generic ones.

---

## 9. The professor's question bank (slide 16) with answer pointers

Slide 16 lists eight questions. They are the professor's own review questions - practice all eight.

| # | Question | Where the answer lives |
|---|---|---|
| 1 | Define "backup" and explain its importance in data management | Section 0 note: no verbatim definition in the deck; importance from Section 2 (centralized, automated data protection; no custom scripts; offsite durability) |
| 2 | List and describe different types of backup methods | Sections 3-4: continuous backups (full + transaction logs, 1-second precision, 35 days) vs snapshot backups (hourly, 100 years, full or incremental copies); recommend BOTH |
| 3 | Explain the concept of point-in-time snapshot in data backup | Section 3.3 (PITR: full backup + transaction-log replay to your chosen time) and Section 4 (snapshot = hourly restore points) |
| 4 | Define restoration and describe its significance in data recovery | Section 0 note: no verbatim definition; mechanics from Sections 3.3 and 4 (rewind + log replay; snapshot copy restore) |
| 5 | Compare on-premise, cloud, and hybrid deployments for backup and recovery | Section 5.2 table (the deck's fullest comparison) |
| 6 | Explain the role of disaster recovery in the overall backup strategy | Section 5.3: named on slides 2 and 16 but not explained; build from offsite S3/Glacier storage + restore rules |
| 7 | Describe AWS native services related to backup and restoration | Section 2 (AWS Backup), Section 5.1 (S3 + Glacier with APIs/SDKs), Sections 6-7 (the five cloud-native blocks) |
| 8 | Summarize the key principles of creating, storing, and managing customer images | Syllabus line (slide 2) + mechanics from Sections 3-4: frequent snapshots (hourly), long retention (100 years), full/incremental copies, 1-second PITR, use both backup rules |

---

## 10. Common exam mistakes (Unit 5, PPT scope)

1. **Assuming Unit V is fog computing** because slide 1 says "Cloud Fog Edge Computing" - slides 2-16 are Backup and Restore. Do not answer backup/restore questions with fog content, and do not answer Q9A/Q9B/Q10A/Q10B from this deck.
2. **Swapping the numbers**: continuous backups = 1-second precision and 35-day look-back; snapshots = every 1 hour and up to 100 years. Reversing these is the most common slip.
3. Saying PITR takes a **new backup** - it **replays the transaction log against the full backup** to your chosen time.
4. Forgetting that continuous backups **start with a full backup**, then continuously back up **transaction logs**.
5. Recommending **only one** backup type - the slide explicitly says to protect resources with **BOTH continuous and snapshot rules** because they offer different advantages.
6. Naming **only Amazon S3** in the design answer - the slide names **Amazon S3 AND Amazon S3 Glacier**, with **extensive API operations and SDKs**.
7. Omitting the "why" of offsite AWS storage: you **focus on backup and archiving tasks** with **no storage infrastructure provisioning, scaling, or capacity worries**.
8. Defining AWS Backup as a storage bucket - it is a **fully-managed service** that **centralizes and automates data protection** across AWS services, in the cloud **and on premises**.
9. Dropping "on premises" from the AWS Backup scope - the slide covers AWS services **in the cloud and on premises**.
10. Defining cloud native as just "an app running in the cloud" - it is the approach of **building, deploying, AND managing** modern applications in cloud environments, with fast, frequent changes **without impacting service delivery**.
11. Mixing up **API and service mesh**: API = how two or more programs **exchange information** (what data is wanted, what results are given, not the steps); service mesh = the layer **managing communication between microservices** that adds functions **without new application code**.
12. Describing immutable infrastructure as **upgrading servers in place** - the old server is **discarded** and the app **moves to a new high-performance server**; no manual upgrades.
13. Forgetting containers are the **smallest compute unit** and pack microservices with **dependencies** (resource files, libraries, scripts), making apps **independent of OS and hardware**.
14. Listing only three or four of the five native services - all five are on slide 9: **immutable infrastructure, microservices, API, service mesh, containers**.
15. Writing generic trends in the emerging-trends answer instead of the slide's four: **AI/ML expansion, workforce development, research tools (gateways, workbenches, workflows), HPC for humanities**.
16. Inventing fog/edge material (latency, bandwidth, offloading, placement) in Unit 5 answers - none of it appears in this deck.
17. Padding backup answers with security controls (encryption, IAM, access control) - the deck's phrase is **data protection**; "security" never appears on the slides, so stick to centralize/automate/consolidate plus offsite durability.

---

## 11. Rapid revision

### 11.1 One-line definitions (PPT scope; starred = standard meaning, not verbatim on slides)

| Term | One-line meaning |
|---|---|
| Backup* | Preserved copies of data/resource state so they can be restored after loss or corruption (deck: "Introduction to backup and restoration", slide 2) |
| Restoration* | Returning a resource to a prior good state from a backup (deck mechanics: rewind + log replay, snapshot restore) |
| AWS Backup | Fully-managed service that centralizes and automates data protection across AWS services, in the cloud and on premises |
| Continuous backup | Full backup + constantly backed-up transaction logs |
| PITR | Point-in-time recovery: restore to a chosen time within 1 second, back up to 35 days, by replaying the transaction log on the full backup |
| Snapshot backup | Backup taken as frequently as every hour; stored up to 100 years; copied as full or incremental |
| Transaction log | The change record AWS Backup replays to reach your chosen restore time |
| Amazon S3 / S3 Glacier | Storage services with extensive APIs and SDKs for backup and recovery integration (Glacier = archive tier) |
| Offsite storage | Keeping backups at a separate durable location (AWS) so on-premises failures do not destroy them |
| Disaster recovery* | Planned restoration of IT service after a disruptive event (named on slides 2 and 16; not explained in the deck) |
| Customer images | Machine/image copies you create, store, and manage; syllabus block 1 (slide 2), mechanics via snapshots (slides 4-5) |
| Cloud native | The software approach of building, deploying, and managing modern applications in cloud computing environments |
| Immutable infrastructure | Servers unchanged after deployment; need more resources = discard old server, move app to a new one; no manual upgrades, predictable deployment |
| Microservices | Small, independent, loosely coupled components that together form complete cloud-native software; each solves one small problem |
| API | Method two or more programs use to exchange information; says what data is wanted and what results are given, not the steps |
| Service mesh | Software layer in cloud infrastructure managing communication between multiple microservices; adds functions without new code |
| Container | Smallest compute unit in a cloud-native app; packs microservice code + dependencies; runs independent of OS and hardware (on-prem, cloud, or hybrid) |
| Emerging trends (slide 15) | AI/ML expansion; workforce development; research tools (gateways, workbenches, workflows); HPC for humanities |

### 11.2 Mnemonics

- Five native services: **"I Am A Smart Cloud"** = **I**mmutable infrastructure, **M**icroservices, **A**PI, **S**ervice mesh, **C**ontainers.
- Numbers pair: **"1-35 continuous, 1-100 snapshot"** = continuous: 1-second precision / 35 days; snapshot: every 1 hour / 100 years.
- AWS Backup benefits: **"C-A-C"** = Centralize, Automate, Consolidate (no custom scripts, no manual processes).
- Design answer: **"Offsite S3 + Glacier, APIs + SDKs, zero capacity worries."**
- Cloud-native story: **build (microservices + containers) -> connect (API) -> manage (service mesh) -> deploy (immutable infrastructure).**

### 11.3 Quick-reference code block

```
UNIT V (PPT SCOPE) - BACKUP AND RESTORE (6 HOURS)
--------------------------------------------------
AWS Backup      = fully managed; centralize + automate data protection
                  across AWS services, in the cloud AND on premises
Continuous bkp  = full backup first + constant transaction-log backup
                  restore: any chosen time, 1-second precision, max 35 days
PITR restore    = access full backup + replay transaction log to chosen time
Snapshot bkp    = as frequent as every 1 hour; keep up to 100 years;
                  copied as full or incremental backups
Golden rule     = protect resources with BOTH continuous AND snapshot rules
Design approach = AWS = durable OFFSITE storage for on-premises backups
                  Amazon S3 + Amazon S3 Glacier; extensive APIs + SDKs
                  no provisioning / scaling / capacity worries
                  [slide 7 diagram: OCR unclear - fragments: AWS Cloud,
                   Storage Gateway, Amazon S3]
Cloud native    = building + deploying + managing modern apps in cloud envs
                  scalable, flexible, resilient; fast frequent changes
                  without impacting service delivery; competitive advantage
5 native blocks = Immutable infra | Microservices | API | Service mesh |
                  Containers   ("I Am A Smart Cloud")
Immutable infra = servers unchanged after deployment; discard old server,
                  move app to new high-performance server; predictable
Microservices   = small, independent, loosely coupled; one fails, app lives
API             = what data is wanted + what results are given (no steps)
Service mesh    = layer managing microservice-to-microservice communication;
                  extra functions without writing new code
Containers      = smallest compute unit; code + dependencies (resource
                  files, libraries, scripts); OS/hardware independent;
                  deploy on premises, cloud, or hybrid clouds
Trends          = AI/ML expansion | workforce development | research tools:
                  gateways, workbenches, workflows | HPC for humanities
NOT IN DECK     = fog computing, edge computing, infrastructure challenges,
                  fog pros/cons (exam Q9A, Q9B, Q10A, Q10B)
```

---

## 12. Practice questions

### 12.1 MCQs

1. AWS Backup is described as:
   - A) a storage bucket
   - B) a fully-managed service
   - C) an EC2 instance type
   - D) a billing dashboard

2. Continuous backups let you restore within this precision:
   - A) 1 minute
   - B) 1 second
   - C) 1 hour
   - D) 1 day

3. Continuous backups can go back a maximum of:
   - A) 7 days
   - B) 14 days
   - C) 35 days
   - D) 35 months

4. Snapshot backups can be taken as frequently as every:
   - A) minute
   - B) hour
   - C) day
   - D) week

5. Snapshot backups can be stored up to a maximum of:
   - A) 10 years
   - B) 35 years
   - C) 100 years
   - D) 1,000 years

6. A PITR restore works by:
   - A) reinstalling the operating system
   - B) accessing the full backup and replaying the transaction log
   - C) copying the newest snapshot
   - D) rebooting the instance

7. Which services does the deck name for integrating backup approaches via APIs and SDKs?
   - A) EC2 and EBS
   - B) Amazon S3 and Amazon S3 Glacier
   - C) RDS and DynamoDB
   - D) Lambda and SQS

8. The deck recommends protecting resources with:
   - A) snapshot rules only
   - B) continuous rules only
   - C) both continuous and snapshot rules
   - D) no backup rules

9. Cloud native is defined as:
   - A) a hardware appliance
   - B) the software approach of building, deploying, and managing modern applications in cloud computing environments
   - C) an operating system
   - D) a pricing model

10. Immutable infrastructure means servers:
    - A) are upgraded in place
    - B) remain unchanged after deployment; the old server is discarded and the app moves to a new one
    - C) are rebooted daily
    - D) are shared across tenants

11. The "smallest compute unit" in a cloud-native application is a:
    - A) microservice
    - B) container
    - C) node
    - D) cell

12. Which layer manages communication between multiple microservices?
    - A) API gateway
    - B) service mesh
    - C) immutable infrastructure
    - D) PITR

13. An API tells you:
    - A) the steps to achieve the outcome
    - B) what data the microservice wants and what results it can give
    - C) the server's IP address
    - D) the monthly cost

14. Containers package microservices with their:
    - A) code only
    - B) dependencies such as resource files, libraries, and scripts
    - C) physical hardware
    - D) source repositories

15. Which is NOT one of the emerging trends on slide 15?
    - A) AI and ML continue to expand in application
    - B) The cloud offers an opportunity for workforce development
    - C) Beyond science: HPC for humanities
    - D) Blockchain for fog nodes

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Slide 3: "fully-managed service" |
| 2 | B | Slide 4: "within 1 second of precision" |
| 3 | C | Slide 4: "a maximum of 35 days" |
| 4 | B | Slide 5: "as frequently as every hour" |
| 5 | C | Slide 5: "up to a maximum of 100 years" |
| 6 | B | Slide 4: full backup + transaction-log replay |
| 7 | B | Slide 6: S3 and S3 Glacier, APIs and SDKs |
| 8 | C | Slide 5: BOTH continuous and snapshot rules |
| 9 | B | Slide 8 definition |
| 10 | B | Slide 10: discard old, move to new server |
| 11 | B | Slide 14: containers = smallest compute unit |
| 12 | B | Slide 13: service mesh definition |
| 13 | B | Slide 12: what data is wanted, what results are given |
| 14 | B | Slide 14: dependencies - resource files, libraries, scripts |
| 15 | D | Slide 15 lists A, B, C; blockchain/fog never appears |

### 12.2 Short-answer questions (with answers)

**S1. Define the term "backup" and explain its importance in the context of data management (slide 16 Q1).**

Answer: The deck gives no verbatim definition; use the standard one: a backup is a preserved copy of data or resource state kept so the original can be restored after loss, corruption, or disaster.* Importance (from the deck): centralized, automated data protection across AWS services in the cloud and on premises (AWS Backup); removes custom scripts and manual processes; offsite durable storage protects on-premises data; restore points enable recovery to a chosen time.

**S2. What is AWS Backup and what does it centralize? (slide 3)**

Answer: A fully-managed service that centralizes and automates data protection across AWS services, in the cloud, and on premises. You configure backup policies and monitor activity for your resources in one place; it automates and consolidates backup tasks previously done service-by-service and removes custom scripts and manual processes; a few clicks in the console automate policies and schedules.

**S3. Distinguish continuous backups from snapshot backups (slides 4-5).**

Answer: Continuous backups create a full backup then constantly back up transaction logs; you restore by rewinding to a chosen time within 1-second precision, going back a maximum of 35 days. Snapshot backups are taken as frequently as every hour, stored up to 100 years, and can be copied as full or incremental backups. The deck recommends using BOTH rule types because they offer different advantages.

**S4. Explain how a PITR restore works (slide 4).**

Answer: Point-in-time recovery restores a supported resource to a specific time you choose. AWS Backup accesses your full backup and replays the transaction log up to the recovery time you specify - within 1 second of precision, going back a maximum of 35 days.

**S5. Summarize the key principles of creating, storing, and managing customer images (slide 16 Q8).**

Answer: From the deck's mechanics (the syllabus line on slide 2 names the block): create frequent capture points - snapshots as often as every hour; store them durably for the long term - up to 100 years; manage copies as full or incremental backups; keep continuous backups (full + transaction logs) for 1-second-precision PITR within 35 days; and protect resources with both continuous and snapshot rules.

**S6. Define restoration and describe its significance in data recovery (slide 16 Q4).**

Answer: No verbatim definition in the deck; standard meaning: restoration is the process of returning data or a resource to a prior good state from a backup.* Significance (deck mechanics): it lets you rewind a resource to a chosen moment (1-second precision, up to 35 days for continuous backups) by replaying transaction logs, or recover from a snapshot copy - turning backups into actual recovery.

**S7. List the five AWS native services from slide 9 with one line each.**

Answer: Immutable infrastructure - servers unchanged after deployment, replaced rather than upgraded; Microservices - small, independent, loosely coupled components that together form the complete application; API - how programs exchange information (what data is wanted, what results are given); Service mesh - the layer managing communication between microservices, adding functions without new code; Containers - the smallest compute unit, packing microservice code and dependencies, independent of OS and hardware.

**S8. State the four emerging trends from slide 15.**

Answer: (1) AI and ML continue to expand in application; (2) the cloud offers an opportunity for workforce development; (3) building tools for research: gateways, workbenches, and workflows; (4) beyond science: HPC for humanities.

### 12.3 Long-answer questions (with answer pointers)

> **Exam note:** Q9A (challenges to develop EDGE computing infrastructure), Q9B (challenges to develop FOG computing infrastructure), Q10A (challenges to develop CLOUD computing infrastructure), and Q10B (advantages and disadvantages of fog computing) are NOT answerable from this deck - no slide covers them. L1 and L2 below are the closest PPT topics; prepare the fog/edge answers from your other Unit V material.

**L1. Compare and contrast on-premise, cloud, and hybrid deployments in the context of backup and recovery solutions (slide 16 Q5; closest PPT topic to the exam's infrastructure questions).**

Pointers: on-premise = keep local operations but send backups to AWS as durable offsite storage (S3 + Glacier, APIs/SDKs); cloud = AWS Backup centralizes and automates protection across AWS services in the cloud with policies, schedules, and monitoring in one console; hybrid = named in the syllabus line (slide 2) and realizable because containerized apps deploy on premises, on cloud, or on hybrid clouds (slide 14); state honestly that the deck has no separate hybrid-backup slide (slide 7's diagram is OCR-unclear); close with the design benefits: focus on backup and archiving, no provisioning/scaling/capacity worries.

**L2. Explain the role of disaster recovery in the overall backup strategy (slide 16 Q6).**

Pointers: DR is a named syllabus item (slide 2) and review question (slide 16) but has no dedicated slide - say so; build the role from the deck: backups provide the restore points (continuous = 1-second precision/35 days; snapshots = hourly/100 years), offsite S3/Glacier storage provides durability separate from the primary site, and AWS Backup provides the automation that makes recovery repeatable; conclude that backup is the mechanism and DR is the strategy that uses it.

**L3. Describe AWS native services related to backup and restoration (slide 16 Q7).**

Pointers: AWS Backup (fully managed; centralize/automate/consolidate; one console; continuous + snapshot rules); Amazon S3 and S3 Glacier (durable offsite targets, extensive APIs and SDKs); then the five cloud-native building blocks (immutable infrastructure, microservices, API, service mesh, containers) as the services context for modern applications.

**L4. Explain AWS Backup and the benefits of centralized, automated data protection (slide 3).**

Pointers: fully-managed service; centralize and automate across AWS services, cloud and on premises; policies + monitoring in one place; consolidation of service-by-service tasks; no custom scripts or manual processes; a few clicks automate policies and schedules.

**L5. Explain continuous backups and point-in-time recovery - mechanism, precision, and limits (slide 4).**

Pointers: supported in addition to snapshots; mechanism = full backup first, then constant transaction-log backup; restore = rewind to a chosen specific time within 1-second precision, max 35 days; PITR restore = access the full backup and replay the transaction log to the chosen time.

**L6. Explain snapshot backups and why the deck recommends combining both backup types (slides 4-5).**

Pointers: snapshots as frequent as every hour; retention up to 100 years; copies as full or incremental backups; continuous and snapshot backups offer DIFFERENT advantages, hence protect resources with BOTH rules - snapshots give long-lived restore points, continuous backups give fine-grained (1-second) recovery within 35 days.

**L7. Explain what cloud native is and describe the five cloud-native building blocks with their benefits (slides 8-14).**

Pointers: cloud native = building, deploying, and managing modern applications in cloud environments; scalable, flexible, resilient, quick updates, fast frequent changes without impacting service delivery, competitive advantage; then the five blocks table (Section 7): immutable infrastructure (predictable deployments, discard-and-replace), microservices (loosely coupled, fault isolation - app survives one microservice failing), API (information exchange, states what data/results, not steps), service mesh (communication layer, new functions without new code), containers (smallest compute unit, OS/hardware independence, on-prem/cloud/hybrid deployment, dependency packaging).

**L8. Discuss the case studies, best practices, and emerging trends given in the deck (slide 15).**

Pointers: four trends - AI/ML expanding in application; cloud for workforce development; research tools: gateways, workbenches, workflows; HPC beyond science for the humanities; tie to the syllabus phrase "real world examples, latest innovations and trends (futuristic aspect)"; note the slide carried only a link beyond these four lines.

---

## 13. Glossary (Unit 5, PPT scope; starred = standard meaning, not verbatim on slides)

| Term | Meaning |
|---|---|
| Backup | Preserved copy of data/resource state for later restoration (deck block: "Introduction to backup and restoration") |
| Restoration | Recovering data/resources from a backup to a prior good state (deck mechanics: rewind + log replay, snapshot restore) |
| AWS Backup | Fully-managed AWS service centralizing and automating data protection across AWS services, cloud and on premises |
| Continuous backup | Full backup plus continuously backed-up transaction logs |
| PITR | Point-in-time recovery to a chosen time within 1 second, back up to 35 days |
| Snapshot | Backup taken as often as hourly, retained up to 100 years, copied full or incremental |
| Transaction log | Change record replayed over the full backup to reach the chosen restore time |
| Amazon S3 | AWS object storage used for durable backup storage; extensive APIs/SDKs |
| Amazon S3 Glacier | AWS archive storage tier paired with S3 in the backup design slide |
| Offsite storage | Backups held at a separate durable location (AWS) away from on-premises infrastructure |
| Disaster recovery* | Planned restoration of IT service after a disruptive event (named, not explained, in the deck) |
| Customer images | Machine/image copies you create, store, and manage (syllabus block 1) |
| Cloud native | Approach of building, deploying, and managing modern applications in cloud computing environments |
| Immutable infrastructure | Servers unchanged after deployment; replaced, not upgraded; predictable deployments |
| Microservices | Small, independent, loosely coupled components forming complete cloud-native software |
| API | Information-exchange method between programs; declares wanted data and results, not steps |
| Service mesh | Infrastructure layer managing microservice-to-microservice communication; adds functions without new code |
| Container | Smallest compute unit; packs microservice code and dependencies; OS/hardware independent |
| HPC | High-performance computing (slide 15 trend: HPC for humanities) |
| Gateway / workbench / workflow | Research-tool classes named in the trends slide |

---

## 14. Unit 5 checklist (PPT scope)

- [ ] I can state the deck mismatch: slide 1 title "Cloud Fog Edge Computing" vs slide 2+ content "Backup and Restore (6 Hours)".
- [ ] I know Q9A/Q9B/Q10A/Q10B (edge/fog/cloud challenges, fog pros/cons) are NOT in this deck and must be prepared from other material.
- [ ] I can define AWS Backup and its three benefits (centralize, automate, consolidate) and scope (cloud AND on premises).
- [ ] I can explain continuous backups: full backup + transaction logs, 1-second precision, 35-day maximum.
- [ ] I can explain PITR restore: full backup + transaction-log replay.
- [ ] I can list snapshot facts: hourly frequency, 100-year retention, full/incremental copies.
- [ ] I can reproduce the continuous-vs-snapshot comparison table and the "use BOTH rules" recommendation.
- [ ] I can write the on-premise vs cloud vs hybrid backup comparison (slide 16 Q5) within PPT scope.
- [ ] I can explain S3 + S3 Glacier, APIs/SDKs, offsite durability, and "no provisioning/scaling/capacity worries".
- [ ] I can define cloud native and list all five AWS native services ("I Am A Smart Cloud").
- [ ] I can define immutable infrastructure, microservices, API, service mesh, and containers in slide wording.
- [ ] I can name the four emerging trends (AI/ML, workforce development, research tools, HPC for humanities).
- [ ] I can answer all eight of the professor's slide-16 questions using Sections 2-9.
- [ ] I can recall the number pairs 1-35 (continuous) and 1-100 (snapshot) without swapping them.
- [ ] I can point out which terms have no verbatim definition in the deck (backup, restoration, disaster recovery) and give the standard meanings.

---

*End of Unit 5 PPT-based notes. For the fog-computing side of CO5 (exam Q9A, Q9B, Q10A, Q10B), study the separate Unit V fog-computing material - this deck contains none of it.*
