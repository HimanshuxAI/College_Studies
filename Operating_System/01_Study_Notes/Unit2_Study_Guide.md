# OS Unit 2: Process Synchronization & Deadlocks - Complete Study Guide
**Course:** 23CSE3004 Operating System | **Semester:** SY SEM-II | **AY 2025-2026**

---

## 📋 SYLLABUS OVERVIEW
**Unit-II Topics:**
- **Process Synchronization:** Cooperating processes, Race Conditions, Critical Section Problem, Peterson's Solution, Semaphores, Classic Problems (Producer-Consumer, Dining Philosophers, Readers-Writers, Sleeping Barber)
- **IPC:** Shared Memory, Message Passing, Pipes, Sockets, Client-Server Communication
- **Deadlock:** System Model, 4 Conditions, Resource Allocation Graphs, Prevention, Avoidance (Banker's Algorithm), Detection, Recovery

---

## 🎯 PART A: PROCESS SYNCHRONIZATION

### 1. COOPERATING PROCESSES & RACE CONDITIONS

#### Independent vs Cooperative Processes
| Type | Definition | Example |
|------|------------|---------|
| **Independent** | Execution of one doesn't affect others | Calculator, Notepad running separately |
| **Cooperative** | Can affect/be affected by others | Producer-Consumer, Chrome tabs sharing data |

#### Race Condition
> **Definition:** Multiple processes access shared data concurrently; final result depends on **execution order**.

**Classic Example:**
```
Shared variable: count = 0

Process P0:                    Process P1:
count = count + 1              count = count + 1
(Read 0, Inc to 1, Write 1)    (Read 0, Inc to 1, Write 1)

Expected: 2    Actual: 1  ← RACE CONDITION
```

**Why it happens:**
1. **Critical Section** - code accessing shared resource
2. **Preemption** - OS stops process mid-critical-section
3. **No synchronization** - both enter critical section

#### Real-World Examples of Race Conditions:
- **Banking:** Two ATMs withdraw from same account simultaneously
- **Inventory:** Two cashiers sell last item
- **File System:** Two processes write to same file
- **Printer:** Two jobs sent to printer at once

---

### 2. CRITICAL SECTION PROBLEM

#### Requirements for Any Solution:
| Requirement | Meaning |
|-------------|---------|
| **Mutual Exclusion** | Only ONE process in critical section at a time |
| **Progress** | If no process in CS, waiting processes decide who enters next (no infinite postponement) |
| **Bounded Waiting** | Limit on how many times others enter before a waiting process gets turn |

#### Critical Section Structure:
```c
while (true) {
    // ENTRY SECTION - acquire lock
    // CRITICAL SECTION - access shared resource
    // EXIT SECTION - release lock
    // REMAINDER SECTION - other code
}
```

---

### 3. PETERSON'S SOLUTION (Two Processes Only)

#### Variables:
```c
boolean flag[2] = {false, false};  // flag[i] = true means Pi wants to enter CS
int turn = 0;                       // whose turn (0 or 1)
```

#### Process Pi Code (i = 0 or 1, j = 1-i):
```c
flag[i] = true;        // "I want to enter"
turn = j;              // "Your turn first"
while (flag[j] && turn == j) 
    ;                  // busy wait (spinlock)
// CRITICAL SECTION
flag[i] = false;       // "I'm done"
// REMAINDER SECTION
```

#### How It Satisfies Requirements:
| Requirement | How Peterson's Achieves It |
|-------------|---------------------------|
| **Mutual Exclusion** | If both want in, `turn` decides; only one passes while loop |
| **Progress** | If one wants in and other doesn't, it enters immediately |
| **Bounded Waiting** | At most one other entry before your turn (turn alternates) |

#### Limitations:
- Only **2 processes**
- **Busy waiting** (spinlock) wastes CPU
- Requires **atomic read/write** of variables

---

### 4. SEMAPHORES

#### Definition:
> **Semaphore** = Integer variable accessed only via two atomic operations: `wait()` and `signal()`

#### Types:
| Type | Range | Use Case |
|------|-------|----------|
| **Binary Semaphore** | 0 or 1 | Mutual exclusion (mutex) |
| **Counting Semaphore** | 0, 1, 2, ... | Resource counting (e.g., 5 printers) |

#### Operations (Atomic):
```c
wait(S):                    // also called P(), down(), acquire()
    while (S <= 0) ;        // busy wait (or block)
    S = S - 1;

signal(S):                  // also called V(), up(), release()
    S = S + 1;
```

#### Modern Implementation (Blocking, not busy wait):
```c
wait(S):
    S.value--;
    if (S.value < 0) {
        add process to S.queue;
        block();            // context switch, no CPU waste
    }

signal(S):
    S.value++;
    if (S.value <= 0) {
        remove process P from S.queue;
        wakeup(P);          // move to ready queue
    }
```

#### Semaphore as Mutex (Binary):
```c
Semaphore mutex = 1;

Process:
    wait(mutex);
    // CRITICAL SECTION
    signal(mutex);
```

#### Counting Semaphore Example (5 Printers):
```c
Semaphore printers = 5;

Process:
    wait(printers);    // get printer
    // print
    signal(printers);  // release printer
```

---

### 5. CLASSIC SYNCHRONIZATION PROBLEMS

#### 5.1 Producer-Consumer Problem (Bounded Buffer)

**Scenario:** Producer makes items → puts in buffer → Consumer takes items

**Shared Data:**
```c
#define N 10              // buffer size
int buffer[N];
int in = 0, out = 0;      // circular buffer indices

Semaphore mutex = 1;      // protects buffer
Semaphore empty = N;      // counts empty slots
Semaphore full = 0;       // counts filled slots
```

**Producer:**
```c
while (true) {
    produce_item(item);
    wait(empty);          // wait for empty slot
    wait(mutex);          // enter CS
    buffer[in] = item;
    in = (in + 1) % N;
    signal(mutex);        // exit CS
    signal(full);         // one more full slot
}
```

**Consumer:**
```c
while (true) {
    wait(full);           // wait for item
    wait(mutex);          // enter CS
    item = buffer[out];
    out = (out + 1) % N;
    signal(mutex);        // exit CS
    signal(empty);        // one more empty slot
    consume_item(item);
}
```

**Key Point:** Order of `wait()` matters! `wait(empty)` before `wait(mutex)` prevents deadlock.

---

#### 5.2 Readers-Writers Problem

**Rules:**
- Multiple readers can read **simultaneously**
- Writer needs **exclusive access** (no readers, no other writers)

**Variants:**
| Variant | Priority | Starvation Risk |
|---------|----------|-----------------|
| **Readers Preference** | Readers | Writers may starve |
| **Writers Preference** | Writers | Readers may starve |
| **Fair** | FCFS | Neither starves |

**Readers Preference Solution:**
```c
Semaphore mutex = 1;        // protects readcount
Semaphore wrt = 1;          // writer exclusion (binary)
int readcount = 0;

Reader:
    wait(mutex);
    readcount++;
    if (readcount == 1) wait(wrt);  // first reader locks writers
    signal(mutex);
    
    // READ
    
    wait(mutex);
    readcount--;
    if (readcount == 0) signal(wrt); // last reader unlocks writers
    signal(mutex);

Writer:
    wait(wrt);
    // WRITE
    signal(wrt);
```

---

#### 5.3 Dining Philosophers Problem

**Scenario:** 5 philosophers, 5 forks (shared between neighbors). Need 2 forks to eat.

**Deadlock Risk:** All pick up left fork → all wait for right fork → circular wait

**Solutions:**
| Solution | Approach |
|----------|----------|
| **Resource Ordering** | Number forks 1-5; always pick lower number first |
| **Limit Philosophers** | Allow only 4 at table (semaphore = 4) |
| **Asymmetric** | Even: left then right; Odd: right then left |
| **Monitor** | Use monitor with condition variables |

**Asymmetric Solution:**
```c
Philosopher i:
    if (i % 2 == 0) {       // even
        wait(fork[i]);       // left
        wait(fork[(i+1)%5]); // right
    } else {                // odd
        wait(fork[(i+1)%5]); // right
        wait(fork[i]);       // left
    }
    eat();
    signal(fork[i]);
    signal(fork[(i+1)%5]);
```

---

#### 5.4 Sleeping Barber Problem

**Scenario:** Barber shop with 1 barber, N waiting chairs. Barber sleeps if no customers.

**Shared Data:**
```c
Semaphore customers = 0;    // waiting customers
Semaphore barber = 0;       // barber ready
Semaphore mutex = 1;        // protects waiting count
int waiting = 0;
int CHAIRS = N;
```

**Barber:**
```c
while (true) {
    wait(customers);        // wait for customer
    wait(mutex);
    waiting--;
    signal(barber);         // barber ready
    signal(mutex);
    cut_hair();
}
```

**Customer:**
```c
wait(mutex);
if (waiting < CHAIRS) {
    waiting++;
    signal(customers);      // wake barber
    signal(mutex);
    wait(barber);           // wait for barber
    get_haircut();
} else {
    signal(mutex);          // no chairs, leave
}
```

---

## 🎯 PART B: INTER-PROCESS COMMUNICATION (IPC)

### IPC Models

| Model | Mechanism | Pros | Cons |
|-------|-----------|------|------|
| **Shared Memory** | Processes map same physical memory | Fast, no kernel copy | Synchronization needed (race conditions) |
| **Message Passing** | send()/receive() via kernel | Built-in sync, works across network | Slower (kernel copy), complex |

### IPC Methods

| Method | Type | Direction | Use Case |
|--------|------|-----------|----------|
| **Pipe** | Message | Unidirectional (half-duplex) | Parent-child, shell pipelines |
| **Named Pipe (FIFO)** | Message | Unidirectional | Unrelated processes |
| **Shared Memory** | Shared Mem | Bidirectional | High-speed data exchange |
| **Message Queue** | Message | Bidirectional | Structured messages, priority |
| **Socket** | Message | Bidirectional | Network, cross-machine |
| **Semaphore** | Sync | - | Resource coordination |

### Client-Server Communication
| Mechanism | Description |
|-----------|-------------|
| **Sockets** | TCP/UDP, network transparent |
| **RPC (Remote Procedure Call)** | Call remote function like local |
| **Message Passing** | Send/receive messages |
| **Distributed File Systems** | NFS, AFS - shared files |

---

## 🎯 PART C: DEADLOCKS

### 1. DEADLOCK SYSTEM MODEL

**Resources:** R1, R2, ... Rm (each with instances)
**Processes:** P1, P2, ... Pn

**Process Resource Usage:**
1. **Request** - Ask for resource (wait if unavailable)
2. **Use** - Use the resource
3. **Release** - Give back resource

**Deadlock:** Set of processes where each holds a resource and waits for another held by the set.

---

### 2. FOUR NECESSARY CONDITIONS (Coffman Conditions)

| Condition | Description | Prevention Strategy |
|-----------|-------------|---------------------|
| **Mutual Exclusion** | Resource non-sharable (only one process at a time) | Make resources shareable (spooling) |
| **Hold and Wait** | Process holds resource while waiting for another | Request all at once; or release before requesting |
| **No Preemption** | Resources can't be forcibly taken | Allow preemption; if can't get new, release all |
| **Circular Wait** | Cycle of processes waiting for each other | Impose ordering on resource requests |

> **ALL FOUR must hold simultaneously for deadlock.** Break any one → no deadlock.

---

### 3. RESOURCE ALLOCATION GRAPH (RAG)

#### Components:
| Vertex Type | Symbol | Meaning |
|-------------|--------|---------|
| **Process** | Circle (P) | Active process |
| **Resource** | Rectangle (R) | Resource type (dots = instances) |

#### Edges:
| Edge Type | Direction | Meaning |
|-----------|-----------|---------|
| **Assignment Edge** | R → P | Resource allocated to process |
| **Request Edge** | P → R | Process waiting for resource |

#### Deadlock Detection in RAG:
- **Single instance per resource:** Cycle in graph **⇔ Deadlock**
- **Multiple instances:** Cycle **→ Possible deadlock** (not guaranteed)

---

### 4. METHODS FOR HANDLING DEADLOCKS

| Strategy | Approach | Pros | Cons |
|----------|----------|------|------|
| **Ignorance (Ostrich)** | Pretend deadlocks don't happen | Simple, low overhead | System may freeze (Windows, Linux) |
| **Prevention** | Design system so one condition never holds | No deadlocks ever | Low resource utilization, restrictive |
| **Avoidance** | Dynamic checks before allocation (Banker's) | Allows more concurrency | Requires future knowledge (max needs) |
| **Detection & Recovery** | Periodically check, then recover | Flexible | Recovery costly, detection overhead |

---

### 5. DEADLOCK PREVENTION (Break One Condition)

| Condition | Prevention Technique |
|-----------|---------------------|
| **Mutual Exclusion** | Spooling (printers), shareable resources |
| **Hold and Wait** | 1) Request all resources at start (static) 2) Release all before new request |
| **No Preemption** | If process can't get resource → release all held; restart later |
| **Circular Wait** | **Resource Ordering:** Number resources; request only in increasing order |

---

### 6. DEADLOCK AVOIDANCE — BANKER'S ALGORITHM

#### Data Structures:
| Matrix/Vector | Size | Meaning |
|---------------|------|---------|
| **Available** | m | Free instances of each resource type |
| **Max** | n×m | Max demand of each process |
| **Allocation** | n×m | Currently allocated to each process |
| **Need** | n×m | Max - Allocation (remaining need) |
| **Work** | m | Temporary available (for safety algo) |
| **Finish** | n | Boolean: can process finish? |

#### Safety Algorithm (Is state safe?):
```
1. Work = Available
   Finish[i] = false for all i

2. Find i such that:
   Finish[i] == false AND Need[i] <= Work
   If no such i → goto step 4

3. Work = Work + Allocation[i]
   Finish[i] = true
   goto step 2

4. If Finish[i] == true for all i → SAFE
   Else → UNSAFE (deadlock possible)
```

#### Resource Request Algorithm (Process Pi requests Request[i]):
```
1. If Request[i] > Need[i] → ERROR (exceeds max)

2. If Request[i] > Available → WAIT (not enough free)

3. PRETEND allocate:
   Available = Available - Request[i]
   Allocation[i] = Allocation[i] + Request[i]
   Need[i] = Need[i] - Request[i]

4. Run SAFETY ALGORITHM:
   If SAFE → GRANT request (keep changes)
   If UNSAFE → DENY request (rollback changes)
```

---

### 7. DEADLOCK DETECTION

#### Single Instance Resources:
- Build RAG
- Cycle detection (DFS) → Deadlock exists

#### Multiple Instance Resources:
- Similar to Banker's but **no Max matrix**
- Use **Allocation** and **Request** matrices
- Detection Algorithm:
```
Work = Available
Finish[i] = false if Allocation[i] > 0, else true

Find i: Finish[i]==false AND Request[i] <= Work
Work += Allocation[i]
Finish[i] = true

If any Finish[i] == false → DEADLOCK (those processes)
```

---

### 8. DEADLOCK RECOVERY

| Method | Description |
|--------|-------------|
| **Process Termination** | Abort all deadlocked processes (simple, loses work) |
| **Selective Termination** | Abort one at a time until deadlock broken (choose least cost) |
| **Resource Preemption** | Take resource from victim, give to another (starvation risk) |
| **Rollback** | Restore process to checkpoint, release resources |

---

## 🎯 NUMERICAL PROBLEMS FROM QUESTION BANK

### Problem Types to Master:

| Type | QB Questions | Key Skill |
|------|-------------|-----------|
| **Banker's - Safe State** | Q5, Q12, Q14, Q15, Q16, Q30 | Safety Algorithm |
| **Banker's - Request** | Q13, Q16 | Request Algorithm |
| **RAG Construction** | Q6, Q17, Q35 | Draw graph, detect cycle |
| **Resource Allocation Order** | Q6, Q31, Q35 | Prevent circular wait |
| **Semaphore Problems** | Q22, Q24 | Producer-Consumer, Traffic |

---

## 🎯 HIGH-YIELD THEORY QUESTIONS

| QB | Topic | Key Points |
|----|-------|------------|
| Q1 | Deadlock ↔ Traffic analogy | Four conditions map to traffic: mutual exclusion=lane, hold&wait=blocking intersection, no preemption=can't move car, circular wait=gridlock |
| Q2 | Detection vs Prevention | Detection: less restrictive, higher utilization; Prevention: restrictive but guaranteed |
| Q3 | Single vs Multi-instance RAG | Single: cycle=deadlock; Multi: cycle=possible deadlock |
| Q4 | Remove Hold-and-Wait | Request all at once (inefficient) or release before request (starvation risk) |
| Q8 | Deadlock vs Starvation | Deadlock: circular wait, none progress; Starvation: one waits indefinitely while others progress |
| Q9 | System Model | Processes, Resources, Request-Use-Release cycle |
| Q10 | 4 Conditions | Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait |
| Q11 | RAG Components | Process vertex, Resource vertex, Assignment edge, Request edge |
| Q21 | Peterson's in RTOS | Busy waiting bad for RTOS; modify with priority inheritance, bounded spin |
| Q22 | Traffic with Semaphores | Semaphore per direction, mutual exclusion at intersection |
| Q24 | Producer-Consumer | Bounded buffer, 3 semaphores (mutex, empty, full) |
| Q25 | Semaphore Issues | Deadlock (wrong wait order), Starvation (priority inversion), Busy wait |
| Q26 | Peterson's Solution | flag[], turn, busy wait, 2 processes only |
| Q28 | CS Requirements | Mutual Exclusion, Progress, Bounded Waiting |
| Q29 | Race Condition | Concurrent access, order-dependent result, prevent with CS/sync |

---

## 🎯 EXAM STRATEGY FOR UNIT 2

### Numerical (Guaranteed 15-20 marks):
1. **Banker's Safety Algorithm** — Practice until < 5 min
2. **Banker's Request Algorithm** — Step-by-step verification
3. **RAG Drawing** — Clean diagram with labels
4. **Semaphore Trace** — Show wait/signal sequence

### Theory (10-15 marks each):
1. **Peterson's** — Code + how meets 3 requirements
2. **Producer-Consumer** — Problem + 3 semaphores + code
3. **Readers-Writers** — Readers preference code
4. **Dining Philosophers** — Deadlock + 3 solutions
5. **Banker's Algorithm** — Data structures + safety algo steps
6. **Deadlock Prevention** — 4 conditions + how to break each
7. **RAG** — Components + deadlock detection (single vs multi)
8. **IPC** — Shared memory vs message passing + methods

---

## 📝 QUICK REVISION CARD (Unit 2)

```
╔══════════════════════════════════════════════════════════════════╗
║                  UNIT 2 — EXAM CHEAT SHEET                       ║
╠══════════════════════════════════════════════════════════════════╣
║ Race Condition: Concurrent access, order-dependent result        ║
║ Critical Section: Mutual Exclusion, Progress, Bounded Waiting    ║
║ Peterson's: flag[2], turn, busy wait, 2 processes only          ║
║ Semaphore: wait(S): S--; if S<0 block. signal(S): S++; if S<=0 wake║
║ Binary Semaphore = Mutex (0/1). Counting = Resource count       ║
║ Producer-Consumer: mutex, empty=N, full=0                        ║
║ Readers-Writers: readcount, mutex, wrt (readers preference)     ║
║ Dining Philosophers: 5 forks, asymmetric/limit/ordering         ║
║ Sleeping Barber: customers, barber, mutex, waiting count        ║
║ Deadlock 4 Conditions: ME, H&W, No Preempt, Circular Wait       ║
║ Prevention: Break ONE condition (ordering, all-at-once, etc.)   ║
║ Avoidance: Banker's - Max, Alloc, Need, Avail, Safety Algo      ║
║ RAG: Circle=Process, Rect=Resource, R→P=Assign, P→R=Request    ║
║ Single instance: Cycle = Deadlock. Multi: Cycle = Possible      ║
║ Detection: Work=Avail, Finish=false, find Request<=Work         ║
║ Recovery: Terminate, Preempt, Rollback                          ║
║ IPC: Shared Mem (fast, need sync) vs Msg Pass (slow, built-in)  ║
╚══════════════════════════════════════════════════════════════════╝
```