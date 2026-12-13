# Unit 1: Introduction to Software Engineering

**Course:** 23CSE2003 - Software Engineering  
**Unit:** I - Introduction to Software Engineering (9 hours) | **CO1: Compare and choose a process model for a software project development**  
**Prepared from:** `SE Unit1_2026.pptx.pdf` (103 slides) - Dr. Dnyaneshwari Patil, Prof. Sumedha Ayachit, MIT School of Computing + **both past papers** (Odd Sem ESE 2025-26, Even Sem ESE 2024-25). Syllabus: Nature of Software, Software Engineering, The Software Process, Engineering Best Practices, A Generic Process Model, Prescriptive Process Models (Waterfall, Incremental, Evolutionary, Concurrent), Specialized Process Models, Formal Methods Model, The Unified Process, Agile Principles, Sprint lifecycle, Scrum roles and events.

---

## 0. How to use these notes

1. Sections 1-5 are the **theory base** (nature of software, layered technology, best practices, generic process) - short-answer territory.
2. Sections 6-14 are the **process models** - this is where every CO1 question lives. Learn the **when-to-use + advantages + disadvantages** trio for each model.
3. Section 16 is the **master comparison table** and Section 17 shows the **exact past-paper questions** with answer frameworks - your paper has asked "choose and justify a model for this case study" both years.
4. Revise with Sections 18-19 and practise with Section 20.

---

## 1. Nature of software

### 1.1 What software is

**Software** is a set of computer programs that provides functionality and performs desired tasks. The technical definition has **three parts**:

1. **Instructions** (computer programs) - provide desired functions and performance when executed.
2. **Data structures** - enable the program to adequately manipulate information.
3. **Documents** - describe the operation and use of the program.

Examples: operating systems, browsers, movie players, antivirus, games.

### 1.2 The dual role of software

| Role | Meaning | Examples |
|---|---|---|
| **A product** | An information transformer - producing, managing, acquiring, modifying, displaying, transmitting information | An app, a game, an ERP |
| **A vehicle for delivering a product** | Controls the computer, communicates information, creates other programs | Operating systems, networking software, software tools |

### 1.3 Software application categories (8)

| Category | Description | Examples |
|---|---|---|
| **System software** | Interacts with hardware; provides interface to other applications | OS, device drivers, compilers, file-management utilities |
| **Business software** | Business users performing business functions | Accounting systems, ERP |
| **Engineering/scientific software** | Number-crunching algorithms for scientific problems | Matlab, AutoCAD |
| **Personal computer software** | The prolific (productive) application domain | Word processing, spreadsheets, multimedia |
| **Web-based software** | Web pages retrieved by a browser | Websites, web pages |
| **Artificial intelligence software** | Tasks normally requiring human intelligence | Speech recognition, visual perception, decision-making, translation |
| **Real-time system** | Monitor, analyse, and control real-time events | Vehicle event controller, radar, air-traffic control |
| **Embedded system** | Resides in a device's **read-only memory (ROM)**, controls its functions | Microwave keypad control; automotive fuel indicator, dashboard displays, braking systems |

### 1.4 Software characteristics (3 - memorize)

1. **Software is developed or engineered, it is not manufactured** in the classical sense.
2. **Software does not "wear out."**
3. Although the industry moves toward component-based assembly, **most software continues to be custom built**.

### 1.5 Hardware vs software failure

| Hardware | Software |
|---|---|
| Faults are mostly **physical faults** | Faults are **design faults** - tough to visualize, classify, detect, and correct |
| Components fail due to **wear and tear** | Components fail due to **bugs** |
| **Failure curve = "bathtub":** high early failure (burn-in), low steady middle, rising wear-out at the end | **Idealized curve:** low failure at first, rises as changes introduce new bugs, flattens after fixes - software never wears out, but **change adds defects** |

---

## 2. Software engineering and the layered technology

### 2.1 Definition

**Software engineering** is the process of **designing, developing, testing, and maintaining** software - a **systematic, disciplined, quantifiable** approach to the development, operation, and maintenance of software.

### 2.2 A layered technology (draw this diagram)

Four layers with a **"quality" focus** at the foundation:

| Layer (bottom-up around quality) | Job | Examples |
|---|---|---|
| **Quality focus** | The bedrock - every layer supports it | Organizational commitment to quality |
| **Process** | **Management control of the software project**; defines **continuous process improvement** principles; establishes the context for technical methods | Milestones established, quality ensured, change properly managed |
| **Methods** | **Practices with proven techniques** to perform certain activities | Broad array of tasks: communication, requirements analysis, design, construction, testing, support |
| **Tools** | **Automation** of activities, helping perform them systematically; support system for development = **CASE (Computer-Aided Software Engineering)** | Testing tools, bug/issue-tracking tools |

---

## 3. Software engineering best practices

| # | Best practice | One-line meaning |
|---|---|---|
| 1 | Understand requirements clearly | Gather and confirm all user requirements before development |
| 2 | Plan before coding | Prepare design and project plan before writing code |
| 3 | Write clean code | Meaningful names, proper formatting, simple logic |
| 4 | Follow coding standards | Consistent coding style across the project |
| 5 | Use version control | Tools like Git to track changes and collaborate safely |
| 6 | Review code | Check each other's code to find errors and improve quality |
| 7 | Test thoroughly | Unit, integration, system, regression testing |
| 8 | Document the project | Clear requirements, design, and user documentation |
| 9 | Focus on security | Validate inputs, protect data, secure coding practices |
| 10 | Manage changes | Evaluate and document requirement changes before implementing |
| 11 | Reuse existing components | Libraries and reusable modules save time, improve reliability |
| 12 | Communicate regularly | Keep customers and team informed throughout |
| 13 | Monitor quality | Continuously check quality, fix defects early |
| 14 | Maintain the software | Update, improve, fix issues after deployment |
| 15 | Learn and improve | Review completed projects, adopt better practices next time |

---

## 4. The software process and the generic process model

### 4.1 The five framework activities (memorize in order)

| # | Activity | What happens |
|---|---|---|
| 1 | **Communication** | With customers/stakeholders; requirements gathering and related activities |
| 2 | **Planning** | Define the workflow; describe technical tasks, risks, resource requirements, work schedule |
| 3 | **Modelling** | Analysis of requirements; design of software |
| 4 | **Construction** | Code generation; testing |
| 5 | **Deployment** | Delivery to the customer; customer feedback; support |

### 4.2 The generic process model

**Software process = process framework + umbrella activities.** Each framework activity is populated by **task sets**.

### 4.3 Task set

A **task set** defines the actual work to be done to accomplish the objectives of a software engineering action. It contains four lists:

1. A list of the **tasks** to be accomplished
2. A list of the **work products** to be produced
3. A list of the **quality assurance filters** to be applied
4. A list of the **milestones** (special events) to determine project status

### 4.4 Umbrella activities

**Definition (deck):** umbrella activities are applied **throughout** a software project and help the team **manage and control progress, quality, change, and risk**. (Standard Pressman list worth quoting: software project tracking and control, risk management, software quality assurance, formal technical reviews, measurement, software configuration management, reusability management, work-product preparation and production.)

---

## 5. Process models and prescriptive models

- A **process model** is the **abstract representation of a process** - also known as the **Software Development Life Cycle (SDLC)** or application development life-cycle model.
- Process models prescribe a **distinct set of activities, actions, tasks, and milestones (deliverables)** required to engineer high-quality software.
- They are **not perfect**, but provide a **roadmap**; they give **stability, control, and organization** to a process that would otherwise get out of control; and they are **adapted** to the needs of a specific project.

**Prescriptive process models** define a distinct set of activities, actions, tasks, milestones, and work products required to engineer high-quality software; they **monitor an orderly approach** and elaborate process elements (framework activities, actions, tasks, work products, QA, change control). All of them can accommodate the generic framework activities.

**Why they are needed (4):** 1. Predictability and planning, 2. Quality assurance, 3. Standardization, 4. Risk management.

---

## 6. The Waterfall Model (Linear Sequential / Classic Life Cycle)

- A **systematic, sequential** approach: Communication -> Planning -> Modelling -> Construction -> Deployment.
- **Once a phase is complete, you cannot go back** and repeat the previous phase.

**When to use:**

- Requirements are very well known, **clear and fixed**
- Product definition is **stable**
- Technology is **understood**
- No ambiguous requirements
- **Ample resources** with required expertise available
- The project is **short**

| Advantages | Disadvantages |
|---|---|
| Simple to implement and manage | Unable to accommodate changes at later stages (required in most real cases) |
| | **Working version is not available during development** - mistakes discovered late |
| | **Deadlock** can occur due to delay in any step |
| | Not suitable for **large** projects |

**Scenario (deck): College Library Management System** - features: student login, search books, issue/return books, fine calculation, book reservation, email/SMS notifications, report generation.

- The college **already knows exactly what it wants**; requirements are fixed -> gather all requirements, design the entire system, code all modules, test the complete system, deploy - delivered after six months **as one complete package**.
- If, after coding, management says **"students should issue five books instead of three"**: the change after implementation forces rework of design, code, testing, and deployment -> **time and cost increase**. Waterfall is **not suitable for projects with frequent requirement changes**.
- Real-life analogy: **building a house** (foundation -> walls -> roof; you cannot go back).

---

## 7. The Incremental Model

- **"Waterfall in an iterative manner"** - the **core working product is delivered first**, then increments add features.

**Textbook example - word-processing software:**

| Increment | Delivers |
|---|---|
| 1st | Basic file management, editing, document production |
| 2nd | More sophisticated editing |
| 3rd | Spelling and grammar checking |
| 4th | Advanced page layout capability |

**When to use:** requirements of the **complete system are clearly defined**; **resources with the needed skill set are not available at the beginning**.

| Advantages | Disadvantages |
|---|---|
| Working software **quickly and early** in the life cycle | Needs **good planning and design** |
| Easier to test and debug in a **smaller iteration** | Needs a **clear and complete definition of the whole system** before breaking it down |
| Customer can **respond to each build** | **Total cost is higher than Waterfall** |
| **Lowers initial delivery cost** | |
| **Easier risk management** - risky pieces identified and handled during iteration | |

**Scenario (deck):** the library urgently needs only **Book Search** because admissions start next week - no time to finish the whole system. Increment delivery lets the college use useful features early and fold new requirements (online reservations, email reminders) into later increments **without disrupting completed functionality**.

**One-line contrast (quote in exams):** Waterfall = build everything first, deliver once; Incremental = build a small part, deliver, collect feedback, build the next part.

---

## 8. The RAD Model (Rapid Application Development)

- A **type of incremental model** in which components/functions are developed **in parallel** through **component-based construction** - quickly giving the customer something to see, use, and give feedback on.
- **Multiple teams work in parallel** (Team 1, Team 2, Team 3...), each doing Modelling + Construction.

**The phases:**

1. **Communication** - understand the business problem.
2. **Planning** - multiple teams work in parallel on different modules.
3. **Modelling** - three sub-models:
   - **Business modeling:** information flows among the business - what information? who generates it? where does it come from and go?
   - **Data modeling:** information refined into the set of **data objects** needed to support the business.
   - **Process modeling:** data objects transformed into the **information flow** needed to implement the business.
4. **Construction** - emphasizes **reuse of pre-existing components**; automatic code generation; testing.
5. **Deployment** - deliver to the customer; basis for subsequent iteration (feedback).

| Advantages | Disadvantages |
|---|---|
| Reduced development time | Large but scalable projects need **sufficient human resources** |
| **Increases reusability** of components | Fails if developers/customers **not committed** to a shortened time-frame |
| **Quick initial reviews** | **Problematic if the system cannot be modularized** |
| Encourages customer feedback | **Not appropriate when technical risks are high** (heavy new technology) |
| Early integration solves many integration issues | |

---

## 9. Evolutionary process models

Produce an **increasingly more complete version** of the software with each iteration; they are **iterative**. Three types: **Prototyping, Spiral, Concurrent**.

### 9.1 The Prototyping Model

- Serves as a **mechanism for identifying software requirements**; the prototype can serve as **"the first system."**
- Flow: Communication -> **Quick plan** -> **Quick design** (visible, not full) -> **Prototype construction** -> Deployment (delivery and feedback) -> refine requirements.
- Both customers and developers like it: the customer **gets a feel** for the actual system; the developer **builds something immediately**.

**When to use:** customers **not sure** about detailed input/output/requirements; developers **not sure about technical feasibility**.

**Problem areas (2):**

1. Customer demands that "a few fixes" turn the **prototype into the working product** - software **quality suffers**.
2. Developer makes quick implementation choices (OS, programming language) **without considering other factors** just to get the prototype working.

| Advantages | Disadvantages |
|---|---|
| Users **actively involved** in development | Leads to an **implement-then-repair** way of building |
| Working model gives users a **better understanding** | **Incomplete or inadequate problem analysis** |
| **Errors detected much earlier** | |

### 9.2 The Spiral Model

- **Couples the iterative nature of prototyping with the controlled and systematic aspects** of the linear sequential model.
- Software is developed in a **series of evolutionary releases**: early iterations may be on **paper or a prototype**; later iterations produce increasingly complete versions.
- Divided into **framework activities; each activity represents one segment** of the spiral (the classic quadrants: customer communication, planning, **risk analysis**, engineering, construction & release, customer evaluation - the deck's figure anchors these).

**When to use:**

- **Costs and risk evaluation are important**
- **Medium to high-risk projects**
- Users are **unsure of their needs**
- **Requirements are complex**
- **New product line**
- **Significant changes expected**

| Advantages | Disadvantages |
|---|---|
| **High amount of risk analysis** -> risk avoidance enhanced | **Costly** model to use |
| Good for **large projects** | Risk analysis requires **highly specific expertise** |
| **Strong approval and documentation control** | Success **highly dependent on the risk analysis phase** |
| Additional functionality can be added later | Doesn't work well for **smaller projects** |
| Software produced **early** in the life cycle | |

### 9.3 The Concurrent Development Model

- Lets a software team represent **iterative and concurrent** elements of any process model.
- Each activity, action, or task on the network **exists simultaneously** with the others; an activity (e.g., modelling) can be in any **state** at a given time: **inactive, under development, under review, baselined, awaiting changes, under revision, done**.
- Example from the deck: the communication activity finished its first iteration and sits in **awaiting changes**; the modelling activity moves from **inactive** to **under development**.

| Advantages | Limitations |
|---|---|
| Parallel development | Difficult project management |
| Faster delivery | Requires an experienced team |
| Better handling of changes | High coordination effort |
| Suitable for large systems | |

---

## 10. Specialized process models

Designed to solve **specific** software engineering problems. Three types:

### 10.1 Component-Based Development (CBD)

- Software developed using **reusable components** (payment module, login module, database module).
- **Process steps (4):**

1. Available component-based products are **researched and evaluated** for the application domain.
2. **Component integration issues** are considered.
3. A **software architecture** is designed to accommodate the components.
4. **Comprehensive testing** ensures proper functionality.

- Relies on a **robust component library**; capitalizes on **software reuse** -> savings in **project cost and time**.

### 10.2 Aspect-Oriented Software Development (AOSD)

- Separates common functionalities called **cross-cutting concerns** - e.g., **logging, security, authentication**.

### 10.3 The Formal Methods Model

- Uses **mathematical models** for software **specification and verification**; used **where failure is unacceptable**.
- Applications: **aircraft, medical systems, banking, nuclear systems**.

| Advantages | Disadvantages |
|---|---|
| Very reliable | Expensive |
| Fewer software defects | Time consuming |
| Higher security | Requires mathematical knowledge |

---

## 11. The Unified Process (UP)

- An **iterative and incremental** software development framework.
- **Characteristics (3):** **Use-case driven**, **architecture-centric**, **risk-driven**.
- **Four phases (in order):** **Inception -> Elaboration -> Construction -> Transition.**

---

## 12. Agile software development

- **Agile** is an iterative software development approach focusing on **collaboration, customer satisfaction, and continuous delivery**.
- The Agile SDLC model = **combination of iterative and incremental** process models with focus on **process adaptability** and **customer satisfaction by rapid delivery of working software**. The product is broken into **small incremental builds**; every iteration involves functional teams working **simultaneously** on planning, requirements analysis, design, coding, unit testing, and acceptance testing (deck figure: iterations of ~2-3 months).

**The 12 Agile principles (briefly - standard list):**

1. **Customer satisfaction** through early and continuous delivery of valuable software.
2. **Welcome changing requirements**, even late in development.
3. Deliver working software **frequently** (weeks rather than months).
4. **Business people and developers work together daily**.
5. Build projects around **motivated individuals**; give them the environment and trust.
6. **Face-to-face conversation** is the most effective way to convey information.
7. **Working software is the primary measure of progress**.
8. Maintain a **constant pace** indefinitely.
9. **Continuous attention to technical excellence** and good design.
10. **Simplicity** - maximizing the work not done - is essential.
11. The **best architectures and designs emerge from self-organizing teams**.
12. At regular intervals the team **reflects and adjusts** its behaviour.

| Advantages | Disadvantages |
|---|---|
| Customer satisfaction by rapid, continuous delivery of useful software | Difficult to **estimate effort** at the beginning for some software |
| Customers, developers, testers **constantly interact** | Project gets **"off track"** if the customer representative is not clear about the final outcome |
| Daily cooperation between business people and developers | Only **senior programmers** capable of the decisions required |
| Continuous attention to technical excellence and good design | |
| Regular adaptation to changing circumstances | |

---

## 13. Extreme Programming (XP)

- An agile methodology emphasizing **customer satisfaction, continuous feedback, adaptive planning**; improves software quality and responsiveness to changing requirements through **frequent releases in short development cycles**.

**Key principles (5 values):** **Simplicity** (simple, straightforward design), **Communication** (constant, with team and stakeholders), **Feedback** (frequent loops with customers and inside the team), **Courage** (take initiative, make needed changes without fear), **Respect** (mutual respect among team members).

**Core practices (5):**

| Practice | Meaning |
|---|---|
| **Pair programming** | Two developers, one workstation, collaboratively writing code |
| **Test-Driven Development (TDD)** | Write tests **before** the code to catch issues early |
| **Continuous integration** | Frequently integrate changes into the main branch to catch conflicts early |
| **Refactoring** | Continuously improve/clean the codebase **without changing functionality** |
| **Small releases** | Small, incremental updates released frequently |

| Advantages | Disadvantages |
|---|---|
| Higher quality (continuous testing + refactoring) | Learning curve - teams need time to adapt |
| Customer satisfaction (frequent releases, involvement) | **Discipline required** - consistent adherence |
| Flexibility (adaptive planning, small iterations) | **Customer availability** - regular involvement needed |
| Improved communication and teamwork | Pair programming may not suit everyone/projects |

---

## 14. Scrum

### 14.1 What Scrum is

- **Scrum is an Agile framework used to develop products through short iterations called Sprints.**
- Based on short iterations that emphasize **inspection and adaptation**, letting teams continuously improve both the product and the process.

**Components/artifacts:** **Product Backlog, Sprint, Sprint Backlog, Increment**.
**Process vocabulary (deck list):** User story, Epic, Product Backlog, Sprint, Sprint planning, Sprint Backlog, Scrum meeting, Sprint Retrospective meeting.

### 14.2 Characteristics of Scrum

1. **Self-organizing team**
2. Product progress in a series of **month-long "Sprints"**
3. Requirements captured as items in a list called the **product backlog**
4. **No specific engineering practices prescribed**
5. One of the agile processes

### 14.3 The three roles

| Role | Job |
|---|---|
| **Product Owner** | Owns and prioritizes the Product Backlog; represents the customer |
| **Scrum Master** | Facilitates the process, removes impediments, protects the team |
| **Scrum Team** | Self-organizing developers who build the increment |

### 14.4 How Scrum works

Product Owner maintains the **Product Backlog** -> team **plans items** from the backlog (Sprint planning) -> the Sprint runs with a **Daily Standup** (Scrum meeting) -> ends with a **Sprint Review**, and the cycle closes with a **Sprint Retrospective** (inspect + adapt).

| Advantages | Disadvantages |
|---|---|
| Project deliverables quickly and efficiently | **Scope creep** due to the lack of a definite end-date |
| Effective use of time and money | Failure chances high if individuals are **not committed** |
| Large projects divided into manageable sprints | **Challenging in large teams** |
| Clear visibility through Scrum meetings | Successful **only with experienced members** |
| Adopts feedback from customers and stakeholders | Daily meetings can **frustrate** |
| Individual effort visible; suits fast-moving projects | A member **leaving mid-project** has a huge negative impact |

---

## 15. Product and process (the closing idea)

- If the **process is weak, the end product will suffer** - but **overreliance on process is also dangerous**.
- People derive as much satisfaction from the **creative process** as from the end product: an artist enjoys the brush strokes as much as the framed result; a writer enjoys the search for the right metaphor as much as the finished book.
- Creative software professionals should derive the same satisfaction from the process as from the product - this **duality** keeps creative people engaged as software engineering evolves.

---

## 16. Master comparison table (the exam gold)

| Model | Type | Choose when | Key strength | Key weakness |
|---|---|---|---|---|
| **Waterfall** | Linear sequential | Requirements fixed, clear, stable; technology known; short project | Simple to implement and manage | No going back; no working version until the end; late-change rework |
| **Incremental** | Series of waterfalls | Whole system well defined; skilled resources arrive later; early partial delivery needed | Early working core; per-build feedback; easy risk handling | Needs whole-system definition upfront; higher total cost |
| **RAD** | Incremental + parallel teams | Modularizable systems; schedule under ~3 months; reuse possible | Parallel development + component reuse -> speed | Needs many people; fails if not modularizable; bad with high technical risk |
| **Prototyping** | Evolutionary | Requirements unclear; feasibility unknown | Quick requirements discovery; early user feel | "Few fixes" trap ruins quality; implement-then-repair |
| **Spiral** | Evolutionary + risk-driven | Medium/high risk; complex requirements; new product line; changes expected | Strong risk analysis each loop | Costly; needs risk-analysis expertise; bad for small projects |
| **Concurrent** | Event/concurrency driven | Large systems; many simultaneous activities | Parallel development; change-friendly states | Hard project management; needs experienced team |
| **CBD** | Specialized | Reusable components exist (login, payment, DB modules) | Reuse -> cost/time savings | Depends on a robust component library |
| **AOSD** | Specialized | Cross-cutting concerns (logging, security, auth) | Separation of concerns | Niche tooling/learning curve |
| **Formal Methods** | Specialized | Failure unacceptable (aircraft, medical, banking, nuclear) | Very reliable, fewer defects, higher security | Expensive, slow, needs math skills |
| **Unified Process** | Iterative + incremental | Architecture-centric, use-case-driven projects | Use-case driven, architecture-centric, risk-driven; 4 clear phases | Heavyweight for small projects |
| **Agile/XP/Scrum** | Agile (iterative + incremental) | Changing requirements; fast feedback; available customer | Rapid continuous delivery; adaptability; collaboration | Estimation hard; needs committed, experienced, available customer |

---

## 17. Exam pattern and scenario frameworks (from your two past papers)

### 17.1 The observed pattern

- Paper format: **case study up front** (Online Voting System in 2025-26; SmartCampus in 2024-25), then per unit **3 sub-questions (a/b/c), 5 marks each, attempt any two** -> 10 of 15 marks per unit; paper total 50 marks.
- Unit 1 questions always anchor the **case study**: choose a model, justify, and/or compare; BT levels run Remembering -> Applying -> Analyzing -> Evaluating.
- **Open book exam** - know *where* things are, but practise the argumentation; you will not have time to read from scratch.

### 17.2 Actual Unit 1 questions asked

**Odd Sem ESE 2025-26 (Online Voting System):**

- 1(a) Identify the most suitable SDLC model for developing the Online Voting System and justify your choice based on the system's security and reliability requirements. (Remembering, 5M)
- 1(b) State two advantages and two limitations of using the Agile model for building the Online Voting System. (Analyzing, 5M)
- 1(c) Compare Waterfall, Iterative, and Agile SDLC models and analyze which model is most suitable for an online voting system where security and reliability are critical. Provide arguments based on the scenario. (Evaluating, 5M)

**Even Sem ESE 2024-25 (SmartCampus):**

- 1(a) Which software development process model would you recommend for developing the car washing centre's management system? Justify your choice based on the requirements outlined in the case study. (Apply, 5M)
- 1(b) Change Management: explain how the chosen process model facilitates the management of changes in customer requirements during the development phase. Provide specific examples related to the car washing centre system. (Understand, 5M)
- 1(c) Agile Challenges: highlight possible disadvantages of applying the Agile approach to this project. Suggest methods to address or reduce these issues. (Understand, 5M)

### 17.3 Answer frameworks

**Framework A - "Choose and justify a model for this case study" (5 marks):**

```text
1. Extract 3-4 requirement signals from the case study (fixed or changing
   requirements? risk level? deadline? security/reliability? team size?).
2. Name ONE model and define it in one line.
3. Map 3-4 case-study needs to model strengths (use the master table).
4. Reject the runner-up in one line (e.g., "Waterfall fails because
   requirements will change after coding -> costly rework").
5. Close with the delivery story (what gets delivered, when, how feedback
   loops run).
```

**Framework B - "Agile advantages + limitations for this project" (5 marks):**

```text
Advantages (any 2): rapid continuous delivery -> usable features early;
constant customer/dev/tester interaction; daily cooperation; adaptability
to changing requirements; continuous attention to quality.
Limitations (any 2) + remedies: effort hard to estimate upfront ->
rolling-wave planning + velocity tracking; goes off-track if the customer
representative is unclear -> appoint a decisive product owner; only senior
programmers can handle decisions -> pair seniors with juniors (XP pairs).
```

**Framework C - "Compare Waterfall, Iterative, Agile + pick the best fit" (5 marks):**

```text
Table with 4-5 rows: approach (linear vs iterative vs adaptive), delivery
(once at end vs per increment vs per sprint), change handling (cannot go
back vs absorbed per increment vs welcomed), risk discovery (late vs
per-increment vs continuous), customer involvement (start + end vs per
build vs daily).
Then pick per the scenario: security-critical + reliability-critical ->
argue Spiral-style risk analysis or incremental delivery with strict
regression testing; quote the deck line that Waterfall's lack of a working
version until the end is dangerous for late-discovered defects.
```

**Framework D - "How does your chosen model manage changing requirements?" (5 marks):**

```text
1. Restate the model's change mechanism (increments absorb change in later
   builds; sprints re-prioritize the backlog; spiral re-plans each loop).
2. Give a concrete scenario example (e.g., "fine calculation rules change
   in increment 3 -> earlier increments untouched").
3. Note the cost angle (rework is local, not whole-system as in Waterfall).
```

---

## 18. Common exam mistakes

1. Saying software is "manufactured" - it is **developed or engineered** (characteristic #1).
2. Mixing the failure curves: hardware = **bathtub/wear-out**; software = **rises with changes, never wears out**.
3. Writing only 3 layers in the layered technology - name all four with **quality focus at the foundation** (Process, Methods, Tools + quality focus).
4. Forgetting CASE = Computer-Aided Software Engineering (tools layer example).
5. Listing framework activities in the wrong order - **Communication, Planning, Modelling, Construction, Deployment**.
6. Waterfall's when-to-use list is long - quote at least 3 (fixed requirements, stable definition, understood technology, ample expertise, short project).
7. Saying Waterfall has no advantages - its advantage is **simplicity** of implementation and management.
8. Incremental's first word-processor increment is **basic file management, editing, document production** - not spell-check (that's increment 3).
9. RAD = incremental with **parallel teams + component reuse**; forgetting its killer limitation - **not appropriate when technical risks are high**.
10. Attributing risk analysis to prototyping - that is the **Spiral** model's signature quadrant; prototyping's weakness is the "few fixes" quality trap.
11. Concurrent model states are a favourite diagram - remember **inactive, under development, under review, baselined, awaiting changes, under revision, done**.
12. Formal methods applications: aircraft, **medical, banking, nuclear** - not "general business software".
13. Unified Process phases in order: **Inception, Elaboration, Construction, Transition**; characteristics: use-case driven, **architecture-centric**, risk-driven.
14. XP values vs practices: values = simplicity, communication, feedback, courage, respect; practices = pair programming, TDD, CI, refactoring, small releases - do not mix them up.
15. Scrum roles are exactly three: **Product Owner, Scrum Master, Scrum Team**; sprint length is described as **month-long** in this deck.
16. In model-choice answers, students describe the model but never **map it to the case study** - the marks are in the justification (Framework A).

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Software | Instructions + data structures + documents |
| Dual role | Product (information transformer) + vehicle for delivering products (OS, networks, tools) |
| Software characteristic trio | Developed/engineered not manufactured; does not wear out; mostly custom built |
| Software failure curve | Rises as changes add bugs; never wears out (vs hardware bathtub) |
| Software engineering | Systematic, disciplined, quantifiable approach to develop, operate, maintain software |
| Layered technology | Quality focus; Process (control/improvement), Methods (proven techniques), Tools (automation/CASE) |
| CASE | Computer-Aided Software Engineering |
| Framework activities | Communication, Planning, Modelling, Construction, Deployment |
| Task set | Tasks + work products + QA filters + milestones for one engineering action |
| Umbrella activities | Applied throughout; control progress, quality, change, risk |
| Process model | Abstract representation of the process (aka SDLC) |
| Prescriptive models | Prescribed ordered activities; why: predictability, QA, standardization, risk management |
| Waterfall | Linear sequential; no going back; use when requirements fixed; simple but change-hostile |
| Incremental | Waterfall iterated; core product first; word-processor example |
| RAD | Incremental with parallel teams; business/data/process modeling; component reuse |
| Prototyping | Quick plan -> quick design -> build prototype -> feedback; requirements discovery |
| Spiral | Iterative + systematic; risk analysis each loop; for medium/high-risk projects |
| Concurrent model | Activities exist simultaneously; states: inactive/under development/review/baselined/awaiting changes/done |
| CBD | Reusable components; research -> integration issues -> architecture -> comprehensive testing |
| AOSD | Separates cross-cutting concerns (logging, security, authentication) |
| Formal methods | Mathematical specification + verification; aircraft/medical/banking/nuclear |
| Unified Process | Iterative + incremental; use-case driven, architecture-centric, risk-driven; Inception->Elaboration->Construction->Transition |
| Agile | Iterative + incremental; adaptability + rapid working-software delivery |
| XP | Values: simplicity, communication, feedback, courage, respect; practices: pair programming, TDD, CI, refactoring, small releases |
| Scrum | Agile framework of month-long sprints; 3 roles (Product Owner, Scrum Master, Team); backlog-driven; daily standup; review + retrospective |
| Product vs process | Weak process hurts the product; overreliance on process is also dangerous - the duality engages creative people |

### 19.2 Mnemonics

- Framework activities: **"Cats Prefer Milk, Cream, Donuts"** = Communication, Planning, Modelling, Construction, Deployment.
- Layers bottom-up: **"Quality Powers Minds"** (Tools is top) = Quality, Process, Methods, Tools.
- Waterfall when-to-use: **"Fixed, Stable, Known, Clear, Rich, Short."**
- XP values: **"Simple Coders Fear Respect"** no - use: **"SCFCR - Simple Communication Feedback Courage Respect."**
- Scrum roles: **"Owner Master Team."**
- UP phases: **"IECT"** = Inception, Elaboration, Construction, Transition.
- Evolutionary trio: **"Please Spiral Concurrently"** = Prototyping, Spiral, Concurrent.
- Specialized trio: **"Component Aspects Formal"** = CBD, AOSD, Formal Methods.

### 19.3 Quick reference

```text
Software : instructions + data structures + documents | dual role: product + vehicle
Categories: system | business | eng/sci | PC | web | AI | real-time | embedded (ROM)
Chars    : engineered not manufactured | no wear-out | custom built
Layers   : Quality focus > Process > Methods > Tools (CASE)
Framework: Communication > Planning > Modelling > Construction > Deployment
Task set : tasks | work products | QA filters | milestones
Waterfall: fixed reqs | simple | no back-track | no working version mid-dev | deadlock
Incremental: core first | word processor 4 increments | feedback per build | cost > WF
RAD      : parallel teams | business/data/process modeling | reuse | NO high-tech-risk
Prototype: unclear reqs | quick design | "few fixes" trap | implement-then-repair
Spiral   : risk quadrant | medium/high risk | complex reqs | new product line | costly
Concurrent: states inactive/dev/review/baselined/awaiting/revision/done | parallel
CBD      : reuse components | research > integration > architecture > testing
AOSD     : cross-cutting concerns | logging, security, authentication
Formal   : math spec+verify | aircraft, medical, banking, nuclear | reliable, costly
UP       : use-case driven | architecture-centric | risk-driven | I-E-C-T
Agile    : iterative+incremental | 12 principles | rapid working delivery | adapt
XP       : 5 values + pair programming, TDD, CI, refactoring, small releases
Scrum    : sprint (month) | product backlog | sprint backlog | increment
           | roles: PO, SM, team | daily standup | review + retrospective
Exam     : any 2 of 3 sub-questions x 5M per unit | case-study anchored | open book
```

---

## 20. Practice questions

### 20.1 MCQs

1. The technical definition of software includes:
   - A) Hardware, firmware, people
   - B) Instructions, data structures, documents
   - C) Code, compilers, databases
   - D) Programs, networks, servers

2. Which is NOT a characteristic of software?
   - A) It is developed or engineered
   - B) It does not wear out
   - C) It is manufactured in the classical sense
   - D) Most software is custom built

3. As a "vehicle for delivering a product," software acts as:
   - A) A spreadsheet
   - B) Control of the computer (OS), communication (networking), creation of other programs (tools)
   - C) Only a game
   - D) Documentation

4. Software that resides in ROM and controls a device (microwave keypad) is:
   - A) System software
   - B) Embedded software
   - C) Web-based software
   - D) Business software

5. In the layered technology view, the foundation is:
   - A) Tools
   - B) Methods
   - C) Quality focus
   - D) Process

6. CASE stands for:
   - A) Computer-Aided Software Engineering
   - B) Code Analysis and Software Evaluation
   - C) Controlled Application System Environment
   - D) Certified Advanced Software Engineer

7. The correct order of generic framework activities is:
   - A) Planning, Communication, Construction, Modelling, Deployment
   - B) Communication, Planning, Modelling, Construction, Deployment
   - C) Communication, Modelling, Planning, Deployment, Construction
   - D) Planning, Modelling, Communication, Construction, Deployment

8. A task set includes all of the following EXCEPT:
   - A) Tasks to be accomplished
   - B) Work products to be produced
   - C) Quality assurance filters
   - D) Customer payment schedule

9. In Waterfall, once a phase is complete:
   - A) You may revisit it freely
   - B) You cannot go back to the previous phase
   - C) Testing restarts the project
   - D) Deployment happens per phase

10. Waterfall is suitable when:
    - A) Requirements change every week
    - B) Requirements are well known, clear and fixed; the project is short
    - C) Technical risks are high
    - D) Users are unsure of their needs

11. In the incremental word-processor example, the FIRST increment delivers:
    - A) Spelling and grammar checking
    - B) Advanced page layout
    - C) Basic file management, editing, document production
    - D) Cloud collaboration

12. RAD develops components:
    - A) Sequentially, one after another
    - B) In parallel by multiple teams using component reuse
    - C) Only after full requirements freeze
    - D) Without any planning

13. The "customer demands a few fixes to the prototype" problem belongs to:
    - A) Spiral model
    - B) Prototyping model
    - C) Waterfall model
    - D) Formal methods

14. The spiral model is preferred when:
    - A) The project is small and low-risk
    - B) Costs and risk evaluation are important; requirements are complex
    - C) Requirements are fixed and short
    - D) The team is inexperienced

15. The correct order of Unified Process phases is:
    - A) Construction, Inception, Transition, Elaboration
    - B) Inception, Elaboration, Construction, Transition
    - C) Elaboration, Inception, Transition, Construction
    - D) Inception, Construction, Elaboration, Transition

16. XP's five key values are:
    - A) Planning, design, coding, testing, release
    - B) Simplicity, communication, feedback, courage, respect
    - C) Sprint, backlog, increment, review, retro
    - D) Scope, time, cost, quality, risk

17. Writing tests before the actual code is the XP practice called:
    - A) Pair programming
    - B) Refactoring
    - C) Test-Driven Development
    - D) Continuous integration

18. Which is NOT a Scrum role?
    - A) Product Owner
    - B) Scrum Master
    - C) Scrum Team
    - D) Project Manager

19. Logging, security, and authentication as separated common functionalities is:
    - A) Component-based development
    - B) Aspect-oriented software development
    - C) Formal methods
    - D) RAD

20. "Scope creep due to the lack of a definite end-date" is a disadvantage of:
    - A) Waterfall
    - B) Spiral
    - C) Scrum
    - D) Formal methods

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Instructions + data structures + documents |
| 2 | C | Software is developed/engineered, not manufactured |
| 3 | B | OS control, networking, software tools |
| 4 | B | Embedded = ROM-resident device control |
| 5 | C | Quality focus is the foundation |
| 6 | A | Computer-Aided Software Engineering |
| 7 | B | The deck's canonical order |
| 8 | D | Task set = tasks, products, QA filters, milestones |
| 9 | B | Sequential, no return |
| 10 | B | Waterfall when-to-use list |
| 11 | C | Increment 1 = file management, editing, document production |
| 12 | B | RAD = parallel teams + component-based construction |
| 13 | B | Prototyping problem area |
| 14 | B | Spiral's when-to-use |
| 15 | B | Inception, Elaboration, Construction, Transition |
| 16 | B | XP values |
| 17 | C | TDD definition |
| 18 | D | Scrum defines only three roles |
| 19 | B | AOSD = cross-cutting concerns |
| 20 | C | Scrum disadvantage (no end-date) |

---

### 20.2 Short-answer questions

**Q1. Define software with its technical definition and give the dual role of software.**

**Answer:** Software = programs providing desired functionality; technically: instructions (desired functions/performance when executed), data structures (adequately manipulate information), documents (describe operation and use). Dual role: a **product** - an information transformer (producing, managing, acquiring, modifying, displaying, transmitting information); and a **vehicle for delivering a product** - controlling the computer (OS), communicating information (networking), creating other programs (tools).

---

**Q2. State the three characteristics of software and contrast hardware vs software failure.**

**Answer:** (1) Developed/engineered, not manufactured; (2) does not wear out; (3) mostly custom built despite component-based trends. Hardware: physical faults, wear-and-tear, bathtub curve (burn-in -> steady -> wear-out). Software: design faults/bugs; idealized curve rises as changes introduce defects and flattens after fixes - software never wears out, but change raises failure intensity.

---

**Q3. Explain software engineering as a layered technology.**

**Answer:** Quality focus at the foundation; **Process** layer - management control of the project, continuous process improvement (milestones, quality ensured, change managed); **Methods** layer - proven techniques for communication, requirements analysis, design, construction, testing, support; **Tools** layer - automation of systematic activities, CASE (testing tools, bug/issue tracking).

---

**Q4. List the five generic framework activities and describe a task set.**

**Answer:** Communication (stakeholder contact, requirements gathering), Planning (workflow, technical tasks, risks, resources, schedule), Modelling (requirements analysis, design), Construction (code, testing), Deployment (delivery, feedback, support). A task set = the actual work for one engineering action: list of tasks + work products + QA filters + milestones.

---

**Q5. When is the Waterfall model appropriate, and what are its drawbacks?**

**Answer:** Appropriate: requirements well known, clear, fixed; stable product definition; understood technology; no ambiguity; ample expert resources; short project. Drawbacks: cannot accommodate late changes; no working version during development (mistakes found late); deadlock from any delayed step; not suitable for large projects.

---

**Q6. Differentiate the Waterfall and Incremental models with the word-processor example.**

**Answer:** Waterfall builds everything, delivers once at the end; incremental delivers a core product first, then adds increments (1: file management/editing/document production; 2: sophisticated editing; 3: spelling/grammar; 4: advanced page layout). Incremental gives early working software, per-build feedback, easier risk handling - at the cost of upfront whole-system definition and higher total cost than Waterfall.

---

**Q7. Describe the RAD model and its three modeling sub-phases.**

**Answer:** Incremental model with **parallel teams** and component-based construction. Communication (understand the business), Planning (parallel teams), Modelling: **business modeling** (information flows - what, who generates, where from/to), **data modeling** (refine into data objects), **process modeling** (transform data objects into the information flow implementing the business); Construction (reuse pre-built components, auto code generation, testing); Deployment (deliver + feedback). Pros: speed, reuse; cons: needs many people, fails if not modularizable, unsuitable for high technical risk.

---

**Q8. When should the spiral model be used, and what are its strengths/weaknesses?**

**Answer:** Use when cost and risk evaluation matter, for medium/high-risk projects, unsure users, complex requirements, new product lines, expected significant changes. Strengths: heavy risk analysis (avoidance enhanced), good for large projects, strong approval/documentation control, late functionality additions, early software. Weaknesses: costly, needs risk-analysis expertise, success depends on that phase, unsuitable for small projects.

---

### 20.3 Long-answer questions

**Q1. Explain the nature of software: definition, dual role, application categories, characteristics, and the failure curves.**

**Answer:** Technical definition (instructions/data structures/documents); dual role (product + vehicle); the 8 application categories with examples; the 3 characteristics; hardware (physical faults, bathtub) vs software (design faults, rises-with-change) failure comparison - draw both curves (Sections 1.1-1.5).

---

**Q2. Explain the layered technology view of software engineering and the best practices table.**

**Answer:** Quality focus foundation + Process/Methods/Tools layers with their exact deck descriptions and examples (milestones/QA/change management; communication-to-support techniques; CASE tools) + the 15 best practices condensed to a table (Section 3) - pick 8-10 rows to quote.

---

**Q3. Describe the generic process model: framework activities, task sets, and umbrella activities.**

**Answer:** Software process = framework + umbrella activities; the five activities in order with contents; the four lists of a task set; umbrella definition (progress, quality, change, risk control throughout) + the standard Pressman list as support (Section 4).

---

**Q4. Explain the Waterfall model with its scenario: when to use, advantages, disadvantages.**

**Answer:** Sequential flow diagram (Communication -> Planning -> Modelling -> Construction -> Deployment); when-to-use list; advantages (simple); the four drawbacks; the **Library Management System** scenario - fixed requirements deliver in six months, and the "five books instead of three" change after coding forces full-phase rework -> time/cost; house-building analogy (Section 6).

---

**Q5. Explain the Incremental and RAD models with examples and scenarios.**

**Answer:** Incremental: definition, word-processor increments, when-to-use, adv/disadv, library Book-Search urgency scenario, one-line Waterfall contrast. RAD: incremental + parallel teams; the five phases with the three modeling sub-types; adv/disadv incl. the no-high-technical-risk rule (Sections 7-8).

---

**Q6. Explain the evolutionary models: prototyping, spiral, and concurrent.**

**Answer:** Evolutionary definition (increasingly complete versions); prototyping flow + when + problem areas + adv/disadv; spiral: iterative + systematic, evolutionary releases, risk quadrant, when-to-use, adv/disadv; concurrent: simultaneous activities, the seven states, the communication/modelling example, adv/limitations (Section 9).

---

**Q7. Explain the specialized process models and the Formal Methods Model.**

**Answer:** CBD: reusable components, four process steps, component library, reuse savings; AOSD: cross-cutting concerns (logging, security, authentication); Formal Methods: mathematical specification/verification, aircraft/medical/banking/nuclear applications, adv/disadv (Section 10).

---

**Q8. Explain the Unified Process, Agile (with principles), XP, and Scrum.**

**Answer:** UP: iterative+incremental, use-case driven/architecture-centric/risk-driven, I-E-C-T phases. Agile: definition, iterative+incremental builds, the 12 principles (brief), adv/disadv. XP: values (simplicity, communication, feedback, courage, respect) + practices (pair programming, TDD, CI, refactoring, small releases) + adv/disadv. Scrum: definition, artifacts (product backlog, sprint backlog, increment), vocabulary (user story, epic, sprint planning, daily standup, sprint review, retrospective), three roles, characteristics, adv/disadv (Sections 11-14).

---

**Q9. (Past-paper style) A university wants an Online Voting System with strict authentication, one-vote-per-student, anonymity, high availability, and security. Which SDLC model do you choose and why? Compare with Waterfall and Agile.**

**Answer:** Use Framework A + C (Section 17.3): argue risk-driven/iterative choice (Spiral-style risk analysis or incremental with strict regression) - security and reliability demand early and continuous testing, which Waterfall postpones to the end; Agile gives rapid delivery but demands strict definition-of-done and regression discipline for security features; close with the delivery story and feedback loops.

---

## 21. Glossary

| Term | Meaning |
|---|---|
| SDLC | Software Development Life Cycle - synonym for a software process model |
| Prescriptive process model | Model prescribing ordered activities, actions, tasks, milestones, work products |
| CASE | Computer-Aided Software Engineering (tools layer) |
| Framework activity | One of the five: Communication, Planning, Modelling, Construction, Deployment |
| Umbrella activity | Continuous support activity controlling progress, quality, change, risk |
| Task set | Tasks + work products + QA filters + milestones for an engineering action |
| Classic life cycle | Another name for the Waterfall (linear sequential) model |
| Core product | The first working delivery in the incremental model |
| Business / data / process modeling | RAD's three modeling sub-phases (information flow -> data objects -> implementation flow) |
| Prototype | Quick, visible working model used to refine requirements ("the first system") |
| Spiral quadrant | One framework-activity segment of the spiral loop (risk analysis is the signature one) |
| Baselined | Concurrent-model state: a version formally accepted as a basis for change |
| Cross-cutting concern | Functionality spanning modules (logging, security, authentication) - AOSD |
| Formal methods | Mathematical specification and verification for zero-failure domains |
| Unified Process (UP) | Use-case driven, architecture-centric, risk-driven iterative framework; I-E-C-T |
| Sprint | Short (deck: month-long) Scrum iteration producing an increment |
| Product backlog | Prioritized list of requirements (user stories/epics) owned by the Product Owner |
| Sprint backlog | Items planned for the current sprint |
| Increment | Usable product slice produced by a sprint |
| Daily standup | Short daily Scrum meeting (inspection + adaptation) |
| Sprint review / retrospective | End-of-sprint product demo / process-improvement meeting |
| User story / Epic | Small requirement unit / large story decomposable into stories |
| Pair programming | XP practice: two developers, one workstation |
| TDD | Write tests before code (XP practice; also Unit 5 TDD section) |
| Refactoring | Improve code structure without changing behaviour |
| Continuous integration | Frequently merge to main to catch conflicts early |
| Scope creep | Uncontrolled growth of scope (Scrum disadvantage: no fixed end-date) |
| Bathtub curve | Hardware failure curve: burn-in -> useful life -> wear-out |

---

## 22. Unit 1 checklist

- [ ] Define software (instructions + data structures + documents) and its dual role.
- [ ] List the 8 application categories with one example each.
- [ ] Quote the 3 software characteristics and contrast hardware/software failure curves.
- [ ] Draw the layered technology (quality focus -> Process -> Methods -> Tools) with examples.
- [ ] Recite the 15 best practices (any 8-10 confidently).
- [ ] Order the 5 framework activities and define a task set (4 lists) + umbrella activities.
- [ ] Waterfall: flow, when-to-use (6 points), 1 advantage, 4 drawbacks, library scenario + "five books" change consequence.
- [ ] Incremental: core-product-first, word-processor increments, when-to-use, adv/disadv, Book-Search scenario.
- [ ] RAD: parallel teams, 5 phases with the 3 modeling types, adv/disadv, no-high-risk rule.
- [ ] Prototyping: flow, when-to-use, 2 problem areas, adv/disadv.
- [ ] Spiral: iterative + systematic, risk quadrant, 6 when-to-use points, adv/disadv.
- [ ] Concurrent: states, simultaneity, example transition, adv/limitations.
- [ ] CBD steps, AOSD cross-cutting concerns, Formal Methods applications + adv/disadv.
- [ ] UP: 3 characteristics + 4 phases in order.
- [ ] Agile: definition, 12 principles, 5 advantages, 3 disadvantages.
- [ ] XP: 5 values + 5 practices + adv/disadv.
- [ ] Scrum: definition, artifacts, 8 process terms, 5 characteristics, 3 roles, how-it-works, adv/disadv.
- [ ] Product-vs-process duality argument.
- [ ] Fill the master comparison table from memory.
- [ ] Practise Frameworks A-D against both past-paper questions.

---

**Next chapter when you are ready:** Unit 2 - Requirements Engineering (requirements gathering, QFD, usage scenarios, elicitation). Say "unit 2".
