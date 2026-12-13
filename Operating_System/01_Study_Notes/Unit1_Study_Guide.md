# OS Unit 1: Process Management - Complete Study Guide
**Course:** 23CSE3004 Operating System | **Semester:** SY SEM-II | **AY 2025-2026**

---

## 📋 SYLLABUS OVERVIEW
**Unit-I Topics:**
- Process definition, concept – system programmer's view vs OS view
- Process States, Process Control Block (PCB)
- Process Creation & Termination (fork, exec, process hierarchy, exit, wait)
- Context switching
- Types of schedulers (long-term, short-term, medium-term)
- Scheduling algorithms: Preemptive vs Non-Preemptive (FCFS, SJF, RR, Priority)

---

## 🎯 KEY CONCEPTS & DEFINITIONS

### 1. What is a Process?
- **Program under execution** — an instance of a program
- **Schedulable/Dispatch unit** (CPU)
- **Unit of execution** (CPU)

### 2. Process as a Data Structure
| Aspect | Description |
|--------|-------------|
| **Representation/Implementation** | How process is stored in memory |
| **Operations** | Create, Schedule, Wait, Suspend, Terminate |
| **Attributes** | Stored in PCB |

### 3. Process Memory Layout (Virtual Address Space)
When a program becomes a process, OS allocates virtual address space divided into logical segments:
- **Text/Code Segment** — executable instructions
- **Data Segment** — global/static variables
- **Heap** — dynamic memory allocation
- **Stack** — function calls, local variables

---

## 📦 PROCESS CONTROL BLOCK (PCB)
**Definition:** Data structure used by OS to manage information about a process. **Without PCB, multitasking is impossible.**

### PCB Components:
| Field | Purpose |
|-------|---------|
| **Pointer** | Stack pointer saved during context switch |
| **Process State** | Current state (New, Ready, Running, Waiting, Exit) |
| **Process ID (PID)** | Unique identifier |
| **Program Counter** | Address of next instruction to execute |
| **Registers** | CPU register values (saved during context switch) |
| **Memory Limits** | Memory management info (base/limit registers, page tables) |
| **List of Open Files** | File descriptors for open files |

### Key PCB Facts:
- **Process Table** = Array of PCBs (one per active process)
- **Context of a process** = Collective contents of PCB
- OS maintains **1 PCB per process**

---

## 🔄 PROCESS STATES

### Preemptive Process States (5 states):
```
NEW → READY → RUNNING → BLOCKED/WAITING → EXIT
            ↑____________↓_______________|
            (Preemption)    (I/O Event)
```

### Non-Preemptive Process States:
- Running process **cannot be forced out** of CPU
- Only leaves CPU via **Termination** or **Waiting** (I/O)

### State Definitions:
| State | Description |
|-------|-------------|
| **New** | Process created, PCB allocated, not in memory yet |
| **Ready** | In memory, waiting for CPU assignment |
| **Running** | Currently executing on CPU (only 1 at a time) |
| **Blocked/Waiting** | Waiting for I/O or event completion |
| **Exit/Terminate** | Finished execution, resources released |

---

## ⚡ PROCESS OPERATIONS
1. **Create** — Space allocation, PCB initialization
2. **Schedule/Run** — Dispatch to CPU
3. **Wait/Block** — I/O request, move to waiting
4. **Suspend/Resume** — Swap to/from disk (medium-term scheduler)
5. **Terminate** — Space deallocation, PCB removal

---

## 🔀 CONTEXT SWITCHING
**Definition:** Saving current running process's CPU register values to its PCB, then loading another process's context into CPU registers.

### When it happens:
- Time slice expires (preemptive)
- Process blocks for I/O
- Interrupt occurs
- Higher priority process arrives

### Overhead:
- Pure overhead — no useful work done
- Saved: PC, registers, memory management info
- **Minimization techniques:** Threaded kernels, fewer registers, fast register save/restore instructions

---

## 📅 PROCESS SCHEDULING — THREE SCHEDULERS

| Scheduler | Role | Queue Managed |
|-----------|------|---------------|
| **Long-term (Job)** | New → Ready (admission control) | **Job Queue** |
| **Short-term (CPU)** | Ready → Running (dispatcher) | **Ready Queue** |
| **Medium-term** | Swapping (suspend/resume) | **Device Queue** (blocked) |

### Multiprogramming Types:
- **Preemptive** — Forceful removal from CPU (time-sharing/multitasking)
- **Non-Preemptive** — Process keeps CPU until termination or voluntary wait

---

## 📊 SCHEDULING TERMINOLOGY
| Term | Formula | Meaning |
|------|---------|---------|
| **Arrival Time (AT)** | — | When process enters ready queue |
| **Burst Time (BT)** | — | CPU time needed for execution |
| **Completion Time (CT)** | — | When process finishes |
| **Turnaround Time (TAT)** | CT - AT | Total time in system |
| **Waiting Time (WT)** | TAT - BT | Time waiting in ready queue |
| **Response Time** | First response - AT | Time to first CPU access |
| **Throughput** | Processes/unit time | System throughput |

---

## 🎲 CPU SCHEDULING ALGORITHMS

### 1. FCFS (First Come First Serve) — **Non-Preemptive**
- Process arriving first gets CPU first
- Tie-breaker: Smaller PID first
- **Pros:** Simple, no starvation, easy queue implementation
- **Cons:** Convoy effect (short processes wait behind long ones), ignores priority/burst time

### 2. SJF (Shortest Job First) — **Non-Preemptive & Preemptive (SRTF)**
- **Non-preemptive:** Pick shortest burst from ready queue
- **Preemptive (SRTF):** If new process arrives with shorter remaining time, preempt
- **Pros:** Minimum average waiting time (non-preemptive), no convoy effect
- **Cons:** Impractical (burst time unknown), starvation for long jobs, no priority support

### 3. Priority Scheduling — **Preemptive & Non-Preemptive**
- Each process has priority; highest priority runs first
- Tie-breaker: FCFS
- **Problem:** Starvation of low-priority processes
- **Solution:** Aging (gradually increase priority of waiting processes)

### 4. Round Robin (RR) — **Preemptive**
- Each process gets **time quantum (Q)** — fixed time slice
- After Q, process preempted, moved to end of ready queue
- **Pros:** Fair, good response time, no starvation
- **Cons:** High context switch overhead if Q too small; degenerates to FCFS if Q too large

---

## 🔢 SCHEDULING CRITERIA (Performance Metrics)
1. **CPU Utilization** — Keep CPU busy (40-90%)
2. **Throughput** — Processes completed per time unit
3. **Turnaround Time** — Minimize (TAT = CT - AT)
4. **Waiting Time** — Minimize (WT = TAT - BT)
5. **Response Time** — Minimize (interactive systems)

---

## 🧮 PRACTICE PROBLEMS FROM QUESTION BANK

### Problem 30: FCFS Scheduling
**Robotic arms:**
- P1: AT=0, BT=10
- P2: AT=2, BT=5
- P3: AT=4, BT=8

**Solution:**
```
Gantt: | P1 (0-10) | P2 (10-15) | P3 (15-23) |
CT: P1=10, P2=15, P3=23
TAT: P1=10, P2=13, P3=19
WT:  P1=0,  P2=8,  P3=11
Avg TAT = 14, Avg WT = 6.33, Throughput = 3/23
```

### Problem 33: Preemptive SJF (SRTF)
- P1: AT=0, BT=7
- P2: AT=2, BT=4
- P3: AT=3, BT=2
- P4: AT=5, BT=6

**Gantt Chart:**
```
Time 0-2: P1 runs (rem=5)
Time 2-3: P2 arrives (BT=4 < P1 rem=5) → P2 runs
Time 3: P3 arrives (BT=2 < P2 rem=3) → P3 runs
Time 5: P3 completes, P4 arrives (BT=6)
Ready: P1(rem=5), P2(rem=3), P4(6) → P2 runs
Time 6: P2 completes
Ready: P1(5), P4(6) → P1 runs
Time 11: P1 completes → P4 runs
Time 17: P4 completes
```

### Problem 37: Round Robin (Q=4)
- P1: AT=0, BT=10
- P2: AT=2, BT=5
- P3: AT=4, BT=8

**Gantt:**
```
0-4: P1(rem=6)
4-8: P2(rem=1) [P2 arrived at 2]
8-9: P2 completes
9-13: P3(rem=4) [P3 arrived at 4]
13-17: P1(rem=2)
17-19: P1 completes
19-23: P3(rem=0) → completes
```

### Problem 39: Priority Scheduling (Lower number = Higher priority)
- P1: AT=0, BT=10, Pri=2
- P2: AT=3, BT=6, Pri=1
- P3: AT=5, BT=8, Pri=3
- P4: AT=7, BT=4, Pri=4

**Non-preemptive:** At t=0, only P1 → runs to completion (10). At t=10, ready: P2,P3,P4 → P2 (pri=1) runs...

**Preemptive:** At t=3, P2 arrives (pri=1 < P1's 2) → P1 preempted, P2 runs...

---

## 💡 HIGH-YIELD EXAM TOPICS (Must Know)

### Theory Questions (CO1):
1. **PCB structure & significance** (Q23)
2. **Process states & transitions** with real-world examples (Q24)
3. **Three schedulers** roles & queues (Q25)
4. **Context switching** importance & overhead minimization (Q26, Q27)
5. **Preemptive vs Non-preemptive** debate with case studies (Q28)
6. **Hybrid scheduling** algorithm design (Q29)
7. **OS Evolution milestones** (Q1)
8. **OS Types** — Batch, Multiprogramming, Time-sharing, Real-time (Q3)
9. **OS Services** with examples (Q4)
10. **System calls** concept & examples (Q5)
11. **Monolithic vs Microkernel** — performance, security, complexity (Q6)
12. **Interrupt handling** with scenario (Q7)
13. **Kernel vs User space** interaction (Q8)
14. **System boot process** (Q9)
15. **Monolithic vs Layered** architecture (Q15)
16. **Batch vs Time-sharing** scheduling (Q17)
17. **Microkernel in safety-critical** systems (Q18)
18. **Real-time vs Time-sharing** efficiency (Q19)

### Numerical Problems (High Probability):
- FCFS calculations (Q30, Q31, Q32)
- SJF (Preemptive & Non-preemptive) — Gantt + AWT, ATAT, Throughput (Q33-Q36)
- Round Robin — Gantt + metrics (Q37, Q38)
- Priority Scheduling — Gantt + metrics (Q39, Q40)

---

## 🎯 EXAM STRATEGY FOR FULL MARKS

### For Theory (10-15 marks each):
1. **Define** → **Explain** → **Example** → **Diagram/Flowchart** → **Pros/Cons**
2. Always draw **state transition diagrams** for process states
3. For architecture questions: **Table comparison** (Monolithic vs Microkernel vs Layered)
4. Use **real-world analogies** (traffic light for synchronization, restaurant for scheduling)

### For Numerical (5-10 marks each):
1. **Write given data** clearly (AT, BT, Priority, Q)
2. **Draw Gantt chart** step by step
3. **Calculate CT, TAT, WT** in table format
4. **Show formulas** and final averages
5. **Throughput = n / (max CT - min AT)**

### Pro Tips:
- ✅ Memorize **PCB components** (7 items)
- ✅ Know **5 process states** cold
- ✅ Practice **all 4 scheduling algorithms** with arrival times
- ✅ Understand **preemptive vs non-preemptive** difference for each algorithm
- ✅ **Convoy effect** = FCFS disadvantage
- ✅ **Starvation** = SJF/Priority disadvantage → **Aging** = solution
- ✅ **Time quantum trade-off** in RR

---

## 📝 QUICK REVISION CHEAT SHEET

| Topic | Key Points to Memorize |
|-------|------------------------|
| **PCB** | Pointer, State, PID, PC, Registers, Memory Limits, Open Files |
| **States** | New, Ready, Running, Waiting, Exit |
| **Schedulers** | LTS: New→Ready, STS: Ready→Running, MTS: Swapping |
| **FCFS** | Non-preemptive, Convoy effect, Simple queue |
| **SJF** | Optimal WT (non-pre), Starvation, Burst time unknown |
| **SRTF** | Preemptive SJF, Min remaining time |
| **Priority** | High/low number = high priority?, Aging prevents starvation |
| **RR** | Time quantum, Preemptive, Fair, Context switch overhead |
| **Context Switch** | Save PCB → Load PCB, Pure overhead |

---

## 🔥 FINAL PRACTICE: Solve These Before Exam
1. Q30, Q31, Q32 — FCFS (3 variations)
2. Q33, Q35 — Preemptive SJF
3. Q34, Q36 — Non-preemptive SJF
4. Q37, Q38 — Round Robin (Q=4, Q=6)
5. Q39, Q40 — Priority (4 & 5 processes)

**Target:** Solve each in < 5 minutes with clean Gantt chart and table.

---

Good luck! You've got this! 🚀