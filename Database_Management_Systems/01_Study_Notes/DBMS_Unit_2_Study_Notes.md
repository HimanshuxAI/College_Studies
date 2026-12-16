# Unit 2: Relational Algebra and Joins

**Course:** 23CSE2022 - Database Management System  
**Unit:** II - Relational Algebra and Joins (9 hours) | **CO2: Apply relational algebra operators and joins to formulate queries over relational databases (derived - the deck's opening slides carry no course-outcome list, so this line is built from the Unit II syllabus).**  
**Prepared from:** `UNIT II.pptx.pdf` (64 slides) - MIT School of Computing. Syllabus: Relational algebra - Introduction, Selection and projection, set operations, renaming, Joins, Division, syntax, semantics. Operators, grouping and ungrouping, relational comparison. Joins: Inner Join, Outer Joins (Left, Right, Full), Theta Join, Natural Join, Cross Join.

---

## 0. How to use these notes

1. Sections 1-2 are the **foundation** (what relational algebra is; what relations, domains, and keys are) - short-answer territory.
2. Sections 3-16 are the **operators**, one per section in deck order. Every operator gets symbol, syntax, semantics, a worked ```text``` table, and notation notes - learn to **compute the result table**, not just recite the definition.
3. Sections 17-23 are the **joins**, the second half of the unit title. The loan/borrower outer-join tables are the classic exam exhibit; the slide-63 SQL join table is verbatim exam gold.
4. Section 24 holds the **master comparison tables** (all RA operators; all join types). Fill them from memory before the exam.
5. Section 25 gives **frameworks** for the four query-writing tasks this unit gets examined on; Sections 26-27 are the mistakes list and rapid revision; practise with Section 28. There are **no past papers** for this course - do not hunt for any.

---

## 1. Relational algebra: introduction (slides 3, 16-17)

### 1.1 What relational algebra is

**Relational algebra (RA)** is a **procedural query language** used in DBMS to retrieve and manipulate data from relational databases. It forms the **theoretical foundation of SQL**.

The deck's five defining points (quote them in a definition question):

1. It is a **procedural** query language - it states *how* to compute the answer, step by step.
2. It **operates on relations** (tables).
3. **Each operation returns a new relation** - so operators compose into expressions.
4. It is the **mathematical foundation of SQL**.
5. It is mainly used for **query processing and optimization** inside a DBMS.

### 1.2 Where it sits among query languages

| Term | Meaning |
|---|---|
| Query language | A language in which a user requests information from the database |
| Procedural | Says **how** to get the result (a sequence of operations) |
| Non-procedural (declarative) | Says **what** the result should look like, not how to get it |
| "Pure" languages | Relational algebra (procedural); tuple relational calculus; domain relational calculus (the two calculi are declarative) |

Pure languages form the **underlying basis** of the query languages people actually use (SQL grew out of them).

### 1.3 The six basic operators

| # | Operator | Symbol (name) | ASCII form used here | Input |
|---|---|---|---|---|
| 1 | Select | sigma (Greek letter sigma) | sigma | one relation |
| 2 | Project | pi (Greek letter pi) | pi | one relation |
| 3 | Union | union (U-shape) | U | two relations |
| 4 | Set difference | minus sign | - | two relations |
| 5 | Cartesian product | times (x) | x | two relations |
| 6 | Rename | rho (Greek letter rho) | rho | one expression |

Operators take **one or two relations** as input and produce a **new relation** as output. Everything else in this unit (intersection, joins, division, aggregates) is built from these six.

---

## 2. Relations: the data relational algebra works on (slides 4-15)

### 2.1 Basic structure

Formally, given sets D1, D2, ..., Dn, a **relation r** is a **subset of D1 x D2 x ... x Dn**. A relation is a **set of n-tuples** (a1, a2, ..., an) where each ai belongs to Di.

Deck example:

```text
customer_name  = {Jones, Smith, Curry, Lindsay, ...}   (set of all customer names)
customer_street = {Main, North, Park, ...}             (set of all street names)
customer_city  = {Harrison, Rye, Pittsfield, ...}      (set of all city names)

r = { (Jones,   Main,  Harrison),
      (Smith,   North, Rye),
      (Curry,   North, Rye),
      (Lindsay, Park,  Pittsfield) }
is a relation over customer_name x customer_street x customer_city
```

### 2.2 Attribute types and domains

- Each attribute of a relation has a **name**.
- The set of allowed values for an attribute is its **domain**.
- Attribute values are (normally) **atomic** - indivisible. An attribute can hold an account number, but **not a set of account numbers**. A domain is atomic if all its members are atomic.
- The special value **null** is a member of **every domain**; null complicates the definition of many operations (the deck defers that discussion).

### 2.3 Relation schema and relation instance

| Concept | Deck definition | Example |
|---|---|---|
| Relation schema | R = (A1, A2, ..., An), a list of attributes | Customer_schema = (customer_name, customer_street, customer_city) |
| Relation on a schema | r(R) denotes relation r on schema R | customer(Customer_schema) |
| Relation instance | The **current values** of a relation, specified by a table | The customer table below |
| Tuple | An element t of r - one **row** | (Jones, Main, Harrison) |
| Attribute | A **column** | customer_city |

```text
customer
customer_name | customer_street | customer_city
Jones         | Main            | Harrison      -- tuple (row)
Smith         | North           | Rye
Curry         | North           | Rye
Lindsay       | Park            | Pittsfield
```

### 2.4 Relations are unordered

The **order of tuples is irrelevant** - tuples may be stored in an arbitrary order. The account relation with rows written in any order is the same relation. (Attribute order inside the schema is fixed by the schema definition.)

### 2.5 A database is multiple relations

- A database consists of **multiple relations**; information about an enterprise is broken into parts, each relation storing one part: **account** (accounts), **depositor** (which customer owns which account), **customer** (customers).
- Storing everything in one relation, say bank(account_number, balance, customer_name, ...), causes:
  - **repetition of information** - if two customers own one account, the account data repeats per customer;
  - the **need for null values** - to represent a customer with no account.
- **Normalization theory (Chapter 7)** handles how to design relational schemas - a forward pointer to Unit 3.

### 2.6 Keys

| Key type | Deck definition | Example (Customer) |
|---|---|---|
| Superkey | K is a subset of R; values for K are **sufficient to identify a unique tuple** in each possible relation r(R) ("possible r" = any relation that could exist in the modeled enterprise) | {customer_name, customer_street} and {customer_name} are both superkeys, assuming no two customers share a name |
| Candidate key | A superkey that is **minimal** - no subset of it is a superkey | {customer_name} |
| Primary key | The candidate key **chosen as the principal means of identifying tuples**; pick an attribute whose value never or very rarely changes (email is unique but may change) | customer_name (in the deck's toy example; real systems use customer_id) |

### 2.7 Foreign keys

- A relation schema may contain an attribute that **corresponds to the primary key of another relation** - that attribute is a **foreign key**.
- Example: in depositor, **customer_name** is a foreign key to customer and **account_number** is a foreign key to account.
- Constraint: only values occurring in the **primary key of the referenced relation** may occur in the foreign key of the referencing relation.

---

## 3. Selection - sigma (slides 18-19)

**Symbol:** sigma (Greek letter sigma). **Syntax:** sigma_p(r). **Category:** unary (one relation in, rows filtered out).

**Semantics:** sigma_p(r) = { t | t is in r and p(t) } - it picks the **rows (tuples)** of r that satisfy the **selection predicate** p. The result schema is the same as r's schema.

**The predicate p:** a formula in propositional calculus - terms connected by AND, OR, NOT. Each term has the form <attribute> op <attribute> or <attribute> op <constant>, where op is one of =, !=, >, >=, <, <=.

**Worked example (deck's example, Greek letters mapped to plain letters):**

```text
R(A, B, C, D):
A  B  C   D
a  a  1   7
a  b  5   7
b  b  12  3
b  b  23  10

sigma_{A=B AND D>5}(R):
A  B  C   D
a  a  1   7      (a=a and 7>5: keep)
b  b  23  10     (b=b and 10>5: keep)
-- rows 2 and 3 fail (A!=b; D=3 not > 5)
```

**Deck usage:** sigma_{branch_name = "Perryridge"}(account) - all accounts at the Perryridge branch.

**Notation notes:**
- The deck writes the AND connective as the caret symbol: sigma_{A=B ^ D>5}(r).
- Select filters **rows**; it never removes columns or duplicates.
- SQL cousin: the WHERE clause (not the SQL SELECT keyword - see mistake 1 in Section 26).

---

## 4. Projection - pi (slides 20-21)

**Symbol:** pi (Greek letter pi). **Syntax:** pi_{A1, A2, ..., Ak}(r). **Category:** unary (columns chosen).

**Semantics:** the result is the relation of **k columns** obtained by **erasing the columns that are not listed**. **Duplicate rows are removed**, because relations are sets.

**Worked example (deck's example):**

```text
R(A, B, C):
A  B   C
a  10  1
a  20  1
b  30  1
b  40  2

pi_{A,C}(R)  -- intermediate, before duplicate removal:
A  C
a  1
a  1
b  1
b  2

pi_{A,C}(R)  -- final, duplicates removed:
A  C
a  1
b  1
b  2
```

**Deck usage:** pi_{account_number, balance}(account) - drop the branch_name attribute of account.

**Notation notes:**
- Projection changes the schema: the result has only the listed attributes.
- Two projections may return fewer rows than the input even though selection never does - duplicate elimination is projection's signature side effect.
- SQL cousin: SELECT DISTINCT.

---

## 5. Union (slides 22-23)

**Symbol:** U (union glyph). **Syntax:** r U s. **Category:** binary.

**Semantics:** r U s = { t | t is in r or t is in s } - every tuple of r plus every tuple of s.

**Validity conditions (both required):**
1. r and s must have the **same arity** (same number of attributes).
2. The **attribute domains must be compatible** - the 2nd column of r holds the same type of values as the 2nd column of s, and so on.

**Worked example (deck's example):**

```text
r(A,B):      s(A,B):      r U s:
A  B         A  B         A  B
a  1         a  2         a  1
a  2         b  3         a  2
b  1                      b  1
                          b  3   (from s)
```

**Deck usage:** find all customers with either an account or a loan:
pi_{customer_name}(depositor) U pi_{customer_name}(borrower)

**Notation notes:** union is commutative (r U s = s U r); duplicates collapse since the result is a set.

---

## 6. Set difference (slides 24-25)

**Symbol:** minus sign. **Syntax:** r - s. **Category:** binary, **order matters**.

**Semantics:** r - s = { t | t is in r and t is not in s } - tuples of r that do not appear in s.

**Compatibility:** set differences must be taken between **compatible relations** - same arity, compatible domains (the same conditions as union).

**Worked example (deck's example):**

```text
r(A,B):      s(A,B):      r - s:       s - r:
A  B         A  B         A  B         A  B
a  1         a  2         a  1         b  3
a  2         b  3         b  1
b  1
```

**Notation notes:** r - s and s - r are different in general. Difference is the workhorse behind "but not" queries (Section 10, query 5) and behind intersection (Section 12).

---

## 7. Cartesian product (slides 26-27)

**Symbol:** x (times). **Syntax:** r x s. **Category:** binary, no condition.

**Semantics:** r x s = { t q | t is in r and q is in s } - **every tuple of r paired with every tuple of s**. The result's attributes are all attributes of r followed by all attributes of s.

**Size rule (exam favourite):** if r has n1 rows and a1 attributes, and s has n2 rows and a2 attributes, then r x s has **n1 x n2 rows** and **a1 + a2 attributes**.

**Assumption:** attributes of r(R) and s(S) are **disjoint** (R and S share no names). If they are not disjoint, **renaming must be used** first (Section 9).

**Worked example (deck's example):**

```text
r(A,B):      s(C,D,E):
A  B         C   D   E
a  1         a   10  a
b  2         b   10  a
             b   20  b
             g   10  b

r x s  (2 x 4 = 8 rows, 2 + 3 = 5 attributes):
A  B  C   D   E
a  1  a   10  a
a  1  b   10  a
a  1  b   20  b
a  1  g   10  b
b  2  a   10  a
b  2  b   10  a
b  2  b   20  b
b  2  g   10  b
```

**Notation notes:** the product alone is rarely the answer - it is the raw material that a selection (Section 8) turns into a join.

---

## 8. Composition of operations (slide 28)

Because every operation returns a relation, you can **build expressions using multiple operations**. The deck's example chains product and selection:

```text
sigma_{A=C}(r x s)  -- over the Section 7 relations

Step 1: r x s                (8 rows, Section 7)
Step 2: keep rows where A = C:
A  B  C   D   E
a  1  a   10  a
b  2  b   10  a
b  2  b   20  b
```

Reading an expression **inside-out** (innermost operation first) is the standard way to evaluate by hand - practise it; exams give partial marks for correct intermediate tables.

---

## 9. Rename - rho (slide 29)

**Symbol:** rho (Greek letter rho). **Syntax:** rho_x(E) or rho_{x(A1, A2, ..., An)}(E).

**Semantics (two jobs):**
1. rho_x(E) returns the expression E **under the name x** - it lets us name, and therefore refer to, the results of relational-algebra expressions.
2. rho_{x(A1, ..., An)}(E) also **renames the attributes**: if E has arity n, the result is E named x with attributes A1, ..., An.

**Why it exists:** to refer to a relation by **more than one name** - essential when a relation must be compared with itself (Section 10, query 7) or when two relations share attribute names and a product needs disjoint names (Section 7).

**Worked example:**

```text
account(account_number, branch_name, balance)

d <- rho_{d(account_number, branch_name, balance)}(account)
-- d is a second name for account; now "account x d" is legal
-- and each copy keeps its own attribute identity:
-- account.balance vs d.balance
```

**Notation notes:** rename changes names only - never rows or values. It is the cheapest operator and the one students forget (see mistake 6 in Section 26).

---

## 10. The banking database and worked queries (slides 30-34)

The deck's running schemas (memorize these six lines - every applied question uses them):

```text
branch   (branch_name, branch_city, assets)
customer (customer_name, customer_street, customer_city)
account  (account_number, branch_name, balance)
loan     (loan_number, branch_name, amount)
depositor(customer_name, account_number)
borrower (customer_name, loan_number)
```

**Query 1 - Find all loans of over $1200:**

```text
sigma_{amount > 1200}(loan)
```

**Query 2 - Find the loan number for each loan of amount greater than $1200:**

```text
pi_{loan_number}(sigma_{amount > 1200}(loan))
```

Select first, then project - filtering shrinks the rows before columns are dropped.

**Query 3 - Names of all customers who have a loan, an account, or both:**

```text
pi_{customer_name}(borrower) U pi_{customer_name}(depositor)
```

**Query 4 - Names of all customers who have a loan at the Perryridge branch:**

```text
pi_{customer_name}(
  sigma_{branch_name = "Perryridge"}(
    sigma_{borrower.loan_number = loan.loan_number}(borrower x loan)))
```

Read it inside-out: (1) product pairs every borrower row with every loan row; (2) the inner selection keeps pairs whose loan numbers agree - that is the join condition; (3) the outer selection keeps Perryridge pairs; (4) project the names.

**Query 5 - ...but do not have an account at any branch:**

```text
  pi_{customer_name}(sigma_{branch_name = "Perryridge"}(
    sigma_{borrower.loan_number = loan.loan_number}(borrower x loan)))
- pi_{customer_name}(depositor)
```

"But not" = set difference (Section 6).

**Query 6 (slide 33) - the same Perryridge question, written the other way round:**

```text
pi_{customer_name}(sigma_{loan.loan_number = borrower.loan_number}(
  (sigma_{branch_name = "Perryridge"}(loan)) x borrower))
```

Here the branch filter runs **before** the product, so the intermediate result is smaller. Two syntactically different expressions can compute the same relation - that equivalence is what the query optimizer exploits (Section 1.1, point 5).

**Query 7 (slide 34) - Find the largest account balance (the "relational comparison" classic):**

Strategy (deck): find those balances that are **not** the largest, then subtract them from all balances.

```text
pi_{balance}(account)
- pi_{account.balance}(sigma_{account.balance < d.balance}(account x rho_{d}(account)))
```

How it works: rho gives account a second name d so each balance can be compared with all others; the selection keeps balances that some larger balance beats (the not-largest ones); the difference leaves exactly the largest.

---

## 11. Formal syntax of relational algebra (slide 35)

A **basic expression** is either:

1. a **relation in the database**, or
2. a **constant relation** (an explicitly written set of tuples, e.g. {("Downtown"), ("Uptown")}).

If E1 and E2 are relational-algebra expressions, then all of these are also relational-algebra expressions:

| Expression | Meaning |
|---|---|
| E1 U E2 | union |
| E1 - E2 | set difference |
| E1 x E2 | Cartesian product |
| sigma_p(E1) | selection, p a predicate on attributes in E1 |
| pi_S(E1) | projection, S a list of some attributes of E1 |
| rho_x(E1) | rename, x the new name for the result of E1 |

This inductive definition is the **syntax** the syllabus names; the per-operator definitions in Sections 3-13 are the **semantics**. Say exactly that in a "syntax and semantics" question.

---

## 12. Set intersection (slides 36-37)

**Symbol:** intersection glyph (upside-down U). **ASCII form here:** INTERSECT. **Syntax:** r INTERSECT s.

**Semantics:** r INTERSECT s = { t | t is in r and t is in s }.

**Assumptions:** same arity; compatible domains (as for union and difference).

**Derived-operator identity (memorize):** r INTERSECT s = r - (r - s)

**Worked example (deck's example):**

```text
r(A,B):      s(A,B):      r INTERSECT s:
A  B         A  B         A  B
a  1         a  2         a  2
a  2         b  3
b  1
```

**Deck usage:** customers who have both a loan and an account:
pi_{customer_name}(borrower) INTERSECT pi_{customer_name}(depositor)

**Notation notes:** intersection is **not** one of the six basic operators - it is derived from difference. Both directions of the identity are worth writing: r INTERSECT s = r - (r - s) = s - (s - r).

---

## 13. Division (slides 38-41)

**Symbol:** division sign. **ASCII form here:** /. **Syntax:** r / s.

**When to use it:** division is **suited to queries that include the phrase "for all"** - "customers who have an account at **all** branches", "students who took **every** listed course".

**Setup:** let r and s be relations on schemas R and S, where

```text
R = (A1, ..., Am, B1, ..., Bn)     S = (B1, ..., Bn)
```

so S's attributes are exactly r's trailing attributes. The **result schema is R - S = (A1, ..., Am)** - the B columns disappear.

**Definition (semantics):**

```text
r / s = { t | t is in pi_{R-S}(r)  AND  for every tuple u in s, the
          concatenation t u is in r }
```

t u means the **concatenation** of tuples t and u into a single tuple. Read it aloud: "t qualifies when t glued to **every** tuple of s is present in r."

**Worked example (deck-style, small):**

```text
r(A, B):        s(B):
A  B            B
a  1            1
a  2            2
a  3
b  1
c  1
d  1
d  2

r / s  (schema A):
A
a     (a appears with 1 AND 2)
d     (d appears with 1 AND 2)
-- b and c appear only with 1, so they fail the "for all" test
```

**Second example (the deck's harder one, Greek letters mapped to plain letters):**

```text
r(A, B, C, D, E):            s(D, E):
A  B  C  D  E                D  E
p  u  p  u  1                u  1
p  u  g  u  1                v  1
p  u  g  v  1
q  u  g  u  3
q  u  g  v  1
r  u  g  u  1
r  u  g  v  1
r  u  q  v  1

r / s  (schema A, B, C):
A  B  C
p  u  g     (pairs with BOTH (u,1) and (v,1): rows 2 and 3)
r  u  g     (rows 6 and 7)
-- q fails: (q,u,g,u,1) is absent (row 4 has E=3)
-- (p,u,p) and (r,u,q) fail: their (D=b-side) partners are absent
```

**Property (deck, slide 41):** let q = r / s. Then q is the **largest relation satisfying q x s is a subset of r**. Every q x s row lands inside r, and no bigger q manages that. This property **is** a relational comparison (Section 16.3).

**Division in terms of the basic operators (S is a subset of R):**

```text
r / s = pi_{R-S}(r) - pi_{R-S}( ( pi_{R-S}(r) x s ) - pi_{R-S,S}(r) )
```

Why it works:
- pi_{R-S,S}(r) simply reorders r's attributes into the (A..., B...) shape.
- pi_{R-S}( ( pi_{R-S}(r) x s ) - pi_{R-S,S}(r) ) finds every candidate t for which **some** tuple u of s makes t u **absent** from r - the failures.
- Subtracting the failures from all candidates leaves the winners.

**Notation notes:**
- Result schema = R - S only. The B attributes do not come back (mistake 10 in Section 26).
- Division answers "for all"; intersection answers "at least one of each listed" only when you enumerate; do not mix them up.

---

## 14. Assignment (slide 42)

**Symbol:** left arrow. **ASCII form here:** <-.

**Purpose:** a convenient way to express **complex queries** - write the query as a **sequential program**: a series of assignments followed by an expression whose value is displayed as the query result.

**Rules:**
- The result of the expression on the right of <- is assigned to the **relation variable** on the left.
- Assignment must **always be made to a temporary relation variable**.
- The variable may be used in **subsequent expressions**.

**Example (deck): write r / s with assignment:**

```text
temp1  <- pi_{R-S}(r)
temp2  <- pi_{R-S}((temp1 x s) - pi_{R-S,S}(r))
result =  temp1 - temp2
```

**Notation notes:** assignment is bookkeeping, not a new query power - any assigned program can be rewritten as one nested expression. It buys readability and lets you name intermediate tables in exam answers.

---

## 15. Bank queries with joins and division (slides 43-45)

**Query 8 - Names of all customers who have a loan AND an account:**

```text
pi_{customer_name}(borrower) INTERSECT pi_{customer_name}(depositor)
```

**Query 9 - Names of customers who have a loan, with the loan amount (natural join at work):**

```text
pi_{customer_name, loan_number, amount}(borrower JOIN loan)
```

The bowtie (written JOIN here) matches borrower rows to loan rows on the shared loan_number attribute - one line instead of product + selection (Section 19).

**Query 10 - Customers who have an account at BOTH the Downtown and the Uptown branches:**

```text
Query 1 (intersection of two filtered joins):
  pi_{customer_name}(sigma_{branch_name = "Downtown"}(depositor JOIN account))
  INTERSECT
  pi_{customer_name}(sigma_{branch_name = "Uptown"}(depositor JOIN account))

Query 2 (division with a constant relation):
  pi_{customer_name, branch_name}(depositor JOIN account)
  / rho_{temp(branch_name)}({("Downtown"), ("Uptown")})
```

Note that Query 2 uses a **constant relation** (Section 11) as the denominator - the "for all" set is written literally.

**Query 11 - Customers who have an account at ALL branches located in Brooklyn:**

```text
pi_{customer_name, branch_name}(depositor JOIN account)
/ pi_{branch_name}(sigma_{branch_city = "Brooklyn"}(branch))
```

The denominator collects the Brooklyn branch names; the division keeps customers paired with **every** one of them. This is the model answer pattern for every "for all" bank query.

---

## 16. Aggregates: grouping, ungrouping, relational comparison (slides 46-49)

### 16.1 Aggregate functions

An **aggregation function** takes a **collection of values** and returns a **single value**:

| Function | Returns |
|---|---|
| avg | average value |
| min | minimum value |
| max | maximum value |
| sum | sum of values |
| count | number of values |

### 16.2 The aggregate operation (grouping)

```text
G1, G2, ..., Gn  g  F1(A1), F2(A2), ..., Fm(Am)  (E)
```

- E is any relational-algebra expression; the g sign separates grouping from aggregation.
- G1, ..., Gn is the list of attributes to **group** by (it **can be empty**).
- Each Fi is an aggregate function; each Ai is the attribute it works on.

**Worked example 1 - whole-relation aggregate (empty grouping list, the deck's r):**

```text
R(A, B, C):
A  B  C
a  a  7
a  b  7
b  b  3
b  b  10

g sum(C)(R):
sum_C
27        (7 + 7 + 3 + 10 - one row, one value)
```

**Worked example 2 - grouped aggregate (the deck's account relation):**

```text
account:
branch_name  account_number  balance
Perryridge   A-102           400
Perryridge   A-201           900
Brighton     A-217           750
Brighton     A-215           750
Redwood      A-222           700

branch_name g sum(balance)(account):
branch_name  sum(balance)
Perryridge   1300          (400 + 900)
Brighton     1500          (750 + 750)
Redwood      700
```

**Grouping and ungrouping in one view:** grouping collects tuples that share the G-values and collapses each group into **one output row** per group; ungrouping is the reverse reading - expanding those summary rows back toward the original tuples. The deck exercises both readings: example 1 aggregates the whole relation (no grouping attributes), example 2 produces one row per branch_name group.

### 16.3 Naming the result

The result of aggregation **does not have a name**. Use rename to give it one - the deck allows renaming **as part of** the aggregate operation:

```text
branch_name g sum(balance) as sum_balance (account)
```

### 16.4 Relational comparison

The syllabus names relational comparison; the deck exercises it in three places rather than on a dedicated slide:

1. The division property "q = r / s is the **largest relation** satisfying q x s is a subset of r" (slide 41) compares whole relations.
2. The **constant relation** {("Downtown"), ("Uptown")} (slide 44) lets a query compare results against an explicitly written set.
3. The largest-balance query (slide 34) computes "balances not beaten by any other balance" - a comparison expressed through rename + product + selection + difference.

So in this course: relational comparisons are expressed **through the operators** (set operations on whole-relation results), not through a separate comparison operator. Flag this as derived-from-syllabus when you cite it.

---

## 17. Joins: overview (slide 50)

- The **join operation is one of the most useful and commonly used operations** to extract information from two or more relations.
- It is denoted by the **bowtie** symbol (written JOIN or >< in these notes) and joins two relations to form a **new relation on the basis of common attributes** present in the two relations.
- Deck's type list (memorize the numbering):

| # | Type | Subtypes |
|---|---|---|
| 1 | Inner Join | - |
| 2 | Outer Join | 2.1 Left join, 2.2 Right join, 2.3 Full join |
| 3 | Theta Join | - |
| 4 | Natural Join | - |
| 5 | Cross Join | - |

The deck illustrates the outer-join family with the standard set-style (Venn) figures: inner = the overlap only; left = overlap plus all of the left circle; right = overlap plus all of the right circle; full = everything in both circles.

Running example for Sections 18-22 (clean, self-contained):

```text
Employee(EmpID, Name, DeptID):      Department(DeptID, DeptName):
EmpID  Name   DeptID                DeptID  DeptName
1      Ash    10                    10      Sales
2      Bina   20                    20      HR
3      Chet   30                    40      Finance
```

---

## 18. Inner join (slides 51-53)

**Definition (deck):** an INNER JOIN **returns records that have matching values in both tables**. Only rows with matching values in the specified columns are included in the result set.

**Symbol/notation:** the bowtie with a condition; the deck writes the example inline as:

```text
Employee JOIN (Employee.DeptID = Department.DeptID) Department
```

**Result (running example):**

```text
EmpID  Name  DeptID  DeptName
1      Ash   10      Sales
2      Bina  20      HR
-- Chet (30) has no department; Finance (40) has no employee: both excluded
```

**Benefits (deck):**

1. Ensures **data consistency** by including only related records.
2. **Simplifies complex queries** by combining related data.

**Limitations (deck):**

1. **Excludes non-matching records**, which might be necessary in some analyses.
2. Can lead to **loss of information** if there are no matches.

**Notation notes:** the inner join with an equality condition is the workhorse join; when the condition uses any comparison operator it is the theta join (Section 21); when the condition is implied by shared attribute names it is the natural join (Section 19).

---

## 19. Natural join (slides 54-55)

**Definition (deck):** let r and s be relations on schemas R and S. Then r JOIN s is a relation on schema **R U S** obtained as follows:

- consider each pair of tuples tr from r and ts from s;
- if tr and ts have the **same value on each of the attributes in R INTERSECT S** (the shared attributes), add a tuple t to the result, where t has tr's values on r's attributes and ts's values on s's attributes.

So the natural join **joins on all common attributes automatically** and keeps **one copy** of each shared attribute.

**Deck example shape:** R = (A, B, C, D), S = (E, B, D) - result schema = (A, B, C, D, E), and

```text
r JOIN s = pi_{r.A, r.B, r.C, r.D, s.E}(sigma_{r.B = s.B AND r.D = s.D}(r x s))
```

That one line is the whole definition expressed through the basic operators - write it in any "express the join using basic operations" question.

**Worked example (deck's example; Greek letters mapped: alpha->a, beta->b, gamma->g, delta->d):**

```text
r(A, B, C, D):          s(B, D, E):
A  B  C  D              B  D  E
a  1  a  x              1  x  a
b  2  g  x              3  x  b
g  4  b  y              1  x  g
a  1  g  x              2  y  d
d  2  b  y              3  y  e

r JOIN s  (match on B and D; result schema A, B, C, D, E):
A  B  C  D  E
a  1  a  x  a
a  1  a  x  g
a  1  g  x  a
a  1  g  x  g
d  2  b  y  d
-- (b,2,g,x) dropped: no s row with (B,D) = (2,x)
-- (g,4,b,y) dropped: no s row with (4,y)
```

**Notation notes:**
- No condition is written - common attribute **names** carry the condition.
- If the two relations share **no** attribute, r JOIN s degenerates to r x s.
- Shared attributes appear **once** in the result.

---

## 20. Outer joins: left, right, full (slides 56-59)

**Definition (deck):** an **extension of the join operation that avoids loss of information**. It computes the join and then **adds tuples from one relation that do not match tuples in the other relation** to the result of the join.

**Null values:** padded cells use **null**, which signifies that the value is **unknown or does not exist**. All comparisons involving null are, roughly speaking, **false by definition** (the deck treats the precise semantics later).

**The deck's exhibit - memorize these two tables:**

```text
loan(loan_number, branch_name, amount):   borrower(customer_name, loan_number):
L-170  Downtown    3000                   Jones   L-170
L-230  Redwood     4000                   Smith   L-230
L-260  Perryridge  1700                   Hayes   L-155
```

**Plain (inner/natural) join loan JOIN borrower - unmatched rows vanish:**

```text
loan_number  branch_name  amount  customer_name
L-170        Downtown     3000    Jones
L-230        Redwood      4000    Smith
-- L-260 (no borrower) and Hayes's L-155 (no loan) are LOST here
```

**Left outer join - loan LEFT JOIN borrower (all loan rows survive):**

```text
loan_number  branch_name  amount  customer_name
L-170        Downtown     3000    Jones
L-230        Redwood      4000    Smith
L-260        Perryridge   1700    null          <-- loan with no borrower kept
```

**Right outer join - loan RIGHT JOIN borrower (all borrower rows survive):**

```text
loan_number  branch_name  amount  customer_name
L-170        Downtown     3000    Jones
L-230        Redwood      4000    Smith
L-155        null         null    Hayes         <-- borrower with no loan kept
```

**Full outer join - loan FULL JOIN borrower (both sides survive):**

```text
loan_number  branch_name  amount  customer_name
L-170        Downtown     3000    Jones
L-230        Redwood      4000    Smith
L-260        Perryridge   1700    null          <-- from the left side
L-155        null         null    Hayes         <-- from the right side
```

**Notation notes:**
- Left/right is about **position in the expression**: LEFT keeps every row of the relation written on the left of the operator.
- The full outer join result equals the left outer join rows plus the right-side-only rows (L-155) - not the union of two join outputs.
- Outer joins answer "show me everyone, matched or not" questions (for example, every loan with its borrower if any).

---

## 21. Theta join (slide 60)

**Definition (deck):** a join that **links tables based on a condition that is a comparison operator**.

**Notation:** R JOIN_theta S, where theta is the condition, for example R.A = S.B. Example operators: =, !=, >, <, >=, <=.

**Deck's example (equality condition):**

```text
Employee JOIN (Employee.DeptID = Department.DeptID) Department
```

**A non-equality theta join (the case natural join cannot express):**

```text
Grades(Score): 1, 3        Cutoffs(MinScore): 2

Grades JOIN_{Score >= MinScore} Cutoffs:
Score  MinScore
3      2
-- Score 1 fails (1 >= 2 is false)
```

**Notation notes:**
- The theta join is the **general** conditional join; the equijoin (condition uses =) is its most common special case.
- Semantically, R JOIN_theta S = sigma_theta(R x S): product first, then the condition.
- Unlike the natural join, a theta join keeps **both copies** of any shared attribute (r.A and s.A stay separate columns), and nothing matches "automatically" - the condition does the work.

---

## 22. Cross join (slide 61)

**Definition (deck):** the cross join **produces the Cartesian product of two tables, combining all rows from the first table with all rows from the second table**.

**Notation:** R x S. Deck's usage hint: Products x Orders (generate every product-order combination).

**Result (running example):**

```text
Employee CROSS JOIN Department   (3 x 3 = 9 rows, 3 + 2 = 5 columns):
EmpID  Name  DeptID  DeptID  DeptName
1      Ash   10      10      Sales
1      Ash   10      20      HR
1      Ash   10      40      Finance
2      Bina  20      10      Sales
2      Bina  20      20      HR
2      Bina  20      40      Finance
3      Chet  30      10      Sales
3      Chet  30      20      HR
3      Chet  30      40      Finance
```

**Notation notes:**
- **No join condition** - the cross join IS r x s from Section 7 in SQL clothing.
- In SQL the two sides' same-named columns coexist (both DeptID columns above); qualify them as E.DeptID / D.DeptID.

---

## 23. The join types table in SQL (slide 63)

The deck closes with this comparison table (SQL syntax column quoted as in the deck - it is the exam's favourite "compare all joins" exhibit):

| Join type | Definition | Join condition | Returns | Unmatched rows | Example syntax |
|---|---|---|---|---|---|
| INNER JOIN | Returns only rows that have matching values in both tables | ON Table1.column = Table2.column | Only matching rows | Excluded | SELECT * FROM Employee E INNER JOIN Department D ON E.DeptID = D.DeptID; |
| LEFT OUTER JOIN (LEFT JOIN) | All rows from the left table and matching rows from the right table | ON Table1.column = Table2.column | All left rows + matching right rows | Left rows retained; right-side values become NULL if no match | SELECT * FROM Employee E LEFT JOIN Department D ON E.DeptID = D.DeptID; |
| RIGHT OUTER JOIN (RIGHT JOIN) | All rows from the right table and matching rows from the left table | ON Table1.column = Table2.column | All right rows + matching left rows | Right rows retained; left-side values become NULL if no match | SELECT * FROM Employee E RIGHT JOIN Department D ON E.DeptID = D.DeptID; |
| FULL OUTER JOIN (FULL JOIN) | Returns all rows from both tables | ON Table1.column = Table2.column | Matching rows + all unmatched rows from both tables | Unmatched rows from both tables appear with NULL values | SELECT * FROM Employee E FULL OUTER JOIN Department D ON E.DeptID = D.DeptID; |
| THETA JOIN | Rows that satisfy a specified comparison condition | Comparison operators (=, <, >, <=, >=, !=) | Rows satisfying the given condition | Depends on the comparison condition | SELECT * FROM Employee E JOIN Department D ON E.DeptID > D.DeptID; |
| NATURAL JOIN | Automatically joins tables based on columns having the same name and compatible data types | No ON clause required | Matching rows based on common column(s) | Excluded | SELECT * FROM Employee NATURAL JOIN Department; |
| CROSS JOIN | Produces the Cartesian product of two tables | No join condition | Every row of the first combined with every row of the second | Not applicable | SELECT * FROM Employee CROSS JOIN Department; |

---

## 24. Master comparison tables

### 24.1 All relational algebra operators

| Operator | Symbol (name) | Syntax | Semantics (one line) | Requirements / notes |
|---|---|---|---|---|
| Selection | sigma | sigma_p(r) | rows of r satisfying predicate p | p built from =, !=, >, >=, <, <= with AND, OR, NOT; schema unchanged |
| Projection | pi | pi_{A1,...,Ak}(r) | keep listed columns | duplicates removed; schema shrinks to listed attributes |
| Union | U | r U s | tuples in r or s | same arity + compatible domains |
| Set difference | - | r - s | tuples in r and not in s | compatible relations; order matters |
| Cartesian product | x | r x s | every r tuple paired with every s tuple | rows multiply, attributes concatenate; rename if names clash |
| Rename | rho | rho_x(E), rho_{x(A1,...,An)}(E) | E under name x (and renamed attributes) | enables self-comparison; changes names only |
| Intersection | cap symbol | r INTERSECT s | tuples in both r and s | compatible relations; derived: r - (r - s) |
| Division | division sign | r / s | A-values paired with every s tuple | R = (A..., B...), S = (B...); result schema R - S; "for all" queries |
| Assignment | left arrow | temp <- expression | store result in a temporary relation variable | bookkeeping for complex queries |
| Aggregate / grouping | g | G1,...,Gn g F1(A1),... (E) | one summary row per group | F in avg, min, max, sum, count; G-list may be empty; rename with "as" |

### 24.2 All join types

| Join | Condition needed? | What survives | Unmatched rows | RA reading |
|---|---|---|---|---|
| Inner join | Yes (usually =) | Only matching row pairs | Excluded (information loss) | sigma_condition(r x s) |
| Natural join | No - common attribute names | Matching pairs, merged on ALL shared attributes | Excluded | pi + sigma over r x s; schema R U S, shared attrs once |
| Theta join | Yes - any comparison (=, !=, >, <, >=, <=) | Pairs satisfying the condition | Depends on condition | sigma_theta(r x s); keeps both copies of shared columns |
| Left outer join | Yes | All left rows + matches | Left-only rows padded with null | inner join + unmatched left rows |
| Right outer join | Yes | All right rows + matches | Right-only rows padded with null | mirror of left |
| Full outer join | Yes | All rows from both sides | Both sides' unmatched rows padded with null | left outer + right-only rows |
| Cross join | No - none allowed | Every combination | Not applicable | exactly r x s |

---

## 25. Exam scenario frameworks

There are no past papers for this course - these frameworks are built from the deck's worked examples and the CO2 verb "apply".

**Framework A - Writing relational algebra from an English query:**

```text
1. Underline the nouns -> relations (loan, depositor, account ...); the
   conditions -> selections; the "show me" fields -> projections.
2. Spot the connective: "or" -> union; "and" (both facts) -> intersection
   or a join; "but not" -> set difference; "all/every" -> division.
3. If two facts live in different relations, connect them: shared attribute
   name -> JOIN; otherwise product + equality selection.
4. Order the pipeline inside-out: filter rows first, join, then project
   the answer columns last.
5. Rename (rho) whenever one relation is compared with itself or two
   relations share attribute names.
6. Write the final one-line expression, then verify on a 3-row toy table.
```

**Framework B - Choosing the right join type:**

```text
Signal in the question            -> Join to use
"matching records only"           -> INNER JOIN
"no condition written, common
 column names"                    -> NATURAL JOIN
"every X, with Y where it exists" -> LEFT/RIGHT OUTER JOIN (side = the
                                     relation that must survive fully)
"everyone from both sides"        -> FULL OUTER JOIN
"condition like > or !="          -> THETA JOIN
"every combination"               -> CROSS JOIN
"for all"                         -> not a join: DIVISION
Then state what happens to unmatched rows (kept with null / dropped) -
that sentence earns the mark.
```

**Framework C - Division queries ("for all" semantics):**

```text
1. Split the query: WHICH entity must satisfy the condition (the A
   attributes), and WHAT must it be paired with in every case (the B
   attributes / denominator set)?
2. Build the numerator: project (A, B) pairs from the relevant join.
3. Build the denominator: the set of B-values demanded ("all branches in
   Brooklyn" -> pi_{branch_name}(sigma_{branch_city = "Brooklyn"}(branch));
   a literal list -> a constant relation).
4. Write numerator / denominator; the answer schema is A only.
5. Sanity-check with the property: the answer q is the largest relation
   with q x (denominator) contained in the numerator.
6. Optional full marks move: rewrite it with assignment (temp1, temp2,
   result) to show the basic-operator version.
```

**Framework D - Evaluating or transforming an expression step by step:**

```text
1. Number the operations from the innermost parenthesis outward.
2. Under each step, draw the intermediate relation (tiny tables, correct
   row counts: product multiplies rows, selection prunes, projection
   de-duplicates).
3. When asked to "write it another way", keep the result relation fixed
   and move a selection EARLIER (before a product) as in the deck's
   Query 1 vs Query 2 for Perryridge - say that this shrinks the
   intermediate result, which is why the optimizer prefers it.
4. Close with the final projected columns and one sentence on what the
   query returns in English.
```

---

## 26. Common exam mistakes

1. Confusing sigma (selection) with SQL's SELECT keyword - sigma **filters rows**; choosing columns is **projection**.
2. Forgetting that projection **removes duplicate rows** - quoting the 4-row intermediate table of pi_{A,C} as the final answer.
3. Taking a union or difference of **incompatible** relations - same arity and compatible domains are mandatory for U, -, and INTERSECT.
4. Writing r - s when the query needs s - r; difference is **not commutative**.
5. Getting the Cartesian product size wrong - rows **multiply** (n1 x n2), attributes **add** (a1 + a2).
6. Skipping **rename** in the largest-balance query - without rho_d(account) the product cannot compare account with itself.
7. Expecting division's result to include the B attributes - the result schema is **R - S** only.
8. Using intersection or a join where "**for all**" is asked - only division checks every denominator value.
9. Reciting intersection as a basic operator - it is **derived**: r INTERSECT s = r - (r - s).
10. Saying the natural join needs an ON condition - it matches **automatically on all shared attributes** and keeps one copy of them; a written condition makes it a theta/inner join.
11. Calling an outer join's null rows an error - null padding is exactly the point: outer joins **avoid loss of information**.
12. Swapping left and right outer joins - LEFT keeps **every row of the relation written on the left of the operator**, regardless of which table is "more important".
13. Building the full outer join as "left outer join plus matches" - it must also keep **right-side-only** rows (Hayes's L-155 row).
14. Treating a cross join as a join with a missing condition - it **has no condition by definition**; NATURAL JOIN has no ON clause, THETA/INNER require one.
15. Forgetting that **any comparison with null is false by definition** - null rows silently vanish from selections and inner joins.
16. Leaving the aggregate result unnamed - write "as sum_balance" (rename), and remember the grouping list may be **empty** (whole-relation aggregate).
17. Assigning to a permanent relation - assignment targets **temporary relation variables** only.
18. In step-by-step evaluations, applying a selection to the wrong operand - in sigma_{borrower.loan_number = loan.loan_number}(borrower x loan) the selection acts on the **product**, so both columns exist.

---

## 27. Rapid revision

### 27.1 One-line definitions

| Term | Definition |
|---|---|
| Relational algebra | Procedural query language; operators on relations returning relations; foundation of SQL |
| Pure languages | Relational algebra (procedural), tuple and domain relational calculus (declarative) |
| Relation | Subset of D1 x ... x Dn; a set of n-tuples |
| Domain | Set of allowed values of an attribute; atomic (indivisible) values; null in every domain |
| Relation schema | R = (A1, ..., An); r(R) is a relation on that schema |
| Relation instance | Current values of a relation, shown as a table; rows = tuples, columns = attributes |
| Unordered | Tuple order is irrelevant |
| Superkey | Attribute set whose values identify a unique tuple in every possible r(R) |
| Candidate key | Minimal superkey |
| Primary key | Chosen candidate key; stable attribute preferred |
| Foreign key | Attribute referencing another relation's primary key; only referenced values allowed |
| Selection | sigma_p(r): rows satisfying predicate p |
| Projection | pi_{A1,...,Ak}(r): keep listed columns, drop duplicates |
| Union | r U s: in r or s; same arity + compatible domains |
| Set difference | r - s: in r and not in s; order matters |
| Cartesian product | r x s: all pairs; rows multiply, attributes add |
| Composition | Operations chain because each returns a relation |
| Rename | rho_x(E): name a result / second name for a relation |
| Constant relation | Explicitly written tuple set, e.g. {("Downtown"), ("Uptown")} |
| Intersection | r INTERSECT s: in both; derived as r - (r - s) |
| Division | r / s: tuples t of pi_{R-S}(r) paired with EVERY s tuple; largest q with q x s inside r |
| Assignment | temp <- expression into a temporary relation variable |
| Aggregate operation | G1,...,Gn g F1(A1),... (E); avg, min, max, sum, count; G-list may be empty |
| Grouping / ungrouping | Collapse tuples per G-values into one summary row / read summaries back per group |
| Relational comparison | Comparing whole relations via set ops (division property, constant relations) |
| Join | Bowtie operation combining two relations on common attributes |
| Inner join | Matching rows only; non-matches lost |
| Natural join | Automatic match on ALL shared attributes; schema R U S; shared columns once |
| Theta join | Join on a comparison condition (=, !=, >, <, >=, <=) |
| Outer joins | Left / right / full: keep all rows of the named side(s), null-pad the rest |
| Cross join | Cartesian product; no condition |
| Null | Unknown or nonexistent; comparisons with null are false by definition |

### 27.2 Mnemonics

- Six basic operators: **"Some People Use Different Cars Rarely"** = Select, Project, Union, Difference, Cartesian product, Rename.
- Select vs project: **"Sigma Sifts rows, Pi Picks columns."**
- Set-operation compatibility: **"Same Shape, Same Types"** (same arity, compatible domains).
- Aggregate functions: **"A Min Max Sum Count"** = avg, min, max, sum, count.
- Join menu: **"I Never Take Outer Crossings"** = Inner, Natural, Theta, Outer, Cross.
- Outer joins: **"Left keeps Left, Right keeps Right, Full keeps all - nulls fill the gaps."**
- Division: **"ALL in the denominator, ONLY the A-columns out."**
- Natural vs theta: **"Natural Names, Theta Tells"** - natural matches by shared names, theta needs a stated condition.

### 27.3 Quick reference

```text
RELATIONAL ALGEBRA - OPERATOR QUICK REFERENCE (ASCII forms)
sigma_p(r)           select: rows of r where predicate p holds
pi_A1,...,Ak(r)      project: keep columns A1..Ak, remove duplicate rows
r U s                union: tuples in r or s   (arity + domains compatible)
r - s                difference: tuples in r not in s (order matters)
r x s                cartesian product: all pairs; rows multiply, cols add
rho_x(E)             rename: E under name x
rho_x(A1,...,An)(E)  rename: E as x with attributes A1..An
r INTERSECT s        intersection: = r - (r - s)  (derived operator)
r / s                division: A-values paired with EVERY B-value of s
                     property: q = r / s is the largest q with q x s in r
temp <- expr         assignment to a temporary relation variable
G1,...,Gn g F1(A1),...,Fm(Am)(E)   grouping + aggregation
                     F in {avg, min, max, sum, count}; G-list may be empty
                     rename inside: ... g sum(balance) as sum_balance (...)

JOINS (bowtie = JOIN)
r JOIN s             natural join: all shared attributes, schema R U S
r JOIN_theta S       theta join: sigma_theta(r x s); any comparison op
r INNER JOIN s       matching rows only
r LEFT JOIN s        all left rows + matches (null-pad right side)
r RIGHT JOIN s       all right rows + matches (null-pad left side)
r FULL JOIN s        all rows from both sides (null-pad either side)
r CROSS JOIN s       cartesian product: no condition at all

BANK SCHEMAS (quote these first in any applied answer)
branch(branch_name, branch_city, assets)
customer(customer_name, customer_street, customer_city)
account(account_number, branch_name, balance)
loan(loan_number, branch_name, amount)
depositor(customer_name, account_number)
borrower(customer_name, loan_number)
```

---

## 28. Practice questions

### 28.1 MCQs

1. Relational algebra is a:
   - A) Procedural query language
   - B) Non-procedural query language
   - C) Declarative calculus
   - D) Storage structure

2. Which is NOT one of the six basic relational algebra operators?
   - A) Select
   - B) Project
   - C) Intersection
   - D) Rename

3. Every relational algebra operation accepts relations as input and produces:
   - A) A single tuple
   - B) A new relation
   - C) An attribute domain
   - D) A key

4. sigma_{branch_name = "Perryridge"}(account) returns:
   - A) Only the branch_name column
   - B) All account rows (all columns) whose branch_name is Perryridge
   - C) All branches
   - D) The count of Perryridge accounts

5. The signature side effect of projection is:
   - A) Filtering rows by a predicate
   - B) Removing duplicate rows
   - C) Sorting the result
   - D) Renaming the relation

6. For r U s to be valid, r and s must have:
   - A) The same arity and compatible domains
   - B) The same number of rows
   - C) Disjoint attribute names
   - D) A common primary key

7. r - s contains tuples that are:
   - A) In r or in s
   - B) In r but not in s
   - C) In s but not in r
   - D) In both r and s

8. If r has 3 rows and s has 4 rows, r x s has:
   - A) 7 rows
   - B) 12 rows
   - C) 3 rows
   - D) 1 row

9. rho_{x(A1, ..., An)}(E) returns:
   - A) E named x with attributes renamed to A1, ..., An
   - B) The rows of E satisfying x
   - C) E divided by x
   - D) E grouped by A1, ..., An

10. The identity for set intersection is:
    - A) r INTERSECT s = r - (r - s)
    - B) r INTERSECT s = (r - s) - r
    - C) r INTERSECT s = r U s
    - D) r INTERSECT s = s - r

11. The division operation suits queries containing the phrase:
    - A) "at least one"
    - B) "for all"
    - C) "none of"
    - D) "on average"

12. If R = (A1, ..., Am, B1, ..., Bn) and S = (B1, ..., Bn), then r / s has schema:
    - A) R U S
    - B) R - S = (A1, ..., Am)
    - C) R INTERSECT S
    - D) S

13. For q = r / s, q is the:
    - A) Smallest relation satisfying q x s inside r
    - B) Largest relation satisfying q x s inside r
    - C) Empty relation
    - D) Same relation as r x s

14. In G1, ..., Gn g F1(A1), ..., Fm(Am) (E), the G-list holds:
    - A) The aggregate functions
    - B) The attributes to group by (may be empty)
    - C) The result names
    - D) The join conditions

15. The result of aggregation has no name; the deck's fix is:
    - A) Selection
    - B) Rename, allowed inside the operation with "as"
    - C) Division
    - D) Cartesian product

16. The natural join r JOIN s matches tuples on:
    - A) An explicitly written ON condition
    - B) All attributes common to R and S
    - C) Primary keys only
    - D) No attributes (pure product)

17. In loan LEFT JOIN borrower (loan written first), rows of loan without a borrower:
    - A) Are dropped
    - B) Appear with nulls in borrower-side columns
    - C) Cause an error
    - D) Are duplicated

18. The FULL OUTER JOIN of loan and borrower keeps:
    - A) Only matching rows
    - B) Loan-side non-matches only
    - C) Borrower-side non-matches only
    - D) Non-matches from both sides, padded with nulls

19. A theta join differs from a natural join because it:
    - A) Uses any comparison condition and keeps both copies of shared columns
    - B) Requires identical attribute names
    - C) Removes duplicates automatically
    - D) Cannot use equality

20. CROSS JOIN is:
    - A) A join that needs an ON clause
    - B) The Cartesian product with no join condition
    - C) A synonym for natural join
    - D) A join that drops duplicates

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | A | RA states how to compute; declarative = calculus (Section 1) |
| 2 | C | Intersection is derived: r - (r - s); the six are sigma, pi, U, -, x, rho (Sections 1.3, 12) |
| 3 | B | Operators are closed on relations (Section 1.1) |
| 4 | B | Selection filters rows, keeps all columns (Section 3) |
| 5 | B | Projection erases columns and removes duplicates (Section 4) |
| 6 | A | Union compatibility: same arity + compatible domains (Section 5) |
| 7 | B | Definition of set difference (Section 6) |
| 8 | B | Product rows multiply: 3 x 4 = 12 (Section 7) |
| 9 | A | Rename with attribute list (Section 9) |
| 10 | A | Derived-operator identity (Section 12) |
| 11 | B | Division = "for all" queries (Section 13) |
| 12 | B | Result schema R - S; B columns vanish (Section 13) |
| 13 | B | Deck property on slide 41 (Section 13) |
| 14 | B | G1..Gn are grouping attributes, can be empty (Section 16.2) |
| 15 | B | "as sum_balance" style renaming (Section 16.3) |
| 16 | B | Natural join matches on all common attributes (Section 19) |
| 17 | B | Left outer join keeps left rows, null-pads the right side (Section 20) |
| 18 | D | Full outer join = both sides survive (Section 20) |
| 19 | A | Theta = comparison condition; shared columns stay separate (Section 21) |
| 20 | B | Cross join = Cartesian product, no condition (Section 22) |

---

### 28.2 Short-answer questions

**Q1. Define relational algebra and list its six basic operators.**

**Answer:** Relational algebra is a procedural query language used to retrieve and manipulate data from relational databases; it operates on relations, each operation returns a new relation, it is the mathematical foundation of SQL, and DBMSs use it for query processing and optimization. Six basic operators: select (sigma), project (pi), union (U), set difference (-), Cartesian product (x), rename (rho); operators take one or two relations as input and yield a relation as output.

---

**Q2. Distinguish selection and projection with one example each.**

**Answer:** Selection (sigma) is a unary operator that returns the **rows** of r satisfying predicate p: sigma_{amount > 1200}(loan) - all loan tuples with amount over 1200; schema unchanged. Projection (pi) returns only the **listed columns**, erasing the others and removing duplicate rows: pi_{loan_number}(sigma_{amount > 1200}(loan)) - just the loan numbers. So selection filters rows, projection filters columns (and de-duplicates).

---

**Q3. State the compatibility requirements for union and set difference, and define r - s.**

**Answer:** Both require (1) the same arity - the same number of attributes, and (2) compatible domains - corresponding columns hold the same type of values. Set difference r - s = {t | t is in r and t is not in s}; it is not commutative: with r = {(a,1),(a,2),(b,1)} and s = {(a,2),(b,3)}, r - s = {(a,1),(b,1)} while s - r = {(b,3)}.

---

**Q4. Define the natural join and express it through the basic operators.**

**Answer:** r JOIN s is a relation on schema R U S: pair each tr of r with each ts of s and, when they agree on **every attribute of R INTERSECT S**, emit a tuple with tr's values on r's attributes and ts's values on s's; shared attributes appear once. Through basic operators (deck example R = (A,B,C,D), S = (E,B,D)): r JOIN s = pi_{r.A, r.B, r.C, r.D, s.E}(sigma_{r.B = s.B AND r.D = s.D}(r x s)).

---

**Q5. Explain division with a small example.**

**Answer:** Division answers "for all" queries. With R = (A1..Am, B1..Bn) and S = (B1..Bn), r / s = {t | t is in pi_{R-S}(r) and for every u in s, t u is in r}; the result schema is R - S. Example: r(A,B) holds (a,1),(a,2),(a,3),(b,1),(c,1),(d,1),(d,2) and s(B) = {1,2}; then r / s = {a, d} - only a and d appear with both 1 and 2.

---

**Q6. What is an outer join, and how do the left, right, and full variants differ?**

**Answer:** An outer join extends the join to avoid loss of information: it computes the join, then adds non-matching tuples from the named side(s), padding with null (value unknown or nonexistent; comparisons with null are false by definition). Left outer join keeps every row of the left relation (loan LEFT JOIN borrower adds L-260 with null borrower). Right outer join keeps every row of the right relation (adds Hayes's L-155 with null loan attributes). Full outer join keeps both sides (adds both L-260 and L-155 rows).

---

**Q7. Write the aggregate-operation notation and explain grouping with the account example.**

**Answer:** Notation: G1, ..., Gn g F1(A1), ..., Fm(Am) (E), where E is any RA expression, G1..Gn are the grouping attributes (the list may be empty), each Fi is one of avg, min, max, sum, count, and each Ai is an attribute. Example: branch_name g sum(balance)(account) groups accounts by branch and sums balances: Perryridge 1300, Brighton 1500, Redwood 700. With an empty G-list, g sum(C)(R) returns one row for the whole relation. The result is unnamed, so rename it: branch_name g sum(balance) as sum_balance (account).

---

**Q8. How does the largest-balance query use rename and set difference?**

**Answer:** Strategy: find the balances that are NOT largest, then subtract them from all balances. pi_{balance}(account) - pi_{account.balance}(sigma_{account.balance < d.balance}(account x rho_d(account))). The rename rho_d gives account a second name so the product pairs every account with every other; the selection keeps balances beaten by some larger d.balance (the not-largest set); the difference leaves exactly the largest balance(es). It is the standard pattern for "extreme value without aggregates" questions.

---

### 28.3 Long-answer questions

**Q1. Explain the six basic operators of relational algebra with a worked example of each.**

**Answer:** Use Sections 3-9: one definition line + syntax + 4-row example per operator (sigma over R(A,B,C,D); pi with the duplicate-removal twist; U and - over the same r, s pair to show compatibility; x with the 2 x 4 = 8-row result and the size rule; rho with the self-comparison motivation). Close with "each operation returns a relation, so they compose" and the sigma_{A=C}(r x s) composition example (Section 8).

---

**Q2. Describe the structure of relations: basic structure, domains, schema, instance, and keys.**

**Answer:** Walk Section 2 in order: r as a subset of D1 x ... x Dn with the customer tuple example; atomic domains and null; schema vs instance with the customer table; unordered tuples; database = many relations with the repetition/null argument for splitting bank into account + depositor + customer; then the key table - superkey, candidate key (minimal), primary key (stable attribute), foreign key with the depositor example and the referential constraint.

---

**Q3. Give the formal definition of relational algebra expressions and explain composition and assignment.**

**Answer:** Section 11: basic expression = a database relation or a constant relation; closure rules (U, -, x, sigma, pi, rho over expressions). Then composition: sigma_{A=C}(r x s) evaluated inside-out with intermediate tables (Section 8). Then assignment (Section 14): temp <- expression into temporary relation variables, the division-as-program example, and why any assigned program rewrites to a single nested expression.

---

**Q4. Explain the division operation fully: definition, property, expression in basic operators, and a bank example.**

**Answer:** Section 13 + 15: the "for all" trigger; the R = (A..., B...) / S = (B...) setup; the formal definition with tuple concatenation; a small worked example (a, b, c, d and {1, 2}); the property "largest q with q x s inside r" as a relational comparison; the basic-operator expansion r / s = pi_{R-S}(r) - pi_{R-S}((pi_{R-S}(r) x s) - pi_{R-S,S}(r)) with the three-line explanation of why it works; finish with the Brooklyn query: pi_{customer_name, branch_name}(depositor JOIN account) / pi_{branch_name}(sigma_{branch_city = "Brooklyn"}(branch)), plus the Downtown-Uptown constant-relation variant.

---

**Q5. Explain aggregate functions, grouping and ungrouping, and the naming of results.**

**Answer:** Section 16: the five functions; the G-list g F-list (E) notation with the role of each part; the two deck examples - whole-relation g sum(C)(R) = 27 (empty grouping list) and branch_name g sum(balance)(account) = Perryridge 1300, Brighton 1500, Redwood 700 (grouped); grouping collapses each group to one row, ungrouping is the reverse reading; unnamed results and renaming inside the operation with "as".

---

**Q6. Explain all join types with the loan/borrower example.**

**Answer:** Section 17 list + Sections 18-20: inner join (matching rows only; benefits and limitations from the deck), then the loan/borrower tables: natural/inner join loses L-260 and L-155; left outer keeps L-260 with nulls; right outer keeps L-155 with nulls; full outer keeps both. State the null semantics (unknown or nonexistent; comparisons false). Mention the natural join's automatic common-attribute matching and its basic-operator expansion.

---

**Q7. Compare theta join, natural join, inner join, and cross join, and say when each is the right choice.**

**Answer:** Sections 18-22 + 24.2: theta join = general comparison condition (=, !=, >, <, >=, <=), equals sigma_theta(r x s), keeps both copies of shared columns; natural join = automatic match on all shared names, one copy, schema R U S; inner join = the equality-condition workhorse, matching rows only, information loss risk; cross join = unconditional product, every combination. Give the Grades/Cutoffs non-equi example for theta and the Employee/Department examples; end with the choice rules from Framework B.

---

**Q8. Reproduce and explain the deck's SQL join-type table, and connect each SQL form to its relational algebra reading.**

**Answer:** Section 23 table (all seven rows) plus one RA line each: INNER JOIN = sigma on the product with the ON condition; LEFT/RIGHT/FULL OUTER JOIN = inner join plus null-padded unmatched rows of the named side(s); THETA JOIN = sigma_theta(r x s); NATURAL JOIN = projection + selection over the product matching all shared attributes, no ON clause; CROSS JOIN = r x s verbatim. Add one sentence per row on what happens to unmatched rows - the deck's "returns" and "unmatched rows" columns.

---

## 29. Glossary

| Term | Meaning |
|---|---|
| Relational algebra | Procedural query language; operators on relations returning relations; SQL's foundation |
| Procedural / declarative | Says how to compute / says what is wanted; RA is procedural, the calculi declarative |
| Tuple relational calculus / domain relational calculus | The two declarative "pure" query languages beside RA |
| Relation | Set of n-tuples; subset of D1 x ... x Dn |
| Domain | Allowed values of an attribute; atomic if members are indivisible; contains null |
| Null | Member of every domain; unknown or nonexistent; comparisons with it are false by definition |
| Relation schema | R = (A1, ..., An) - the attribute list |
| Relation instance | Current tuple set of a relation, drawn as a table |
| Tuple / attribute | Row / column |
| Arity | Number of attributes of a relation |
| Union compatible | Same arity + compatible domains - required for U, -, INTERSECT |
| Superkey | Attribute set uniquely identifying tuples in every possible r(R) |
| Candidate key | Minimal superkey |
| Primary key | Chosen candidate key; stable attribute preferred |
| Foreign key | Attribute referencing another relation's primary key |
| Selection predicate | The formula p in sigma_p(r), built from comparisons with AND, OR, NOT |
| Cartesian product | r x s - all tuple pairs; rows multiply, attributes concatenate |
| Rename (rho) | Names an expression / gives a second name to a relation |
| Constant relation | Explicitly written tuple set used inside expressions |
| Intersection (derived) | r INTERSECT s = r - (r - s) |
| Division (r / s) | Tuples paired with every denominator tuple; result schema R - S; "for all" |
| Assignment | temp <- expression, into temporary relation variables |
| Aggregate function | avg, min, max, sum, count - many values in, one value out |
| Grouping attributes | The G-list in the aggregate operation; may be empty |
| Grouping / ungrouping | Collapse per group / read summaries back per group |
| Relational comparison | Comparing whole relations through set operations (division property; constant relations) |
| Join (bowtie) | Operator combining two relations on common attributes |
| Inner join | Matching rows only |
| Natural join | Automatic match on all shared attributes; schema R U S |
| Theta join | Join on a comparison condition; sigma_theta(r x s) |
| Outer join (left/right/full) | Join plus unmatched rows of the named side(s), null-padded |
| Cross join | Cartesian product; no condition |

---

## 30. Unit 2 checklist

- [ ] Define relational algebra (procedural, relations in, relation out, SQL's foundation, optimization role).
- [ ] Place RA among pure languages (tuple and domain relational calculus are declarative).
- [ ] Name the six basic operators with symbols: sigma, pi, U, -, x, rho.
- [ ] Explain relation basics: D1 x ... x Dn, atomic domains, null, schema vs instance, unordered tuples.
- [ ] Argue why a database splits into account, depositor, customer (repetition, nulls).
- [ ] Define superkey, candidate key, primary key, foreign key with the customer/depositor examples.
- [ ] Selection: syntax sigma_p(r), predicate forms, row filtering, worked 4-row example.
- [ ] Projection: column picking + duplicate removal; reproduce the pi_{A,C} example exactly.
- [ ] Union and difference: compatibility rules, definitions, the shared r/s example both ways.
- [ ] Cartesian product: size rule (rows multiply, attributes add), rename-if-names-clash rule.
- [ ] Compose operators: evaluate sigma_{A=C}(r x s) inside-out with intermediate tables.
- [ ] Rename: both forms rho_x(E) and rho_{x(A1,...,An)}(E); self-comparison motivation.
- [ ] Write the six banking schemas from memory.
- [ ] Reproduce the deck's queries: amount > 1200, Perryridge with and without accounts, largest balance.
- [ ] State the formal syntax: basic expressions, closure under the six operators, constant relations.
- [ ] Intersection: definition, compatibility, and the identity r - (r - s).
- [ ] Division: setup R = (A..., B...), S = (B...), definition with "for all", result schema R - S.
- [ ] Division property: largest q with q x s inside r; the basic-operator expansion; assignment version.
- [ ] Solve the bank "for all" queries: Downtown + Uptown (both ways), all Brooklyn branches.
- [ ] Aggregate notation G1,...,Gn g F1(A1),... (E); the 27-sum example and the branch_name grouping example; rename with "as".
- [ ] Say what grouping vs ungrouping means, and where relational comparison appears in the deck.
- [ ] Define every join type; reproduce the loan/borrower natural, left, right, and full outer tables from memory.
- [ ] Reproduce the slide-63 SQL join table (definition, condition, returns, unmatched rows, syntax).
- [ ] Fill both master comparison tables (Section 24) from memory.
- [ ] Practise Frameworks A-D on fresh English queries until each takes under five minutes.

---

**Next chapter when you are ready:** Unit 3 - Database Design (Normalization). Say "unit 3".
