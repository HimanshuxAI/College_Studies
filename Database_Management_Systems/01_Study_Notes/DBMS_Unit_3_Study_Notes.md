# Unit 3: Database Design

**Course:** 23CSE2022 - Database Management System  
**Unit:** III - Database Design (9 hours) | **CO3: Analyze functional dependencies, detect redundancy and anomalies, and design normalized relational schemas (1NF to 5NF) using lossless-join and dependency-preserving decomposition** *(derived from the Unit III syllabus - the deck has no CO slide; flag: derived)*  
**Prepared from:** `UNIT III.pptx` (51 slides, converted to PDF) - MIT School of Computing.

---

## 0. How to use these notes

1. Sections 1-5 are the **theory base** (functional dependency, its types, Armstrong's properties, redundancy, anomalies) - short-answer territory.
2. Sections 6-13 follow the deck through the **normal forms** (1NF -> 2NF -> 3NF -> BCNF -> 4NF -> 5NF) and **decomposition** - this is where every CO3 question lives. Learn the **definition + violation test + fix** trio for each form.
3. Section 14 is the **worked toolkits** - attribute closure, candidate key finding, a full 1NF-to-BCNF walkthrough, the lossless-join test, and the dependency-preservation check. This unit is numerical; practise these until fast.
4. Section 15 is the **master comparison table**, Section 16 gives **exam scenario frameworks**, Section 17 lists **common mistakes**, Sections 18-19 are for **revision and practice**.
5. Several deck slides (15, 24-25, 35-37, 40-42, 48-50) carry their tables as **images**. The tables below are faithful reconstructions from the deck's descriptions and the deck's data - treat them as the deck's examples.

---

## 1. Functional Dependency

### 1.1 Definition and notation

- **Functional dependency (FD)** in DBMS is a **relationship between attributes of a table dependent on each other**. It determines the relation of one attribute to another attribute in a database management system.
- FD helps you to **maintain the quality of data** in the database.
- An FD is denoted by an **arrow**: `X -> Y`, read as **"X determines Y"**.
- **X** is the **determinant** attribute; **Y** is the **dependent** attribute.
- Example: `sid -> sname`.

### 1.2 Deck example

Consider a table named **Students**:

```text
StudentID | StudentName | StudentAge
101       | Rahul       | 23
102       | Ankit       | 22
103       | Aditya      | 22
104       | Sahil       | 24
105       | Ankit       | 23
```

The table has the following functional dependencies:

```text
StudentID -> StudentName
StudentID -> StudentAge
```

Note: two students may share a name (Ankit appears twice) and two students may share an age (22 appears twice), so `StudentName -> StudentID` and `StudentAge -> StudentID` do NOT hold. The arrow points from the unique identifier.

---

## 2. Types of Functional Dependency

The deck lists four types:

1. **Multivalued dependency**
2. **Trivial functional dependency**
3. **Non-trivial functional dependency**
4. **Transitive dependency**

### 2.1 Multivalued functional dependency

- Occurs when there are **multiple independent multivalued attributes in a single table**.
- Entities of the dependent set are **not dependent on each other**.
- If `a -> {b, c}` and **there exists no functional dependency between b and c**, then it is a multivalued functional dependency.

Deck example (bike accessories):

```text
bike_model | color | accessory
tu1001     | Black | Helmet
tu1001     | Black | Gloves
tu1001     | Red   | Helmet
tu1001     | Red   | Gloves
```

- Here `X = bike_model`, `Y = color`, `Z = accessory`.
- For each bike model there is a **group of colors** and a **group of accessories**.
- The colors do **not** depend on the accessories, and the accessories do **not** depend on the colors - they are **independent of each other**.
- The sets of color and accessory are linked **only** to bike_model.

### 2.2 Trivial functional dependency

- `X -> Y` is a **trivial** FD if **Y is a subset of X** - the dependent is always a subset of the determinant.
- Symbolically: `A -> B` is trivial if **B is a subset of A**.
- `A -> A` and `B -> B` are also trivial.

Example 1 (attribute sets):

```text
ABC -> AB
ABC -> A
ABC -> ABC
```

Example 2 (table):

```text
roll_no | name | age
42      | abc  | 17
43      | pqr  | 18
44      | xyz  | 18
```

Here `{roll_no, name} -> name` is trivial, since the dependent `name` is a subset of the determinant set `{roll_no, name}`. Similarly `roll_no -> roll_no` is trivial.

### 2.3 Non-trivial functional dependency

- A **non-trivial** FD holds when `A -> B` holds true and **B is not a subset of A**.

Example 1:

```text
Id -> Name
Name -> DOB
```

Example 2 (same roll_no table): `roll_no -> name` is non-trivial because `name` is not a subset of `roll_no`. Similarly `{roll_no, name} -> age` is non-trivial because `age` is not a subset of `{roll_no, name}`.

### 2.4 Transitive dependency

- A transitive dependency is an FD formed **indirectly by two functional dependencies**.

Deck example:

```text
enrol_no | name | dept | building_no
42       | abc  | CO   | 4
43       | pqr  | EC   | 2
44       | xyz  | IT   | 1
45       | abc  | EC   | 2
```

- Here `enrol_no -> dept` and `dept -> building_no`.
- By the **axiom of transitivity**, `enrol_no -> building_no` is a valid FD.
- This is an **indirect** functional dependency, hence called a **transitive** functional dependency.

---

## 3. Properties of Functional Dependencies (Armstrong's Axioms)

Five properties from the deck (the first three are Armstrong's axioms):

| # | Property | Rule | Example |
|---|---|---|---|
| 1 | **Reflexivity** | If Y is a subset of X then `X -> Y` (always valid) | `sid -> sid` |
| 2 | **Augmentation** | If `X -> Y` then `XZ -> YZ` | `sidphoneno -> snamephoneno` |
| 3 | **Transitive** | If `X -> Y` and `Y -> Z` then `X -> Z` | `sid -> sname` and `sname -> city`, then `sid -> city` |
| 4 | **Union** | If `X -> Y` and `X -> Z` then `X -> YZ` | combine two FDs with the same determinant |
| 5 | **Decomposition** | If `X -> YZ` then `X -> Y` and `X -> Z` | split a combined RHS |

Union and Decomposition are **derived rules** (provable from the first three). Reflexivity generates **all trivial FDs**.

---

## 4. Purpose of Normalization

- If a database design is not perfect, it may contain **anomalies** - "like a bad dream for any database administrator". Managing a database with anomalies is next to impossible.
- **Update anomalies** - if data items are scattered and are not linked properly, strange situations arise.
- **Deletion anomalies** - we try to delete a record, but parts of it are left undeleted because of unawareness; the data is also saved somewhere else.
- **Insert anomalies** - we try to insert data in a record that does not exist at all.
- **Normalization** is the database design technique that reduces data redundancy and eliminates these undesirable characteristics.

---

## 5. Data Redundancy and Anomalies

### 5.1 Redundancy

- **Redundancy** means having **multiple copies of the same data** in the database.
- This problem arises when a database is **not normalized**.

Deck example - a student details table with attributes: Student_ID, Name, Contact, College, Course, Rank (contact digits cleaned from the deck slide):

```text
Student_ID | Name    | Contact    | College | Course | Rank
100        | Michael | 7330033438 | GEU     | B.Tech | 1
101        | David   | 7330037343 | GEU     | B.Tech | 1
102        | James   | 7330036375 | GEU     | B.Tech | 1
103        | William | 7330030135 | GEU     | B.Tech | 1
```

- The values of **college name, college rank, and course repeat** in every row.
- Major problems caused by redundancy are called **anomalies**.

### 5.2 Insertion anomaly

- A new student whose **course has not been decided yet cannot be inserted** till the course is decided.
- A record **cannot be inserted without adding unrelated data** (e.g., course details).
- Occurs due to **poor table design and lack of normalization**.
- Note: insertion of a data record is not possible without adding some additional, unrelated data to the record.

### 5.3 Deletion anomaly

- If the details of students in this table are deleted, the **details of the college also get deleted** - which should not occur by common sense.
- Deletion of a record results in **losing unrelated information** stored as part of the deleted record.
- Unrelated data gets deleted along with the intended data; happens because **multiple entities are stored in one table**.
- Note: it is not possible to delete some information without losing some other information in the table as well.

### 5.4 Updation anomaly

- Suppose the **rank of the college changes** - then the change must be made **all over the database**, which is time-consuming and computationally costly.
- All places must be updated; if the update does not occur at all places, the database is in an **inconsistent state**.
- Same data must be updated in multiple rows; **missing one update causes data inconsistency**; caused by data redundancy.

### 5.5 Problems caused due to redundancy (deck list of 6)

| # | Problem | One-line meaning |
|---|---|---|
| 1 | **Data inconsistency and integrity issues** | Multiple copies become inconsistent if all are not updated simultaneously |
| 2 | **Increased storage requirements** | Redundant data consumes extra storage, raising cost and reducing efficiency |
| 3 | **Update anomalies and performance problems** | Changes must be made in multiple places; slower operations, more update errors |
| 4 | **Maintenance complexity** | Managing, updating, and synchronizing copies is time-consuming and error-prone |
| 5 | **Security and privacy risks** | More copies create more points of vulnerability (unauthorized access, breaches) |
| 6 | **Usability and accessibility issues** | Users cannot identify the correct or latest version of data; trust drops |

---
## 6. Normalization and the roadmap of normal forms

- **Normalization** is a database design technique that **reduces data redundancy** and **eliminates undesirable characteristics** like Insertion, Update and Deletion Anomalies.
- Types of normal forms (deck list):

1. First Normal Form (1NF)
2. Second Normal Form (2NF)
3. Third Normal Form (3NF)
4. BCNF (Boyce-Codd Normal Form)
5. Fourth Normal Form (4NF)
6. Fifth Normal Form (5NF)

- Each form is **stronger than the previous one**: a relation in 3NF is automatically in 2NF and 1NF. You always normalize **step by step** - you cannot skip a level in an exam answer.

---

## 7. First Normal Form (1NF)

### 7.1 Definition

- A table is in **1NF** if the **atomicity of the table is 1**: a single cell **cannot hold multiple values** - it must hold only a **single-valued attribute**.
- 1NF **disallows multi-valued attributes, composite attributes, and their combinations**.

### 7.2 Deck example

A students' record table has student roll number, student name, student course, and age. The **course column holds two values** in one cell (deck slide 24 image; reconstructed data):

```text
roll | name  | course       | age
1    | Rahul | C, C++       | 21
2    | Priya | Java         | 22
3    | Aman  | Python, Perl | 20
```

This does **not** follow 1NF, because one cell holds multiple course values.

### 7.3 Fix: flatten the cells

Applying 1NF splits the multi-valued cells into one **row per value** (deck slide 25):

```text
roll | name  | course | age
1    | Rahul | C      | 21
1    | Rahul | C++    | 21
2    | Priya | Java   | 22
3    | Aman  | Python | 20
3    | Aman  | Perl   | 20
```

Now every column holds **atomic, unique values** - atomicity achieved. (Cost: redundancy appears - Rahul's name and age repeat. Later forms handle the resulting dependencies.)

### 7.4 Keys you need before 2NF

**Candidate key:** a set of **one or more columns** that can **identify a record uniquely** in a table; you can use **each candidate key as a primary key**.

**Super key:** a set of **over one key** (i.e., a superset) that can identify a record uniquely; the **primary key is a subset of a super key**.

Relationship: **every candidate key is a super key, but not every super key is a candidate key** (a super key with extra, unnecessary attributes is not minimal). A **prime attribute** is any attribute that is a member of **some** candidate key.

---

## 8. Second Normal Form (2NF)

### 8.1 Definition

- A relation is in 2NF if it is in **1NF**, and **all non-key attributes are fully functionally dependent on the primary key** and **not partially dependent**.
- A **partial dependency** exists when a non-prime attribute depends on a **proper subset (part)** of a composite candidate key.

### 8.2 Deck example (school, teachers, subjects)

A school stores data of teachers and the subjects they teach; a teacher can teach more than one subject.

**TEACHER table:**

```text
TEACHER_ID | SUBJECT  | TEACHER_AGE
25         | Chemistry| 30
25         | Biology  | 30
47         | English  | 35
83         | Math     | 38
83         | Computer | 38
```

- Candidate key: `{TEACHER_ID, SUBJECT}` (composite - teacher 25 appears twice with different subjects).
- Non-prime attribute **TEACHER_AGE depends only on TEACHER_ID**, which is a **proper subset of the candidate key** - a **partial dependency**. That violates 2NF.

### 8.3 Fix: decompose into two tables

**TEACHER_DETAIL table:**

```text
TEACHER_ID | TEACHER_AGE
25         | 30
47         | 35
83         | 38
```

**TEACHER_SUBJECT table:**

```text
TEACHER_ID | SUBJECT
25         | Chemistry
25         | Biology
47         | English
83         | Math
83         | Computer
```

Both tables now have every non-key attribute fully dependent on the whole key: `TEACHER_ID -> TEACHER_AGE` in the first, `{TEACHER_ID, SUBJECT}` is the key of the second. 2NF achieved, and the teacher's age is stored **once**.

Exam shortcut: if every candidate key of a 1NF relation is a **single attribute**, there can be no partial dependency - the relation is automatically in 2NF.

---

## 9. Third Normal Form (3NF)

### 9.1 Definition

- A relation is in **3NF** if it is in **2NF and contains no transitive dependency** (the deck writes "transitive partial dependency"; the intended meaning is a transitive dependency of non-prime attributes - partial ones were already removed by 2NF).
- 3NF reduces **data duplication** and achieves **data integrity**.
- Formal test: for **every non-trivial FD `X -> Y`**, at least one of these must hold:
  1. **X is a super key**, or
  2. **Y is a prime attribute** (each element of Y is part of some candidate key).

### 9.2 Deck example (EMPLOYEE_DETAIL)

```text
EMP_ID | EMP_NAME  | EMP_ZIP | EMP_STATE | EMP_CITY
222    | Harry     | 201010  | UP        | Noida
333    | Stephan   | 02228   | US        | Boston
444    | Lan       | 60007   | US        | Chicago
555    | Katharine | 06389   | UK        | Norwich
666    | John      | 462007  | MP        | Bhopal
```

- Super keys: `{EMP_ID}`, `{EMP_ID, EMP_NAME}`, `{EMP_ID, EMP_NAME, EMP_ZIP}` and so on.
- **Candidate key: `{EMP_ID}`**. Non-prime attributes: all attributes except EMP_ID.
- Dependencies: `EMP_ZIP -> EMP_STATE` and `EMP_ZIP -> EMP_CITY`, while `EMP_ID -> EMP_ZIP`.
- So **EMP_STATE and EMP_CITY transitively depend on the super key EMP_ID** (via EMP_ZIP). Both are non-prime, and EMP_ZIP is not a super key - **3NF violated**.

### 9.3 Fix: move the transitive chain out

Move EMP_CITY and EMP_STATE into a new **EMPLOYEE_ZIP** table with **EMP_ZIP as the primary key**.

**EMPLOYEE table:**

```text
EMP_ID | EMP_NAME  | EMP_ZIP
222    | Harry     | 201010
333    | Stephan   | 02228
444    | Lan       | 60007
555    | Katharine | 06389
666    | John      | 462007
```

**EMPLOYEE_ZIP table:**

```text
EMP_ZIP | EMP_STATE | EMP_CITY
201010  | UP        | Noida
02228   | US        | Boston
60007   | US        | Chicago
06389   | UK        | Norwich
462007  | MP        | Bhopal
```

Now `EMP_ZIP -> EMP_STATE, EMP_CITY` lives in its own table where EMP_ZIP is the key; the transitive chain is gone. 3NF achieved.

---

## 10. Boyce-Codd Normal Form (BCNF)

### 10.1 Definition

- BCNF is also known as **3.5 NF** - the **superior version of 3NF**, developed by **Raymond F. Boyce and Edgar F. Codd** to tackle anomalies **not resolved by 3NF**.
- Conditions:
  1. The table must be in **3NF**.
  2. For **every non-trivial FD `X -> Y`**, **X must be a super key** of that table. (Deck phrasing: "every RHS attribute of the functional dependencies should depend on the super key" / "X has to be part of the super key" - the standard, stricter reading is that the **determinant X itself is a super key**.)
- BCNF is **stricter than 3NF** because it removes 3NF's escape clause ("or Y is prime"). **Every BCNF relation is in 3NF, but not every 3NF relation is in BCNF.**

### 10.2 Deck example (SUBJECT table)

Conditions from the deck:

- Each student can enroll in **multiple subjects**.
- **Multiple professors** can teach a particular subject.
- For each subject, the university **assigns a professor to the student**.
- **One professor teaches only one subject**, but one subject may have two professors.

Reconstructed table (deck slides 35-36 are images):

```text
STUID | SUBJECT | PROFESSOR
101   | DBMS    | Prof. Rao
101   | OS      | Prof. Iyer
102   | DBMS    | Prof. Mehta
103   | DBMS    | Prof. Rao
```

- **`{STUID, SUBJECT}` forms the primary key** - using student_id and subject you can determine all table rows. So **SUBJECT is a prime attribute**.
- Dependencies: `{STUID, SUBJECT} -> PROFESSOR` and, because one professor teaches only one subject, **`PROFESSOR -> SUBJECT`**.
- The table follows **all normal forms except BCNF**: in `PROFESSOR -> SUBJECT`, the determinant **PROFESSOR is a non-prime attribute** and is **not a super key** (PROFESSOR alone does not determine STUID). 3NF still holds because the dependent SUBJECT **is prime** - that is exactly the clause BCNF deletes.

### 10.3 Fix: split into two tables

To transform the table into BCNF, divide it into two parts: one table holds **STUID with PROFESSOR**, the second holds the professor-subject mapping (the deck adds a newly created column **PROFID** as its key).

**STU table:**

```text
STUID | PROFESSOR
101   | Prof. Rao
101   | Prof. Iyer
102   | Prof. Mehta
103   | Prof. Rao
```

**PROF table:**

```text
PROFID | SUBJECT | PROFESSOR
1      | DBMS    | Prof. Rao
2      | OS      | Prof. Iyer
3      | DBMS    | Prof. Mehta
```

- STU has no non-trivial FD with a non-superkey determinant left in it, and PROF has `PROFESSOR -> SUBJECT` with PROFESSOR now the key. **BCNF satisfied** in both.
- Warning (classic viva point): this split can **lose the FD `{STUID, SUBJECT} -> PROFESSOR`** - it is not checked inside any single table, so the decomposition may **not preserve dependencies** (see Section 14.5).

---
## 11. Multivalued Dependencies and Fourth Normal Form (4NF)

### 11.1 Multivalued dependency (MVD)

- An MVD occurs when **two attributes in a table are independent of each other but both depend on a third attribute**.
- An MVD consists of **at least two attributes dependent on a third**, so it always requires **at least three attributes**.
- Notation (ASCII): `A ->> B`, read **"A multidetermines B"** (the deck writes a double arrow).

Deck example (bike manufacturer producing two colors - white and black - of each model every year):

```text
BIKE_MODEL | MANUF_YEAR | COLOR
M2011      | 2008       | White
M2001      | 2008       | Black
M3001      | 2013       | White
M3001      | 2013       | Black
M4006      | 2017       | White
M4006      | 2017       | Black
```

- Columns COLOR and MANUF_YEAR are **dependent on BIKE_MODEL** and **independent of each other**.
- Representation:

```text
BIKE_MODEL ->> MANUF_YEAR
BIKE_MODEL ->> COLOR
```

Read as "BIKE_MODEL multidetermined MANUF_YEAR" and "BIKE_MODEL multidetermined COLOR". (Same pattern as the bike_model/color/accessory table in Section 2.1.)

### 11.2 Fourth Normal Form (4NF)

- A relation is in **4NF** if it is in **BCNF and has no (non-trivial) multi-valued dependency**.
- For a dependency `A ->> B`: if **for a single value of A, multiple values of B exist**, the relation has a multi-valued dependency.

Deck example (STUDENT table, in 3NF but not 4NF; slide 41 image, reconstructed):

```text
STU_ID | STU_COURSE | STU_HOBBY
21     | Computer   | Dancing
21     | Math       | Dancing
21     | Computer   | Singing
21     | Math       | Singing
```

- COURSE and HOBBY are **two independent entities** - there is no relationship between them.
- Student STU_ID 21 has two courses (Computer, Math) and two hobbies (Dancing, Singing), so the table stores their **full cross product** - there is an **MVD on STU_ID** (`STU_ID ->> STU_COURSE` and `STU_ID ->> STU_HOBBY`), which leads to **unnecessary repetition of data**.

### 11.3 Fix: decompose into two tables

**STUDENT_COURSE table:**

```text
STU_ID | STU_COURSE
21     | Computer
21     | Math
```

**STUDENT_HOBBY table:**

```text
STU_ID | STU_HOBBY
21     | Dancing
21     | Singing
```

Each MVD now lives in its own two-column table, the cross-product blow-up disappears (4 rows become 2 + 2), and the original table is recovered by joining on STU_ID. **4NF achieved.**

---

## 12. Relational Decomposition: Lossless Join and Dependency Preservation

### 12.1 What decomposition is

- When a relation in the relational model is **not in an appropriate normal form**, **decomposition** is required: it **breaks the table into multiple tables**.
- If the relation has **no proper decomposition**, it may lead to problems like **loss of information**.
- Decomposition eliminates problems of bad design: **anomalies, inconsistencies, and redundancy**.
- Two required properties (deck's types of decomposition):
  1. **Lossless decomposition**
  2. **Dependency preserving**

### 12.2 Lossless (join) decomposition

- If **information is not lost** from the relation that is decomposed, the decomposition is **lossless**.
- It guarantees that the **join of the decomposed relations results in the same relation** as before decomposition: the **natural join of all the decompositions gives the original relation**.

Deck example - **EMPLOYEE_DEPARTMENT** table:

```text
EMP_ID | EMP_NAME  | EMP_AGE | EMP_CITY  | DEPT_ID | DEPT_NAME
22     | Denim     | 28      | Mumbai    | 827     | Sales
33     | Alina     | 25      | Delhi     | 438     | Marketing
46     | Stephan   | 30      | Bangalore | 869     | Finance
52     | Katherine | 36      | Mumbai    | 575     | Production
60     | Jack      | 40      | Noida     | 678     | Testing
```

Decomposed into two relations:

**EMPLOYEE table:**

```text
EMP_ID | EMP_NAME  | EMP_AGE | EMP_CITY
22     | Denim     | 28      | Mumbai
33     | Alina     | 25      | Delhi
46     | Stephan   | 30      | Bangalore
52     | Katherine | 36      | Mumbai
60     | Jack      | 40      | Noida
```

**DEPARTMENT table:**

```text
DEPT_ID | EMP_ID | DEPT_NAME
827     | 22     | Sales
438     | 33     | Marketing
869     | 46     | Finance
575     | 52     | Production
678     | 60     | Testing
```

Joining the two on the common column **EMP_ID** returns exactly the original six-column relation - hence a **lossless join decomposition**. (The binary test that proves this without joining is in Section 14.4.)

### 12.3 Dependency preservation

- Dependency preservation is an **important constraint** of the database: **at least one decomposed table must satisfy every dependency**.
- If relation R is decomposed into R1 and R2, then each dependency of R must either be **part of R1 or R2**, or be **derivable from the combination** of the functional dependencies of R1 and R2.

Deck example: R(A, B, C, D) with FD set `{A -> BC}`, decomposed into R1(ABC) and R2(AD). This is **dependency preserving** because FD `A -> BC` is a part of relation R1(ABC).

---

## 13. Fifth Normal Form (5NF) and Join Dependencies

### 13.1 Definition

- A relation is in **5NF** if it is in **4NF and contains no join dependency**, and the joining must be **lossless**.
- 5NF is satisfied when tables are **broken into as many tables as possible** to avoid redundancy.
- 5NF is also known as **Project-join normal form (PJ/NF)**.
- A **join dependency** exists when a table can only be correctly reconstructed by joining **three or more** projections - two-way splits are covered by lossless-join binary decomposition.

### 13.2 Deck example (subject, lecturer, semester)

Deck story (slides 48-50 are images; the table below is a reconstruction keeping the deck's narrative: John takes Computer and Math in Semester 1 but does not take Math in Semester 2, and all three columns together act as the primary key):

```text
SUB_NAME | LECTURER | SEMESTER
Computer | John     | Semester 1
Math     | John     | Semester 1
Computer | John     | Semester 2
```

- The combination of **all three fields** is required to identify valid data - no pair of columns is a key.
- Suppose we add **Semester 3** but do not know the subject and lecturer, so we leave LECTURER and SUBJECT as NULL. But **all three columns together form the primary key, so we cannot leave two columns blank** - the design is stuck.
- If we split into only two projections, the join can invent a **spurious row** such as (Math, John, Semester 2) - a combination that never existed. That is the **join dependency** problem.

### 13.3 Fix: decompose into three relations P1, P2, P3

```text
P1(SUB_NAME, LECTURER)   P2(LECTURER, SEMESTER)   P3(SEMESTER, SUB_NAME)

SUB_NAME | LECTURER    LECTURER | SEMESTER     SEMESTER   | SUB_NAME
Computer | John        John     | Semester 1   Semester 1 | Computer
Math     | John        John     | Semester 2   Semester 1 | Math
                                  Semester 2 | Computer
```

Only the **three-way join** P1 join P2 join P3 reproduces exactly the original rows - (Math, John, Semester 2) is filtered out because P3 has no (Semester 2, Math) pair. That lossless three-way recombination is precisely the **5NF (PJ/NF)** condition.

---
## 14. Worked toolkits (the numerical core of this unit)

This section is the practice engine for CO3 numerical questions: closure, keys, a full normalization walkthrough, and the two decomposition checks. Use the running example below throughout.

**Running example - FD set F over ENROLL_FULL(StuID, StuName, DeptID, DeptName, CourseID, Professor):**

```text
F1: StuID -> StuName
F2: StuID -> DeptID
F3: DeptID -> DeptName
F4: Professor -> CourseID      (each professor teaches exactly one course)
F5: StuID, CourseID -> Professor   (one professor assigned per student-course pair)
```

Story: one course may have several professors; the university assigns one professor to each (student, course) pair; each student belongs to one department.

### 14.1 Attribute closure (computing X+)

**Algorithm:** start with X; repeatedly scan F and add the RHS of any FD whose LHS is fully contained in the current set; stop when a full pass adds nothing.

**(StuID)+ step by step:**

```text
Pass | Action used            | Closure so far
0    | start                  | {StuID}
1    | F1: StuID -> StuName   | {StuID, StuName}
1    | F2: StuID -> DeptID    | {StuID, StuName, DeptID}
2    | F3: DeptID -> DeptName | {StuID, StuName, DeptID, DeptName}
3    | no FD adds anything    | STOP
```

**(StuID)+ = {StuID, StuName, DeptID, DeptName}** - not a super key (missing CourseID and Professor).

**(Professor)+ = {Professor, CourseID}** (only F4 applies) - not a super key. Remember this for the BCNF check in 14.3.

**({StuID, CourseID})+ = {StuID, CourseID, Professor, StuName, DeptID, DeptName} = all attributes**, so `{StuID, CourseID}` is a **super key**. Similarly ({StuID, Professor})+ = all attributes (F1, F2, F3 then F4 via Professor), so `{StuID, Professor}` is also a super key.

### 14.2 Finding candidate keys

**Method:** (1) split attributes into L-only (appear only on left sides), R-only (only on right), LR (both), N (neither); every candidate key must contain all L and N attributes; (2) compute the closure of that mandatory set; (3) if it is not a key, add LR attributes one at a time and recompute, keeping only **minimal** sets (drop any set containing a smaller key).

Running example: RHS attributes = {StuName, DeptID, DeptName, CourseID, Professor}; LHS attributes = {StuID, DeptID, Professor, CourseID}. So **L-only = {StuID}**, R-only = {StuName, DeptName}, LR = {DeptID, CourseID, Professor}.

- (StuID)+ = {StuID, StuName, DeptID, DeptName} - not a key.
- Try {StuID, DeptID}: closure = {StuID, DeptID, StuName, DeptName} - not a key.
- Try {StuID, CourseID}: all attributes - **key, minimal**.
- Try {StuID, Professor}: all attributes - **key, minimal** (it contains no other key).
- Any set containing both {StuID, CourseID} or both {StuID, Professor} is a super key, not a candidate key.

**Candidate keys: {StuID, CourseID} and {StuID, Professor}. Prime attributes: StuID, CourseID, Professor.** Non-prime: StuName, DeptID, DeptName.

**Harder drill (exam-style):** R(A, B, C, D, E) with F = {A -> BC, CD -> E, B -> D, E -> A}.

```text
A+  = {A} -> {A,B,C} -> {A,B,C,D} -> {A,B,C,D,E}   => key (minimal)
E+  = {E} -> {A,E} -> {A,B,C,E} -> {A,B,C,D,E}     => key (minimal)
BC+ = {B,C} -> {B,C,D} -> {B,C,D,E} -> all         => key (minimal)
CD+ = {C,D} -> {C,D,E} -> {A,C,D,E} -> all         => key (minimal)
BD+ = {B,D} (no FD applies)                        => not a key
Candidate keys: {A}, {E}, {BC}, {CD}; every attribute is prime.
```

### 14.3 Full walkthrough: unnormalized to BCNF

**Stage 0 - unnormalized table (one row per student, courses as a repeating group):**

```text
StuID | StuName | DeptID | DeptName | (CourseID, Professor) repeating
S1    | Asha    | D1     | CSE      | C1, Prof. Rao | C2, Prof. Iyer
S2    | Rahul   | D2     | ECE      | C1, Prof. Mehta
S3    | Priya   | D1     | CSE      | C2, Prof. Iyer
```

Not 1NF: one row holds multiple (CourseID, Professor) pairs.

**Stage 1 - 1NF: flatten the repeating group, one row per (StuID, CourseID):**

```text
ENROLL_FULL:
StuID | StuName | DeptID | DeptName | CourseID | Professor
S1    | Asha    | D1     | CSE      | C1       | Prof. Rao
S1    | Asha    | D1     | CSE      | C2       | Prof. Iyer
S2    | Rahul   | D2     | ECE      | C1       | Prof. Mehta
S3    | Priya   | D1     | CSE      | C2       | Prof. Iyer
```

Every cell is atomic - **1NF done**. Keys: {StuID, CourseID}, {StuID, Professor}; non-prime: StuName, DeptID, DeptName.

**Stage 2 - 2NF check and fix.** Violations (non-prime attributes depending on a proper subset of the key):

```text
StuID -> StuName        (partial: StuID is part of both candidate keys)
StuID -> DeptID, DeptName (partial)
```

Fix - split off the student facts:

```text
STUDENT(StuID, StuName, DeptID, DeptName)
ENROLL_TEACH(StuID, CourseID, Professor)
```

STUDENT's key is StuID; ENROLL_TEACH's keys are {StuID, CourseID} and {StuID, Professor}. **2NF done.**

**Stage 3 - 3NF check and fix.** STUDENT has `StuID -> DeptID` and `DeptID -> DeptName`, so **DeptName (non-prime) transitively depends on StuID** - 3NF violated. Fix:

```text
STUDENT(StuID, StuName, DeptID)
DEPT(DeptID, DeptName)
ENROLL_TEACH(StuID, CourseID, Professor)
```

ENROLL_TEACH stays: every attribute in it is prime (StuID, CourseID, Professor), so 3NF's "or Y is prime" clause saves it. **3NF done.**

**Stage 4 - BCNF check.** Test every determinant:

```text
STUDENT:     StuID is the key                -> BCNF
DEPT:        DeptID is the key               -> BCNF
ENROLL_TEACH: Professor -> CourseID, but
             (Professor)+ = {Professor, CourseID} -> Professor is NOT a super key
             CourseID is prime (member of {StuID, CourseID})
             => 3NF holds, BCNF FAILS
```

Fix (deck's method, Section 10.3):

```text
R1(StuID, Professor)
R2(Professor, CourseID)    (deck adds a surrogate PROFID key here)
```

R2 has Professor as its key; R1 has no non-trivial FD with a bad determinant. **BCNF done.**

```text
R1: StuID | Professor        R2: Professor  | CourseID
    S1    | Prof. Rao            Prof. Rao   | C1
    S1    | Prof. Iyer           Prof. Iyer  | C2
    S2    | Prof. Mehta          Prof. Mehta | C1
    S3    | Prof. Iyer
```

### 14.4 Lossless-join check (binary test)

**Rule:** R decomposed into R1 and R2 is lossless **iff** R1 intersect R2 functionally determines **at least one of the two tables** (all attributes of R1 or all of R2):

```text
if (R1 intersect R2) -> (R1 - R2)  or  (R1 intersect R2) -> (R2 - R1)  => lossless
```

**Test 1 (deck example, Section 12.2):** EMPLOYEE(EMP_ID, EMP_NAME, EMP_AGE, EMP_CITY) and DEPARTMENT(DEPT_ID, EMP_ID, DEPT_NAME). Common attribute: {EMP_ID}. Each employee belongs to one department, so EMP_ID -> all EMPLOYEE attributes - the intersection determines R1's side. **Lossless.**

**Test 2 (BCNF split, 14.3):** R1(StuID, Professor) intersect R2(Professor, CourseID) = {Professor}, and Professor -> CourseID determines R2. **Lossless.**

**Test 3 (counterexample - lossy):** R(A, B, C) with F = {A -> B} split into R1(A, B) and R2(B, C). Common = {B}; B determines neither side - the test fails. Proof with data:

```text
R: (a1, b1, c1), (a2, b1, c2)
R1 = {(a1,b1), (a2,b1)}   R2 = {(b1,c1), (b1,c2)}
Natural join on B = 4 rows:
(a1,b1,c1) (a1,b1,c2) (a2,b1,c1) (a2,b1,c2)
=> two spurious rows (a1,b1,c2) and (a2,b1,c1) that were never in R => LOSSY
```

Spurious rows = information corruption. A non-empty intersection alone proves nothing - the **functional dependency** from the intersection is what matters.

### 14.5 Dependency-preservation check

**Procedure:** (1) project F onto each Ri (for each FD, intersect the closure of its LHS with Ri); (2) take the union of the projected FD sets; (3) for each original FD X -> Y, compute X+ **under the union**; preserved iff Y is inside that closure.

**Test 1 (deck example):** R(A, B, C, D), F = {A -> BC}, R1(ABC), R2(AD).

```text
F1 = {A -> B, A -> C}   (A -> BC restricted to ABC, split by the decomposition rule)
F2 = {}                 (A -> BC: RHS has nothing in AD)
Union = {A -> B, A -> C}
(A)+ under union = {A,B,C} which covers B and C  => A -> BC preserved
=> DEPENDENCY PRESERVING (matches the deck's conclusion)
```

**Test 2 (BCNF split, 14.3):** R(StuID, CourseID, Professor), F = {(StuID, CourseID) -> Professor, Professor -> CourseID}, R1(StuID, Professor), R2(Professor, CourseID).

```text
F1 = {}                      (no FD survives inside R1)
F2 = {Professor -> CourseID}
Union = {Professor -> CourseID}
Check (StuID, CourseID) -> Professor:
(StuID, CourseID)+ under union = {StuID, CourseID} - Professor never added
=> NOT PRESERVED
```

**Test 3 (3NF split, 14.3):** STUDENT(StuID, StuName, DeptID) + DEPT(DeptID, DeptName): F1 = {StuID -> StuName, StuID -> DeptID}, F2 = {DeptID -> DeptName} - every original FD sits inside one table. **Preserved.**

**The trade-off to quote in exams:** a BCNF decomposition is **always lossless** but **may lose dependency preservation** (Test 2); a 3NF decomposition can always be chosen to be **both lossless and dependency preserving** - that is why 3NF remains the practical target when dependencies must be enforced without joins.

---
## 15. Master comparison table (the exam gold)

### 15.1 The normal forms

| Form | Rule (one line) | Violation you look for | Fix | Deck example |
|---|---|---|---|---|
| **1NF** | Every cell atomic; no multi-valued or composite attributes | A cell holding two values (course = "C, C++") | One row per value | Students' course column |
| **2NF** | In 1NF + every non-key attribute fully depends on the whole key | Partial dependency: non-prime attribute depends on part of a composite key | Split the part-key dependencies into their own tables | TEACHER -> TEACHER_DETAIL + TEACHER_SUBJECT |
| **3NF** | In 2NF + for every non-trivial FD X -> Y: X is a super key OR Y is prime | Transitive dependency of a non-prime attribute (via another non-prime attribute) | Move the transitively dependent attributes to a table keyed on the middle attribute | EMPLOYEE_DETAIL -> EMPLOYEE + EMPLOYEE_ZIP |
| **BCNF** | In 3NF + for every non-trivial FD X -> Y: X **must** be a super key (no "or Y prime" escape) | A non-superkey determinant of a **prime** attribute | Split on the offending FD | SUBJECT -> STU + PROF |
| **4NF** | In BCNF + no non-trivial multivalued dependency | Two independent multi-valued attributes under one determinant (cross-product rows) | One two-column table per MVD | STUDENT -> STUDENT_COURSE + STUDENT_HOBBY |
| **5NF** | In 4NF + no join dependency; recombination must be lossless | A table that only its three-way join can reconstruct correctly | Three projections P1, P2, P3 | Subject/Lecturer/Semester -> P1, P2, P3 |

Strength order: **1NF < 2NF < 3NF < BCNF < 4NF < 5NF**. Each form implies all the earlier ones.

### 15.2 Decomposition properties trade-off

| Property | Meaning | Test | Who guarantees it |
|---|---|---|---|
| **Lossless join** | Natural join of the pieces returns exactly the original rows - no spurious tuples, no lost information | Binary test: R1 intersect R2 -> R1 or -> R2 | Every BCNF decomposition can be made lossless; 3NF decomposition too |
| **Dependency preservation** | Every original FD is enforced inside at least one piece (or derivable from their union) | Project FDs onto each piece; compute closures under the union | 3NF (synthesis) can always be lossless AND dependency preserving; **BCNF may sacrifice preservation** (the PROFESSOR -> SUBJECT split) |

Key line to quote: **"BCNF is always achievable losslessly but not always dependency-preservingly; 3NF is the weakest form for which both properties can always be guaranteed."**

---

## 16. Exam scenario frameworks

### Framework A - "Normalize this table to 2NF/3NF/BCNF step by step"

```text
1. State the FDs you can read from the question's story (determinant -> dependent).
2. 1NF: check cells are atomic; if not, flatten repeating groups (one row per value).
3. Find candidate keys (Toolkit 14.2); mark prime vs non-prime attributes.
4. 2NF: only if the key is composite - list non-prime attributes depending on a
   PROPER PART of the key; split them off with that part as their key.
5. 3NF: hunt chains A -> B -> C where C is non-prime; move C into a table keyed on B.
6. BCNF: for every FD, check the determinant's closure = all attributes (super key);
   if not, split R into (R - Y) + (X, Y) for the offending X -> Y.
7. For every split, verify lossless (intersection -> one side) and note whether
   dependencies survive; restate the final schemas with their keys.
```

### Framework B - "Find the candidate keys of R given FD set F"

```text
1. Write L (left-only), R (right-only), LR (both), N (neither) attribute lists.
2. Every candidate key must contain L-union-N; R-only attributes belong to no key.
3. Compute the closure of L-union-N. If it covers R, that set is the only key.
4. Otherwise extend with LR attributes one at a time; compute closures
   (show each pass: which FD fired, what got added).
5. Keep minimal sets only: discard any superset of an already-found key.
6. Conclude: candidate keys = ..., prime attributes = ..., then answer whatever
   was asked (2NF? 3NF? BCNF?) using prime vs non-prime.
```

### Framework C - "Check whether a decomposition is lossless and dependency preserving"

```text
1. Lossless: common attributes = R1 intersect R2. Find an FD chain proving
   the intersection determines ALL attributes of R1 or of R2 (attribute closures).
   Quote the rule, then conclude lossless/lossy. If no FD works, demonstrate
   spurious rows with two sample tuples.
2. Dependency preservation: project F onto each Ri (restrict RHS to Ri's attributes,
   splitting X -> YZ into X -> Y, X -> Z).
3. For each original FD X -> Y: compute X+ under the UNION of projected FDs.
   Preserved iff Y sits in that closure.
4. Verdict table: one row per FD with preserved / lost. Close with the trade-off
   line (BCNF may lose preservation; 3NF can keep both).
```

### Framework D - "Explain redundancy and the three anomalies with an example"

```text
1. Define redundancy: multiple copies of the same data in an unnormalized table
   (quote the Student/College/ Rank table: GEU, B.Tech, 1 repeated in every row).
2. Insertion anomaly: cannot add a student until the course is decided - the row
   needs unrelated data to exist.
3. Deletion anomaly: deleting the last student row silently destroys the college's
   details - unrelated information dies with the row.
4. Updation anomaly: college rank changes -> must edit every row; one missed row
   leaves the database inconsistent.
5. Close: normalization removes these by storing each fact once (state which
   decomposition fixes this specific table and why it is lossless).
```

---

## 17. Common exam mistakes

1. **Partial vs transitive confusion:** partial = non-prime attribute depends on a *proper subset of a composite key*; transitive = depends via a *chain through another non-prime attribute*. Different tests, different fixes.
2. **Applying 2NF to single-attribute keys:** a 1NF relation whose candidate keys are all single attributes is automatically in 2NF - there is no "part" of the key to depend on.
3. **Quoting only half the 3NF rule:** the condition is "X is a super key **OR Y is prime**". The second branch is exactly what separates 3NF from BCNF.
4. **BCNF vs 3NF difference stated wrongly:** BCNF deletes the "Y is prime" escape - it demands every determinant be a super key. Every BCNF relation is 3NF; a 3NF relation can fail BCNF (the SUBJECT table).
5. **Assuming every BCNF decomposition preserves dependencies:** it does not. The PROFESSOR -> SUBJECT split loses `{STUID, SUBJECT} -> PROFESSOR`. Only 3NF guarantees both properties are achievable together.
6. **Lossless test done wrong:** the intersection must **functionally determine** one of the two tables. "The tables share a column" is not enough.
7. **Believing decomposition always loses information:** a lossless-join decomposition loses nothing - spurious rows appear only in bad (lossy) splits.
8. **Treating 1NF as a key rule:** 1NF is only about atomic cells; keys play no role until 2NF.
9. **Forgetting trivial FDs are excluded from checks:** `A -> A`, `ABC -> AB` always hold; 3NF/BCNF tests consider **non-trivial** FDs only.
10. **Candidate key vs super key mix-up:** every candidate key is a super key, but a super key may carry extra attributes; the primary key is simply the *chosen* candidate key.
11. **Prime attribute defined narrowly:** prime = member of **some candidate key**, not only of the primary key. In the BCNF example SUBJECT is prime because `{STUID, SUBJECT}` is a key.
12. **MVD written with one arrow:** the multivalued dependency is `A ->> B` and needs **at least three attributes**, with the two dependents independent of each other (bike: color and accessory/accessories).
13. **Expecting 4NF to follow from BCNF automatically:** a BCNF table can still violate 4NF - FDs may be clean while MVDs (COURSE x HOBBY cross-product) remain.
14. **Calling 5NF a two-table form:** 5NF (Project-join normal form) is about **join dependencies** - needing a three-way (or more) join for lossless recombination.
15. **Closure computation stopped early:** you must re-scan the whole FD set after every addition until a full pass adds nothing; missing one cascade (DeptID -> DeptName) flips the answer.
16. **Missing the union rule in preservation checks:** an FD counts as preserved if it is **derivable** (A -> B, A -> C together give A -> BC) - it need not appear verbatim in one piece.
17. **"3.5NF" with no definition:** if you write that BCNF is 3.5NF, immediately give the super-key rule - the nickname alone earns nothing.
18. **Describing the update anomaly vaguely:** it is specifically about changing **repeated copies in multiple rows** and the inconsistency caused by missing one - not about any update being slow.

---
## 18. Rapid revision

### 18.1 One-line definitions

| Term | Definition |
|---|---|
| Functional dependency | `X -> Y`: X determines Y; X is the determinant, Y the dependent |
| Trivial FD | `X -> Y` where Y is a subset of X (also `A -> A`) |
| Non-trivial FD | `X -> Y` where Y is not a subset of X |
| Transitive dependency | `X -> Z` formed indirectly through `X -> Y` and `Y -> Z` |
| Multivalued dependency | `A ->> B`: B's set of values depends only on A, independent of all other attributes; needs at least 3 attributes |
| Reflexivity | If Y is a subset of X, then `X -> Y` always holds |
| Augmentation | If `X -> Y` then `XZ -> YZ` |
| Transitivity rule | If `X -> Y` and `Y -> Z` then `X -> Z` |
| Union rule | If `X -> Y` and `X -> Z` then `X -> YZ` |
| Decomposition rule | If `X -> YZ` then `X -> Y` and `X -> Z` |
| Redundancy | Multiple copies of the same data in the database (an unnormalized design) |
| Anomaly | A data problem caused by redundancy: insertion, deletion, or updation |
| Normalization | Design technique reducing redundancy and eliminating anomalies |
| 1NF | Every cell holds a single atomic value |
| 2NF | 1NF + no non-prime attribute partially depends on a composite key |
| 3NF | 2NF + every non-trivial FD `X -> Y` has X a super key or Y prime |
| BCNF | 3NF + every determinant of a non-trivial FD is a super key (aka 3.5NF) |
| 4NF | BCNF + no non-trivial multivalued dependency |
| 5NF | 4NF + no join dependency; lossless recombination (aka Project-join NF, PJ/NF) |
| Candidate key | Minimal attribute set uniquely identifying a record; any of them can be the primary key |
| Super key | Any attribute set (of one or more keys) that uniquely identifies a record; primary key is a subset of a super key |
| Prime attribute | Member of some candidate key |
| Partial dependency | Non-prime attribute depending on a proper subset of a composite candidate key |
| Full functional dependency | Attribute depending on the whole (composite) key, not a part |
| Attribute closure (X+) | All attributes reachable from X by repeatedly applying F |
| Lossless decomposition | Join of the pieces reproduces exactly the original relation |
| Dependency preservation | Every original FD holds inside at least one decomposed table, or is derivable from their union |
| Join dependency | Constraint requiring a three-or-more-way join for lossless reconstruction |

### 18.2 Mnemonics

- Normal forms in order and their killer test: **"All People Trust Super Memos & Jokes"** = Atomic (1NF), Partial (2NF), Transitive (3NF), Superkey (BCNF), MVD (4NF), JD (5NF).
- Anomalies: **"I-U-D"** - Insertion, Updation, Deletion.
- Armstrong's axioms: **"RAT"** (Reflexivity, Augmentation, Transitivity) plus the derived **"U-D"** (Union, Decomposition).
- 3NF test: **"SOP"** - Superkey Or Prime.
- Lossless test: **"Intersect determines a side."**
- BCNF: **"Every determinant wears the crown"** (is a super key).
- MVD: **"Three to tango"** - a multivalued dependency always needs at least three attributes.

### 18.3 Quick reference

```text
FD        : X -> Y | determinant -> dependent | sid -> sname
Trivial   : Y subset of X | ABC -> AB | A -> A
Transitive: X -> Y, Y -> Z  =>  X -> Z | enrol_no -> dept -> building_no
Axioms    : Reflexivity | Augmentation | Transitivity (+ Union, Decomposition)
Anomalies : insert (need unrelated data) | delete (lose unrelated data)
            | update (fix every copy or become inconsistent)
Keys      : candidate = minimal unique | super = any unique superset
            | primary = chosen candidate | prime = in some candidate key
1NF       : atomic cells only | split multi-valued cells into rows
2NF       : no partial dependency on a part of a composite key
3NF       : X superkey OR Y prime | kills transitive chains
BCNF      : X superkey, no exceptions | 3.5NF | may lose dependency preservation
4NF       : BCNF + no MVD | A ->> B needs >= 3 attributes
5NF       : 4NF + no join dependency | PJ/NF | three projections P1,P2,P3
Lossless  : (R1 n R2) -> R1 or (R1 n R2) -> R2 | else spurious rows
DepPres   : project FDs to each Ri | check X+ under union of projections
Trade-off : BCNF always lossless, maybe not DepPres | 3NF can have both
Exam      : no past papers | expect: closure, keys, normalize-to-BCNF,
            lossless + DepPres checks, anomaly definitions
```

---

## 19. Practice questions

### 19.1 MCQs

1. In the FD `X -> Y`, X is called the:
   - A) Dependent attribute
   - B) Determinant attribute
   - C) Candidate key
   - D) Foreign key

2. `X -> Y` is a trivial functional dependency when:
   - A) Y is a subset of X
   - B) X is a subset of Y
   - C) X and Y are disjoint
   - D) Y is a primary key

3. Which of the following is trivial for attribute set ABC?
   - A) ABC -> D
   - B) ABC -> A
   - C) A -> BC
   - D) B -> C

4. In the Students table (StudentID, StudentName, StudentAge), which is a valid non-trivial FD?
   - A) StudentName -> StudentID
   - B) StudentAge -> StudentID
   - C) StudentID -> StudentAge
   - D) StudentAge -> StudentName

5. `enrol_no -> dept` and `dept -> building_no` together give `enrol_no -> building_no`. This is a:
   - A) Trivial dependency
   - B) Multivalued dependency
   - C) Transitive dependency
   - D) Partial dependency

6. A multivalued functional dependency `a -> {b, c}` requires that:
   - A) b functionally determines c
   - B) c functionally determines b
   - C) No functional dependency exists between b and c
   - D) b and c are both prime attributes

7. If `X -> Y` then `XZ -> YZ` is the Armstrong property called:
   - A) Reflexivity
   - B) Augmentation
   - C) Union
   - D) Decomposition

8. If `X -> Y` and `X -> Z` then `X -> YZ` is the:
   - A) Union rule
   - B) Transitivity rule
   - C) Reflexivity rule
   - D) Augmentation rule

9. A relation is in 1NF when:
   - A) It has no partial dependencies
   - B) It has no transitive dependencies
   - C) Every cell holds a single atomic value
   - D) Every determinant is a super key

10. A candidate key is:
    - A) Any set of columns with duplicate-free values
    - B) A minimal set of columns identifying a record uniquely, usable as primary key
    - C) Always a single column
    - D) A subset of the primary key

11. Which statement about super keys is correct?
    - A) Every super key is a candidate key
    - B) The primary key is a subset of a super key
    - C) Super keys must be minimal
    - D) Super keys cannot contain the primary key

12. In the TEACHER table (TEACHER_ID, SUBJECT, TEACHER_AGE) with key {TEACHER_ID, SUBJECT}, the dependency `TEACHER_ID -> TEACHER_AGE` violates:
    - A) 1NF
    - B) 2NF (partial dependency)
    - C) 3NF (transitive dependency)
    - D) BCNF

13. A relation is in 3NF if, for every non-trivial FD X -> Y:
    - A) X is a super key or Y is a prime attribute
    - B) X is a candidate key and Y is non-prime
    - C) Y is always a super key
    - D) X and Y are both prime

14. EMPLOYEE_DETAIL has EMP_ID -> EMP_ZIP and EMP_ZIP -> (EMP_STATE, EMP_CITY). This violates:
    - A) 1NF
    - B) 2NF
    - C) 3NF
    - D) 4NF

15. BCNF was developed by:
    - A) Codd only
    - B) Raymond F. Boyce and Edgar F. Codd
    - C) Armstrong
    - D) Boyce and Chamberlin

16. In the SUBJECT table (STUID, SUBJECT, PROFESSOR) with `PROFESSOR -> SUBJECT`, the table fails BCNF because:
    - A) SUBJECT is a non-prime attribute
    - B) PROFESSOR is not a super key but determines the prime attribute SUBJECT
    - C) STUID alone is the primary key
    - D) The table is not in 1NF

17. A multivalued dependency always requires at least:
    - A) Two attributes
    - B) Three attributes
    - C) Four attributes
    - D) One attribute

18. A relation is in 4NF if it is in BCNF and:
    - A) Has no join dependency
    - B) Has no multivalued dependency
    - C) Has no partial dependency
    - D) Has no candidate key

19. R(A, B, C, D) with FD A -> BC decomposed into R1(ABC) and R2(AD) is dependency preserving because:
    - A) A -> BC is stored in both tables
    - B) A -> BC is a part of R1(ABC)
    - C) R2 holds all FDs
    - D) The union of keys is a super key

20. 5NF is also known as:
    - A) Project-join normal form (PJ/NF)
    - B) 3.5NF
    - C) Domain-key normal form
    - D) Elementary key normal form

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | X determines Y; X is the determinant |
| 2 | A | Trivial: dependent is a subset of the determinant |
| 3 | B | A is a subset of ABC, so ABC -> A is trivial |
| 4 | C | StudentID uniquely determines the age; names/ages repeat so the reverse fails |
| 5 | C | Indirect FD through dept - transitivity rule |
| 6 | C | MVD: the dependents are independent of each other |
| 7 | B | Augmentation adds the same attributes to both sides |
| 8 | A | Union combines FDs with the same determinant |
| 9 | C | 1NF = atomicity of 1; single-valued cells |
| 10 | B | Candidate key = minimal unique identifier; each can be primary |
| 11 | B | Primary key is a subset of a super key; candidate keys are the minimal ones |
| 12 | B | TEACHER_AGE depends on TEACHER_ID, a proper subset of the composite key |
| 13 | A | The full 3NF test has the "or Y is prime" branch |
| 14 | C | EMP_STATE, EMP_CITY transitively depend on EMP_ID via EMP_ZIP |
| 15 | B | Boyce and Codd - hence 3.5NF |
| 16 | B | PROFESSOR's closure is {PROFESSOR, SUBJECT}, not the whole table |
| 17 | B | Two dependents plus the determinant - at least three attributes |
| 18 | B | 4NF = BCNF + no non-trivial MVD |
| 19 | B | The FD lives inside R1, matching the deck's example |
| 20 | A | 5NF = Project-join normal form |

---
### 19.2 Short-answer questions

**Q1. Define functional dependency with notation and an example.**

**Answer:** An FD is a relationship between attributes of a table where one attribute determines another; denoted `X -> Y` ("X determines Y"), X = determinant, Y = dependent. It maintains data quality. Example: in Students(StudentID, StudentName, StudentAge), `StudentID -> StudentName` and `StudentID -> StudentAge`; since names and ages repeat, the reverse arrows do not hold.

---

**Q2. Distinguish trivial and non-trivial functional dependencies with examples.**

**Answer:** Trivial: `X -> Y` holds because Y is a subset of X - always true, carries no constraint: `ABC -> AB`, `{roll_no, name} -> name`, `roll_no -> roll_no`. Non-trivial: `X -> Y` holds with Y not a subset of X - a real constraint: `roll_no -> name`, `{roll_no, name} -> age`, `Id -> Name`.

---

**Q3. State the five properties of functional dependencies.**

**Answer:** Reflexivity (Y subset of X implies `X -> Y`); Augmentation (`X -> Y` implies `XZ -> YZ`); Transitivity (`X -> Y`, `Y -> Z` imply `X -> Z`); Union (`X -> Y`, `X -> Z` imply `X -> YZ`); Decomposition (`X -> YZ` implies `X -> Y` and `X -> Z`). The first three are Armstrong's axioms; the last two are derived.

---

**Q4. Explain the three anomalies with the student-college table.**

**Answer:** Redundant columns (College, Course, Rank repeat in every row) cause: **insertion anomaly** - a new student with an undecided course cannot be inserted (the row needs unrelated data); **deletion anomaly** - deleting a student's row destroys the college's details stored only there; **updation anomaly** - a college rank change must be written to every row, and one missed row leaves the database inconsistent.

---

**Q5. Define candidate key and super key. How are they related?**

**Answer:** Candidate key: a set of one or more columns that identifies a record uniquely, and each candidate key can serve as the primary key. Super key: a set of over one key (any superset) that identifies a record uniquely; the primary key is a subset of a super key. Every candidate key is a super key; candidate keys are exactly the **minimal** super keys.

---

**Q6. Why is the TEACHER(TEACHER_ID, SUBJECT, TEACHER_AGE) table not in 2NF, and how is it fixed?**

**Answer:** The candidate key is {TEACHER_ID, SUBJECT}; non-prime TEACHER_AGE depends on TEACHER_ID alone - a proper subset of the key (a partial dependency), since a teacher has one age across all subjects taught. Fix: decompose into TEACHER_DETAIL(TEACHER_ID, TEACHER_AGE) and TEACHER_SUBJECT(TEACHER_ID, SUBJECT); each non-key attribute now depends on its table's whole key.

---

**Q7. State the BCNF condition and explain why every BCNF relation is in 3NF but not vice versa.**

**Answer:** BCNF: the relation is in 3NF and every determinant of a non-trivial FD is a super key. 3NF allows one escape: an FD `X -> Y` may survive with X not a super key if Y is prime. BCNF deletes that escape, so any BCNF relation satisfies 3NF's looser test automatically. The converse fails: SUBJECT(STUID, SUBJECT, PROFESSOR) is 3NF (SUBJECT is prime) but not BCNF, because PROFESSOR -> SUBJECT has a non-superkey determinant.

---

**Q8. What is a lossless join decomposition and how do you test it for two tables?**

**Answer:** A decomposition is lossless when the natural join of the decomposed relations reproduces exactly the original relation - no information lost, no spurious tuples. Binary test: R1 and R2 are lossless iff the common attributes (R1 intersect R2) functionally determine all attributes of R1 or all of R2. Example: EMPLOYEE(EMP_ID, ...) and DEPARTMENT(DEPT_ID, EMP_ID, ...) share EMP_ID, which determines the employee side - lossless.

---

### 19.3 Long-answer questions

**Q1. Explain the types of functional dependencies with the deck's examples.**

**Answer:** Four types with examples: multivalued (bike_model/color/accessory - color and accessory sets both hang off bike_model, independent of each other, `a -> {b, c}`); trivial (ABC -> AB; {roll_no, name} -> name); non-trivial (roll_no -> name; {roll_no, name} -> age); transitive (enrol_no -> dept -> building_no, hence enrol_no -> building_no). Include the Students table for the basic arrow (Section 2).

---

**Q2. Discuss the purpose of normalization: redundancy, the three anomalies, and the six problems redundancy causes.**

**Answer:** Define redundancy (multiple copies of the same data in an unnormalized design) with the Student/College/Rank table; explain insertion, deletion, updation anomalies as concrete events on that table; close with the deck's six problems of redundancy: inconsistency/integrity, storage, update cost and performance, maintenance complexity, security and privacy exposure, usability/confidence (Sections 4-5).

---

**Q3. Demonstrate 1NF with the students' course table, then define candidate key and super key with the relationship between them.**

**Answer:** Show the non-1NF table (course cell = "C, C++"), flatten to one row per value, note atomicity achieved and redundancy introduced; then candidate key (minimal unique identifier, usable as primary key), super key (superset that is still unique; primary key is a subset of a super key), and the primality rule used by 3NF/BCNF (Sections 7 and 7.4).

---

**Q4. Explain 2NF with the TEACHER table: identify the partial dependency and give the decomposition.**

**Answer:** Definition (1NF + full functional dependence of non-key attributes on the key); show TEACHER(TEACHER_ID, SUBJECT, TEACHER_AGE), key {TEACHER_ID, SUBJECT}, TEACHER_AGE depends on TEACHER_ID only = partial dependency; decompose into TEACHER_DETAIL and TEACHER_SUBJECT; add the shortcut: single-attribute keys are automatically 2NF (Section 8).

---

**Q5. Explain 3NF with EMPLOYEE_DETAIL: state the formal condition, find the violation, decompose.**

**Answer:** Definition (2NF + no transitive dependency; formal test: X super key or Y prime for every non-trivial FD); show the table, super keys ({EMP_ID}, {EMP_ID, EMP_NAME}, ...), candidate key {EMP_ID}; trace EMP_ID -> EMP_ZIP -> (EMP_STATE, EMP_CITY) with non-prime victims; decompose into EMPLOYEE(EMP_ID, EMP_NAME, EMP_ZIP) and EMPLOYEE_ZIP(EMP_ZIP, EMP_STATE, EMP_CITY) with EMP_ZIP as primary key (Section 9).

---

**Q6. Explain BCNF with the SUBJECT table and show why the fix may not preserve dependencies.**

**Answer:** BCNF = 3.5NF, Boyce and Codd, superkey rule; the SUBJECT(STUID, SUBJECT, PROFESSOR) setup (student takes many subjects, several professors per subject, one professor one subject); keys {STUID, SUBJECT} and {STUID, PROFESSOR}; FD PROFESSOR -> SUBJECT with PROFESSOR not a super key but SUBJECT prime - 3NF yes, BCNF no; split into STU(STUID, PROFESSOR) and PROF(profid, subject, professor); then note the lost FD {STUID, SUBJECT} -> PROFESSOR is checked nowhere - dependency preservation sacrificed (Sections 10 and 14.5).

---

**Q7. Explain multivalued dependency and 4NF with the bike and student-hobby examples.**

**Answer:** MVD definition (independent multivalued attributes under one determinant; at least three attributes; `BIKE_MODEL ->> MANUF_YEAR`, `BIKE_MODEL ->> COLOR`); the STUDENT(STU_ID, STU_COURSE, STU_HOBBY) cross-product blow-up for student 21; 4NF = BCNF + no non-trivial MVD; decompose into STUDENT_COURSE and STUDENT_HOBBY and show the row count drop (Section 11).

---

**Q8. Explain lossless join decomposition and dependency preservation with the deck's examples, including the checks.**

**Answer:** Decomposition definition and why improper splitting loses information; lossless definition with the EMPLOYEE_DEPARTMENT -> EMPLOYEE + DEPARTMENT example and the join-back proof; the binary intersection test with a lossy counterexample showing spurious rows; dependency preservation definition with R(A,B,C,D), A -> BC, R1(ABC), R2(AD); the projection-and-closure check and the BCNF trade-off (Sections 12 and 14.4-14.5).

---

## 20. Glossary

| Term | Meaning |
|---|---|
| Functional dependency (FD) | Constraint `X -> Y`: each X value determines exactly one Y value |
| Determinant | The left-hand side attribute(s) of an FD |
| Dependent | The right-hand side attribute of an FD |
| Trivial FD | FD whose dependent is a subset of its determinant (always true) |
| Non-trivial FD | FD whose dependent is not a subset of its determinant |
| Transitive dependency | Indirect FD formed through an intermediate attribute (`X -> Y`, `Y -> Z`) |
| Multivalued dependency (MVD) | `A ->> B`: B's value-set depends only on A; B is independent of every other attribute |
| Armstrong's axioms | Reflexivity, Augmentation, Transitivity - sound and complete inference rules |
| Union / Decomposition rule | Combine FDs with the same determinant / split a combined RHS |
| Redundancy | Same data stored in multiple places in an unnormalized database |
| Insertion anomaly | Cannot insert a record without adding unrelated data |
| Deletion anomaly | Deleting one fact silently destroys another fact stored in the same row |
| Updation anomaly | Changing repeated data requires touching every copy; missed copies cause inconsistency |
| Normalization | Stepwise design technique (1NF to 5NF) removing redundancy and anomalies |
| Atomicity (1NF) | Property that a cell holds exactly one value |
| Candidate key | Minimal set of attributes uniquely identifying a record |
| Super key | Any attribute superset that uniquely identifies a record |
| Primary key | The candidate key chosen to identify tuples |
| Prime attribute | Attribute belonging to some candidate key |
| Partial dependency | Non-prime attribute depending on part of a composite candidate key |
| Full functional dependency | Dependence on the entire composite key |
| 1NF / 2NF / 3NF | Atomic cells / no partial dependency / no transitive dependency of non-prime attributes |
| BCNF | 3.5NF; every determinant of a non-trivial FD is a super key |
| 4NF | BCNF plus no non-trivial multivalued dependency |
| 5NF (PJ/NF) | 4NF plus no join dependency; lossless project-join recombination |
| Join dependency | Constraint satisfied only when a three-or-more-way join reconstructs the table losslessly |
| Decomposition | Breaking one relation into several to reach a target normal form |
| Lossless join decomposition | Decomposition whose natural join returns exactly the original relation |
| Dependency preservation | Every original FD enforceable inside the decomposed tables (directly or by inference) |
| Attribute closure (X+) | Set of all attributes determined by X under a given FD set |

---

## 21. Unit 3 checklist

- [ ] Define FD with notation (determinant, dependent) and the Students table example.
- [ ] Give all four FD types with the deck's examples (multivalued, trivial, non-trivial, transitive).
- [ ] Recite the five FD properties (RAT + Union, Decomposition) with one example each.
- [ ] Define redundancy and the three anomalies on the Student/College/Rank table.
- [ ] List the six problems caused by redundancy.
- [ ] Define 1NF, spot a multi-valued cell, and flatten it.
- [ ] Define candidate key, super key, primary key, prime attribute and their relationships.
- [ ] TEACHER example: identify the partial dependency and write the 2NF decomposition.
- [ ] Quote the full 3NF condition (X super key OR Y prime) and fix EMPLOYEE_DETAIL.
- [ ] Quote the BCNF condition, work the SUBJECT example, and split it correctly.
- [ ] Write MVDs with `->>` and explain why at least three attributes are needed.
- [ ] Fix the STUDENT(STU_ID, COURSE, HOBBY) table into 4NF.
- [ ] Define join dependency, PJ/NF, and the P1/P2/P3 three-way split.
- [ ] Compute X+ by the iterate-until-stable algorithm (do one in under two minutes).
- [ ] Find candidate keys using the L/R/LR method; list prime attributes.
- [ ] Run the full 1NF -> 2NF -> 3NF -> BCNF walkthrough on a fresh table.
- [ ] Apply the lossless test (intersection -> one side) and produce a lossy counterexample.
- [ ] Check dependency preservation by projecting FDs and closing under the union.
- [ ] State the BCNF-vs-3NF trade-off line (lossless vs dependency preserving).
- [ ] Fill the master comparison table (Section 15) from memory.

---

**Next chapter when you are ready:** Unit 4 - Constraints, Views and PL/SQL. Say "unit 4".
