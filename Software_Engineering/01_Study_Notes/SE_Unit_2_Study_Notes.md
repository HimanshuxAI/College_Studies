# Unit 2: Requirements Engineering

**Course:** 23CSE2003 - Software Engineering  
**Unit:** II - Requirements Engineering (9 hours) | **CO2: Analyze and model software requirements of a software system**  
**Prepared from:** `UNIT_2_SE_PPT.pptx.pdf` (75 slides) - MIT School of Computing + **both past papers** (Odd Sem ESE 2025-26, Even Sem ESE 2024-25). Syllabus: Requirements Engineering, Requirements Gathering, Quality Function Deployment, Usage Scenarios, Elicitation Work Products, Developing Use Cases, Building the Requirements Model, Negotiating Requirements, Validating Requirements, Analysis (Scenario-Based Modeling, UML Models, Flow-Oriented Modeling), Behavioral Modeling, Agile User Stories, Personas, Use Case Development, SRS Preparation.

---

## 0. How to use these notes

1. Sections 1-5 are the **RE base**: the RE tasks, requirements gathering, QFD, usage scenarios, use cases, and the Hospital Management System (HMS) case study - short-answer territory.
2. Sections 6-15 follow the deck in order: the requirements model, negotiation, validation, analysis, UML, flow-oriented (DFD) and behavioral modeling, user stories, personas, the SRS, and the TradeX case study - long-answer territory.
3. Section 16 is the **master comparison set** and Section 17 shows the **exact past-paper questions** with answer frameworks - your paper has asked SRS, use case, QFD, prioritization, and gathering questions in every set.
4. Revise with Sections 18-19 and practise with Section 20.

---

## 1. Requirements Engineering: definition and tasks

### 1.1 Definition (memorize)

**Requirements Engineering (RE)** is the foundational process of **defining, documenting, and maintaining** the exact needs and expectations for a software system. It acts as the **master blueprint** for a project: developers, testers, and stakeholders know exactly what the system must do and why **before coding begins**.

### 1.2 The RE task set (all five)

| # | Task | What it does (deck definition) |
|---|---|---|
| 1 | **Feasibility study** | A preliminary evaluation to determine if a proposed project is **technically possible, economically viable, and practically justifiable**. It identifies risks, costs, and benefits early, preventing organizations from wasting time and resources on doomed projects |
| 2 | **Requirements elicitation** | Discovering, gathering, and defining the system's needs **directly from stakeholders**; the foundational phase that bridges the gap between what users actually need and what developers build |
| 3 | **Requirements specification** | The structured process of defining and documenting **exactly what the system must do and how it should perform**; bridges client expectations and developer actions and produces the formal **SRS** document - the blueprint for the entire project |
| 4 | **Requirements verification and validation (V&V)** | Ensures software is built correctly and meets user needs. **Verification** checks the requirements document is complete and accurate ("Are we building the product **right**?"); **validation** tests if the final system fulfills the actual business objectives ("Are we building the **right** product?") |
| 5 | **Requirements management** | The **continuous** process of identifying, documenting, tracking, and controlling changes to requirements throughout the lifecycle; keeps the final product aligned with user needs and business goals while scopes and costs evolve |

---

## 2. Requirements gathering and elicitation techniques

### 2.1 What gathering combines

Requirements gathering combines elements of **problem solving, elaboration, negotiation, and specification**. For a collaborative, team-oriented approach, stakeholders work together to **identify the problem, propose elements of the solution, negotiate different approaches, and specify a preliminary set of solution requirements**.

### 2.2 The five elicitation techniques (memorize)

| # | Technique | Deck definition |
|---|---|---|
| 1 | **Interviews** | One-on-one discussions to explore requirements |
| 2 | **Workshops / focus groups** | Collaborative sessions to reach consensus |
| 3 | **Observation (job shadowing)** | Analyzing how users interact with current systems |
| 4 | **Questionnaires** | Structured data collection from many users |
| 5 | **Prototyping** | Visual or functional mock-ups for early feedback |

### 2.3 Collaborative requirement gathering

- **Nonfunctional requirements and stakeholder concerns:** stakeholder concerns about **accuracy, security, and data accessibility** are considered within the system's context; these concerns form the **basis for nonfunctional requirements**.
- **Critical questions for feasibility and market competitiveness:** the system's **feasibility**, **competitive market entry**, **resource availability**, and **performance alignment with customer needs** - these factors determine the project's viability and strategic alignment.

---
## 3. Quality Function Deployment (QFD)

### 3.1 Definition and origin

**QFD, also called the "House of Quality,"** is a planning tool that captures what customers want and systematically maps it onto the **technical characteristics engineers must deliver** - before a single line of code is written. It is a structured method for **translating customer needs into technical requirements**.

- **Origin:** developed by **Yoji Akiji and Shigeru Mizuno (1966)** for manufacturing, later adapted for software requirements engineering.
- **Core idea chain:** Voice of the Customer -> QFD translation -> Technical Requirements.

### 3.2 Why use QFD in software engineering (3 reasons)

| Benefit | Meaning |
|---|---|
| **Keeps the customer central** | Requirements trace directly back to real user needs, not assumptions made in a meeting room (informally gathered requirements drift from what users value) |
| **Prioritizes by evidence** | Features are ranked by customer importance and competitive benchmarking, not by opinion |
| **Reduces costly rework** | Catching misaligned requirements at the planning stage is far cheaper than fixing them after release |

### 3.3 The House of Quality pieces (deck example: Food Delivery App)

| Piece | Question it answers | Food-delivery example |
|---|---|---|
| **WHATs** (customer needs) | What does the customer want? | "Fast checkout", "Reliable delivery ETA", "Easy order tracking" |
| **HOWs** (engineering characteristics) | Which engineering feature serves each need? | API response time, GPS ping frequency, push-notification logic |
| **Relationship matrix** | Which HOW supports which WHAT, and how strongly? | Matrix in 3.4 |
| **Priority ranking** | Which engineering targets do we invest in first? | Table in 3.5 |

### 3.4 The relationship matrix, applied

Legend: **S** = strong relationship, **M** = medium, **W** = weak, blank = no relationship. **Only the strong (S) links matter for prioritization** - they show exactly which engineering characteristic to build first for each customer need.

| Customer need (WHAT) | Delivery routing algorithm | GPS ping frequency | Saved payment methods | Load-balanced queue |
|---|---|---|---|---|
| Food arrives hot | **S** | | | |
| Know where my order is | | **S** | | |
| Fast checkout (<30s) | | | **S** | |
| App stable at peak hours | | | | **S** |

The table above keeps the dominant strong link per row (confirmed by the priorities in 3.5). The deck's full matrix (slide 14) also marks weak and medium links - for example a medium link near stability and a weak link near food temperature - but the PDF text export flattens the grid, so do not memorize those secondary cells; memorize the strong links and the legend.

### 3.5 Step 2: map needs to engineering targets (simplified House of Quality)

| Customer need | Wt | Engineering characteristic | Priority |
|---|---|---|---|
| Food arrives hot | 5 | Delivery-partner routing algorithm | High |
| Know where my order is | 4 | Live GPS ping every 10 seconds | High |
| Fast checkout (<30s) | 4 | One-tap saved payment methods | Med |
| App stable at peak hours | 5 | Load-balanced order-queue service | High |

**Wt = importance weight (1-5)** rated by the surveyed users. QFD makes the link explicit: **high-weight needs drive the highest engineering priority**. (Slide 16 carries the full House of Quality as a figure with no text.)

---

## 4. Usage scenarios and use cases

### 4.1 Usage scenario

A **usage scenario** is a **concrete, narrative description of one specific path a real user takes through the system** - written in plain language, from the user's point of view.

| Property | Meaning |
|---|---|
| **Concrete** | One specific instance - a named person doing a specific task, not the general case |
| **Narrative** | Told as a story, in order, the way the user actually experiences it |
| **Early and informal** | Used early in elicitation to surface needs before formal structure is imposed |

### 4.2 Use case

A **use case** is a **structured, generalised description of how one or more actors interact with the system to achieve a specific goal**.

| Standard component | Meaning |
|---|---|
| **Actor(s)** | Who or what initiates it |
| **Preconditions** | What must be true beforehand |
| **Main flow** | The normal step sequence |
| **Alt / exception flows** | Variations and errors |
| **Postconditions** | What is true once complete |

**Why formalise?** (1) testable, traceable requirements; (2) a shared business / development contract; (3) a basis for test-case design.

---

## 5. Case study: Hospital Management System (HMS)

The deck's running case study applies usage scenarios, elicitation work products, and use cases to a real, familiar domain.

### 5.1 System snapshot and stakeholders

What the HMS does: registers and manages patient records; schedules doctor appointments; handles admissions, beds, and discharge; manages billing and insurance claims; tracks pharmacy / lab orders.

| Actor | Role |
|---|---|
| **Patient** | Registers, books appointments |
| **Receptionist** | Front-desk registration |
| **Doctor** | Consults, diagnoses, prescribes |
| **Nurse** | Vitals, ward care |
| **Billing Clerk** | Invoicing, insurance |

### 5.2 Usage scenario: booking an appointment

**Actor:** Meera, a returning patient. **Goal:** see a cardiologist this week.

1. Meera logs into the patient portal using her mobile number.
2. She searches cardiologists and filters by this week's availability.
3. The system shows Dr. Rao has a 4:30 PM slot on Thursday.
4. Meera selects the slot and confirms her insurance details.
5. The system reserves the slot and sends a confirmation.
6. Meera gets a reminder the day before her visit.

### 5.3 Elicitation work products (what elicitation produced)

| Work product | Example produced for HMS |
|---|---|
| **Usage scenario** | Meera books a cardiology appointment |
| **Use case model** | Register Patient, Book Appointment, Admit Patient |
| **User stories** | "As a patient, I want to reschedule online." |
| **Domain glossary** | OPD, IPD, Bed occupancy, Co-pay |
| **Business rules** | No booking outside doctor's shift hours |
| **UI prototype** | Wireframes for patient portal booking |

### 5.4 Use case diagram (draw this)

System boundary box labelled "Hospital Management System" containing the use cases **Book Appointment**, **Check Doctor Availability**, **Send Confirmation**; stick-figure actors outside: **Patient (primary)** on the left, **Receptionist (assists walk-ins)** on the right, each connected by association lines to the use cases.

### 5.5 Use case description: Book Appointment

| Field | Description |
|---|---|
| **Precondition** | Patient is registered and logged into the portal |
| **Main flow** | Search doctor -> select slot -> confirm -> system reserves |
| **Alternate flow** | No slots available -> system suggests next option |
| **Exception flow** | Insurance validation fails -> booking held, patient notified |
| **Postcondition** | Appointment reserved; confirmation sent to patient and doctor |

### 5.6 Advantages of use cases (4)

1. The list of goal names provides the **shortest summary of what the system will offer**.
2. It gives an **overview of the roles** of every component in the system (users, administrators, and so on).
3. It helps **define the user's need extensively** and explore how it will work.
4. It **provides answers to many questions** that would pop up if we started a project unplanned.

---
## 6. Building the requirements model

### 6.1 Definition and why modelling matters

**Requirement modelling** is the process of representing the software requirements in a **structured and visual form** so that customers, analysts, designers, and developers have a **common understanding** of what the system should do and how it should behave. It uses diagrams, models, and specifications to represent the system's **functionality, data, behavior, and interactions**.

Why it is important (6):

1. Provides a clear understanding of system requirements.
2. Reduces ambiguity and misunderstandings.
3. Helps identify missing or conflicting requirements.
4. Acts as a blueprint for system design.
5. Improves communication among stakeholders.
6. Makes validation and testing easier.

### 6.2 The five element families

| # | Family | Describes | Purpose | Models used |
|---|---|---|---|---|
| 1 | **Scenario-based** | How users interact with the system | Understand the system from the user's perspective | Use cases, user stories, activity scenarios |
| 2 | **Class-based** | Objects (classes), their attributes, methods, and relationships | Identify the important entities in the system | Class diagram, CRC cards (Class-Responsibility-Collaboration) |
| 3 | **Behavioral** | How the system behaves when events occur | Model dynamic behavior and state changes | State diagram, state machine, sequence diagram, activity diagram |
| 4 | **Flow-oriented** | How information flows through the system | Represent inputs, processing, data stores, and outputs | Data Flow Diagram (DFD) |
| 5 | **Pattern-based** | Reusable solutions to common requirement problems | Reuse proven requirement patterns and reduce development effort | Example: the Login pattern |

### 6.3 Worked mini-examples (HMS)

**Class-based - classes, attributes, methods:**

| Class | Attributes | Methods |
|---|---|---|
| Patient | PatientID, Name, Age | Register(), UpdateProfile() |
| Doctor | DoctorID, Name, Specialization | ViewSchedule() |
| Appointment | AppointmentID, Date, Time | Book(), Cancel() |

**Behavioral - appointment state chain:** Requested -> Confirmed -> Completed -> Closed.

**Flow-oriented - appointment flow:** Patient -> Submit Appointment Request -> Hospital System -> Appointment Database -> Confirmation.

**Pattern-based - the Login pattern** is reused in many systems: Hospital Management System, Banking System, Library Management System, Student Portal.

---

## 7. Negotiating and validating requirements

### 7.1 Negotiating requirements

**Requirement negotiation** is the process of **resolving conflicts among stakeholders** by discussing different viewpoints, evaluating alternatives, and reaching a **mutually acceptable agreement** on the system requirements.

**Why is negotiation needed?** Different stakeholders often have different expectations:

| Stakeholder | HMS requirement |
|---|---|
| Doctor | Wants quick access to patient history |
| Receptionist | Wants easy appointment scheduling |
| Patient | Wants online appointment booking |
| Developer | Wants technically feasible requirements |

**The Win-Win model - four major steps:**

| Step | Meaning | HMS example |
|---|---|---|
| 1. **Win conditions** | What each stakeholder expects or needs - the goals that make each stakeholder feel successful | Doctor wants patient records within 2 seconds |
| 2. **Issues** | Conflicts or disagreements between win conditions that cannot be satisfied simultaneously | Patient: "I want appointment booking 24x7" vs Management: "We don't want to spend money on cloud servers" |
| 3. **Options** | Possible solutions to resolve the identified issues; the team brainstorms alternatives | Brainstorm alternatives (staged availability, on-premise hosting, and so on) |
| 4. **Agreements** | After discussing all options, stakeholders agree on the best solution - it becomes the **final negotiated requirement** | The agreed booking-availability rule |

### 7.2 Validating requirements

As each element of the requirements model is created, it is examined for **inconsistency, omissions, and ambiguity**. The requirements are then **prioritized by the stakeholders** and grouped into **requirements packages** that will be implemented as **software increments**.

**A review of the requirements model asks (memorize the 12 questions):**

1. Is each requirement consistent with the overall objectives for the system/product?
2. Have all requirements been specified at the proper level of abstraction (no inappropriate technical detail at this stage)?
3. Is the requirement really necessary, or is it an add-on feature not essential to the objective?
4. Is each requirement **bounded and unambiguous**?
5. Does each requirement have **attribution** - a source (generally a specific individual) noted for it?
6. Do any requirements conflict with other requirements?
7. Is each requirement **achievable** in the technical environment that will house the system?
8. Is each requirement **testable**, once implemented?
9. Does the requirements model properly reflect the **information, function, and behavior** of the system?
10. Have requirements **patterns** been used to simplify the model?
11. Have all patterns been **properly validated**?
12. Are all patterns **consistent with customer requirements**?

**Validation techniques (5):** reviews and walkthroughs; prototypes; simulations; checklists; traceability to design/test artifacts.

---
## 8. Requirements analysis

### 8.1 Definition and objectives

**Requirement analysis** is the process of **refining the requirements gathered during elicitation**, identifying inconsistencies, **prioritizing requirements**, and developing **analysis models** that describe what the software must do.

Objectives (6):

1. Understand the customer's actual needs.
2. Identify functional and non-functional requirements.
3. Remove ambiguity and conflicts.
4. Prioritize requirements.
5. Check feasibility and consistency.
6. Create requirement models for software design.

### 8.2 Objective and philosophy

In requirements modeling the focus is on defining **"what"** the system must do, **not "how"** it will do it: user interactions, system functions, behaviors, interfaces, and constraints. A complete specification may not be possible initially, so the approach is **iterative**.

### 8.3 Eight analysis rules of thumb (memorize)

| # | Rule | Meaning |
|---|---|---|
| 1 | **Focus on what, not how** | Describe what the system should do; avoid implementation details (languages, databases, algorithms) |
| 2 | **Represent the information domain** | Model all important data entities, attributes, and relationships |
| 3 | **Define the functions** the software must perform | Identify all major functions and services |
| 4 | **Model the behavior** of the system | Describe how it behaves when events occur or how it changes state |
| 5 | **Partition the model** | Break a large, complex system into smaller, manageable modules |
| 6 | **Keep the model simple** | Easy to read, easy to modify, easy to validate |
| 7 | **Delay design decisions** | Do not think about implementation during analysis |
| 8 | **Review and validate continuously** | Regular stakeholder reviews for correctness, completeness, consistency; incorporate feedback before design |

### 8.4 Requirements modelling approaches

Model elements: **scenario-based** (user interactions and activity sequences), **class-based** (objects, operations, relationships, collaborations), **behavioral** (changes in system state due to external events), **flow-oriented** (data transformations through system functions). **Project variation:** the specific modeling elements and their content may vary, with a focus on **simplicity and value addition**.

---

## 9. Scenario-based modelling and formal use cases

### 9.1 Artefacts and objectives

Scenario-based elements depict **how the user interacts with the system** and the specific **sequence of activities** that occur as the software is used.

Primary artefacts: **use cases, use case diagrams, user stories, activity scenarios**.

Objectives (5): understand system functionality from the user's viewpoint; identify interactions between users and the system; capture functional requirements; improve communication with stakeholders; define **system boundaries**.

### 9.2 Writing formal use cases (the outline)

| Outline element | Deck description |
|---|---|
| **Goal in context** | Identifies the overall scope of the use case |
| **Precondition** | Describes what is known to be true before the use case is initiated |
| **Trigger** | Identifies the event or condition that "gets the use case started" |
| **Scenario** | Lists the specific actions required by the actor and the appropriate system responses |
| **Exceptions** | Identify the situations uncovered as the preliminary use case is refined |

---

## 10. UML models

### 10.1 What UML is

The **Unified Modeling Language (UML)** is a **standardized modeling language** used in software engineering to **visualize, specify, construct, and document** the artifacts of a software system. UML provides diagrams and techniques to create abstract models of a system, simplifying the complexity of software design and development.

### 10.2 Structural diagrams (static aspects)

| Diagram | Shows |
|---|---|
| **Class diagram** | The classes within a system and their relationships |
| **Object diagram** | Instances of classes at a particular moment |
| **Component diagram** | The organization and dependencies among software components |
| **Deployment diagram** | The physical deployment of artifacts on nodes |

(Behavioral diagrams - state machine, sequence, activity - appear in Section 12.)

### 10.3 Purpose and benefits (4)

1. **Visualization** - understand the structure and behavior of complex systems.
2. **Communication** - a common language for developers, stakeholders, and project managers.
3. **Design and analysis** - aids design of new systems and analysis of existing ones, ensuring completeness and correctness.
4. **Documentation** - a reference throughout the lifecycle, supporting maintenance and updates.

UML models support phases from requirement analysis to design and implementation, enhancing clarity and collaboration.

---
## 11. Requirements modelling strategies: flow-oriented modeling

### 11.1 What a modelling strategy is

**Requirements modelling strategies** are the different approaches used to represent and organize software requirements so that they are easy to **understand, analyze, validate, and convert into a software design**.

### 11.2 What flow-oriented modeling is

A modeling approach that shows **how data objects are transformed as they move through a system**. It answers one core question: **as an input becomes an output, what processing steps and stored data does it pass through?**

- **Also known as:** Data Flow Diagramming (DFD) - rooted in **structured analysis**.
- **Focus:** data movement and transformation, **not control logic or timing**.
- **Best suited for:** data-intensive systems - information systems, business applications.
- **Produced from:** the data dictionary and the requirements gathered during analysis.
- **Pattern:** INPUT -> PROCESS -> OUTPUT. Deck example: Customer -> 1.0 ValidateOrder -> D1 Orders -> 2.0 Generate Invoice -> Invoice.

### 11.3 The four DFD symbols (memorize)

| Symbol | Meaning |
|---|---|
| **External entity** | A source or destination of data - a person, organization, or system outside the boundary |
| **Process** | A transformation of incoming data flow(s) into outgoing data flow(s) |
| **Data flow** | The path along which a data object moves from one part of the system to another |
| **Data store** | A repository of data at rest, to be accessed later by one or more processes |

### 11.4 DFDs are built in levels

| Level | Name | What it shows |
|---|---|---|
| **Level 0** | Context diagram | The entire system as a **single process**, surrounded by external entities; establishes the **system boundary** |
| **Level 1** | Overview diagram | The single process expanded into its major sub-processes, data stores, and the flows between them |
| **Level 2+** | Detailed diagrams | Each Level-1 process decomposed further, until a process is a single, well-defined function |

Each level refines the one before it - decomposition continues until every process is simple enough to specify directly.

### 11.5 Six guidelines for building the flow model

1. **Level 0 should show the system as a single bubble** - begin with one process representing the complete system.
2. **Primary input/output should be carefully noted** - identify every external entity before decomposing further.
3. **Refinement should begin by isolating candidate processes** - data objects and their transformations become processes at the next level.
4. **All flows and stores should be named meaningfully** - names reflect the information they carry, not implementation detail.
5. **Flow continuity must be maintained level to level** - every input/output at one level must reappear correctly at the next level down.
6. **Refine one bubble at a time** - decompose a single process fully before moving to the next.

---

## 12. Behavioral modeling (and the flow vs behavioral comparison)

### 12.1 What behavioral modeling is

Where flow-oriented modeling asks "what happens to the data," behavioral modeling asks **"how does the system act over time."** It represents the **states** a system can occupy and the **events** that cause it to move between them.

| Concept | Definition |
|---|---|
| **State** | A set of observable circumstances that characterizes the behavior of the system at a point in time |
| **Event** | An occurrence that causes the system to change state, or to take some action |
| **Transition** | The path between two states, triggered by an event, sometimes producing an action |

A finite number of states connected by labeled transitions is a **State Transition Diagram (STD)**. Deck example: **Locked -> Unlocked** on the event "correct code entered."

### 12.2 Creating a behavioral model step by step (6 steps)

1. **Evaluate all use cases** - understand the sequence of interactions between the system and its actors.
2. **Identify events and responses** - list every external and internal event and how the system must respond.
3. **List the states** - for each event, identify the state the system is in when it receives that event.
4. **Build a sequence / event table** - tabulate states against events to reveal every valid transition.
5. **Draw the state transition diagram** - states as nodes; transitions as labeled, directed edges.
6. **Review against requirements** - confirm every state is reachable and every event has a defined effect.

### 12.3 Event / state table - ATM example

| Current state | Event | Next state |
|---|---|---|
| Idle | Card inserted | Reading Card |
| Reading Card | PIN entered (valid) | Awaiting Selection |
| Reading Card | PIN entered (invalid) | Idle |
| Awaiting Selection | Withdrawal chosen | Dispensing Cash |
| Dispensing Cash | Cash taken | Idle |

### 12.4 Worked STD: order lifecycle

Nodes = states; arrows = transitions, each labeled with the triggering event.

| From state | Event | To state |
|---|---|---|
| Placed | Payment verified | Confirmed |
| Placed | Payment declined | Cancelled |
| Confirmed | Items packed | Shipped |
| Confirmed | Customer cancels | Cancelled |
| Shipped | Carrier delivers | Delivered |

### 12.5 Flow-oriented vs behavioral modeling (deck comparison - quote it)

| Aspect | Flow-Oriented Modeling | Behavioral Modeling |
|---|---|---|
| Question asked | What happens to the data? | How does the system act over time? |
| Core diagram | Data Flow Diagram (DFD) | State Transition Diagram (STD) |
| Building blocks | Process, data flow, store, entity | State, event, transition, action |
| Reveals | Transformations and data dependencies | Sequencing, timing, and control logic |
| Typical fit | Data-intensive, information systems | Real-time, reactive, and control-heavy systems |

---
## 13. Agile user stories, personas, use case development

### 13.1 Agile user stories

A **user story** is a **short, simple description of a software feature written from the end user's perspective**; it helps teams understand user needs and deliver value incrementally.

**Standard format:** As a [type of user], I want [goal], so that [benefit].

**Example:** As a customer, I want to reset my password so that I can regain access to my account if I forget it.

**Key characteristics (INVEST - memorize):**

| Letter | Stands for |
|---|---|
| **I** | Independent |
| **N** | Negotiable |
| **V** | Valuable |
| **E** | Estimable |
| **S** | Small |
| **T** | Testable |

**Benefits (4):** focuses on customer needs; encourages collaboration; supports Agile planning and prioritization; simplifies testing through acceptance criteria.

### 13.2 Personas

A **persona** is a **fictional but realistic representation of a target user based on research and user data**; it helps teams understand users' goals, behaviors, and challenges to design better products.

**Example persona (deck):** Name: Sarah Johnson; Role: Online Shopper; Age: 30 years; Goals: buy products quickly and securely; Challenges: slow checkout process, difficult navigation.

**Why use personas (4):** understand user needs and expectations; guide feature prioritization and UI/UX design; improve communication among stakeholders; build user-centered software solutions.

**Key components (6):** Name, Demographics, Goals, Behaviors, Pain Points, Technical Skills.

### 13.3 Use case development

A use case describes **how a user (actor) interacts with a software system to achieve a specific goal**; it captures the system's **functional requirements from the user's perspective**.

| Component | Meaning |
|---|---|
| **Actor** | User or external system |
| **Goal** | Objective the actor wants to achieve |
| **Preconditions** | Conditions before the use case starts |
| **Main flow** | Normal sequence of interactions |
| **Alternative flow** | Optional or exception scenarios |
| **Postconditions** | Outcome after successful completion |

**Example - Login use case:** Actor: Customer; Goal: access the application; Main flow: enter username -> enter password -> click Login -> system verifies credentials -> dashboard is displayed.

**Benefits:** clarifies requirements; improves stakeholder communication; supports system design and testing.

---

## 14. Software Requirements Specification (SRS)

### 14.1 What an SRS is and when it is justified

An **SRS** is a document created when a **detailed description of all aspects of the software to be built must be specified before the project commences**.

- A **formal SRS is not always written** - in many cases effort spent on an SRS might be better spent on other software engineering activities.
- An SRS **may be justified** when: (1) software is to be developed **by a third party**; (2) a **lack of specification would create severe business issues**; (3) the system is **extremely complex or business critical**.

### 14.2 Need for an SRS (4)

1. It establishes the **basis for agreement** between the client and the supplier on what the software product will do.
2. It provides a **reference for validation** of the final product.
3. A high-quality SRS is a **prerequisite to high-quality software**.
4. A high-quality SRS **reduces the development cost**.

### 14.3 Characteristics of an SRS (8 - memorize)

1. **Correct** 2. **Complete** 3. **Unambiguous** 4. **Verifiable** 5. **Consistent** 6. **Ranked for importance and/or stability** 7. **Modifiable** 8. **Traceable**

### 14.4 Users of the requirements document

Slide 63 presents this as a figure: the point is that **different project roles read the same requirements document for different purposes** - customers specify and check what they want, developers and contractors understand and build it, testers verify against it, and managers plan from it.

### 14.5 Structure of a requirements document (10 parts - Sommerville-style, as in the deck)

| Part | What it contains |
|---|---|
| **Preface** | Expected readership; version history with rationale for new versions and a summary of changes |
| **Introduction** | The need for the system; its functions; how it works with other systems; how it fits business/strategic objectives |
| **Glossary** | Defines the technical terms; no assumptions about the reader's experience |
| **User requirements definition** | Services provided for the user; non-functional system requirements; natural language, diagrams, or notations customers understand; product and process standards |
| **System architecture** | High-level overview of the anticipated architecture; distribution of functions across modules; reused components highlighted |
| **System requirements specification** | Functional and non-functional requirements in more detail; interfaces to other systems defined |
| **System models** | Graphical models of component relationships: object models, data-flow models, semantic data models |
| **System evolution** | Fundamental assumptions; anticipated changes (hardware evolution, changing user needs); helps designers avoid decisions that constrain future change |
| **Appendices** | Application-specific detail: hardware requirements (minimal/optimal configurations), database requirements (logical organization of data and relationships) |
| **Index** | Alphabetic index plus indexes of diagrams, functions, and so on |

---
## 15. Case study: "TradeX" - Online Stock Trading Platform

### 15.1 Problem statement and stakeholders

A fintech company wants a **secure and responsive online trading platform, TradeX**, that allows users to buy/sell stocks, mutual funds, and ETFs; view live market data; manage portfolios; perform technical analysis; set alerts and execute automated trades.

**Stakeholders (6):** Retail Investors (Users); Admin (Brokers/Managers); SEBI and Compliance Authorities; Banking APIs (for fund transfer); Developers and QA Team; Market Data Providers (NSE/BSE feeds).

### 15.2 Functional and non-functional requirements

**Functional requirements (7):**

1. User account registration with PAN and KYC verification.
2. Fund transfer from bank to brokerage account.
3. Real-time stock quotes and charts.
4. Buy/Sell/Cancel order placement.
5. Portfolio monitoring and performance analytics.
6. Alert setup (price alerts, portfolio drop).
7. Automated trading using user-defined strategies.

**Non-functional requirements (5):**

1. 99.99% uptime with high availability.
2. Real-time latency: under 1 second for live data updates.
3. Security: SSL encryption, OTP for critical operations.
4. Scalability for handling peak market hours.
5. Compliance with SEBI, RBI, and GDPR norms.

### 15.3 Use case example: "Place a Stock Order"

| Element | Description |
|---|---|
| **Actor** | Registered Investor |
| **Preconditions** | User is authenticated and funds available |
| **Basic flow** | 1. Select stock 2. Enter quantity and price 3. Confirm order 4. System validates and places order |
| **Alternate flow** | Invalid quantity or insufficient funds |
| **Postconditions** | Order ID generated and updated in system |

### 15.4 UML diagrams, DFD, behavioral model, elicitation used

- **Use case diagram:** actors Investor, Admin; use cases Register, Login, Place Order, View Portfolio, Deposit Funds, Get Alerts.
- **Activity diagram (Order Placement):** Start -> Select Stock -> Enter Details -> Validate Input -> Place Order -> Confirm -> End.
- **Class diagram:** classes User, Account, Order, Stock, Transaction, Portfolio; relationships: User -> owns -> Portfolio; Portfolio -> has -> Order; Order -> placed for -> Stock.
- **State machine diagram (Order Lifecycle):** states Created -> Submitted -> Executed / Cancelled -> Settled.
- **Flow-oriented modeling (Level 0 DFD, Place Order):** input = stock selection, order details; processes = Validate Order, Submit to Exchange, Record Transaction; outputs = Order Confirmation, Updated Portfolio.
- **Behavioral modeling (Order Execution):** triggers = market open, price conditions met; actions = notify user, update portfolio.
- **Elicitation techniques used:** stakeholder interviews with investors and brokers; questionnaire to identify key trading features; prototyping the interface for live market feeds; brainstorming sessions for advanced features like algo-trading.

### 15.5 SRS skeleton and validation strategies

**SRS contents (deck):** Introduction (overview, purpose, scope); Overall Description (system environment, dependencies such as NSE APIs); Functional Requirements - FR1: user login with 2FA, FR2: place limit and market orders, FR3: withdraw funds to bank; Non-functional Requirements - NFR1: respond within 500 ms for market quotes, NFR2: available 24x7 except planned maintenance.

**Validation strategies (4):** requirements review with stock market experts; interface prototyping for high-frequency trade screens; rule-based test scenarios for portfolio logic; security audit for fund transfer and login modules.

---

## 16. Master comparison (the exam gold)

### 16.1 Verification vs validation

| | Verification | Validation |
|---|---|---|
| Question | "Are we building the product **right**?" | "Are we building the **right** product?" |
| Checks | Requirements document is **complete and accurate** | Final system fulfills the **actual business objectives** |

### 16.2 Usage scenario vs use case vs user story

| | Usage scenario | Use case | User story |
|---|---|---|---|
| Form | Narrative story in plain language | Structured, generalised description | One short sentence in fixed format |
| Specificity | One concrete path by a named user | All actors, all flows for one goal | One need of one user type |
| Structure | Numbered story steps | Actor(s), preconditions, main/alt/exception flows, postconditions | "As a [user], I want [goal], so that [benefit]" |
| When | Early, informal elicitation | Formal analysis model, test-case basis | Agile backlog items |

### 16.3 The five elicitation/gathering techniques at a glance

| Technique | Best for | Deck one-liner |
|---|---|---|
| Interviews | Deep exploration with individuals | One-on-one discussions to explore requirements |
| Workshops/focus groups | Consensus among many stakeholders | Collaborative sessions to reach consensus |
| Observation (job shadowing) | Seeing real workflows | Analyzing how users interact with current systems |
| Questionnaires | Many users, structured data | Structured data collection from many users |
| Prototyping | Early visual feedback | Visual or functional mock-ups for early feedback |

### 16.4 Functional vs non-functional requirements

| | Functional | Non-functional |
|---|---|---|
| Says | What the system must **do** (behaviour, services) | How well it must do it (qualities, constraints) |
| Sources | Actor interactions and use cases | Stakeholder concerns: accuracy, security, data accessibility, performance |
| TradeX examples | Registration with PAN/KYC, fund transfer, buy/sell/cancel orders, alerts | 99.99% uptime, latency under 1 second, SSL + OTP, scalability, SEBI/RBI/GDPR compliance |
| Write as | Numbered FR1..FRn, testable actions | Numbered NFR1..NFRn, **measurable** targets |

### 16.5 The five requirement-model element families

| Family | Question it answers | Core models |
|---|---|---|
| Scenario-based | How do users interact? | Use cases, use case diagrams, user stories, activity scenarios |
| Class-based | What are the entities? | Class diagram, CRC cards |
| Behavioral | How does the system act over time? | State diagram/machine, sequence diagram, activity diagram |
| Flow-oriented | What happens to the data? | DFD (levels 0, 1, 2+) |
| Pattern-based | What can we reuse? | Requirement patterns (login pattern) |

### 16.6 DFD levels vs STD building blocks

| DFD (flow-oriented) | STD (behavioral) |
|---|---|
| Level 0 context -> Level 1 overview -> Level 2+ detailed | States as nodes, events label the transitions |
| External entity, process, data flow, data store | State, event, transition, action |

---
## 17. Exam pattern and scenario frameworks (from your two past papers)

### 17.1 The observed pattern

- Paper format: **case study up front**, then per unit **3 sub-questions (a/b/c), 5 marks each, attempt any two** -> 10 of 15 marks per unit; paper total 50 marks, 2 hours.
- **The 2025-26 paper ships two sets** (Set A: Online Voting System for University Elections; Set B: National-Level Scholarship Portal) and the **2024-25 paper also ships two sets** (Set A: SmartCampus University Resource Management System; Set B: integrated Healthcare Management System). Both papers are **Open Book Exam**; instructions: neat diagrams wherever necessary, figures to the right indicate marks.
- Unit 2 BT levels run **Remembering/Understanding -> Applying -> Evaluating -> Creating** - the SRS and use case questions are the create/evaluate ones; gathering questions are the remember/understand ones.
- Diagram instruction matters here: "develop a use case diagram" questions expect a drawn diagram plus a description table.

### 17.2 Actual Unit 2 questions asked (verbatim)

**Odd Sem ESE 2025-26, Set A (Online Voting System for University Elections):**

- 2(a) "Draft a brief SRS highlighting at least three functional and two non-functional requirements." (Create, CO2, 05)
- 2(b) "Develop a use case diagram and describe one key use case." (Evaluating, CO2, 05)
- 2(c) "How would you apply Quality Function Deployment (QFD) for this project?" (Applying, CO2, 05)

**Odd Sem ESE 2025-26, Set B (National-Level Scholarship Portal, NLSP):**

- 2(a) "Identify four functional requirements and three non-functional requirements for the National-Level Scholarship Portal." (Evaluating, CO2, 05)
- 2(b) "Explain the Requirement Gathering techniques (interviews, questionnaires, document analysis, observation, workshops) suitable for developing NLSP.Give one example for each technique." (Understanding, CO2, 05)
- 2(c) "State five important components of SRS and explain their importance." (Remembering, CO2, 05)

**Even Sem ESE 2024-25, Set A (SmartCampus: University Resource Management System):**

- 2(a) "Requirements Analysis: How would you identify, document, and validate the functional and non-functional requirements for the SmartCampus system, considering the diverse needs of students, faculty, and administrative staff?" (Understand, CO2, 05)
- 2(b) "Prioritization: What criteria and techniques would you use to prioritize requirements in the SmartCampus project to align with time, budget, and stakeholder expectations?" (Apply, CO2, 05)
- 2(c) "Requirement Gathering Techniques: Suggest three techniques to gather requirements from stakeholders (e.g., customers, employees, and management) Discuss how you would apply each technique effectively." (Remember, CO2, 05)

**Even Sem ESE 2024-25, Set B (Healthcare Management System, HMS):**

- 2(a) "Requirements Analysis: How would you identify, document, and validate the functional and non-functional requirements for the Healthcare Management System (HMS), considering the diverse needs of patients, healthcare providers, and administrative staff across a network of hospitals?" (Understand, CO2, 05)
- 2(b) "Prioritization: What criteria and techniques would you use to prioritize requirements in the Health care management project to align with time, budget, and stakeholder expectations?" (Apply, CO2, 05)
- 2(c) "Requirement Gathering Techniques: What are the core pain points with the current systems from the perspectives of doctors, nurses, admin staff, and patients?" (Remember, CO2, 05)

Honest notes on the extraction: all twelve questions above were verified against the extracted paper text. Two quirks worth knowing: (1) Set B of 2025-26 names **document analysis** as a gathering technique although the Unit 2 deck's list is interviews, workshops/focus groups, observation, questionnaires, prototyping - answer with the deck's five and add document analysis as the paper asks; (2) in the 2024-25 Set A, Unit 1's 1(a) mentions "car washing centre" even though the case study is SmartCampus - an internal inconsistency in the original paper; the Unit 2 questions themselves are consistent with their case studies.

### 17.3 Answer frameworks

**Framework A - "Draft a brief SRS (FR + NFR)" (5 marks, Create):**

```text
1. One-line introduction: purpose + scope of the system for the case study.
2. Overall description: actors (students, admin, auditors...) + external
   dependencies in one or two lines.
3. Functional requirements (at least 3, numbered FR1..FR3): what the system
   must DO for each actor (register, authenticate, vote once, publish...).
4. Non-functional requirements (at least 2, numbered NFR1..NFR2): measurable
   qualities - security (encryption, one-vote-only), availability (uptime %),
   performance (response time), compliance.
5. Close with one validation line: each requirement testable, unambiguous,
   ranked for importance and traceable.
```

**Framework B - "Use case diagram + one key use case" (5 marks, Evaluating):**

```text
1. Draw the system boundary box with the system name; put use cases inside
   as ovals named with verb phrases (Register, Authenticate, Cast Vote,
   Publish Results, Monitor Turnout).
2. Stick-figure actors outside the box: primary actor left (Voter),
   secondary right (Administrator, Auditor).
3. Connect actors to their use cases with association lines.
4. Describe ONE key use case in the 5-field table: Preconditions | Main flow
   (numbered steps) | Alternate flow | Exception flow | Postconditions.
5. One closing line: use cases give testable, traceable requirements and a
   basis for test-case design.
```

**Framework C - "Apply QFD to this project" (5 marks, Applying):**

```text
1. Define QFD in one line (House of Quality; translates the voice of the
   customer into technical characteristics before coding; Akiji & Mizuno,
   1966, manufacturing origin).
2. Collect 3-4 WHATs from the case study (customer/stakeholder needs).
3. List 3-4 HOWs (engineering characteristics that serve those needs).
4. Build the relationship matrix; mark strong/medium/weak links; prioritize
   on the strong links.
5. Attach importance weights (1-5) and derive engineering priorities
   (High/Med) - a simplified House of Quality table.
6. Close: QFD keeps the customer central, prioritizes by evidence, and
   reduces costly rework.
```

**Framework D - "Identify, document, and validate requirements" (5 marks, Understand):**

```text
1. Identify: name elicitation techniques + actors from the case study
   (students, faculty, admin staff / patients, providers, admin).
2. Classify: functional (services each actor gets) vs non-functional
   (accuracy, security, accessibility, performance, compliance).
3. Document: numbered FR/NFR in the SRS + use cases + user stories.
4. Validate: run the review checklist (consistent with objectives? proper
   abstraction? necessary? bounded/unambiguous? attributed? conflict-free?
   achievable? testable?) with techniques: reviews, prototypes, checklists,
   traceability to design/test artifacts.
```

**Framework E - "Prioritization criteria and techniques" (5 marks, Apply):**

```text
Criteria (map each to the case study): business/customer value, cost,
schedule pressure (deadline, budget), technical feasibility and risk,
stakeholder agreement, legal/compliance need.
Techniques: QFD weighting (importance 1-5 + relationship matrix); ranking
requirements for importance/stability in the SRS; grouping into requirement
packages implemented as software increments (deck's validation section).
```

**Framework F - "Requirement gathering techniques + examples" (5 marks, Remember/Understand):**

```text
Pick the three (or five) asked: interviews, questionnaires, observation
(job shadowing), workshops/focus groups, prototyping (+ document analysis
if the paper names it).
For EACH: one-line definition + one case-study-specific example (who you
interview; what the questionnaire asks; whom you shadow; what the workshop
resolves; which screen you prototype).
Close with collaborative gathering: stakeholders identify the problem,
propose solutions, negotiate approaches, and specify a preliminary set of
solution requirements.
```

---
## 18. Common exam mistakes

1. Swapping verification and validation: verification asks "are we building the product **right**" (document complete/accurate); validation asks "are we building the **right** product" (business objectives met).
2. Forgetting the **feasibility study** is the first RE task - technically possible, economically viable, practically justifiable.
3. Listing only three elicitation techniques - name all five; and observation = **job shadowing**, not "watching testers".
4. Claiming QFD is a software invention - it was developed by **Yoji Akiji and Shigeru Mizuno (1966)** for **manufacturing**, later adapted to software.
5. Reversing WHATs and HOWs: WHATs = customer needs ("fast checkout"); HOWs = engineering characteristics (API response time, GPS ping frequency).
6. Reading the relationship matrix wrong: **only strong links drive prioritization**; medium/weak are secondary; blank = no relationship.
7. Treating a usage scenario and a use case as the same thing: scenario = **concrete, narrative, one path, early and informal**; use case = **structured, generalised, all flows**.
8. Writing a use case description without preconditions or postconditions - the deck's table has five fields; keep all five.
9. Drawing only the primary actor in a use case diagram - the HMS example includes the **Receptionist assisting walk-ins** as a secondary actor.
10. Listing four model element families and dropping **pattern-based** elements (the login pattern reused across HMS, banking, library, student portal).
11. Scrambling the Win-Win order: **Win conditions -> Issues -> Options -> Agreements**; the agreement is the final negotiated requirement.
12. Describing validation as "testing the code" - it examines the **requirements model** for inconsistency, omissions, and ambiguity, and groups requirements into packages implemented as increments.
13. Putting control logic or timing into a DFD - flow-oriented modeling is about **data transformation**, not control or timing (that is behavioral territory).
14. Calling Level 1 the context diagram - **Level 0 is the single-bubble context diagram**; Level 1 expands into major sub-processes.
15. Mixing state, event, and transition in STD answers: state = observable circumstances at a point in time; event = occurrence that changes state; transition = the path between states.
16. User stories: dropping the "so that [benefit]" clause or misspelling INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable).
17. Claiming "an SRS is always written" - the deck says a formal SRS is **not always written**; justify it for third-party development, severe business issues, or complex/business-critical systems.
18. Writing vague NFRs like "fast and reliable" in case-study SRS answers - the TradeX deck examples are measurable (**500 ms** response, **99.99% uptime**, **24x7** availability); always attach numbers.

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Requirements Engineering | Defining, documenting, maintaining the exact needs; the master blueprint before coding |
| Feasibility study | Is it technically possible, economically viable, practically justifiable? Stops doomed projects early |
| Elicitation | Discovering, gathering, defining needs directly from stakeholders |
| Specification | Structured documentation of what the system must do; produces the SRS |
| Verification | "Are we building the product right?" - requirements document complete and accurate |
| Validation | "Are we building the right product?" - final system fulfills business objectives |
| Requirements management | Continuous identifying, documenting, tracking, controlling requirement changes |
| Requirements gathering | Combines problem solving, elaboration, negotiation, specification |
| Elicitation techniques | Interviews; workshops/focus groups; observation (job shadowing); questionnaires; prototyping |
| QFD / House of Quality | Translates customer needs (WHATs) into technical requirements (HOWs) before coding; Akiji + Mizuno, 1966 |
| Relationship matrix | Links WHATs to HOWs by strength; only strong links drive priority |
| Usage scenario | Concrete, narrative, one specific path, plain language, early and informal |
| Use case | Structured, generalised actor-system interaction description for one goal |
| Elicitation work products | Usage scenarios, use case model, user stories, domain glossary, business rules, UI prototype |
| Requirement modelling | Structured, visual representation for a common stakeholder understanding |
| Five element families | Scenario-based, class-based, behavioral, flow-oriented, pattern-based |
| CRC card | Class-Responsibility-Collaboration, a class-based modeling tool |
| Negotiation | Resolving stakeholder conflicts into a mutually acceptable agreement |
| Win-Win model | Win conditions -> Issues -> Options -> Agreements |
| Validation review | Examines each model element for inconsistency, omissions, ambiguity; 12 checklist questions |
| Requirements packages | Stakeholder-prioritized requirement groups implemented as software increments |
| Requirement analysis | Refine elicited requirements, remove inconsistency, prioritize, build analysis models |
| Analysis philosophy | "What", not "how"; iterative; no implementation detail |
| Formal use case outline | Goal in context, precondition, trigger, scenario, exceptions |
| UML | Standardized language to visualize, specify, construct, document system artifacts |
| Structural UML diagrams | Class, object, component, deployment |
| DFD | Data flow diagram; transformation of data as it moves; from structured analysis |
| DFD symbols | External entity, process, data flow, data store |
| DFD levels | 0 = context (one bubble), 1 = overview, 2+ = detailed; keep flow continuity |
| State / Event / Transition | Observable circumstances at a time / occurrence that changes state / path between states |
| STD | State transition diagram: finite states connected by labeled transitions |
| User story | "As a [user], I want [goal], so that [benefit]" - short end-user feature description |
| INVEST | Independent, Negotiable, Valuable, Estimable, Small, Testable |
| Persona | Fictional but realistic target-user profile from research data |
| Persona components | Name, demographics, goals, behaviors, pain points, technical skills |
| SRS | Detailed specification of all aspects before the project commences; not always written |
| SRS characteristics | Correct, complete, unambiguous, verifiable, consistent, ranked, modifiable, traceable |
| Requirements document structure | Preface, introduction, glossary, user requirements, architecture, system requirements, models, evolution, appendices, index |

### 19.2 Mnemonics

- RE tasks: **"Feasible Elicitors Specify, Verify, Manage"** = Feasibility, Elicitation, Specification, V&V, Management.
- Elicitation techniques: **"I Will Observe Questions, Prototypes"** = Interviews, Workshops, Observation, Questionnaires, Prototyping.
- Win-Win: **"W-I-O-A"** = Win conditions, Issues, Options, Agreements.
- Model element families: **"Some Cats Bite, Fluffy Purrs"** = Scenario, Class, Behavioral, Flow, Pattern.
- DFD symbols: **"Every Process Flows Somewhere"** = External entity, Process, Data flow, Data store.
- DFD levels: **"C-O-D"** = Context (0), Overview (1), Detailed (2+).
- Behavioral steps: **"Use Events, List, Build, Draw, Review"** = Evaluate use cases, Identify events, List states, Build table, Draw STD, Review.
- SRS characteristics: **"CCUV CRMT"** = Correct, Complete, Unambiguous, Verifiable, Consistent, Ranked, Modifiable, Traceable.
- Validation techniques: **"Reviews Produce Simple Checklists Traceably"** = Reviews/walkthroughs, Prototypes, Simulations, Checklists, Traceability.
- Use case fields: **"All People Must Accept Payments"** = Actors, Preconditions, Main flow, Alternate flows, Postconditions.
- INVEST is already a mnemonic - recite it.

### 19.3 Quick reference

```text
RE tasks  : feasibility > elicitation > specification > V&V > management
V&V       : verification = product right | validation = right product
Gathering : problem solving + elaboration + negotiation + specification
Techniques: interviews | workshops | observation (shadowing)
            | questionnaires | prototyping
QFD       : WHATs (needs) x HOWs (engineering) matrix | weights 1-5
            | strong links first | Akiji + Mizuno 1966 | House of Quality
Scenario  : concrete | narrative | early + informal | one named user
Use case  : actors | preconditions | main flow | alt/exception | post
            | formalise -> testable traceable + test-case basis
Model     : scenario | class (CRC) | behavioral | flow (DFD) | pattern
Win-Win   : win conditions > issues > options > agreements
Validate  : 12 review questions | reviews, prototypes, simulations,
            checklists, traceability | packages -> increments
Analysis  : what not how | 8 rules of thumb | iterate
UML struct: class | object | component | deployment
DFD       : L0 context (1 bubble) > L1 overview > L2+ detailed
            | entity, process, flow, store | continuity + good names
Behavioral: state/event/transition | ATM table | order lifecycle
            | Placed>Confirmed>Shipped>Delivered (+ Cancelled)
Story     : As a [user], I want [goal], so that [benefit] | INVEST
Persona   : fictional realistic user | name/demographics/goals/
            behaviors/pain points/technical skills
SRS       : not always written | 3rd party, severe business issues,
            complex/critical | 8 characteristics | 10-part structure
TradeX    : FR (KYC, orders, alerts) | NFR (99.99% uptime, <1s latency,
            SSL+OTP) | DFD L0 | order state machine | 500 ms / 24x7
Exam      : any 2 of 3 sub-questions x 5M per unit | case-study anchored
            | open book | draw neat diagrams
```

---
## 20. Practice questions

### 20.1 MCQs

1. Requirements Engineering acts as the "master blueprint" because it:
   - A) Writes the final source code
   - B) Defines, documents, and maintains exact needs and expectations before coding begins
   - C) Deploys the system to production
   - D) Replaces project planning entirely

2. A feasibility study primarily asks whether the project is:
   - A) Technically possible, economically viable, and practically justifiable
   - B) Written in Java or Python
   - C) Owned by the client or the supplier
   - D) Ready for regression testing

3. "Are we building the product right?" is the question of:
   - A) Validation
   - B) Verification
   - C) Negotiation
   - D) Elicitation

4. Requirements management is best described as:
   - A) A one-time documentation task at project start
   - B) A continuous process of tracking and controlling requirement changes
   - C) A testing technique
   - D) A UML diagram type

5. Which of the following is NOT one of the deck's five elicitation techniques?
   - A) Interviews
   - B) Questionnaires
   - C) Code inspection
   - D) Prototyping

6. "Observation" as an elicitation technique is also called:
   - A) Job shadowing - analyzing how users interact with current systems
   - B) Pair programming
   - C) Reverse engineering
   - D) Brainstorming

7. QFD is also known as:
   - A) The House of Quality
   - B) The Waterfall chart
   - C) The Gantt matrix
   - D) The Traceability tree

8. In QFD terms, "Fast checkout" and "Reliable delivery ETA" are:
   - A) HOWs - engineering characteristics
   - B) WHATs - customer needs
   - C) Priority rankings
   - D) Data stores

9. In the QFD relationship matrix, which links matter most for prioritization?
   - A) Blank links
   - B) Weak links
   - C) Medium links
   - D) Strong links

10. Which property does NOT describe a usage scenario?
    - A) Concrete - a named user doing a specific task
    - B) Narrative - told as a story in order
    - C) A generalised template covering all actors and flows
    - D) Early and informal

11. In a formal use case, the event or condition that "gets the use case started" is the:
    - A) Postcondition
    - B) Trigger
    - C) Exception
    - D) Goal in context

12. Which is NOT one of the five requirement-model element families?
    - A) Scenario-based
    - B) Flow-oriented
    - C) Cost-based
    - D) Pattern-based

13. CRC cards stand for:
    - A) Class, Requirement, Constraint
    - B) Class-Responsibility-Collaboration
    - C) Component, Relationship, Configuration
    - D) Customer, Reviewer, Contractor

14. The correct order of the Win-Win negotiation steps is:
    - A) Issues, Options, Win conditions, Agreements
    - B) Win conditions, Issues, Options, Agreements
    - C) Options, Agreements, Issues, Win conditions
    - D) Agreements, Win conditions, Options, Issues

15. "Does each requirement have attribution?" asks whether:
    - A) It is written in formal language
    - B) A source (a specific individual) is noted for each requirement
    - C) It has been estimated
    - D) It is traceable to code

16. A Level 0 DFD (context diagram) shows:
    - A) Every sub-process in full detail
    - B) The entire system as a single process surrounded by external entities
    - C) Only the data stores
    - D) The control logic and timing

17. Which is NOT one of the four DFD symbols?
    - A) External entity
    - B) Process
    - C) Decision diamond
    - D) Data store

18. "A set of observable circumstances that characterizes the behavior of the system at a point in time" defines a:
    - A) State
    - B) Event
    - C) Transition
    - D) Trigger

19. In the INVEST criteria for user stories, the letter N stands for:
    - A) Necessary
    - B) Negotiable
    - C) New
    - D) Numeric

20. A formal SRS is justified when:
    - A) The team uses agile methods only
    - B) Software is developed by a third party, or a lack of specification would create severe business issues, or the system is extremely complex or business critical
    - C) The project is under two weeks long
    - D) The customer dislikes documentation

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | RE defines and documents needs before coding (Section 1.1) |
| 2 | A | The deck's three-part feasibility test (Section 1.2) |
| 3 | B | Verification = "product right"; validation = "right product" |
| 4 | B | Continuous tracking/controlling of changes (Section 1.2) |
| 5 | C | The five are interviews, workshops, observation, questionnaires, prototyping |
| 6 | A | Observation (job shadowing) definition (Section 2.2) |
| 7 | A | QFD = House of Quality (Section 3.1) |
| 8 | B | Customer needs are WHATs (Section 3.3) |
| 9 | D | Only strong links drive prioritization (Section 3.4) |
| 10 | C | Generalised/structured describes a use case, not a scenario |
| 11 | B | Trigger starts the use case (Section 9.2) |
| 12 | C | Families: scenario, class, behavioral, flow, pattern |
| 13 | B | CRC = Class-Responsibility-Collaboration (Section 6.2) |
| 14 | B | Win conditions -> Issues -> Options -> Agreements (Section 7.1) |
| 15 | B | Attribution = a noted source (Section 7.2, question 5) |
| 16 | B | Level 0 = single-bubble context diagram (Section 11.4) |
| 17 | C | The four symbols are entity, process, flow, store |
| 18 | A | The deck's state definition (Section 12.1) |
| 19 | B | INVEST = Independent, Negotiable, Valuable, Estimable, Small, Testable |
| 20 | B | The deck's three justifications (Section 14.1) |

---
### 20.2 Short-answer questions

**Q1. Define requirements engineering and list its five core tasks.**

**Answer:** RE is the foundational process of defining, documenting, and maintaining the exact needs and expectations for a software system - the master blueprint that tells developers, testers, and stakeholders what the system must do and why before coding begins. Tasks: (1) feasibility study, (2) requirements elicitation, (3) requirements specification, (4) requirements verification and validation, (5) requirements management (Section 1).

---

**Q2. Differentiate verification and validation of requirements.**

**Answer:** Verification checks the requirements document is complete and accurate - "Are we building the product right?". Validation tests whether the final system fulfills the actual business objectives - "Are we building the right product?". Verification looks at the document; validation looks at the delivered system against user needs (Section 1.2, 16.1).

---

**Q3. List the five elicitation techniques and say when a questionnaire beats an interview.**

**Answer:** Interviews (one-on-one exploration); workshops/focus groups (consensus sessions); observation/job shadowing (see real workflow on current systems); questionnaires (structured collection from many users); prototyping (mock-ups for early feedback). Prefer a questionnaire when you need structured data from many users quickly; prefer interviews for depth with few stakeholders (Sections 2.2, 16.3).

---

**Q4. What is QFD and what goes into its simplified House of Quality?**

**Answer:** QFD (Quality Function Deployment, the "House of Quality") is a planning tool that translates the voice of the customer into technical requirements before coding; developed by Yoji Akiji and Shigeru Mizuno (1966) for manufacturing. Contents: WHATs (customer needs with importance weights 1-5), HOWs (engineering characteristics), the relationship matrix (strong/medium/weak/blank links), and a priority ranking - only strong links drive what to engineer first (Section 3).

---

**Q5. Contrast a usage scenario with a use case, using the HMS example.**

**Answer:** A usage scenario is concrete, narrative, early and informal: "Meera, a returning patient, logs in, searches cardiologists, books Dr. Rao's 4:30 PM Thursday slot, confirms insurance, and gets a confirmation and reminder." A use case is structured and generalised: "Book Appointment" with actors (Patient primary, Receptionist assists walk-ins), precondition (registered and logged in), main flow (search -> select -> confirm -> reserve), alternate flow (no slots -> suggest next option), exception flow (insurance fails -> booking held), postcondition (appointment reserved; confirmations sent) (Sections 4-5).

---

**Q6. Explain the Win-Win negotiation model with HMS examples.**

**Answer:** Four steps: (1) Win conditions - each stakeholder's success goals (doctor: patient records within 2 seconds); (2) Issues - conflicts between win conditions (patient wants 24x7 booking vs management will not fund cloud servers); (3) Options - brainstormed alternatives; (4) Agreements - the chosen solution becomes the final negotiated requirement (Section 7.1).

---

**Q7. Describe the DFD levels and the four DFD symbols.**

**Answer:** Symbols: external entity (source/destination outside the boundary), process (transforms incoming flows to outgoing flows), data flow (path of a data object), data store (repository at rest). Levels: Level 0 = context diagram, the whole system as one bubble with external entities; Level 1 = major sub-processes, stores, and flows; Level 2+ = each Level-1 process decomposed until it is a single well-defined function, maintaining flow continuity between levels (Sections 11.3-11.4).

---

**Q8. What is a user story, what is its format, and what is a persona?**

**Answer:** A user story is a short, simple feature description from the end user's perspective: "As a [type of user], I want [goal], so that [benefit]" - for example, "As a customer, I want to reset my password so that I can regain access." Good stories are INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable. A persona is a fictional but realistic target-user profile built from research - name, demographics, goals, behaviors, pain points, technical skills (deck example: Sarah Johnson, online shopper, 30, wants fast secure checkout, frustrated by slow checkout and hard navigation) (Section 13).

---

### 20.3 Long-answer questions

**Q1. Explain the requirements engineering process and its five tasks, distinguishing verification from validation.**

**Answer:** Define RE (master blueprint) then cover each task with the deck's definitions: feasibility (technically possible, economically viable, practically justifiable), elicitation (discover from stakeholders, bridge the user-developer gap), specification (SRS as the project blueprint), V&V (the two questions), management (continuous change control). Close with the V&V contrast table (Sections 1, 16.1).

---

**Q2. Describe requirements gathering: what it combines, collaborative gathering, and the five techniques with one example each.**

**Answer:** Opening definition (problem solving + elaboration + negotiation + specification; stakeholders jointly identify the problem, propose solutions, negotiate, specify a preliminary requirement set); the five techniques table; collaborative gathering (accuracy/security/accessibility concerns become NFRs; critical questions: feasibility, market entry, resources, performance alignment). Use Framework F with case-study examples (Sections 2, 17.3).

---

**Q3. Explain QFD and apply it to a food delivery app or an exam case study.**

**Answer:** Definition + origin; the three why-QFD benefits; WHATs/HOWs/relationship matrix/priority ranking; reproduce the simplified House of Quality table (weights 1-5 -> priorities); close with Framework C applied to the case study (Section 3, 17.3).

---

**Q4. Develop a use case diagram and a full use case description for a system of your choice (HMS or an exam case study).**

**Answer:** Draw the boundary box and ovals; list actors (primary + secondary); give the 5-field description table (precondition, main flow, alternate flow, exception flow, postcondition) as the deck does for "Book Appointment"; add the usage scenario that fed it and the advantages of use cases (goal list = shortest summary; role overview; user-need exploration; answers questions early) (Sections 4-5, Framework B).

---

**Q5. Explain the five elements of the requirements model with HMS examples for each.**

**Answer:** Scenario-based (use cases, user stories, activity scenarios); class-based (Patient/Doctor/Appointment table with attributes and methods; CRC cards); behavioral (Requested -> Confirmed -> Completed -> Closed; state machine, sequence, activity diagrams); flow-oriented (Patient -> request -> system -> database -> confirmation; DFD); pattern-based (login pattern reused in HMS, banking, library, student portal). Add the six "why modelling matters" points (Section 6).

---

**Q6. Explain requirements analysis: definition, objectives, philosophy, and the eight rules of thumb.**

**Answer:** Definition (refine, de-conflict, prioritize, model); six objectives; "what not how" + iterative philosophy; the 8 rules table (focus on what; information domain; functions; behavior; partition; keep simple; delay design decisions; review and validate continuously) + the project-variation note (Section 8).

---

**Q7. Compare flow-oriented and behavioral modeling, covering DFD symbols/levels/guidelines and states/events/transitions with the ATM and order-lifecycle examples.**

**Answer:** Flow side: definition, four symbols, three levels, six guidelines. Behavioral side: state/event/transition definitions, six creation steps, ATM event/state table, order-lifecycle STD. Finish with the deck's 5-row comparison table (Sections 11-12, 16.6).

---

**Q8. Discuss the SRS: when it is justified, its need, characteristics, and the structure of a requirements document.**

**Answer:** Definition + "not always written" + the three justifications; the four needs (agreement basis, validation reference, prerequisite for quality, cost reduction); the eight characteristics (CCUV CRMT); the ten-part document structure (preface through index) with one line each; close with the TradeX SRS skeleton (FR1-3, NFR1-2) and validation strategies (Sections 14-15).

---
## 21. Glossary

| Term | Meaning |
|---|---|
| Requirements Engineering (RE) | Defining, documenting, and maintaining exact system needs - the master blueprint before coding |
| Feasibility study | Preliminary check: technically possible, economically viable, practically justifiable |
| Elicitation | Discovering and gathering needs directly from stakeholders |
| Specification | Structured documentation of what the system must do; yields the SRS |
| SRS | Software Requirements Specification - the detailed pre-development requirements document |
| Verification | Checking the requirements document is complete and accurate ("product right") |
| Validation | Checking the final system fulfills business objectives ("right product") |
| Requirements management | Continuous tracking and controlling of requirement changes |
| QFD / House of Quality | Tool translating customer needs (WHATs) into technical characteristics (HOWs) |
| WHATs / HOWs | Customer needs / engineering characteristics in the QFD matrix |
| Relationship matrix | QFD grid marking strong/medium/weak/no links between WHATs and HOWs |
| Voice of the Customer | The customer-need input that QFD translates into technical requirements |
| Usage scenario | Concrete narrative path of one named user through the system |
| Use case | Structured, generalised actor-system interaction achieving one goal |
| Actor | User or external system that interacts with the system |
| Precondition / Postcondition | What must be true before / what is true after a use case |
| Trigger | The event or condition that starts a use case |
| Elicitation work product | Artifact elicitation produces: scenario, use case model, user story, glossary, business rule, UI prototype |
| Domain glossary | Definitions of domain terms (OPD, IPD, co-pay, and so on) |
| Business rule | A policy the system must respect (no booking outside doctor's shift hours) |
| Requirement modelling | Structured, visual representation of requirements for common understanding |
| CRC card | Class-Responsibility-Collaboration; class-based modeling tool |
| Requirement pattern | Reusable solution to a common requirements problem (login pattern) |
| Win-Win model | Negotiation path: win conditions -> issues -> options -> agreements |
| Requirements packages | Prioritized requirement groups implemented as software increments |
| Analysis rules of thumb | The deck's eight analysis principles ("what not how" first) |
| UML | Unified Modeling Language - visualize, specify, construct, document system artifacts |
| DFD | Data Flow Diagram; flow-oriented model of data transformation |
| Context diagram | Level 0 DFD: the whole system as one process with external entities |
| Data store | DFD symbol for data at rest |
| State / Event / Transition | Observable circumstances / occurrence that changes state / path between states |
| STD | State Transition Diagram - finite states connected by labeled transitions |
| User story | "As a [user], I want [goal], so that [benefit]" |
| INVEST | Independent, Negotiable, Valuable, Estimable, Small, Testable |
| Persona | Fictional but realistic target-user profile from research |
| Traceability | Ability to link requirements to sources, design, and tests |

---

## 22. Unit 2 checklist

- [ ] Define RE and recite its five tasks (feasibility, elicitation, specification, V&V, management).
- [ ] State verification vs validation with both quoted questions.
- [ ] Explain what gathering combines and list all five elicitation techniques (observation = job shadowing).
- [ ] Name the collaborative-gathering NFR concerns (accuracy, security, data accessibility) and the four critical feasibility/market questions.
- [ ] QFD: definition, origin (Akiji + Mizuno, 1966), three benefits, WHATs/HOWs/matrix/priorities, and the food-delivery tables.
- [ ] Define a usage scenario with its three properties and write the Meera scenario.
- [ ] Define a use case, its five standard components, why we formalise, and the four advantages.
- [ ] Draw the HMS use case diagram (Patient + Receptionist; Book Appointment, Check Doctor Availability, Send Confirmation).
- [ ] Fill the HMS use case description table (all five fields) and list the six elicitation work products.
- [ ] Explain requirement modelling's six benefits and the five element families with models used.
- [ ] Reproduce the HMS class table (Patient/Doctor/Appointment) and the appointment state chain.
- [ ] Run the Win-Win model with the HMS win-condition and issue examples.
- [ ] Recite the 12 validation review questions and the 5 validation techniques.
- [ ] Requirements analysis: 6 objectives, "what not how" philosophy, all 8 rules of thumb.
- [ ] Formal use case outline: goal in context, precondition, trigger, scenario, exceptions.
- [ ] UML: definition, four structural diagrams, four purpose/benefit points.
- [ ] DFD: four symbols, three levels (0 context, 1 overview, 2+ detailed), six guidelines.
- [ ] Behavioral: state/event/transition definitions, six steps, ATM table, order-lifecycle STD.
- [ ] Quote the flow vs behavioral comparison table from memory.
- [ ] User story format + INVEST; persona definition, example, six components.
- [ ] SRS: when justified, 4 needs, 8 characteristics, 10-part document structure.
- [ ] TradeX: stakeholders, FR/NFR lists, Place-a-Stock-Order use case, UML + DFD + state machine, SRS skeleton (FR1-3, NFR1-2), validation strategies.
- [ ] Fill the master comparison tables (16.1-16.6) from memory.
- [ ] Practise Frameworks A-F against all twelve past-paper Unit 2 questions.

---

**Next chapter when you are ready:** Unit 3 - Design Methods and Introduction to UML. Say "unit 3".
