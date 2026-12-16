# Unit 1: Introduction to Database Management Systems

**Course:** 23CSE2022 - Database Management System  
**Unit:** I - Introduction to Database Management Systems (9 hours) | **CO1: Explain the purpose of a database system, its three-level architecture and data independence, classify DBMS languages, and model data with the ER and relational models (derived - the deck has no CO slide, so this line is built from the Unit I syllabus slide)**  
**Prepared from:** `UNIT I-INTRODUCTION TO DATABASE MANAGEMENT SYSTEMS (1).pptx.pdf` (55 slides) - MIT School of Computing. (Deck dated AY 2024-25, reused for AY 2026-27.)

---

## 0. How to use these notes

1. Sections 1-3 are the **orientation** (what a database and DBMS are, where databases run, and the eight file-processing problems) - the file-problems table is the unit's most quoted list.
2. Sections 4-9 are the **theory core** (view of data, data independence, languages, architectures, functional components, three-level architecture).
3. Sections 10-15 are the **modelling and SQL block** (data models, ER model, relational model, ER-to-table conversion, command sets, SQL data types) - diagram and conversion questions live here.
4. Section 16 is the **master comparison table** and Section 17 holds the **exam scenario frameworks**. There are no past papers for this course, so practise the frameworks against the deck's examination scheme (Continuous Assessment 50 marks + End-Semester Examination 50 marks, per slide 2).
5. Revise with Sections 18-19 and practise with Section 20.

---

## 1. Introduction: database, data hierarchy, and the DBMS

### 1.1 What a database is

- A **database** is a collection of related data that is stored in a central location or in multiple locations.
- Equivalently: a database is a **structured collection of data**.

### 1.2 Data hierarchy

**Data hierarchy** = the structure and organization of data involving **fields, records, and files** (a field sits in a record, records make up files).

### 1.3 What a DBMS is

- A **Database Management System (DBMS)** is software for **creating, storing, maintaining, and accessing** database files.
- It makes using databases **more efficient**.

### 1.4 Interaction between the user, DBMS, and database

The deck shows the three-way interaction (slide 9): the user issues requests to the DBMS, the DBMS reads or updates the database on the user's behalf, and results flow back through the DBMS.

```text
USER  ---> request ---> DBMS ---> read/write ---> DATABASE
USER  <--- results <--- DBMS <--- data returned <--- DATABASE
```

---

## 2. Database applications

Where databases run (deck examples - quote any four):

| Sector | What the database handles |
|---|---|
| **Enterprise Information** | Sales: customers, products, purchases; Accounting: payments, receipts, assets; Human Resources: employee information, salaries, payroll taxes |
| **Manufacturing** | Management of production, inventory, orders, supply chain |
| **Banking and finance** | Customer information, accounts, loans, banking transactions; credit card transactions |
| **Universities** | Registration, grades |
| **Airlines** | Reservations, schedules |
| **Telecommunication** | Records of calls, texts, and data usage; generating monthly bills; maintaining balances on prepaid calling cards |
| **Web-based services** | Online retailers: order tracking, customized recommendations; online advertisements |

---

## 3. Purpose of database systems: the eight file-processing problems

The deck states the purpose of a database system through the **disadvantages of the file-oriented system**. Learn all eight problems with their file-system symptoms.

| # | Problem | What goes wrong in the file system (deck) | The DBMS feature that answers it |
|---|---|---|---|
| 1 | **Data redundancy** | The same information may be duplicated in different files -> memory wastage | Centralized storage: one shared copy of the data |
| 2 | **Data inconsistency** | Because of redundancy, data may not be in a consistent state | Controlled redundancy; a single source of truth |
| 3 | **Limited data sharing** | Data are scattered in various files with different formats, stored in different folders, possibly of different departments -> data isolation makes sharing difficult | One central store with a common structure that applications share |
| 4 | **Integrity problems** | Data must be correct and consistent; stored data must satisfy constraints. Examples: a mobile number entered in an incorrect format; removing a record that is referenced in another table as a relationship | Integrity constraints are enforced by the DBMS |
| 5 | **Difficulty in accessing data** | Accessing data is not convenient and efficient in a file processing system | Query languages (DML/SQL) give easy access |
| 6 | **Atomicity problems** | Any operation on a database must be atomic: it must happen in its entirety or not at all | Transaction management (COMMIT/ROLLBACK) |
| 7 | **Concurrent access anomalies** | Multiple users access data simultaneously for better performance and faster response; uncontrolled simultaneous access causes anomalies | Concurrency control by the transaction manager |
| 8 | **Security problems** | The database should be accessible to users in a limited way: each user should access only data concerning his requirements | Authorization: GRANT and REVOKE |

Memory hook: the deck's eight problems map one-to-one onto later unit topics (transactions, concurrency, authorization) - examiners like "name the problem" questions with these exact symptoms.

---

## 4. View of data

- A **database system** is a collection of interrelated data and a set of programs that allow users to access and modify these data.
- A major purpose of a database system is to provide users with an **abstract view** of the data: the system hides certain details of how the data are stored and maintained.
- Three topics under this heading: **Data Abstraction**, **Instances and Schemas**, **Data Models**.

### 4.1 Data abstraction: the three levels

| Level | Also called | What it describes (deck) |
|---|---|---|
| **Internal level** | Physical level | Actual **physical storage structure and access paths**; the lowest level |
| **Conceptual level** | Logical level | **Structure and constraints for the entire database** |
| **External level** | View level | Describes **various user views** |

Deck example: storing customer information in a customer table - at the physical level these records are described as **blocks of storage (bytes, gigabytes, terabytes)** in memory, and these details are often **hidden from the programmers**. The deck's second example is a **Gmail account**: each user sees their mailbox view, not the storage machinery.

### 4.2 Instances and schemas

- **Instance:** the collection of information stored in the database **at a particular moment**.
- **Schema:** the **overall structure** of a database. Two kinds in the deck:
  - **Logical schema:** logical structure of the DB (example: Customers Account).
  - **Physical schema:** physical structure of the DB (example: files).

Memory hook (not on the slide): the schema is like a variable's declared type; the instance is the value it holds right now. The schema changes rarely; the instance changes with every insert, update, and delete.

---

## 5. Data independence

| Type | Ability (deck wording) |
|---|---|
| **Logical data independence** | Ability to modify the **logical schema** without affecting the **external schema / application program** |
| **Physical data independence** | Ability to modify the **physical schema** without changing the **logical schema** |

Two deck lines that examiners quote:

1. **Applications depend on the logical schema.**
2. In general, the **interfaces between the various levels and components should be well defined** so that changes in some parts do not seriously influence others.

Quick test: add a column to a table (logical change, applications must survive) = logical data independence territory; move data files or change indices (storage change, table design untouched) = physical data independence territory.

---

## 6. Relational databases and the DBMS languages

### 6.1 Relational databases

- A relational database is based on the **relational model** and uses a collection of **tables** to represent both data and the relationships among those data.
- The deck names three building blocks: **Tables**, **Data-Manipulation Language**, **Data-Definition Language**.

### 6.2 Data-Definition Language (DDL)

- Specification notation for **defining the database schema**.
- Deck example: `create table instructor (ID char(5), name varchar(20), dept_name varchar(20), salary numeric(8,2))`.
- The **DDL compiler** generates a set of **table templates** stored in a **data dictionary**.
- The **data dictionary** contains **metadata** (data about data).

### 6.3 Data-Manipulation Language (DML)

- Language for **accessing and updating** the data organized by the appropriate data model; DML is also known as a **query language**.

**Two classes of languages:**

| Class | Purpose | Members |
|---|---|---|
| **Pure** | Proving properties about computational power and for optimization | Relational algebra, tuple relational calculus, domain relational calculus |
| **Commercial** | Used in commercial systems | **SQL is the most widely used** commercial language |

**Two types of DML:**

| Type | User specifies | Notes |
|---|---|---|
| **Procedural DML** | **What** data are needed **and how** to get them | Lower-level, system-aware |
| **Declarative DML** | **What** data are needed, **without** how | Also called **non-procedural**; usually **easier to learn and use** |

- The portion of a DML that involves **information retrieval** is called a **query language**.

---

## 7. Database architectures

- The architecture of a database system is **greatly influenced by the underlying computer system** on which the database system runs.
- Database systems can be **centralized**, or **client-server**, where one server machine executes work on behalf of multiple client machines.
- A database system is **partitioned into modules** that deal with each of the responsibilities of the overall system.

| Architecture | Deck description |
|---|---|
| **Centralized databases** | One to a few cores, shared memory |
| **Client-server** | One server machine executes work on behalf of multiple client machines |
| **Parallel databases** | Many-core shared memory; variants: **shared disk**, **shared nothing** |
| **Distributed databases** | **Geographical distribution**; **schema/data heterogeneity** |

---

## 8. Inside the DBMS: functional components

Slide 23 divides the functional components into the **storage manager**, the **query processor component**, and the **transaction management component**. Slides 25-28 detail the query processor and storage manager blocks; slide 24 shows the standard system-structure figure (users and queries at the top, query processor and storage manager in the middle, disk storage at the bottom):

```text
              users / queries
                    |
        +-----------------------+
        |    QUERY PROCESSOR    |
        | DDL interpreter       |
        | DML compiler          |
        | query eval engine     |
        +-----------------------+
                    |
        +-----------------------+
        |    STORAGE MANAGER    |
        | authorization +       |
        |   integrity manager   |
        | transaction manager   |
        | file manager          |
        | buffer manager        |
        +-----------------------+
                    |
   DISK: data files | data dictionary | indices
```

### 8.1 The query processor

| Component | Job (deck) |
|---|---|
| **DDL interpreter** | Interprets DDL statements and records the definitions in the **data dictionary** |
| **DML compiler** | Translates DML statements in a query language into an **evaluation plan** of low-level instructions that the query evaluation engine understands. A query can usually be translated into any of a number of **alternative evaluation plans** that all give the same result. The DML compiler also performs **query optimization**: it picks the **lowest cost evaluation plan** from among the alternatives |
| **Query evaluation engine** | **Executes** the low-level instructions generated by the DML compiler |

### 8.2 The storage manager

- A program module that provides the **interface between the low-level data stored in the database and the application programs and queries** submitted to the system.
- Responsible for the interaction with the **file manager**.
- Raw data are stored on the disk using the **file system**, usually provided by a conventional operating system; the storage manager translates the various DML statements into low-level **file-system commands**.
- Responsible for **storing, retrieving, and updating** data in the database.

| Component | Job (deck) |
|---|---|
| **Authorization and integrity manager** | Tests for the satisfaction of **integrity constraints** and checks the **authority of users** to access data |
| **Transaction manager** | Ensures the database remains in a **consistent (correct) state** despite system failures, and that concurrent transaction executions proceed **without conflicting** |
| **File manager** | Manages the **allocation of space on disk storage** and the data structures used to represent information stored on disk |
| **Buffer manager** | Responsible for **fetching data from disk storage into main memory**, and deciding what data to **cache** in main memory |

### 8.3 Physical data structures

| Structure | Job (deck) |
|---|---|
| **Data files** | Store the database itself |
| **Data dictionary** | Stores **metadata** about the structure of the database, in particular the **schema** |
| **Indices** | Provide **fast access** to data items that hold particular values |

---

## 9. The DBMS three-level architecture

The deck's dedicated three-level architecture slides (29-30) repeat and expand the abstraction levels:

| Level | Also called | Deck detail |
|---|---|---|
| 1. **External level** | View level | Several users can view their desired data from this level; the data is internally fetched with the help of **conceptual and internal level mapping** |
| 2. **Conceptual level** | Logical level | The **whole design** of the database: relationships among data, schema of data |
| 3. **Internal level** | Physical level | How the data is **actually stored on the storage devices**; responsible for **allocating space** to the data; the **lowest level** of the architecture |

Exam framing: the three levels are the *structure*, data independence (Section 5) is the *benefit* the structure buys, and the well-defined interfaces between levels are the *mechanism* that delivers the benefit.

---

## 10. Data models

- **Data model:** a collection of conceptual tools for describing **data, data relationships, data semantics, and consistency constraints**.
- A data model gives an idea of **how the final system will look** after its complete implementation.
- Data models show how data is **stored, connected, accessed, and updated** in the DBMS, and define how the **logical structure** of a database is modeled.
- Classified into **3 types**:

| Type | Deck example |
|---|---|
| **Conceptual data models** | **ER Model** |
| **Representational data models** | **Relational Model** |
| **Physical data models** | Storage-level detail |

---

## 11. The Entity-Relationship (ER) model

### 11.1 Definition and components

- **ER model** stands for **Entity-Relationship model**. It is a **high-level data model** used to define the **data elements and relationships** for a specified system.
- It develops a **conceptual design** for the database.
- The **ER diagram** is the visual tool used to represent an ER model. Its **three components**:

| Component | Meaning (deck) | Example |
|---|---|---|
| **Entity** | A real-world thing: a person, place, or even a concept | Teachers, Students, Course, Building, Department in a School Management System |
| **Attribute** | A real-world property of an entity; its characteristics | The teacher entity has teacher id, salary, age |
| **Relationship** | Tells how two entities are related | Teacher **works for** a department |

### 11.2 Notation

| Symbol (standard, as illustrated in the deck's figure) | Element |
|---|---|
| Simple rectangle | Entity |
| Double rectangle | **Weak entity** |
| Double oval | Multivalued attribute |
| Dashed oval | Derived attribute |
| Oval with sub-parts | Composite attribute |
| Underlined text | Key attribute |

### 11.3 Advantages of the ER model

1. **Simple:** conceptually very easy to build - know the relationship between the attributes and the entities and you can easily build the ER diagram.
2. **Effective communication tool:** used widely by database designers for communicating their ideas.
3. **Easy conversion to any model:** maps well to the relational model (convert the ER model to tables) and can also be converted to other models such as the network model or hierarchical model.

---

## 12. ER building blocks: entities, relationships, participation

### 12.1 Strong vs weak entity types

| | Strong entity type | Weak entity type |
|---|---|---|
| **Key attribute** | Has one; the **primary key** identifies each entity uniquely | Does **not** have a key attribute |
| **Self-identification** | Identified on its own | **Can't be identified on its own**; depends on some other **strong entity** for its distinct identity |
| **Notation** | Single rectangle | **Double rectangle** |

Deck example: with Customer and Address tables, you cannot identify the address uniquely - many customers can come from the same locality. You need an attribute of the strong entity type (**Customer**) to uniquely identify entities of the **Address** entity type.

### 12.2 Relationship types

Any **association between two entity types** is called a relationship.

| Type | Definition (deck) | Deck example |
|---|---|---|
| **One-to-One** | Each record of one table is related to **only one** record of the other table | - |
| **One-to-Many / Many-to-One** | Each record of one table can be related to **one or more** records of the other table | Each **Customer** can have more than one **Account**; each **Account** is held by only one **Customer**. Customer -> Account = one-to-many; Account -> Customer = many-to-one |
| **Many-to-Many** | Records on each side can relate to many on the other | Each **Customer** can buy more than one **Product**; a **Product** can be bought by many different customers |

### 12.3 Participation constraints

| Type | Meaning | Also called | Notation | Deck example |
|---|---|---|---|---|
| **Total participation** | Each entity in the entity set **must compulsorily participate** in at least one relationship instance in that relationship set | **Mandatory participation** | **Double line** between the entity set and the relationship set | Double line between **Student** and **Enrolled in**: each student must be enrolled in at least one course |
| **Partial participation** | Each entity in the entity set **may or may not participate** in the relationship instance | **Optional participation** | **Single line** | Single line between **Course** and **Enrolled in**: some courses may have no enrollments |

---

## 13. Types of attributes

The deck lists six types (slide 43) and illustrates a composite attribute (slide 44):

| Type | One-line meaning | Standard example |
|---|---|---|
| **Simple** | Atomic; cannot be divided further | Age |
| **Composite** | Divisible into sub-parts | Address -> STREET, CITY, STATE, PIN |
| **Single-valued** | Holds one value per entity | Date of birth |
| **Multi-valued** | Can hold multiple values (double oval) | Phone numbers |
| **Derived** | Computed from other data (dashed oval) | Age derived from date of birth |
| **Key** | Uniquely identifies each entity (underlined) | Roll number, teacher id |

(The one-line meanings and examples are the standard explanations for the deck's list; the deck's figure shows the composite attribute split into components.)

---

## 14. The relational model and ER-to-table conversion

### 14.1 The relational model

- The **most widely used** model.
- Data is maintained in the form of a **two-dimensional table**.
- All information is stored in the form of **rows and columns**; the basic structure of a relational model is **tables**.

### 14.2 ER to table conversion (learn all five rules)

| Rule | Conversion |
|---|---|
| 1 | **Entity type becomes a table** |
| 2 | All **single-valued attributes** become a **column** for the table |
| 3 | A **key attribute** of the entity type is represented by the **primary key** |
| 4 | A **composite attribute** is represented by its **components**. Example: student address is composite - CITY, PIN, DOOR#, STREET, STATE - these can merge as individual columns in the STUDENT table |
| 5 | **Derived attributes are not considered** in the table |

---

## 15. Command sets and SQL data types

### 15.1 DDL commands (slide 49)

DDL deals with database **schemas and descriptions** of how the data should reside in the database.

| Command | Job (deck) |
|---|---|
| **CREATE** | Create a database and its objects (table, index, views, stored procedure, function, and triggers) |
| **ALTER** | Alters the structure of the existing database |
| **DROP** | Delete objects from the database |
| **TRUNCATE** | Remove all records from a table; all spaces allocated for the records are removed |
| **COMMENT** | Add comments to the data dictionary |

### 15.2 DML commands (slide 50)

DML deals with **data manipulation**.

| Command | Job (deck) |
|---|---|
| **SELECT** | Retrieve data from a database |
| **INSERT** | Insert data into a table |
| **UPDATE** | Updates existing data within a table |
| **DELETE** | Delete all records from a database table |

### 15.3 DCL commands (slide 51)

DCL includes commands concerned with **rights, permissions, and other controls** of the database system.

| Command | Job (deck) |
|---|---|
| **GRANT** | Allow users access privileges to the database |
| **REVOKE** | Withdraw access privileges given by GRANT |

Deck examples: `GRANT SELECT/INSERT/DELETE/UPDATE ON Users TO 'sonali'@'localhost';` and `REVOKE privilege_name ON object_name FROM {user_name};`

### 15.4 TCL commands (slides 51-52)

TCL deals with a **transaction** within a database.

| Command | Job (deck) |
|---|---|
| **COMMIT** | Commits a transaction |
| **ROLLBACK** | Rolls back a transaction in case of any error |
| **SAVEPOINT** | Sets a save point within a transaction; rollback can target points within groups |
| **SET TRANSACTION** | Specify characteristics of the transaction |

Deck example: `START TRANSACTION; INSERT INTO student (name, lastname) VALUES ('Dmytro', 'Shvechikov'); COMMIT;` - swap COMMIT for ROLLBACK to undo on error.

### 15.5 SQL Server string data types (slide 53)

| Type | Deck description |
|---|---|
| **char(n)** | Fixed width character string; up to 8000 characters |
| **varchar(n)** | Variable width character string; up to 8000 characters |
| **varchar(max)** | Variable width; up to 1,073,741,824 characters |
| **text** | Variable width; up to 2GB of text data |
| **nchar** | Fixed width **Unicode** string; up to 4000 characters |
| **nvarchar** | Variable width **Unicode** string; up to 4000 characters |

### 15.6 MySQL date and time data types (slide 54)

| Type | Deck description |
|---|---|
| **DATE** | Format YYYY-MM-DD; range '1000-01-01' to '9999-12-31' |
| **DATETIME(fsp)** | Date and time combination; format YYYY-MM-DD hh:mm:ss; range '1000-01-01 00:00:00' to '9999-12-31 23:59:59' |
| **TIMESTAMP(fsp)** | Stored as the number of seconds since the **Unix epoch** ('1970-01-01 00:00:00' UTC); format YYYY-MM-DD hh:mm:ss; range '1970-01-01 00:00:01' UTC to '2038-01-09 03:14:07' UTC |
| **TIME(fsp)** | Format hh:mm:ss; range '-838:59:59' to '838:59:59' |
| **YEAR** | Four-digit year; values 1901 to 2155, and 0000 |

### 15.7 MySQL numeric data types (slide 55)

| Type | Deck description |
|---|---|
| **BIT(size)** | Bit-value type; size 1 to 64; default value 1 |
| **INT(size)** | Integer; signed range -2147483648 to 2147483647, unsigned 0 to 4294967295; size = max display width, up to 255 |
| **INTEGER(size)** | Equal to INT(size) |
| **FLOAT(size, d)** | Floating point; size = total number of digits, d = digits after the decimal point |
| **FLOAT(p)** | p decides the type: p from 0 to 24 -> FLOAT; p from 25 to 53 -> DOUBLE |
| **DOUBLE(size, d)** | Normal size floating point; size = total number of digits, d = digits after the decimal |

---

## 16. Master comparison table (the exam gold)

### 16.1 The flagship: file system vs DBMS

| # | File-system problem | The DBMS answer |
|---|---|---|
| 1 | Data redundancy (duplicated information, memory wastage) | Centralized storage, one shared copy |
| 2 | Data inconsistency (copies drift apart) | Controlled redundancy, single source of truth |
| 3 | Limited data sharing (scattered files, formats, folders, departments) | Common central store shared by applications |
| 4 | Integrity problems (bad formats; deleting referenced records) | Enforced integrity constraints |
| 5 | Difficulty in accessing data | Query languages (DML/SQL) |
| 6 | Atomicity problems (partial operations) | Transaction management (COMMIT/ROLLBACK) |
| 7 | Concurrent access anomalies | Concurrency control (transaction manager) |
| 8 | Security problems (users see everything) | Authorization (GRANT/REVOKE) |

### 16.2 Every other key contrast in one table

| # | Contrast | The difference | Exam hook |
|---|---|---|---|
| 1 | **Database vs DBMS** | Collection of related data vs the software that creates, stores, maintains, and accesses it | Never swap the two in a definition |
| 2 | **Instance vs schema** | Data at a particular moment vs the overall structure | Instance changes constantly; schema rarely |
| 3 | **Logical vs physical schema** | Logical structure (Customers Account) vs physical structure (files) | Names match their architecture levels |
| 4 | **Logical vs physical data independence** | Change logical schema without affecting external schema/applications vs change physical schema without changing the logical schema | Applications depend on the logical schema |
| 5 | **External vs conceptual vs internal level** | User views vs whole design and constraints vs actual physical storage | Top-down: users to disk; internal is lowest |
| 6 | **Procedural vs declarative DML** | Specify what and how vs specify what only | Declarative = non-procedural; easier to learn and use |
| 7 | **Pure vs commercial DML** | Relational algebra + tuple/domain calculus (proofs, optimization) vs SQL in real systems | SQL is the most widely used commercial language |
| 8 | **DDL vs DML** | Defines the schema vs accesses and updates data | DDL -> table templates -> data dictionary; retrieval portion of DML = query language |
| 9 | **DCL vs TCL** | Rights and permissions vs transaction control | GRANT/REVOKE vs COMMIT/ROLLBACK/SAVEPOINT/SET TRANSACTION |
| 10 | **Strong vs weak entity** | Has a key attribute vs no key attribute, depends on a strong entity | Customer vs Address; weak = double rectangle |
| 11 | **Total vs partial participation** | Mandatory, double line vs optional, single line | Student (total) vs Course (partial) in Enrolled in |
| 12 | **ER model vs relational model** | High-level conceptual design tool vs representational two-dimensional tables | ER converts to tables by five rules |
| 13 | **Conceptual vs representational vs physical data model** | ER model vs relational model vs storage-level detail | The deck's three model types |
| 14 | **Centralized vs client-server vs parallel vs distributed** | One to a few cores vs server for clients vs many-core with shared memory/disk/nothing vs geographical spread | Know all four + parallel's three variants |
| 15 | **File manager vs buffer manager** | Disk space allocation and on-disk structures vs fetching disk data into main memory and caching | Disk vs memory cache |
| 16 | **DML compiler vs query evaluation engine** | Translates to an evaluation plan and optimizes (picks lowest cost) vs executes the low-level instructions | Optimize vs execute |
| 17 | **char vs varchar vs nchar/nvarchar** | Fixed width vs variable width (both to 8000) vs Unicode fixed/variable (to 4000) | varchar(max) reaches 1,073,741,824 |
| 18 | **DROP vs TRUNCATE vs DELETE** | Deletes objects vs removes all records and their allocated space (DDL) vs removes records (DML) | The language class decides the answer |

---

## 17. Exam scenario frameworks

There are no past papers for 23CSE2022, so these frameworks are built from the deck's content and the standard CO1 exam tasks (define, list, explain, differentiate, convert, justify). The deck's examination scheme is Continuous Assessment 50 marks + End-Semester Examination 50 marks.

**Framework A - "Justify a DBMS over the file system for this scenario" (5 marks):**

```text
1. Name the scenario's data pain points in file-system terms (duplicate
   copies, scattered formats and folders, no constraints, no transaction
   control, no access limits).
2. Define database and DBMS in one line each (deck wording).
3. Map 4-6 of the eight file-processing problems to the DBMS feature that
   answers each: redundancy -> centralized storage; inconsistency ->
   single source of truth; integrity -> constraints; atomicity ->
   transactions; concurrency -> transaction manager; security ->
   GRANT/REVOKE.
4. Close with the interaction line: users issue requests, the DBMS
   mediates every access, results flow back through the DBMS.
```

**Framework B - "Explain the architecture and functional components of a DBMS" (5-10 marks):**

```text
1. Open with the deck line: the architecture is greatly influenced by the
   underlying computer system; the system is partitioned into modules.
2. List the four architectures (centralized, client-server, parallel,
   distributed) with one deck line each; include parallel's shared
   memory / shared disk / shared nothing variants.
3. Draw the two-block figure: query processor on top, storage manager
   below, disk storage at the bottom.
4. Query processor: DDL interpreter -> DML compiler (builds the
   evaluation plan, performs query optimization by picking the lowest
   cost plan) -> query evaluation engine (executes).
5. Storage manager: authorization and integrity manager, transaction
   manager, file manager, buffer manager - one line each.
6. Disk structures: data files, data dictionary (metadata), indices.
```

**Framework C - "Three-level architecture and data independence" (5-10 marks):**

```text
1. Draw the stack: external (view) > conceptual (logical) > internal
   (physical), with mappings between adjacent levels.
2. One deck line per level: user views; whole design, relationships,
   schema; actual storage, access paths, space allocation.
3. Define logical data independence (modify the logical schema without
   affecting the external schema/application program) and physical data
   independence (modify the physical schema without changing the logical
   schema).
4. Quote the deck's key line: applications depend on the logical schema,
   so interfaces between levels must be well defined to localize change.
5. Give one example per type (add a column vs move files or change
   indices).
```

**Framework D - "DBMS languages: classify commands and write SQL" (5 marks):**

```text
1. Draw the language map: DDL (define schema), DML (access and update;
   procedural vs declarative), DCL (rights), TCL (transactions).
2. List the commands per language: DDL - CREATE, ALTER, DROP, TRUNCATE,
   COMMENT; DML - SELECT, INSERT, UPDATE, DELETE; DCL - GRANT, REVOKE;
   TCL - COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION.
3. Write one example per class: create table instructor (...);
   GRANT SELECT ON Users TO 'user'@'localhost'; START TRANSACTION ...
   COMMIT.
4. State where definitions land: the DDL compiler records them as table
   templates in the data dictionary (metadata, data about data).
5. If asked for DML classes: pure (relational algebra, tuple relational
   calculus, domain relational calculus) vs commercial (SQL, the most
   widely used).
```

---

## 18. Common exam mistakes

1. Swapping the definitions: the **database** is the collection of related data; the **DBMS** is the software for creating, storing, maintaining, and accessing it.
2. Treating data inconsistency as independent - it arises **because of data redundancy**.
3. Writing the three levels in the wrong order or with the wrong aliases: external = **view**, conceptual = **logical**, internal = **physical** (the lowest level).
4. Saying the internal level shows user views - that is the external level; internal describes actual physical storage, access paths, and space allocation.
5. Mixing the two data independences: **logical** = change the logical schema without affecting external schema/applications; **physical** = change the physical schema without changing the logical schema.
6. Writing "applications depend on the physical schema" - the deck's line is: applications depend on the **logical** schema.
7. Forgetting that the DDL compiler generates **table templates stored in the data dictionary**, and that the data dictionary holds **metadata** (data about data).
8. Attributing query optimization to the evaluation engine - the **DML compiler** picks the lowest cost evaluation plan; the engine only **executes** the low-level instructions.
9. Listing the storage manager's components incompletely - all four: authorization and integrity manager, transaction manager, file manager, buffer manager.
10. Swapping the file manager and buffer manager: file manager = **disk space allocation** and on-disk data structures; buffer manager = **fetching disk data into main memory** and caching decisions.
11. Getting the disk structures wrong: data files (the database itself), data dictionary (metadata, in particular the schema), indices (fast access to particular values).
12. Calling the ER model a representational or physical model - it is a **high-level conceptual** data model; the **relational** model is the representational one.
13. Drawing a weak entity with a single rectangle - it takes a **double rectangle**, has **no key attribute**, and depends on a strong entity (Address needs Customer).
14. Reversing participation notation: total = **double line** (mandatory; every Student enrolled in at least one course); partial = **single line** (optional; some courses may have no enrollments).
15. Storing derived attributes when converting ER to tables - derived attributes are **not considered**; composite attributes split into components (CITY, PIN, DOOR#, STREET, STATE).
16. Putting TRUNCATE or DROP under DML - both are **DDL** commands; DELETE is the DML one.
17. Putting GRANT/REVOKE under DML or TCL - they are **DCL**; COMMIT/ROLLBACK/SAVEPOINT/SET TRANSACTION are **TCL**.
18. Mixing SQL data-type limits: char/varchar up to 8000, nchar/nvarchar up to 4000 (Unicode), varchar(max) up to 1,073,741,824, text up to 2GB; TIMESTAMP ends at '2038-01-09 03:14:07'; YEAR covers 1901-2155 plus 0000.

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Database | Collection of related data stored in a central location or multiple locations; a structured collection |
| DBMS | Software for creating, storing, maintaining, and accessing database files; makes databases more efficient |
| Data hierarchy | Structure and organization of data involving fields, records, and files |
| Data redundancy | Same information duplicated in different files -> memory wastage |
| Data inconsistency | Redundant copies drift into different states |
| Limited data sharing | Scattered files with different formats/folders -> isolation |
| Integrity | Data must be correct and consistent; constraints must hold (mobile-number format) |
| Atomicity | An operation happens in its entirety or not at all |
| Concurrent access anomaly | Simultaneous multi-user access without control corrupts results |
| Security problem | Each user should access only data concerning his requirements |
| Data abstraction | Hiding storage details behind abstract views; internal, conceptual, external levels |
| Internal level | Physical storage structure and access paths; lowest level |
| Conceptual level | Structure and constraints for the entire database; logical level |
| External level | Various user views; view level |
| Instance | The information stored in the database at a particular moment |
| Schema | Overall structure of the database (logical schema + physical schema) |
| Logical data independence | Modify the logical schema without affecting the external schema/applications |
| Physical data independence | Modify the physical schema without changing the logical schema |
| Relational database | Tables represent both data and the relationships among those data |
| DDL | Defines the schema; DDL compiler writes table templates into the data dictionary |
| Data dictionary | Stores metadata (data about data), in particular the schema |
| DML | Accesses and updates data; its retrieval portion is the query language |
| Procedural DML | Specify what data and how to get them |
| Declarative DML | Specify what data only; non-procedural; easier to learn and use |
| Pure DML | Relational algebra, tuple relational calculus, domain relational calculus (proofs and optimization) |
| Query processor | DDL interpreter + DML compiler (evaluation plan, optimization) + query evaluation engine |
| Storage manager | Interface between low-level stored data and applications/queries; interacts with the file manager |
| Buffer manager | Fetches disk data into main memory; decides what to cache |
| Indices | Fast access to data items holding particular values |
| Data model | Conceptual tools for data, relationships, semantics, constraints; conceptual/representational/physical |
| ER model | High-level data model; entities, attributes, relationships drawn as an ER diagram |
| Weak entity | No key attribute; double rectangle; depends on a strong entity |
| Total participation | Mandatory; double line |
| Partial participation | Optional; single line |
| Relational model | Most widely used; two-dimensional tables of rows and columns |
| ER-to-table rules | Entity -> table; single-valued attribute -> column; key -> primary key; composite -> components; derived -> skipped |
| DCL | GRANT, REVOKE - rights and permissions |
| TCL | COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION - transaction control |

### 19.2 Mnemonics

- Three levels bottom-up: **"ICE"** = Internal, Conceptual, External (data rises from ice-cold disk to user views).
- The eight file problems: **"Rusty Iron Safes In Any Atomic Coffee Shop"** = Redundancy, Inconsistency, Sharing (limited), Integrity, Access (difficulty), Atomicity, Concurrency, Security.
- Query processor trio: **"DIE"** = DDL interpreter, DML compiler, Evaluation engine.
- Storage manager four: **"All Tigers Fear Buffaloes"** = Authorization/integrity, Transaction, File, Buffer managers.
- On-disk structures: **"FDI"** = Files (data files), Dictionary, Indices.
- ER components: **"EAR"** = Entity, Attribute, Relationship.
- Attribute types: **"Students Can Study Many Different Keys"** = Simple, Composite, Single-valued, Multi-valued, Derived, Key.
- Relationship types: **"One, Many, Many"** = 1-1, 1-M (M-1), M-M.
- DDL commands: **"Cats Always Drop Tables, Commenting"** = CREATE, ALTER, DROP, TRUNCATE, COMMENT.
- DML commands: **"Students Insert Updates Daily"** = SELECT, INSERT, UPDATE, DELETE.
- TCL commands: **"Coders Rarely Skip Savepoints"** = COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION.
- Data model types: **"Cool Rabbits Paint"** = Conceptual, Representational, Physical.
- Architectures: **"Cats Chase Parrots Daily"** = Centralized, Client-server, Parallel, Distributed.

### 19.3 Quick reference

```text
Database : related data, central/multiple locations | structured collection
Hierarchy: fields > records > files
DBMS     : software to create, store, maintain, access DB files
File probs: redundancy | inconsistency | limited sharing | integrity
           | hard access | atomicity | concurrency | security
Levels   : External (views) > Conceptual (logical) > Internal (physical)
Instance : data at a moment | Schema: overall structure (logical + physical)
Independ : logical = logical schema change, apps safe
           | physical = storage change, logical schema safe
DDL      : defines schema | DDL compiler > table templates > data
           dictionary (metadata) | e.g. create table instructor(...)
DML      : query language | procedural (what+how) vs declarative (what)
           | pure: RA, tuple calc, domain calc | commercial: SQL
Arch     : centralized | client-server | parallel (shared mem/disk/
           nothing) | distributed (geographic, heterogeneous)
QueryProc: DDL interpreter | DML compiler (optimizes plan) | eval engine
StoreMgr : authorization+integrity | transaction | file | buffer managers
Disk     : data files | data dictionary | indices
DataModel: conceptual (ER) | representational (relational) | physical
ER       : entities (rect) | attributes | relationships (works for)
Weak     : double rect, no key, needs strong entity (Address<Customer)
Rel types: 1-1 | 1-M / M-1 (Customer-Account) | M-M (Customer-Product)
Particip : total = double line, mandatory (Student)
           | partial = single line, optional (Course)
Attrs    : simple | composite | single | multi | derived | key
ER>Table : entity>table | single-valued attr>column | key>PK
           | composite>components (CITY,PIN,DOOR#,STREET,STATE)
           | derived>NOT stored
DDL cmds : CREATE ALTER DROP TRUNCATE COMMENT
DML cmds : SELECT INSERT UPDATE DELETE
DCL cmds : GRANT REVOKE
TCL cmds : COMMIT ROLLBACK SAVEPOINT SET TRANSACTION
Types    : char/varchar (8000) | varchar(max) 1,073,741,824 | text 2GB
           | nchar/nvarchar (4000, Unicode) | DATE | DATETIME
           | TIMESTAMP (epoch 1970, ends 2038-01-09) | TIME | YEAR
           | BIT (1-64) | INT | FLOAT (p 0-24, 25-53=DOUBLE) | DOUBLE
```

---

## 20. Practice questions

### 20.1 MCQs

1. A database is best defined as:
   - A) Software for creating files
   - B) A collection of related data stored in a central location or in multiple locations
   - C) A programming language for queries
   - D) A hardware storage device

2. A DBMS is software for:
   - A) Compiling programs
   - B) Designing networks
   - C) Creating, storing, maintaining, and accessing database files
   - D) Rendering graphics

3. The data hierarchy involves:
   - A) Bits, bytes, words
   - B) Fields, records, and files
   - C) Tables, queries, forms
   - D) Users, sessions, transactions

4. A user enters a mobile number in an incorrect format. In file-system terms this is a(n):
   - A) Atomicity problem
   - B) Integrity problem
   - C) Security problem
   - D) Concurrency anomaly

5. "Any operation on a database must happen in its entirety or not at all" describes:
   - A) Redundancy
   - B) Consistency
   - C) Atomicity
   - D) Isolation of files

6. In the three-level architecture, the level describing the actual physical storage structure and access paths is the:
   - A) External level
   - B) Conceptual level
   - C) Internal level
   - D) View level

7. The collection of information stored in the database at a particular moment is called:
   - A) A schema
   - B) An instance
   - C) A data model
   - D) A data dictionary

8. The ability to modify the logical schema without affecting the external schema or application programs is:
   - A) Physical data independence
   - B) Logical data independence
   - C) Data redundancy
   - D) Abstraction inversion

9. When the DDL compiler processes `create table instructor (...)`, it generates:
   - A) Evaluation plans
   - B) Table templates stored in a data dictionary
   - C) Index files only
   - D) User views

10. Which of the following is a PURE DML construct used for proving properties and optimization?
    - A) SQL
    - B) GRANT
    - C) Relational algebra
    - D) TRUNCATE

11. A declarative DML requires the user to specify:
    - A) What data are needed and how to get them
    - B) What data are needed without specifying how to get them
    - C) Only the storage paths
    - D) Only the access permissions

12. In a client-server database architecture:
    - A) Many cores share nothing
    - B) One server machine executes work on behalf of multiple client machines
    - C) Data is geographically distributed
    - D) Only one user may connect

13. Which component translates DML statements into an evaluation plan and picks the lowest cost plan?
    - A) DDL interpreter
    - B) Query evaluation engine
    - C) DML compiler
    - D) Buffer manager

14. Fetching data from disk storage into main memory and deciding what to cache is the job of the:
    - A) File manager
    - B) Buffer manager
    - C) Transaction manager
    - D) Authorization manager

15. Fast access to data items that hold particular values is provided by:
    - A) Data files
    - B) The data dictionary
    - C) Indices
    - D) Table templates

16. In the ER model, the component that tells how two entities are related is:
    - A) Attribute
    - B) Relationship
    - C) Domain
    - D) Constraint

17. A weak entity type:
    - A) Has a key attribute and stands alone
    - B) Has no key attribute and depends on a strong entity for its identity
    - C) Is drawn as a single rectangle
    - D) Never participates in relationships

18. A double line between Student and "Enrolled in" signifies:
    - A) Partial participation
    - B) Total participation
    - C) A many-to-many relationship
    - D) A derived attribute

19. When converting an ER model to tables, which attributes are NOT considered?
    - A) Key attributes
    - B) Single-valued attributes
    - C) Composite components
    - D) Derived attributes

20. GRANT and REVOKE belong to:
    - A) DML
    - B) DDL
    - C) DCL
    - D) TCL

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Database = related data, central or multiple locations |
| 2 | C | DBMS creates, stores, maintains, accesses database files |
| 3 | B | Data hierarchy = fields, records, files |
| 4 | B | Bad format violates integrity constraints (deck example) |
| 5 | C | Atomicity: entirely or not at all |
| 6 | C | Internal level = physical storage and access paths |
| 7 | B | Instance = information at a particular moment |
| 8 | B | That is the deck's logical data independence wording |
| 9 | B | DDL compiler -> table templates -> data dictionary |
| 10 | C | Pure DML: relational algebra, tuple/domain calculus |
| 11 | B | Declarative = non-procedural: what, not how |
| 12 | B | Client-server: server works for many clients |
| 13 | C | DML compiler builds and optimizes the evaluation plan |
| 14 | B | Buffer manager fetches to main memory and caches |
| 15 | C | Indices give fast access to particular values |
| 16 | B | Relationship = how two entities are related |
| 17 | B | Weak: no key attribute, needs a strong entity, double rectangle |
| 18 | B | Double line = total (mandatory) participation |
| 19 | D | Derived attributes are not considered in the table |
| 20 | C | GRANT/REVOKE are DCL (rights and permissions) |

---

### 20.2 Short-answer questions

**Q1. Define a database, a DBMS, and the data hierarchy.**

**Answer:** A database is a collection of related data stored in a central location or in multiple locations; equivalently, a structured collection of data. A DBMS is software for creating, storing, maintaining, and accessing database files, making database use more efficient. The data hierarchy is the structure and organization of data involving fields, records, and files.

---

**Q2. List any four disadvantages of the file-oriented system with one line each.**

**Answer:** (1) Data redundancy: the same information duplicated in different files wastes memory. (2) Data inconsistency: because of redundancy, data may not be in a consistent state. (3) Limited data sharing: data scattered across files, formats, folders, and departments is isolated and hard to share. (4) Atomicity problems: operations must happen in their entirety or not at all. (Also available: integrity problems, difficulty in accessing data, concurrent access anomalies, security problems.)

---

**Q3. Explain the three levels of data abstraction with the deck's customer-table example.**

**Answer:** Internal level: the actual physical storage structure and access paths - customer records as blocks of storage (bytes, gigabytes, terabytes), details usually hidden from programmers. Conceptual (logical) level: the structure and constraints for the entire database. External (view) level: the various user views, such as each Gmail account's view of its own mailbox.

---

**Q4. Distinguish logical and physical data independence. Why must interfaces between levels be well defined?**

**Answer:** Logical data independence: the ability to modify the logical schema without affecting the external schema or application programs (example: adding a column). Physical data independence: the ability to modify the physical schema without changing the logical schema (example: moving files or changing indices). The deck's reason: applications depend on the logical schema, so well-defined interfaces between levels keep changes in some parts from seriously influencing others.

---

**Q5. Distinguish DDL and DML, and procedural vs declarative DML.**

**Answer:** DDL is the specification notation for defining the database schema (example: create table instructor); its compiler generates table templates stored in the data dictionary. DML accesses and updates data organized by the data model; its retrieval portion is the query language. Procedural DML requires specifying what data are needed and how to get them; declarative DML specifies what without how, is also called non-procedural, and is usually easier to learn and use.

---

**Q6. Name the components of the query processor and the storage manager.**

**Answer:** Query processor: DDL interpreter (records definitions in the data dictionary), DML compiler (translates DML into an evaluation plan of low-level instructions and performs query optimization by picking the lowest cost plan among alternatives), and the query evaluation engine (executes those instructions). Storage manager: authorization and integrity manager, transaction manager, file manager, and buffer manager.

---

**Q7. Explain strong vs weak entity types with the Customer-Address example.**

**Answer:** A strong entity type has a key attribute; the primary key identifies each entity uniquely. A weak entity type has no key attribute, cannot be identified on its own, and depends on some other strong entity for its distinct identity; it is drawn as a double rectangle. Example: with Customer and Address, an address cannot be identified uniquely because many customers can come from the same locality - an attribute of the strong entity Customer is needed to identify Address entities.

---

**Q8. State the five rules for converting an ER model to tables.**

**Answer:** (1) Each entity type becomes a table. (2) All single-valued attributes become columns. (3) The key attribute is represented by the primary key. (4) A composite attribute is represented by its components - student address splits into CITY, PIN, DOOR#, STREET, STATE as individual columns of the STUDENT table. (5) Derived attributes are not considered in the table.

---

### 20.3 Long-answer questions

**Q1. Explain the purpose of a database system by listing the disadvantages of the file-oriented system and the DBMS feature that answers each.**

**Answer:** Use the flagship table (Section 16.1): define database and DBMS first, then walk all eight problems (redundancy, inconsistency, limited sharing, integrity, access difficulty, atomicity, concurrency anomalies, security) with the deck's symptoms and the matching DBMS feature. Close with the user-DBMS-database interaction (Section 1.4).

---

**Q2. Explain the view of data: abstraction levels, instances, schemas, and data models.**

**Answer:** Cover Sections 4 and 10: abstract view and hidden details; the three levels with the customer-blocks and Gmail examples; instance (data at a moment) vs schema (overall structure, logical + physical); the data model definition and its three types (conceptual = ER, representational = relational, physical).

---

**Q3. Describe the database architectures and the functional components of a DBMS with the system-structure figure.**

**Answer:** Sections 7-8: the influence of the underlying computer system; four architectures (centralized, client-server, parallel with shared memory/disk/shared nothing, distributed with geographic spread and heterogeneity); then draw the two-block figure and detail the query processor (DDL interpreter, DML compiler with evaluation plan and optimization, evaluation engine) and storage manager (authorization/integrity, transaction, file, buffer managers) plus the three on-disk structures.

---

**Q4. Explain the DBMS three-level architecture and how it supports data independence.**

**Answer:** Sections 9, 5, and 4.1: draw the external > conceptual > internal stack with deck wording per level (views; whole design and schema; physical storage and space allocation); define both data independences; quote "applications depend on the logical schema" and the well-defined-interfaces line; give one example per independence type. Work Framework C (Section 17).

---

**Q5. Explain the ER model: definition, three components, notation, and advantages.**

**Answer:** Section 11: high-level data model for data elements and relationships; conceptual design; ER diagram as the visual tool; entities (rectangles, with the School Management System examples), attributes (teacher id, salary, age), relationships (Teacher works for Department); the notation symbols (double rectangle for weak entity, double oval, dashed oval, underline); the three advantages (simple, communication tool, easy conversion to any model).

---

**Q6. Discuss strong and weak entities, the three relationship types with examples, and participation constraints.**

**Answer:** Section 12: strong vs weak table with the Customer-Address argument; one-to-one, one-to-many/many-to-one (Customer-Account, both directions), many-to-many (Customer-Product); total participation (mandatory, double line, every Student enrolled in at least one course) vs partial participation (optional, single line, some courses without enrollments).

---

**Q7. Explain the six types of attributes and the rules for converting an ER model to tables.**

**Answer:** Sections 13-14: simple, composite, single-valued, multi-valued, derived, key with one example each; then the five conversion rules with the STUDENT composite-address example, stressing that derived attributes are not stored.

---

**Q8. Classify the DBMS languages with command examples, and summarize the SQL data types from the deck.**

**Answer:** Section 15: DDL (CREATE, ALTER, DROP, TRUNCATE, COMMENT), DML (SELECT, INSERT, UPDATE, DELETE), DCL (GRANT, REVOKE with the 'sonali'@'localhost' example), TCL (COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION with the START TRANSACTION example); then the three data-type families: SQL Server strings (char/varchar 8000, varchar(max), text 2GB, nchar/nvarchar Unicode 4000), MySQL date-time (DATE, DATETIME, TIMESTAMP with the 2038 limit, TIME, YEAR), MySQL numerics (BIT, INT, INTEGER, FLOAT(size,d), FLOAT(p) with the 0-24/25-53 split, DOUBLE).

---

## 21. Glossary

| Term | Meaning |
|---|---|
| Database | Collection of related data in a central location or multiple locations |
| DBMS | Software for creating, storing, maintaining, and accessing database files |
| Data hierarchy | Fields -> records -> files |
| Data redundancy | Same information duplicated in different files |
| Data inconsistency | Redundant copies not in a consistent state |
| Atomicity | Operation happens entirely or not at all |
| Integrity constraint | Rule that stored data must satisfy (correct formats, valid references) |
| Data abstraction | Hiding storage details; internal, conceptual, external views |
| Internal level | Physical storage structure and access paths; lowest level |
| Conceptual level | Structure and constraints for the entire database |
| External level | The various user views |
| Instance | Data stored in the database at a particular moment |
| Schema | Overall structure of the database (logical + physical) |
| Logical data independence | Change the logical schema without touching external schema/applications |
| Physical data independence | Change the physical schema without touching the logical schema |
| Metadata | Data about data; stored in the data dictionary |
| Data dictionary | Stores metadata about the database structure, in particular the schema |
| DDL | Data-Definition Language: defines the schema; commands CREATE, ALTER, DROP, TRUNCATE, COMMENT |
| DML | Data-Manipulation Language: accesses and updates data; SELECT, INSERT, UPDATE, DELETE |
| Query language | The information-retrieval portion of a DML |
| Pure DML | Relational algebra, tuple relational calculus, domain relational calculus |
| Procedural / declarative DML | Specify what and how / specify what only (non-procedural) |
| Evaluation plan | Low-level instruction sequence produced by the DML compiler; optimized to lowest cost |
| Query evaluation engine | Executes the low-level instructions of the evaluation plan |
| Storage manager | Interface between low-level stored data and applications/queries |
| Authorization and integrity manager | Checks integrity constraints and user authority |
| Transaction manager | Keeps the database consistent despite failures; runs concurrent transactions without conflict |
| File manager | Manages disk space allocation and on-disk data structures |
| Buffer manager | Fetches disk data into main memory; decides what to cache |
| Indices | Fast access to data items holding particular values |
| Data model | Conceptual tools for data, relationships, semantics, constraints; conceptual/representational/physical |
| ER model | High-level Entity-Relationship model for conceptual design |
| Entity / weak entity | Real-world thing (rectangle) / entity with no key attribute, double rectangle, depends on a strong entity |
| Attribute | Real-world property of an entity (id, salary, age) |
| Relationship | Association between two entity types (1-1, 1-M/M-1, M-M) |
| Total / partial participation | Mandatory (double line) / optional (single line) participation in a relationship set |
| Relational model | Most widely used model; two-dimensional tables of rows and columns |
| DCL | Data Control Language: GRANT, REVOKE - rights and permissions |
| TCL | Transaction Control Language: COMMIT, ROLLBACK, SAVEPOINT, SET TRANSACTION |
| Unix epoch | '1970-01-01 00:00:00' UTC; TIMESTAMP counts seconds from it |

---

## 22. Unit 1 checklist

- [ ] Define database, DBMS, and the data hierarchy (fields, records, files).
- [ ] Draw the user-DBMS-database interaction flow.
- [ ] Quote four-plus database application sectors with examples.
- [ ] List all eight file-processing problems with the deck's symptoms.
- [ ] Map each file problem to the DBMS feature that answers it.
- [ ] State the three abstraction levels with their aliases (view, logical, physical) and the customer-table example.
- [ ] Define instance vs schema and logical vs physical schema.
- [ ] Define both data independences and quote "applications depend on the logical schema".
- [ ] Write the create table instructor DDL example; explain table templates and the data dictionary.
- [ ] Classify pure vs commercial DML and procedural vs declarative DML.
- [ ] List the four architectures and parallel's three variants (shared memory, shared disk, shared nothing).
- [ ] Draw the system-structure figure: query processor, storage manager, disk storage.
- [ ] Name the three query processor parts and the four storage manager parts.
- [ ] Give the three on-disk structures (data files, data dictionary, indices).
- [ ] Define a data model and its three types (conceptual = ER, representational = relational, physical).
- [ ] ER model: three components, notation symbols, three advantages.
- [ ] Strong vs weak entity with the Customer-Address example.
- [ ] Three relationship types with the Customer-Account and Customer-Product examples.
- [ ] Total vs partial participation with Student/Course and the line notations.
- [ ] Six attribute types with one example each.
- [ ] The five ER-to-table conversion rules (derived attributes skipped).
- [ ] DDL/DML/DCL/TCL commands with one example each.
- [ ] SQL data types: string limits, date-time formats and ranges, numeric types and the FLOAT(p) split.
- [ ] Fill the master comparison tables (16.1 and 16.2) from memory.
- [ ] Practise Frameworks A-D from Section 17.

---

**Next chapter when you are ready:** Unit 2 - Relational Algebra and Joins. Say "unit 2".
