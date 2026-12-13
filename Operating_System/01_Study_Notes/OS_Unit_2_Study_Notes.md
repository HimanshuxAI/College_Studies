# Unit 2: Process Synchronization and Deadlocks

**Course:** 23CSE3004 - Operating System  
**Unit:** II - Process Synchronization and Deadlocks  
**Course outcome focus:** CO2  
**Prepared from:** `UNIT-II.pptx.pdf` (66 pages), `Unit II QB.pdf` (40 questions), and the TA-II sample paper.

---

## 0. How to use these notes

1. Read Sections 1-7 for synchronization and Sections 8-15 for deadlocks.
2. Memorize the three critical-section requirements and the Banker's method. The TA paper awards 5 marks each for Peterson's and for semaphores/readers-writers.
3. Work every Banker's numerical in Section 16 on paper. TA Q3A is QB 15, solved there step by step.
4. Use Section 19 for revision and Section 20 for practice.

**Exam pattern signal (TA-II sample):** Unit 2 offers theory (critical section + Peterson's, semaphores + readers-writers) OR numericals (Banker's safe sequence, deadlock identification). Numericals need: Need matrix, step-by-step safety algorithm, and the final safe sequence or deadlocked set.

---

# PART A: PROCESS SYNCHRONIZATION

## 1. Why synchronization is needed

**Process synchronization** ensures multiple processes/threads run concurrently without interfering, so shared data stays consistent and deadlock risks are controlled. Techniques: semaphores, monitors, critical sections.

| Process type | Definition | Example |
|---|---|---|
| Independent | Execution does not affect other processes | A calculator app |
| Cooperative | Can affect or be affected by other processes | `ps | grep chrome | wc -l`: each command produces data the next consumes |

Cooperating processes share data, so the OS (as manager) must coordinate them. Real-world shared-resource situations: banking, database access, inventory, file access, printer access, a restaurant kitchen, a store cash register.

Three conditions that force synchronization:

1. **Critical section:** the program region accessing shared resources; only one process may execute it at a time. No shared resources = no synchronization needed.
2. **Race condition:** concurrent access to shared data where the result depends on execution order.
3. **Preemption:** a process may be stopped mid-update on a shared resource; the next process can then read an inconsistent value.

---

## 2. Race conditions

**Definition:** a situation where multiple processes access and manipulate shared data concurrently, and the final outcome depends on the execution order.

**Course example:** both P0 and P1 increment shared variable A (initially 0).

```text
Correct order:  P0 reads A=0 -> A=1. P1 reads A=1 -> A=2.   Final: A = 2
Interleaved:    P0 reads A=0, context switch; P1 reads A=0 -> A=1.
                P1 finishes; P0 resumes and writes A=1.    Final: A = 1  (lost update)
```

The same code produced different results (2 vs 1): that is the race condition. **Prevention:** execute shared-data updates inside the critical section, so access is mutually exclusive.

---

## 3. The critical-section problem

### 3.1 Structure of every process

```text
do {
    entry section        // request permission
        critical section // access shared resources
    exit section         // release permission
        remainder section // everything else
} while (true);
```

### 3.2 Three requirements of a valid solution (TA Q4A asks for these)

| Requirement | Meaning |
|---|---|
| **Mutual exclusion** | At most one process executes inside its critical section at any time |
| **Progress** | If no process is in its critical section, a process that wants to enter must be allowed to decide; the decision cannot be postponed indefinitely by processes in their remainder sections |
| **Bounded waiting** | A bound exists on how many times other processes may enter after a process has requested entry (no starvation) |

---

## 4. Peterson's solution (TA Q4A / QB 26, 36)

Peterson's algorithm solves mutual exclusion for **two processes** using two shared variables:

- `int turn`: whose turn it is to enter,
- `boolean flag[2]`: flag[i] = true means process i is ready to enter.

```c
// Shared variables
int turn;
boolean flag[2];   // initialized to false

// Process Pi (the other process is Pj, j = 1 - i)
do {
    flag[i] = true;          // I want to enter
    turn = j;                // but it is your turn first
    while (flag[j] && turn == j)
        ;                    // busy-wait: wait while you want in AND it is your turn
    /* ---- CRITICAL SECTION ---- */
    flag[i] = false;         // I am done
    /* ---- REMAINDER SECTION ---- */
} while (true);
```

### Why it ensures mutual exclusion

P0 and P1 cannot both be in the critical section: to enter, Pi requires `flag[j] == false` OR `turn == i`. If both were inside, both flags are true and `turn` holds exactly one value, so at least one process fails its while-condition test; only the process that last set `turn` to the other's number is blocked, the other enters. Formally, both entering contradicts `turn` holding a single value.

### How it meets the three requirements

| Requirement | How Peterson satisfies it |
|---|---|
| Mutual exclusion | Proven above via `turn` |
| Progress | Entry decision depends only on the interested process's flag and turn, never on processes in their remainder sections |
| Bounded waiting | Pi waits at most one turn of Pj: after Pj exits and sets flag[j] = false, Pi enters |

**Limitations (QB 21, 34):** Peterson's is a software solution relying on busy waiting (wastes CPU), works only for two processes, and on modern out-of-order/reordered CPUs it can fail unless memory barriers enforce store order. In real-time embedded systems (QB 21): busy waiting burns the CPU during the wait loop, timing jitter appears, and priorities may invert; modifications: replace busy wait with blocking primitives (semaphores/mutexes), add memory barriers or use atomic hardware instructions (test-and-set, compare-and-swap), keep the critical section short, and account for interrupt latency.

---

## 5. Semaphores (TA Q4B)

### 5.1 Definition

A **semaphore** is an integer synchronization primitive accessed only through two atomic operations:

```c
wait(S) {            // also called P, down
    while (S <= 0)   // busy-wait version
        ;            // (blocking version: sleep until S > 0)
    S--;
}

signal(S) {          // also called V, up
    S++;
}
```

Roles: prevent race conditions, control access to shared resources, protect against data corruption, coordinate processes.

### 5.2 Binary vs counting semaphores (TA Q4B asks this)

| Aspect | Binary semaphore | Counting semaphore |
|---|---|---|
| Value range | Only 0 or 1 | 0 to N (any integer) |
| Also called | Mutex-like lock | Counting/general semaphore |
| Protects | One exclusive resource | A pool of N identical resources |
| Typical use | Critical section lock | Printer pool, buffer slots, connection pool |

**Course example (counting semaphore = 2 printers shared by 5 computers):**

```text
Semaphore initialized to 2.
PC1 requests -> S: 2 -> 1, gets printer 1.
PC2 requests -> S: 1 -> 0, gets printer 2.
PC3 requests -> S = 0 -> must WAIT.
PC1 releases -> S: 0 -> 1 -> a waiting PC gets the printer.
```

### 5.3 Semaphore problems (QB 25)

- **Deadlock:** two processes each hold one semaphore and wait for the other's (e.g., wait(S) then wait(Q) in opposite orders).
- **Priority inversion:** a low-priority process holds a semaphore needed by a high-priority one.
- **Starvation:** a process may wait indefinitely if signal order always favors others.
- **Busy waiting** in the spinlock version wastes CPU.
- **Programming errors:** forgetting signal(), double wait() on the same semaphore.

---

## 6. Classic synchronization problems

### 6.1 Producer-Consumer (bounded buffer) (QB 23, 24)

**Problem:** a producer fills a fixed-size buffer; a consumer empties it. Conflicts: producer adding to a full buffer, consumer removing from an empty buffer, simultaneous buffer updates.

**Semaphore solution:**

```c
semaphore mutex = 1;      // buffer lock
semaphore empty = n;      // free slots
semaphore full  = 0;      // filled slots

Producer:                     Consumer:
while (true) {                while (true) {
    wait(empty);                  wait(full);
    wait(mutex);                  wait(mutex);
    add item to buffer            remove item from buffer
    signal(mutex);                signal(mutex);
    signal(full);                 signal(empty);
}                             }
```

Real-world example: a bakery baker (producer) places bread on a shelf; customers (consumers) take it; the shelf is the bounded buffer. **QB 23 (video streaming):** size the buffer generously, tune `empty`/`full` to the bitrate, batch items per wakeup, and drop/drop-oldest policies on overflow to keep playback smooth.

### 6.2 Dining Philosophers

**Problem:** 5 philosophers, 5 forks between plates; each needs both neighboring forks to eat. Naive "pick left then right" deadlocks when all 5 hold one fork.

**Solutions:**

1. Allow at most 4 philosophers to sit simultaneously (a counting semaphore = 4).
2. Pick up both forks atomically (a mutex over the pickup).
3. Odd philosophers pick left first, even pick right first (breaks the circular wait).
4. Use a monitor/arbitrator that grants both forks together.

### 6.3 Readers-Writers (TA Q4B)

**Problem:** many readers may read shared data concurrently, but writers need exclusive access (no readers while writing, no writers together).

**Semaphore solution (readers-priority version):**

```c
semaphore rw_mutex = 1;    // locked by the FIRST reader and by writers
semaphore mutex = 1;       // protects read_count
int read_count = 0;

Writer:                        Reader:
wait(rw_mutex);                wait(mutex);
  /* write data */             read_count++;
signal(rw_mutex);              if (read_count == 1)
                                   wait(rw_mutex);   // first reader locks out writers
                               signal(mutex);
                                 /* read data */
                               wait(mutex);
                               read_count--;
                               if (read_count == 0)
                                   signal(rw_mutex); // last reader lets writers in
                               signal(mutex);
```

**Why it works:** `rw_mutex` is held either by exactly one writer or by the group of readers (acquired by the first, released by the last). Readers proceed together; writers get exclusivity. Note: this version can starve waiting writers when readers keep arriving; a writer-priority variant adds a gate semaphore.

### 6.4 Sleeping Barber

**Problem:** one barber, N waiting chairs. Customers arrive; if the barber is busy they sit if a chair is free, otherwise they leave. The barber sleeps when no customers exist. Coordinate so no customer is lost, no race on chair count, and no deadlock/starvation.

**Structure:** semaphores `customers` (count of waiting customers), `barber` (barber ready), `mutex` (protect chair count), variable `waiting`. Barber: `wait(customers)` -> cut hair -> `signal(barber)`. Customer: `wait(mutex)`; if `waiting < N` then `waiting++`, `signal(customers)`, `signal(mutex)`, `wait(barber)`, get haircut; else leave.

---

## 7. Inter-process communication (IPC)

**IPC** lets processes exchange data and coordinate activities. Two fundamental models:

| Model | How it works | Speed/scope |
|---|---|---|
| Shared memory | Processes map a common memory region; kernel involved only at setup | Fast; needs own synchronization |
| Message passing | Kernel-managed send/receive via queues | Slower; safer; works across machines |

**IPC methods (QB 32):** pipes (unidirectional), sockets (network communication), shared memory, semaphores (access control), message passing/queues (kernel-managed API).

**Client-server communication (syllabus):** a client requests services/data; a server provides them. Mechanisms: sockets, remote procedure calls (RPC), message passing via IPC, distributed file systems. Used across distributed systems, internet apps, and networked applications.

---

# PART B: DEADLOCKS

## 8. System model

In normal operation a process uses a resource in three steps:

```text
Request  ->  Use  ->  Release
(open/malloc/request)  (print, read)  (free/close/release)
```

If a request cannot be granted immediately, the process waits. **Deadlock:** a set of processes is stalled because each holds resources and waits for a resource held by another member of the set.

**Real-world analogy (QB 27):** two trains face each other on a single intersecting track section: each holds its segment and waits for the other to move; neither can proceed. All four Coffman conditions hold: mutual exclusion (track), hold and wait (occupying while waiting), no preemption (trains cannot be lifted off), and circular wait (each waits for the other). A textbook deadlock.

## 9. Deadlock characterization: four Coffman conditions (QB 9)

All four must hold simultaneously for deadlock:

| Condition | Meaning |
|---|---|
| 1. Mutual exclusion | Resource is non-sharable; one process at a time |
| 2. Hold and wait | A process holds at least one resource while waiting for another |
| 3. No preemption | A resource cannot be forcibly taken; only voluntary release |
| 4. Circular wait | A circular chain P0 -> P1 -> ... -> Pn -> P0 where each waits for a resource the next holds |

## 10. Deadlock vs starvation (QB 11)

| Aspect | Deadlock | Starvation |
|---|---|---|
| Cause | Circular wait on resources | Unfair scheduling/priorities |
| Progress | No process in the set can proceed | Others proceed; victim(s) wait indefinitely |
| Involves | Resource cycle | Priority/ordering unfairness |
| Fix | Prevention/avoidance/detection/recovery | Aging, fair queuing |
| Example | Two trains on one track | Low-priority job never scheduled amid a stream of high-priority jobs |

## 11. Methods for handling deadlocks

1. **Deadlock ignorance (ostrich algorithm):** assume deadlocks are rare; reboot when they occur (used by general-purpose OSes like Windows/Linux for convenience).
2. **Deadlock prevention:** design rules so at least one Coffman condition can never hold.
3. **Deadlock avoidance:** grant requests only if the system stays in a safe state (Banker's algorithm).
4. **Deadlock detection and recovery:** allow deadlocks, detect them (wait-for graph/algorithms), then recover.

**QB 2 (detection preferable when?):** when deadlocks are rare, prevention is too restrictive (reduces utilization/concurrency), and detection cost is low; detection lets processes run without conservative admission rules, paying only when a deadlock actually occurs.

## 12. Deadlock prevention (break one condition)

| Coffman condition to break | How | Drawback |
|---|---|---|
| Mutual exclusion | Make resources sharable (spooling for printers; read-only files) | Not possible for inherently non-sharable resources |
| Hold and wait | (a) Request ALL resources upfront (eliminates wait), or (b) release everything before any new request (eliminates hold) | Low utilization; possible starvation |
| No preemption | If a request cannot be granted, preempt the requester's resources; or allocate all-at-once or nothing | Preemption costly/awkward for some resources (printers) |
| Circular wait | Number all resources; processes request in strictly increasing order | Programming discipline; resource order may not match usage order |

**QB 4 (hold-and-wait removal in practice):** require processes to declare and acquire all needed resources before starting, or force release-all before new requests; real systems approximate this with transaction-style all-or-nothing allocation.

## 13. Deadlock avoidance: safe states and the Banker's algorithm

### 13.1 Safe state

A state is **safe** if the system can allocate resources to every process (up to its maximum) in some order and still avoid deadlock; that order is a **safe sequence**. Unsafe does not mean deadlocked; it means deadlock is possible.

### 13.2 Banker's algorithm (case study)

Named for a banker who never lends so much that all customers drawing maximum credit simultaneously would bankrupt the bank. Inputs: **Max** demand per process, **Allocation** per process, **Available** resources. Derived: **Need = Max - Allocation**.

**Safety algorithm:**

```text
1. Work = Available;  Finish[i] = false for all i.
2. Find i with Finish[i] == false AND Need_i <= Work.
   If none exists, go to step 4.
3. Work = Work + Allocation_i;  Finish[i] = true;  go to step 2.
   (Process i can finish; pretend its resources return.)
4. If Finish[i] == true for ALL i -> SAFE (record the order = safe sequence).
   Otherwise -> UNSAFE.
```

**Request algorithm (when Pi requests R):**

```text
1. If Request_i > Need_i  -> error (exceeded declared maximum).
2. If Request_i > Available -> Pi must wait.
3. Pretend to grant: Available -= R;  Allocation_i += R;  Need_i -= R.
   Run the safety algorithm:
     safe   -> really grant the request.
     unsafe -> roll back the pretend grant; Pi waits.
```

## 14. Resource Allocation Graph (RAG) and detection

### 14.1 Components (QB 10, 18)

| Element | Representation | Meaning |
|---|---|---|
| Process vertex | Circle P | A process |
| Resource vertex (single instance) | Square/rectangle R | One resource with one unit |
| Resource vertex (multi-instance) | Square with dots | One resource TYPE with several units (dots) |
| Request edge | P -> R | P is requesting R |
| Assignment edge | R -> P | An instance of R is held by P |

### 14.2 Cycle rules (QB 3, 20)

| Resource type | Cycle implies deadlock? |
|---|---|
| Single instance per resource type | Cycle <=> deadlock (necessary and sufficient) |
| Multiple instances | Cycle is NECESSARY but NOT sufficient (a cycle may exist with no deadlock) |

**Why (QB 3):** single-instance graphs make the cycle a perfect circular hold-and-wait. With multiple instances, a process in the cycle may be waiting on a type that has a free instance, or a process outside the cycle may release an instance that breaks the chain. Multi-instance RAGs model reality better but need an algorithm (detection/safety) instead of eyeballing cycles; single-instance RAGs give instant deadlock answers but are simpler/rarer in practice.

### 14.3 Detection

- Single-instance: build the **wait-for graph** (collapse P -> R -> P into P -> P); deadlock exists iff the wait-for graph has a cycle.
- Multi-instance: run the detection algorithm (same shape as the safety algorithm but with **Request** instead of Need): repeatedly finish any process whose Request <= Work, add its Allocation to Work; unfinished processes at the end are deadlocked.

## 15. Recovery from deadlock

| Family | Method | Notes |
|---|---|---|
| Process termination | Abort ALL deadlocked processes | Simplest; loses all their work |
| | Abort one at a time (choose by cost: least progress, fewest resources) until the cycle breaks | Re-run detection after each abort |
| | Rollback processes to a safe checkpoint, releasing resources | Needs checkpoints |
| Resource preemption | Take resources from victim processes and give them to others | Victim must be rolled back; risk of **starvation** of victims (fix: pick different victims each time, limit the number of rollbacks) |

---

## 16. Worked Banker's numericals (step by step)

### 16.1 Universal method

```text
1. Compute Need = Max - Allocation for every process.
   SANITY CHECK: every Need cell >= 0; every Allocation cell <= total resources.
2. Set Work = Available, Finish = [false x n].
3. Scan for any unfinished process with Need <= Work (component-wise!).
4. If found: it can finish -> Work = Work + Allocation_i, Finish[i] = true,
   record i in the safe sequence, RESTART the scan from the first process.
5. If none found: stop. If all Finish = true -> SAFE with that sequence;
   else UNSAFE -> the unfinished processes are (potentially) deadlocked.
```

**Tip:** after each completion, restart scanning from P1; a process that failed earlier may pass later. Always write the comparison (e.g., P2 Need (1,2,2) <= Work (3,3,2)) for full marks.

---

### 16.2 Worked Problem A (QB 15 = TA Q3A): safe sequence

System: 5 processes, 3 resource types (A, B, C); Available = (3, 3, 2).

| Process | Allocation (A,B,C) | Max (A,B,C) | Need = Max - Alloc |
|---|---|---|---|
| P1 | (0,1,0) | (7,5,3) | (7,4,3) |
| P2 | (2,0,0) | (3,2,2) | (1,2,2) |
| P3 | (3,0,2) | (9,0,2) | (6,0,0) |
| P4 | (2,1,1) | (2,2,2) | (0,1,1) |
| P5 | (0,0,2) | (4,3,3) | (4,3,1) |

**Note:** the QB sheet prints P3's allocation as (3,0,3), which would make Need = (6,0,-1), an impossible negative. The standard course/original example uses (3,0,2), used here. In the exam, point out such inconsistencies and solve with the corrected value.

**Safety run:**

```text
Work = (3,3,2)

P1: Need (7,4,3) <= (3,3,2)?  A: 7>3  -> NO
P2: Need (1,2,2) <= (3,3,2)?  YES -> P2 finishes.
      Work = (3,3,2)+(2,0,0) = (5,3,2).  Sequence: <P2>
Restart scan:
P1: (7,4,3) <= (5,3,2)?  A: 7>5 -> NO
P3: (6,0,0) <= (5,3,2)?  A: 6>5 -> NO
P4: (0,1,1) <= (5,3,2)?  YES -> P4 finishes.
      Work = (5,3,2)+(2,1,1) = (7,4,3).  Sequence: <P2, P4>
Restart scan:
P1: (7,4,3) <= (7,4,3)?  YES -> P1 finishes.
      Work = (7,4,3)+(0,1,0) = (7,5,3).  Sequence: <P2, P4, P1>
Restart scan:
P3: (6,0,0) <= (7,5,3)?  YES -> P3 finishes.
      Work = (7,5,3)+(3,0,2) = (10,5,5).  Sequence: <P2, P4, P1, P3>
Restart scan:
P5: (4,3,1) <= (10,5,5)? YES -> P5 finishes.
      Work = (10,5,5)+(0,0,2) = (10,5,7).  Sequence: <P2, P4, P1, P3, P5>
```

**Result:** all Finish = true -> the system IS in a safe state.  
**Safe sequence:** `<P2, P4, P1, P3, P5>` (other valid sequences may exist; give one).  
**Throughput-style conclusion:** no deadlock; the Banker would grant normal requests.

---

### 16.3 Worked Problem B (QB 13): can a request be granted?

System: Available = (6,3,4); Allocation: P1(2,1,2), P2(1,0,3), P3(1,1,1), P4(2,0,0); Max: P1(3,2,3), P2(2,2,3), P3(2,2,2), P4(3,1,1). **P2 requests (1,1,0).**

**Step 1: Need matrix.**

| Process | Need |
|---|---|
| P1 | (1,1,1) |
| P2 | (1,2,0) |
| P3 | (1,1,1) |
| P4 | (1,1,1) |

**Step 2: request validity.**

- Request_P2 (1,1,0) <= Need_P2 (1,2,0)? YES.
- Request_P2 (1,1,0) <= Available (6,3,4)? YES.

**Step 3: pretend to grant.**

- Allocation_P2 becomes (2,1,3); Available becomes (5,2,4); Need_P2 becomes (0,1,0).

**Step 4: safety run on the new state.**

```text
Work = (5,2,4)
P1: (1,1,1) <= (5,2,4)? YES -> Work = (7,3,6).  Sequence: <P1>
P2: (0,1,0) <= (7,3,6)? YES -> Work = (9,3,9).  Sequence: <P1, P2>
P3: (1,1,1) <= (9,3,9)? YES -> Work = (10,4,10). Sequence: <P1, P2, P3>
P4: (1,1,1) <= (10,4,10)? YES -> Work = (12,4,10). Sequence: <P1, P2, P3, P4>
```

All finish -> **SAFE**. **Decision: the request CAN be granted** (safe sequence `<P1, P2, P3, P4>`).

---

### 16.4 Worked Problem C (QB 16): another request check

Available = (3,2,2); Allocation: P1(1,0,1), P2(2,1,2), P3(1,1,1); Max: P1(3,2,2), P2(3,2,2), P3(2,2,2). **P3 requests (1,1,0).**

Need: P1(2,2,1), P2(1,1,0), P3(1,1,1).

- Request (1,1,0) <= Need_P3 (1,1,1)? YES. <= Available (3,2,2)? YES.
- Pretend grant: Allocation_P3 = (2,2,1); Available = (2,1,2); Need_P3 = (0,0,0).

Safety run:

```text
Work = (2,1,2)
P1: (2,2,1) <= (2,1,2)?  B: 2>1 -> NO
P2: (1,1,0) <= (2,1,2)?  YES -> Work = (4,2,4).  Sequence: <P2>
P1: (2,2,1) <= (4,2,4)?  YES -> Work = (5,2,5).  Sequence: <P2, P1>
P3: (0,0,0) <= (5,2,5)?  YES -> Work = (7,4,6).  Sequence: <P2, P1, P3>
```

**SAFE** -> the request can be granted immediately (safe sequence `<P2, P1, P3>`).

---

### 16.5 Worked Problem D (QB 14): deadlocked or not?

Available = (2,2,1); Allocation: P1(0,1,0), P2(2,0,0), P3(3,0,3); Max: P1(2,2,1), P2(2,2,2), P3(4,3,4).

Need: P1(2,1,1), P2(0,2,2), P3(1,3,1).

```text
Work = (2,2,1)
P1: (2,1,1) <= (2,2,1)?  YES -> Work = (2,3,1).  Sequence: <P1>
P2: (0,2,2) <= (2,3,1)?  C: 2>1 -> NO
P3: (1,3,1) <= (2,3,1)?  YES -> Work = (5,3,4).  Sequence: <P1, P3>
P2: (0,2,2) <= (5,3,4)?  YES -> Work = (7,3,4).  Sequence: <P1, P3, P2>
```

**SAFE** -> the system is NOT deadlocked; safe sequence `<P1, P3, P2>`.

---

### 16.6 Worked Problem E (QB 7): completion-check variant

P1 holds (1,2,1), requests (1,0,1); P2 holds (2,0,1), requests (0,1,1); P3 holds (1,1,0), requests (1,1,1); Available = (1,1,1).

```text
Work = (1,1,1)
P1: request (1,0,1) <= (1,1,1)?  YES -> P1 finishes, Work = (2,3,2).
P2: request (0,1,1) <= (2,3,2)?  YES -> P2 finishes, Work = (4,3,3).
P3: request (1,1,1) <= (4,3,3)?  YES -> P3 finishes, Work = (5,4,3).
```

All three complete -> **no deadlock**. Suggested allocation order: P1 -> P2 -> P3 (grant in that order and each release feeds the next).

---

### 16.7 Worked Problem F (QB 17): RAG with a cycle but no deadlock

Holdings/requests: P1 holds R1, waits R2; P2 holds R2, waits R3; P3 holds R3, waits R1; P4 holds R2 (second instance), waits nothing.

```text
R1 ---> P1 ---> R2 ---> P2 ---> R3 ---> P3 ---+
 ^                                            |
 |____________________________________________|
 (R2 also assigned to P4, who requests nothing)
```

There IS a cycle: P1 -> R2 -> P2 -> R3 -> P3 -> R1 -> P1.

**But R2 has two instances** (held by P2 and P4). P4 requests nothing, so P4 finishes and releases its R2 instance -> P1 gets R2 and finishes -> R1 freed -> P2 gets R3 and finishes -> R3 and R2 freed -> P3 gets R1 and finishes.

**Result: cycle exists but the system is NOT deadlocked** (multi-instance case: cycle is necessary, not sufficient). If R2 had only one instance, the cycle would mean deadlock.

---

### 16.8 Self-practice set (verify on paper)

| QB # | Task | Hint/answer direction |
|---|---|---|
| 5, 30 | Safe state? Deadlocked processes? | Tables are image-based; apply the method in 16.1 |
| 12 | Safe state, Available (10,5,7) | Treat Available as current vector; validate Need first (Alloc sums to (7,6,6), so Available-as-total is inconsistent: point it out) |
| 31 | Can any process complete? | Same as 16.6 method |
| 6, 35 | Circular wait RAG chains | Single-instance chains: P_i -> R_i -> R_i+1; global ordering breaks the cycle |

---

## 17. Scenario answer frameworks

### 17.1 Smart-city traffic deadlock model (QB 1)

```text
1. Map concepts: intersections = resources; trains/cars = processes;
   green phase = allocation; gridlock = deadlock.
2. Apply prevention: one-way ordering of segment acquisition (numbered resources);
   no U-turns mid-block = no hold-and-wait; adaptive signals break circular waits.
3. Apply avoidance: sensors feed a Banker-style check before admitting a vehicle
   batch into an intersection chain.
4. Apply recovery: traffic police = manual preemption; rerouting = rollback.
```

### 17.2 Peterson's in real-time embedded systems (QB 21)

Use Section 4's limitations list: busy wait burns CPU and adds jitter; memory reordering breaks correctness. Fixes: blocking primitives, memory barriers/atomics (test-and-set, CAS), short critical sections, priority-inheritance mutexes.

### 17.3 Traffic-signal control with semaphores (QB 22)

```text
1. One binary semaphore per direction pair (N-S green vs E-W green are mutex).
2. Counting semaphore models lanes/queue capacity.
3. wait() on entry to the intersection phase; signal() on phase end.
4. Timer + sensor-driven signal() prevents starvation of any direction (bounded wait).
5. All-red clearance interval prevents overlapping critical sections (collisions).
```

### 17.4 Distributed deadlock detection challenges (QB 39)

```text
1. No global state: each node sees only local waits -> need distributed snapshots
   (Chandy-Misra-Haas edge-chasing probes).
2. Phantom deadlocks: stale probes detect cycles that already resolved.
3. Message overhead and latency vs centralized coordinator (single point of failure).
4. Resolution: distributed -> probe-based detection + victim selection by global cost;
   centralized -> coordinator maintains the wait-for graph (simpler, bottleneck).
```

---

## 18. Common exam mistakes

1. Forgetting Need = Max - Allocation and reading Max directly against Available.
2. Not restarting the safety scan from P1 after each completion (misses later-passing processes).
3. Declaring UNSAFE = deadlocked. Unsafe only means deadlock is possible.
4. Granting a request after checking only Available, skipping the safety re-run.
5. Component-wise comparison errors (e.g., comparing only the first resource).
6. Writing Peterson's without `turn = j` (breaks bounded waiting and mutual exclusion proof).
7. Confusing binary semaphore (0/1) with counting semaphore (0..N).
8. In readers-writers, forgetting the first-reader/last-reader logic around `rw_mutex`.
9. Saying a cycle always means deadlock; true only for single-instance resources.
10. Listing deadlock vs starvation differences without examples.
11. In prevention answers, mixing up "eliminate hold" (release before new request) and "eliminate wait" (request all upfront).
12. Skipping the sanity check for negative Need cells caused by typos (flag them like Problem A).

---

## 19. Rapid revision

### 19.1 One-line definitions

| Term | Definition |
|---|---|
| Race condition | Result depends on execution order of concurrent accesses |
| Critical section | Code region accessing shared resources; only one process inside at a time |
| Mutual exclusion | At most one process in its critical section |
| Progress | Entry decision never postponed by irrelevant processes |
| Bounded waiting | Limit on entries between request and grant |
| Peterson's solution | Two-process software mutual exclusion using flag[] and turn |
| Semaphore | Integer primitive accessed only via atomic wait()/signal() |
| Binary semaphore | Values 0/1; one-resource lock |
| Counting semaphore | Values 0..N; resource pool |
| Mutex | Lock with owner concept; unlocked by the locker |
| Monitor | Language-level construct: shared data + operations + one-process-at-a-time |
| Producer-consumer | Bounded buffer coordination via empty/full/mutex semaphores |
| Readers-writers | Concurrent readers, exclusive writers via rw_mutex + read_count |
| Sleeping barber | Barber + N chairs coordination with customers/barber/mutex semaphores |
| IPC | Inter-process communication: shared memory or message passing |
| Pipe / socket | Unidirectional local channel / network communication endpoint |
| RPC | Remote procedure call: call-like network communication |
| Deadlock | Set of processes each waiting for a resource held by another in the set |
| Coffman conditions | Mutual exclusion, hold-and-wait, no preemption, circular wait (all required) |
| Safe state | Some execution order lets every process finish (safe sequence) |
| Banker's algorithm | Avoidance: grant only if the resulting state is safe |
| RAG | Graph of processes/resources with request and assignment edges |
| Wait-for graph | Collapsed RAG (P -> P); cycle = deadlock for single instances |
| Ostrich algorithm | Ignore deadlocks; reboot when they occur |
| Deadlock prevention | Break at least one Coffman condition by design |
| Deadlock detection + recovery | Detect cycles/stuck sets, then abort/rollback/preempt |

### 19.2 Mnemonics

- Critical-section requirements: **M-P-B** = Mutual exclusion, Progress, Bounded waiting.
- Coffman conditions: **M-H-N-C** = "Mutual Hold Never Circles" (Mutual exclusion, Hold and wait, No preemption, Circular wait).
- Handling methods: **I-P-A-D** = Ignorance, Prevention, Avoidance, Detection/recovery.
- Banker's loop: **"Need <= Work -> finish -> return resources"** (repeat until nobody passes).
- Prevention per condition: **Share it, Ask-all/Release-all, Take-it-back, Order-it.**

### 19.3 Cheat sheets

```text
Safety   : Work=Available; find Finish=false & Need<=Work; Work+=Alloc; mark; repeat.
Request  : R<=Need? R<=Available? pretend-grant; safety check; grant or rollback.
RAG      : P->R request; R->P assignment; single-instance cycle <=> deadlock.
Peterson : flag[i]=1; turn=j; wait(flag[j] && turn==j); CS; flag[i]=0.
Reader   : first reader -> wait(rw); last reader -> signal(rw); all under mutex.
```

---

## 20. Practice questions

### 20.1 MCQs

1. A race condition occurs when:
   - A) two processes use different CPUs
   - B) the result depends on execution order of shared-data access
   - C) a process waits for I/O
   - D) memory is full

2. Which is NOT a critical-section requirement?
   - A) mutual exclusion
   - B) progress
   - C) bounded waiting
   - D) deadlock

3. Peterson's solution uses:
   - A) one shared variable
   - B) flag[] and turn
   - C) semaphores only
   - D) hardware locks

4. A counting semaphore initialized to 3 allows how many concurrent holders?
   - A) 1
   - B) 2
   - C) 3
   - D) unlimited

5. In the readers-writers solution, the first reader:
   - A) signals rw_mutex
   - B) waits on rw_mutex
   - C) increments the writer count
   - D) sleeps the writer

6. Which is NOT a Coffman condition?
   - A) mutual exclusion
   - B) circular wait
   - C) preemption allowed
   - D) hold and wait

7. A safe state guarantees:
   - A) no deadlock now and some completion order exists
   - B) deadlock
   - C) starvation
   - D) full utilization

8. Need in Banker's algorithm equals:
   - A) Max + Allocation
   - B) Max - Allocation
   - C) Available - Allocation
   - D) Max - Available

9. In a single-instance RAG, a cycle implies:
   - A) nothing
   - B) starvation
   - C) deadlock
   - D) a safe state

10. Which prevention technique breaks circular wait?
    - A) spooling
    - B) total resource ordering
    - C) rollback
    - D) aging

11. The ostrich algorithm refers to:
    - A) deadlock prevention
    - B) deadlock avoidance
    - C) deadlock ignorance
    - D) deadlock recovery

12. Two processes each wait on the other's semaphore, causing:
    - A) starvation
    - B) deadlock
    - C) race condition
    - D) progress

13. Shared memory IPC needs:
    - A) no synchronization
    - B) application-level synchronization
    - C) network
    - D) sockets

14. In the wait-for graph, an edge P1 -> P2 means:
    - A) P1 runs before P2
    - B) P1 waits for a resource held by P2
    - C) P2 waits for P1
    - D) P1 created P2

15. Recovery by resource preemption risks:
    - A) deadlock
    - B) starvation of victims
    - C) race conditions
    - D) bounded waiting

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Order-dependent outcome |
| 2 | D | Requirements are M, P, B |
| 3 | B | flag[] + turn |
| 4 | C | Value 3 = 3 simultaneous holders |
| 5 | B | First reader locks rw_mutex |
| 6 | C | Deadlock needs NO preemption |
| 7 | A | Safe = completion order exists |
| 8 | B | Need = Max - Allocation |
| 9 | C | Single-instance: cycle <=> deadlock |
| 10 | B | Increasing resource numbering |
| 11 | C | Ignore and reboot |
| 12 | B | Circular semaphore wait |
| 13 | B | Kernel sets it up; app syncs |
| 14 | B | Wait-for edge definition |
| 15 | B | Victims may repeat -> starvation |

---

### 20.2 Short-answer questions

**Q1. Define race condition with one example.**

**Answer:** Concurrent accesses to shared data where the outcome depends on execution order; e.g., two processes both increment A=0 concurrently and the final value becomes 1 instead of 2 (lost update).

---

**Q2. State the three critical-section requirements.**

**Answer:** Mutual exclusion (one process inside at a time), progress (entry decided only by interested processes, without indefinite postponement), bounded waiting (a limit on entries between a request and its grant).

---

**Q3. Differentiate binary and counting semaphores.**

**Answer:** Binary: values 0/1, guards one exclusive resource. Counting: values 0..N, guards a pool of N identical resources (e.g., 2 printers among 5 computers).

---

**Q4. List the four necessary deadlock conditions.**

**Answer:** Mutual exclusion, hold and wait, no preemption, circular wait; all must hold simultaneously.

---

**Q5. What is a safe state?**

**Answer:** A state from which some execution order (safe sequence) lets every process complete within its maximum claim, so deadlock can be avoided by careful granting.

---

**Q6. How does the wait-for graph detect deadlock?**

**Answer:** Collapse P -> R -> P into P -> P edges; with single-instance resources, a cycle in the wait-for graph is equivalent to deadlock.

---

**Q7. Name four IPC methods.**

**Answer:** Pipes, sockets, shared memory, message passing/queues (also semaphores for access control).

---

**Q8. Why can prevention be worse than detection?**

**Answer:** Prevention rules (all-resources upfront, ordered requests, no preemption) reduce utilization and may starve processes; detection pays only when deadlocks actually occur, so for rare deadlocks it preserves concurrency.

---

### 20.3 Long-answer questions

**Q1. Explain Peterson's solution for two-process synchronization and how it ensures mutual exclusion (TA Q4A / QB 26, 36).**

**Answer:** Give the code (Section 4), explain flag[] and turn, then the mutual-exclusion argument (turn holds one value so both cannot pass their while tests), then the M-P-B table.

---

**Q2. What is a semaphore? Binary vs counting? How does it solve readers-writers? (TA Q4B)**

**Answer:** Define semaphore + wait/signal; give the binary-vs-counting table; then the readers-writers code (Section 6.3) explaining first-reader/last-reader rw_mutex logic and the writer-exclusivity guarantee.

---

**Q3. Explain the Producer-Consumer problem with a real-world example and its semaphore solution (QB 24).**

**Answer:** Problem statement + bakery/shelf example; the three semaphores (empty = n, full = 0, mutex = 1) and why the order wait(empty) BEFORE wait(mutex) matters (reversing them can deadlock on a full buffer); the producer/consumer pseudocode.

---

**Q4. Deadlock: system model, four conditions, and handling methods (QB 8, 9).**

**Answer:** Request-use-release model; Coffman conditions table; the four handling methods with one-line trade-offs (Section 11).

---

**Q5. Banker's algorithm: explain the safety algorithm and demonstrate on the TA data (TA Q3A / QB 15).**

**Answer:** Banker analogy, inputs, then reproduce Section 16.2: Need matrix, step-by-step comparisons, Work updates, and the final safe sequence `<P2, P4, P1, P3, P5>` with the conclusion SAFE.

---

**Q6. Can the request be granted? (QB 13-style)**

**Answer:** Follow Section 16.3: validity checks, pretend grant, safety re-run, decision with sequence. State the rule: grant only if the resulting state is safe.

---

**Q7. RAG construction and deadlock determination with a cycle present (QB 17).**

**Answer:** Draw the graph (Section 16.7), identify the cycle, note the second R2 instance held by the idle P4, show the completion cascade, conclude: cycle but NO deadlock; contrast with single-instance behavior.

---

**Q8. Deadlock detection vs prevention - when is detection preferable? (QB 2)**

**Answer:** Rare deadlocks, high prevention cost (utilization loss, starvation risk), cheap detection (wait-for graph scans), recovery cost acceptable; plus a prevention-restrictiveness example.

---

## 21. Glossary

| Term | Meaning |
|---|---|
| Atomic operation | Indivisible operation; cannot be interleaved |
| Busy waiting | Loop consuming CPU while waiting (spinlock) |
| Critical section | Code accessing shared resources |
| Mutex | Mutual-exclusion lock with ownership |
| Monitor | Compiler-enforced package: shared data + synchronized procedures |
| Spooling | Queueing print jobs so the printer becomes sharable |
| Ostrich algorithm | Deadlock ignorance approach |
| Safe sequence | Order in which all processes can complete |
| Unsafe state | No guaranteed completion order (deadlock possible, not certain) |
| Wait-for graph | P -> P graph derived from RAG for single-instance detection |
| Edge chasing | Probe-based distributed deadlock detection (Chandy-Misra-Haas) |
| Rollback | Restore a process to a checkpoint, releasing held resources |
| Victim selection | Choosing which process to abort/preempt (least cost) |
| Phantom deadlock | Detected cycle that has already resolved due to stale information |

---

## 22. Unit 2 checklist

- [ ] Define race condition with the increment example.
- [ ] Recite M-P-B (the three critical-section requirements).
- [ ] Write Peterson's code and give the mutual-exclusion argument.
- [ ] Explain semaphores; differentiate binary vs counting; give the printer-pool example.
- [ ] Solve producer-consumer, dining philosophers, readers-writers, sleeping barber.
- [ ] Describe IPC models and methods; list client-server mechanisms.
- [ ] List the 4 Coffman conditions and deadlock vs starvation.
- [ ] Give prevention tactics for each condition.
- [ ] Run the Banker's safety algorithm: Need matrix -> step-by-step -> safe sequence.
- [ ] Run the request algorithm: validate, pretend-grant, safety re-run, decide.
- [ ] Draw RAGs; apply the single vs multi-instance cycle rule.
- [ ] List recovery methods (termination, rollback, preemption) with starvation note.
- [ ] Solve QB 5, 12, 14, 16, 17, 30, 31 yourself without looking.

---

**Next chapter when you are ready:** Unit 3 - Memory Management (per `os unit 3.pdf` and `Unit III .pdf`).
