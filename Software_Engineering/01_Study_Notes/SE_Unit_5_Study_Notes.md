# Unit 5: Introduction to Project Planning & Management

**Course:** 23CSE2003 - Software Engineering  
**Unit:** V - Introduction to Project Planning & Management (9 hours) | **CO5: Prepare the SRS, Design document, Project plan and overall management of a given software system**  
**Prepared from:** `SE Unit 5 Detailed Version 2.0.pdf` (17 pages, detailed handout; OCR-extracted) - Prof. Swapnil Patil, Prof. Pratik Kamble + the Odd Sem ESE 2025-26 past paper. Syllabus focus: project planning and management - phases, stakeholders, the management spectrum, scope, decomposition, process/project metrics (size, function, object oriented), risk management, and monitoring.

---

## 0. How to use these notes

1. Sections 1-3 (PM definition + phases, SPM overview, stakeholders) are pure theory - guaranteed short-answer material.
2. Sections 4-6 (management spectrum, scope, decomposition) carry the "explain with a College ERP example" questions - the handout's running example is College ERP, and the papers use Online Voting/GreenCart; the structures transfer directly.
3. Sections 7-11 (metrics) carry the **numerical questions** - learn the formulas: Defect Density, Productivity, VAF, FP = UFP x VAF, LOC = FP x productivity factor, and the six CK metrics.
4. Sections 13-15 (risk management, reactive vs proactive, risk monitoring) answer the 5(b)-style questions ("identify three risks + mitigation").
5. Section 17 quotes the **actual past-paper questions** with answer frameworks; revise with Sections 18-19 and practise with Section 20.

---

## 1. What is project management?

### 1.1 Definition

**Project management** is the **application of knowledge, skills, tools and techniques to project activities to meet project objectives within the agreed constraints**. It is a disciplined approach to **plan, organize, lead and control** a project. It ensures the right deliverable is built in the right way at the right time, balances the competing constraints and expectations of all stakeholders, and helps achieve customer satisfaction and business value.

### 1.2 The five major phases (memorize in order)

| Phase | What happens |
|---|---|
| **1. Initiation** | Identify the need or problem; feasibility study; define objectives; identify stakeholders; **Project Charter approval** |
| **2. Planning** | Define scope; **create WBS**; estimate time, cost, resources; risk identification; communication plan; quality plan |
| **3. Execution** | Acquire resources; **build the product**; team coordination; manage risks/issues; take corrective actions |
| **4. Monitoring & Control** | Track project progress; measure performance; **compare with plan**; manage changes; take corrective actions |
| **5. Closing** | Deliver final product; customer acceptance; documentation; **release resources; lessons learned; project closure report** |

### 1.3 The four constraints (the core challenge)

| Constraint | Meaning |
|---|---|
| **Time** | Project must be completed within the agreed timeline |
| **Cost (Budget)** | Project must be completed within the approved budget |
| **Scope** | All required features and deliverables must be included and unwanted features controlled |
| **Quality** | The product must meet defined quality standards and user expectations |

**Balancing these constraints is the core challenge of project management.**

### 1.4 The nine key areas (knowledge areas)

**Integration, Scope, Time, Cost, Quality, Human Resource, Communication, Risk, Procurement** Management.

### 1.5 Benefits of effective project management

Improved planning and estimation; on-time and within-budget delivery; better resource utilization; improved team performance; reduced risks and uncertainties; increased customer satisfaction; higher quality deliverables; better business outcomes.

**Handout examples:** College ERP (admissions, attendance, exams, fees, placements), Hospital Management (patient records, appointments, billing, pharmacy), Online Shopping (products, cart, payments, orders), Banking Software (net-banking transactions, loans, security).

**In summary:** project management ensures the **right project** is done, the project is **done right**, and value is delivered to stakeholders **on time, within budget and with expected quality**.

---

## 2. Overview of software project management

- **Software project management** is the discipline of **planning, organizing, leading, monitoring and controlling** software projects; it ensures delivery within **scope, time, budget and quality**.

**Key activities:** estimation (time, cost, resources); scheduling and planning; team coordination and leadership; communication management; quality assurance; risk management; monitoring and controlling; deployment and project closure.

**The SPM process cycle:** 1. **Planning** (define scope, goals, resources and schedule) -> 2. **Organizing** (assign roles and responsibilities) -> 3. **Leading / implementation** (guide the team, address issues, manage changes) -> 4. **Monitoring & controlling** (measure performance, correct deviations) -> 5. **Closing** (hand over, lessons learned).

**Applied to a College ERP project:** Requirement Gathering -> Planning & Estimation -> Development -> Testing -> Deployment -> Maintenance.

**Tagline (quote in answers):** deliver the right software, to the right customer, at the right time, within budget and with high quality.

---

## 3. Stakeholders

### 3.1 Who they are

**Stakeholders** are the individuals, groups or organizations that are **affected by or can affect** the software project. They have different expectations, responsibilities and levels of influence. They include clients, end users, project manager, developers, testers, analysts, vendors and management.

### 3.2 Types

| Internal (inside the organization) | External (outside the organization) |
|---|---|
| Project Manager, Developers, Testers/QA, Business Analysts, Database Designer/Administrator, System Architect, Top Management, Investors/Shareholders | Clients/Customers, End Users, Vendors/Suppliers, Regulatory Bodies, Society/Public, Other Third Parties |

### 3.3 Roles, responsibilities and expectations

| Stakeholder | Primary responsibilities | Key expectations |
|---|---|---|
| Client / Customer | Provide requirements, fund the project, give feedback | Value for money, quality, timely delivery, good support |
| Project Manager | Plan, organize, monitor, control the project | Project success, team cooperation |
| Developers | Implement the system | Clear requirements and specifications, stable scope |
| Testers / QA | Test the system, report defects, ensure quality | Stable build, test environment |
| Vendors / Suppliers | Provide tools, hardware, software, services | Clear requirements, timely payments |
| Top Management | Provide vision, resources, strategic direction | Return on investment, timely delivery |

### 3.4 Influence vs interest matrix (draw this)

| | **Low interest** | **High interest** |
|---|---|---|
| **High influence** | **Keep satisfied** (e.g., top management, investors) | **Manage closely** (e.g., client, project manager) |
| **Low influence** | **Monitor** (e.g., vendors) | **Keep informed** (e.g., end users, testers) |

### 3.5 Why stakeholder management matters

Ensures clear communication and collaboration; helps understand real needs and expectations; reduces conflicts and misunderstandings; improves decision making; increases the project success rate.

**Handout examples:** College ERP - students, faculty, admin, accounts, management, IT staff; Hospital - doctors, patients, admin, pharmacy/labs; Online Shopping - customers, business owners, payment gateway, delivery partners; Banking - customers, operations team, regulators.

---

## 4. The management spectrum (Pressman)

According to **Roger S. Pressman**, effective software project management is guided by **four key dimensions: People, Product, Process and Project**. Together they ensure successful software development.

| Dimension | Focus | Key activities |
|---|---|---|
| **People** | The most important asset - who builds | Team building; human-resources management; training and development; motivation and leadership; communication |
| **Product** | What is being built | Define objectives; gather requirements; define features and constraints; quality expectations |
| **Process** | The way software is built | Framework activities, tasks, milestones, work products; quality assurance and change control; standards and coding guidelines; select methodology (Agile/Waterfall); tools and technologies |
| **Project** | Planning and controlling the work | Resource allocation; risk management; schedule; monitoring and control |

**College ERP application:** People - developers, testers, analysts, DBAs, UI designers, project manager, support staff. Product - modules: Admissions, Attendance, Exams, Fees, Library, Hostel, Placement. Process - Agile methodology, coding standards. Project - Git, CI/CD pipeline, Gantt chart, sprint planning, budget tracking, progress reports, quality audits.

**Why it matters:** provides a balanced view of all factors; enhances productivity and quality; helps planning and decision making; reduces risks and project failures; improves communication and coordination; increases customer satisfaction.

**Key takeaway:** successful projects happen when the four dimensions are **managed in harmony** - ignoring any one dimension affects overall success.

---

## 5. Software scope

### 5.1 What scope is

**Software scope** is a clear description of **what the software project will and will not deliver**. It includes all the features, functions, requirements, constraints, assumptions and deliverables of the project. A well-defined scope **prevents uncontrolled requirement changes and improves estimation**.

**Why define scope (6):** prevents **scope creep** (uncontrolled changes); helps accurate estimation of time and cost; improves planning, scheduling and resource allocation; enhances communication with stakeholders; helps measure project performance; ensures successful delivery.

### 5.2 The six components of scope

| # | Component | Meaning |
|---|---|---|
| 1 | **Features / functional requirements** | The specific functions the software must provide (incl. user roles and permissions) |
| 2 | **Non-functional requirements** | Usability, reliability, performance, security, etc. |
| 3 | **Constraints** | Policies, regulations, budget, timeline, technology limits |
| 4 | **Deliverables** | Final products, documents, modules, reports, interfaces |
| 5 | **Assumptions** | Factors assumed to be true for planning |
| 6 | **Exclusions (out of scope)** | Features or requirements explicitly NOT part of the project |

### 5.3 Scope creep

**Scope creep** occurs when the project scope increases without control (uncontrolled requirement changes). Consequences: **cost overrun, delays, quality issues, team stress, customer dissatisfaction**. The scope process: **Plan Scope -> Collect Requirements -> Define Scope (scope statement) -> Validate Scope -> Control Scope**.

### 5.4 Sample scope statement (memorize the structure)

> "This project aims to develop a College ERP system that automates core academic and administrative processes such as admissions, attendance, examinations, fees, library and placements. The system will be web-based with role-based access. The project will be delivered within 9 months and the budget is Rs. 25 Lakhs."
> **In scope:** admissions, attendance, examinations, fees, library. **Out of scope:** transport management, payroll management, mobile app (phase-2), third-party integration (e.g., social media).

**Handout examples:** Hospital Management includes patient registration and reports, excludes payroll/HR; Online Shopping excludes ads and social media; Banking includes accounts and transactions, excludes investment advice and insurance.

**Best practices:** document scope clearly and get **formal approval**; review and update scope regularly; handle changes through a **change control process**.

---

## 6. Decomposition: problem and process

### 6.1 Problem decomposition

**Problem decomposition** means breaking a large, complex system into **smaller, manageable modules**; each module handles a specific function and can be designed, developed, tested and maintained independently.

**Benefits:** easier to understand; reduces complexity; improves team productivity; enables **parallel development** by teams; better estimation; better maintainability; customer satisfaction; enhances software quality.

**College ERP modules:** Admission (online application, document verification, admission confirmation), Fees (fee collection, receipts, dues/fines, reports), Attendance (biometric, leave management, reports, alerts), Examination (hall tickets, marks entry, result processing, grade reports), Library (issue/return, fine management, stock reports), plus Hostel, Placement, Transport, Inventory and Reports. Similar module splits: Hospital (OPD, IPD, billing, pharmacy, lab, inventory), Online Shopping (user, products, cart, payment, order, shipping, returns), Banking (customer, account, transactions, loans, cards, reports, security, compliance).

### 6.2 Process decomposition

**Process decomposition** breaks the software development process into a **sequence of well-defined stages**, each with defined activities and a deliverable:

| Stage | Key activities | Deliverable |
|---|---|---|
| **Requirements** | Gather requirements; analyze feasibility; define scope; create SRS | **SRS Document** |
| **Design** | System architecture; database design; UI/UX design; module design | **Design Document** |
| **Coding** | Code implementation; follow standards; code reviews; unit testing | **Source Code** |
| **Testing** | Test planning; test case design; execution; defect reporting | **Test Report** |
| **Deployment** | Environment setup; release build; deployment; user training | **Deployed System** |
| **Maintenance** | Updates; enhancements; performance tuning; support | **Updated System** |

Proper process decomposition ensures **discipline, trackability, quality control and timely delivery**.

---

## 7. Process & project metrics

### 7.1 What metrics are

**Metrics** are **quantitative measures** used to evaluate the efficiency, quality and progress of a software process and a software project. They give objective data for estimating, monitoring, controlling, correcting and improving.

| | **Process metrics** | **Project metrics** |
|---|---|---|
| Measure | Characteristics of the development **process** | Performance of the **project** |
| Focus | Quality and performance | Cost, time, productivity, defects |
| Examples | Defect density, review effectiveness | Effort, cost variance, schedule variance |
| Help in | Improving the process | Tracking project status and progress |

**Where collected:** requirements documents, code modules, reports (static analysis, reviews, testing).

### 7.2 Key project metrics (with formulas)

| Metric | Description / formula | What it indicates |
|---|---|---|
| **Effort Variance (EV)** | Difference between planned and actual effort | Over- or under-estimation of effort |
| **Schedule Variance (SV)** | Difference between planned and actual schedule | Ahead of / behind schedule |
| **Cost Variance (CV)** | Planned budget vs actual cost | Budget adherence |
| **Defect Density** | Number of defects / KLOC | Quality of the product (lower is better) |
| **Productivity** | Size (KLOC or FP) / Person-Months | How efficiently the team produces software |
| **Test Effectiveness** | Percentage of defects detected during reviews/testing | Effectiveness of the process in removing defects early |

**How used in a project (cycle):** Plan -> Collect -> Analyze -> Act -> Monitor (repeat). The handout's dashboard example tracks effort variance, schedule variance, cost variance, defect density and defect trend (last 6 weeks), plus an effort distribution across planning, analysis, development, testing and monitoring.

**Benefits:** objective visibility into quality, productivity, cost and schedule; early detection of problems and risk; supports data-driven decision making.

---

## 8. Size-oriented metrics (LOC-based)

- Size-oriented metrics measure the software **after implementation** using **Lines of Code (LOC)**; they help evaluate productivity, quality and maintenance effort, and give a **fact-based view** for controlling size, cost and quality.

| Metric | Formula | Measures |
|---|---|---|
| **Size** | KLOC (thousands of lines of code) | Actual size of the software |
| **Productivity** | KLOC / Person-Months (i.e., LOC per PM) | Output produced per unit of effort |
| **Defect Density** | Defects found / KLOC | Quality (defects per unit size) |
| **Maintenance Effort** | Effort (person-months) to modify or support | Maintainability cost |
| **Effort-for-Size Ratio** | Effort / KLOC | Effort required per unit of size |

**Illustrative handout table (College ERP modules):** modules such as Admission, Attendance and Examination are listed with their KLOC, defects, effort (person-months) and computed productivity/defect-density values (e.g., Admission: 12 KLOC, productivity 2.00, defect density 2.00).

**Benefits:** measure actual project size and effort accurately; estimate future projects; track quality through defect density; plan maintenance and support; historical data for improvement and benchmarking.

---

## 9. Function-oriented metrics (Function Points)

- **Function Points (FP)** estimate software size from the **functionality delivered to the user** - independent of programming language or technology, so they work **early, before coding begins**.

### 9.1 The five FP components (count each, weight each)

| Component | Description | Weights (Simple/Average/Complex) |
|---|---|---|
| **EI** - External Input | Data entered by the user / from outside | 3 / 4 / 6 |
| **EO** - External Output | Data sent out of the system (reports, screens) | 4 / 5 / 7 |
| **EQ** - External Inquiry | Simple query/request-response | 3 / 4 / 6 |
| **ILF** - Internal Logical File | Data stored inside the system | 7 / 10 / 15 |
| **EIF** - External Interface File | Data shared with other systems | 5 / 7 / 10 |

(Standard weights as used in the handout's example.) **Total Unadjusted Function Points (UFP)** = sum of all weighted counts.

### 9.2 The adjustment and final formula

- **Value Adjustment Factor (VAF) = 0.65 + (0.01 x Sum(Fi))**, where Fi are ratings for the **14 general system characteristics**.
- **FP = UFP x VAF**

### 9.3 Worked example (from the handout)

```text
Component counts weighted across the five types  ->  UFP = 261
Sum of the 14 general system characteristics     ->  Sum(Fi) = 28
VAF = 0.65 + (0.01 x 28) = 0.65 + 0.28 = 0.93
FP  = UFP x VAF = 261 x 0.93 = 242.73  ~=  243 FP
```

**Why FP matters:** estimates size **before** development (user-view counts come from requirements); technology independent; lets you compare projects across languages; supports better planning and quality.

---

## 10. Reconciling LOC & FP

| Aspect | **LOC** | **FP** |
|---|---|---|
| Measures | Size of the software | Functionality delivered |
| Perspective | **Internal (developer view)** | **External (user view)** |
| Available | **After coding** | **During requirements (early)** |
| Phase | Later phase | Early phase |
| Language dependency | **Highly dependent** on programming language | **Independent** of language/technology |
| Used for | Productivity, quality, maintenance metrics | Estimation, planning, effort calculation |
| Consistency | Varies with coder's style and language | More consistent and standardized |
| Example metrics | KLOC, LOC/PM | UFP, VAF, FP/PM |

**Why use both:** LOC measures actual size and productivity after coding; FP enables estimation before it; combining them gives better planning control, benchmarking, quality analysis and productivity improvement.

**Conversion between them:** **LOC = FP x Productivity Factor** (LOC per FP, language-specific). Indicative factors from the handout: Java about **40 LOC/FP**, Python 25-40, C#/.NET 35-50, low-code 10-20 - with the caveat that actual values depend on team skills, tools, complexity and standards (lower-level languages need far more LOC per FP).

**Worked example (from the handout):**

```text
Estimated FP                    = 250
Technology                      = Java (productivity factor 40 LOC/FP)
Estimated LOC = 250 x 40        = 10,000 LOC
Actual LOC (after coding)       = 9,200
Effort                          = 18 Person-Months
Productivity = 9,200 / 18       ~= 511 LOC/PM
```

**Two lines to quote:** "FP ensures we build the **right product**; LOC ensures we build the **product right**." and "Function Points help us estimate what needs to be built, while Lines of Code help us measure what has been built."

---

## 11. Object-oriented metrics (the CK suite)

- **OO metrics** measure **design quality** based on classes and their relationships - complexity, coupling, cohesion and maintainability. They identify complex or risky classes early, improve maintainability, and support better estimation.

| Metric | Full name | Formula / meaning | Good design |
|---|---|---|---|
| **WMC** | Weighted Methods per Class | Sum of the complexity (or weight) of each method | **Low** WMC (simple class) |
| **DIT** | Depth of Inheritance Tree | Longest path from the class to the root class | Shallow-ish hierarchy (low DIT) |
| **CBO** | Coupling Between Objects | Number of classes coupled to this class | **Low** CBO (low coupling) |
| **RFC** | Response For a Class | Number of methods that can execute in response to a message received by an object | **Low** RFC |
| **LCOM** | Lack of Cohesion in Methods | Degree to which methods are unrelated: P - Q, where P = method pairs **not** sharing an instance variable, Q = pairs **sharing** one | **Low** LCOM (high cohesion) |
| **NOC** | Number of Children | Number of immediate subclasses | Depends on context |

**Worked class example (from the handout):** class **Student** with methods register(), updateProfile(), calculateGrade() -> **WMC = 3** (good, low complexity). Student **extends Person extends Object** -> **DIT = 2** (shallow hierarchy, good). Student **uses** Course, Enrollment, Fee, Result -> **CBO = 4** (good, low coupling). **RFC = 7**. Student has no subclasses -> **NOC = 0**.

**Applications (handout):** College ERP - Student, Course, Fee, Exam, Library, Placement classes; Hospital - Patient, Doctor, Appointment, Bill; Online Shopping - User, Product, Cart, Order, Payment, Shipping; Banking - Account, Transaction, Loan, Customer, Branch. Applying the metrics keeps **low coupling between modules and high cohesion within classes**, building reusable and scalable systems.

---

## 12. Factors influencing project management

Project success depends on multiple internal and external factors; managing them well delivers the right software on time, within budget and with high quality.

| # | Factor | Why it matters |
|---|---|---|
| 1 | **Clear / well-defined requirements** | Stability avoids rework and delays |
| 2 | **Skilled workforce** | Experienced, competent team improves productivity and quality |
| 3 | **Communication** | Effective, continuous communication keeps everyone aligned |
| 4 | **Customer involvement** | Active participation keeps the product on real needs |
| 5 | **Organizational support** | Management policies and resources ensure stability |
| 6 | **Budget** | Adequate, realistic budget enables growth and stability |
| 7 | **Leadership** | Strong leadership provides direction and decision making |
| 8 | **Appropriate tools, platforms and technologies** | Right technology increases efficiency and reliability |

(A realistic **schedule** is folded into the same picture - timelines and planning ensure timely delivery.)

| Positive impact when managed | What can go wrong if ignored |
|---|---|
| Better planning and estimation | Unstable requirements -> frequent changes, rework, delays |
| Higher quality product | Poor communication -> misunderstandings, conflicts, delays |
| On-time delivery | Unskilled team -> low productivity, more defects |
| Reduced risks and rework | No customer involvement -> product misses real needs |
| Greater customer satisfaction | Wrong technology -> performance issues, high maintenance cost |
| | Poor leadership -> low motivation, unclear goals |

**Best practices:** gather clear and complete requirements upfront; choose the right methodology (Agile/Waterfall); select the right technology and tools; prepare a realistic budget and timeline; involve customers throughout the project; ensure strong leadership and decision making; provide organizational support (training, resources, culture).

---

## 13. Risk management

### 13.1 Definitions

- **Risk management** is the **systematic process of identifying, analyzing, evaluating and controlling uncertainties** that may affect a software project's objectives - time, cost, scope and quality.
- A **risk** is an **uncertain event or condition** that, if it occurs, has a **positive or negative impact** on project objectives.

**Why it matters:** improves planning and decision making; reduces failures and losses; ensures timely delivery and quality; increases customer confidence and satisfaction.

### 13.2 Risk categories

| Category | Examples |
|---|---|
| **Technical** | Technology changes, integration issues, performance problems |
| **Schedule** | Delays in deliverables that may delay the project schedule |
| **Resource / People** | Lack of skilled people, staff turnover |
| **Scope / Requirements** | Requirement changes, unclear scope |
| **Security** | Data breaches, unauthorized access |
| **Business / Budget** | Budget overrun, compliance, low customer trust |

### 13.3 The risk management process (5 steps)

1. **Identify risks** - find all possible risks (brainstorming, checklists, expert judgment).
2. **Analyze risks** - assess each risk using **probability and impact**.
3. **Prioritize risks** - rank them using a **risk matrix** to focus on critical ones.
4. **Plan response** - define **mitigation strategies** and **contingency plans**.
5. **Monitor & control** - track risks regularly and update plans when required.

### 13.4 Risk assessment: probability x impact

Score = **probability x impact**. Bands from the handout:

| Score | Level | Action |
|---|---|---|
| 17-25 | **Very High** | Act immediately; escalate to management |
| **9-16** | **High** | **Plan mitigation and closely monitor** |
| **4-8** | **Medium** | Plan mitigation; accept with monitoring |
| **1-3** | **Low** | Accept; no immediate action needed |
| <1 | Very Low | Accept; no action needed |

### 13.5 The four risk response strategies

| Strategy | Meaning | Example |
|---|---|---|
| **Avoid** | Change the plan or approach to eliminate the risk | Use a **proven technology** instead of a new, untested one |
| **Mitigate / Reduce** | Reduce the probability or impact of the risk | Extra testing, training, reviews |
| **Transfer** | Shift the risk to a third party | Insurance, outsourcing, contracts |
| **Accept** | Acknowledge the risk and monitor it | Keep contingency reserves |

### 13.6 The risk register (structure + example rows)

Register fields: **Risk ID, description, category, probability, impact, score, level, mitigation plan, contingency plan, owner, status**.

| Risk | Category | P | I | Score | Level | Mitigation | Contingency | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|
| Delay in requirements (instability) | Requirements | 4 | 4 | 16 | High | Early meetings, workshops, SRS validation | Adjust timeline | Project Manager | Open |
| Technology integration issue | Technical | 3 | 3 | 9 | High | Regular consulting, early prototypes | Add scope buffer / change plan | Tech Lead | Open |
| Faculty / SME unavailability (ERP) | Resource | 3 | 3 | 9 | High | Early involvement of IT team and departments | Use standard processes and documentation | Project Manager | Open |
| Payment gateway failure (shopping) | Technical | 2 | 4 | 8 | Medium | Integrate **multiple gateways** | Automatic failover and refund process | Integrations Team | Open |
| Security vulnerabilities / data breach | Security | 2 | 5 | 10 | High | Regular security testing and patches | Backup recovery, incident response | Security Lead | Open |

**Per-system risk examples (handout):** College ERP - schedule delay in data migration, budget overrun, faculty availability, student-data privacy. Hospital - approval delays, doctor/SME availability, patient-data leakage. Online Shopping - release delays, compliance, cyber attacks. Banking - regulatory approval, low customer trust/compliance, breaches.

**Best practices:** identify risks **early and continuously**; involve the **entire team** in identification; review and update risks regularly; **document everything in the risk register**.

**Tagline:** **Identify + Analyze + Plan + Monitor = Deliver Successfully.**

---

## 14. Reactive vs proactive strategies

- In project management we can either **react to problems after they occur (Reactive)** or **identify and prevent them in advance (Proactive)**. Proactive strategies focus on planning, risk identification, monitoring and continuous improvement - leading to better quality, lower cost and successful delivery.

**Reactive examples (handout):** fixing admission errors **after** complaints; generating reports after last-minute requests; handling long wait times **after** patient complaints; handling security issues **after** an attack; changing requirements after rejection; solving performance issues after launch; addressing security breaches after incidents.

**Proactive examples:** conducting requirement reviews early; identifying risks and preparing mitigation plans in advance; early reviews and quality checks; monitoring performance and security 24/7; regular security audits and compliance checks; maintaining systems, backups and IT support; analyzing patient flow and planning appointments.

| Aspect | Reactive strategy | Proactive strategy |
|---|---|---|
| Approach | Responds **after** problems occur | Identifies and prevents problems **before** they occur |
| Planning | Little or no planning; ad-hoc | Detailed planning, risk analysis and monitoring |
| Cost | Higher - fixing problems | **Lower cost through prevention** |
| Outcome | Unpredictable results, more failures | **Predictable success, better outcomes** |
| Motto | **Fix the problem** | **Prevent the problem** |

**How the proactive strategy works:** start planning as early as possible; identify risks early; create mitigation plans; monitor progress using metrics and dashboards; learn from past projects and improve continuously.

**Key takeaway:** "Proactive today, successful tomorrow."

---

## 15. Risk monitoring

- **Risk monitoring** is the **continuous process of tracking identified risks, reviewing mitigation plans, updating the risk register and communicating risk status** throughout the project lifecycle. It is **not a one-time activity**: it ensures new risks are detected early, existing risks are controlled, and project objectives are protected.

### 15.1 The risk monitoring process (6 steps)

1. **Review risks** - conduct regular risk review meetings.
2. **Track & measure** - monitor **trigger conditions** for each risk; compare planned vs actual risk status.
3. **Check mitigation** - verify the effectiveness of mitigation plans.
4. **Update register** - identify new risks and add them; update existing entries.
5. **Communicate** - escalate **high/critical risks** to management; inform stakeholders.
6. **Take action** - implement corrective and improvement actions.

**Benefits:** early detection of potential problems; better decision making; reduced impact of negative events; keeps the project within scope, time, cost and quality.

**Key takeaway:** "Monitor today, control tomorrow, deliver successfully!"

---

## 16. Master summary table

| Topic | Core idea | Exam hook |
|---|---|---|
| Project management | Knowledge, skills, tools, techniques -> objectives within constraints | 5 phases; 4 constraints; 9 knowledge areas |
| SPM cycle | Plan -> Organize -> Lead -> Control -> Close | ERP: requirements -> planning -> development -> testing -> deployment -> maintenance |
| Stakeholders | Anyone affecting or affected by the project | Internal vs external; influence-interest matrix |
| Management spectrum | People, Product, Process, Project (Pressman) | People are the most important asset |
| Scope | What will and will not be delivered | 6 components; scope creep; scope statement |
| Problem decomposition | Split system into modules | College ERP: admission, fees, attendance, exam, library |
| Process decomposition | Split lifecycle into stages + deliverables | SRS -> Design Doc -> Source Code -> Test Report -> Deployed -> Updated |
| Metrics | Quantitative measures of process and project | EV, SV, CV, defect density, productivity, test effectiveness |
| Size-oriented (LOC) | Size after coding; developer view | Productivity = KLOC/PM; defect density = defects/KLOC |
| Function-oriented (FP) | Functionality from the user view; early estimation | 5 components; UFP; VAF = 0.65 + 0.01 Sum(Fi); FP = UFP x VAF |
| LOC vs FP | Estimate vs measure; right product vs product right | LOC = FP x productivity factor |
| OO metrics (CK) | Design quality via classes | WMC, DIT, CBO, RFC, LCOM, NOC - low is good (NOC contextual) |
| Success factors | 8 factors (requirements, team, communication, customer, support, budget, leadership, tools) | What-goes-wrong table |
| Risk management | Identify -> Analyze -> Prioritize -> Plan -> Monitor | Risk = P x I; avoid/mitigate/transfer/accept; risk register |
| Reactive vs proactive | Fix after vs prevent before | Comparison table; "proactive today, successful tomorrow" |
| Risk monitoring | Continuous tracking + register updates + escalation | 6 steps; "monitor today, control tomorrow" |

---

## 17. Exam pattern and scenario frameworks (from the past papers)

### 17.1 The observed pattern

- Paper format: **case study up front**, then per unit **3 sub-questions (a/b/c), 5 marks each, attempt any two**; paper total 50 marks; **open book**.
- Unit 5 anchors on the case study (Online Voting System / GreenCart in 2025-26). Note: **Unit 5 was not asked in the 2024-25 paper** (that paper covers Units 1-4) - so the 2025-26 questions are your primary pattern.

### 17.2 Actual Unit 5 questions asked (Odd Sem ESE 2025-26, verbatim)

- **5(a)** Multiple Choice Question (answer all the below - 1 mark each): 1. Which feature best explains how GreenCart minimizes stockouts for popular items? (a. Weekly manual stock audits b. Fixed reorder schedules set quarterly c. Customer surveys about desired products d. **Real-time inventory sync across warehouses**) 2. What is the primary purpose of GreenCart? (a. Online payment processing b. Social media management c. **Smart grocery delivery and inventory management** d. Travel booking) 3. Who is responsible for managing inventory in the GreenCart system? (A. Customer B. **Store Owner** C. Supplier D. Delivery Driver) 4. Which GreenCart feature allows customers to see which products are available instantly? (A. Manage Inventory B. Automate Restocking C. **Browse Real-Time Stock** D. Place Orders) 5. What does GreenCart use to ensure stores are replenished with goods automatically? (A. Manual ordering B. **Automate Restocking** C. Online surveys D. Price comparison) (Applying, CO4, 5M)
- **5(b)** Identify three key risks associated with the development of the online voting system. For each risk, propose mitigation strategies. (Analyzing, CO4, 5M)
- **5(c)** Recommend project management tools and techniques for tracking the progress of the software development. Explain why these tools are suitable for the project. Consider any of the two scenarios: 1. Online Voting system of university. 2. GreenCart online grocery shop. (Evaluating, CO4, 5M)

### 17.3 Answer frameworks

**Framework A - "Identify three risks + mitigation" (5 marks):**

```text
For each risk (aim for different categories):
1. Name the risk + category (technical / schedule / resource / security / business).
2. Why it matters for THIS scenario (one line tied to the case study).
3. Probability x Impact -> score -> level (use the matrix, e.g. 4x4=16 High).
4. Mitigation (reduce probability/impact) + contingency (plan B).
Voting-system risks that score well: security breaches/data privacy (mitigate:
encryption, secure authentication, regular security testing; contingency:
incident-response plan), requirement changes near election deadlines
(mitigate: freeze scope, change control; contingency: phased delivery),
traffic/availability at peak voting (mitigate: load testing, scalable
hosting; contingency: failover servers), staff/expertise shortage
(mitigate: training, proven technology).
```

**Framework B - "Recommend PM tools and techniques" (5 marks):**

```text
1. Pick 3-4 tools/techniques and map each to a tracking need:
   Gantt chart / CPM -> schedule and dependencies; Agile board (sprints,
   daily standup, burndown) -> iterative progress; Git + CI/CD -> code
   progress and quality; metrics dashboard (EV, SV, CV, defect density)
   -> objective status; risk register + review meetings -> risk control.
2. Justify each against the scenario's constraints (security deadline,
   peak-load reliability, budget).
3. Close with the monitoring loop: plan -> collect -> analyze -> act ->
   monitor.
```

**Framework C - "Plan this project end-to-end" (5 marks):**

```text
Scope statement (in/out of scope, like the College ERP sample) -> WBS ->
estimates (FP early, LOC after coding) -> schedule (Gantt, milestones) ->
risk register (top risks + mitigation) -> tracking (metrics + meetings) ->
closure (acceptance, lessons learned). Name the five PM phases explicitly.
```

**Framework D - "MCQ cluster on the given scenario" (5 x 1 mark):**

```text
Read the case study twice before answering; the answer is usually a
feature or actor named in the text (e.g., "real-time inventory sync",
"Automate Restocking", "Store Owner"). Do not import outside assumptions.
```

---

## 18. Common exam mistakes

1. Writing only three PM phases - there are **five**: Initiation, Planning, Execution, Monitoring & Control, Closing.
2. Putting the **Project Charter** in Planning - it is approved during **Initiation**.
3. Saying the WBS is created during Execution - **create WBS** is a Planning activity.
4. Listing only Time/Cost as constraints - the handout's four are **Time, Cost, Scope, Quality** (balancing them is the core challenge).
5. Naming fewer than nine knowledge areas - Integration, Scope, Time, Cost, Quality, Human Resource, Communication, Risk, Procurement.
6. Attributing the management spectrum to the wrong author - it is **Roger S. Pressman**, and the four dimensions are **People, Product, Process, Project** (People = the most important asset).
7. Mixing the influence-interest quadrants - High/High = **manage closely**, High/Low = **keep satisfied**, Low/High = **keep informed**, Low/Low = **monitor**.
8. Forgetting **exclusions** and **assumptions** among the six scope components (features, NFRs, constraints, deliverables, assumptions, exclusions).
9. Saying scope creep only means "new features" - it is **uncontrolled scope increase**, with cost overrun, delays, quality issues, team stress and customer dissatisfaction as consequences.
10. Confusing process metrics with project metrics - process = quality/performance of the **process** (defect density, review effectiveness); project = cost/time/productivity of the **project** (EV, SV, CV).
11. Misquoting formulas: Defect Density = **defects/KLOC**; Productivity = **KLOC (or FP) per Person-Month**; VAF = **0.65 + 0.01 x Sum(Fi)**; **FP = UFP x VAF**; **LOC = FP x productivity factor**.
12. Forgetting there are **five** FP components (EI, EO, EQ, ILF, EIF) and that FP is **language-independent** and usable **before coding**.
13. Mixing up CK metrics: CBO = **coupling**, LCOM = **lack of cohesion** (high = bad), RFC = methods executed **in response to a message**, DIT = **inheritance depth**, WMC = **weighted methods**, NOC = **children** (context-dependent).
14. Claiming high LCOM or high CBO is good - good design is **low** coupling and **low** LCOM.
15. Risk score = **probability x impact**; quoting the wrong band - **9-16 = High** (plan mitigation and closely monitor), 4-8 = Medium, 1-3 = Low (accept).
16. Naming only "avoid" and "mitigate" as responses - there are four: **Avoid, Mitigate/Reduce, Transfer, Accept**.
17. Confusing risk monitoring with risk planning - monitoring is the **continuous** tracking loop (review, track, check mitigation, update register, communicate, act).
18. Describing proactive strategy as "responding faster" - proactive means **preventing before occurrence** (planning, early reviews, 24/7 monitoring); reactive is fixing after.

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Project management | Knowledge, skills, tools, techniques applied to project activities to meet objectives within agreed constraints |
| Five PM phases | Initiation -> Planning -> Execution -> Monitoring & Control -> Closing |
| Project charter | Approval document marking the formal start of the project (Initiation) |
| WBS | Work Breakdown Structure - hierarchical split of work (Planning) |
| Four constraints | Time, Cost, Scope, Quality - balancing them is the core challenge |
| Nine knowledge areas | Integration, Scope, Time, Cost, Quality, HR, Communication, Risk, Procurement |
| SPM | Discipline of planning, organizing, leading, monitoring, controlling software projects |
| Stakeholder | Anyone affected by or able to affect the project |
| Influence-interest matrix | Manage closely / Keep satisfied / Keep informed / Monitor |
| Management spectrum | Pressman's four dimensions: People, Product, Process, Project |
| Software scope | Clear statement of what the project will and will not deliver |
| Scope components | Features, NFRs, constraints, deliverables, assumptions, exclusions |
| Scope creep | Uncontrolled scope increase -> cost overrun, delays, quality issues |
| Problem decomposition | Split system into independently buildable modules |
| Process decomposition | Split lifecycle into stages, each ending in a deliverable |
| Metrics | Quantitative measures of process efficiency and project progress |
| Effort / Schedule / Cost variance | Planned vs actual effort / schedule / budget differences |
| Defect density | Defects per KLOC |
| Productivity | KLOC (or FP) per Person-Month |
| Test effectiveness | Percentage of defects caught during reviews/testing |
| Size-oriented metrics | LOC-based measures taken after implementation |
| Function points | User-view functionality measure: EI, EO, EQ, ILF, EIF weighted and summed |
| UFP / VAF / FP | Unadjusted FP / 0.65 + 0.01 x Sum(Fi) / FP = UFP x VAF |
| LOC vs FP | Developer view after coding vs user view for early estimation; LOC = FP x factor |
| WMC / DIT / CBO / RFC / LCOM / NOC | CK suite: method weight, inheritance depth, coupling, response set, non-cohesive method pairs, children |
| Risk | Uncertain event/condition with positive or negative impact on objectives |
| Risk management process | Identify -> Analyze -> Prioritize -> Plan response -> Monitor & control |
| Risk score | Probability x Impact (9-16 = High) |
| Response strategies | Avoid, Mitigate/Reduce, Transfer, Accept |
| Risk register | Document of risks: description, P, I, score, mitigation, contingency, owner, status |
| Reactive strategy | Respond after problems occur (fix the problem) |
| Proactive strategy | Prevent problems before they occur (plan, identify risks, monitor) |
| Risk monitoring | Continuous tracking of risks, mitigation effectiveness, register updates, escalation |
| Trigger condition | Early-warning signal that a risk is about to materialize |

### 19.2 Mnemonics

- PM phases: **"I Plan Every Monday Carefully"** = Initiation, Planning, Execution, Monitoring & Control, Closing.
- Constraints: **"TCSQ"** - Time, Cost, Scope, Quality.
- Knowledge areas (9): **"I Still Think Can Quality Help Customer Risk Procurement."**
- Spectrum: **"4P"** - People, Product, Process, Project (Pressman).
- Scope components: **"FNC-DAX"** - Features, NFRs, Constraints, Deliverables, Assumptions, eXclusions.
- FP components: **"I OQ IF EF"** = EI, EO, EQ, ILF, EIF.
- CK suite: **"Where Did Our Red Lollipops Come?"** = WMC, DIT, CBO, RFC, LCOM, (N)O... no - use: **"W-D-C-R-L-N: We Don't Couple Randomly, Let's Cohere Now."**
- Risk responses: **"AMTA"** - Avoid, Mitigate, Transfer, Accept.
- Risk process: **"IAPM"** - Identify, Analyze, Prioritize, Monitor (+"Plan" between prioritize and monitor: **I-A-P-P-M**).
- Monitoring steps: **"Review, Track, Check, Update, Communicate, Act."**

### 19.3 Quick reference

```text
Phases    : Initiation (charter) > Planning (WBS, estimates) > Execution
            > Monitoring & Control > Closing (lessons learned)
Constraints: Time | Cost | Scope | Quality      Areas: 9 (Integration..Procurement)
Stakehold.: internal (PM, devs, testers, mgmt) vs external (clients, users,
            vendors, regulators) | matrix: closely/satisfied/informed/monitor
Spectrum  : People (asset #1) | Product | Process | Project  (Pressman)
Scope     : 6 components | creep = uncontrolled growth | statement: in-scope,
            out-of-scope, 9 months, Rs. 25 Lakhs (ERP sample)
Decompose : problem -> modules (ERP: admission/fees/attendance/exam/library)
            process -> 6 stages: SRS > Design Doc > Code > Test Report >
            Deployed > Updated System
Metrics   : EV, SV, CV | Defect Density = defects/KLOC | Productivity = KLOC/PM
            | Test Effectiveness = % defects caught in reviews
FP        : EI(3/4/6) EO(4/5/7) EQ(3/4/6) ILF(7/10/15) EIF(5/7/10) -> UFP
            VAF = 0.65 + 0.01*Sum(Fi) | FP = UFP x VAF (ex: 261 x 0.93 = 243)
LOC vs FP : LOC = FP x factor (Java ~40) | 250 FP -> 10,000 est. LOC
            | productivity = 9,200/18 = 511 LOC/PM | FP: right product,
            LOC: product right
CK suite  : WMC low | DIT shallow | CBO low | RFC low | LCOM low | NOC ctx
            (Student ex: 3, 2, 4, 7, -, 0)
Factors   : requirements, workforce, communication, customer, org support,
            budget, leadership, tools/technology
Risk      : categories: technical, schedule, resource, scope, security, business
            score = P x I: 17-25 act now | 9-16 High | 4-8 Med | 1-3 Low
            responses: Avoid | Mitigate | Transfer | Accept
            register: ID, desc, P, I, score, mitigation, contingency, owner, status
Reactive  : fix after (costly, unpredictable)  vs  Proactive: prevent before
Monitor   : review > track > check mitigation > update register > communicate
            > act | "Monitor today, control tomorrow, deliver successfully"
Exam      : Unit 5 in 2025-26 paper = GreenCart MCQs + voting risks + PM tools;
            2024-25 paper has no Unit 5 section
```

---

## 20. Practice questions

### 20.1 MCQs

1. Project management is the application of:
   - A) Only tools to coding tasks
   - B) Knowledge, skills, tools and techniques to project activities to meet objectives within agreed constraints
   - C) Marketing techniques to software
   - D) Hardware upgrades to projects

2. The correct order of the five PM phases is:
   - A) Planning, Initiation, Execution, Closing, Monitoring
   - B) Initiation, Planning, Execution, Monitoring & Control, Closing
   - C) Initiation, Execution, Planning, Closing, Monitoring
   - D) Planning, Execution, Initiation, Monitoring, Closing

3. The Project Charter is approved during:
   - A) Initiation
   - B) Planning
   - C) Execution
   - D) Closing

4. Creating the WBS happens in:
   - A) Initiation
   - B) Planning
   - C) Monitoring & Control
   - D) Closing

5. Which is NOT one of the four constraints highlighted in the handout?
   - A) Time
   - B) Cost
   - C) Marketing
   - D) Quality

6. Which is NOT one of the nine key areas of project management?
   - A) Risk Management
   - B) Procurement Management
   - C) Marketing Management
   - D) Human Resource Management

7. Pressman's management spectrum consists of:
   - A) People, Product, Process, Project
   - B) Plan, Prepare, Process, Publish
   - C) Scope, Time, Cost, Quality
   - D) Initiation, Planning, Execution, Closing

8. According to the spectrum, the most important asset is:
   - A) Process
   - B) Tools
   - C) People
   - D) Budget

9. Scope creep refers to:
   - A) Planned scope reduction
   - B) Uncontrolled increase of project scope
   - C) The WBS hierarchy
   - D) The final acceptance step

10. Which of the following is a scope **component**?
    - A) Exclusions
    - B) Gantt chart
    - C) Risk register
    - D) Sprint backlog

11. The deliverable of the Requirements stage in process decomposition is:
    - A) Source Code
    - B) SRS Document
    - C) Test Report
    - D) Design Document

12. Process metrics focus on:
    - A) Cost and schedule only
    - B) Quality and performance of the development process
    - C) Marketing outcomes
    - D) Team salaries

13. Defect Density is calculated as:
    - A) Defects / Person-Months
    - B) Defects / KLOC
    - C) KLOC / Defects
    - D) Defects / Test cases

14. How many component types are counted in Function Point analysis?
    - A) 3
    - B) 4
    - C) 5
    - D) 14

15. The Value Adjustment Factor is:
    - A) 0.65 + (0.01 x Sum(Fi))
    - B) 0.65 x Sum(Fi)
    - C) 1.65 + Sum(Fi)
    - D) 0.01 + 0.65 x Sum(Fi)

16. With UFP = 261 and VAF = 0.93, the final FP count is approximately:
    - A) 193
    - B) 243
    - C) 261
    - D) 289

17. If FP = 250 and the Java productivity factor is 40 LOC/FP, the estimated LOC is:
    - A) 6,250
    - B) 10,000
    - C) 29,000
    - D) 40,000

18. The CK metric that measures coupling between classes is:
    - A) WMC
    - B) DIT
    - C) CBO
    - D) NOC

19. A risk with probability 4 and impact 4 has score 16, which falls in the:
    - A) Low band - accept
    - B) Medium band - monitor only
    - C) High band - plan mitigation and closely monitor
    - D) Very Low band - ignore

20. "Use a proven technology instead of a new, untested one" is which risk response strategy?
    - A) Transfer
    - B) Accept
    - C) Avoid
    - D) Escalate

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Handout definition |
| 2 | B | Initiation -> Planning -> Execution -> M&C -> Closing |
| 3 | A | Charter approval = Initiation |
| 4 | B | Create WBS = Planning activity |
| 5 | C | Constraints: Time, Cost, Scope, Quality |
| 6 | C | Nine areas end at Procurement |
| 7 | A | People, Product, Process, Project |
| 8 | C | People are the most important asset |
| 9 | B | Uncontrolled scope increase |
| 10 | A | Six components include Exclusions |
| 11 | B | Requirements -> SRS Document |
| 12 | B | Process metrics = process quality/performance |
| 13 | B | Defects per KLOC |
| 14 | C | EI, EO, EQ, ILF, EIF |
| 15 | A | VAF = 0.65 + 0.01 x Sum(Fi) |
| 16 | B | 261 x 0.93 = 242.73 ~= 243 |
| 17 | B | 250 x 40 = 10,000 LOC |
| 18 | C | CBO = Coupling Between Objects |
| 19 | C | 9-16 = High band |
| 20 | C | Avoid = change the approach to eliminate the risk |

---

### 20.2 Short-answer questions

**Q1. Define project management and state the four constraints.**

**Answer:** The application of knowledge, skills, tools and techniques to project activities to meet project objectives within the agreed constraints - a disciplined approach to plan, organize, lead and control, ensuring the right deliverable in the right way at the right time. Constraints: Time (agreed timeline), Cost (approved budget), Scope (required features in, unwanted out), Quality (defined standards + user expectations); balancing them is the core challenge.

---

**Q2. List the five major phases of project management with two activities each.**

**Answer:** Initiation (identify need/problem, feasibility study, objectives, stakeholders, charter approval); Planning (define scope, create WBS, estimate time/cost/resources, risk identification, communication and quality plans); Execution (acquire resources, build product, team coordination, manage risks, corrective actions); Monitoring & Control (track progress, measure performance, compare with plan, manage changes); Closing (deliver, customer acceptance, documentation, release resources, lessons learned, closure report).

---

**Q3. What are stakeholders? Differentiate internal and external stakeholders with examples.**

**Answer:** Individuals, groups or organizations affected by or able to affect the project, with different expectations, responsibilities and influence. Internal: project manager, developers, testers/QA, business analysts, DB designer/admin, system architect, top management, investors/shareholders. External: clients/customers, end users, vendors/suppliers, regulatory bodies, society/public, third parties.

---

**Q4. Explain the influence vs interest matrix.**

**Answer:** High influence + high interest -> **manage closely** (client, PM); high influence + low interest -> **keep satisfied** (top management, investors); low influence + high interest -> **keep informed** (end users, testers); low influence + low interest -> **monitor** (vendors). It guides how much communication effort each stakeholder class deserves.

---

**Q5. State the four dimensions of the management spectrum with their focus.**

**Answer:** Pressman: **People** (most important asset - team building, HR, training, motivation, communication), **Product** (objectives, requirements, features, constraints, quality expectations), **Process** (framework activities, tasks, milestones, work products, QA/change control, standards, methodology, tools), **Project** (planning, resource allocation, risk management, schedule, monitoring and control). Managed in harmony = success.

---

**Q6. What is scope creep and how is it controlled?**

**Answer:** Uncontrolled increase of project scope - extra features/requirements added without approval - causing cost overrun, delays, quality issues, team stress and customer dissatisfaction. Control: document scope clearly with formal approval, follow Plan Scope -> Collect Requirements -> Define Scope -> Validate Scope -> Control Scope, and route every change through a **change control process**.

---

**Q7. Work through the handout's Function Point example.**

**Answer:** Weighted counts of the five components (EI, EO, EQ, ILF, EIF) give **UFP = 261**; the 14 general system characteristics total **Sum(Fi) = 28**; **VAF = 0.65 + (0.01 x 28) = 0.93**; **FP = 261 x 0.93 = 242.73 ~= 243 FP**. FP is language-independent and available early, before coding.

---

**Q8. Differentiate reactive and proactive risk strategies with two examples each.**

**Answer:** Reactive responds after problems occur (fixing admission errors after complaints; handling security issues after an attack) - ad-hoc, costlier, unpredictable outcomes. Proactive prevents before occurrence (early requirement reviews; identifying risks and preparing mitigation plans; 24/7 performance/security monitoring; regular audits) - detailed planning, lower cost, predictable success. "Fix the problem vs prevent the problem."

---

### 20.3 Long-answer questions

**Q1. Explain the five phases of project management with activities, and the four constraints with the nine knowledge areas.**

**Answer:** Phases table (Section 1.2) with charter in Initiation, WBS in Planning; the four constraints table; the nine knowledge areas; benefits; the "right project, done right, on time, within budget, expected quality" summary (Section 1).

---

**Q2. Explain stakeholders: types, the roles-and-responsibilities table, and the influence-interest matrix, with the four running examples.**

**Answer:** Definition; internal vs external lists; the six-row roles/expectations table; the 2x2 matrix with placement examples; why stakeholder management matters; College ERP/Hospital/Shopping/Banking stakeholder examples (Section 3).

---

**Q3. Describe the management spectrum and how the four dimensions work together (College ERP application).**

**Answer:** Pressman's People/Product/Process/Project table with key activities; the ERP mapping (team; modules; Agile + standards; Git/CI-CD/Gantt/sprints/audits); why the spectrum matters; the harmony key takeaway (Section 4).

---

**Q4. Explain software scope: definition, six components, scope creep, the sample scope statement, and best practices.**

**Answer:** Definition and why (6 reasons); the six components table; scope creep consequences and the five-step scope process; the College ERP scope statement (in-scope/out-of-scope, 9 months, Rs. 25 Lakhs); best practices (formal approval, regular review, change control) (Section 5).

---

**Q5. Explain problem decomposition and process decomposition with the College ERP examples and stage deliverables.**

**Answer:** Problem decomposition: definition, benefits (parallel development, estimation, maintainability), ERP modules with sub-functions; process decomposition: six stages each with activities and deliverables (SRS -> Design Document -> Source Code -> Test Report -> Deployed System -> Updated System) (Section 6).

---

**Q6. Explain process vs project metrics and the key project metrics with formulas.**

**Answer:** Metric definition; process vs project comparison table; the formula table (EV, SV, CV, defect density, productivity, test effectiveness); where metrics are collected; the plan-collect-analyze-act-monitor cycle; benefits (Section 7).

---

**Q7. Explain size-oriented, function-oriented and object-oriented metrics, with the handout's worked examples (243 FP; LOC conversion).**

**Answer:** LOC metrics table (productivity, defect density, maintenance effort) + illustrative module table; FP: five components with weights, UFP, VAF formula, 261 -> 243 worked example; reconciliation: comparison table, LOC = FP x productivity factor, the 250 FP/Java/40 -> 10,000 LOC and 9,200/18 = 511 LOC/PM example, "right product / product right" lines; CK suite table (WMC, DIT, CBO, RFC, LCOM, NOC) with the Student example (3, 2, 4, 7, -, 0) and good-design values (Sections 8-11).

---

**Q8. Explain risk management end to end: definition, categories, the 5-step process, the probability-impact matrix, response strategies, and the risk register with example rows.**

**Answer:** Definitions (risk; risk management); categories table; the five process steps; the matrix with score bands (17-25 act now, 9-16 High, 4-8 Medium, 1-3 Low); the four response strategies with examples; the risk register structure plus the handout's example rows (requirements delay 4x4=16 High; technology integration; payment gateway with multiple-gateway mitigation; security vulnerabilities); best practices and the tagline (Section 13).

---

**Q9. Contrast reactive and proactive strategies, and explain risk monitoring with its six steps.**

**Answer:** Reactive vs proactive examples and comparison table (approach, planning, cost, outcome, motto); how proactive works (early planning, risk identification, mitigation plans, metrics/dashboards, lessons learned); risk monitoring definition, the 6-step process, key activities (trigger conditions, planned-vs-actual, escalation), benefits, and both taglines (Sections 14-15).

---

## 21. Glossary

| Term | Meaning |
|---|---|
| Project management | Knowledge, skills, tools, techniques applied to activities to meet objectives within constraints |
| Project charter | Document approving project start (Initiation phase) |
| Feasibility study | Initiation activity judging whether the project is viable |
| WBS | Work Breakdown Structure - hierarchical decomposition of project work |
| Project closure report | Closing-phase document recording final status and lessons learned |
| Constraint | Limiting factor: time, cost, scope, quality |
| Knowledge area | One of nine PM domains (Integration ... Procurement) |
| Stakeholder | Party affected by or able to affect the project |
| Influence-interest matrix | 2x2 grid setting the engagement level per stakeholder class |
| Management spectrum | Pressman's People-Product-Process-Project view |
| Software scope | Statement of deliverables, features, constraints, assumptions, exclusions |
| Scope creep | Uncontrolled scope growth |
| Scope statement | Written scope: objectives, in-scope, out-of-scope, timeline, budget |
| Change control process | Formal route for evaluating and approving scope changes |
| Problem decomposition | Splitting a system into independently manageable modules |
| Process decomposition | Splitting the lifecycle into stages with deliverables |
| Deliverable | Tangible output of a stage (SRS, design doc, code, test report, ...) |
| Metric | Quantitative measure of process or project performance |
| Process metric | Measure of the development process (defect density, review effectiveness) |
| Project metric | Measure of project performance (EV, SV, CV, productivity) |
| Effort Variance (EV) | Planned vs actual effort difference |
| Schedule Variance (SV) | Planned vs actual schedule difference |
| Cost Variance (CV) | Planned budget vs actual cost difference |
| Defect density | Defects per KLOC |
| Productivity | Size (KLOC/FP) per Person-Month |
| Test effectiveness | Percentage of defects detected during reviews/testing |
| LOC / KLOC | Lines of code / thousands of lines of code |
| Size-oriented metric | LOC-based post-implementation measure |
| Function Point | Language-independent functionality measure (EI, EO, EQ, ILF, EIF) |
| EI / EO / EQ / ILF / EIF | External input / output / inquiry / internal logical file / external interface file |
| UFP | Unadjusted Function Points - weighted sum of the five components |
| General system characteristics | The 14 Fi factors rated for VAF |
| VAF | Value Adjustment Factor = 0.65 + 0.01 x Sum(Fi) |
| Productivity factor | Conversion LOC = FP x factor (language-specific) |
| CK metrics suite | WMC, DIT, CBO, RFC, LCOM, NOC |
| WMC | Weighted Methods per Class (complexity sum) |
| DIT | Depth of Inheritance Tree |
| CBO | Coupling Between Objects |
| RFC | Response For a Class (methods executable on message receipt) |
| LCOM | Lack of Cohesion of Methods (P - Q variant) |
| NOC | Number of Children (immediate subclasses) |
| Risk | Uncertain event/condition impacting objectives |
| Risk register | Document tracking risks, scores, mitigation, contingency, owner, status |
| Probability x impact | Risk scoring method (score bands: Very High 17-25 ... Low 1-3) |
| Mitigation | Action reducing a risk's probability or impact |
| Contingency plan | Plan B executed if the risk materializes |
| Avoid / Transfer / Accept | Response alternatives to mitigation |
| Trigger condition | Early-warning signal monitored during risk monitoring |
| Reactive strategy | Fixing problems after they occur |
| Proactive strategy | Preventing problems before they occur |
| Risk monitoring | Continuous tracking, register updates, escalation of high risks |

---

## 22. Unit 5 checklist

- [ ] Define project management and quote the four constraints and nine knowledge areas.
- [ ] Recite the five phases with their key activities (charter -> Initiation; WBS -> Planning).
- [ ] Define SPM and its process cycle; apply it to the College ERP lifecycle.
- [ ] Classify stakeholders (internal vs external) and draw the influence-interest matrix.
- [ ] Fill the People/Product/Process/Project table and the College ERP application.
- [ ] List the six scope components; define scope creep; write the sample scope statement.
- [ ] Explain problem decomposition (ERP modules) and process decomposition (6 stages + deliverables).
- [ ] Differentiate process vs project metrics; quote EV, SV, CV, defect density, productivity, test effectiveness.
- [ ] Compute size metrics: productivity = KLOC/PM, defect density = defects/KLOC.
- [ ] Do the FP numerical: five components -> UFP -> VAF = 0.65 + 0.01 Sum(Fi) -> FP = UFP x VAF (261 x 0.93 = 243).
- [ ] Reconcile LOC and FP: LOC = FP x factor; 250 x 40 = 10,000; 9,200/18 = 511 LOC/PM.
- [ ] Recite the six CK metrics with formulas, good-design values, and the Student example.
- [ ] List the 8 success factors with the what-goes-wrong table.
- [ ] Walk the 5-step risk process; score risks (P x I, bands); name the 4 response strategies.
- [ ] Structure a risk register and fill example rows (requirements delay 4x4=16 High; payment gateway; security).
- [ ] Contrast reactive vs proactive with examples and the comparison table.
- [ ] Walk the 6 risk-monitoring steps and name the taglines.
- [ ] Practise Frameworks A-D against the 2025-26 Unit 5 questions.

---

**Course complete:** all five units of 23CSE2003 - Software Engineering now have notes + PDFs in `College_Studies/Software_Engineering/01_Study_Notes/`.
