# Unit 4: Constraints, Views and PL/SQL

**Course:** 23CSE2022 - Database Management System  
**Unit:** IV - Constraints, Views and PL/SQL (9 hours) | **CO4: Apply integrity constraints and views in SQL and develop PL/SQL program units (stored procedures, functions, cursors, triggers) for reliable database processing** *(derived from the Unit IV syllabus - the deck's opening slides list no course outcomes)*  
**Prepared from:** `UNIT IV.pptx.pdf` (60 slides) - MIT School of Computing. Syllabus: Constraints - what they are, types, integrity constraints; Views - introduction, data independence, security, updates on views, comparison between tables and views; SQL - data definition, aggregate functions, null values, nested subqueries; PL/SQL - concept of stored procedures, functions, cursors, triggers.

---

## 0. How to use these notes

1. Sections 1-3 are the **constraints base** (definition, the six types with syntax, integrity categories, cascading actions, transaction problems) - short-answer territory and the raw material for every "write the CREATE TABLE" task.
2. Sections 4-8 are **views** - creation, views on views, view expansion, materialized views, the four updatable-view conditions, tables vs views, and security. The updatable conditions and the comparison table repeat in exams.
3. Sections 9-12 are **SQL** - DDL, aggregate functions with GROUP BY/HAVING, null values and three-valued logic, and nested subqueries (IN/ANY/ALL/EXISTS/correlated).
4. Sections 13-17 are **PL/SQL** - block structure, stored procedures vs functions, triggers with :NEW/:OLD, and cursors with the five lifecycle steps. Write the code examples out by hand; the exam asks for code.
5. Section 18 is the **master comparison set** and Section 19 gives **answer frameworks**. This course has **no past papers**, so the frameworks replace a past-paper walkthrough - practise them on invented scenarios from the syllabus wording. Sections 20-21 are rapid revision, Section 22 has practice questions with answers.

---

## 1. Constraints: what they are and why they matter

**Definition (deck):** Constraints are **rules enforced on data tables/columns** to maintain the **integrity and accuracy** of the data within a database.

**Purpose (deck, 3):** ensure **data quality**, **prevent invalid data entry**, and maintain **consistency**.

**Deck examples of constraint-driven rules:**

| Rule from the deck | Constraint that enforces it |
|---|---|
| A checking account must have a balance greater than $10,000.00 | CHECK on the balance column |
| A salary of a bank employee must be at least $4.00 an hour | CHECK on the salary column |
| A customer must have a (non-null) phone number | NOT NULL on the phone column |

**Why constraints matter (deck's importance trio):**

| Benefit | What the deck says |
|---|---|
| Data integrity | Prevents insertion of invalid data that could compromise the database's accuracy |
| Consistency | Enforces rules across the database, maintaining relationships and preventing data anomalies |
| Performance | Optimizes data retrieval and indexing by ensuring data is structured and predictable |

---

## 2. Types of constraints

The deck's list: **Primary Key, Foreign Key, Unique, Check**. The domain-integrity slides add **NOT NULL, DEFAULT, and ENUM** as the remaining enforcement tools. Syntax below uses the deck's examples.

### 2.1 Primary key constraint

- **Definition (deck):** ensures each record in a table is **uniquely identifiable**.
- **Usage (deck):** primary keys are crucial for identifying individual records and are **often indexed for fast retrieval**.

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,   -- unique and non-null
    OrderDate DATE NOT NULL,
    CustomerID INT NOT NULL
);
```

Table-level form (useful for composite keys):

```sql
CONSTRAINT pk_orders PRIMARY KEY (OrderID)
```

Worth quoting: a primary key is **UNIQUE + NOT NULL**, and a table has **one** primary key.

### 2.2 Foreign key constraint

- **Definition (deck):** establishes a **link between two tables** and ensures **referential integrity**.
- **Usage (deck):** maintains relationships between tables, preventing actions that would destroy links between tables.
- **Deck syntax:** `foreign key (dept_name) references department` - by default a foreign key references the **primary-key attributes** of the referenced table; SQL allows an explicit attribute list: `foreign key (dept_name) references department (dept_name)`.

```sql
CREATE TABLE Course (
    course_id VARCHAR(8) PRIMARY KEY,
    title VARCHAR(50) NOT NULL,
    dept_name VARCHAR(20),
    FOREIGN KEY (dept_name) REFERENCES Department (dept_name)
);
```

### 2.3 Unique constraint

- **Definition (deck):** ensures that **all values in a column (or a set of columns) are unique**.
- **Usage (deck):** useful for ensuring uniqueness where a primary key is not appropriate, or when **combined keys** need to be unique.

```sql
CREATE TABLE Employee (
    EmpID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE
);
```

Composite unique pair:

```sql
CONSTRAINT uq_order_item UNIQUE (order_id, product_id)
```

### 2.4 Check constraint

- **Definition (deck):** validates the data in a column to meet a **specific condition or range of values**.
- **Usage (deck):** provides more granular control over what data can be inserted or updated.

```sql
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100),
    Age INT CHECK (Age >= 18 AND Age <= 65)
);
```

### 2.5 NOT NULL

- Guarantees a value is **always supplied** - part of domain integrity in the deck's table.

```sql
OrderDate DATE NOT NULL
```

### 2.6 DEFAULT (and ENUM)

- **DEFAULT** supplies a value when the insert omits one. **ENUM** (MySQL) is a string object taking **one value from a predefined list**; a value outside the list raises an error.

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    OrderDate DATE NOT NULL,
    Status ENUM('Pending', 'Shipped', 'Delivered') DEFAULT 'Pending'
);
```

If no status is provided during insertion, the value is set to 'Pending'.

---

## 3. Integrity constraints and their categories

**Definition (deck):** an integrity constraint is a **set of rules that ensures the accuracy and consistency of data** in a database - only **valid and correct data** is entered, data corruption is prevented, and the **logical relationships** between the data are maintained.

### 3.1 Integrity types and MySQL support (deck table - memorize)

| Integrity type | MySQL feature(s) |
|---|---|
| Entity integrity | Primary key, unique key constraints |
| Referential integrity | Foreign key constraints |
| Domain integrity | Data types, NOT NULL, CHECK, ENUM values, default values |
| Data consistency | Transactions, triggers, constraints (ACID properties) |
| Data durability | Backup and recovery tools (e.g., mysqldump, replication) |

### 3.2 Entity integrity

Entity integrity ensures that **every table has a primary key** and that the primary key values are **unique and not NULL**. Deck example: in an Orders table, OrderID must be unique for each record and cannot be NULL - maintained by the PRIMARY KEY constraint (Section 2.1).

### 3.3 Domain integrity

Domain integrity restricts values in a column to a **specific range or set of values**, achieved through **CHECK constraints, data types, ENUM, and NOT NULL**.

- Range: the Age column must be an integer between 18 and 65, so invalid ages such as 15 or 70 cannot be inserted (Section 2.4).
- Set: the ENUM status column accepts only 'Pending', 'Shipped', or 'Delivered', with 'Pending' as the DEFAULT (Section 2.6).

### 3.4 Referential integrity

- **Definition (deck):** ensures that a value that appears in one relation for a given set of attributes also appears for a certain set of attributes in another relation. Example: if "Biology" appears in a tuple of the instructor relation, a tuple for "Biology" must exist in the department relation.
- **Foreign key definition (deck):** let A be a set of attributes, and let R and S be two relations that contain attributes A, where A is the **primary key of S**. A is a **foreign key of R** if, for any values of A appearing in R, those values also appear in S.

### 3.5 Cascading actions in referential integrity

- **Normal procedure:** when a referential-integrity constraint is violated, **reject** the action that caused the violation.
- **Alternative for delete or update:** cascade the change.

```sql
CREATE TABLE Course (
    course_id VARCHAR(8),
    dept_name VARCHAR(20),
    FOREIGN KEY (dept_name) REFERENCES Department
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

- Instead of cascade, the deck lists: **set null** and **set default**.

### 3.6 Integrity constraint violations during transactions

Deck problem: a person table holds its own parents as foreign keys, so a constraint fires while inserting the first people.

```sql
CREATE TABLE person (
    ID CHAR(10),
    name CHAR(40),
    mother CHAR(10),
    father CHAR(10),
    PRIMARY KEY (ID),
    FOREIGN KEY (father) REFERENCES person,
    FOREIGN KEY (mother) REFERENCES person
);
```

The deck's three ways to insert a tuple without violation:

1. **Insert father and mother of a person before inserting the person.**
2. **Set father and mother to null initially, update after inserting all persons** - not possible if those attributes are declared NOT NULL.
3. **Defer constraint checking** to the end of the transaction.

---

## 4. Views: introduction

- It is **not desirable for all users to see the entire logical model** (all the actual relations stored in the database).
- Deck example: a person who needs an instructor's **name and department** but **not the salary** should see the relation defined by `SELECT ID, name, dept_name FROM instructor`.
- **A view provides a mechanism to hide certain data from the view of certain users.**
- **Definition (deck):** any relation that is **not of the conceptual model** but is **made visible to a user as a "virtual relation"** is called a view. The deck calls a view **a virtual window onto real tables**.

### 4.1 Data independence through views

The deck's mechanism gives the data-independence argument: a view definition **saves an expression, not data**, and the expression is **substituted into queries** that use the view (view expansion, Section 5.3). So applications keep querying the same virtual relation while the underlying base tables are restructured - the view definition absorbs the change, which is **logical data independence**. Materialized views (Section 6.1) extend this to stored results, with a maintenance cost when base tables change.

---

## 5. View definition and use

### 5.1 Creating and using a view

A view is defined with the **create view** statement:

```
create view v as <query expression>
```

- The query expression is any **legal SQL query**; the view name v refers to the virtual relation it generates.
- **View definition is not the same as creating a new relation** by evaluating the query. A view definition causes the **saving of an expression**; the expression is **substituted into queries using the view**.

```sql
CREATE VIEW Faculty AS
    SELECT ID, name, dept_name
    FROM instructor;
```

```sql
SELECT name
FROM Faculty
WHERE dept_name = 'Biology';
```

View with named columns and aggregation:

```sql
CREATE VIEW departments_total_salary (dept_name, total_salary) AS
    SELECT dept_name, SUM(salary)
    FROM instructor
    GROUP BY dept_name;
```

### 5.2 Views defined using other views

- One view may be used in the expression defining another view.
- **v1 depends directly on v2** if v2 is used in the expression defining v1.
- **v1 depends on v2** if v1 depends directly on v2 or there is a **path of dependencies** from v1 to v2.
- A view v is **recursive** if it depends on itself.

```sql
CREATE VIEW physics_fall_2017 AS
    SELECT course.course_id, sec_id, building, room_number
    FROM course, section
    WHERE course.course_id = section.course_id
      AND course.dept_name = 'Physics'
      AND section.semester = 'Fall'
      AND section.year = '2017';
```

```sql
CREATE VIEW physics_fall_2017_watson AS
    SELECT course_id, room_number
    FROM physics_fall_2017
    WHERE building = 'Watson';
```

### 5.3 View expansion

**Meaning of views defined in terms of other views (deck):** let view v1 be defined by an expression e1 that may itself contain view relations. View expansion repeats this replacement step:

```
repeat
    find any view relation vi in e1
    replace the view relation vi by the expression defining vi
until no more view relations are present in e1
```

As long as the view definitions are **not recursive**, the loop terminates. The physics_fall_2017_watson view expands to:

```sql
CREATE VIEW physics_fall_2017_watson AS
    SELECT course_id, room_number
    FROM (SELECT course.course_id, building, room_number
          FROM course, section
          WHERE course.course_id = section.course_id
            AND course.dept_name = 'Physics'
            AND section.semester = 'Fall'
            AND section.year = '2017')
    WHERE building = 'Watson';
```

---

## 6. Materialized views and updates on views

### 6.1 Materialized views

- Certain database systems allow view relations to be **physically stored**; the physical copy is created when the view is defined. Such views are **materialized views**.
- If the relations used in the query are updated, the materialized view result becomes **out of date** - the view must be **maintained** by updating it whenever the underlying relations are updated.

### 6.2 The view-update problem

Add a new tuple to the faculty view:

```sql
INSERT INTO Faculty VALUES ('30765', 'Green', 'Music');
```

- This insertion must be represented by an insertion into the **instructor** relation - which must have a value for **salary**.
- **Two approaches (deck):** reject the insert, or insert the tuple `('30765', 'Green', 'Music', null)` into the instructor relation.

### 6.3 When SQL allows updates on a view (four conditions - memorize)

Most SQL implementations allow updates **only on simple views**:

1. The **from** clause has **only one database relation**.
2. The **select** clause contains **only attribute names** of the relation - no expressions, aggregates, or DISTINCT.
3. Any attribute **not listed** in the select clause can be **set to null**.
4. The query has **no group by or having** clause.

**Handling non-updatable views:** if the view is not updatable, you cannot update it directly - update the **underlying base tables** directly.

---

## 7. Comparison between tables and views

Deck's four-point comparison:

| Aspect | Table | View |
|---|---|---|
| Data storage | Stores data **physically** | Stores only the **query definition** |
| Schema | **Fixed and defined** | **Flexible**, derived from the query |
| Manipulation | Supports **all CRUD operations** directly | May **restrict updates** depending on its definition |
| Purpose | **Primary data storage and management** | **Customizable, controlled access layer** to data |

Extra exam line: a view is dropped with DROP VIEW and holds no data of its own - unless it is materialized (Section 6.1).

---

## 8. Security in databases provided by views

Views enhance security by providing **controlled access to data**. The deck's five mechanisms:

| # | Mechanism | What it does |
|---|---|---|
| 1 | Data abstraction and access control | **Selective exposure** - expose only specific columns or rows; **masking** - show parts of columns or transform data before display |
| 2 | Simplified querying | Views **encapsulate complex joins, aggregations, calculations** - users build fewer risky ad-hoc queries, reducing accidental exposure or misuse |
| 3 | Enhanced privilege management | Views have their **own permissions (GRANT/REVOKE)** - administrators grant different access levels per user or role |
| 4 | Audit and compliance | **Audit trails** - track who accessed which parts of the data more easily |
| 5 | Query optimization | **Predefined joins or aggregations** reduce complexity and query time |

**Deck scenario:** a database holds employee information including salary.

- Create **EmployeeSalaryView** with names and department details but **no salary**.
- Create **HRView** with salary details, restricted to **HR personnel only**.
- **Grant permissions:** general employees use EmployeeSalaryView for basic information; only HR can access HRView.
- Result: sensitive data (salary) is exposed only to authorized personnel, reducing the risk of unauthorized access or data breaches.

---

## 9. SQL data definition (DDL)

The deck teaches data definition through the CREATE TABLE statements that carry the constraints (Sections 2-3). This section collects them, plus the standard companion statements for the same syllabus line.

### 9.1 CREATE TABLE with every constraint

```sql
CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 18 AND Age <= 65),
    DeptName VARCHAR(20) DEFAULT 'General',
    FOREIGN KEY (DeptName) REFERENCES Department (dept_name)
);
```

### 9.2 The DDL statement set

| Statement | Job |
|---|---|
| CREATE TABLE | Define a new table with columns, types, and constraints |
| ALTER TABLE ... ADD COLUMN | Add a column to an existing table |
| ALTER TABLE ... ADD CONSTRAINT | Add a constraint to an existing table |
| ALTER TABLE ... DROP CONSTRAINT | Remove a named constraint |
| TRUNCATE TABLE | Delete all rows, keep the structure |
| DROP TABLE | Remove the table and its data |
| CREATE VIEW / DROP VIEW | Define or remove a virtual relation |
| CREATE INDEX | Build an index for fast retrieval (primary keys are typically indexed automatically) |

---

## 10. Aggregate functions

### 10.1 The deck's function set

| Function | Job | Syntax example |
|---|---|---|
| COUNT() | Counts rows matching a condition | `SELECT COUNT(*) AS total_employees FROM employees;` |
| SUM() | Sum of values in a numeric column | `SELECT SUM(salary) AS total_salary FROM employees;` |
| AVG() | Average of values in a numeric column | `SELECT AVG(salary) AS average_salary FROM employees;` |
| MIN() | Minimum value in a column | `SELECT MIN(salary) AS min_salary FROM employees;` |
| MAX() | Maximum value in a column | `SELECT MAX(salary) AS max_salary FROM employees;` |
| GROUP_CONCAT() | Concatenates values from multiple rows into one string (optional separator and ordering) | `SELECT GROUP_CONCAT(department_name ORDER BY department_name SEPARATOR ', ') AS all_departments FROM departments;` |
| HAVING | Filters **groups** on aggregated values | `... GROUP BY department_id HAVING COUNT(*) > 5;` |

**Deck worked examples (instructor/teaches/course schema):**

```sql
-- Average salary in the Computer Science department
SELECT AVG(salary)
FROM instructor
WHERE dept_name = 'Comp. Sci.';

-- Distinct instructors teaching in Spring 2018
SELECT COUNT(DISTINCT ID)
FROM teaches
WHERE semester = 'Spring' AND year = 2018;

-- Number of tuples in the course relation
SELECT COUNT(*)
FROM course;
```

### 10.2 GROUP BY and HAVING

Average salary per department:

```sql
SELECT dept_name, AVG(salary) AS avg_salary
FROM instructor
GROUP BY dept_name;
```

Departments with average salary above 42000:

```sql
SELECT dept_name, AVG(salary) AS avg_salary
FROM instructor
GROUP BY dept_name
HAVING AVG(salary) > 42000;
```

**Deck note (quote this):** predicates in the **having** clause are applied **after** the formation of groups, whereas predicates in the **where** clause are applied **before** forming groups.

**The group-by rule (deck's erroneous query):** any attribute in the select clause that is **outside aggregate functions must appear in the group by list**.

```sql
-- ERRONEOUS: ID is selected but not grouped
SELECT dept_name, ID, AVG(salary)
FROM instructor
GROUP BY dept_name;
```

### 10.3 Ranking (advanced aggregation)

- Ranking is done in conjunction with an **order by** specification, over a relation such as student_grades(ID, GPA):

```sql
SELECT ID, RANK() OVER (ORDER BY GPA DESC) AS s_rank
FROM student_grades
ORDER BY s_rank;
```

- **rank() leaves gaps:** if two students tie for the top GPA, both get rank 1 and the next rank is **3**. **dense_rank() does not leave gaps** - the next dense rank would be 2.
- Ranking can be done with a basic correlated subquery instead, but that query is very inefficient:

```sql
SELECT ID,
       (1 + (SELECT COUNT(*)
             FROM student_grades B
             WHERE B.GPA > A.GPA)) AS s_rank
FROM student_grades A
ORDER BY s_rank;
```

- **Ranking within partitions** - find the rank of students within each department:

```sql
SELECT ID, dept_name,
       RANK() OVER (PARTITION BY dept_name ORDER BY GPA DESC) AS dept_rank
FROM dept_grades
ORDER BY dept_name, dept_rank;
```

- Multiple rank clauses can occur in a single select clause; ranking is done **after** group by/aggregation; it finds **top-n results** - more general than the limit clause because it allows top-n **within each partition**.
- Other ranking functions: **percent_rank** (within a partition), **cume_dist** (cumulative distribution - fraction of tuples with preceding values), **row_number** (non-deterministic with duplicates).
- SQL:1999 permits **nulls first / nulls last**: `RANK() OVER (ORDER BY GPA DESC NULLS LAST)`.
- **ntile(n)** takes the tuples in each partition in the specified order and divides them into **n buckets with equal numbers of tuples**: `SELECT ID, NTILE(4) OVER (ORDER BY GPA DESC) AS quartile FROM student_grades;`

### 10.4 Windowing

- Windowing is used to **smooth out random variations** - for example a **moving average**: for each date, the average of the sales on that day, the previous day, and the next day, over a relation sales(date, value):

```sql
SELECT date,
       SUM(value) OVER (ORDER BY date
                        ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)
FROM sales;
```

- Other window specifications: `ROWS UNBOUNDED PRECEDING` (equivalent to between rows unbounded preceding and current row), `RANGE BETWEEN 10 PRECEDING AND CURRENT ROW` (all rows with values within 10 of the current row's value), `RANGE INTERVAL 10 DAY PRECEDING` (not including the current row).
- **Windowing within partitions** - running balance per account (value positive for deposit, negative for withdrawal):

```sql
SELECT account_number, date_time,
       SUM(value) OVER (PARTITION BY account_number
                        ORDER BY date_time
                        ROWS UNBOUNDED PRECEDING) AS balance
FROM transaction
ORDER BY account_number, date_time;
```

---

## 11. Null values

- Tuples can have a **null** value for some attributes: null signifies an **unknown value** or that a **value does not exist**.
- **Arithmetic:** the result of any arithmetic expression involving null is null - `5 + null` returns null.
- **Testing:** the predicate **is null** checks for null; **is not null** succeeds if the value is not null.

```sql
SELECT name
FROM instructor
WHERE salary IS NULL;
```

- **Comparisons:** SQL treats as **unknown** the result of any comparison involving null (other than is null / is not null) - `5 < null`, `null <> null`, and even `null = null` all evaluate to unknown.
- **Three-valued logic (memorize both tables):**

| p AND q | true | false | unknown |
|---|---|---|---|
| **true** | true | false | unknown |
| **false** | false | false | false |
| **unknown** | unknown | false | unknown |

| p OR q | true | false | unknown |
|---|---|---|---|
| **true** | true | true | true |
| **false** | true | false | unknown |
| **unknown** | true | unknown | unknown |

- **WHERE clause rule:** the result of a where-clause predicate is **treated as false** if it evaluates to **unknown**.
- Standard companion (not on a dedicated deck slide): **COALESCE(v1, v2, ...)** returns the first non-null value; MySQL also has IFNULL, Oracle has NVL - the usual fix for displaying a placeholder instead of null.

---

## 12. Nested subqueries

**Definition (deck):** a **subquery** is a select-from-where expression **nested within another query**. Nesting is possible in three places of

```
select A1, A2, ..., An
from r1, r2, ..., rm
where P
```

- **From clause:** each ri can be replaced by any valid subquery.
- **Where clause:** P can be replaced with an expression of the form `B <operation> (subquery)`, where B is an attribute.
- **Select clause:** Ai can be replaced by a subquery that generates a **single value**.

The deck introduces the operation set as "to be defined later"; the standard set that completes it:

### 12.1 Single-row subqueries

The inner query returns one value, compared with =, >, <, >=, <=, <>.

```sql
-- Instructors earning more than the university average
SELECT name
FROM instructor
WHERE salary > (SELECT AVG(salary) FROM instructor);
```

### 12.2 Multi-row subqueries: IN, ANY, ALL

- **IN** - membership in the set the subquery returns.
- **ANY** - comparison true for at least one returned row (= ANY behaves like IN).
- **ALL** - comparison true for every returned row.

```sql
-- Instructors in departments located in the Watson building
SELECT name
FROM instructor
WHERE dept_name IN (SELECT dept_name
                    FROM department
                    WHERE building = 'Watson');
```

```sql
-- Earns more than every Comp. Sci. instructor
SELECT name, salary
FROM instructor
WHERE salary > ALL (SELECT salary
                    FROM instructor
                    WHERE dept_name = 'Comp. Sci.');
```

### 12.3 Correlated subqueries

The inner query references a column of the outer query, so (logically) it is re-evaluated per outer row. The deck's own ranking alternative is a correlated subquery (Section 10.3). Another:

```sql
-- Instructors whose salary is above the average of their department
SELECT name
FROM instructor T
WHERE salary > (SELECT AVG(salary)
                FROM instructor
                WHERE dept_name = T.dept_name);
```

### 12.4 EXISTS

**EXISTS** is true if the subquery returns at least one row; **NOT EXISTS** if it returns none.

```sql
-- Instructors who taught in Spring 2018
SELECT name
FROM instructor T
WHERE EXISTS (SELECT 1
              FROM teaches
              WHERE teaches.ID = T.ID
                AND semester = 'Spring' AND year = 2018);
```

**Subquery vs join (one exam line):** a nested subquery reads naturally for membership or existence questions ("in", "at least one", "every"); a join reads naturally when the answer needs **columns of both tables**. Both often produce the same answer set - joins may need DISTINCT to match the duplicate-free IN result.

---

## 13. PL/SQL: concept and block structure

**Definition (deck):** PL/SQL is **Oracle's procedural extension of SQL** that allows developers to **combine SQL queries with programming features** like loops, conditions and exception handling.

**Purpose (deck, 4):**

1. Executes SQL queries and DML commands **inside procedural blocks**.
2. Supports **variables, calculations and conditional statements**.
3. Helps create **reusable program units** like procedures, functions and triggers.
4. Provides **exception handling** for managing runtime errors.

**Features (deck, 5):** **block structure** (multiple SQL statements execute in one block); **procedural constructs** (procedures, functions, loops, triggers, packages); **error handling** via exceptions; **reusable code** (stored procedures and functions); **performance** (reduces network traffic by executing SQL in a single block).

**Block structure (standard skeleton matching the deck's examples):**

```sql
DECLARE
    -- declarations: variables, cursors, types
BEGIN
    -- executable statements
EXCEPTION
    -- error handlers
END;
/
```

DECLARE is needed only when variables or cursors are declared; EXCEPTION only when handlers are written.

---

## 14. Stored procedures

**Definition (deck):** a stored procedure is a **named collection of SQL statements and procedural logic stored in the database catalog**. It is **precompiled** and stored in compiled form, ready for execution whenever needed.

**Purpose (deck, 5):**

| Purpose | What the deck says |
|---|---|
| Modularity and reusability | Encapsulates commonly used SQL queries and procedural logic into a single unit |
| Performance | Reduces the amount of data and the number of SQL statements sent across the network |
| Security | Controlled access through **execution permissions on the procedure** rather than the underlying tables |
| Consistency | Ensures consistency in complex transactions or multi-statement operations |
| Ease of maintenance | Changes to business logic are made **centrally** in the procedure |

**Key features (deck, 5):** **parameters** (input parameters make procedures flexible and reusable); **transaction management** (BEGIN TRANSACTION, COMMIT, ROLLBACK); **flow control** (IF-ELSE, loops such as WHILE and FOR, exception handling); **access control** (execute permission granted separately from table access); **compilation** (compiled and stored, faster than ad-hoc SQL).

**Implementation and execution (deck):** created with **CREATE PROCEDURE** in the languages the DBMS supports (SQL, PL/SQL); executed with **CALL or EXECUTE**, optionally passing parameters.

### 14.1 Deck example 1: simple procedure (MySQL)

```sql
DELIMITER /
CREATE PROCEDURE dis()
BEGIN
    SELECT * FROM emp;
END;
/
DELIMITER ;
```

Executed as: `CALL dis();`
(The deck slide writes "call display/" - a typo for the procedure it defines, dis.)

### 14.2 Deck example 2: parameterized procedure

```sql
DELIMITER /
CREATE PROCEDURE disp2 (rn VARCHAR(4))
BEGIN
    SELECT * FROM emp WHERE empid = rn;
END;
/
DELIMITER ;
```

Executed as: `CALL disp2('1');`
(The slide's "Call display2(1)" is a typo for disp2; empid is a varchar, so quote the argument.)

### 14.3 Deck example 3: IN parameter

```sql
CREATE PROCEDURE GetEmployeesByCity (IN city_name VARCHAR(20))
BEGIN
    SELECT * FROM T1
    WHERE CITY = city_name;
END;
```

Executed as: `CALL GetEmployeesByCity('PUNE');`

---

## 15. Functions

**Definition (deck):** a function is **the same as a procedure except that it returns a value**.

### 15.1 Deck example 1: SQUARE

```sql
DELIMITER //
CREATE FUNCTION SQUARE (val INT)
RETURNS INT
BEGIN
    DECLARE result INT;
    SET result = 0;
    SET result = val * val;
    RETURN result;
END; //
DELIMITER ;
```

Executed as: `SELECT SQUARE(2);`

### 15.2 Deck example 2: employeelevel

Returns senior, junior, or fresher based on employee age (the slide spells the labels 'seniour'/'juniour'; use standard spellings):

```sql
CREATE FUNCTION employeelevel (age INT)
RETURNS VARCHAR(20) DETERMINISTIC
BEGIN
    DECLARE emp_level VARCHAR(20);
    IF age > 35 THEN
        SET emp_level = 'senior';
    ELSEIF age <= 35 AND age >= 30 THEN
        SET emp_level = 'junior';
    ELSEIF age < 30 THEN
        SET emp_level = 'fresher';
    END IF;
    RETURN emp_level;
END;
```

Executed as: `SELECT post, age, employeelevel(age) FROM employee;`

### 15.3 Oracle function syntax (deck)

```sql
CREATE OR REPLACE FUNCTION function_name
    (parameter1 IN datatype)
RETURN datatype IS
    -- declaration section
BEGIN
    -- executable statements
    RETURN value;
END;
/
```

### 15.4 Procedure vs function (standard completions of the deck's one-line difference)

| Point | Stored procedure | Function |
|---|---|---|
| Return value | Not required; can pass values out via OUT/INOUT parameters | Must return exactly one value (RETURN clause) |
| Invoked with | CALL / EXECUTE | Used inside expressions: SELECT, WHERE |
| Usable in a SQL expression | No | Yes |
| Typical job | Perform an action or transaction | Compute and return a value |

---

## 16. Triggers

**Definition (deck):** triggers are **stored programs, automatically executed or fired when some events occur** - DDL events (CREATE, ALTER, DROP), DML events (DELETE, INSERT, UPDATE), and database operations (logon, logoff, startup, shutdown).

**Advantages (deck, 5):** automate data alterations; reuse queries once written; check data integrity at the database level; detect errors at the database level; easy auditing of data.

**Syntax (deck):**

```sql
CREATE [OR REPLACE] TRIGGER trigger_name
{BEFORE | AFTER}
{INSERT [OR] | DELETE [OR] | UPDATE}
ON table_name
[FOR EACH ROW]
DECLARE
    -- declaration statements
BEGIN
    -- executable statements
END;
/
```

**:NEW and :OLD** - the row-level qualifiers the deck's examples use (standard semantics):

| Event | :OLD holds | :NEW holds |
|---|---|---|
| INSERT | null (no previous row) | the incoming row |
| UPDATE | the row before the change | the row after the change |
| DELETE | the row being removed | null |

### 16.1 Deck example 1: salary_difference (Oracle)

```sql
CREATE TRIGGER salary_difference
BEFORE INSERT OR DELETE OR UPDATE ON employee
FOR EACH ROW
DECLARE
    salary_difference NUMBER;
BEGIN
    salary_difference := :new.salary - :old.salary;
    DBMS_OUTPUT.PUT_LINE('old salary: ' || :old.salary);
    DBMS_OUTPUT.PUT_LINE('new salary: ' || :new.salary);
    DBMS_OUTPUT.PUT_LINE('salary difference: ' || salary_difference);
END;
/
```

Deck note: to execute the trigger, the employee table must already exist.

### 16.2 Deck example 2: automatic reorder (MySQL)

Create a new order for medicine automatically when quantity falls below the reorder level (the slide duplicates the FOR EACH ROW clause; clean form below):

```sql
DELIMITER //
CREATE TRIGGER neworderformedicine
AFTER UPDATE ON medicine
FOR EACH ROW
BEGIN
    IF NEW.quantity < 20 THEN
        INSERT INTO neworder VALUES (NEW.mid, SYSDATE(), 200);
    END IF;
END; //
DELIMITER ;
```

---

## 17. Cursors

**Definition (deck):** a cursor is a mechanism that lets you **traverse through the rows of a result set** returned by a SQL query - particularly useful in **procedural languages like PL/SQL** where you need to **process data row by row** within a block of code.

**Key characteristics (deck):** **result set navigation** (cursors are explicitly opened; rows are fetched sequentially or non-sequentially depending on the cursor type); **scoped visibility** (a cursor exists only within the block where it is declared, and is closed at the end of the block or explicitly).

### 17.1 Types of cursors

| Type | Who creates it | Control |
|---|---|---|
| **Implicit** | The database, automatically, when a SQL query executes | Simple to use, but **limited control** over result-set traversal |
| **Explicit** | The programmer, using DECLARE, OPEN, FETCH, and CLOSE | **More control** over result-set processing; common in procedural languages |

### 17.2 Cursor attributes

| Attribute | Returns TRUE / meaning |
|---|---|
| FOUND | the last fetch returned a row |
| NOTFOUND | the last fetch did not return a row |
| ROWCOUNT | the number of rows fetched so far |
| ISOPEN | whether the cursor is currently open |

### 17.3 Lifecycle: the five steps

1. **DECLARE** - define the cursor with its SELECT statement (defines the result set).
2. **OPEN** - execute the query and initiate result-set traversal.
3. **FETCH** - pull one row at a time (or in bulk) into variables.
4. **Test and process** - loop while rows remain (EXIT WHEN cursor%NOTFOUND); apply the row-level logic.
5. **CLOSE** - close explicitly to release the resources associated with the result set.

### 17.4 Usage and performance (deck)

- **Usage scenarios:** data processing (each row individually, calculations, row-level business logic); complex queries (iterative processing or conditional logic); data manipulation (updates or deletes based on specific criteria).
- **Performance:** processing large result sets **row by row is inefficient**; cursor operations may **lock resources**, impacting concurrency and overall performance.

### 17.5 Deck worked example: department salary total

```sql
DECLARE
    CURSOR emp_cursor IS
        SELECT salary
        FROM employees
        WHERE department_id = :dept_id;
    total_salary NUMBER := 0;
    emp_salary   employees.salary%TYPE;
    dept_id      NUMBER := 10;
BEGIN
    OPEN emp_cursor;
    LOOP
        FETCH emp_cursor INTO emp_salary;
        EXIT WHEN emp_cursor%NOTFOUND;
        total_salary := total_salary + emp_salary;
    END LOOP;
    CLOSE emp_cursor;
    DBMS_OUTPUT.PUT_LINE('Total salary for department ' || dept_id
                         || ' is: ' || total_salary);
END;
/
```

Note: slide-to-text conversion can drop the % signs; the correct markers are **%TYPE** and **%NOTFOUND** (and %FOUND, %ROWCOUNT, %ISOPEN).

---

## 18. Master comparison set

### 18.1 Constraints quick-table

| Constraint | Guarantees | Deck example |
|---|---|---|
| NOT NULL | A value must be supplied | OrderDate DATE NOT NULL |
| UNIQUE | All values in a column or column set are unique | Email VARCHAR(100) UNIQUE |
| PRIMARY KEY | Record is unique AND non-null; indexed for retrieval | OrderID INT PRIMARY KEY |
| FOREIGN KEY | Value must exist in the referenced table (its PK by default) | FOREIGN KEY (dept_name) REFERENCES Department |
| CHECK | Values satisfy a condition or range | Age INT CHECK (Age >= 18 AND Age <= 65) |
| DEFAULT | Value supplied when the insert omits one | Status ENUM(...) DEFAULT 'Pending' |
| ENUM | Only one of the listed values is allowed | ENUM('Pending','Shipped','Delivered') |

### 18.2 Tables vs views (condensed)

| Point | Table | View |
|---|---|---|
| Storage | Physical data | Query definition only |
| Schema | Fixed | Derived from the query |
| CRUD | Full, direct | Restricted, definition-dependent |
| Role | Primary storage | Controlled access layer |

### 18.3 Stored procedure vs function

| Point | Procedure | Function |
|---|---|---|
| Returns | Optional (OUT/INOUT) | Exactly one RETURN value |
| Called with | CALL / EXECUTE | Inside SELECT and WHERE expressions |
| SQL expression use | No | Yes |
| Deck line | Named, precompiled SQL + logic in the catalog | Same as a procedure except it returns a value |

### 18.4 Implicit vs explicit cursor

| Point | Implicit | Explicit |
|---|---|---|
| Created by | The database, automatically | The programmer (DECLARE) |
| Statements written | None by you | DECLARE, OPEN, FETCH, CLOSE |
| Traversal control | Limited | Full |
| Typical use | Simple single-statement SQL | Row-by-row procedural processing |

### 18.5 Trigger types

| Dimension | Options |
|---|---|
| Timing | BEFORE (validate, adjust) or AFTER (record, react) |
| Level | FOR EACH ROW (per row) or statement level |
| Events | DML (INSERT, UPDATE, DELETE), DDL (CREATE, ALTER, DROP), database (logon, logoff, startup, shutdown) |
| Qualifiers | :NEW (incoming row), :OLD (previous row) |

---

## 19. Exam scenario frameworks

This course has **no past papers**, so these frameworks are built from the deck and the typical CO4 task styles: write DDL with constraints for a scenario; views plus security and updatability; nested subquery vs join; write a PL/SQL procedure or trigger. Practise each on a scenario you invent from the syllabus wording.

**Framework A - "Write the DDL with constraints for this scenario":**

```text
1. Pick the entity, list its attributes, and choose the primary key
   (unique + non-null, e.g. OrderID); say why in one line.
2. Write CREATE TABLE with one constraint per line:
   PK (column or table level), NOT NULL for mandatory fields,
   UNIQUE for alternates (email), CHECK for ranges
   (Age >= 18 AND Age <= 65), DEFAULT for constant-initial columns,
   FOREIGN KEY ... REFERENCES for links.
3. Add referential actions if the scenario says deletes must spread:
   ON DELETE CASCADE / ON UPDATE CASCADE / SET NULL / SET DEFAULT.
4. Close with one sentence per constraint naming the integrity it
   protects (entity / domain / referential).
```

**Framework B - "Views + security for this scenario":**

```text
1. Problem: name the sensitive columns or rows to hide (deck
   examples: instructor salary; employee salary details).
2. CREATE VIEW <name> AS SELECT <safe columns> FROM <base table>
   [WHERE <row filter>];  (keep the four updatable-view conditions
   in mind if the question also asks for updates through the view).
3. Security: selective exposure + masking; GRANT/REVOKE on the view
   per role (general staff view vs HR-only view); mention audit
   trails and the encapsulation of complex joins.
4. Close: the view stores only the query definition, so no data is
   duplicated and it automatically reflects base-table changes.
```

**Framework C - "Nested subquery vs join / write the query":**

```text
1. Translate the wording into an operator: "member of a set" -> IN;
   "at least one" -> EXISTS or ANY; "every / more than all" -> ALL
   or NOT EXISTS; one unknown value -> single-row comparison.
2. Write the outer query with the operator, indent the inner query,
   and declare the correlation (T.column) if the inner query needs
   outer rows.
3. Justify the choice: subquery for membership/existence questions,
   join when the answer needs columns of both tables; mention
   DISTINCT if a join would duplicate rows.
4. Null check: comparisons with null give unknown, and WHERE treats
   unknown as false - prefer IN / EXISTS when nulls can appear.
```

**Framework D - "Write a PL/SQL procedure / function / trigger":**

```text
1. Choose the unit: procedure (performs an action, called with
   CALL), function (must RETURN a value, used in SELECT),
   trigger (fires automatically on an event).
2. Procedure/function skeleton (MySQL): DELIMITER ... CREATE
   PROCEDURE name(params) BEGIN ... END ... CALL name(args);
   Function adds RETURNS type and RETURN value; show the execution
   line SELECT f(x).
3. Trigger skeleton: timing (BEFORE/AFTER) + event (INSERT/UPDATE/
   DELETE) + ON table + [FOR EACH ROW] + block; use :NEW on insert/
   update, :OLD on update/delete; state the table must exist first.
4. If row-by-row processing is required, use a cursor: DECLARE,
   OPEN, FETCH, EXIT WHEN c%NOTFOUND, CLOSE.
5. Show one execution line (CALL / SELECT / the DML that fires the
   trigger) and state the expected effect in one sentence.
```

---

## 20. Common exam mistakes

1. Defining constraints as "keys only" - constraints are any rules on tables/columns protecting integrity and accuracy; the deck's set includes NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT, and ENUM.
2. Mixing up PRIMARY KEY and UNIQUE - a primary key is unique **and** non-null with one per table; UNIQUE columns may be nullable and a table can have several.
3. Saying a foreign key needs a different referenced column - by default it references the **primary-key attributes** of the referenced table; an explicit list is optional.
4. Forgetting the default referential action is **reject**; cascade, set null, and set default are the alternatives you must be able to name.
5. Confusing the integrity categories - entity = PK unique and non-null; domain = legal values (data types, NOT NULL, CHECK, ENUM, DEFAULT); referential = foreign-key values must appear in the referenced relation.
6. Claiming a view stores data - a normal view stores **only the query definition**; only **materialized** views store a physical copy, and they need maintenance when base tables change.
7. Updating a view that fails the four conditions (one relation in FROM; attribute names only; unlisted attributes nullable; no GROUP BY/HAVING) - the fix is to update the **base table** directly.
8. Reversing WHERE and HAVING timing - WHERE filters rows **before** grouping; HAVING filters groups **after** aggregation.
9. Writing `SELECT dept_name, ID, AVG(salary) ... GROUP BY dept_name` - any select attribute outside aggregates must appear in the group by list (the deck's erroneous query).
10. Mixing up rank() and dense_rank() - with two tied top students, rank() gives 1, 1, then **3**; dense_rank() gives 1, 1, then **2**.
11. Treating null as zero in arithmetic - any arithmetic expression with null returns **null** (5 + null = null).
12. Testing nulls with "= NULL" - the only valid tests are **IS NULL** and **IS NOT NULL**; comparisons with null yield unknown.
13. Forgetting the three-valued logic outcomes - **false AND unknown = false**, but **true OR unknown = true**, and WHERE treats unknown as false.
14. Calling a function with CALL, or a procedure inside a SELECT - procedures run with **CALL/EXECUTE**; functions appear inside expressions (`SELECT SQUARE(2)`).
15. Omitting **RETURNS** in a MySQL function header or **RETURN** in its body; MySQL also typically requires **DETERMINISTIC** for functions.
16. Using :OLD on INSERT or :NEW on DELETE - :OLD exists for UPDATE/DELETE rows, :NEW for INSERT/UPDATE rows.
17. Omitting FOR EACH ROW when the logic must run per row, or forgetting the deck's note that the trigger's table must already exist.
18. Writing a cursor loop without `EXIT WHEN cursor%NOTFOUND` - it never terminates, and forgetting to CLOSE the cursor leaks resources.

---

## 21. Rapid revision

### 21.1 One-line definitions

| Term | Definition |
|---|---|
| Constraint | Rule enforced on tables/columns to maintain data integrity and accuracy |
| Primary key | Uniquely identifies each record; unique + non-null; usually indexed |
| Foreign key | Links two tables; value must appear in the referenced table's PK (by default) |
| Unique constraint | All values in a column or column set are distinct |
| Check constraint | Column values must satisfy a condition or range |
| NOT NULL | A value must be supplied for the column |
| DEFAULT | Value assigned when the insert omits one |
| ENUM | MySQL string object taking one value from a predefined list |
| Integrity constraint | Rules ensuring only valid, correct data enters the database |
| Entity integrity | Every table has a PK; PK values unique and non-null |
| Domain integrity | Values restricted to a range or set (types, CHECK, ENUM, NOT NULL, DEFAULT) |
| Referential integrity | Attribute values in one relation must appear in the referenced relation |
| ON DELETE CASCADE | Deletes propagate to referencing rows (alternatives: SET NULL, SET DEFAULT) |
| Deferred checking | Constraint verification postponed (to commit) so transactions load cleanly |
| View | A virtual relation made visible to users; hides parts of the logical model |
| View definition | Saves the query expression; the expression is substituted into queries |
| View dependency | v1 depends directly on v2 if v2 is used in v1's definition; recursive if it depends on itself |
| View expansion | Repeatedly replace view relations by their defining expressions until none remain |
| Materialized view | Physically stored view; needs maintenance when base relations change |
| Updatable view | One relation in FROM; names only in SELECT; unlisted attributes nullable; no GROUP BY/HAVING |
| Data independence | Views let applications keep working while base tables are restructured |
| Aggregate function | Operates on a set of values: COUNT, SUM, AVG, MIN, MAX, GROUP_CONCAT |
| HAVING | Filters groups after formation (WHERE filters rows before grouping) |
| rank() | Ranking with gaps on ties (1, 1, 3) |
| dense_rank() | Ranking without gaps (1, 1, 2) |
| ntile(n) | Splits each partition into n equal buckets |
| Windowing | Aggregate over a sliding frame (ROWS/RANGE ... PRECEDING/FOLLOWING) |
| null | Unknown value or nonexistent value |
| unknown | Third truth value; WHERE treats it as false |
| COALESCE | Returns the first non-null argument (companions: IFNULL, NVL) |
| Subquery | A select-from-where expression nested within another query |
| Correlated subquery | Inner query references outer-query columns; re-evaluated per outer row |
| EXISTS | True if the subquery returns at least one row |
| PL/SQL | Oracle's procedural extension of SQL (blocks, loops, conditions, exceptions) |
| Stored procedure | Named, precompiled collection of SQL + logic stored in the database catalog |
| Function | Same as a procedure except it returns a value |
| Trigger | Stored program fired automatically on DML/DDL/database events |
| :NEW / :OLD | Incoming row / previous row in a row-level trigger |
| Cursor | Mechanism to traverse the rows of a query result set |
| Implicit cursor | Created automatically by the database for a SQL query |
| Explicit cursor | Programmer-declared: DECLARE, OPEN, FETCH, CLOSE |
| Cursor attributes | FOUND, NOTFOUND, ROWCOUNT, ISOPEN |

### 21.2 Mnemonics

- Constraint types: **"Please Fetch Unique Cheques, No Defaulting"** = Primary key, Foreign key, Unique, Check, Not null, Default.
- Integrity types: **"Every Real Dog Digs Deep"** = Entity, Referential, Domain, Data consistency, Durability.
- Updatable-view conditions: **"One Plain Select, No Grouping"** = One relation in FROM, Plain attribute names only (no expressions/aggregates/DISTINCT), unlisted attributes Settable to null, No group by/having.
- Referential actions: **"R-C-NS"** = Reject (default), Cascade, Set null, Set default.
- Aggregates: **"Cows Say Average Milk Mornings, Give Cream"** = COUNT, SUM, AVG, MIN, MAX, GROUP_CONCAT.
- Ranking extras: **"P-C-R-N"** = percent_rank, cume_dist, row_number, ntile.
- Three-valued logic: **"AND: false wins. OR: true wins."** (false AND unknown = false; true OR unknown = true).
- Subquery operators: **"Igloos Are Always Empty"** = IN, ANY, ALL, EXISTS.
- Cursor steps: **"Don't Open Fish Carelessly"** = Declare, Open, Fetch, Close (process rows inside the fetch loop).
- Cursor attributes: **"Five New Rows In"** = FOUND, NOTFOUND, ROWCOUNT, ISOPEN.
- Trigger anatomy: **"T-BET-D"** = Trigger name, Before/After, Event, Table, then Declare-Begin-End.
- PL/SQL block: **"Dare Begin, Expect Errors"** = Declare, Begin, Exception, End.

### 21.3 Quick reference

```text
Constraints : NOT NULL | UNIQUE | PRIMARY KEY | FOREIGN KEY | CHECK | DEFAULT | ENUM
Integrity   : entity (PK) | domain (type/CHECK/ENUM/NOT NULL/DEFAULT) | referential (FK)
FK actions  : default = reject | on delete/update cascade | set null | set default
View        : CREATE VIEW v AS <query>  | stores the expression, not data
Updatable   : one relation in FROM | names only | no GROUP BY/HAVING | gaps settable NULL
Security    : selective exposure | masking | granular GRANT/REVOKE | audit | optimization
Aggregates  : COUNT SUM AVG MIN MAX GROUP_CONCAT | WHERE before groups, HAVING after
Group rule  : every SELECT attribute outside aggregates must be in GROUP BY
Ranking     : RANK() gaps | DENSE_RANK() no gaps | NTILE(n) buckets | OVER (PARTITION BY ...)
Nulls       : 5 + null = null | only IS NULL / IS NOT NULL | unknown -> false in WHERE
              AND: false beats unknown | OR: true beats unknown | COALESCE/IFNULL/NVL
Subquery    : FROM: any subquery | WHERE: op (subquery) | SELECT: single value only
              IN | ANY | ALL | EXISTS | correlated = inner query uses outer row
PL/SQL      : DECLARE; BEGIN; EXCEPTION; END; | one block = less network traffic
Procedure   : CREATE PROCEDURE p(...) BEGIN ... END | CALL p(x) | precompiled in catalog
Function    : CREATE FUNCTION f(..) RETURNS t BEGIN ... RETURN v; END | SELECT f(x)
Cursor      : DECLARE > OPEN > FETCH > EXIT WHEN c%NOTFOUND > CLOSE
Attributes  : %FOUND %NOTFOUND %ROWCOUNT %ISOPEN
Trigger     : BEFORE/AFTER + INSERT/UPDATE/DELETE + ON table + [FOR EACH ROW]
              INSERT: :NEW only | DELETE: :OLD only | UPDATE: both
```

---

## 22. Practice questions

### 22.1 MCQs

1. Constraints are best defined as:
   - A) Indexes that speed up queries
   - B) Rules enforced on data tables/columns to maintain the integrity and accuracy of the data
   - C) Backup copies of tables
   - D) Stored query definitions

2. Which constraint ensures each record is uniquely identifiable and is often indexed for fast retrieval?
   - A) CHECK
   - B) UNIQUE
   - C) PRIMARY KEY
   - D) DEFAULT

3. Entity integrity requires that:
   - A) Every column has a data type
   - B) Primary key values are unique and not NULL
   - C) Every foreign key is also a primary key
   - D) Every table has at least one trigger

4. Restricting a column to an integer between 18 and 65 is an example of:
   - A) Domain integrity via a CHECK constraint
   - B) Entity integrity
   - C) Referential integrity
   - D) Data durability

5. In the deck's "Integrity Types and MySQL Support" table, referential integrity is supported by:
   - A) Primary key constraints
   - B) Foreign key constraints
   - C) CHECK constraints
   - D) Triggers

6. When a referenced row is deleted, which action also removes the referencing rows?
   - A) SET NULL
   - B) SET DEFAULT
   - C) ON DELETE CASCADE
   - D) REJECT

7. A view is:
   - A) A physically stored copy of a table
   - B) A virtual relation, not part of the conceptual model, made visible to a user
   - C) An index on a table
   - D) A trigger on a table

8. `CREATE VIEW v AS <query>` saves:
   - A) The query result as new data
   - B) The query expression, which is substituted into queries using the view
   - C) An index on the base table
   - D) A materialized copy that never changes

9. Which view is updatable under the deck's four conditions?
   - A) A view with SUM and GROUP BY
   - B) A view whose FROM clause has one relation and whose SELECT lists only attribute names
   - C) A view joining three relations
   - D) A view with DISTINCT

10. The data-storage difference between tables and views is:
    - A) Both store data physically
    - B) Tables store data physically; views store only the query definition
    - C) Views store more data than tables
    - D) Neither stores anything

11. Predicates in the HAVING clause are applied:
    - A) Before groups are formed
    - B) After the formation of groups
    - C) Before the WHERE clause
    - D) Only with DISTINCT

12. `SELECT dept_name, ID, AVG(salary) FROM instructor GROUP BY dept_name;` is:
    - A) Valid SQL
    - B) Erroneous: ID appears outside aggregates and is not in the group by list
    - C) Valid only with HAVING
    - D) Valid only for numeric columns

13. If two students share the top GPA, rank() assigns them and the next student:
    - A) 1, 1, 2
    - B) 1, 1, 3
    - C) 1, 2, 3
    - D) 2, 2, 3

14. The result of the arithmetic expression 5 + null is:
    - A) 5
    - B) null
    - C) 0
    - D) An error

15. (true AND unknown) evaluates to:
    - A) true
    - B) false
    - C) unknown
    - D) An error

16. The comparison `salary > ALL (SELECT salary FROM instructor WHERE dept_name = 'Comp. Sci.')` is true when the salary exceeds:
    - A) At least one returned value
    - B) The lowest returned value
    - C) Every returned value
    - D) The average of returned values

17. EXISTS returns true when:
    - A) The subquery returns exactly one row
    - B) The subquery returns at least one row
    - C) The subquery returns no rows
    - D) The subquery aggregates to a single value

18. A function differs from a stored procedure because a function:
    - A) Cannot take parameters
    - B) Is not stored in the database
    - C) Returns a value
    - D) Cannot contain SQL statements

19. The correct order of the explicit-cursor lifecycle is:
    - A) OPEN, DECLARE, FETCH, CLOSE
    - B) DECLARE, OPEN, FETCH, CLOSE
    - C) DECLARE, FETCH, OPEN, CLOSE
    - D) FETCH, OPEN, DECLARE, CLOSE

20. In a row-level trigger, :OLD is meaningful for:
    - A) INSERT only
    - B) UPDATE and DELETE
    - C) INSERT and UPDATE
    - D) All three events

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Deck definition of constraints |
| 2 | C | Primary keys identify records and are often indexed |
| 3 | B | Entity integrity = PK unique and non-null |
| 4 | A | Domain integrity restricts values to a range |
| 5 | B | Referential integrity maps to foreign key constraints |
| 6 | C | ON DELETE CASCADE propagates the delete |
| 7 | B | Deck's virtual-relation definition |
| 8 | B | A view definition saves the expression, not data |
| 9 | B | Conditions: one relation, names only, no GROUP BY/HAVING |
| 10 | B | Tables store data; views store the query definition |
| 11 | B | HAVING predicates act after groups form |
| 12 | B | The deck's erroneous group-by query |
| 13 | B | rank() leaves gaps on ties |
| 14 | B | Any arithmetic with null returns null |
| 15 | C | AND with unknown yields unknown unless false appears |
| 16 | C | > ALL means greater than every returned value |
| 17 | B | EXISTS = subquery returns at least one row |
| 18 | C | Function = procedure that returns a value |
| 19 | B | Declare, Open, Fetch, Close |
| 20 | B | :OLD holds the previous row for UPDATE/DELETE |

---

### 22.2 Short-answer questions

**Q1. Define constraints and list the types covered with one purpose each.**

**Answer:** Constraints are rules enforced on data tables/columns to maintain the integrity and accuracy of the data - they ensure quality, prevent invalid entry, and maintain consistency. Types: PRIMARY KEY (each record uniquely identifiable, usually indexed), FOREIGN KEY (links two tables, protects referential integrity), UNIQUE (all values in a column or column set distinct), CHECK (values meet a condition or range), NOT NULL (a value must be supplied), DEFAULT (value used when the insert omits one), plus MySQL ENUM (only listed values allowed).

---

**Q2. Distinguish entity, domain, and referential integrity with the MySQL features that enforce each.**

**Answer:** Entity integrity: every table has a primary key whose values are unique and non-null - enforced by PRIMARY KEY and UNIQUE constraints. Domain integrity: values restricted to a specific range or set - enforced by data types, NOT NULL, CHECK, ENUM values, and default values (e.g., Age between 18 and 65). Referential integrity: a value appearing in one relation for a set of attributes must also appear in the referenced relation - enforced by FOREIGN KEY constraints, with cascading actions available.

---

**Q3. What is a view? Give the create view syntax and the deck's reason for having views.**

**Answer:** A view is any relation that is not of the conceptual model but is made visible to a user as a "virtual relation" - a virtual window onto real tables. It exists because it is not desirable for all users to see the entire logical model (e.g., instructor name and department but not salary), so a view hides certain data from certain users. Syntax: `CREATE VIEW v AS <query expression>;` - the definition saves the expression, which is substituted into queries using the view.

---

**Q4. State the four conditions under which SQL allows updates on a view.**

**Answer:** (1) The FROM clause has only one database relation; (2) the SELECT clause contains only attribute names - no expressions, aggregates, or DISTINCT; (3) any attribute not listed in the SELECT clause can be set to null; (4) the query has no GROUP BY or HAVING clause. If a view fails these, update the underlying base tables directly.

---

**Q5. Give the deck's four-point comparison between tables and views.**

**Answer:** Data storage: tables store data physically; views store only the query definition. Schema: table schemas are fixed and defined; view schemas are flexible and derived from the query. Manipulation: tables support all CRUD operations directly; views may restrict updates depending on their definition. Purpose: tables are for primary data storage and management; views provide a customizable, controlled access layer to data.

---

**Q6. How does SQL handle null values in arithmetic, comparisons, and the WHERE clause?**

**Answer:** Null means an unknown or nonexistent value. Arithmetic with null returns null (5 + null = null). Any comparison involving null (other than IS NULL / IS NOT NULL) evaluates to unknown - even null = null. Boolean operations extend to unknown (true AND unknown = unknown; false AND unknown = false; true OR unknown = true; unknown OR unknown = unknown), and a WHERE-clause predicate that evaluates to unknown is treated as false.

---

**Q7. Distinguish implicit and explicit cursors and list the four cursor attributes.**

**Answer:** Implicit cursors are created automatically by the database when a SQL query executes - simple to use, limited control over traversal. Explicit cursors are declared by the programmer with DECLARE, OPEN, FETCH, and CLOSE - more control over result-set processing, used in procedural languages. Attributes: FOUND (last fetch returned a row), NOTFOUND (last fetch returned none), ROWCOUNT (rows fetched so far), ISOPEN (cursor currently open).

---

**Q8. What is a trigger, when does it fire, and what are its advantages?**

**Answer:** A trigger is a stored program automatically executed or fired when events occur - DDL events (CREATE, ALTER, DROP), DML events (INSERT, UPDATE, DELETE), and database operations (logon, logoff, startup, shutdown). Advantages: automates data alterations, reuses queries once written, checks data integrity at the database level, detects errors at the database level, and enables easy auditing of data.

---

### 22.3 Long-answer questions

**Q1. Explain the types of constraints with SQL syntax and examples, and why constraints matter.**

**Answer:** Deck definition and purpose; the importance trio (data integrity, consistency, performance); each type with its deck definition, usage, and a CREATE TABLE fragment - PRIMARY KEY (Orders example), FOREIGN KEY (Course references Department), UNIQUE (email), CHECK (Age 18-65), NOT NULL (OrderDate), DEFAULT + ENUM (Status) - close with the PK vs UNIQUE distinction (Sections 1-2).

---

**Q2. Explain integrity constraints: the categories, referential integrity with cascading actions, and violations during transactions.**

**Answer:** Definition of integrity constraints; the five-row integrity-type/MySQL-feature table; entity, domain, and referential integrity with the Orders, Employee-Age, and Biology examples; foreign-key definition (attributes A, relations R and S, A the PK of S); default reference to the PK; ON DELETE/UPDATE CASCADE with SET NULL and SET DEFAULT; the person-table problem with the three solutions (parents first, null-then-update, deferred checking) (Section 3).

---

**Q3. Explain views: definition, creation, use, views on views, view expansion, and materialized views.**

**Answer:** Why views (hide data; virtual relation; virtual window); create view syntax and the saved-expression principle; Faculty and departments_total_salary examples; dependency notions (direct, path, recursive) with the physics_fall_2017 pair; the expansion loop and the expanded Watson query; materialized views - stored copy, staleness, maintenance; the data-independence argument (Sections 4-6.1).

---

**Q4. Discuss updates on views and compare tables with views.**

**Answer:** The faculty insert problem (salary missing; reject or insert with null); the four updatable-view conditions; handling non-updatable views via base tables; the four-row tables-vs-views comparison (storage, schema, manipulation, purpose); the DROP VIEW note and the materialized-view exception (Sections 6.2-7).

---

**Q5. How do views provide security in databases?**

**Answer:** The five mechanisms - data abstraction and access control (selective exposure, masking), simplified querying (encapsulation reduces accidental exposure), enhanced privilege management (GRANT/REVOKE per view), audit and compliance (audit trails), query optimization (predefined joins/aggregations); the EmployeeSalaryView/HRView scenario with permission grants and the risk-reduction conclusion (Section 8).

---

**Q6. Explain aggregate functions with GROUP BY and HAVING, plus ranking and windowing.**

**Answer:** The function table (COUNT, SUM, AVG, MIN, MAX, GROUP_CONCAT, HAVING) with syntax; the Comp. Sci./teaches/course examples; GROUP BY example; HAVING example with the where-before/having-after rule; the group-by rule and the erroneous query; ranking with rank(), gaps, dense_rank(), the correlated-subquery alternative, partitions, top-n, percent_rank/cume_dist/row_number, nulls last, ntile(4); windowing with the moving average, the specification list, and the running-balance example (Section 10).

---

**Q7. Explain nested subqueries: nesting positions, single-row, multi-row (IN/ANY/ALL), correlated, and EXISTS.**

**Answer:** Subquery definition and the three nesting positions (FROM: any subquery; WHERE: B operation (subquery); SELECT: single value); single-row example (above average salary); IN, ANY, ALL with the Watson and > ALL examples (= ANY equals IN); correlated subqueries with the department-average example and the deck's ranking subquery; EXISTS/NOT EXISTS with the teaches example; the subquery-vs-join line and the null caveat (Section 12).

---

**Q8. Explain PL/SQL: block structure, stored procedures vs functions, cursors, and triggers, with short code for each.**

**Answer:** PL/SQL definition, purpose, and features (block structure, constructs, error handling, reuse, network traffic); the DECLARE-BEGIN-EXCEPTION-END skeleton; stored procedure definition, purposes, features, and the dis()/disp2() examples with CALL; functions - same as procedure except it returns a value - with SQUARE, employeelevel, and the Oracle syntax; cursors - definition, types, attributes, the five lifecycle steps, and the salary-total example; triggers - events, advantages, syntax, :NEW/:OLD table, and the salary_difference and neworderformedicine examples (Sections 13-17).

---

## 23. Glossary

| Term | Meaning |
|---|---|
| Constraint | Rule on tables/columns maintaining integrity and accuracy of data |
| Primary key | Constraint making each record uniquely identifiable; unique + non-null |
| Foreign key | Constraint linking a column to the referenced table's key (referential integrity) |
| Unique constraint | All values in a column or column set are distinct |
| Check constraint | Validates values against a condition or range |
| ENUM | MySQL string object limited to one of a predefined list of values |
| Entity integrity | Every table has a PK; PK values unique and non-null |
| Domain integrity | Column values restricted to a legal range or set |
| Referential integrity | Values in one relation must appear in the referenced relation |
| ON DELETE CASCADE / SET NULL / SET DEFAULT | Referential actions when referenced rows are deleted or updated |
| Deferred constraint checking | Postponing constraint verification (used for self-referencing tables) |
| View | Virtual relation made visible to users; hides parts of the logical model |
| Virtual relation | A relation that is not stored but is presented to a user by a view definition |
| View dependency | v1 depends on v2 if v2 appears in v1's definition (directly or via a path) |
| Recursive view | A view that depends on itself (expansion may not terminate) |
| View expansion | Replacing view relations by their defining expressions until none remain |
| Materialized view | Physically stored view; must be maintained when base relations change |
| Updatable view | View meeting the four conditions that allow INSERT/UPDATE/DELETE through it |
| Data independence | Applications keep working over views while base tables are restructured |
| GRANT / REVOKE | Privilege statements; views carry their own permissions |
| Aggregate function | Computes over a set of rows: COUNT, SUM, AVG, MIN, MAX, GROUP_CONCAT |
| GROUP BY / HAVING | Group rows / filter groups after aggregation |
| rank() / dense_rank() | Ranking with gaps / without gaps on ties |
| ntile(n) | Divides each partition into n equal-count buckets |
| Windowing | Aggregation over a frame of rows (ROWS/RANGE PRECEDING/FOLLOWING) |
| null | Unknown or nonexistent value; arithmetic with it stays null |
| unknown | Third truth value from null comparisons; WHERE treats it as false |
| COALESCE / IFNULL / NVL | Return the first non-null value |
| Subquery | select-from-where expression nested inside another query |
| Correlated subquery | Inner query referencing outer-query columns |
| IN / ANY / ALL | Set membership / at-least-one comparison / every-row comparison |
| EXISTS / NOT EXISTS | At least one row returned / no rows returned |
| PL/SQL | Oracle's procedural extension of SQL with blocks, loops, conditions, exceptions |
| Stored procedure | Named, precompiled collection of SQL and logic in the database catalog |
| Function | Program unit like a procedure but returning a value (RETURN clause) |
| Trigger | Stored program fired automatically on DML, DDL, or database events |
| :NEW / :OLD | Row-level trigger qualifiers for incoming and previous row values |
| Cursor | Mechanism to traverse a query's result set row by row |
| Implicit / explicit cursor | Auto-created by the DBMS / programmer-declared with DECLARE, OPEN, FETCH, CLOSE |
| Cursor attributes | FOUND, NOTFOUND, ROWCOUNT, ISOPEN |

---

## 24. Unit 4 checklist

- [ ] Define constraints (deck definition) and quote the three deck examples (balance, salary, phone).
- [ ] Give the importance trio: data integrity, consistency, performance.
- [ ] Write syntax + example for PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL, DEFAULT, ENUM.
- [ ] State the PK vs UNIQUE distinction (unique + non-null, one per table).
- [ ] Recite the integrity-type to MySQL-feature table (all five rows).
- [ ] Explain entity, domain, and referential integrity with one example each.
- [ ] Foreign key: default reference to the PK, explicit attribute list, and the three referential actions.
- [ ] Solve the person-table transaction problem with the deck's three options.
- [ ] Define a view (virtual relation) and create it with CREATE VIEW, including a named-column aggregate view.
- [ ] Explain direct dependency, dependency paths, recursive views, and the view-expansion loop.
- [ ] Materialized views: stored copy, staleness, maintenance need.
- [ ] Reproduce the faculty insert problem and the four updatable-view conditions.
- [ ] Fill the tables-vs-views comparison from memory.
- [ ] List the five view-security mechanisms and retell the EmployeeSalaryView/HRView scenario.
- [ ] Write a CREATE TABLE combining all constraints; list the ALTER/DROP/TRUNCATE forms.
- [ ] Name the six aggregate functions plus HAVING; state the WHERE-before/HAVING-after rule.
- [ ] Apply the group-by rule and explain the deck's erroneous query.
- [ ] Contrast rank(), dense_rank(), partitions, ntile, and list the window specifications.
- [ ] Recite the null rules: arithmetic, IS NULL/IS NOT NULL, both three-valued logic tables, unknown-as-false.
- [ ] Write single-row, IN/ANY/ALL, correlated, and EXISTS subqueries on the instructor schema.
- [ ] Draw the PL/SQL block skeleton and list its five features.
- [ ] Write a stored procedure and a function (MySQL) with their execution lines; state the difference.
- [ ] Write both deck triggers and fill the :NEW/:OLD event table.
- [ ] List the five cursor lifecycle steps, four attributes, and trace the salary-total example.
- [ ] Fill the master comparison set (18.1-18.5) from memory.
- [ ] Practise Frameworks A-D on scenarios you invent from the syllabus wording.

---

**Next chapter when you are ready:** Unit 5 - Database Processing and Transaction. Say "unit 5".
