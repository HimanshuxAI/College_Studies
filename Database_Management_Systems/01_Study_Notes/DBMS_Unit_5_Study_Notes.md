# Unit 5: Database Processing and Transaction

**Course:** 23CSE2022 - Database Management System  
**Unit:** V - Database Processing and Transaction (9 hours) | **CO5: Explain transaction processing and ACID properties, analyse schedules for serializability and recoverability, apply concurrency control and deadlock handling techniques, and describe log-based and shadow-paging recovery (derived - the deck has no CO slide, so this line is built from the Unit V syllabus slide)**  
**Prepared from:** `UNIT V  (1).pptx.pdf` (64 slides) - MIT School of Computing.

---

## 0. How to use these notes

1. Sections 1-2 are the **query-processing base** (parsing, optimization, code generation) - short-answer territory, and the deck closes with two full questions on these.
2. Sections 3-4 are the **transaction core** (concept, ACID, states, schedules) - the fund-transfer example is the unit's most quoted scenario.
3. Sections 5-12 are the **analysis and control block** (serializability, recoverability, concurrency problems, locking, 2PL, timestamps, deadlocks, recovery) - every trace-and-prove question lives here.
4. Section 13 is the **master comparison table** and Section 14 holds the **exam scenario frameworks** built from the deck's own closing questions (slide 64 lists 11 of them). There are no past papers for this course, so practise the frameworks against those deck questions - never invent paper questions.
5. Revise with Sections 15-16 and practise with Section 17.

---

## 1. Query processing

### 1.1 The three general steps

A query is processed in three general steps (draw this pipeline):

```text
SQL Query --> [ Parsing & Translation ] --> [ Query Optimization ] --> [ Query Execution ] --> Query Result
```

### 1.2 Parsing, translation, and evaluation

| Step | What happens |
|---|---|
| **Parsing and translation** | Translate the query into its internal form, then into **relational algebra**; the **parser checks syntax and verifies relations** |
| **Evaluation** | The **query-execution engine** takes a **query-evaluation plan**, executes it, and returns the answers to the query |

### 1.3 Equivalent expressions and evaluation plans

- A relational algebra expression may have **many equivalent expressions**. The deck's example swaps selection and projection over the instructor relation (sigma = selection S, pi = projection P, written in ASCII here):

```text
S[Salary<75000](P[Salary](Instructor))  ==  P[Salary](S[Salary<75000](Instructor))
```

- Each relational algebra operation can be evaluated using **one of several different algorithms**, so an expression can be evaluated in many ways.
- An **evaluation plan** is an annotated expression specifying the detailed evaluation strategy.
- Concrete choice from the deck: **use an index on salary** to find instructors with salary < 75000, or **perform a complete relation scan** and discard instructors with salary >= 75000.

### 1.4 Code generator and runtime execution

- Once the optimizer has fixed the execution plan (the specific ordering of **access routines**), the **query code generator** writes out the actual access routines to be executed.
- In an **interactive session**, the query code is **interpreted** and passed directly to the runtime database processor.
- Alternatively, the access routines are **compiled and stored** for later execution.
- The **runtime database processor** executes the access routines against the database; the **results - and any runtime errors - are returned** to the application that issued the query.

---

## 2. Query optimization (planning the execution strategy)

### 2.1 What optimization is

- Amongst all **equivalent evaluation plans**, choose the one with the **lowest cost**. Cost is estimated from **statistical information in the database catalog**: number of tuples in each relation, size of tuples, and so on.
- Each operation in the query (SELECT, JOIN, and so on) can be implemented by one or more **access routines**. An access routine that uses an **index** to retrieve some rows is more efficient than one that performs a **full table scan**.
- The optimizer's goal is a **reasonably efficient strategy** for executing the query - "not quite what the name implies" - using the access routines.
- Alternative ways of evaluating a given query: **equivalent expressions** and **different algorithms for each operation**. An evaluation plan defines exactly what algorithm is used for each operation and how the execution of the operations is coordinated.

### 2.2 Cost-based optimization

| Step | Action |
|---|---|
| 1 | Generate **logically equivalent expressions** using equivalence rules |
| 2 | **Annotate** the resultant expressions to get alternative query plans |
| 3 | Choose the **cheapest plan** based on estimated cost |

The overall cost is systematically reduced by estimating the costs of several different execution plans - and the **cost difference between plans can be enormous** (seconds vs days in some cases). Plan-cost estimation uses:

- **Statistical information about relations** - number of tuples, number of distinct values for an attribute.
- **Statistics estimation for intermediate results** - to compute the cost of complex expressions.
- **Cost formulae for algorithms**, computed using the statistics.

### 2.3 Heuristic optimization

Uses **predefined rules** to transform a query into a more efficient execution plan **without calculating the cost of every possible plan**:

| Rule | Effect |
|---|---|
| Perform **selection early** | Reduces the number of tuples |
| Perform **projection early** | Reduces the number of attributes |
| Execute **restrictive selection and join first** | Minimizes intermediate results |
| **Combine with cost-based optimization** | What most modern DBMS do |

### 2.4 Heuristic vs cost-based

| Aspect | Heuristic | Cost-based |
|---|---|---|
| How it picks a plan | Fixed transformation rules | Estimates and compares plan costs |
| Cost computation | None | Catalog statistics + cost formulae |
| Speed | Fast | Slower but better informed |
| Result quality | Good first cut | Cheapest plan found among alternatives |
| Usage | Usually combined with cost-based | Most modern DBMS combine both |

---

## 3. Transactions: concept and ACID

### 3.1 The transaction concept

A **transaction** is a **unit of program execution that accesses and possibly updates various data items**. The deck's running example transfers $50 from account A to account B:

```text
1. read(A)
2. A := A - 50
3. write(A)
4. read(B)
5. B := B + 50
6. write(B)
```

Two main issues drive the whole unit:

1. **Failures of various kinds**, such as hardware failures and system crashes.
2. **Concurrent execution of multiple transactions**.

### 3.2 The four requirements in the fund-transfer example

| Requirement | The deck's reasoning |
|---|---|
| **Atomicity** | If the transaction fails after step 3 and before step 6, money is "lost" and the database is left inconsistent; failure may be software or hardware; the system must ensure that **updates of a partially executed transaction are not reflected** in the database |
| **Durability** | Once the user has been notified that the transaction completed, the updates **must persist even if there are software or hardware failures** |
| **Consistency** | The **sum A + B is unchanged** by the transaction; consistency requirements include **explicit** integrity constraints (primary keys, foreign keys) and **implicit** ones (sum of balances of all accounts minus sum of loan amounts must equal cash-in-hand); the database **may be temporarily inconsistent during execution** but must be consistent on successful completion; **erroneous transaction logic** can lead to inconsistency |
| **Isolation** | If between steps 3 and 6 another transaction T2 accesses the partially updated database, it sees an inconsistent state (A + B will be less than it should be); isolation is trivial if transactions run **serially**, but concurrent execution has significant benefits |

The interleaving that isolation must prevent:

```text
T1                                        T2
1. read(A)
2. A := A - 50
3. write(A)
                                          read(A), read(B), print(A + B)
4. read(B)                                   <-- sees A + B too small
5. B := B + 50
6. write(B)
```

### 3.3 ACID properties (memorize the table)

| Property | Slogan | Meaning |
|---|---|---|
| **Atomicity** | All or nothing | Transaction completes fully or is rolled back; no partial updates are saved |
| **Consistency** | Maintains database integrity | Database remains in a valid state; all integrity constraints are preserved |
| **Isolation** | Independent execution | Concurrent transactions do not interfere; intermediate results remain hidden |
| **Durability** | Permanent changes | Committed changes are permanently stored; data survives system or power failures |

### 3.4 Transaction states

| State | When the transaction is in it |
|---|---|
| **Active** | The initial state; the transaction stays here while it is executing |
| **Partially committed** | After the final statement has been executed |
| **Failed** | After the discovery that normal execution can no longer proceed |
| **Aborted** | After the transaction has been rolled back and the database restored to its pre-transaction state; two options then (standard textbook pair): **restart** the transaction (safe when the failure was external) or **kill** it (when the transaction itself produced bad data) |
| **Committed** | After successful completion |

```text
             ACTIVE
                |
                v
     PARTIALLY COMMITTED
        |           |
     Success     Failure
        |           |
        v           v
    COMMITTED     FAILED
                      |
                      v
                  ABORTED   --> restart or kill
```

---

## 4. Concurrent executions and schedules

### 4.1 Why allow concurrency

- **Increased processor and disk utilization -> better transaction throughput**: one transaction can use the CPU while another reads from or writes to the disk.
- **Reduced average response time** for transactions: short transactions need not wait behind long ones.
- **Concurrency control schemes** are the mechanisms that achieve isolation - they control the interaction among concurrent transactions so they cannot destroy the consistency of the database.

### 4.2 What a schedule is

A **schedule** is a sequence of instructions specifying the **chronological order** in which instructions of concurrent transactions execute. Three rules:

1. A schedule for a set of transactions must consist of **all instructions** of those transactions.
2. It must **preserve the order in which instructions appear in each individual transaction**.
3. A transaction that successfully completes has a **commit** instruction as its last statement (assumed by default); a transaction that fails has an **abort** instruction as its last statement.

### 4.3 The deck's running example

```text
T1: transfers $50 from A to B
    read(A); A := A - 50; write(A); read(B); B := B + 50; write(B)
T2: transfers 10% of the balance from A to B
    read(A); temp := A * 0.1; A := A - temp; write(A); read(B); B := B + temp; write(B)
Start values: A = 100, B = 10  (the sum A + B = 110 must survive)
```

**Schedule 1 - serial, T1 followed by T2:**

```text
T1                                  T2
read(A);   A = 100
A := A - 50;  A = 50
write(A);  A = 50
read(B);   B = 10
B := B + 50;  B = 60
write(B);  B = 60
                                    read(A);  A = 50
                                    temp := A * 0.1;  temp = 5
                                    A := A - temp;  A = 45
                                    write(A); A = 45
                                    read(B);  B = 60
                                    B := B + temp;  B = 65
                                    write(B); B = 65

Final: A = 45, B = 65, A + B = 110 (preserved)
```

**Schedule 2 - serial, T2 followed by T1:** the same two transactions in the other serial order (T2 first moves 10: A = 90, B = 20; then T1: A = 40, B = 70). A + B = 110 again - **in Schedules 1 and 2 the sum A + B is preserved** (the final values differ, so the two serial schedules are both correct but not equivalent to each other).

**Schedule 3 - not serial, but equivalent to Schedule 1:**

```text
T1                                  T2
read(A);   A = 100
A := A - 50;  A = 50
write(A);  A = 50
                                    read(A);  A = 50
                                    temp := 5;  A = 45
                                    write(A); A = 45
read(B);   B = 10
B := B + 50;  B = 60
write(B);  B = 60
                                    read(B);  B = 60
                                    B := B + temp;  B = 65
                                    write(B); B = 65

Final: A = 45, B = 65 -> identical to Schedule 1; A + B = 110 preserved
```

**Schedule 4 - a concurrent schedule that does NOT preserve A + B:**

```text
T1                                  T2
read(A);   A = 100
A := A - 50;  A = 50
write(A);  A = 50
                                    read(A);  A = 50
                                    temp := 5;  A = 45
                                    write(A); A = 45
                                    read(B);  B = 10    <-- stale value
read(B);   B = 10
B := B + 50;  B = 60
write(B);  B = 60
                                    B := B + temp;  B = 15
                                    write(B); B = 15    <-- overwrites T1's write

Final: A = 45, B = 15, A + B = 60  (T1's $50 update is lost)
```

Schedules 1 and 2 preserve the sum; Schedule 3 shows a correct interleaving; Schedule 4 is the cautionary tale - a stale read plus a lost update breaks consistency.

---

## 5. Serializability: conflict and view

### 5.1 Why serializability matters

- **Serializability** is the concept that helps us check which schedules are acceptable: a **serializable schedule always leaves the database in a consistent state**.
- A **serial schedule is always serializable**, because a transaction starts only when the other transaction has finished execution.
- A **non-serial schedule may leave the database inconsistent**, so non-serial schedules must be checked for serializability.
- Two types (deck list): **1. Conflict serializability** - the schedule can be converted into a serial schedule after swapping its non-conflicting operations; **2. View serializability** - checked against the view-equivalence conditions of Section 5.5.
- For 3 transactions the deck lists all **6 serial orders** (T1->T2->T3, T1->T3->T2, T2->T1->T3, T2->T3->T1, T3->T1->T2, T3->T2->T1): in general there are **n! serial schedules** to compare against.

### 5.2 Conflicting instructions

Instructions li (of Ti) and lj (of Tj) **conflict if and only if** there is some item **Q accessed by both** and **at least one of the two instructions wrote Q**:

| Pair (in schedule order) | Conflict? |
|---|---|
| read(Q), read(Q) | No |
| read(Q), write(Q) | Yes |
| write(Q), read(Q) | Yes |
| write(Q), write(Q) | Yes |

- Intuitively, a conflict **forces a (logical) temporal order** between the two instructions.
- If li and lj are **consecutive** in a schedule and **do not conflict**, their results remain the same even if they are **interchanged** - this is the swap tool that tests conflict serializability.

### 5.3 Conflict serializability

**Definition (deck):** a schedule is **conflict serializable** if it can be transformed into a serial schedule by a series of **swaps of non-conflicting operations**.

**Worked example - Schedule 3 to Schedule 6 (serial T2 follows T1).** T1's B-instructions and T2's A-instructions touch different items, so they never conflict; swap the middle blocks:

```text
Schedule 3:                       Swaps of non-conflicting pairs:
r1(A) w1(A)                       r1(A) w1(A)
r2(A) w2(A)          ==>          r1(B) w1(B)
r1(B) w1(B)                       r2(A) w2(A)
r2(B) w2(B)                       r2(B) w2(B)

                                  = Schedule 6: serial order T1 then T2
```

Every swapped pair either belongs to the same transaction or touches different items, so Schedule 3 is **conflict serializable**.

**Counterexample (deck slide 33).** T3 and T4 both use item Q; this schedule cannot be swapped into either serial order:

```text
T3                T4
read(Q)
                  read(Q)
write(Q)
                  write(Q)
```

- T3's write(Q) cannot move before T4's read(Q) (write-read conflict on Q), so serial schedule < T3, T4 > is unreachable.
- T4's write(Q) cannot move before T3's write(Q) (write-write conflict on Q), so serial schedule < T4, T3 > is unreachable.
- Therefore the schedule is **not conflict serializable**.

### 5.4 Precedence graphs (the deck's question 4 asks for this method)

A **precedence (serialization) graph** for a schedule S has one **node per transaction**; draw an **edge Ti -> Tj** whenever some operation of Ti **precedes and conflicts** with an operation of Tj. S is **conflict serializable if and only if the graph is acyclic**, and any **topological order** of the nodes is an equivalent serial order.

```text
Schedule 3 interleaving:                       T3/T4 counterexample:
r1(A) w1(A) r2(A) w2(A) r1(B) w1(B) r2(B)      r3(Q) r4(Q) w3(Q) w4(Q)

Conflicts found:                               Conflicts found:
  w1(A) before r2(A) -> edge T1 -> T2            r3(Q) before w4(Q) -> edge T3 -> T4
  w1(A) before w2(A) -> edge T1 -> T2            r4(Q) before w3(Q) -> edge T4 -> T3
  w1(B) before r2(B) -> edge T1 -> T2            w3(Q) before w4(Q) -> edge T3 -> T4
  w1(B) before w2(B) -> edge T1 -> T2

Graph: T1 --> T2        ACYCLIC                 T3 <--> T4 (edges both ways)
=> conflict serializable;                       CYCLE
   equivalent serial order T1, T2       => NOT conflict serializable
```

### 5.5 View serializability

Let S and S' be two schedules with the same set of transactions. S and S' are **view equivalent** if, for each data item Q, three conditions hold:

1. **Initial read:** if in S transaction Ti reads the **initial value** of Q, then in S' Ti must also read the initial value of Q.
2. **Same source read:** if in S Ti reads a value of Q **produced by Tj**, then in S' Ti must read the value produced by the **same write(Q) of Tj**.
3. **Final write:** the transaction that performs the **final write(Q)** in S must also perform the final write(Q) in S'.

View equivalence is based purely on reads and writes. The deck's check recipe: (1) who reads the initial value of the item, (2) who writes the final value, (3) check each **W -> R** pair.

Two standard facts worth quoting: every conflict-serializable schedule is also view serializable; the reverse can fail when a schedule contains a **blind write** (a write to an item the transaction never read) - so view serializability is a weaker (larger) condition than conflict serializability.

---

## 6. Recoverability of schedules

### 6.1 Recoverable schedules

**Definition (deck):** schedules in which **transactions commit only after all transactions whose changes they read commit**. Formally: if transaction Tj reads a value updated or written by Ti, then the **commit of Tj must occur after the commit of Ti**. The deck splits recoverable schedules into three types:

1. **Cascading schedule** (permits cascading rollback)
2. **Cascadeless schedule**
3. **Strict schedule**

### 6.2 Cascading rollbacks (cascaded aborts)

- **Cascading rollback:** a failure in one transaction leads to the **rolling back or aborting of other dependent transactions** - a single transaction failure leads to a **series of transaction rollbacks**.
- The deck's T10/T11/T12 picture (none of the transactions has committed yet, so the schedule is still recoverable):

```text
T10                     T11                        T12
read(A); A := A - 100
write(A)
                        read(A)   <- depends on T10
                        write(B)
                                                   read(B)  <- depends on T11
                                                   write(C)

[none has committed yet -> the schedule is recoverable]
T10 fails  =>  T11 must also be rolled back  =>  T12 must also be rolled back
```

- Cascading rollback **can lead to the undoing of a significant amount of work**.

### 6.3 Cascadeless schedules

- **Cascadeless schedules:** transactions **read values only after all transactions whose changes they are going to read have committed**. Cascading rollbacks **cannot occur**.
- Condition: for each pair of transactions Ti and Tj such that Tj reads a data item previously written by Ti, the **commit operation of Ti appears before the read operation of Tj**.
- **Every cascadeless schedule is also recoverable**; it is desirable to restrict schedules to cascadeless ones.
- Strategy: **disallow a transaction from reading uncommitted changes** from another transaction in the same schedule.

```text
T1                    T2
R(A)
W(A)
                      W(A)     <-- T2's own write may precede T1's commit
Commit
                      R(A)     <-- T2 reads only AFTER T1 commits
                      Commit

This schedule is cascadeless: the updated value of A is read by T2 only
after the updating transaction (T1) commits.
```

- Note this schedule is **not strict**: T2 overwrote A before T1 committed - strict scheduling would block that overwrite too.

### 6.4 Strict schedules

- A schedule is **strict** if a **value written by a transaction cannot be read or overwritten** by other transactions **until the transaction either commits or aborts**.
- Equivalently (deck): the schedule contains **no read or write of an item before the writer's commit** - no read-write or write-write conflict arises before commit, hence "strict".

### 6.5 Non-recoverable schedules

```text
T1                    T2
R(A)
W(A)
                      R(A)     <-- reads the value written by T1 (uncommitted)
                      Commit   <-- T2 commits first
Abort                 (T1 aborts)
```

- T2 read the value of A written by T1, and **committed**; T1 later **aborted**, so the value T2 read is wrong and never formed part of the stable database.
- Since T2 has already committed, it cannot be undone: the schedule is **non-recoverable**. Staying recoverable requires commit order to respect read-from order.

---

## 7. Concurrency control: need and problems

### 7.1 What concurrency control is

- **Concurrency control** is the procedure in a DBMS for **managing simultaneous operations without conflicting with each other**. Multiple transactions can execute simultaneously, and this may affect the transaction result - so the **order of execution** must be maintained.

### 7.2 The three problems (memorize all three)

| Problem | The deck's description |
|---|---|
| **Lost update** | Two transactions access the same database items in a way that makes the value of some item incorrect; if T1 and T2 both read a record and then update it, the effect of the **first update is overwritten by the second** |
| **Dirty read** | One transaction updates an item and then **fails**; the updated item is accessed by another transaction **before it is changed back** to the original value - T2 ends up with values that never formed part of the stable database |
| **Unrepeatable read (inconsistent retrieval)** | T1 reads a record and then does other processing while T2 **updates** the record; when T1 reads again, the new value is inconsistent with the previous one - typical when a transaction computes a **summary function** while others update the data |

Schedule 4 in Section 4.3 is a lost update in action; the non-recoverable schedule in Section 6.5 is a dirty read in action.

### 7.3 The protocol families (deck list)

| # | Protocol family | Idea |
|---|---|---|
| 1 | **Lock-based protocols** | Transactions must acquire locks before touching data |
| 2 | **Two-phase (2PL)** | Locking in a growing phase followed by a shrinking phase |
| 3 | **Timestamp-based protocols** | Order conflicting operations by transaction timestamps |
| 4 | **Validation-based protocols** | Execute freely, validate at commit time (optimistic) |

Different concurrency-control protocols offer **different trade-offs between the amount of concurrency they allow and the amount of overhead they impose**.

---

## 8. Lock-based protocols

### 8.1 Locks and lock modes

- A **lock** is a mechanism to control **concurrent access to a data item**. Under this protocol a transaction **cannot read or write data until it acquires an appropriate lock** on it.
- All lock requests are made to the **concurrency-control manager**; the transaction can proceed **only after the request is granted**.

| Mode | Requested by | Allows the holder |
|---|---|---|
| **Exclusive (X)** | lock-X instruction | Both read and write of the item |
| **Shared (S)** | lock-S instruction | Read only |

### 8.2 Lock compatibility matrix

| Held \ Requested | S | X |
|---|---|---|
| **S** | Yes | No |
| **X** | No | No |

- A transaction may be granted a lock on an item only if the requested lock is **compatible with locks already held on the item by other transactions**.
- **Any number** of transactions can hold shared locks on an item; but if **any** transaction holds an exclusive lock on the item, **no other transaction may hold any lock** on it.

### 8.3 Shared vs exclusive in words

- **Shared (S) lock - the read-only lock:** the data item can be shared between transactions because holders never update it. Example: two transactions reading a person's account balance both get S locks; if another transaction wants to **update** that balance, the shared lock prevents it until the reading process is over.
- **Exclusive (X) lock:** the item can be both read and written by the holder; multiple transactions must not modify the same data simultaneously. Example: a transaction updating the account balance gets an X lock, which then prevents any other transaction from reading or writing it.

### 8.4 A transaction performing locking (deck example)

```text
T2: lock-S(A);
    read(A);
    unlock(A);
    lock-S(B);
    read(B);
    unlock(B);
    display(A + B)
```

Note the risk in this simple example: releasing a lock as soon as one read finishes is exactly the behaviour two-phase locking will discipline in Section 9.

---

## 9. Two-phase locking (2PL)

### 9.1 Basic two-phase locking

**Two-phase locking** is a protocol that **ensures conflict-serializable schedules**. Each transaction makes its lock and unlock requests in two steps:

| Phase | Rule |
|---|---|
| **Phase 1: Growing** | The transaction **may obtain locks but may not release any** |
| **Phase 2: Shrinking** | The transaction **may release locks but may not obtain any new lock** |

- The protocol **assures serializability**: the transactions can be serialized **in the order of their lock points** - the point where a transaction acquired its **final** lock.

```text
# locks held
 ^
 |        /\   <-- lock point (final lock acquired)
 |       /  \
 |      /    \
 |     /      \
 |    /        \
 +---+----------+------> time
   growing    shrinking
 (acquire)   (release)
```

### 9.2 Strict and rigorous two-phase locking

- Two-phase locking **does not ensure freedom from deadlocks**, and extensions are needed to ensure **recoverability and freedom from cascading rollback**:

| Variant | Rule | Guarantees |
|---|---|---|
| **Strict 2PL** | A transaction must hold **all its exclusive locks** till it commits or aborts | Recoverability; avoids cascading rollbacks |
| **Rigorous 2PL** | A transaction must hold **all locks** (shared and exclusive) till commit/abort | Transactions can be serialized in the **order in which they commit** |

- **Most databases implement rigorous two-phase locking but refer to it as simply two-phase locking.**

### 9.3 Is 2PL necessary for serializability?

- Two-phase locking is **not a necessary condition for serializability**: there are **conflict-serializable schedules that cannot be obtained** if the two-phase locking protocol is used.
- In the **absence of extra information** (such as an ordering of access to data items), 2PL is necessary in this sense: given a transaction Ti that does **not** follow two-phase locking, we can find a transaction Tj that **does** use 2PL, and a schedule for Ti and Tj that is **not conflict serializable**.

---

## 10. Timestamp and validation-based protocols

### 10.1 Timestamp-ordering (TSO) protocol

- The timestamp-based algorithm uses a **timestamp to serialize the execution** of concurrent transactions: **every conflicting read and write operation is executed in timestamp order**.
- The protocol uses the **system time or a logical counter** as the timestamp; the **older transaction is always given priority**.
- The system maintains, for each data item Q, two timestamp values:
  - **W-timestamp(Q):** the largest timestamp of any transaction that executed **write(Q)** successfully.
  - **R-timestamp(Q):** the largest timestamp of any transaction that executed **read(Q)** successfully.
- The protocol imposes rules on read and write operations so that **any conflicting operations execute in timestamp order**; **out-of-order operations cause the transaction to roll back**.

The standard rule set the exam expects (a compact completion of the deck's "imposes rules" line):

| Operation | Check | Outcome |
|---|---|---|
| Ti reads Q | TS(Ti) < W-ts(Q) | Roll back Ti (a younger transaction already overwrote Q) |
| Ti reads Q | TS(Ti) >= W-ts(Q) | Grant; set R-ts(Q) = max(R-ts(Q), TS(Ti)) |
| Ti writes Q | TS(Ti) < R-ts(Q) or TS(Ti) < W-ts(Q) | Roll back Ti (younger transactions already read or wrote Q) |
| Ti writes Q | otherwise | Grant; set W-ts(Q) = TS(Ti) |

### 10.2 Validation-based (optimistic) protocol

- This protocol is used for **avoiding concurrency in transactions**: **validation is performed at commit time** to detect any out-of-serialization-order reads and writes.
- Also called **optimistic concurrency control**, since a transaction **executes fully in the hope that all will go well during validation**.
- The three phases:

| Phase | What happens |
|---|---|
| 1. **Read and execution** | Transaction Ti reads the various data items it needs and executes; Ti **writes only to temporary local variables** |
| 2. **Validation** | Ti performs a **"validation test"** to determine if its local variables can be written to the database without violating serializability |
| 3. **Write** | If Ti is validated, the updates are **applied to the database**; otherwise Ti is **rolled back** |

### 10.3 Concurrency control vs serializability tests

- Concurrency-control protocols allow concurrent schedules but **ensure the schedules are conflict/view serializable, recoverable, and cascadeless**.
- Protocols generally **do not examine the precedence graph** as it is being created; instead a protocol **imposes a discipline that avoids non-serializable schedules**.
- Different protocols trade off **concurrency allowed vs overhead incurred**.
- **Tests for serializability help us understand why a concurrency-control protocol is correct.**

---

## 11. Deadlocks: prevention, detection, recovery

### 11.1 What a deadlock is

- A system is **deadlocked** if there is a set of transactions such that **every transaction in the set is waiting for another transaction in the set**.
- A **deadlock** is an unwanted situation in which **two or more transactions wait indefinitely** for one another to give up locks.
- The deck's example: transaction T1 holds locks on some rows in the **Students** table and needs to update rows in the **Grades** table; simultaneously T2 holds locks on those very Grades rows but needs to update the Students rows held by T1. T1 waits for T2, T2 waits for T1 - forever.

### 11.2 Deadlock prevention

**Deadlock prevention protocols ensure that the system will never enter a deadlock state.** Two structural strategies:

| Strategy | How it works |
|---|---|
| **Pre-declaration** | Require each transaction to **lock all its data items before it begins** execution |
| **Partial ordering (graph-based protocol)** | Impose a **partial ordering of all data items**; a transaction may lock data items **only in the order specified** by the partial order |

**Timestamp-based prevention schemes** (older = smaller timestamp):

| Scheme | Type | Rule |
|---|---|---|
| **Wait-die** | Non-preemptive | An **older transaction may wait** for a younger one to release the data item; **younger transactions never wait** - they are **rolled back (die)** instead; a transaction may **die several times** before acquiring a lock |
| **Wound-wait** | Preemptive | An **older transaction wounds (forces rollback of) a younger** transaction instead of waiting for it; **younger transactions may wait** for older ones; **fewer rollbacks** than wait-die |

- In **both** schemes, a rolled-back transaction is **restarted with its original timestamp**. This ensures older transactions have precedence over newer ones, so **starvation is avoided**.

**Timeout-based schemes:**

- A transaction **waits for a lock only for a specified amount of time**; after that, the wait times out and the transaction is rolled back - deadlocks get resolved by timeout if they occur.
- Simple to implement, but may **roll back transactions unnecessarily** in the absence of deadlock; it is **difficult to determine a good timeout interval**; **starvation is also possible**.

### 11.3 Deadlock detection

- When a transaction waits **indefinitely** to obtain a lock, the DBMS should **detect whether the transaction is involved in a deadlock**.
- The **lock manager maintains a wait-for graph**:
  - **Vertices:** transactions.
  - **Edge Ti -> Tj:** Ti is **waiting for a lock held by Tj in a conflicting mode**.
- **The system is in a deadlock state if and only if the wait-for graph has a cycle.** The system must **invoke a deadlock-detection algorithm periodically** to look for cycles.

```text
No cycle (safe):   T1 -> T2          Cycle (deadlock):   T1 -> T2
                        |                                 ^    |
                        v                                 |    v
                        T3                                T3 --+
```

### 11.4 Deadlock recovery

- Deadlock recovery is generally used when **deadlocks are rare** and the **cost of recovery is low**.

| Method | Detail |
|---|---|
| **Termination of processes** | Some **victim** process is chosen for termination from the cycle of deadlocked processes; it is terminated (requiring a later restart), and **all its resources are released** so they can be reassigned to the other deadlocked processes |
| **Total rollback** | **Abort** the transaction and then **restart** it |
| **Partial rollback** | Roll back the victim **only as far as necessary** to release the locks that another transaction in the cycle is waiting for |

- To roll a victim back partially, there must have been a **previous checkpoint** at which the victim's state was saved to stable storage, plus assurance that the rolled-back process is **not holding any resource** the other deadlocked processes need.
- **Starvation** happens if the **same transaction is always chosen as the victim** - include the **number of rollbacks in the cost factor** when choosing victims to avoid starvation.

---

## 12. Recovery: log-based and shadow paging

### 12.1 Recovery and atomicity

- To ensure **atomicity despite failures**, first **output information describing the modifications to stable storage without modifying the database itself**.
- The **log** is a **sequence of records**, each recording one operation performed on the database; the log of each transaction is maintained in **stable storage** so that any failure can be recovered from it.

### 12.2 Log records (deck format)

| Log record | Written when |
|---|---|
| `<Ti start>` | Transaction Ti **starts** (it registers itself) |
| `<Ti, X, V1, V2>` | **Before** Ti executes write(X); **V1 = old value** of X, **V2 = new value** to be written |
| `<Ti commit>` | Ti finishes its **last statement** |

Two approaches use the log (deck list): **immediate database modification** and **deferred database modification**.

| Approach | Standard behaviour |
|---|---|
| **Deferred modification** | Transactions execute in primary memory or a shadow copy; the database is updated **only after commit**, so a crash before commit needs **no undo** (just ignore the unfinished transaction), and a committed transaction is **redone** from the log |
| **Immediate modification** | Writes may reach the database **while the transaction is still active**; after a crash, **undo** uncommitted transactions using old values (V1) and **redo** committed ones using new values (V2) |
| **Write-ahead logging (WAL)** | The log record must reach **stable storage before** the data item is written - the ordering rule that makes undo and redo possible |

(The deck names the two approaches and asks about WAL, undo, and redo in its closing questions; the table completes them with the standard textbook behaviour.)

### 12.3 Checkpoints

- A **checkpoint** forces log contents (and modified data) to stable storage at a known instant, so recovery after a crash scans only from the latest checkpoint instead of the whole log.
- In this deck, checkpoints appear inside deadlock recovery: a **partial rollback needs a prior checkpoint** that saved the victim's state (Section 11.4).

### 12.4 Shadow copy and shadow paging

- This is the method where all the transactions are executed **in primary memory or in the shadow copy of the database**.
- Once all the transactions have **completely executed**, the database is updated from the copy.
- If there is **any failure in the middle of a transaction, it is not reflected** in the database - the database is updated only after all the transactions complete.

### 12.5 Log-based vs shadow paging (the deck's comparison question)

| Aspect | Log-based recovery | Shadow paging / shadow copy |
|---|---|---|
| What is recorded | Every update logged with old and new values on stable storage | A shadow copy of the database (or pages) kept aside |
| When writes land | Immediate: in place during execution; Deferred: after commit | Database updated only after the transactions complete |
| Crash action | **Undo** uncommitted work (old values) and **redo** committed work (new values) | Discard the shadow copy; the original database is untouched |
| Run-time cost | A log write for every update | Copy a page on first change |
| Recovery cost | Replay the log from the last checkpoint | Swap in the copy - quick |
| Best fit | Frequent updates, concurrent transactions | Simple, low-concurrency workloads |

---

## 13. Master comparison table (the exam gold)

| Concept pair | A side | B side | The one-line exam distinction |
|---|---|---|---|
| Serial vs concurrent schedule | One transaction runs to completion before the next starts | Instructions interleave chronologically | Serial is always consistent but slow; concurrent is fast but must be proved serializable |
| Conflict vs view serializability | Swap-based test on conflicting operations | Test on initial reads, read sources, final writes | Conflict serializable implies view serializable; view also admits blind-write schedules |
| Precedence graph test | Acyclic graph = conflict serializable | Cycle = not conflict serializable | A topological order of an acyclic graph gives the equivalent serial schedule |
| Recoverable vs non-recoverable | Readers commit after the writers they read from | A reader commits before its writer, which then aborts | Non-recoverable = an unundoable dirty read (T2 committed on T1's aborted value) |
| Cascading vs cascadeless vs strict | Failure rolls back a chain of dependents | Readers wait for the writer's commit (cascadeless); readers AND overwriters wait (strict) | Strict is stronger than cascadeless, which is stronger than plain recoverable |
| Lost update vs dirty read vs unrepeatable read | Second update clobbers the first | Read of an uncommitted value that is rolled back | Unrepeatable read: two reads of one item return different committed values |
| Shared (S) vs exclusive (X) lock | Read only, any number of holders | Read + write, single holder | S-S is the only compatible pair |
| Basic vs strict vs rigorous 2PL | Two phases; first release ends growth | Hold X locks to commit (strict); hold ALL locks to commit (rigorous) | Basic serializes by lock points; rigorous serializes by commit order |
| Wait-die vs wound-wait | Old waits, young dies | Old wounds (rolls back) the young, young waits | Both restart with the original timestamp; wound-wait causes fewer rollbacks |
| Prevention vs detection vs timeout | Never enter deadlock | Hunt cycles in the wait-for graph | Timeout rolls back on a clock whether or not a deadlock exists |
| Deferred vs immediate modification | Database updated only after commit | Database updated during execution | Deferred needs redo only; immediate needs undo and redo |
| Log-based vs shadow paging | Log records old/new values per update | Shadow copy swapped in on success | Log handles concurrency; shadow paging is simple but copy-heavy |
| Cost-based vs heuristic optimization | Estimates and compares plan costs | Applies fixed rewrite rules | Real optimizers combine: heuristics prune, costs decide |
| TSO vs validation (optimistic) | Checks timestamps on every operation | Executes freely, validates at commit | TSO aborts early on order violations; optimistic aborts late at validation |

---

## 14. Exam scenario frameworks (from the deck's own question list)

The deck closes with 11 questions (slide 64): query-processing steps, ACID, serial vs concurrent schedules, serializability via precedence graph, cascaded aborts, recoverable vs non-recoverable schedules, concurrency control + locking protocol, deadlocks, shadow paging vs log-based recovery, WAL + redo/undo, and cost-based optimization. The frameworks below answer those shapes.

### Framework A - "Explain ACID with a transaction scenario" (deck Q2)

```text
1. Define transaction in one line (a unit of program execution that accesses
   and possibly updates various data items).
2. Present the fund-transfer program (read(A) ... write(B)) in a code block.
3. Walk each property through the example:
   Atomicity   - failure after write(A) but before write(B) would "lose" the
                 $50 -> partial updates must never be reflected.
   Consistency - sum A + B unchanged; plus explicit (PK/FK) and implicit
                 (balances - loans = cash-in-hand) constraints.
   Isolation   - T2 reading between steps 3 and 6 would see A + B too small;
                 show the 3-line interleaving.
   Durability  - once the user is told the transfer happened, the change
                 survives later software or hardware failures.
4. Close: the DBMS enforces atomicity/durability through recovery and
   isolation/consistency through concurrency control.
```

### Framework B - "Trace a schedule and check conflict serializability" (deck Q4)

```text
1. Write the schedule as a table (T1 column, T2 column, time flowing down).
2. List every conflict pair (same item Q, at least one write; read-read is
   NOT a conflict) with the order in which they occur.
3. EITHER swap non-conflicting neighbouring operations until the schedule is
   serial (show each swap), OR draw the precedence graph:
     - one node per transaction,
     - edge Ti -> Tj when Ti's conflicting operation comes first.
4. Acyclic graph -> conflict serializable; quote a topological order as the
   equivalent serial schedule. Cycle -> not conflict serializable; point at
   the two edges that contradict each other.
5. If the question adds view serializability: compare initial readers, read
   sources, and final writer against the serial candidate schedule.
```

### Framework C - "Explain locking and 2PL, and handle deadlocks" (deck Q7 + Q8)

```text
1. Define a lock; give S vs X modes with the compatibility matrix (S-S yes,
   every other pair no).
2. Show the deck's T2 snippet: lock-S(A); read(A); unlock(A); ... display(A+B).
3. 2PL: growing phase (acquire only) then shrinking phase (release only);
   serializes by lock point; ensures conflict serializability but NOT
   freedom from deadlocks.
4. Strict 2PL (hold X locks till commit/abort -> no cascading rollback) vs
   rigorous 2PL (hold all locks -> commit-order serialization); most DBMS
   run rigorous and call it 2PL.
5. Deadlocks: define (a cycle of mutual waiting, Students/Grades example),
   then prevention (pre-declaration, partial ordering, wait-die vs wound-wait
   with original timestamps, timeouts), detection (wait-for graph, cycle iff
   deadlock, periodic checks), and recovery (victim termination, total vs
   partial rollback, checkpoint requirement, starvation guard).
```

### Framework D - "Recovery: log-based undo/redo vs shadow paging" (deck Q9 + Q10)

```text
1. Goal: atomicity despite failures - record modification info on stable
   storage BEFORE touching the database itself.
2. Log records: <Ti start>, <Ti, X, old, new>, <Ti commit>; the log lives on
   stable storage; WAL = the log record reaches stable storage before the
   data write.
3. Deferred modification: execute in memory/shadow copy, update the database
   after commit -> redo only. Immediate modification: update in place ->
   undo uncommitted work with old values, redo committed work with new values.
4. Shadow paging: run in a shadow copy; swap in only after success; a
   mid-transaction failure leaves the database untouched; no undo/redo
   needed, but copying is expensive and concurrency is hard.
5. Compare in a 4-row table (records, crash action, run-time cost, fit).
```

---

## 15. Common exam mistakes

1. **Conflict vs view serializability mix-up:** conflict uses swaps and precedence graphs; view uses initial-read, read-source, and final-write conditions - and conflict serializable always implies view serializable, never the reverse (blind writes are the separator).
2. Treating **read-read as a conflict** - two reads of Q never conflict; at least one of the instructions must write Q.
3. **2PL vs strict 2PL vs rigorous 2PL:** basic 2PL guarantees conflict serializability only; strict 2PL holds **exclusive** locks until commit/abort to kill cascading rollbacks; rigorous holds **all** locks and serializes by commit order.
4. Claiming **2PL prevents deadlocks** - the deck says explicitly it does not ensure freedom from deadlocks.
5. **Lost update vs dirty read:** lost update = T2's update overwrites T1's update; dirty read = T2 reads a value that T1 later aborts.
6. **Dirty read vs unrepeatable read:** dirty reads see **uncommitted** data; unrepeatable reads see **committed** data that changed between two reads within one transaction.
7. Proving a schedule **serializable and stopping** - serializability and recoverability are separate checks; a schedule can be conflict serializable and still non-recoverable.
8. Marking the Section 6.5 schedule (T2 commits, then T1 aborts) as recoverable - once the reader commits, the writer's abort makes the schedule **non-recoverable**.
9. **Cascadeless vs strict:** cascadeless blocks only **reads** of uncommitted values; strict blocks reads **and overwrites** until the writer commits or aborts.
10. Drawing precedence-graph **edges backwards** - the edge points from the transaction whose conflicting operation comes **first** (Ti -> Tj).
11. Serializing basic-2PL transactions by **commit order** - that is rigorous 2PL; basic 2PL serializes by **lock points**.
12. Swapping wait-die and wound-wait: **wait-die = old waits, young dies; wound-wait = old wounds young, young waits.**
13. Forgetting that restarted transactions in both schemes keep their **original timestamp** - that is what prevents starvation.
14. Writing log records **after** the database write - write-ahead logging means the log record reaches stable storage **first**.
15. Swapping **V1 and V2** in `<Ti, X, V1, V2>`: V1 is the old value, V2 is the new value.
16. Saying the optimizer finds the **best possible** plan - the deck's goal is a **reasonably efficient** strategy chosen from equivalent plans.
17. Forgetting that **partial rollback in deadlock recovery requires a prior checkpoint** of the victim's state.
18. Defining a schedule without the **commit/abort last-statement rule**, or interleaving instructions in an order that violates the per-transaction instruction order.

---

## 16. Rapid revision

### 16.1 One-line definitions

| Term | Definition |
|---|---|
| Query processing | Parse and translate -> optimize -> execute; SQL in, results out |
| Evaluation plan | Annotated expression fixing the algorithm for each operation |
| Cost-based optimization | Generate equivalent expressions, annotate plans, choose the cheapest by estimated cost |
| Heuristic optimization | Fixed rules: selection early, projection early, restrictive select/join first |
| Transaction | A unit of program execution that accesses and possibly updates data items |
| Atomicity | All or nothing - partial updates are never saved |
| Consistency | Database stays valid; all integrity constraints preserved |
| Isolation | Concurrent transactions do not interfere; intermediate results stay hidden |
| Durability | Committed changes survive system or power failures |
| Active state | Initial state while the transaction executes |
| Partially committed | State after the final statement executes |
| Failed / Aborted | Normal execution impossible / rolled back and database restored |
| Schedule | Chronological order of instructions of concurrent transactions |
| Serializability | Property ensuring a schedule leaves the database consistent like some serial order |
| Conflicting instructions | Same item Q, at least one write; read-read never conflicts |
| Conflict serializable | Swaps of non-conflicting operations reach a serial schedule |
| Precedence graph | Nodes = transactions; edge Ti->Tj for the first conflicting op; acyclic = conflict serializable |
| View equivalence | Same initial readers, same read sources, same final writer per item |
| Recoverable schedule | Readers commit only after the writers they read from commit |
| Cascading rollback | One failure forces the rollback of dependent transactions |
| Cascadeless schedule | Reads happen only after the writer commits |
| Strict schedule | No read or overwrite of an item until its writer commits or aborts |
| Lost update | The second update overwrites the first |
| Dirty read | Reading an uncommitted value that is later rolled back |
| Unrepeatable read | Two reads of an item differ because another transaction updated it |
| Lock | Mechanism controlling concurrent access to a data item |
| Shared (S) lock | Read-only; many holders allowed |
| Exclusive (X) lock | Read + write; blocks all other locks |
| Two-phase locking | Growing (acquire) then shrinking (release); ensures conflict serializability |
| Lock point | The moment the final lock is acquired; fixes the serialization order |
| Strict 2PL | Hold exclusive locks until commit/abort |
| Rigorous 2PL | Hold all locks until commit/abort; commit-order serialization |
| Timestamp | System time or logical counter; older transactions get priority |
| W-ts(Q) / R-ts(Q) | Largest timestamps of successful writers / readers of Q |
| Validation protocol | Optimistic: read and execute locally, validate at commit, then write |
| Deadlock | Every transaction in a set waits for another in the set |
| Wait-die | Non-preemptive: older waits, younger dies |
| Wound-wait | Preemptive: older wounds the younger, younger waits |
| Wait-for graph | Vertices = transactions; Ti->Tj = Ti waits for Tj; cycle = deadlock |
| Deadlock recovery | Victim termination; total or partial rollback; anti-starvation cost factor |
| Log | Sequence of records on stable storage describing update activities |
| `<Ti, X, V1, V2>` | Written before write(X); V1 = old value, V2 = new value |
| Deferred modification | Database updated only after commit; redo only |
| Immediate modification | Database updated during execution; undo and redo |
| Shadow paging | Execute on a shadow copy; swap in after success; failures leave the database untouched |

### 16.2 Mnemonics

- Query pipeline: **"POE"** - Parse, Optimize, Execute.
- Transaction states: the success path **"Active -> Partially committed -> Committed"**; the failure path **"Failed -> Aborted"**.
- ACID is already the mnemonic - expand it as **Atomicity, Consistency, Isolation, Durability**.
- Conflict pairs: **"Any W is War; R-R is peace"** - read-write, write-read, write-write conflict; read-read never.
- Concurrency problems: **"Lost, Dirty, Unrepeatable"** - remember **L-D-U**.
- 2PL: **"Grow, then shrink - never grow back."**
- 2PL variants: **"Strict holds X; Rigorous holds All."**
- Deadlock schemes: **"WAIT-DIE: the young one DIES; WOUND-WAIT: the old one WOUNDS."**
- Validation phases: **"R-V-W"** - Read and execute, Validate, Write.
- Log values: **"Undo the Old (V1), Redo the New (V2)."**
- Heuristic rules: **"S-P-R: Select early, Project early, Restrictive first."**
- Cost-based steps: **"GAC"** - Generate equivalents, Annotate plans, Choose the cheapest.

### 16.3 Quick reference

```text
Query    : SQL -> parse + translate (relational algebra) -> optimize -> execute
Optimize : cost-based (generate, annotate, choose cheapest) | heuristic
           (select early, project early, restrictive first) | modern = both
ACID     : Atomicity (all-or-nothing) | Consistency (valid state)
           | Isolation (no interference) | Durability (survives crashes)
States   : Active -> Partially committed -> Committed
           Failed -> Aborted (then restart or kill)
Schedule : all instructions | per-transaction order | commit/abort last
Conflicts: r-r no | r-w, w-r, w-w yes (same item Q)
Conflict serializable : swaps of non-conflicting ops reach a serial order
                       | precedence graph acyclic | topological order = serial
View equivalent      : same initial reader | same read source | same final writer
Recoverable          : commit(Tj) after commit(Ti) if Tj read Ti's value
Cascadeless          : read(Tj) after commit(Ti) | no cascading rollback
Strict               : no read AND no overwrite until writer commits/aborts
Problems             : lost update | dirty read | unrepeatable read
Locks                : S = read-only, many holders | X = read+write, one holder
                       | matrix: S-S yes; S-X, X-S, X-X no
2PL                  : growing (acquire) -> shrinking (release) | lock point
                       | conflict serializable | NOT deadlock-free
Strict 2PL           : hold X till commit/abort | rigorous: hold ALL (commit order)
TSO                  : conflicting ops in timestamp order | older priority
                       | R-ts/W-ts per item | out-of-order -> rollback
Validation           : optimistic | read + execute local -> validate -> write
Deadlock prevention  : pre-declare locks | partial order | wait-die vs wound-wait
                       | timeout schemes
Deadlock detection   : wait-for graph | cycle <=> deadlock | periodic checks
Deadlock recovery    : terminate victim | total / partial rollback | needs a
                       checkpoint | count rollbacks to avoid starvation
Log                  : <Ti start> | <Ti, X, old, new> BEFORE the write | <Ti commit>
                       | stable storage | WAL = log first
Deferred             : update DB after commit -> redo only
Immediate            : update DB live -> undo + redo
Shadow paging        : shadow copy | swap after success | failure = no effect
```

---

## 17. Practice questions

### 17.1 MCQs

1. The three general steps of query processing are:
   - A) Parsing, indexing, sorting
   - B) Parsing and translation, query optimization, query execution
   - C) Scanning, joining, projecting
   - D) Authorization, validation, storage

2. The parser's job during query processing is to:
   - A) Choose the cheapest plan
   - B) Check syntax and verify relations
   - C) Execute access routines
   - D) Maintain the log

3. An annotated expression specifying a detailed evaluation strategy is called:
   - A) A relational schema
   - B) An evaluation plan
   - C) A query tree index
   - D) An access catalog

4. Cost-based optimization estimates cost using:
   - A) Random sampling of plans
   - B) Statistical information from the database catalog
   - C) The user's guess
   - D) The number of queries per day

5. "Perform selection early and projection early" belongs to:
   - A) Cost-based optimization
   - B) Heuristic optimization
   - C) Deadlock prevention
   - D) Log-based recovery

6. A transaction is best defined as:
   - A) A single SQL statement
   - B) A unit of program execution that accesses and possibly updates various data items
   - C) A stored procedure
   - D) A database backup

7. In the fund-transfer example, the atomicity failure mode is:
   - A) T2 reading A and B mid-transfer
   - B) A crash after write(A) but before write(B) losing the $50
   - C) The sum A + B changing on commit
   - D) A power failure after commit

8. Which ACID property demands that committed changes survive system failures?
   - A) Atomicity
   - B) Consistency
   - C) Isolation
   - D) Durability

9. The state reached immediately after a transaction executes its final statement is:
   - A) Committed
   - B) Partially committed
   - C) Failed
   - D) Aborted

10. Which pair of operations on the same item Q does NOT conflict?
    - A) read(Q), write(Q)
    - B) write(Q), read(Q)
    - C) write(Q), write(Q)
    - D) read(Q), read(Q)

11. A schedule is conflict serializable if:
    - A) It contains no writes
    - B) Swapping non-conflicting operations can turn it into a serial schedule
    - C) Its transactions commit in timestamp order
    - D) All its reads happen after all writes

12. In a precedence graph, an edge Ti -> Tj is drawn when:
    - A) Ti merely starts before Tj
    - B) An operation of Ti precedes and conflicts with one of Tj
    - C) Tj reads what Ti wrote, regardless of order
    - D) Ti and Tj access different items

13. A schedule in which transactions commit only after the transactions whose changes they read commit is:
    - A) Strict
    - B) Cascadeless
    - C) Recoverable
    - D) Non-recoverable

14. If T2 reads a value written by T1 and commits, and T1 then aborts, the schedule is:
    - A) Recoverable
    - B) Cascadeless
    - C) Strict
    - D) Non-recoverable

15. When two transactions read a record and both update it, the second update overwriting the first is:
    - A) Dirty read
    - B) Lost update
    - C) Unrepeatable read
    - D) Phantom read

16. In the lock compatibility matrix, the only compatible combination is:
    - A) S and X
    - B) X and S
    - C) S and S
    - D) X and X

17. In two-phase locking, the growing phase allows a transaction to:
    - A) Release locks but not acquire any
    - B) Acquire locks but not release any
    - C) Both acquire and release
    - D) Neither acquire nor release

18. Strict two-phase locking requires a transaction to hold:
    - A) All locks until it acquires its final lock
    - B) All exclusive locks until it commits or aborts
    - C) Shared locks until the lock point
    - D) No locks after the shrinking phase starts

19. In the wait-die scheme:
    - A) The older transaction may wait; the younger one is rolled back
    - B) The older transaction forces the younger to roll back and then waits
    - C) Both transactions wait for a timeout
    - D) The younger transaction always gets priority

20. The log record written BEFORE transaction Ti executes write(X) is:
    - A) `<Ti start>`
    - B) `<Ti, X, old value, new value>`
    - C) `<Ti commit>`
    - D) `<Ti, X, new value, old value>`

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | The deck's three-step pipeline |
| 2 | B | Parser checks syntax, verifies relations |
| 3 | B | Evaluation plan definition |
| 4 | B | Catalog statistics (tuples, tuple sizes, distinct values) |
| 5 | B | Heuristic rules transform queries without costing plans |
| 6 | B | The deck's transaction definition |
| 7 | B | Failure between steps 3 and 6 would lose the money |
| 8 | D | Durability = permanent changes surviving failures |
| 9 | B | Partially committed follows the final statement |
| 10 | D | Read-read never conflicts; some write is required |
| 11 | B | Definition via swaps of non-conflicting operations |
| 12 | B | The edge follows the first conflicting operation |
| 13 | C | Recoverable schedule definition |
| 14 | D | T2's committed read of an aborted value cannot be undone |
| 15 | B | The second update overwrites the first - lost update |
| 16 | C | Only S-S is compatible |
| 17 | B | Growing: obtain only; shrinking: release only |
| 18 | B | Strict 2PL holds X locks till commit/abort |
| 19 | A | Wait-die: older waits, younger dies |
| 20 | B | `<Ti, X, V1, V2>` with V1 old and V2 new, logged before the write |

---

### 17.2 Short-answer questions

**Q1. Define a transaction and list the two main issues a DBMS must deal with.**

**Answer:** A transaction is a unit of program execution that accesses and possibly updates various data items - e.g. the $50 transfer: read(A), A := A - 50, write(A), read(B), B := B + 50, write(B). The two issues: (1) failures of various kinds, such as hardware failures and system crashes; (2) concurrent execution of multiple transactions.

---

**Q2. State the ACID properties with one line each.**

**Answer:** Atomicity - all or nothing: the transaction completes fully or is rolled back, and no partial updates are saved. Consistency - the database remains in a valid state with all integrity constraints preserved. Isolation - concurrent transactions do not interfere and intermediate results remain hidden. Durability - committed changes are permanently stored and survive system or power failures.

---

**Q3. Draw the transaction state diagram and name all five states.**

**Answer:** Active (initial, executing) -> Partially committed (final statement executed) -> Committed (success) or Failed (normal execution can no longer proceed) -> Aborted (rolled back, database restored to its prior state; then restart or kill). The full ASCII diagram is in Section 3.4.

---

**Q4. When do two instructions conflict? Give the four read/write cases.**

**Answer:** Instructions li (of Ti) and lj (of Tj) conflict if and only if both access some item Q and at least one of them writes Q. Cases: read-read - no conflict; read-write - conflict; write-read - conflict; write-write - conflict. A conflict forces a logical temporal order; two consecutive non-conflicting instructions may be swapped without changing the result.

---

**Q5. Define cascading rollback with a one-line example.**

**Answer:** A single transaction failure leads to a series of rollbacks of dependent transactions: T10 writes A, T11 reads A and writes B, T12 reads B - if T10 fails, T11 and T12 must also be rolled back, undoing a significant amount of work.

---

**Q6. Distinguish cascadeless and strict schedules.**

**Answer:** Cascadeless: a transaction reads an item only after every transaction that wrote it has committed - reads of uncommitted values are disallowed, so cascading rollbacks cannot occur. Strict: stronger - a written value can be neither read nor overwritten until the writer commits or aborts (no read-write or write-write contact before commit). Every cascadeless schedule is recoverable; strict additionally prevents dirty overwrites.

---

**Q7. What is a wait-for graph, and when is the system deadlocked?**

**Answer:** The lock manager's deadlock-detection graph: vertices are transactions; a directed edge Ti -> Tj exists when Ti waits for a lock held by Tj in a conflicting mode. The system is in a deadlock state if and only if the wait-for graph contains a cycle, so a deadlock-detection algorithm must be invoked periodically to look for cycles.

---

**Q8. What does the log record `<Ti, X, V1, V2>` capture, and why must it be written before write(X)?**

**Answer:** It captures Ti's update of X: V1 is the old value and V2 is the new value. Writing it before the database write (write-ahead logging) guarantees that if the system crashes between the log write and the data write, recovery can undo the change with V1 or redo it with V2; without the prior log record, the unlogged change could not be recovered.

---

### 17.3 Long-answer questions

**Q1. Explain the main steps in query processing and why optimization matters (deck Q1 and Q11).**

**Answer:** Pipeline (Section 1.1); parsing and translation into relational algebra with syntax checks and relation verification; many equivalent expressions and algorithms produce many evaluation plans; optimization chooses the lowest-cost plan using catalog statistics; the three cost-based steps vs the heuristic rules; code generation (interpreted vs compiled) and runtime execution; cost differences of seconds vs days justify the effort.

---

**Q2. Explain the ACID properties with the fund-transfer example (deck Q2).**

**Answer:** Use Framework A: the transaction code, then each property mapped to the failure it prevents - the lost-money atomicity failure, the unchanged-sum consistency argument (with explicit and implicit constraints), the T2 interleaving showing the isolation danger, and the "updates must persist after notification" durability requirement.

---

**Q3. Differentiate serial and concurrent schedules using Schedules 1-4 (deck Q3).**

**Answer:** Serial definition and its two orders with preserved sums; Schedule 3 as a correct interleaving equivalent to Schedule 1; Schedule 4 as the lost-update failure; advantages of concurrency (throughput, response time) vs the challenge (consistency, hence serializability checks and concurrency-control schemes).

---

**Q4. Determine conflict serializability of a schedule using a precedence graph (deck Q4).**

**Answer:** Framework B applied to Schedule 3 (acyclic -> conflict serializable, order T1 then T2) and the T3/T4 counterexample (cycle -> not conflict serializable); mention swap-based reasoning as the alternative proof and the n! possible serial orders.

---

**Q5. Discuss cascaded aborts and their impact on database consistency (deck Q5).**

**Answer:** Definition; the T10/T11/T12 dependency chain; impact - a significant amount of work is undone and throughput drops; prevention by cascadeless and strict scheduling; connect to dirty reads and the non-recoverable schedule example.

---

**Q6. Define recoverable and non-recoverable schedules and the criteria for recoverability (deck Q6).**

**Answer:** Recoverable definition (commit order respects read-from order); the three recoverable flavours (cascading, cascadeless, strict) with their extra restrictions; the non-recoverable example (T2 commits on T1's value, then T1 aborts); the criterion - for every read-from pair, the writer's commit must precede the reader's commit.

---

**Q7. Why is concurrency control necessary, and how does the locking-based protocol work (deck Q7)?**

**Answer:** The three problems (lost update, dirty read, unrepeatable read), each with a two-line scenario; locks as the fix: S/X modes, the compatibility matrix, and the concurrency-control manager granting requests; limitations that motivate 2PL (conflict serializability) and its strict and rigorous variants.

---

**Q8. Compare shadow paging and log-based recovery, and explain WAL, undo, and redo (deck Q9 and Q10).**

**Answer:** Log-based recovery: log records with old and new values on stable storage, WAL ordering, deferred (redo only) vs immediate (undo + redo) modification, and the checkpoint's role; shadow paging: shadow copy, swap on success, failure invisibility; the comparison table (Section 12.5); the durability argument for WAL.

---

## 18. Glossary

| Term | Meaning |
|---|---|
| Query processing | The parse -> optimize -> execute pipeline turning SQL into results |
| Evaluation plan | Annotated relational algebra expression with a concrete algorithm per operation |
| Access routine | The concrete method (index scan, table scan) that implements one operation |
| Cost-based optimization | Plan selection by estimated cost from catalog statistics |
| Heuristic optimization | Rule-based query rewriting (early selection and projection, restrictive first) |
| Transaction | A unit of program execution that accesses and possibly updates data items |
| ACID | Atomicity, Consistency, Isolation, Durability |
| Active | Initial transaction state during execution |
| Partially committed | State after the final statement executes |
| Failed / Aborted | State after an unrecoverable error / after rollback and restore |
| Schedule | Chronological order of instructions across concurrent transactions |
| Serial schedule | Transactions execute one after another |
| Conflict | Two operations on one item where at least one writes |
| Conflict serializability | Reachability of a serial schedule by non-conflicting swaps |
| Precedence graph | Serialization graph; acyclic if and only if conflict serializable |
| View serializability | Equivalence by initial reads, read sources, and final writes |
| Blind write | A write to an item the transaction never read (separates view from conflict serializability) |
| Recoverable schedule | Readers commit only after their writers commit |
| Cascading rollback | A chain of rollbacks triggered by one transaction's failure |
| Cascadeless schedule | No reads of uncommitted values |
| Strict schedule | No reads or overwrites of uncommitted values |
| Lost update | One transaction's update overwritten by another's |
| Dirty read | Reading an uncommitted value that is later rolled back |
| Unrepeatable read | Different values read for the same item within one transaction |
| Lock | Mechanism controlling concurrent access to a data item |
| S lock / X lock | Shared read-only mode / exclusive read-write mode |
| Two-phase locking | Growing phase then shrinking phase; ensures conflict serializability |
| Lock point | The moment a transaction acquires its final lock |
| Strict / rigorous 2PL | Hold X locks / all locks until commit or abort |
| Timestamp | System time or logical counter fixing a transaction's age |
| R-ts(Q) / W-ts(Q) | Largest timestamps of successful readers / writers of Q |
| Validation-based protocol | Optimistic scheme: read, validate at commit, write |
| Deadlock | A cycle of transactions each waiting for another's lock |
| Wait-die / wound-wait | Old waits and young dies / old wounds and young waits |
| Wait-for graph | Transaction graph whose cycle signals deadlock |
| Victim | The transaction chosen for rollback to break a deadlock |
| Log | Sequence of update records kept on stable storage |
| Write-ahead logging | The log record reaches stable storage before the data write |
| Undo / Redo | Restore old values of uncommitted work / reapply new values of committed work |
| Deferred / immediate modification | Database updated after commit / during execution |
| Checkpoint | Saved consistent point bounding recovery work and enabling partial rollback |
| Shadow paging | Recovery via a shadow copy swapped in on success |

---

## 19. Unit 5 checklist

- [ ] Recite the query pipeline and what each step does (parser, optimizer, engine).
- [ ] Quote the two equivalent relational-algebra expressions and define an evaluation plan.
- [ ] List the 3 cost-based steps and the 3 heuristic rules.
- [ ] Define a transaction and write the $50 transfer program.
- [ ] Map all four ACID properties onto the fund-transfer failures.
- [ ] Draw the transaction state diagram and give the two post-abort options.
- [ ] Give the two advantages of concurrent execution.
- [ ] State the three schedule rules (all instructions, per-transaction order, commit/abort last).
- [ ] Reproduce Schedules 1-4 and say which preserve A + B.
- [ ] Recite the four conflict cases and define conflict serializability.
- [ ] Transform Schedule 3 into a serial order by swaps; draw both precedence graphs (acyclic and cyclic).
- [ ] State the three view-equivalence conditions.
- [ ] Define recoverable, cascading, cascadeless, strict, and non-recoverable schedules with examples.
- [ ] Name the three concurrency problems and give a two-line scenario for each.
- [ ] Draw the S/X compatibility matrix and write the T2 locking snippet.
- [ ] Explain the 2PL phases, the lock point, and why 2PL is not deadlock-free.
- [ ] Distinguish strict vs rigorous 2PL and their serialization orders.
- [ ] Explain TSO: timestamps, R-ts/W-ts, out-of-order rollback.
- [ ] List the three validation phases and the optimistic idea.
- [ ] Define deadlock; compare wait-die, wound-wait, and timeout schemes.
- [ ] Draw a wait-for graph with and without a cycle.
- [ ] Explain victim termination, total vs partial rollback, and the starvation guard.
- [ ] Write the three log records and explain WAL, undo, redo, deferred vs immediate.
- [ ] Compare log-based recovery with shadow paging.

---

**Course complete:** all five units of 23CSE2022 - Database Management System now have notes + PDFs in `College_Studies/Database_Management_Systems/01_Study_Notes/`.
