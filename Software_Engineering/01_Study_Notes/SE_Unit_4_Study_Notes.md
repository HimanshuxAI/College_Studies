# Unit 4: Software Testing Principles

**Course:** 23CSE2003 - Software Engineering  
**Unit:** IV - Software Testing Principles (9 hours) | **CO4: Designing test cases of a software system**  
**Prepared from:** `Unit - IV - SE - PPT.pptx.pdf` (79 slides) - MIT School of Computing + **both past papers** (Odd Sem ESE 2025-26, Even Sem ESE 2024-25). Syllabus: Introduction to Software Testing, Principles of Testing, Testing Life Cycle, Phases of Testing, Types of Testing: White-Box Testing, Basis Path Testing, Control Structure Testing, Black-Box Testing, Model-Based Testing, Testing for Specialized Environments, Object-Oriented Testing Strategies and Methods, Validation Testing, A Strategic Approach to Software Testing, Unit/Integration/System & Regression Testing, Verification & Validation.

---

## 0. How to use these notes

1. Sections 1-5 are the **theory base** (definition, seven principles, STLC, the four phases) - short-answer territory.
2. Sections 6-15 are the **techniques** (white-box, basis path, control structure, black-box, specialized environments, model-based, OO testing, V&V, strategy) - this is where every CO4 question lives. Learn **definition + one example + one advantage/disadvantage** for each technique.
3. Section 16 holds the **test case table format** and the **master comparison table**; Section 17 shows the **exact past-paper questions** - your paper has asked "find 5 bugs in this program" and "write 3 test cases" in **every set of both years**, with full buggy programs included here.
4. Revise with Sections 18-19 and practise with Section 20.

---

## 1. Introduction to software testing

### 1.1 What software testing is

**Software testing** is a method to check whether the actual software product matches expected requirements and to ensure that the software product is **defect free**.

- The purpose is to **identify errors, gaps, or missing requirements** in contrast to actual requirements.
- It is a process of identifying the **correctness** of software by considering all its attributes: **Reliability, Scalability, Portability, Re-usability, and Usability**.

### 1.2 Why testing is mandatory

- It would be a **dangerous situation if the software fails** at any time due to lack of testing - without testing, software **cannot be deployed** to the end user.
- **Testing is done at every phase of the SDLC** (not one final activity).
- **Performed by:** Software Tester, Software Developer, Project Manager, End User.

---

## 2. The seven principles of software testing

Memorize all seven in order - "list the principles" is the classic 5-mark short answer.

| # | Principle | One-line meaning |
|---|---|---|
| 1 | **Testing shows the presence of defects** | Testing finds defects that might cause failure, but the team can never claim the product is 100% error-free; it only **reduces undiscovered defects** |
| 2 | **Exhaustive testing is impossible** | Testing all modules and all inputs is impractical - use **risk analysis and prioritized modules** so the product ships on schedule |
| 3 | **Early testing** | Involve testers from **requirement gathering and analysis**; errors found early are easier to fix, save time and cost - late errors can force changing the whole system process |
| 4 | **Defect clustering** | A **small number of modules contain most defects** - Pareto's Principle (80-20 Rule): 80% of defects come from 20% of code |
| 5 | **Pesticide paradox** | Repeating the **same test cases** again and again stops finding new bugs - write **new and different tests** to find more defects |
| 6 | **Testing is context-dependent** | E-commerce, banking, and commercial sites differ in features and requirements - **same test cases cannot be applied** to different projects |
| 7 | **Absence of errors fallacy** | Finding and fixing bugs does not help if the system is **unusable or does not meet users' needs** - a 99%-bug-free product that is impractical is still a failure |

**Principle 1 nuance (quote in exams):** testing shows presence of defects, never their absence - design the needed test cases to find as many defects as possible.
**Principle 4 nuance:** testers who focus only on the clustered area may miss bugs in other areas - balance focus with breadth.
**Principle 7 nuance:** "absence of error" is a fallacy because **impractical software that fails the client's requirements** is still a failed product.

---

## 3. The Software Testing Life Cycle (STLC)

The STLC consists of six stages (draw the chain as a diagram):

| # | Stage | Key activities |
|---|---|---|
| 1 | **Requirement Analysis** | Analyze requirements from a **testing perspective**; identify **testable** requirements |
| 2 | **Test Planning** | Prepare the **test plan**; estimate **effort, cost, schedule, and resources** |
| 3 | **Test Case Development** | **Design test cases**; prepare **test data** |
| 4 | **Test Environment Setup** | Configure the **hardware and software** required for testing |
| 5 | **Test Execution** | **Execute test cases**; **report and track defects** |
| 6 | **Test Cycle Closure** | **Evaluate test results**; prepare the **test summary report**; document **lessons learned** |

**STLC vs phases - do not mix them:** STLC = the six *management* stages of the testing effort itself; the **phases of testing** (next section) = the four *levels* at which testing happens in the build.

---

## 4. Phases (levels) of software testing

| # | Phase | What it tests | Who does it |
|---|---|---|---|
| 1 | **Unit Testing** | Individual modules or functions | Developers |
| 2 | **Integration Testing** | Interaction between integrated modules; ensures **interfaces** work correctly | Developers/testers |
| 3 | **System Testing** | The **complete integrated application**; verifies functional and non-functional requirements | Test team |
| 4 | **Acceptance Testing** | Business requirements satisfied **before release** | Customers or end users |

**One-line contrast (quote in exams):** white-box methods dominate the lower levels (unit, integration); black-box methods dominate the higher levels (system, acceptance).

---

## 5. Types of software testing (the map)

The deck's syllabus list (learn it as the section map):

| Type | Covered in |
|---|---|
| **White-Box Testing** (Basis Path Testing, Control Structure Testing) | Sections 6-8 |
| **Black-Box Testing** | Sections 9-10 |
| **Model-Based Testing** | Section 12 |
| **Testing for Specialized Environments** | Section 11 |
| **Object-Oriented Testing Strategies and Methods** | Section 13 |
| **Validation Testing** | Sections 13.7 and 15.1 |
| Strategic approach, Unit/Integration/System/Regression, Verification & Validation | Sections 14-15 |

The syllabus also names **Cohesion and Coupling** - the slides do not expand them; one line each: **cohesion** = how strongly a module's internal elements belong together (aim high); **coupling** = how interdependent modules are (aim low).

---

## 6. White-box testing

### 6.1 About

- White-box techniques analyze the **internal design, code structure, and working** of the complete software product.
- **Aliases (all five worth quoting):** Clear box, Open box, Transparent box, Code-based, Glass box testing. Also called **Structural testing**.
- The tester **knows the internal structure or the programming**; mostly done by **software developers**; performed with **unit and integration testing**.
- **Tools:** EclEmma, NUnit, PyUnit, HTMLUnit, CppUnit.

### 6.2 What you verify in white-box testing

- Internal **security** of code
- **Poorly structured paths** in the coding processes
- The **flow of specific inputs** through the code
- **Loops and decision conditions**
- **Each statement** of the program
- **Functions and modules** on an individual basis
- **Expected output**

### 6.3 Techniques

| # | Technique | What it does |
|---|---|---|
| 1 | **Path coverage / path testing** | Depends on the program's **control or flow structure**; all possible paths from **entry to exit** points are defined and tested |
| 2 | **Loop testing** | Targets **while, for, do-while** loops; checks **simple, nested, and concatenated** loops; verifies the **ending condition** works correctly and loop-condition sizes are enough |
| 3 | **Branch coverage / condition testing** | The **logical conditions** are checked for both values - **true and false**; both the **if and the else** are verified |
| 4 | **Statement coverage** | The tester **traverses all statements** in the code; ensures **each statement executes at least once**, so each line is verified |

### 6.4 Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Optimizes code so **hidden errors** can be identified | Can be **complex, expensive, and time-consuming** |
| Test cases **easily automated** | Requires **professional resources** with detailed programming understanding |
| **Early detection** of errors improves code quality | **Missing functionalities cannot be detected** (it tests what is there, not what is absent) |
| Covers **most paths and code** | **Redesign of code** forces test cases to be written again |

---

## 7. Basis path testing and cyclomatic complexity

The syllabus names **Basis Path Testing**; the deck confirms the family ("basis path, condition, data flow and loop tests can all be applied to individual methods"). It is the quantitative core of white-box testing.

- **Basis path testing** derives a **flow graph** from the code and executes a set of **independent paths** - paths that introduce at least one new set of processing statements or a new condition.
- **Cyclomatic complexity V(G)** measures the logical complexity of the code and gives the **exact number of independent paths**:

```text
V(G) = E - N + 2      (edges minus nodes plus 2)
V(G) = P + 1          (predicate/decision nodes plus 1)
V(G) = R              (number of enclosed regions of the flow graph)
```

### 7.1 Worked example (learn this pattern)

```c
1  int classify(int m) {
2      if (m >= 75)
3          return 4;          /* distinction */
4      else if (m >= 40)
5          return 2;          /* pass */
6      else
7          return 0;          /* fail */
8  }
```

| Step | Working |
|---|---|
| Nodes | A (entry + first condition), B (return 4), C (second condition), D (return 2), E (return 0), X (exit) - N = 6 |
| Edges | A->B, A->C, C->D, C->E, B->X, D->X, E->X - E = 7 |
| V(G) by formula 1 | E - N + 2 = 7 - 6 + 2 = **3** |
| V(G) by formula 2 | P + 1 = 2 decisions + 1 = **3** |
| V(G) by formula 3 | Regions = **3** |
| Independent paths | 1) A-B-X (m >= 75); 2) A-C-D-X (40 <= m < 75); 3) A-C-E-X (m < 40) |

**Answer structure for a V(G) question:** draw the flow graph, count N and E, show all three formulas agreeing, then **list the independent paths with the input that drives each one** - the marks are in the paths, not just the number.

---

## 8. Control structure testing (condition, data flow, loop)

The syllabus names Control Structure Testing; the deck names its three branches on the class-testing slide. Family summary:

| Technique | Focus | What you do |
|---|---|---|
| **Condition testing** | The **logical conditions** in decisions | Exercise every condition for both **true and false** outcomes; check compound conditions (and/or/not) component by component; both if and else verified (deck: branch/condition coverage) |
| **Data flow testing** | The **lifecycle of variables** | Trace where each variable is **defined (d)**, **used (u)**, and **killed (k)**; design paths that cover d-u pairs (def-use chains) to catch variables used before definition or never used |
| **Loop testing** | The **loops** themselves (deck technique 2) | Simple, nested, concatenated loops; verify ending conditions and bounds; include **zero, one, typical, and maximum** passes through every loop |

**Loop testing detail (standard companion to the deck's loop bullet):**
- **Simple loops (n passes possible):** skip the loop, one pass, two passes, typical m passes, n-1 and n passes.
- **Nested loops:** start with the innermost loop, keep outer loops at minimum passes; work outward.
- **Concatenated loops:** treat as simple loops if independent; as nested if they share data.
- **Unstructured loops:** redesign - do not test them as they are.

---

## 9. Black-box testing

### 9.1 About

- In black-box testing, **functionalities are tested without knowledge of the internal code structure, implementation details, or internal paths**.
- The tester **gives an input value**, examines the functionality, and checks whether the **expected output** is produced - correct output = pass, otherwise fail.
- **Aliases (all three):** Behavioral testing, Functional testing, Closed box testing.
- Performed by **software testers**; done at the **higher levels** (system, acceptance).
- **Tools:** QTP, Selenium, LoadRunner, JMeter.

### 9.2 The six black-box techniques

| # | Technique | Idea | Deck example |
|---|---|---|---|
| 1 | **Equivalence partitioning (EP)** | Divide input values into **classes or groups** with similar outcomes; test **one value from each group** instead of every value | Age field: 18-60 valid -> test one value in 18-60, one below 18, one above 60 |
| 2 | **Boundary Value Analysis (BVA)** | Test the **upper and lower limits** of a variable - boundaries are where the software most often produces wrong output | Password length 8-16 -> test 7, 8, 15, 16, 17 |
| 3 | **Decision table testing** | Capture **input combinations and the system's behavior** in tabular form; checks the logical relationship between **two or more inputs** | Gmail account: valid/invalid email x valid/invalid password x account-exists |
| 4 | **Error guessing** | The tester uses **experience to guess problematic areas** | Divide by zero; null values in text fields; Submit with no value; file upload without attachment; upload below/above the size limit |
| 5 | **State transition testing** | Captures behavior when **different inputs hit the same function** in different states; suits apps with a **limited number of attempts** | Login with N wrong attempts -> account locks; ATM PIN retries |
| 6 | **All pairs testing** | Tests **all possible discrete combinations of values** pairwise; keeps the combination count small | Checkbox, radio button, list box, text box combinations |

### 9.3 Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Tester needs **no programming skills** or functional internals | Without programming knowledge, test cases can be **difficult to implement** |
| **Efficient for large systems** | Does **not reveal errors in the control structure** |
| Tests run from the **user's or client's point of view** | A **large input sample space** can be exhaustive and time-consuming |
| Finds **ambiguity and contradictions in the functional specifications** | |

### 9.4 BVA - the exam favourite (expand from the deck)

- **Definition (deck):** boundary values contain the **upper and lower limits of a variable**; BVA tests whether the software produces the correct output when those boundary values are entered.
- **Why boundaries fail:** developers write `>` instead of `>=`, mis-size arrays and buffers, and mis-handle range ends - defects **cluster at the edges** of ranges, not the middle (Principle 4).
- **Worked example 1 - password length 8 to 16:** test 7 (reject), 8 (accept), 9 (accept), 15 (accept), 16 (accept), 17 (reject). Six values catch what hundreds of mid-range passwords never find.
- **Worked example 2 - username length 5 to 20:** test 4, 5, 6, 19, 20, 21 - the 4/5 and 20/21 one-off errors are the classic bugs.
- **Bonus example - marks field 0 to 100:** test -1, 0, 1, 99, 100, 101.

---

## 10. Black-box vs white-box testing (the deck's 12-point comparison)

| # | Black-box testing | White-box testing |
|---|---|---|
| 1 | Internal structure and working **not known**; focus on **input and output** | Internal structure and working **known** to the tester |
| 2 | Also: **Functional, Data-driven, Closed-box, Behavioral** testing | Also: **Structural, Glass box, Code-based, Transparent** testing |
| 3 | **Less** programming knowledge required | **Complete** programming knowledge required |
| 4 | Done at **higher** levels: system and acceptance testing | Done at **lower** levels: unit and integration testing |
| 5 | Mainly **software testers** | Mainly **developers** |
| 6 | **Less** time-consuming | **More** time-consuming |
| 7 | Base: **external expectations** | Base: the **code responsible for internal working** |
| 8 | Objective: **fulfill customer needs** | Objective: **check code quality** |
| 9 | Defects identified **once the code is ready** | Types: **path, loop, condition** testing |
| 10 | Types: **functional and non-functional testing, regression testing** | Done at unit and integration levels |
| 11 | Can be done by **trial and error** | **Data domains and internal boundaries** tested better |
| 12 | Example: **search Google with keywords** | Example: **give input to check and verify loops** |

---

## 11. Testing for specialized environments

**Definition (deck):** testing software in environments with **unique hardware, software, network, or operational requirements**, so the software functions **correctly, reliably, and efficiently** under specific conditions.

| # | Type | Focus and checks | Deck examples |
|---|---|---|---|
| 1 | **Embedded system testing** | Software embedded in hardware; hardware-software interaction; real-time performance and reliability | ATM, washing machine, automotive control, medical devices |
| 2 | **Real-time system testing** | Responses within a **specified time**; timing constraints and responsiveness | Air traffic control, railway reservation, industrial automation |
| 3 | **Mobile application testing** | Different devices and OSes; device compatibility, screen resolution, battery consumption, network switching (Wi-Fi/4G/5G) | WhatsApp, Google Pay, Instagram |
| 4 | **Web application testing** | Correct function across browsers and devices; functional, compatibility, security, performance testing | Amazon, Flipkart, online banking |
| 5 | **Cloud testing** | Scalability, availability, security; load balancing, data security, backup and recovery, auto-scaling | Google Drive, Azure apps, AWS services |
| 6 | **Distributed system testing** | Multiple computers working together; data synchronization, network communication, fault tolerance | Banking systems, ticket booking, distributed databases |
| 7 | **Network testing** | Behavior over different network conditions; packet loss, latency, bandwidth utilization, connection failures | Video conferencing, online gaming, VoIP |
| 8 | **Database testing** | Correctness and integrity of stored data; data validation, CRUD operations, consistency, transactions, performance | Student management, banking database, hospital system |
| 9 | **Security testing** | Vulnerabilities; authentication, authorization, encryption, SQL injection, cross-site scripting (XSS) | Internet banking, e-commerce, government portals |
| 10 | **Performance testing** | Performance under different workloads: **load, stress, spike, endurance** | Shopping sites during sales, university result portals, ticket booking |

**Objectives (6):** ensure reliability; verify compatibility with specialized hardware and software; detect environment-specific defects; improve performance and scalability; ensure data security and integrity; validate behavior under extreme conditions.

| Advantages | Disadvantages |
|---|---|
| Improves software reliability | Requires **specialized tools and hardware** |
| Ensures compatibility across environments | **Time-consuming and expensive** |
| Detects hardware and network-related issues | **Complex to simulate real-world environments** |
| Enhances system security | Needs **skilled testers with domain knowledge** |
| Reduces deployment failures | **Maintaining test environments is costly** |
| Increases user satisfaction | |

---

## 12. Model-based testing (MBT)

### 12.1 Definition and the model-test relationship

- **Definition (deck, quote it):** model-based testing is a **black-box testing process for the derivation of test cases from a model** that describes functional aspects of the system under test, and executing those test cases (Utting and Legeard, *Practical Model-Based Testing*).
- The relationships (draw this diagram): the **model** is a partial description of the **system**; **abstract tests** can be derived from the model; abstract tests are **abstract versions of executable tests**; executable tests **can be run against** the system.

### 12.2 The five main steps

1. **Model the SUT** (system under test).
2. **Generate abstract tests** from the model.
3. **Concretize** the abstract tests to make them **executable**.
4. **Execute** the tests on the SUT and **assign verdicts**.
5. **Analyze** the test results.

### 12.3 Why MBT works (Beizer quote)

"Less than 10 percent of most programs' code is specific to the application... it is not unreasonable to build a model program to use as an **oracle**." - Boris Beizer. The model acts as the oracle against which the real system is judged.

### 12.4 Benefits and obstacles

| Benefits | Obstacles |
|---|---|
| **Easy test case maintenance** - reuse test *generation*, not just test execution | **Skill set** - need testers who can build and use a model |
| **Reduced costs -> more tests** | **Comfort factor** - model traversal for test generation can feel technical |
| **Early bug detection and increased bug count** | **Expectations** - the model is a significant upfront investment (contradicts an Agile approach); MBT will never catch all the bugs |
| **Time savings** - start automated testing from version 0.1 | **Metrics** - bad metrics: bug counts, number of test cases; better metrics: **spec coverage, code coverage** |

---

## 13. Object-oriented (OO) testing strategies and methods

### 13.1 A broader view of testing

- The nature of OO systems influences both testing **strategy** and **methods**.
- **Will reuse mean less testing? NO.**
- The view of testing **broadens to encompass analysis and design** - reviewing OOA and OOD models is especially useful because the **same semantic constructs (classes, attributes, operations, messages)** appear at the analysis, design, and code level, allowing **early circumvention of later problems**.

### 13.2 Where OO testing happens (objectives)

**Analysis and Design Testing -> Class Tests -> Integration Tests -> System Tests -> Validation Tests**, across the pipeline analysis -> design -> code -> test.

- **Analysis and design:** OOA/OOD models **cannot be executed**, so conventional testing is impossible - use **formal technical reviews** for correctness, completeness, and consistency.
- **Programming - three differences from conventional testing:** (1) the concept of the **unit broadens** due to class encapsulation; (2) integration focuses on **classes and their execution across a thread or usage scenario**; (3) validation uses **conventional black-box methods**.
- **Traditional vs OO:** traditional testing = **procedures operating on data**; OO testing = **objects that are instances of classes**. OO advantages: reliability, interoperability, reusability, extendibility.

### 13.3 Testing the class model (6 CRC steps)

1. **Revisit the CRC model** and the object-relationship model; check all collaborations are represented in both.
2. **Inspect each CRC index card** - is each delegated responsibility part of the collaborator's definition? (Example: read-credit-card responsibility of a credit-sale class is satisfied by a credit-card collaborator.)
3. **Invert the connection** - is each collaborator receiving requests from a reasonable source? (Example: a credit card being asked for a purchase amount is a problem.)
4. Using the inverted connections, determine whether **other classes are required** or responsibilities are properly grouped.
5. Determine whether **widely requested responsibilities** should be combined into one (Example: read-credit-card + get-authorization -> **validate-credit-request**).
6. Apply steps 1-5 **iteratively and repeatedly**.

### 13.4 Class testing

- The **smallest testable unit is the encapsulated class**; class testing is the **equivalent of unit testing** in conventional software.
- A single operation is tested **as part of a class hierarchy** because its context of use may differ subtly.
- **Approach:** test the **methods within the class** and examine the **state behavior** of the class; design **sequences of methods** to exercise the states of a class (not input-process-output); **white-box methods can still be applied**.
- **Class test case design:** each test case is **uniquely identified** and associated with the class; the **purpose** is stated; the testing steps list: (a) specified **states** of the object, (b) **messages and operations** exercised, (c) **exceptions** that may occur, (d) **external conditions** required, (e) supplementary information.

**Challenges of class testing:**

| Challenge | Why it hurts |
|---|---|
| **Encapsulation** | Hard to take a **snapshot** of a class's state without building extra display methods |
| **Inheritance / polymorphism** | Each new context of use (subclass) needs **re-testing**; unaltered subclass methods that use a redefined method also need testing |
| **White-box limits** | Basis path, condition, data flow, and loop tests apply to **individual methods** but miss **interactions between methods** |

### 13.5 Random class testing (4 steps + the account example)

1. **Identify** the methods applicable to a class.
2. **Define constraints** on their use (e.g., the class must always be initialized first).
3. Identify a **minimum test sequence** - the operation sequence defining the minimum life history of the class.
4. Generate a variety of **random (but valid) test sequences** to exercise complex life histories.

**Deck example - account class:** methods open, setup, deposit, withdraw, balance, summarize, close. Constraint: the account must be **opened first and closed on completion**. Minimum sequence: open - setup - deposit - withdraw - close. Random template: open - setup - deposit - * [deposit | withdraw | balance | summarize] - withdraw - close.

### 13.6 Partition class testing (three partitions)

Reduces the number of test cases (similar to equivalence partitioning):

| Partition | Rule | Deck example |
|---|---|---|
| **State-based** | Categorize methods by whether they **change the state** of the class | deposit and withdraw change state; balance does not |
| **Attribute-based** | Categorize operations by the **attributes they use** | balance and creditLimit define partitions |
| **Category-based** | Categorize by **generic function** | initialization (open, setup), computation (deposit, withdraw), queries (balance, summarize), termination (close) |

### 13.7 OO integration, validation, and system testing

- OO has **no hierarchical control structure**, so conventional top-down and bottom-up integration has little meaning. Three incremental strategies:
  - **Thread-based testing:** integrates the classes required to respond to **one input or event**.
  - **Use-based testing:** integrates the classes required by **one use case**.
  - **Cluster testing:** integrates the classes required to demonstrate **one collaboration**.
- **Multiple-class random testing:** for each client class generate random message sequences; for each message determine the **collaborating class** and server method; follow each server method's outgoing messages to the **next level**, incorporating them into the sequence.
- **Behavioural integration testing:** derive tests from the object-behaviour model; visit each state-diagram state **breadth-first**; each test case exercises a **single transition**, and only previously tested transitions are used. (Example: a credit card moves through **undefined, defined, submitted, approved**; the first test must test the transition out of the start state *undefined* only.)
- **Validation testing - "Are we building the right product?":** validation succeeds when software functions as the customer can reasonably expect; focus on **user-visible actions and user-recognizable outputs**; class-connection details disappear. Apply: **use-case scenarios** from the SRS, **black-box testing to create a deficiency list**, and **acceptance tests through alpha (developer's site) and beta (customer's site)** testing.
- **System testing:** software may be part of a larger system - other teams may indulge in **"finger pointing"**. Defence: (1) design error-handling paths that test external information; (2) conduct tests that **simulate bad data**; (3) **record results as evidence**. Types: **Recovery** (recover from faults - how well, how quickly), **Security** (protection from unauthorized access: hackers, disgruntled employees, fraudsters), **Stress** (abnormal load), **Performance** (run-time performance in an integrated system).
- **OO test strategies in one line (deck slide):** testing classes and objects; state-based testing; cluster testing; integration through collaboration patterns - e.g., a **Library Management System** tests the **Book, Member, Transaction** classes individually and in collaboration.

---

## 14. Automated testing, V&V, and the strategic approach

### 14.1 Automated testing (CPPUnit)

- **CPPUnit** (on SourceForge.net) differentiates:
  - **Errors** - unanticipated problems, usually caught by **exceptions**.
  - **Failures** - anticipated problems, checked with **assertions**.
- Basic unit: `CPPUNIT_ASSERT(Bool)` examines an expression.
- CPPUnit provides test classes (e.g., **TestFixture**); the approach is to **inherit** from them and overload particular methods.
- Automated testing = using tools to run repetitive tests, compare actual to expected, and report results - the backbone of **regression testing** and continuous integration.

### 14.2 Types of testing (the deck's family tree)

| Family | Members |
|---|---|
| **Functional testing** | **Smoke** (build works at all), **Sanity** (small fixes did not break neighbours), **Regression** (old features still work after changes) |
| **Non-functional testing** | **Performance, Usability, Compatibility** |
| **Manual testing** | Executed by a human without tools |
| **Automated testing** | Executed by tools/scripts |

### 14.3 Verification and validation (V&V)

V&V are the processes of investigating whether a software system **satisfies specifications and standards** and **fulfills the required purpose**.

| Verification | Validation |
|---|---|
| Checking the software **achieves its goal without bugs**; is the product being developed **right**; fulfills the requirements we have | Checking the product is **up to the mark** and meets high-level requirements; are we developing the **right product**; validation of actual vs expected product |
| **Static testing** | **Dynamic testing** |
| **No execution of code** | **Includes execution of code** |
| Checks **documents, designs, codes, and programs** | Tests and validates the **actual product** |
| Methods: **reviews, walkthroughs, inspections, desk-checking** | Methods: **black-box, white-box, non-functional testing** |
| Ensure software **correctly implements the specific function** | Ensure the built software is **traceable to customer requirements** |

**One-liner (quote in exams):** verification = "are we building the product right"; validation = "are we building the right product."

### 14.4 A strategic approach to software testing

- **Testing is a process, not a phase** - it includes planning, test case design, execution, and result analysis; **continuous testing through development**.
- **Five strategic issues:** (1) **Who** performs testing? (2) **When** to start? (3) **How much** testing is enough? (4) Balancing **budget, time, and quality**; (5) Use of **tools and automation**.
- **Guidelines:** use **formal technical reviews (FTR) as a filter** before testing; develop a **testing plan**; conduct FTRs to assess the **test strategy and test cases themselves**.

**Seven issues for a successful testing strategy (slide 76 - pick any 5):**

1. Specify product requirements in a **quantifiable** manner long before testing (portability, maintainability, usability).
2. State testing **objectives explicitly** (mean time to failure, test coverage).
3. **Understand the users** and develop a profile for each user category (use cases do this).
4. Develop a testing plan that emphasizes **"rapid cycle testing"** - quick feedback from small incremental tests.
5. Build **robust software designed to test itself** (exception handling, automated testing).
6. Conduct **formal technical reviews** of the strategy and test cases - "who watches the watchers."
7. Develop a **continuous improvement** approach to the testing process.

**Seven fundamental testing processes (slide 74):** test planning (scope, objectives, resources, schedule); test design (test cases and scenarios from requirements); test execution (run and record); defect reporting (document and track resolution); test automation (tools for repetitive tasks); continuous integration (integrate testing into development to find issues early); review and feedback (analyze results, improve the process).

**Criteria for completion of testing ("when are we done?"):**

1. Testing is **never done** - the burden simply shifts from you to the customer.
2. Testing is done when you **run out of time or money**.
3. **Statistical model:** assume errors decay **logarithmically** with testing time; measure errors per unit period; fit a logarithmic curve; then claim, e.g., "with 95% confidence the probability of 1000 CPU hours of failure-free operation is at least 0.995."

**Testing analysis and design models (slide 77):** **syntactic correctness** (is UML notation used correctly?); **semantic correctness** (does the model reflect the real-world problem; is UML used as intended?); **consistency** (are different views of the system in agreement?).

**Web application testing techniques (slide 71):** functionality, usability, interface, performance, security testing of applications hosted on the web.

**Real-world scenario examples (slide 79 - use these in test-case answers):**

| Scenario | Behaviour to test |
|---|---|
| Login page | Invalid credentials -> error message; valid credentials -> redirect to dashboard |
| Online shopping | Add item to cart -> cart updates instantly; checkout without address -> prompt to add address |
| Flight booking | Select source and destination -> available flights shown; payment failure -> retry or alternative method |
| Banking app | Transfer funds -> confirmation message and balance update; incorrect IFSC -> validation error |

**Testing summary (slide 78):** testing is integrated with and affects **all stages** of the lifecycle; strategies take a **bottom-up approach** (class -> integration -> validation -> system); techniques are **white-box** (internal details), **black-box** (external behaviour), and **debugging** (a systematic cause-elimination approach is best).

---

## 15. The standard test case table (CO4's artifact)

Every Unit 4 paper asks you to produce test cases in this exact format. The papers list five columns; add **Pass/Fail** as the standard sixth to show the verdict:

| Test Case ID | Description | Input | Expected Output | Actual Output | Pass/Fail |
|---|---|---|---|---|---|
| TC_LOGIN_01 | Valid voter login | Voter ID "VOT2231", password "S@cret123" | Redirect to voting dashboard | Redirected to dashboard | Pass |
| TC_LOGIN_02 | Wrong password | Voter ID "VOT2231", password "wrong123" | Error message "Invalid credentials"; stay on login page | Error shown, no redirect | Pass |
| TC_LOGIN_03 | Empty Voter ID | Voter ID blank, password "S@cret123" | "Please enter Voter ID"; no login | Message shown | Fail |

**Writing rules (earn the marks):**

1. **ID** follows a convention (TC_MODULE_##) so defects can reference it.
2. **Description** states the scenario, not the step ("Valid voter login", not "Click login").
3. **Input** carries the exact data, including invalid and boundary values.
4. **Expected Output** comes from the requirement/specification - written **before** execution.
5. **Actual Output** records what really happened; only filled after execution.
6. **Pass/Fail** compares actual vs expected; a Fail spawns a **defect report** (STLC stage 5).

---

## 16. Master comparison table (the exam gold)

| Technique | Box | Core idea | Typical use / deck example |
|---|---|---|---|
| **Path testing** | White | Cover all entry-to-exit paths of the control flow | Small functions with clear branches |
| **Basis path testing** | White | V(G) = E - N + 2 = P + 1 = regions independent paths | Quantify how many tests a module needs |
| **Condition/branch testing** | White | True and false of every condition; if and else both verified | Decision-heavy code |
| **Statement coverage** | White | Every statement executes at least once | Minimum coverage bar |
| **Loop testing** | White | Simple, nested, concatenated loops; ending conditions and bounds | while/for/do-while code |
| **Data flow testing** | White | def-use-kill chains of variables | Variables used before definition |
| **Equivalence partitioning** | Black | One value per input class of similar outcome | Age/marks/status fields |
| **Boundary Value Analysis** | Black | Test lower and upper limits of a variable | Password/username length, marks 0-100 |
| **Decision table testing** | Black | Input combinations and behavior in a table; 2+ input logic | Gmail account login rules |
| **Error guessing** | Black | Experience-based guessing of problem areas | Divide by zero, null fields, oversized uploads |
| **State transition testing** | Black | Same input, different states, different behavior | Login attempt limits, account locks |
| **All pairs testing** | Black | Pairwise discrete value combinations | Checkbox/radio/listbox/textbox forms |
| **Model-based testing** | Black (derived) | Derive tests from a model of the SUT; 5 steps; model as oracle | Protocol/state-rich systems; automated suites |
| **Verification** | Process (static) | Reviews, walkthroughs, inspections, desk-checking; no code execution | SRS, design, code reviews |
| **Validation** | Process (dynamic) | Execute the product; use cases, alpha, beta | Acceptance before release |

**Mini-comparison - the levels vs the boxes:** unit + integration = white-box territory (developers); system + acceptance = black-box territory (testers, users). Regression, functional, and non-functional testing are black-box families.

---

## 17. Exam pattern and scenario frameworks (from your two past papers)

### 17.1 The observed pattern

- Paper format: **case study up front** (Online Voting System / Scholarship Portal in 2025-26; SmartCampus-car washing / HMS in 2024-25), then per unit **3 sub-questions (a/b/c), 5 marks each, attempt any two** -> 10 of 15 marks per unit; paper total 50 marks; **open book**.
- Unit 4's pattern is **remarkably stable across all four question sets**:
  - **Q(a) = find 5-6 bugs in a short buggy program** (C, C++, or Python - 7-8 bugs planted, you need any 5). BT: Understanding/Evaluating.
  - **Q(b) = design 3-4 test cases for a named module/feature** in the Test Case ID / Description / Input / Expected Output / Actual Output table. BT: Remembering/Analyzing/Evaluating/Create.
  - **Q(c) = one concept question**: BVA importance, automated testing role and challenges, or performance testing need and risks. BT: Remembering/Apply/Evaluating.
- The paper header says "Considering use cases mentioned in Question No 1 and 3" - **anchor your test cases to the case-study system**, not to a generic app.

### 17.2 Actual Unit 4 questions asked (verbatim)

**Odd Sem ESE 2025-26, Set A (Online Voting System):**

- 4(a) "Here's a C program meant to check if a number is prime, but it contains 8 bugs. Find any 5 bugs." (Understanding, CO4, 05)
- 4(b) "Design three test cases for a Login Module of an online voting system. Include: Test Case ID, Description, Input, Expected Output, Actual Output" (Evaluating, CO4, 05)
- 4(c) "Explain the importance of Boundary Value Analysis (BVA) in testing user input fields (e.g., password length, username length). Give two examples." (Remembering, CO4, 05)

**Odd Sem ESE 2025-26, Set B (National-Level Scholarship Portal):**

- 4(a) "This C++ program is meant to count even numbers in an array, but it contains 7 bugs. Identify any 5 bugs." (Understanding, CO4, 05)
- 4(b) "Prepare three test cases for the 'Scholarship Application Submission' of a National-Level Scholarship Portal." (Analyzing, CO4, 05)
- 4(c) "For a National-Level Scholarship Portal accessed by millions of students, discuss the need for Performance Testing. Explain why it is essential and what risks may arise if it is not conducted." (Evaluating, CO4, 05)
- Also in Set B Unit 5 (mapped to CO4): "Design 3 test cases for the following scenario (any one) (1) Online Voter registration. (2) National-Level Scholarship Portal." (Create, CO4, 05)

**Even Sem ESE 2024-25, Set A (SmartCampus / car washing):**

- 4(a) "Here's a program given for table of 7 There are overall 5 bugs in the below code. Find out a minimum of 5 bugs" (Evaluate, CO4, 05)
- 4(b) "Design three test cases for the billing feature of the system. Include details such as test case ID, test description, input data, expected output, and actual result. For any of the two scenario 1. Car washing system 2. University Resource Management" (Remember, CO4, 05)
- 4(c) "What is the role of automated testing in the development of a car washing system? What challenges might arise during its implementation, and how would you address these challenges effectively?" (Apply, CO4, 05)

**Even Sem ESE 2024-25, Set B (Hospital Management System):**

- 4(a) "Python Program to check if a number is a palindrome ... find out 6 errors from the above program" (Evaluate, CO4, 05)
- 4(b) "For the system's billing feature, create minimum four test scenarios. Specify the input data, intended output, actual result, test case ID, and test description. Regarding either of the two situations 1. Student enrolment system 2. Hospital Management System" (Remember, CO4, 05)
- 4(c) "In the development of a student's enrollment system, what is the function of automated testing? In what ways would you effectively resolve the challenges that may arise during its implementation?" (Apply, CO4, 05)

### 17.3 The buggy programs, corrected (all four asked to date)

**Program 1 - 2025-26 Set A 4(a): prime check in C (8 bugs planted, find any 5):**

```c
#include <stdio.h>
int isPrime(int n)
{
    for(int i = 2; i < n/2; i++);
    {
        if(n % i == 0)
            return 1;
    }
    return 0;
}
int main()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", num);
    if(isPrime(num) = 1
        printf("%d is a prime number");
    else
        printf("%d is not a prime number", num);
}
```

| # | Buggy line | Bug | Fix |
|---|---|---|---|
| 1 | `for(int i = 2; i < n/2; i++);` | Stray **semicolon** ends the loop immediately; the braced block runs once with `i` out of scope | Remove the semicolon |
| 2 | `i < n/2` | **Off-by-one bound** - for n = 4, n/2 = 2 and `i < 2` never tests i = 2, so 4 is reported prime | `i <= n/2` (or `i * i <= n`) |
| 3 | `if(n % i == 0) return 1;` | **Inverted logic** - finding a divisor means NOT prime | `return 0;` |
| 4 | `return 0;` after the loop | Loop finished with no divisor = the number IS prime | `return 1;` |
| 5 | `scanf("%d", num);` | **Missing `&`** - passes the value, not the address (undefined behaviour) | `scanf("%d", &num);` |
| 6 | `if(isPrime(num) = 1` | **Assignment `=` instead of comparison `==`** | `if (isPrime(num) == 1)` |
| 7 | same line | **Missing closing parenthesis** on the if | `if (isPrime(num) == 1)` |
| 8 | `printf("%d is a prime number");` | **`%d` has no matching argument** | `printf("%d is a prime number", num);` |

(Bonus to mention: `main` never returns 0.)

**Corrected program 1:**

```c
#include <stdio.h>
int isPrime(int n)
{
    if (n <= 1) return 0;            /* 0 and 1 are not prime */
    for (int i = 2; i <= n/2; i++)   /* no semicolon; <= covers n/2 */
    {
        if (n % i == 0)
            return 0;                /* divisor found -> not prime */
    }
    return 1;                        /* no divisor -> prime */
}
int main()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);               /* & passes the address */
    if (isPrime(num) == 1)           /* == comparison, paren closed */
        printf("%d is a prime number", num);   /* num supplied */
    else
        printf("%d is not a prime number", num);
    return 0;
}
```

**Program 2 - 2024-25 Set A 4(a): table of 7 in C++ (5 bugs):**

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 7;

    cout << Multiplication Table of  << number << ":\n"

    for (int i = 1; i <= 10; i__) {
        cout << number << " x " << i << " = " << number * i << endl
    }

    return 2;
}
```

| # | Buggy line | Bug | Fix |
|---|---|---|---|
| 1 | `cout << Multiplication Table of` | **Missing double quotes** around the string literal | `cout << "Multiplication Table of "` |
| 2 | same statement | **Missing semicolon** at the end of the cout (before `for`) | `<< ":\n";` |
| 3 | `i__` | **Invalid update expression** - not an increment | `i++` |
| 4 | `... << number * i << endl` | **Missing semicolon** after endl inside the loop | `<< endl;` |
| 5 | `return 2;` | Wrong success code from main | `return 0;` |

**Corrected program 2:**

```cpp
#include <iostream>
using namespace std;

int main() {
    int number = 7;

    cout << "Multiplication Table of " << number << ":\n";

    for (int i = 1; i <= 10; i++) {
        cout << number << " x " << i << " = " << number * i << endl;
    }

    return 0;
}
```

**Program 3 - 2025-26 Set B 4(a): count even numbers in C++ (7 bugs, find any 5):**

```cpp
#include <iostream>
using namespace std;
int countEven(int arr[], int n)
{
    int cnt;
    for(int i = 0; i <= n; i++)
        if(arr[i] % 2 = 0)
            cnt++;
    return count;
}
int main()
{
    int arr[5] = {2, 7, 4, 9, 6};
    int result = CountEven(arr);
    cout << "Even numbers: " << result << endl;
}
```

| # | Buggy line | Bug | Fix |
|---|---|---|---|
| 1 | `int cnt;` | Counter **uninitialized** | `int cnt = 0;` |
| 2 | `for(int i = 0; i <= n; i++)` | **Out-of-bounds** - `i <= n` reads arr[n] on an n-element array | `i < n` |
| 3 | `if(arr[i] % 2 = 0)` | **Assignment `=` instead of comparison `==`** | `if(arr[i] % 2 == 0)` |
| 4 | `return count;` | **Undefined name** - the variable is `cnt` | `return cnt;` |
| 5 | `CountEven(arr)` | **Case mismatch** with `countEven` | `countEven(arr, 5)` |
| 6 | `CountEven(arr)` | **Missing second argument** (array size) | `countEven(arr, 5)` |
| 7 | end of main | No `return 0;` | add `return 0;` |

**Program 4 - 2024-25 Set B 4(a): palindrome in Python (6 errors):**

```python
def is_palindrome(n):
    reverse = 0
    temp = n
    while temp > 0
        digit = temp % 10
        reverse = reverse * 10 + digit
        temp = temp // 10
    if n = reverse:
        return True
    else:
        return Flase
# Input from user
number = input("Enter a number: ")
if is_palindrome(number):
    print(f"{number} is a palindrome")
else
    print(f"{number} is not a palindrome")
```

| # | Buggy line | Error | Fix |
|---|---|---|---|
| 1 | `while temp > 0` | **Missing colon** | `while temp > 0:` |
| 2 | `if n = reverse:` | **Assignment instead of comparison** | `if n == reverse:` |
| 3 | `return Flase` | **Misspelled boolean** | `return False` |
| 4 | `number = input(...)` | **`input()` returns a string** - arithmetic then crashes | `number = int(input("Enter a number: "))` |
| 5 | `else` | **Missing colon** | `else:` |
| 6 | whole function | Consequence bugs: with a string `n`, `temp > 0` and `%`/`//` fail at runtime; also no guard for negative `n` | Convert input to int (fix 4); optionally `if n < 0: return False` |

### 17.4 Answer frameworks

**Framework A - bug-finding questions (5 marks, the scan checklist):**

```text
Scan the program line by line, in this order (syntax bugs are free
marks, logic bugs follow):

1. Statement endings  : every C/C++ statement ends with ; ; check
                        inside loops and after cout/printf lines.
2. Brackets and quotes: every { has a }, every ( has a ), every string
                        literal is inside double quotes.
3. scanf/printf/cout  : scanf needs & before the variable; every format
                        specifier (%d, %s, %f) needs a matching argument
                        in order; cout << direction; main returns 0.
4. = vs ==            : scan EVERY if(...) and while(...) for a lone =
                        (assignment) where == (comparison) is intended.
5. Loop bounds        : i < n vs i <= n for size-n arrays; update
                        expression (i++ not i__); stray semicolon after
                        for(...) making an empty loop body.
6. Logic and names    : do return values match intent (divisor found ->
                        not prime)? uninitialized counters? names that
                        do not exist (count vs cnt, case mismatches)?
7. Python extras      : colon : after def/if/while/else; True/False
                        spelling; input() returns a string - use int().

Present the answer as a numbered table: line -> bug -> fix. The paper
plants 7-8 bugs and asks for 5-6, so list the ones you are SURE of first.
```

**Framework B - "design 3 test cases" (5 marks, exact table):**

```text
1. Name the feature and the system (e.g., "Login Module of the Online
   Voting System") - the paper anchors to the case study.
2. Pick 3 cases that cover: one VALID flow, one INVALID flow, one
   EDGE case (empty input, boundary value, or business rule such as
   one-vote-per-student).
3. Draw the 5-column table exactly as the paper lists it; add
   Pass/Fail as a 6th column if space allows.

| Test Case ID | Description            | Input                    | Expected Output                | Actual Output        |
|--------------|------------------------|--------------------------|--------------------------------|----------------------|
| TC_LOGIN_01  | Valid voter login      | VOT2231 / S@cret123      | Redirect to voting dashboard   | Dashboard shown      |
| TC_LOGIN_02  | Wrong password         | VOT2231 / wrong123       | "Invalid credentials" message  | Message shown        |
| TC_LOGIN_03  | Already-voted voter    | VOT1001 (voted earlier)  | "You have already voted"       | Message shown        |

4. One closing line: "TC_LOGIN_03 implements the one-vote-per-student
   requirement; a Fail here raises a defect report (STLC stage 5)."
```

**Framework C - BVA importance answer (5 marks):**

```text
1. Define (deck): BVA tests the boundary values - the upper and lower
   limits of a variable - and checks whether the software produces the
   correct output at those limits. It is a black-box technique.
2. Why boundaries: errors cluster at the edges of ranges (defect
   clustering, Pareto 80-20); typical coding slips are > instead of
   >=, off-by-one loop bounds, and mis-sized buffers.
3. Example 1 - password length 8 to 16: test 7 (reject), 8 (accept),
   9 (accept), 15 (accept), 16 (accept), 17 (reject). A 7/8 or 16/17
   mix-up is caught immediately.
4. Example 2 - username length 5 to 20: test 4, 5, 6, 19, 20, 21 -
   the one-off errors at both ends surface with six tests.
5. Close: BVA gives the highest defect yield per test - 6 boundary
   values find bugs that hundreds of mid-range inputs never reach.
```

**Framework D - automated testing role + challenges (5 marks):**

```text
Role (any 4):
- Repeats regression tests after every build/sprint (the SmartCampus
  case study itself demands testing after every sprint).
- Runs smoke tests on each new build; data-driven tests over many
  input combinations (billing calculations, rate tables).
- Supports continuous integration - issues found early (deck's
  fundamental process list).
- Uses assertions: CPPUNIT_ASSERT checks an expression; anticipated
  problems surface as FAILURES, unanticipated as ERRORS.
- Cuts manual effort and human error on repetitive flows.

Challenges + remedies (3 pairs):
- Setup cost and tool selection -> open-source tools (Selenium,
  JUnit/CPPUnit); automate only stable, repetitive flows first.
- Skill set -> train testers; start small, grow the suite.
- Maintenance when the UI changes -> modular scripts and stable
  locators; schedule suite upkeep.
- Not everything automates (usability, exploratory) -> keep manual
  testing for those; automated pass != bug-free (principle 1:
  testing shows the presence of defects).
```

**Framework E - performance testing need + risks (5 marks, NLSP style):**

```text
1. Define (deck): performance testing measures application performance
   under different workloads; includes load, stress, spike, and
   endurance testing.
2. Why essential for NLSP (millions of students): deadline-day
   submission storms and result-day spikes; verifies scalability,
   response time, and stability at peak load.
3. Risks if skipped: crashes and timeouts at peak, lost applications,
   data corruption, reputation damage, SLA violations, and costly
   emergency scaling later.
4. Close: link to cloud testing checks (load balancing, auto-scaling)
   and give a number ("simulate 50,000 concurrent submissions for
   30 minutes").
```

---

## 18. Common exam mistakes

1. Claiming testing **proves software is error-free** - Principle 1: testing shows the **presence** of defects, never their absence.
2. Mixing **defect clustering** (most defects in few modules) with the **pesticide paradox** (same tests stop finding new bugs) - they are different principles.
3. Writing "80-20 rule" without naming **Pareto's Principle**, or reversing it: 80% of defects come from **20% of code**.
4. **Absence of errors fallacy** is not "no bugs exist" - it is "bug-free software can still **fail the user** if it is unusable or misses requirements."
5. Confusing **STLC stages** (requirement analysis -> planning -> case development -> environment setup -> execution -> closure) with the **four phases** (unit -> integration -> system -> acceptance).
6. Saying white-box is done by testers at system level - white-box is done by **developers at unit/integration level**; black-box is testers at **system/acceptance** level.
7. Forgetting white-box aliases (clear/open/transparent/code-based/glass box) or black-box aliases (behavioral/functional/closed box) - they are easy direct marks.
8. In the BB vs WB table, swapping the examples: Google keyword **search = black-box**; giving input to **verify loops = white-box**.
9. Defining BVA as "testing only the minimum and maximum" - BVA tests the **limits AND the neighbours just inside and outside** (7, 8, ..., 16, 17).
10. Equivalence partitioning: testing **every** value - the whole point is to test **one value per class**.
11. Cyclomatic complexity: quoting only one formula - show **V(G) = E - N + 2 = P + 1 = regions**, then **list the independent paths**; the number alone earns little.
12. In the bug-finding answer, writing descriptions without the **exact line and the fix** - the correction table (line -> bug -> fix) is what scores.
13. Missing the classic planted bugs: `scanf` without `&`, `=` vs `==`, stray semicolon after `for(...)`, `i <= n` on an n-element array, missing string quotes, `return 2` in main, Python `Flase` and missing colons.
14. Test case tables with vague inputs ("some password") - write **exact data** ("VOT2231 / wrong123") and an **expected output traceable to the requirement**.
15. Filling in **Actual Output before execution** in a written answer - actual output is recorded after running; for a design question, write "as expected" or leave the execution pending and state the verdict rule.
16. Saying **verification runs the code** - verification is **static** (reviews, walkthroughs, inspections, desk-checking); validation is **dynamic**.
17. Mixing the V&V one-liners: verification = "building the product **right**"; validation = "building the **right** product."
18. In OO testing, saying top-down/bottom-up integration applies - OO uses **thread-based, use-based, and cluster** integration instead.
19. Automated testing answers that list only benefits - the paper explicitly asks for **challenges and remedies** (Framework D).
20. Claiming MBT "catches all bugs" - the deck itself lists that as a wrong expectation; better metrics are **spec coverage and code coverage**, not bug counts.

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Software testing | Check the product matches expected requirements and is defect free; find errors, gaps, missing requirements |
| Quality attributes tested | Reliability, scalability, portability, re-usability, usability |
| Principle 1 | Testing shows presence of defects - never 100% error-free |
| Principle 2 | Exhaustive testing impossible - risk analysis + priorities |
| Principle 3 | Early testing - cheaper fixes, tester involvement from requirements |
| Principle 4 | Defect clustering - Pareto 80-20: 80% of defects in 20% of code |
| Principle 5 | Pesticide paradox - repeated same tests stop finding new bugs |
| Principle 6 | Context-dependent - banking vs e-commerce need different tests |
| Principle 7 | Absence of errors fallacy - bug-free but unusable is still failure |
| STLC | Requirement analysis, planning, case development, environment setup, execution, closure |
| Unit testing | Individual modules/functions, by developers |
| Integration testing | Interfaces between integrated modules |
| System testing | Complete application vs functional + non-functional requirements |
| Acceptance testing | By customers/end users before release |
| White-box | Tests internal code structure; clear/open/transparent/glass-box; developer's job |
| Black-box | Tests functionality without internal knowledge; behavioral/functional/closed-box; tester's job |
| Path testing | All entry-to-exit paths of the control flow |
| Basis path testing | Flow graph + V(G) = E - N + 2 = P + 1 = regions independent paths |
| Cyclomatic complexity | Metric giving the number of independent paths |
| Condition testing | Both true/false of every condition; if and else verified |
| Data flow testing | def-use-kill chains of variables |
| Loop testing | Simple/nested/concatenated loops; ending conditions and bounds |
| Statement coverage | Every statement executes at least once |
| Equivalence partitioning | One representative value per input class |
| Boundary Value Analysis | Test the lower and upper limits (and their neighbours) |
| Decision table testing | Input combinations + behavior in a table; 2+ input logic |
| Error guessing | Experience-based guessing: divide by zero, nulls, oversized uploads |
| State transition testing | Same input, different states; attempt-limit apps |
| All pairs testing | Pairwise discrete combinations; checkbox/radio/listbox forms |
| Model-based testing | Black-box process deriving executable tests from a model of the SUT |
| MBT five steps | Model SUT -> generate abstract tests -> concretize -> execute + verdicts -> analyze |
| Thread/use/cluster integration | OO strategies: one event / one use case / one collaboration |
| Class testing | OO unit testing - encapsulated class, method sequences exercise states |
| Partition class testing | State-based, attribute-based, category-based partitions |
| Random class testing | Constraints + minimum life history + random valid sequences |
| Alpha / beta testing | Acceptance at developer's site / customer's site |
| Recovery/security/stress/performance | System testing types (plus finger-pointing defence) |
| CPPUnit | Automated C++ test framework; errors = exceptions, failures = assertions |
| Smoke / sanity / regression | Build works / small fix safe / old features still work |
| Verification | Static: reviews, walkthroughs, inspections, desk-checking; no execution |
| Validation | Dynamic: execute the product; use cases, black-box, alpha/beta |
| Completion criteria | Never done; out of time/money; statistical logarithmic decay model |
| BVA example | Password 8-16: test 7, 8, 9, 15, 16, 17 |

### 19.2 Mnemonics

- Seven principles: **"Please Eat Every Donut, Pizza, Cake, Apples"** = Presence, Exhaustive, Early, Defect clustering, Pesticide, Context, Absence-of-errors.
- STLC stages: **"Real Programmers Create Excellent, Error-free Code"** = Requirement analysis, Planning, Case development, Environment setup, Execution, Closure.
- Four phases: **"Units In Systems Accepted"** = Unit, Integration, System, Acceptance.
- White-box techniques: **"Please Look Before Sleeping"** = Path, Loop, Branch, Statement.
- Black-box techniques: **"Every Big Decision Eventually Sticks Around"** = Equivalence, Boundary, Decision table, Error guessing, State transition, All pairs.
- MBT steps: **"Many Geeks Create Excellent Apps"** = Model, Generate, Concretize, Execute, Analyze.
- OO integration: **"Threads Use Clusters."**
- System testing types: **"Really Stressed Systems Perform"** = Recovery, Security, Stress, Performance.
- V&V: **Verification vs the spec; Validation vs the customer.**

### 19.3 Quick reference

```text
Testing   : match expected requirements | defect free | every SDLC phase
Doers     : tester, developer, PM, end user
Principles: presence | not exhaustive | early | clustering 80-20
            | pesticide | context-dependent | absence fallacy
STLC      : Req analysis > Planning > Case dev > Env setup > Exec > Closure
Phases    : Unit > Integration > System > Acceptance
White-box : path | loop | branch/condition | statement | basis path
Basis path: V(G) = E - N + 2 = P + 1 = regions -> independent paths
Ctrl-struct: condition (T/F) | data flow (def-use) | loop (simple/nested)
Black-box : EP (1 per class) | BVA (limits +/- 1) | decision table
            | error guessing | state transition | all pairs
Tools     : WB: EclEmma, NUnit, PyUnit, HTMLUnit, CppUnit
            | BB: QTP, Selenium, LoadRunner, JMeter
Specialized: embedded | real-time | mobile | web | cloud | distributed
            | network | database | security | performance (load/stress/
            spike/endurance)
MBT       : model SUT > abstract tests > concretize > execute > analyze
            | oracle (Beizer) | obstacles: skill, comfort, expectations
OO testing: review OOA/OOD (CRC 6 steps) | class = unit | thread/use/
            cluster integration | validation (alpha/beta) | system
V&V       : verification = static, no execution, reviews
            | validation = dynamic, executes, right product?
Automated : CPPUNIT_ASSERT | errors = exceptions | failures = assertions
Test case : ID | Description | Input | Expected | Actual | Pass/Fail
Bug scan  : ; {} "" & %d args | = vs == | i<n vs i<=n | i++ | return 0
Exam      : any 2 of 3 sub-questions x 5M per unit | bug program +
            3 test cases + concept | open book | case-study anchored
```

---

## 20. Practice questions

### 20.1 MCQs

1. Software testing checks whether the actual product matches:
   - A) The developer's code style
   - B) Expected requirements and ensures the product is defect free
   - C) The project budget
   - D) The compiler version

2. Which is NOT an attribute listed for testing correctness?
   - A) Reliability
   - B) Scalability
   - C) Portability
   - D) Profitability

3. "80% of defects are caused by 20% of code" is the basis of which principle?
   - A) Pesticide paradox
   - B) Defect clustering
   - C) Early testing
   - D) Context independence

4. The pesticide paradox says:
   - A) Bugs multiply like pests
   - B) The same repeated test cases stop finding new bugs
   - C) Testing should be done only once
   - D) Defects cluster in pesticides

5. Absence of errors fallacy means:
   - A) Software with no bugs is always a success
   - B) Fixing all bugs does not help if the system is unusable or misses user needs
   - C) Errors cannot be absent
   - D) Testing cannot find errors

6. Which STLC stage comes immediately after Test Case Development?
   - A) Test Planning
   - B) Test Environment Setup
   - C) Test Execution
   - D) Test Cycle Closure

7. In STLC, preparing the test summary report belongs to:
   - A) Requirement Analysis
   - B) Test Execution
   - C) Test Cycle Closure
   - D) Test Planning

8. Which phase of testing is conducted by customers or end users?
   - A) Unit testing
   - B) Integration testing
   - C) System testing
   - D) Acceptance testing

9. White-box testing is also called:
   - A) Behavioral testing
   - B) Closed box testing
   - C) Glass box testing
   - D) Functional testing

10. Which tool is a white-box testing tool?
    - A) QTP
    - B) Selenium
    - C) EclEmma
    - D) LoadRunner

11. Statement coverage ensures:
    - A) Every branch is taken both ways
    - B) Each statement of the code executes at least once
    - C) All loops run maximum times
    - D) All paths from entry to exit are covered

12. For a valid age range 18-60, equivalence partitioning uses:
    - A) Every value from 18 to 60
    - B) One value from the valid class and one from each invalid class
    - C) Only 18 and 60
    - D) Only 39

13. BVA for password length 8-16 should test at least:
    - A) 10 only
    - B) 7, 8, 9, 15, 16, 17
    - C) 1 to 20 every value
    - D) 0 and 100

14. Divide-by-zero, null values in text fields, and oversized file uploads are examples of:
    - A) Decision table testing
    - B) State transition testing
    - C) Error guessing
    - D) All pairs testing

15. State transition testing suits applications that:
    - A) Have no states
    - B) Give a specific number of attempts to access the application
    - C) Only use checkboxes
    - D) Never reject input

16. Black-box testing is done mainly at:
    - A) Unit and integration levels
    - B) System and acceptance levels
    - C) Only the coding phase
    - D) The requirements phase

17. The five steps of model-based testing end with:
    - A) Model the SUT
    - B) Generate abstract tests
    - C) Execute tests and assign verdicts
    - D) Analyze the test results

18. In OO integration, cluster testing integrates classes required to demonstrate:
    - A) One input event
    - B) One use case
    - C) One collaboration
    - D) One state machine

19. Verification differs from validation because verification:
    - A) Executes the code
    - B) Is static testing including reviews, walkthroughs, and inspections
    - C) Is done only by customers
    - D) Uses only black-box methods

20. In CPPUnit, failures are:
    - A) Unanticipated problems caught by exceptions
    - B) Anticipated problems checked for with assertions
    - C) Compiler errors
    - D) Always ignored

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Testing matches product vs expected requirements; ensures defect free |
| 2 | D | Deck attributes: reliability, scalability, portability, re-usability, usability |
| 3 | B | Defect clustering = Pareto 80-20 |
| 4 | B | Same tests repeated lose the power to find new bugs |
| 5 | B | Bug-free but unusable software still fails the client |
| 6 | B | Order: planning, case development, environment setup, execution, closure |
| 7 | C | Closure evaluates results, writes summary report, lessons learned |
| 8 | D | Acceptance testing is by customers/end users before release |
| 9 | C | White-box aliases: clear, open, transparent, code-based, glass box |
| 10 | C | EclEmma is white-box; QTP/Selenium/LoadRunner are black-box tools |
| 11 | B | Statement coverage = every statement at least once |
| 12 | B | One representative value per equivalence class |
| 13 | B | Boundaries and their neighbours just inside and outside |
| 14 | C | Error guessing = experience-based problem areas |
| 15 | B | Limited attempts (login lockouts) is the deck's state-transition case |
| 16 | B | Black-box lives at system and acceptance levels |
| 17 | D | Step 5 is analyze the test results |
| 18 | C | Thread = event, use = use case, cluster = collaboration |
| 19 | B | Verification is static; validation is dynamic |
| 20 | B | Failures = anticipated, assertions; errors = unanticipated, exceptions |

---

### 20.2 Short-answer questions

**Q1. Define software testing and explain why it is mandatory.**

**Answer:** Software testing is a method to check whether the actual software product matches expected requirements and to ensure it is defect free; its purpose is to identify errors, gaps, or missing requirements against actual requirements, judging correctness through reliability, scalability, portability, re-usability, and usability. It is mandatory because software failing in the field due to lack of testing is a dangerous situation - without testing, software cannot be deployed to the end user. It happens at every SDLC phase, performed by testers, developers, project managers, and end users.

---

**Q2. State any four principles of software testing with one line each.**

**Answer:** (1) Testing shows the presence of defects - testing finds defects but never proves the product 100% error-free; (2) exhaustive testing is impossible - use risk analysis and prioritization instead of testing everything; (3) early testing - errors found early are easier and cheaper to fix than errors that force whole-system rework; (4) defect clustering - Pareto 80-20, a small number of modules hold most defects, so focus effort there.

---

**Q3. Explain defect clustering and the pesticide paradox.**

**Answer:** Defect clustering: a small number of modules contain most of the defects detected - Pareto's 80-20 rule says 80% of defects come from 20% of code - so testers concentrate there, while staying careful not to miss bugs elsewhere. Pesticide paradox: if the same set of test cases is used again and again, they stop finding new bugs - new and different tests must be written for different parts of the software to keep finding defects.

---

**Q4. List the six STLC stages with one key activity each.**

**Answer:** (1) Requirement analysis - identify testable requirements; (2) test planning - prepare the test plan, estimate effort, cost, schedule, resources; (3) test case development - design test cases and prepare test data; (4) test environment setup - configure hardware and software for testing; (5) test execution - execute test cases, report and track defects; (6) test cycle closure - evaluate results, prepare the test summary report, document lessons learned.

---

**Q5. Differentiate verification and validation.**

**Answer:** Verification checks that software achieves its goal without bugs - "is the product being developed right" - it is **static testing** with no code execution, covering documents, designs, code, and programs via reviews, walkthroughs, inspections, and desk-checking. Validation checks the product is up to the mark and meets high-level requirements - "are we developing the right product" - it is **dynamic testing** that executes the code, using black-box, white-box, and non-functional methods on the actual product.

---

**Q6. What is model-based testing? State its five steps.**

**Answer:** MBT is a black-box testing process for deriving test cases from a model describing functional aspects of the system under test, then executing those tests; the model is a partial description of the system, abstract tests derive from it and are concretized into executable tests run against the SUT. Five steps: (1) model the SUT; (2) generate abstract tests from the model; (3) concretize them to executable tests; (4) execute on the SUT and assign verdicts; (5) analyze the results.

---

**Q7. Distinguish equivalence partitioning from boundary value analysis with an example.**

**Answer:** EP divides inputs into classes with similar outcomes and tests **one value per class** - for marks 0-100 (valid), classes are: below 0, 0-100, above 100; test -5, 50, 150. BVA tests the **limits and their neighbours** - for the same field test -1, 0, 1, 99, 100, 101. EP cuts the number of tests; BVA targets the edges where defects actually cluster (off-by-one and `>` vs `>=` slips).

---

**Q8. What are alpha and beta testing, and in which OO activity do they appear?**

**Answer:** They are acceptance tests inside OO validation testing: **alpha** testing is conducted at the **developer's site** by a friendly audience before release; **beta** testing is conducted at the **customer's site** with actual customers, who report defects that feed the deficiency list. Validation testing asks "are we building the right product" and focuses on user-visible actions and user-recognizable outputs, driven by use-case scenarios and black-box testing.

---

### 20.3 Long-answer questions

**Q1. Explain the seven principles of software testing with an example for each.**

**Answer:** All seven with one example each: presence of defects (a passed suite still hides bugs - ship with monitoring); exhaustive testing impossible (an input field of 10 characters has 2^80 strings - prioritize by risk); early testing (a wrong requirement caught in analysis costs a document fix, caught after release a full rebuild); defect clustering (payment module holds 80% of defects -> test it hardest); pesticide paradox (rotate and add test cases each release); context-dependent (a banking app needs security tests an e-commerce catalogue does not); absence of errors fallacy (a bug-free app nobody can use is still a failure) - Section 2.

---

**Q2. Explain the STLC and the four phases of testing, and how they relate.**

**Answer:** STLC six stages with activities (Section 3 table); the four phases unit -> integration -> system -> acceptance with who performs each (Section 4 table); relate: STLC is the management cycle that runs continuously, while the phases are levels of the product the cycle feeds - test planning and case development prepare for unit/integration/system rounds, execution reports defects, closure summarizes; white-box dominates the lower levels, black-box the higher ones.

---

**Q3. Explain white-box techniques and basis path testing with a worked cyclomatic complexity example.**

**Answer:** Path, loop, branch/condition, and statement coverage (Section 6.3); then basis path: draw the flow graph for the classify() example, compute V(G) = E - N + 2 = 7 - 6 + 2 = 3, confirm P + 1 = 3 and regions = 3, and list the three independent paths with their inputs (Section 7.1) - close with the deck's "what you verify" checklist (Section 6.2).

---

**Q4. Explain control structure testing: condition, data flow, and loop testing.**

**Answer:** Condition testing - every decision taken both true and false, compound conditions component-wise; data flow testing - def-use-kill chains, catch use-before-definition and dead variables; loop testing - simple loops (skip, 1, 2, m, n-1, n passes), nested (innermost first), concatenated (independent vs nested), unstructured (redesign) - Section 8, anchored to the deck's loop-testing bullet (Section 6.3, row 2).

---

**Q5. Explain the six black-box techniques with examples, and when each fits.**

**Answer:** Equivalence partitioning (age classes), BVA (password 8-16 -> 7, 8, 9, 15, 16, 17), decision table (Gmail login combinations), error guessing (divide by zero, nulls, submit-empty, upload-size), state transition (attempt-limited login lockout), all pairs (checkbox/radio/listbox/textbox combinations) - definition + example + fit for each (Section 9.2), plus advantages/disadvantages (Section 9.3).

---

**Q6. Compare black-box and white-box testing using the deck's 12 points.**

**Answer:** Reproduce the 12-row comparison (Section 10): knowledge of internals, aliases, programming knowledge, levels (system/acceptance vs unit/integration), performers, time, base (external expectations vs code), objectives (customer needs vs code quality), defect timing and technique families, trial-and-error vs internal boundaries, and the Google-search vs verify-loops examples.

---

**Q7. Explain testing for specialized environments with any five types, their objectives, and advantages/disadvantages.**

**Answer:** Define the term (Section 11); pick five of the ten (embedded, real-time, mobile, web, cloud, distributed, network, database, security, performance) with checks and examples; the six objectives; advantages (reliability, compatibility, security, fewer deployment failures) and disadvantages (specialized tools, cost, simulation complexity, skilled testers, environment maintenance).

---

**Q8. Explain the OO testing strategy: class testing, OO integration, validation, and system testing.**

**Answer:** Broader view (review OOA/OOD - reuse does NOT cut testing); class testing = OO unit testing, method sequences exercising states, test case design lists, challenges (encapsulation, inheritance/polymorphism, white-box method limits); random and partition class testing with the account-class example; integration via thread/use/cluster plus random multiple-class and behavioural (breadth-first state transitions, credit-card example); validation ("right product?", use cases, black-box deficiency list, alpha/beta); system testing (finger-pointing defence + recovery/security/stress/performance) - Section 13.

---

**Q9. (Past-paper style) You must deliver 3 test cases for the billing feature of a car washing system, and explain the role of automated testing with its challenges.**

**Answer:** Use Framework B for the table (TC_BILL_01 valid wash + GST invoice; TC_BILL_02 coupon discount; TC_BILL_03 empty cart error) with exact IDs, inputs, expected/actual; then Framework D for automated testing: regression after every sprint (the case study demands it), smoke tests per build, data-driven billing checks, CPPUnit-style assertions; challenges - setup cost, skills, maintenance, non-automatable areas - each with a remedy; close with principle 1 (automated pass does not prove bug-free) - Section 17.4.

---

## 21. Glossary

| Term | Meaning |
|---|---|
| Software testing | Process of checking the product against expected requirements to find errors, gaps, and missing requirements |
| Defect clustering | Pareto 80-20: most defects sit in a small number of modules |
| Pesticide paradox | Repeated identical test cases stop finding new bugs - write new tests |
| Absence of errors fallacy | A bug-free but unusable system still fails the user |
| STLC | Software Testing Life Cycle: requirement analysis -> planning -> case development -> environment setup -> execution -> closure |
| Test plan | Document defining scope, schedule, resources, and effort for testing |
| Test case | Specified ID, description, input, expected output, actual output (and verdict) for one testable scenario |
| Test data | Concrete input values prepared to execute test cases |
| Test summary report | Test-cycle-closure record of results and lessons learned |
| Unit testing | Testing individual modules/functions, by developers |
| Integration testing | Testing interfaces and interactions between integrated modules |
| System testing | Testing the complete integrated application against functional and non-functional requirements |
| Acceptance testing | Customer/end-user testing that the business requirements are satisfied before release |
| White-box testing | Code-structure-aware testing (clear/open/transparent/code-based/glass box) |
| Black-box testing | Functionality testing without internal knowledge (behavioral/functional/closed box) |
| Basis path testing | Flow-graph method deriving V(G) independent paths through the code |
| Cyclomatic complexity V(G) | E - N + 2 = P + 1 = number of regions = number of independent paths |
| Independent path | Path adding at least one new edge/condition to the path set |
| Condition testing | Exercising every decision for true and false (if and else) |
| Data flow testing | Testing def-use-kill chains of variables |
| Loop testing | Testing simple, nested, concatenated loops and their bounds |
| Equivalence partitioning | One representative input value per class of similar outcome |
| Boundary Value Analysis | Testing the lower/upper limits of a variable and their neighbours |
| Decision table testing | Tabulating input combinations and expected system behavior |
| Error guessing | Experience-driven testing of likely problem areas |
| State transition testing | Testing behavior changes as the same function moves between states |
| All pairs testing | Pairwise coverage of discrete value combinations |
| Model-based testing | Deriving and executing tests from a model of the SUT (black-box process) |
| SUT | System Under Test |
| Oracle | The reference (here, the model) that decides whether actual output is correct |
| Thread/use/cluster testing | OO integration strategies: one event / one use case / one collaboration |
| CRC model | Class-Responsibility-Collaborator index cards used to test the class model |
| Class testing | OO equivalent of unit testing on the encapsulated class |
| Partition class testing | State-, attribute-, or category-based splitting of class methods into test groups |
| Minimum test sequence | Shortest valid operation sequence defining a class's life history |
| Alpha / beta testing | Acceptance testing at the developer's site / customer's site |
| Recovery testing | How well and quickly the system recovers from faults |
| Stress testing | Placing abnormal load on the system |
| Smoke / sanity testing | Quick build-works check / focused check after small changes |
| Regression testing | Re-running tests to confirm old features still work after changes |
| Verification | Static testing: reviews, walkthroughs, inspections, desk-checking |
| Validation | Dynamic testing: executing the product against customer expectations |
| CPPUnit | C++ automated testing framework on SourceForge.net |
| CPPUNIT_ASSERT(Bool) | CPPUnit macro examining an expression; failure = anticipated failure |
| TestFixture | CPPUnit base class to inherit and overload for a test suite |
| Continuous integration | Integrating testing into development to catch issues early |
| Debugging | Systematic cause-elimination of a detected failure |

---

## 22. Unit 4 checklist

- [ ] Define testing (match vs expected requirements; defect free) and list who performs it.
- [ ] Recite all seven principles in order with one example each (mnemonic: Please Eat Every Donut, Pizza, Cake, Apples).
- [ ] Write the six STLC stages with their activities in order.
- [ ] List the four phases (unit, integration, system, acceptance) with who performs each.
- [ ] White-box: aliases, tools, the "what you verify" checklist, 4 techniques, advantages/disadvantages.
- [ ] Compute V(G) three ways on a flow graph and list independent paths (classify() example).
- [ ] Explain condition, data flow, and loop testing (simple/nested/concatenated strategy).
- [ ] Black-box: aliases, tools, and all six techniques with the deck's examples.
- [ ] BVA: define, justify (edge clustering), and give the password 8-16 and username 5-20 examples.
- [ ] Reproduce the 12-point black-box vs white-box comparison.
- [ ] List the ten specialized-environment types with one example each + objectives + advantages/disadvantages.
- [ ] MBT: definition, model-abstract-executable relationship, five steps, Beizer oracle quote, benefits, obstacles.
- [ ] OO: broader view, three programming differences, CRC 6 steps, class testing + challenges, random + partition class testing, thread/use/cluster integration, behavioural breadth-first transitions, validation (alpha/beta), system testing types + finger-pointing defence.
- [ ] CPPUnit: errors vs failures, CPPUNIT_ASSERT, TestFixture; smoke/sanity/regression vs non-functional.
- [ ] Verification vs validation: static/dynamic, methods, the two one-liners.
- [ ] Strategic approach: 5 strategic issues, 7 success guidelines, 7 fundamental processes, completion criteria (never done / time-money / statistical model).
- [ ] Web app testing techniques (functionality, usability, interface, performance, security) + the four real-world scenario pairs.
- [ ] Write a test case table from memory: ID, Description, Input, Expected, Actual (+ Pass/Fail) - practise login, billing, and scholarship variants.
- [ ] Re-solve all four buggy programs (prime C, table-of-7 C++, countEven C++, palindrome Python) using Framework A's scan order.
- [ ] Fill the master comparison table (Section 16) from memory.

---

**Next chapter when you are ready:** Unit 5 - Introduction to Project Planning and Management. Say "unit 5".
