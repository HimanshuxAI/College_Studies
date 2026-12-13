# Unit 3: Design Methods and Introduction to UML

**Course:** 23CSE2003 - Software Engineering  
**Unit:** III - Design Methods and Introduction to UML (9 hours) | **CO3: Design and Modeling of a software system with tools**  
**Prepared from:** `Unit3_UML_Modelling-Design.pptx.pdf` (81 slides) - Dr. Nandkishor Karlekar, Dr. Santosh Rathod, MIT School of Computing + **both past papers** (Odd Sem ESE 2025-26, Even Sem ESE 2024-25). Syllabus: The Design Process, Design Concepts, Design Quality, Design Principles, Object-Oriented Design Concepts, Design Classes, The Design Model and Elements, Software Architecture and Importance, UML Diagrams, Component Design, Class-Based Components, DFD Levels, Layered Architecture, MVC Architecture, Microservices Basics.

---

## 0. How to use these notes

1. Sections 1-8 are the **design theory base** (design process, analysis vs design model, quality, concepts, principles, design classes, design elements, architecture) - short-answer territory, and Section 6 feeds the 2025-26 Set B paper directly.
2. Sections 9-17 are the **UML core** - this is where every CO3 question lives. Learn the quartet for each diagram: **purpose + notation + how to draw + common errors**.
3. Section 18 is the **master comparison table** and Section 19 shows the **exact past-paper questions** with answer frameworks - your paper prints a use case diagram and asks you to describe it and derive other diagrams from it, both years.
4. Revise with Sections 20-21 and practise with Section 22.

---

## 1. The design process

### 1.1 What design is

- **Software design converts requirements into a "blueprint" for constructing the software.** It is the bridge between the analysis model (what the system must do) and the code (how it does it).
- Good design keeps the software **maintainable, scalable, and reliable** (Section 3).

### 1.2 The five design process steps (deck scenario: Travel Ticket Booking)

**Requirement:** users should be able to search for travel tickets (bus/train/flight), book them, and make payments.

| # | Step | Ticket booking example |
|---|---|---|
| 1 | **Analyze requirements** | Ticket search, booking, cancellation |
| 2 | **Create a high-level architecture** | Components: UI, backend, database |
| 3 | **Design components and interactions** | Booking Service, Payment Service |
| 4 | **Plan data structures and database schema** | e.g., tickets, bookings, payments tables |
| 5 | **Review and validate the design** | Check the design against the requirements before coding |

---

## 2. Design within the context of software engineering

Design **systematically transforms the analysis (requirements) model into a design model**.

```text
+------------------------------+                  +------------------------------+
|  ANALYSIS MODEL (input)      |                  |  DESIGN MODEL (output)       |
|  "what the system must do"   |                  |  "how the system will do it" |
|                              |                  |                              |
|  Scenario-based elements     |    transform     |  Data / class design         |
|  Flow-oriented elements      |  ------------>   |  Architectural design        |
|  Class-based elements        |    and refine    |  Interface design            |
|  Behavioral elements         |                  |  Component-level design      |
+------------------------------+                  +------------------------------+
```

### 2.1 Left side: the analysis model (the inputs)

Four element types:

| # | Element type | What it contains |
|---|---|---|
| 1 | **Scenario-based** | How the system behaves in scenarios: **use cases** (text and diagrams), **activity diagrams**, **swimlane diagrams** |
| 2 | **Flow-oriented** | How data moves through the system: **data flow diagrams (DFDs)**, **control flow diagrams**, **processing narratives** |
| 3 | **Class-based** | Object-oriented structure: **class diagrams**, **analysis packages**, **CRC models** (Class-Responsibility-Collaborator cards), **collaboration diagrams** |
| 4 | **Behavioral** | Dynamic behavior over time: **state diagrams**, **sequence diagrams** |

### 2.2 Right side: the design model (the outputs)

The design model is **structured hierarchically like a pyramid** to indicate refinement and specificity:

| Level | Job |
|---|---|
| **Data / class design (bottom)** | Maps class-based elements to design-level classes; refines data structures and class attributes/methods |
| **Architectural design** | Defines the overall system structure; how components interact (e.g., layered architecture, microservices) |
| **Interface design** | Designs the user interface (UI) and external interfaces (APIs); uses insights from scenario-based and behavioral models |
| **Component-level design (top)** | Specifies the internal structure of each component; details logic, algorithms, and functions inside modules |

---

## 3. Design quality

### 3.1 Definition (quote this)

**Software design is an iterative process through which requirements are translated into a "blueprint" for constructing the software** - the design is represented at a high level of abstraction, a level that can be **directly traced** to the specific system objective and to more detailed **data, functional, and behavioral** requirements.

### 3.2 Quality attributes (ticket booking scenario)

| Attribute | Meaning in the ticket booking system |
|---|---|
| **Correctness** | Booking logic correctly assigns seats and handles payments |
| **Efficiency** | Fast search and booking; optimized queries |
| **Maintainability** | Modular design allows easy updates |
| **Scalability** | Can handle growing users (e.g., via cloud load balancing) |

Design quality ensures the software is **maintainable, scalable, and reliable**.

---

## 4. Design concepts (4)

| Concept | Meaning | Ticket booking example |
|---|---|---|
| **Abstraction** | Hide internal details | A Booking class hides database interactions |
| **Modularity** | Divide the system into modules | SearchModule, PaymentModule |
| **Reusability** | Use existing components | LoginService |
| **Encapsulation** | Keep data and functions together, hide the internals | The User object holds the profile and its methods |

---

## 5. Object-oriented design concepts

**Object-Oriented Design (OOD) uses objects and classes to design software.**

| Concept | Meaning | Ticket booking example |
|---|---|---|
| **Class** | Blueprint for objects | User, Ticket, TravelRoute, Booking, Payment |
| **Object** | A specific instance of a class | User(id=101, name="Sam") |
| **Inheritance** | Child class reuses the parent's functionality | FlightTicket inherits from Ticket |
| **Polymorphism** | Same operation, different behavior per class | calculatePrice() behaves differently in BusTicket, TrainTicket |
| **Encapsulation** | Hide internal logic behind the object's interface | The Booking object hides payment and confirmation logic |
| **Association** | Relationship between instances of classes | A User is associated with multiple Bookings |

---

## 6. Design principles and design classes

### 6.1 Design principles

Slides 18-19 carry this topic as images (their text did not extract from the PDF). The set below is the standard design-principles set and is exactly what the 2025-26 Set B paper asked (Section 19.2).

| Principle | One-line meaning | Ticket booking example |
|---|---|---|
| **Modularity** | Split the system into independent, self-contained modules | Separate Search, Booking, and Payment modules |
| **Low coupling** | Minimize dependencies between modules | A change in the Payment module does not break Search |
| **High cohesion** | Each module does one job well | The Payment module only handles payments |
| **Encapsulation / information hiding** | Hide internals behind stable interfaces | The Booking class hides payment confirmation logic |
| **Separation of concerns** | Each part addresses one concern only | UI, business logic, and data storage stay apart |

Why they matter (the Set B 2025-26 angle): **security** improves because encapsulation + separation of concerns shield payment and authentication logic; **maintainability** improves because low coupling localizes changes to one module; **reliability** improves because high cohesion stops a defect in one job from spreading to others.

### 6.2 The five types of design classes

**Design classes** are the blueprint of how the system will be constructed - they outline the organization and behavior of the system's components. Five types, each representing a different layer of the design architecture:

| # | Design class | Job |
|---|---|---|
| 1 | **User interface classes** | Define all abstractions required for **Human Computer Interaction (HCI)** |
| 2 | **Business domain classes** | **Refinements of the analysis classes**; carry the attributes and methods needed to implement the business domain elements |
| 3 | **Process classes** | Implement the **lower-level business abstraction** needed to completely manage the business domain classes |
| 4 | **Persistent classes** | Represent the **data stores that persist beyond the execution** of the software |
| 5 | **System classes** | Implement **software management and control** functions so the system operates within its computing environment and with the outside world |

### 6.3 Characteristics of a good design

Slide 21 is image-based in the PDF; the standard trio examiners expect:

1. The design **implements all explicit requirements** from the analysis model plus every implicit requirement the customer expects.
2. It is **readable and understandable** by the people who will code and test it - a single person building both is not the norm.
3. It provides a **complete picture** of the software, addressing the **data, functional, and behavioral** domains from the implementation perspective.

---

## 7. The design model and its elements

### 7.1 Two dimensions of the design model

- **Process dimension:** the **evolution** of the design model as design tasks are executed as part of the software process.
- **Abstraction dimension:** the **level of detail** as each element of the analysis model is transformed into its design equivalent and refined iteratively.

### 7.2 The four design elements (the deck's house analogy)

| Element | House analogy | What it covers | Ticket booking example |
|---|---|---|---|
| **Architectural** | The **floor plan** - overall view of the house | Overall view of the software | MVC: Model (data), View (UI), Controller (logic) |
| **Interface** | Detailed drawings of **doors, windows, and external utilities** | Information flows into and out of the system; communication among components | Web/mobile UI mockups, REST API design |
| **Data** | (called **data architecting**) | A high-level data model refined into progressively more implementation-specific representations | Class diagrams for User, Ticket, Payment |
| **Component-level** | Detailed drawings and specifications **for each room** | The internal detail of each software component | Microservices like Booking Service, Notification Service |

- The **architectural model is derived from three sources:** (1) information about the **application domain**; (2) **requirements model elements** such as DFDs or analysis classes, their relationships and collaborations; (3) the availability of **architectural styles and patterns**.
- **Interface design has three elements:** (1) the **user interface (UI)**; (2) **external interfaces** to other systems, devices, networks, or producers/consumers of information; (3) **internal interfaces** between design components.

```text
                    +---------------------------------+
                    |    Component-level design       |
                    |  internal logic of each module  |
                    |   (most detailed, top layer)    |
        +-------------------------------------------+
        |             Interface design              |
        |    UI + external + internal interfaces    |
     +---------------------------------------------------+
     |                Architectural design               |
     |          overall structure of the system          |
  +---------------------------------------------------------+
  |                    Data / class design                   |
  |       classes, attributes, methods, data stores          |
  |              (foundation, least detailed)                |
  +---------------------------------------------------------+
```

---

## 8. Software architecture

### 8.1 Definition and why it matters

**Definition (deck):** software architecture is the **high-level design and organization of software** - the important decisions about **overall structure, the relationships between components, data flow patterns, and the mechanism for communication** between different parts of the system. A good architecture defines **performance, quality, scalability, maintainability, manageability, and usability**; the goal is software that is **flexible, extensible, and can evolve** as new requirements emerge.

**The Product A vs Product B story (quote it in exams):**

- **Product A** (Jan 2021): launched in three months to monopolize the market - **messy source code**.
- **Product B** (March 2021): the team worked on **design and architectural decisions early**, prioritizing quality over a faster launch.
- **Product B is more successful** - it stays cheap to extend, maintain, and scale, while A pays permanent interest on messy code. Architecture decisions belong **early** in the project, not after launch.

### 8.2 SOLID principles (deck: "Software Architecture Principles: S.O.L.I.D.")

| Letter | Principle | One-line meaning |
|---|---|---|
| **S** | Single Responsibility | A class has one reason to change |
| **O** | Open/Closed | Open for extension, closed for modification |
| **L** | Liskov Substitution | A subtype must be usable wherever the parent type is expected |
| **I** | Interface Segregation | Split fat interfaces into small, independent parts |
| **D** | Dependency Inversion | Depend on abstractions, not on concrete low-level classes |

The deck's Interface Segregation line (quote it): **"The goal of the Interface Segregation Principle is to reduce the side effects and frequency of required changes by splitting the software into multiple, independent parts."** (The deck shows OCP, ISP, and DIP as slides; SRP and LSP come from the standard SOLID set.)

### 8.3 Good software architecture characteristics (7 - memorize)

| Characteristic | Meaning |
|---|---|
| **Uninterrupted functionality** | The system performs as intended without bugs or interruptions |
| **Reliability** | Performs optimally irrespective of the environment and input volume |
| **Maintainability** | The team introduces changes without interrupting existing functionality |
| **Security** | Secure from all external and internal attacks |
| **Minimal technical debt** | Clean, organized source code instead of anti-patterns; reduces refactoring effort |
| **Testability** | Testing is seamless, bugs are identified faster, time to market shrinks |
| **Modularity** | The system divides into smaller, manageable modules - the springboard for microservices when scaling |

### 8.4 Layered architecture for the ticket booking system

| Layer | Contents |
|---|---|
| **Presentation layer** | Web app and mobile app |
| **Business layer** | Booking, Payment, Notifications |
| **Data layer** | MySQL / PostgreSQL storage |

```text
+-----------------------------------------------+
|  Presentation layer                           |
|  web app + mobile app (UI)                    |
+-----------------------+-----------------------+
                        |
                        v
+-----------------------------------------------+
|  Business layer                               |
|  Booking + Payment + Notification services    |
+-----------------------+-----------------------+
                        |
                        v
+-----------------------------------------------+
|  Data layer                                   |
|  MySQL / PostgreSQL storage                   |
+-----------------------------------------------+
```

**Importance of the layered architecture (5):** **Scalability** - add more servers during peak booking time; **Maintainability** - easy to debug and fix; **Reusability** - common services like login can be reused; **Security** - user authentication, secure payments; **Performance** - quick search and booking.

---
## 9. Introduction to UML

Deck lines worth quoting in theory answers:

- **"The Unified Modeling Language is a standard language for writing software blueprints."**
- UML is used to **visualize, specify, construct, and document** the artifacts of a **software-intensive system**.
- It provides a set of **notations** (rectangles, lines, ellipses) to create a **visual model** of the system.
- Like any language, UML has its own **syntax** (symbols and sentence formation rules) and **semantics** (meanings of symbols and sentences).
- **UML is not a system design or development methodology** - it documents the object-oriented analysis results obtained using some methodology.
- UML was adopted by the **Object Management Group (OMG) as a de facto standard in 1997**.

---

## 10. UML diagram taxonomy

- **Structural diagrams** model the **static structure** - widely used to document software architecture.
- **Behavioral diagrams** model the **dynamic behavior** - the dynamic model.

```text
                    UML diagrams
                         |
        +----------------+----------------+
        |                                 |
 Structural diagrams              Behavioral diagrams
 (static structure)               (dynamic behavior)
        |                                 |
 - Class diagram                  - Activity diagram
 - Object diagram                 - Sequence diagram
 - Package diagram                - Communication diagram
 - Deployment diagram             - Timing diagram
 - Component diagram              - Interaction overview diagram
 - Composite structure diagram    - State machine diagram
```

| Family | Models | Deck diagrams |
|---|---|---|
| **Structural** | Static structure | **Class** (the backbone of all OO systems), object, package, deployment, component, composite structure |
| **Behavioral** | Dynamic behavior | Activity, sequence, communication, timing, interaction overview, state machine |

**Class diagram callout (deck):** one of the most widely used diagrams, "the backbone of all the object-oriented software systems"; it depicts the static structure - the system's classes, attributes, and methods - and helps recognize the relations between objects and classes.

---

## 11. Use case diagram (your paper's anchor)

The deck introduces use cases as **scenario-based elements** (Section 2.1) and both its case studies list use case diagrams; the notation below is the standard UML notation you need for the papers' "given use case diagram" questions.

### 11.1 Purpose

Shows **who** interacts with the system (**actors**) and **what** they can do with it (**use cases**) - the functional overview that the class, sequence, and activity diagrams then refine.

### 11.2 Key notation

| Element | Drawn as | Meaning |
|---|---|---|
| **Actor** | Stick figure **outside** the boundary | A user or external system in a role (Customer, Admin, Sensor System) |
| **Use case** | Ellipse | A functional goal written as a verb phrase ("Place Order") |
| **System boundary** | Rectangle | The system itself; actors stay outside, use cases inside |
| **Association** | Solid line | The actor participates in the use case |
| **<<include>>** | Dashed arrow toward the included use case | The base use case **always** runs the included one |
| **<<extend>>** | Dashed arrow from the extending use case | **Optional/conditional** behavior that may join the base use case |
| **Generalization** | Hollow triangle arrow | One actor or use case is a special case of another |

### 11.3 How to draw one

1. Identify the **actors** - who triggers the system, who benefits, which external systems connect.
2. Identify the **use cases** as verb phrases, one per actor goal.
3. Draw the **system boundary**; place use cases inside and actors outside.
4. Connect actors to their use cases with **association lines**.
5. Factor shared behavior with **<<include>>** and optional behavior with **<<extend>>**.

### 11.4 ASCII example (online grocery delivery - the 2025-26 3(b) scenario)

```text
 +------------+
 |  Customer  |
 |  (actor)   |          +------------------------------------+
 +-----+------+          |   Online Grocery Delivery System   |
       |                 |                                    |
       +---------------->|  ( Browse Products )               |
                         |  ( Place Order )                   |
 +------------+          |  ( Make Payment )                  |
 |   Admin    |--------->|  ( Manage Inventory )              |
 |  (actor)   |          |  ( Assign Delivery )               |
 +------------+          |  ( Track Order )                   |
                         +------------------------------------+
 +------------+
 |  Delivery  |
 |  Staff     |--------> ( Track Order )
 |  (actor)   |
 +------------+

   actors stay OUTSIDE the boundary; use cases stay INSIDE
```

Include vs extend snippet:

```text
 ( Place Order ) --<<include>>--> ( Make Payment )      always runs
 ( Place Order ) --<<extend>>---> ( Apply Discount )    optional path
```

### 11.5 Common errors

- Actors drawn inside the system boundary.
- Use cases named with nouns instead of verb phrases.
- include and extend arrows swapped (see Section 20, mistake 1).
- Missing multiplicities in any described relationship between actors and use cases.

---

## 12. Class diagram

### 12.1 Class notation

- Each class is a **rectangle with three compartments: name, attributes, operations**.
- **Visibility modifiers:** **+** public (everyone), **#** protected (friends and derived), **-** private (no one).
- Deck convention: "By default, attributes are hidden and operations are visible" - you may elide the attribute compartment and show the operation compartment.

```text
+---------------------------+
|         Booking           |      name compartment
+---------------------------+
| - bookingID : int         |      attributes compartment
| - seats : int             |
+---------------------------+
| + confirm()               |      operations compartment
| + cancel()                |
+---------------------------+
```

### 12.2 Relationships (the exam core)

The deck's relationship list: **dependency, association, composition, aggregation, containment, generalization, realization**.

| Relationship | ASCII syntax | Semantics |
|---|---|---|
| **Dependency** | A - - -> B | The source element **depends on the target and may be affected by changes to it** |
| **Association** | A -------- B (labeled) | Relationship **between instances**; two ends carry **role names** (e.g., enrolls), **multiplicity** (one course has many students), and **navigability** (unidirectional or bidirectional) |
| **Generalization / inheritance** | Child ----^ Parent | The **child class assumes the functionalities of the parent**; the child is a specific type of the parent |
| **Composition** | Whole *------ Part (filled diamond at the whole) | Part-whole: **every part belongs to only one whole**, and **if the whole is deleted, so are the parts** |
| **Aggregation** | Container o------ Part (hollow diamond at the container) | Container-containee: the contained classes are **not strongly dependent on the container's lifecycle**; a more informal relationship than composition; no special access privileges between container and containees |
| **Containment** | Container [ ]------ items | "Contains" - a whole holding parts (the deck lists it alongside composition and aggregation) |
| **Realization** | Class ------|> Interface | The class implements the contract of an interface |

Multiplicity notation:

| Notation | Meaning |
|---|---|
| 1 | exactly one |
| 0..1 | zero or one (optional) |
| * or 0..* | **zero to many** (deck: "The notation 0..* in the diagram means zero to many") |
| 1..* | one to many |

Deck examples to quote:

- **Association:** "Student enrolls in a course" and "Courses have students"; one fleet may include multiple airplanes, while one commercial airplane may contain zero to many passengers (**0..***).
- **Composition:** a number of chess boards - each square belongs to only one board; **if a chess board is thrown away, all 64 squares on that board go as well**.
- **Aggregation:** a **Bag** contains **Apples** and **Milk** - the contents are not strongly dependent on the bag's lifecycle.

```text
GENERALIZATION (hollow triangle touches the PARENT)
            +------------------+
            |      Ticket      |
            +------------------+
                    ^
                    |  FlightTicket is a specific type of Ticket
        +-----------+-----------+
        |                       |
+---------------+       +---------------+
| FlightTicket  |       |   BusTicket   |
+---------------+       +---------------+

COMPOSITION (filled diamond at the whole, drawn here as *)
+------------+ *                               +----------+
| ChessBoard |---------------------------------|  Square  |
+------------+ 1 whole owns 64 parts           +----------+
Board deleted  =>  all 64 squares deleted

AGGREGATION (hollow diamond at the container, drawn here as o)
+--------+ o                                   +----------+
|  Bag   |---------------------------------------|  Apples  |
+--------+---------------------------------------|   Milk   |
Bag deleted  =>  apples and milk still exist    +----------+
```

### 12.3 Worked example: car washing class diagram (the 2024-25 3(b) answer skeleton)

```text
+------------------+ 1        * +------------------+ 1        1 +------------------+
|     Customer     |------------|       Order      |------------|      Payment     |
+------------------+  places    +------------------+  paid by   +------------------+
| - custID : int   |            | - orderID : int  |            | - payID : int    |
| - name : String  |            | - date : Date    |            | - amount : float |
| - phone : String |            | - status : String|            | - mode : String  |
+------------------+            +----+---------+---+            +------------------+
| + register()     |                 |         |
| + viewOrders()   |        *        |         |  *
+------------------+           uses  |         |  performed by
                                  v  |         v  |
              +------------------+   |  +------------------+
              |     Product      |   |  |     Employee     |
              +------------------+   |  +------------------+
              | - prodID : int   |   |  | - empID : int    |
              | - name : String  |   |  | - role : String  |
              | - price : float  |   |  | - shift : String |
              +------------------+   |  +------------------+
              | + updateStock()  |   |  | + washCar()      |
              | + checkStock()   |   |  | + recordWork()   |
              +------------------+   |  +------------------+
```

Walkthrough of the relationships (say this in the answer):

- **Customer 1 places \* Order** - one customer can place many orders; each order belongs to one customer.
- **Order 1 is paid by 1 Payment** - each order generates one payment record (0..1 until checkout).
- **Employee 1 performs \* Order** - one employee handles many wash orders.
- **Order \* uses \* Product** - an order can include many wash products; a product can appear in many orders.
- Attributes use **-** (private data), methods use **+** (public services) - visibility modifiers in action.

---

## 13. Object, deployment, and package diagrams

### 13.1 Object diagram

- A UML structural diagram that shows the **instances of the classifiers** in the models.
- Object diagrams use **notation similar to class diagrams** (in drawn UML, object names are underlined).

```text
+---------------------------+
|     sam : Customer        |     (an instance, not a class)
+---------------------------+
| id = 101                  |
| name = "Sam"              |
+---------------------------+
```

### 13.2 Deployment diagram

- Visualizes the **physical hardware on which the software will be deployed** - the **static deployment view** of the system.
- Involves **nodes and their relationships**; its main purpose is to show **how software is installed on the hardware component** and how software interacts with hardware during execution.
- Notations (4): **a component, an artifact, an interface, a node**.

**Deck example - Apple iTunes:** the iTunes setup is downloaded from the website and installed on the home computer; the installed application interconnects with the Apple iTunes store; users purchase and download music, video, and TV serials and cache them in the media library; an iPod Touch or iPhone updates its media library from the computer over **USB**, or downloads media directly from the store using **wireless protocols**.

```text
+----------------------------+       +----------------------------+
| <<node>> Home Computer     |       | <<node>> iTunes Store      |
|  +----------------------+  | HTTPS |  +----------------------+  |
|  | <<artifact>>         |  |<----->|  | <<artifact>>         |  |
|  | iTunes application   |  |       |  | Store server         |  |
|  +----------------------+  |       |  +----------------------+  |
+-------------+--------------+       +----------------------------+
              | USB / wireless sync
              v
+----------------------------+
| <<node>> iPhone / iPod     |
|  media library             |
+----------------------------+
```

### 13.3 Package diagram

- Packages **structure high-level system elements** and **organize large systems** that contain diagrams, documents, and other key deliverables.
- A package diagram **simplifies complex class diagrams** by **grouping classes into packages**; a package is a **collection of logically related UML elements**.
- Deck example: the **Order Processing System**.

```text
+---------------------------------------------+
| Order Processing System                     |
|                                             |
|  +----------------+     +----------------+  |
|  | <<package>>    |     | <<package>>    |  |
|  |    Orders      |-----|    Billing     |  |
|  +----------------+     +----------------+  |
|          |                                  |
|  +----------------+                         |
|  | <<package>>    |                         |
|  |   Customers    |                         |
|  +----------------+                         |
+---------------------------------------------+
```

---

## 14. Activity diagram

**Definition (deck):** an activity diagram is a type of UML **flowchart** that shows the **flow from one activity to another** in a system or process. It models the **flow of control** and can model **sequential and concurrent activities**; it visually depicts the **workflow** and what causes an event to occur.

### 14.1 Key notation

| Element | Drawn as | ASCII | Meaning |
|---|---|---|---|
| **Initial node** | Filled circle | (o) | Where the flow starts |
| **Activity** | Rounded rectangle | +----+ box | One step of the workflow (verb phrase) |
| **Control flow** | Arrow | --> | Moves from one activity to the next |
| **Decision** | Diamond with guards | < > | Branch on a condition, guards in [brackets] |
| **Fork / join** | Thick bar | ---- line | **Split / recombine parallel (concurrent) flows** |
| **Final node** | Bull's-eye | ((o)) | End of the flow |

### 14.2 The deck example: Process Order

1. Once the order is received, the activities **split into two parallel sets** - one side **fills and sends** the order while the other **handles the billing**.
2. On the Fill Order side, the **method of delivery is decided conditionally** - depending on the condition, either **Overnight Delivery** or **Regular Delivery** is performed.
3. Finally the parallel activities **combine to close the order**.

```text
              (o)  start
               |
               v
     +--------------------+
     |   Receive Order    |
     +--------------------+
               |
               v
     -----+---------+-----    fork bar: split into parallel flows
          |         |
          v         v
+---------------+  +---------------+
|  Fill Order   |  |  Bill Order   |
+---------------+  +---------------+
          |         |
          v         v
+---------------+  +---------------+
| Decide Method |  | Send Invoice  |
+---------------+  +---------------+
     |         |
 [overnight] [regular]            guards on the decision
     |         |
     v         v
+--------------+ +--------------+
|  Overnight   | |   Regular    |
|  Delivery    | |  Delivery    |
+--------------+ +--------------+
     |         |
     --+-------+---          join bar: parallel flows recombine
          |
          v
     +--------------------+
     |    Close Order     |
     +--------------------+
          |
          v
        ((o))  end
```

### 14.3 How to derive an activity diagram from a use case diagram (paper 3(a) 2025-26)

1. Pick the use case named in the question and state that you are expanding its flow.
2. Convert each use case step into an **activity** (verb phrase).
3. Insert **decisions** wherever the scenario offers a choice (guards in brackets).
4. Insert **fork/join bars** wherever two activities run in parallel.
5. Add **swimlanes** when different actors own different activities.
6. Add the **initial and final nodes**, then read the diagram back as a story.

---

## 15. Interaction diagrams

**Interaction diagrams** are a subclass of behavioral diagrams that emphasize **object interactions** and depict the flow between use case elements - how objects interact and how data flows within them. The family: **communication, interaction overview, sequence, and timing diagrams**.

### 15.1 Sequence diagram

Deck bullets:

- Sequence diagrams **model the interactions between actors and the objects** within a system.
- They show the **sequence of interactions during a particular use case** or use case instance.
- The **objects and actors are listed along the top**, with a **dotted line drawn vertically** from each.
- **Interactions between objects are indicated by annotated arrows** - and they run in time order, top to bottom.

| Element | Meaning |
|---|---|
| **Lifeline** | Vertical dotted line under each actor/object; time flows downward |
| **Activation bar** | Thin rectangle on a lifeline - that object is busy processing a message |
| **Message arrow** | Solid arrow for a call; **dashed arrow for a return** |
| **Actor** | Stick figure at the far left, usually the trigger |
| **Fragment (alt / opt / loop)** | Frame around conditional or repeated message groups |

Example 1 - View Patient Information (deck example):

```text
 Patient        Login Screen     Patient Record      Database
    |                |                |                |
    |  enterID()     |                |                |
    |--------------->|   fetch(id)    |                |
    |                |--------------->|   query(id)    |
    |                |                |--------------->|
    |                |   record data  |                |
    |                |<---------------|<---------------|
    |  display info  |                |                |
    |<---------------|                |                |
```

Example 2 - order placement for an online grocery shop (the 2025-26 3(c) answer skeleton):

```text
 Customer        Order UI        Order Service    Payment Gateway
    |                |                |                |
 1  |  browse and    |                |                |
    |  select items  |                |                |
    |--------------->|                |                |
 2  |  placeOrder()  |                |                |
    |--------------->| 3  create()    |                |
    |                |--------------->|                |
 4  |                |  pay(amount)   |                |
    |                |-------------------------------> |
 5  |                |  payment       |                |
    |                |  approved      |                |
    |                |<------------------------------- |
 6  |                |  confirm       |                |
    |                |  order         |                |
    |                |<---------------|                |
 7  |  show order    |                |                |
    |  confirmation  |                |                |
    |<---------------|                |                |

    numbers 1..7 force the time order; every call gets a return
```

### 15.2 Communication diagram

- Shows the **interchange of sequence messages between objects**; focuses on **objects and their relations**; describes the **static and dynamic behavior** of a system.
- It is a kind of interaction diagram: an **extension of the object diagram** that adds the **messages traveling from one object to another** - numbered **1:, 2:, 3:** to preserve the order.
- Deck example (login from a website): the **actor initiates** the actions needed to log in; the system then performs the actions needed to **verify whether it is valid**; corresponding actions follow depending on whether the initial actions are correct.

```text
                1: login(id, password)
  +----------+ ---------------------------> +---------------+
  |  User    |                              |  Login page   |
  | (actor)  | <--------------------------- |  (interface)  |
  +----------+    4: home page or error     +---------------+
                                                    |
                                                    | 2: verify()
                                                    v
                                             +---------------+
                                             | Auth database |
                                             +---------------+
                                                    |
                                              3: valid / invalid
                                                    |
                                            (back to Login page)
```

### 15.3 Timing diagram

- A **special kind of sequence diagram** that depicts an object's **behavior over a specific period**; it governs state changes and object behavior by showing **time and duration constraints**.
- Major elements:
  - **State or condition timeline** - used where entities undergo a continuous state change (the deck's examples: temperature and density).
  - **Lifeline** - portrays an individual element in the interaction (a single entity, shown by the classifier's name); a lifeline can sit inside a **swimlane** or a diagram frame.
- **Benefits (3):** (1) depicts the state of an object at a particular point in time; (2) supports **forward and reverse engineering**; (3) keeps an eye on every change within the system.

```text
 State of ParkingSpot
   |
 Available   [           ]
 Reserved                [        ]
 Occupied                           [             ]
 Released                                         [        ]  -> ongoing
             +----------------------------------------> time
              t0        t1        t2            t3
```

---

## 16. UML case studies (deck scenarios to reuse in the exam)

### 16.1 Online Bookstore System

Users search, buy, review books, and manage orders; **admins manage inventory, users, and process payments**.

| Diagram | Deck answer skeleton |
|---|---|
| **Use case** | Actors: **Customer, Admin**; use cases: **Search Books, Add to Cart, Make Payment, Submit Review, Manage Inventory** |
| **Class** | Classes: **Book, User, Order, Review, Payment, Cart** |
| **Sequence** | Flow of **placing an order** from book selection to order confirmation |
| **Activity** | Steps of the **user registration and checkout** process |
| **Component** | **Frontend (web app)**, **backend services** (search, order, payment), **external APIs** (payment gateway) |

Component diagram skeleton:

```text
+------------------+     +---------------------------+     +--------------------+
| <<component>>    |     |      <<component>>        |     | <<component>>      |
|  Web frontend    |<--->|  Backend services         |<--->| Payment gateway    |
|  search, cart,   |     |  search | order | payment |     | (external API)     |
|  checkout        |     +---------------------------+     +--------------------+
+------------------+
```

### 16.2 Smart Parking System

Users find and reserve parking spots via a mobile app; admins manage zones, availability, and system reports.

| Diagram | Deck answer skeleton |
|---|---|
| **Use case** | Actors: **Driver, Admin, Sensor System**; use cases: **Locate Spot, Book Spot, Make Payment, Monitor Availability** |
| **Class** | Classes: **ParkingSpot, User, Reservation, Payment, Sensor** |
| **Sequence** | Driver **locates a spot**, the system **confirms availability**, and **books it** |
| **State machine** | ParkingSpot states: **Available -> Reserved -> Occupied -> Released** |
| **Deployment** | **Mobile app, server, cloud database, IoT sensor network** |

State machine skeleton:

```text
+-------------+   reserve   +------------+  driver    +------------+
|  Available  |------------>|  Reserved  |----------->|  Occupied  |
+-------------+             +------------+  arrives   +-----+------+
      ^                                                       |
      |                          released                     |
      +-------------------------------------------------------+
```

---

## 17. MVC architecture, microservices basics, and DFD levels

### 17.1 MVC (Model - View - Controller) for web applications

**MVC separates a WebApp into three cooperating components:**

| Component | Deck job | Handles |
|---|---|---|
| **Model** | Functionality, content objects, and **WebApp state** | Process, data / state |
| **View** | **Interface and presentation** functions | UI, presentation |
| **Controller** | **Manages requests and coordinates Model and View** | Requests, coordination |

```text
+--------+ 1 request   +--------------+ 3 updates  +-----------+
|  User  |------------>|  Controller  |----------->|   Model   |
| (web / |             |  manages and |            |  data and |
| mobile)|             |  coordinates |            |  state    |
+--------+             +--------------+            +-----------+
    ^                        |     ^                     |
    |       2 selects view   |     | 5 notifies change   |
    |                        v     |   (Model to View)   |
    |                  +--------------+                  |
    +------------------|     View     |<------------------+
      4 renders result | UI and       |
                       | presentation |
                       +--------------+
```

### 17.2 Microservices basics

Component-level design in the large: the system becomes a set of **small, independently deployable services** (the deck's Booking Service and Notification Service) that communicate over APIs; **modularity** (Section 8.3) is the property that makes this split possible when scaling up.

```text
                 +------------------+
   clients ----->|   API gateway    |
                 +--------+---------+
                          |
        +-----------------+------------------+
        |                 |                  |
+-----------+      +-------------+      +---------------+
| Booking   |      | Payment     |      | Notification  |
| Service   |      | Service     |      | Service       |
+-----------+      +-------------+      +---------------+
        |                 |                  |
        +--------+--------+---------+--------+
                 |                  |
         +-------v-------+  +-------v-------+
         | Booking DB    |  | Payment DB    |
         +---------------+  +---------------+
```

### 17.3 DFD levels (syllabus item)

The syllabus names **DFD levels**; the deck introduces DFDs as **flow-oriented analysis elements** (Section 2.1). The standard ladder: **Level 0 (context diagram)** - the entire system as a single process with its external entities; **Level 1** - the major processes of the system; **Level 2** - each Level 1 process decomposed further.

```text
LEVEL 0 (context): the whole system as one process
+--------+  ticket request  +---------------------+  ticket  +--------+
| User   |----------------->|  0  Ticket Booking  |--------->|  User  |
+--------+                  |      System         |          +--------+
                            +---------------------+

LEVEL 1: the same system expanded into its major processes
+--------+  request   +-------------+  search   +-------------+
| User   |----------->| 1  Search   |---------> | 2  Book     |
+--------+            |  Tickets    |  result   |  Ticket     |
                      +-------------+           +------+------+
                                                       | booking
                                                       v
                                              +-------------+
                                              | 3  Payment  |
                                              +-------------+
```

---
## 18. Master comparison: the UML diagrams at a glance

| Diagram | Family | Purpose | Key elements | Reach for it when the question says... |
|---|---|---|---|---|
| **Use case** | Behavioral | Functional overview: who does what with the system | Actors, use cases, system boundary, associations, <<include>> / <<extend>> | "Describe the given use case diagram"; "identify the main actors, use cases" |
| **Class** | Structural | Static structure: classes and their relationships | 3-compartment boxes, visibility (+ # -), associations, multiplicities, generalization | "Design a class diagram with attributes and methods" |
| **Object** | Structural | Instances of classifiers at a point in time | Underlined object names, concrete attribute values | "Show example objects / a snapshot of the system" |
| **Package** | Structural | Group logically related elements; tame large models | Package boxes, dependencies between packages | "Simplify / organize a complex class diagram" |
| **Deployment** | Structural | Physical hardware and where software sits | Nodes, artifacts, interfaces, communication paths | "Show how software is installed on hardware" |
| **Component** | Structural | The system as components and interfaces | Components, provided/required interfaces | "Show frontend, backend services, external APIs" |
| **Activity** | Behavioral | Workflow with decisions and parallel flows | Initial/final nodes, activities, decisions, fork/join bars, swimlanes | "Draw the flow of process X"; "activity diagram based on the use case diagram" |
| **Sequence** | Behavioral | Message order over time for one scenario | Lifelines, activation bars, ordered messages, dashed returns, alt/loop frames | "Create a sequence diagram for order placement / registration" |
| **Communication** | Behavioral | Interactions with the object structure emphasized | Objects, links, numbered messages (1:, 2:, 3:) | "Show which objects talk to which" |
| **Timing** | Behavioral | State changes across a time period | State/condition timeline, lifeline, duration constraints | "Show the state of X over time" |
| **State machine** | Behavioral | States and transitions of one object | States, transition arrows, events | "Model the states of ParkingSpot / Order" |

Three mini-contrasts that examiners love:

| Contrast | Difference |
|---|---|
| **Composition vs aggregation** | Filled diamond at the whole - part belongs to one whole and dies with it (chess squares); hollow diamond at the container - part survives independently (Bag of Apples/Milk) |
| **<<include>> vs <<extend>>** | include = base use case ALWAYS runs the included one; extend = optional behavior that MAY join the base |
| **Sequence vs communication** | Sequence = time order top to bottom; communication = object links + numbered messages, structure first |

---

## 19. Exam pattern and scenario frameworks (from your two past papers)

### 19.1 The observed pattern

- Paper format: **case study up front** (Online Voting System 2025-26 Set A; National-Level Scholarship Portal 2025-26 Set B; SmartCampus 2024-25 Set A; Healthcare Management System 2024-25 Set B), then per unit **3 sub-questions (a/b/c), 5 marks each, attempt any two** -> 10 of 15 marks per unit; paper total 50 marks.
- Both papers **print a use case diagram above the Unit 3 table** and instruct: "Based on the given use case diagram, solve any two from following questions" (the paper prints "give", not "given").
- BT levels for Unit 3: **Apply / Applying / Understanding / Create** - diagram drawing and scenario description dominate; nothing is pure recall.
- Instruction 2 of both papers: **"Neat diagrams must be drawn, wherever necessary"** - every ASCII diagram you practise here must become a clean pencil diagram.
- **Open book exam** - know where things are, but practise drawing from memory; you will not have time to learn notation from the book during the exam.

### 19.2 Actual Unit 3 questions asked

**Odd Sem ESE 2025-26 - Set A (Online Voting System case study).** Unit 3 stem, verbatim: "Based on the give use case diagram, solve any two from following questions".

| Q | Question (verbatim) | BT | CO | Marks |
|---|---|---|---|---|
| 3(a) | Discuss the activity diagram on the basis of the above Use case Diagram . | Understanding | CO3 | 05 |
| 3(b) | Use Case Diagram for online grocery delivery is given . Describe the scenario by identifying the main actors, use cases, etc | Create | CO3 | 05 |
| 3(c) | Create a Sequence Diagram to illustrate the order placement process for a online grocery shop . | Create | CO3 | 05 |

**Odd Sem ESE 2025-26 - Set B (National-Level Scholarship Portal case study; the questions reference an Online Voter Registration System).** Same stem: "Based on the give use case diagram, solve any two from following questions".

| Q | Question (verbatim) | BT | CO | Marks |
|---|---|---|---|---|
| 3(a) | Discuss how design principles such as modularity, low coupling, high cohesion, encapsulation, and separation of concerns help improve the design quality of the Online Voter Registration System. Use examples from the scenario to show how these principles enhance security, maintainability, and system reliability. | Applying | CO3 | 05 |
| 3(b) | Explain how each phase of the software design process (requirements analysis, architectural design, component-level design, interface design, and database design) would be applied while developing the Online Voter Registration System, considering security, legal compliance, and scalability. | Applying | CO3 | 05 |
| 3(c) | For the Online Voter Registration System, draw an Sequence Diagram illustrating the workflow of a citizen registering online, submitting required documents, undergoing verification, and receiving approval or rejection | Create | CO3 | 05 |

**Even Sem ESE 2024-25 - Set A (SmartCampus case study; the Unit 3 questions use a car-washing use case diagram).** Unit 3 stem, verbatim: "Consider the following use case diagram. Based on the give use case diagram, solve any two from following questions".

| Q | Question (verbatim) | BT | CO | Marks |
|---|---|---|---|---|
| 3(a) | Use Case Diagram for car washing is given . Describe the scenario by identifying the main actors, use cases, etc. | Apply | CO3 | 05 |
| 3(b) | Design a Class Diagram for a car washing system, detailing the relationships between entities such as Customers, Products, Employees, Orders, and Payments. Include appropriate attributes and methods for each class. | Apply | CO3 | 05 |
| 3(c) | Create a Sequence Diagram to illustrate the order placement process for a car washing system. Clearly show the interaction between the customer, system, florist, and payment process. | Apply | CO3 | 05 |

**Also in the 2024-25 file - Odd Sem 2024-25 Set B (Healthcare Management System case study; the Unit 3 questions use a student enrolment use case diagram).** Same stem: "Consider the following use case diagram. Based on the give use case diagram, solve any two from following questions".

| Q | Question (verbatim) | BT | CO | Marks |
|---|---|---|---|---|
| 3(a) | Use Case Diagram for student enrolment system is given. Describe the scenario by identifying the main actors, use cases, etc. | Apply | CO3 | 05 |
| 3(b) | Design an Activity Diagram for a student enrolment system. With the complete explanation of it | Apply | CO3 | 05 |
| 3(c) | UML Class Diagram that captures the main classes involved in this system. Your diagram should Identify and represent at least five main classes, such as Student, Course, Faculty, Administrator, and Schedule | Apply | CO3 | 05 |

**Honest notes on the papers:**

- The 2024-25 Set A 3(c) mentions a **"florist"** inside a **car washing** question - a copy-paste artifact from a flower-shop paper. Treat the florist as the **service provider/staff lifeline** (the person who performs the wash) and draw Customer -> System -> Staff -> Payment.
- The 2025-26 Set B case study is the **Scholarship Portal**, but its Unit 3 questions reference an **Online Voter Registration System** - answer with the design-principles and design-process logic mapped to whichever scenario the question names.
- The task brief's "known questions" list matches Set A of both papers exactly; the two Set B tables above are bonus questions found in the same files.

### 19.3 Answer frameworks

**Framework A - "Describe a given use case diagram" (5 marks):**

```text
1. Name the system and its boundary ("the diagram models the X system").
2. Actors, one line each: who they are + their role (primary user,
   administrator, external system such as a Sensor System).
3. Use cases: list each ellipse as a verb phrase + one-line meaning.
4. Relationships: actor-to-use-case associations; any <<include>>
   (always runs) or <<extend>> (optional) arrows; actor generalization.
5. Walk through ONE end-to-end scenario naming actors, use cases and
   the order of steps ("Customer browses -> places order -> pays").
6. Close with the value: this functional overview is what the class
   and sequence diagrams refine next.
```

**Framework B - "Draw a class diagram for this scenario" (5 marks):**

```text
1. The nouns in the question are the classes (Customer, Order, Payment).
2. Each class: 3-4 attributes (mark private data with -) + 2-3 methods
   (verb phrases, mark public with +).
3. Draw the association lines and label each with its verb
   (places, pays, performs, uses).
4. Add multiplicities at BOTH ends (1, *, 0..1, 1..*) and justify:
   "one customer can place many orders".
5. Mark special relationships: generalization (triangle at the parent),
   composition (filled diamond at the whole), aggregation (hollow).
6. Sanity check: every association serves a use case from the given
   diagram; every method serves an actor goal.
```

**Framework C - "Draw a sequence diagram" (5 marks):**

```text
1. Lifelines across the top, actor first: Customer | System | Service |
   Payment - one column per participant, in call order.
2. Number the messages 1..n and keep strict time order (top to bottom);
   the final confirmation return to the actor is the LAST arrow.
3. Pair every call with its return (solid out, dashed back).
4. Add activation bars on the lifeline that is doing the work.
5. Show conditionality with an alt/opt frame (payment approved vs
   declined) and repetition with a loop frame (add items).
6. Title the diagram with the use case ("Order placement") and keep
   message names as verb phrases: placeOrder(), pay(amount).
```

**Framework D - "Activity diagram from a use case diagram" (5 marks):**

```text
1. Name the use case you are expanding ("on the basis of the use case
   diagram, the Order Placement use case unfolds as follows").
2. Initial node -> first activity; keep activities as verb phrases.
3. A decision for every choice in the scenario (guards in brackets:
   [overnight], [regular]).
4. Fork/join bars wherever two activities run in parallel (fill order
   runs parallel to billing in the deck's Process Order example).
5. Swimlanes when different actors own different activities.
6. Final node; then read the diagram back as a story to verify order.
```

**Framework E - "Design principles / design process question" (5 marks):**

```text
1. Define each named principle in one line (modularity, low coupling,
   high cohesion, encapsulation, separation of concerns).
2. Map EACH principle to a concrete piece of the scenario (registration
   module, document validation module, secure database).
3. Tie the mapping to the qualities the question names: security
   (encapsulation + separation of concerns), maintainability (low
   coupling), reliability (high cohesion).
4. For a design-process question: walk the five phases (requirements
   analysis -> architectural design -> component-level design ->
   interface design -> database design) and give one scenario-specific
   decision per phase.
```

---

## 20. Common exam mistakes

1. Swapping **<<include>> and <<extend>>** - include means the base use case always calls the included one; extend means optional behavior joins the base.
2. Writing multiplicity as prose or backwards - **0..\* means zero to many** (deck); put 1, 0..1, *, or 1..* at BOTH ends of every association.
3. Placing actors **inside** the system boundary - actors stay outside; only use cases live inside the box.
4. Naming use cases with nouns ("ATM", "Wash") instead of verb phrases ("Withdraw Cash", "Book Wash").
5. Drawing sequence diagram messages out of time order - arrows must run **top to bottom**; the confirmation return to the actor comes last.
6. Forgetting **dashed return arrows** and **activation bars** in sequence diagrams - calls without returns look unfinished.
7. Confusing **composition** (filled diamond, part dies with the whole - chess squares) with **aggregation** (hollow diamond, part survives - Bag of Apples/Milk).
8. Mixing up visibility symbols - **+** public, **#** protected, **-** private.
9. Drawing the class rectangle with two compartments - it needs **three: name, attributes, operations**.
10. Pointing the generalization triangle at the child - the **hollow triangle touches the parent**; the child is the specific type.
11. Using decision diamonds for **parallel** work in activity diagrams - parallel flows need **fork/join bars** (fill order parallel to billing).
12. Skipping the **initial and final nodes** in activity diagrams - every flow needs both.
13. Drawing a deployment diagram as a class diagram - it shows **physical nodes** (hardware) with artifacts installed inside.
14. Grouping random classes into packages - packages hold **logically related** elements only.
15. Turning an object diagram into another class diagram - it shows **instances** (underlined names, concrete values like id = 101).
16. Calling UML a methodology - the deck's line: **UML is not a system design or development methodology**; and forgetting its four purposes (**visualize, specify, construct, document**) plus **OMG, 1997**.
17. Mixing the **five design class types** (user interface, business domain, process, persistent, system) with OO concepts - they are a separate classification of design classes.
18. In "describe the given use case diagram" answers, listing actors and use cases but never **walking through the scenario** or mapping back to the case study - the marks sit in the end-to-end story (Framework A).

---

## 21. Rapid revision

### 21.1 One-line definitions

| Term | Definition |
|---|---|
| Software design | Iterative translation of requirements into a blueprint for construction |
| Design process (5) | Analyze requirements -> architecture -> component interactions -> data/schema -> review |
| Analysis model | The requirements input: scenario-based, flow-oriented, class-based, behavioral elements |
| Scenario-based elements | Use cases, activity diagrams, swimlane diagrams |
| Flow-oriented elements | DFDs, control flow diagrams, processing narratives |
| Class-based elements | Class diagrams, analysis packages, CRC cards, collaboration diagrams |
| Behavioral elements | State diagrams, sequence diagrams |
| CRC model | Class-Responsibility-Collaborator card |
| Design model levels | Data/class (bottom) -> architectural -> interface -> component-level (top) |
| Design quality | Correctness, efficiency, maintainability, scalability (ticket booking set) |
| Abstraction | Hide internal details (Booking hides database interactions) |
| Modularity | Divide the system into modules (SearchModule, PaymentModule) |
| Reusability | Reuse existing components (LoginService) |
| Encapsulation | Data + functions together, internals hidden (User object) |
| OOD concepts | Class, object, inheritance, polymorphism, encapsulation, association |
| Design classes (5) | User interface, business domain, process, persistent, system |
| Architectural design | The floor plan: overall structure; from domain info + requirements model + styles/patterns |
| Interface design | UI + external + internal interfaces (mockups, REST APIs) |
| Data design | High-level data model refined into implementation-specific form |
| Component-level design | Internal detail of each component (Booking Service, Notification Service) |
| Software architecture | High-level organization: components, relationships, data flow, communication mechanism |
| SOLID | Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion |
| Technical debt | The cost of messy, anti-pattern code - kept minimal in good architecture |
| Layered architecture | Presentation -> business -> data layers (ticket booking) |
| UML | Standard language for software blueprints: visualize, specify, construct, document |
| OMG | Object Management Group - adopted UML as a de facto standard in 1997 |
| Structural diagrams | Static structure: class, object, package, deployment, component, composite structure |
| Behavioral diagrams | Dynamic behavior: activity, sequence, communication, timing, interaction overview, state machine |
| Use case diagram | Actors outside the boundary, verb-phrase use cases inside, include/extend arrows |
| Class diagram | Backbone of OO systems: 3 compartments (name, attributes, operations) |
| Multiplicity | 1, 0..1, *, 1..* at association ends (0..* = zero to many) |
| Generalization | Child is a specific type of the parent (triangle touches the parent) |
| Composition | Filled diamond at the whole; part dies with the whole (chess board) |
| Aggregation | Hollow diamond at the container; part survives (Bag of Apples/Milk) |
| Realization | A class implements an interface's contract |
| Object diagram | Instances of classifiers (underlined names, concrete values) |
| Deployment diagram | Physical hardware nodes + installed artifacts (iTunes example) |
| Package diagram | Logically related UML elements grouped to simplify large systems |
| Activity diagram | UML flowchart: activities, decisions, fork/join bars for parallel flows |
| Interaction diagrams | Communication, interaction overview, sequence, timing |
| Sequence diagram | Actor + object lifelines; messages in strict time order (top to bottom) |
| Communication diagram | Objects + numbered messages (1:, 2:, 3:) over their links |
| Timing diagram | State/condition timeline over a period; forward and reverse engineering |
| State machine | States + transitions (ParkingSpot: Available -> Reserved -> Occupied -> Released) |
| MVC | Model (data/state) + View (UI/presentation) + Controller (requests/coordination) |
| Microservices | Small independent services behind an API gateway, each with its own data |
| DFD levels | Level 0 context -> Level 1 major processes -> Level 2 decomposition |

### 21.2 Mnemonics

- UML purposes: **"VSCD - Very Smart Coders Document"** = Visualize, Specify, Construct, Document.
- Analysis model elements: **"Some Flows Create Behavior"** = Scenario-based, Flow-oriented, Class-based, Behavioral.
- Design model bottom-up: **"Dogs Always Ignore Cats"** = Data/class, Architectural, Interface, Component-level.
- Design concepts: **"AMRE"** = Abstraction, Modularity, Reusability, Encapsulation.
- Design qualities: **"CEMS"** = Correctness, Efficiency, Maintainability, Scalability.
- Design class types: **"Users Buy Persistent Systems, Professionally"** = User interface, Business domain, Process, Persistent, System.
- Class relationships: **"Dependent Artists Generally Compose Aggregates Realistically"** = Dependency, Association, Generalization, Composition, Aggregation, Realization (+ containment).
- Structural diagrams: **"3 C's plus O, P, D"** = Class, Component, Composite structure + Object, Package, Deployment.
- Behavioral set: **"All Smart Cats Talk, Interacting Steadily"** = Activity, Sequence, Communication, Timing, Interaction overview, State machine.
- Good architecture: **"Uninterrupted Reliability Makes Secure, Testable, Modular, Tech-debt-free, Maintainable software"** = the 7 characteristics.
- Activity diagram elements: **"I Decided, Forked, Joined, Finished"** = Initial, Decision, Fork, Join, Final.
- Sequence diagram order: **"LAM-R"** = Lifelines, Activations, Messages, Returns (the return is the last arrow).
- MVC: **"Model Means data, View is Visual, Controller Commands"**.

### 21.3 Quick reference

```text
Design    : analyze reqs > architecture > components > data/schema > review
Analysis  : scenario (use cases, activity, swimlane) | flow (DFD, control flow)
            | class (class diagram, packages, CRC, collaboration)
            | behavior (state, sequence)
Design mdl: data/class (base) > architectural > interface > component-level (top)
Quality   : correctness | efficiency | maintainability | scalability
Concepts  : abstraction | modularity | reusability | encapsulation
OOD       : class | object | inheritance | polymorphism | encapsulation | association
DesignCls : UI (HCI) | business domain (refines analysis) | process | persistent | system
Elements  : architectural (floor plan) | interface (doors) | data | component (rooms)
SOLID     : SRP | OCP (extend, don't modify) | LSP | ISP (split interfaces) | DIP
Arch char : uninterrupted | reliable | maintainable | secure | low debt | testable | modular
Layered   : presentation > business > data      (ticket booking)
UML       : blueprint language | visualize, specify, construct, document
            | NOT a methodology | OMG 1997
Structural: class | object | package | deployment | component | composite structure
Behavioral: activity | sequence | communication | timing | interaction overview | state
Class box : name | attributes | operations ; + public # protected - private
Relations : dependency | association (roles, multiplicity, navigability) | generalization
            | composition (* whole dies) | aggregation (o part survives) | realization
Multiplicity: 1 | 0..1 | * (0..*) zero to many | 1..*
Activity  : (o) start > activities > decisions [guard] > fork/join bars > ((o)) end
Sequence  : lifelines on top | messages top-to-bottom | solid call, dashed return
Comm diag : objects + numbered messages (1:, 2:) over links
Timing    : state timeline | lifeline | benefits: state at a time, fwd/rev engineering
States    : ParkingSpot Available > Reserved > Occupied > Released
MVC       : Model (data/state) | View (UI) | Controller (requests, coordinates)
Microsrv  : API gateway > booking | payment | notification services
DFD       : Level 0 context > Level 1 major processes > Level 2 decomposition
Exam      : given use case diagram > describe it / derive activity, class, sequence
            | any 2 of 3 x 5M | neat diagrams | open book
```

---

## 22. Practice questions

### 22.1 MCQs

1. Software design is best described as:
   - A) Writing code directly from requirements
   - B) An iterative translation of requirements into a blueprint for construction
   - C) Only drawing user interfaces
   - D) Testing the finished system

2. Which is NOT one of the four analysis-model element types?
   - A) Scenario-based
   - B) Flow-oriented
   - C) Class-based
   - D) Compiler-based

3. Use cases, activity diagrams, and swimlane diagrams belong to:
   - A) Flow-oriented elements
   - B) Scenario-based elements
   - C) Behavioral elements
   - D) Class-based elements

4. CRC cards stand for:
   - A) Class-Responsibility-Collaborator
   - B) Code-Review-Checklist
   - C) Component-Relationship-Container
   - D) Control-Requirements-Case

5. In the design model pyramid, the BOTTOM layer is:
   - A) Component-level design
   - B) Interface design
   - C) Data/class design
   - D) Architectural design

6. "Booking logic correctly assigns seats and handles payments" illustrates which design quality?
   - A) Scalability
   - B) Efficiency
   - C) Maintainability
   - D) Correctness

7. A Booking class that hides database interactions illustrates:
   - A) Abstraction
   - B) Polymorphism
   - C) Inheritance
   - D) Dependency

8. calculatePrice() behaving differently in BusTicket and TrainTicket is:
   - A) Encapsulation
   - B) Polymorphism
   - C) Aggregation
   - D) Realization

9. Design classes that represent data stores persisting beyond execution are:
   - A) System classes
   - B) Process classes
   - C) Persistent classes
   - D) Business domain classes

10. Business domain classes are commonly:
    - A) Refinements of the analysis classes
    - B) User interface widgets
    - C) Data stores
    - D) Hardware drivers

11. Architectural design is compared to:
    - A) The doors and windows of a house
    - B) The floor plan of a house
    - C) Detailed drawings of each room
    - D) The electrical wiring only

12. UML was adopted by the OMG as a de facto standard in:
    - A) 1987
    - B) 1991
    - C) 1997
    - D) 2001

13. Which statement about UML is TRUE?
    - A) It is a development methodology
    - B) It can visualize, specify, construct, and document system artifacts
    - C) It replaces coding
    - D) It only works for waterfall projects

14. In a class diagram, '-' denotes:
    - A) Public visibility
    - B) Protected visibility
    - C) Private visibility
    - D) Static

15. In the fleet example, 0..* means:
    - A) Exactly one
    - B) Zero to many
    - C) One to one
    - D) Optional single

16. Chess board squares disappearing when the board is thrown away illustrates:
    - A) Aggregation
    - B) Composition
    - C) Dependency
    - D) Realization

17. A Bag containing Apples and Milk (contents survive the bag) is:
    - A) Composition
    - B) Inheritance
    - C) Aggregation
    - D) Generalization

18. Fork and join bars in an activity diagram show:
    - A) Decisions
    - B) Start and end
    - C) Parallel (concurrent) flows splitting and recombining
    - D) Error handling

19. In a sequence diagram, messages are ordered:
    - A) Alphabetically
    - B) Top to bottom in time
    - C) Left to right by lifeline
    - D) Randomly

20. In MVC, the component that manages requests and coordinates Model and View is:
    - A) Model
    - B) View
    - C) Controller
    - D) Database

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Design = iterative blueprint from requirements |
| 2 | D | The four types are scenario, flow, class, behavioral |
| 3 | B | Use cases + activity + swimlane = scenario-based |
| 4 | A | Class-Responsibility-Collaborator |
| 5 | C | Data/class design is the pyramid base |
| 6 | D | Correctness = logic does the right thing |
| 7 | A | Abstraction hides internal details |
| 8 | B | Same call, different behavior = polymorphism |
| 9 | C | Persistent = data stores beyond execution |
| 10 | A | Business domain classes refine analysis classes |
| 11 | B | Architectural design = the floor plan |
| 12 | C | OMG adopted UML in 1997 |
| 13 | B | The four UML purposes; UML is not a methodology |
| 14 | C | - = private (no one); + public; # protected |
| 15 | B | Deck: 0..* means zero to many |
| 16 | B | Part dies with the whole = composition |
| 17 | C | Container-containee, part survives = aggregation |
| 18 | C | Fork/join bars split and recombine parallel flows |
| 19 | B | Sequence = time order top to bottom |
| 20 | C | Controller manages requests and coordinates |

---

### 22.2 Short-answer questions

**Q1. List the five design process steps using the travel ticket booking example.**

**Answer:** (1) Analyze requirements - ticket search, booking, cancellation; (2) create a high-level architecture - UI, backend, database components; (3) design components and interactions - Booking Service, Payment Service; (4) plan data structures and database schema; (5) review and validate the design against the requirements.

---

**Q2. Name the four analysis-model element types with one example each.**

**Answer:** Scenario-based - use cases (text and diagrams), activity diagrams, swimlane diagrams; flow-oriented - DFDs, control flow diagrams, processing narratives; class-based - class diagrams, analysis packages, CRC cards, collaboration diagrams; behavioral - state diagrams, sequence diagrams.

---

**Q3. State the design quality definition and the four quality attributes from the ticket booking scenario.**

**Answer:** Design quality: software design is an iterative process through which requirements are translated into a blueprint for constructing the software, at a high level of abstraction directly traceable to the system objective and to data, functional, and behavioral requirements. Attributes: correctness (booking logic assigns seats and handles payments correctly), efficiency (fast search, optimized queries), maintainability (modular design, easy updates), scalability (handles growing users via cloud load balancing).

---

**Q4. Explain the five types of design classes.**

**Answer:** User interface classes - all abstractions for Human Computer Interaction; business domain classes - refinements of the analysis classes with the attributes and methods of the business domain; process classes - implement lower-level business abstraction that manages the business domain classes; persistent classes - data stores that persist beyond execution; system classes - software management and control functions for operating within the computing environment and with the outside world.

---

**Q5. Give the two dimensions of the design model and its four levels.**

**Answer:** Dimensions: process dimension (evolution of the design model as design tasks execute in the software process) and abstraction dimension (level of detail as each analysis element transforms into its design equivalent, refined iteratively). Levels bottom-up: data/class design (maps class-based elements, refines data structures), architectural design (overall structure, component interaction), interface design (UI and external APIs from scenario and behavioral models), component-level design (internal logic, algorithms, functions of each component).

---

**Q6. Define UML, list its four purposes, and state what UML is NOT.**

**Answer:** UML is a standard language for writing software blueprints, adopted by the OMG as a de facto standard in 1997. Purposes: visualize, specify, construct, and document the artifacts of a software-intensive system. UML is NOT a system design or development methodology - it documents the object-oriented analysis results obtained using some methodology; it has its own syntax and semantics and notations such as rectangles, lines, and ellipses.

---

**Q7. Differentiate composition and aggregation with the deck's examples.**

**Answer:** Composition models the part-whole relationship where every part belongs to only one whole and deleting the whole deletes the parts - a chess board: each square belongs to one board, and throwing the board away takes all 64 squares with it (filled diamond at the whole). Aggregation is a container-containee relationship where the contained classes are not strongly dependent on the container's lifecycle - a Bag contains Apples and Milk, which survive the bag (hollow diamond at the container); aggregation is the more informal relationship with no special access privileges.

---

**Q8. What are the three elements of interface design and the three sources of the architectural model?**

**Answer:** Interface design elements: (1) the user interface (UI); (2) external interfaces to other systems, devices, networks, or producers/consumers of information; (3) internal interfaces between design components - examples: web/mobile UI mockups, REST API design. Architectural model sources: (1) information about the application domain; (2) requirements model elements such as DFDs or analysis classes with their relationships and collaborations; (3) the availability of architectural styles and patterns (e.g., MVC).

---

### 22.3 Long-answer questions

**Q1. Describe design within the context of software engineering: the analysis model elements and the design model levels.**

**Answer:** Draw the transformation diagram (Section 2), tabulate the four analysis-element types with examples (use cases/activity/swimlanes; DFDs/control flow/narratives; class diagrams/packages/CRC/collaboration; state/sequence), then the pyramid: data/class design at the base, architectural, interface, and component-level design on top, with each level's job (Sections 2 and 7).

---

**Q2. (2025-26 Set B style) Explain how modularity, low coupling, high cohesion, encapsulation, and separation of concerns improve design quality for a registration-style system.**

**Answer:** Use Framework E (Section 19.3): one-line definitions, then map each principle to scenario pieces (registration module, document validation module, secure database) and tie to security (encapsulation + separation of concerns), maintainability (low coupling), reliability (high cohesion). Add the ticket booking examples from Section 6.1 as support.

---

**Q3. (2025-26 Set B style) Apply each phase of the software design process to an online registration system, considering security, legal compliance, and scalability.**

**Answer:** Requirements analysis (functional + security/legal requirements extracted), architectural design (layered or service-based structure, where compliance checks sit), component-level design (registration, verification, approval components with their logic), interface design (citizen-facing UI + external government/verification APIs), database design (secure schema for citizens, documents, decisions). Fold in the five design process steps and the design model levels (Sections 1, 7, 8).

---

**Q4. Explain software architecture: definition, why it matters (Product A vs B), SOLID, and the good-architecture characteristics with the layered ticket booking example.**

**Answer:** Definition (structure, component relationships, data flow, communication mechanism); the Product A (fast launch, messy code) vs Product B (architecture early) story and why B wins; the five SOLID principles with the deck's ISP line; the 7 characteristics; the presentation-business-data layering with the 5 importance points (Section 8).

---

**Q5. Explain UML: definition, purposes, and the full taxonomy of diagrams.**

**Answer:** Quote the deck definition, the four purposes, syntax + semantics, "not a methodology", OMG 1997; then the structural vs behavioral split with all twelve diagram types in one list (Sections 9-10), and one line on what each diagram shows from the master table (Section 18).

---

**Q6. Draw and describe a use case diagram for a given scenario, identifying the main actors, use cases, and relationships.**

**Answer:** Section 11 + Framework A: actors (Customer/Admin/Delivery Staff or Driver/Admin/Sensor System), verb-phrase use cases, system boundary, associations, one include/extend pair, then the end-to-end scenario walkthrough. Reuse the grocery ASCII (Section 11.4) or the bookstore and parking skeletons (Section 16).

---

**Q7. Design a class diagram for a car washing (or student enrolment) system detailing relationships between the named entities with attributes and methods.**

**Answer:** Section 12 + Framework B: five classes with 3-4 attributes and 2-3 methods each, association verbs, multiplicities both ends, one generalization example; finish with the walkthrough bullets (Customer 1 places * Order, etc.). For student enrolment: Student, Course, Faculty, Administrator, Schedule.

---

**Q8. Create a sequence diagram for an order placement process, and derive an activity diagram from a use case diagram.**

**Answer:** Sequence: Framework C + the grocery skeleton (Section 15.1, example 2) - lifelines Customer, System, Order Service, Payment; numbered messages 1-7; returns dashed; activation bars. Activity: Framework D + the Process Order fork/join example (Section 14.2) - initial node, activities, [overnight]/[regular] guards, fork/join bars, final node.

---

## 23. Glossary

| Term | Meaning |
|---|---|
| Blueprint | The design representation of the software, built iteratively from requirements |
| Analysis model | The requirements model (scenario, flow, class, behavioral elements) that design transforms |
| Scenario-based element | Use cases, activity diagrams, swimlane diagrams |
| Flow-oriented element | DFDs, control flow diagrams, processing narratives |
| Class-based element | Class diagrams, analysis packages, CRC cards, collaboration diagrams |
| Behavioral element | State diagrams, sequence diagrams |
| CRC card | Class-Responsibility-Collaborator card |
| Swimlane | Lane showing which actor or component owns which activities |
| Design quality | Iterative translation of requirements into a blueprint; correctness, efficiency, maintainability, scalability |
| Abstraction | Hiding internal details behind a simple interface |
| Modularity | Dividing the system into independent, manageable modules |
| Reusability | Reusing existing components (LoginService) |
| Encapsulation | Keeping data and functions together with internals hidden |
| Polymorphism | Same operation name, different behavior per class (calculatePrice) |
| Business domain class | Refinement of an analysis class for the business domain |
| Persistent class | Class representing data stores that survive beyond execution |
| System class | Class implementing software management and control functions |
| Architectural design element | The floor plan of the software - overall structure |
| Interface design element | UI + external + internal interfaces (doors and windows of the house) |
| Data design element | Data architecting: high-level data model refined toward implementation |
| Component-level design element | Internal detail of each component (the rooms of the house) |
| Software architecture | High-level organization: components, relationships, data flow, communication |
| SOLID | Single responsibility, Open/closed, Liskov substitution, Interface segregation, Dependency inversion |
| Technical debt | Refactoring cost created by messy, anti-pattern code |
| Testability | How seamlessly the system can be tested for faster bug identification |
| Layered architecture | Presentation -> business -> data layers |
| UML | Unified Modeling Language - standard language for software blueprints |
| OMG | Object Management Group; adopted UML in 1997 |
| Structural diagram | Static-structure UML diagram family |
| Behavioral diagram | Dynamic-behavior UML diagram family |
| Actor | External role interacting with the system; stays outside the boundary |
| Use case | A functional goal of the system, written as a verb phrase |
| System boundary | The rectangle marking what is inside the system |
| <<include>> / <<extend>> | Mandatory reuse of a use case / optional extension of a use case |
| Class diagram | The backbone of OO systems: classes, attributes, methods, relationships |
| Visibility modifiers | + public, # protected, - private |
| Multiplicity | How many instances take part (1, 0..1, *, 1..*); 0..* = zero to many |
| Navigability | Whether an association can be traversed one way or both ways |
| Generalization | Child-is-a-parent relationship; hollow triangle at the parent |
| Composition | Part-whole with shared fate (filled diamond at the whole) |
| Aggregation | Container-containee with independent lifecycles (hollow diamond) |
| Realization | A class implementing an interface's contract |
| Object diagram | Instances of classifiers at a point in time |
| Deployment diagram | Physical nodes and installed artifacts (iTunes example) |
| Package diagram | Grouping of logically related UML elements |
| Activity diagram | UML flowchart with activities, decisions, fork/join for parallel flows |
| Fork / join | Bars splitting / recombining parallel flows |
| Interaction diagrams | Communication, interaction overview, sequence, timing |
| Sequence diagram | Lifelines + time-ordered messages for one use case instance |
| Lifeline | Vertical dotted line under an actor or object; time flows down |
| Activation bar | Rectangle on a lifeline while the object processes a message |
| Communication diagram | Objects + links + numbered messages (1:, 2:, 3:) |
| Timing diagram | State/condition timeline over a period; supports forward and reverse engineering |
| State machine | States and transitions of one object (ParkingSpot lifecycle) |
| MVC | Model (data/state), View (UI/presentation), Controller (requests, coordination) |
| Microservices | Small independent services behind an API gateway |
| DFD levels | Level 0 context diagram -> Level 1 major processes -> Level 2 decomposition |

---

## 24. Unit 3 checklist

- [ ] Recite the 5 design process steps with the ticket booking examples.
- [ ] List the 4 analysis-model element types and the 4 design model levels (draw the pyramid).
- [ ] Quote the design quality definition + the 4 quality attributes (CEMS).
- [ ] Give the 4 design concepts (AMRE) and the 6 OO design concepts with ticket booking examples.
- [ ] Define the 5 design principles and map each to security, maintainability, reliability (Framework E).
- [ ] Name the 5 design class types and the 3 characteristics of a good design.
- [ ] Explain the 2 dimensions of the design model and the 4 design elements with the house analogy.
- [ ] Quote the architecture definition, the Product A vs B story, SOLID, and the 7 good-architecture characteristics.
- [ ] Draw the layered ticket booking architecture with its 5 importance points.
- [ ] Quote the UML definition, 4 purposes (VSCD), "not a methodology", OMG 1997.
- [ ] Split the 12 UML diagrams into structural vs behavioral from memory.
- [ ] Draw a use case diagram: actors outside, verb-phrase use cases, include/extend, and the scenario walkthrough (Framework A).
- [ ] Draw a class diagram: 3 compartments, + # - visibility, all 7 relationships, multiplicities (Framework B).
- [ ] Contrast composition (chess board) vs aggregation (Bag of Apples/Milk) and include vs extend.
- [ ] Sketch object, deployment (iTunes), and package (order processing) diagrams.
- [ ] Draw the Process Order activity diagram with fork/join and [overnight]/[regular] guards (Framework D).
- [ ] Draw a sequence diagram with numbered messages, activations, and dashed returns (Framework C).
- [ ] Describe communication (numbered messages) and timing (state timeline) diagrams.
- [ ] Reproduce the bookstore and smart parking case-study skeletons (actors, classes, states).
- [ ] Draw the MVC triangle and state each component's job.
- [ ] Outline microservices basics and the DFD level ladder (0 -> 1 -> 2).
- [ ] Fill the master comparison table (Section 18) from memory.
- [ ] Practise Frameworks A-E against all four Unit 3 question sets in Section 19.2.

---

**Next chapter when you are ready:** Unit 4 - Software Testing Principles. Say "unit 4".
