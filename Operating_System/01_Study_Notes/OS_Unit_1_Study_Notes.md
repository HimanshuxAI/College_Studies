# Unit 1: Introduction to Operating Systems and Process Management

**Course:** 23CSE3004 - Operating System  
**Unit:** I - Introduction to OS + Process Management  
**Course outcome focus:** CO1  
**Prepared from:** `Unit I_A.pptx.pdf` (104 pages), `UNIT-I_B.pptx.pdf` (54 pages), `Unit I QB.pdf` (40 questions), and the TA-II sample paper.

---

## 0. How to use these notes

1. Read Sections 1-9 for OS fundamentals and Sections 10-18 for process management.
2. Learn the two exam tables cold: **monolithic vs microkernel** (Q1B) and the **algorithm comparison table**.
3. Master the numerical method in Section 19. The TA paper gives 5 marks for one Gantt chart + metrics.
4. Solve every scheduling numerical yourself on paper. Reading solutions is not enough.
5. Use Section 22 for revision and Section 23 for practice.

**Exam pattern signal (TA-II sample):** Unit 1 offers a choice: theory (evolution of OS, monolithic vs microkernel, each 5 marks) OR numericals (FCFS and Round Robin, 5 marks each). Prepare both tracks. Numericals require: Gantt chart, CT/TAT/WT table, average TAT, average WT, and throughput.

---

# PART A: INTRODUCTION TO OPERATING SYSTEMS

## 1. Evolution of operating systems

### 1.1 Milestone timeline

| Period | Milestone | Impact |
|---|---|---|
| 1940s-1950s | No OS, manual programming | Programmers operated hardware directly |
| 1950s-1960s | Batch processing | Automation of job execution; JCL introduced |
| 1960s | Multiprogramming | Better CPU utilization |
| Late 1960s-1970s | Time-sharing | Interactive multi-user computing |
| 1970s-1980s | Real-time and distributed systems | Deadline-driven and multi-machine computing |
| 1980-1990 | PCs and GUIs | Mainstream personal computing |
| 1990s-present | Multitasking and mobile OS | Smartphone and embedded dominance |

### 1.2 The five generations (with hardware drivers)

| Generation | Hardware | OS development | Examples | Drawbacks |
|---|---|---|---|---|
| 1st (1940-1950) | Vacuum tubes, magnetic drums | None; serial processing, machine language | ENIAC, UNIVAC | Bulky, tubes burned out, heat, expensive |
| 2nd (1950-1960) | Transistors | Batch systems, JCL; COBOL/FORTRAN appear | IBM 701, IBM 7090 | Overheating, maintenance issues |
| 3rd (1960-1979) | Integrated circuits | Multiprogramming + time-sharing; UNIX, OS/360; file systems, device drivers, memory management | IBM System/360 | Complex, costly machines |
| 4th (1980-1990) | Microprocessors | GUIs; distributed systems; networking | MS-DOS, Windows 1.0/2.0, Mac | Software piracy, hardware limits |
| 5th (2000-present) | Mobile/embedded, cloud | Mobile OS, virtualization, cloud, security focus | Linux, Windows 10, Android, iOS | Security threats, energy demands |

**Exam line (TA Q1A):** each generation's OS responded to hardware advances and user needs: serial processing -> batch automation -> multiprogramming for CPU use -> time-sharing for interaction -> GUIs for usability -> mobile/virtual/cloud for everywhere computing.

---

## 2. What is an operating system?

### 2.1 Definitions (write all three in exams)

1. **Interface definition:** An OS is system software that acts as an interface between the user and the computer hardware.
2. **Resource definition:** An OS is a collection of programs that manages all computer resources (CPU, memory, devices, files).
3. **Intermediary definition:** An OS is a program acting as an intermediary between the user and hardware, serving as a **resource allocator** (allocates resources) and a **control program** (controls execution of user programs and I/O devices).

Examples: UNIX, Linux, Windows, MS-DOS, macOS.

### 2.2 The four components of a computer system

| Component | Role | Examples |
|---|---|---|
| Hardware | Basic computing resources | CPU, memory, I/O devices |
| Operating system | Controls and coordinates hardware use among applications/users | Kernel + system programs |
| Application programs | Use system resources to solve user problems | Browser, database, games |
| Users | People, machines, or other computers | You, servers, other PCs |

### 2.3 Characteristics of an OS

- Scheduling (allocates CPU to processes)
- Memory management
- Security (access control, monitoring)
- Device management (I/O control)
- File management (store, organize, manage files/directories)
- Interaction with different software

### 2.4 Goals of an OS

| Goal | Meaning |
|---|---|
| Convenience | Makes the computer easy and intuitive to use |
| Efficiency | Maximizes resource utilization and performance |
| Portability | Runs on different hardware with minimal modification |
| Reliability | Operates consistently with minimal failures |
| Scalability | Handles growing workloads |
| Robustness | Stays stable under unexpected inputs and failures |

### 2.5 Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| User-friendly GUI (no complex commands) | Expensive |
| Resource sharing between programs | Single point of failure: OS crash halts everything |
| Data protection (passwords, biometrics, authentication) | Highly complex to build/maintain |
| Multitasking | Virus/malware threats |
| Source of computing (input, processing, output) | Fragmentation; consumes CPU/memory/storage itself; learning curve when switching OS |

---

## 3. Services of an OS

| Service | What it does |
|---|---|
| Resource management | Allocates memory, CPU time, and hardware among programs |
| Process management | Starts, stops, schedules processes; allocates resources to them |
| Memory management | Manages primary memory; optimizes usage |
| Security | Access controls, encryption, secure environment |
| Job accounting | Tracks time and resources used by jobs/users |
| File management | Creates, deletes, organizes files and directories |
| Device management | Manages I/O devices via drivers and interfaces |
| Networking | Connections, protocols, resource sharing over networks |
| User interface | GUI, CLI, or both |
| Backup and recovery | Protects data against failures and disasters |
| Virtualization | Multiple OS/applications on one physical machine |

---

## 4. Types of operating systems

### 4.1 Serial processing (pre-OS baseline)

- No OS; the user/programmer operated the console (lights, switches, input device, printer) manually.
- One task at a time; next task begins only after the current one finishes.
- Drawbacks: time-consuming, CPU idle for long periods, no interaction between user and running job.

### 4.2 Batch OS

Multiple users submit jobs that are grouped and executed without user interaction; an operator loads batches sequentially (JCL managed jobs in 2nd-generation systems).

| Advantages | Disadvantages |
|---|---|
| Multiple users share the system | No user-job interaction |
| Very little idle time | Hard to debug |
| Easy to manage large repeated work | One failed job delays others for unknown time |
| | High turnaround time; difficult to give priority |

Examples: payroll systems, bank statements.

### 4.3 Multiprogramming OS

Multiple processes stay in main memory; when the running process blocks (e.g., for I/O), the CPU switches to another ready process. Goal: maximum CPU utilization.

| Advantages | Disadvantages |
|---|---|
| Better CPU utilization and throughput | Requires scheduling algorithms |
| Reduced response time | Long jobs may wait when many jobs exist |
| | Memory management needed (all tasks in RAM) |

### 4.4 Time-sharing (multitasking) OS

Each task gets a **quantum** (time slice); the OS switches to the next task when the quantum ends. Users interact concurrently with one system.

| Advantages | Disadvantages |
|---|---|
| Equal opportunity for every task | Consistency challenges |
| Reduced CPU idle time | Security/integrity risks between user programs |
| Resource sharing among users | Context-switching overhead |
| Concurrent work; better user experience | |

Examples: UNIX, Linux, IBM VM/CMS, Windows NT/2000 Server.

### 4.5 Multiprocessing OS

Multiple CPUs in one system share the workload; a job is divided, executed in parallel, and results are combined.

| Advantages | Disadvantages |
|---|---|
| Increased throughput and response time | Complexity raises development/maintenance cost |
| Efficient resource utilization | Resource contention can cause delays |
| Improved scalability | Synchronization overhead |

vs single-processor systems: less throughput, no fault tolerance, performance degrades with load. Examples: Linux, UNIX, Windows, macOS.

### 4.6 Network OS

Connects multiple computers/devices over a LAN for file and resource sharing, managed from a server.

Advantages: centralized management, resource sharing, security, remote access.
Disadvantages: complexity, cost, needs trained administrators, compatibility issues, maintenance.

Examples: Windows Server 2003/2008, UNIX, Linux, Novell NetWare, Mac OS X, BSD.

### 4.7 Distributed OS

Multiple autonomous, physically separated computers connected by a network run distributed system software; they share resources and files and cooperate on tasks. Two forms: **client-server** and **peer-to-peer**.

| Advantages | Disadvantages |
|---|---|---|
| One node's failure does not stop others (independence) | Main network failure stops communication |
| Load on the host reduces | No well-defined development language |
| Resource sharing makes computation fast and durable | Expensive; not readily available |

Centralized systems (contrast): single point of control, scalability issues, single point of failure, no fault tolerance, performance degrades with load. Examples: Solaris, DYNIX, Ubuntu, Linux.

### 4.8 Real-time OS

An OS that guarantees computation within deadlines; used when correctness depends on timing.

| Type | Guarantee | Examples |
|---|---|---|
| Hard real-time | Missing a deadline = system failure | Airbag controllers, pacemakers, flight control |
| Soft real-time | Missing a deadline degrades quality but survives | Video streaming, online gaming, ATM |

Advantages: predictable timing, priority-driven, efficient for dedicated devices. Disadvantages: costly to design, limited task set, complex validation.

### 4.9 Embedded OS

A specialized OS combined with hardware to perform dedicated tasks in non-computer devices (appliances, automobiles, medical devices, industrial machines); built on microcontrollers with memory and I/O interfaces. Reactive operation.

| Advantages | Disadvantages |
|---|---|
| Low cost and small size | Limited processing power (resource constraints) |
| Effective for the dedicated task | Fixed functionality; hard to upgrade |
| Real-time operation; low power | Development complexity and cost |
| Improves product quality; portable | Scalability, maintenance, support issues |

Examples: FreeRTOS, VxWorks, eCos, mbed OS, MicroC/OS-II.

### 4.10 Types comparison (exam-ready)

| Type | Key idea | Interaction | Best example use |
|---|---|---|---|
| Batch | Grouped jobs, no interaction | None | Payroll |
| Multiprogramming | CPU switches when a job blocks | None | Mainframe throughput |
| Time-sharing | Quantum-based switching | Interactive, multi-user | University servers |
| Multiprocessing | Several CPUs share work | Interactive | Scientific computing |
| Network | Server-centric LAN sharing | Interactive | Office networks |
| Distributed | Many autonomous nodes cooperate | Interactive | Cloud clusters |
| Real-time | Deadline guarantees | Reactive | Airbag, pacemaker |
| Embedded | Dedicated device control | Reactive | Washing machine, car ECU |

---

## 5. OS structures

### 5.1 Simple structure

- Earliest design; no clean separation of functionality; interface and levels are mixed (MS-DOS on the 8088, which had no dual-mode protection).
- Layout: ROM BIOS device drivers (hardware layer) at the bottom; application programs at the top can access hardware directly.
- Advantages: simple to develop, better application performance.
- Disadvantages: less secure; if a user application fails, the whole OS fails; poorly structured.

### 5.2 Monolithic structure

The entire OS (file management, memory management, process scheduling, device drivers) is packed into one kernel level; system calls form the interface between user programs and kernel services. Used by UNIX.

| Advantages | Disadvantages |
|---|---|
| Faster execution: direct access to all services in one address space | One component's failure can crash the entire system |
| Simple, easy to implement; less code overall | Slower development; hard to debug |
| Quick in-memory operation | Difficult to add new functionality |

Examples: Linux, BSD, Solaris, DOS, OpenVMS.

### 5.3 Layered structure

Functionality is divided into layers (layer 0 = hardware, layer N = user interface); each layer uses only services of lower layers. Created to improve monolithic and simple structures. Example: Windows NT.

| Advantages | Disadvantages |
|---|---|
| Modularity; well-defined structure | Complex, careful implementation |
| Easy debugging (errors localize to a layer) | Slower execution (requests traverse layers) |
| Easy updating of individual layers | Communication overhead between adjacent layers |
| No direct hardware access from user layers | Defining layers precisely is hard |

### 5.4 Microkernel structure

Only essential services (IPC, basic scheduling, basic memory management) stay in kernel mode; non-essential services (file systems, drivers) run in user mode as servers. The kernel's main function is **message passing** between clients and services. User and kernel services live in separate address spaces. Example: macOS (Mach-based), QNX, MINIX.

| Advantages | Disadvantages |
|---|---|
| Portable across platforms | Complex to design (modular structure) |
| Small kernel: easier to test and verify | If the kernel itself fails, the system collapses |
| One service's failure does not crash the kernel | Message-passing overhead lowers performance |
| Easy to extend with new services | Costly to develop |

### 5.5 Monolithic vs microkernel (TA Q1B: performance, security, complexity)

| Aspect | Monolithic | Microkernel |
|---|---|---|
| Kernel size | Large: all OS services inside kernel | Small: only IPC, scheduling, basic memory |
| Performance | High: direct function calls, no message overhead | Lower: user-kernel communication via message passing |
| Security/reliability | Weak: one driver bug can crash the whole kernel | Strong: services isolated; a driver crash does not kill the kernel |
| Complexity of design | Simpler to build initially, harder to extend/debug | Complex to design, but easier to extend, test, and maintain |
| Code in kernel mode | Everything | Minimum essential |
| Examples | Linux, UNIX, Solaris | macOS (Mach), QNX, MINIX |

**Exam line:** monolithic trades reliability and extensibility for raw speed; microkernel trades some speed (message passing) for isolation, security, and modularity, which is why safety-critical systems (aerospace, medical) prefer microkernels.

---

## 6. System calls and system programs

### 6.1 What a system call is

A **system call** is the programmed interface through which a user process requests a service from the OS kernel (e.g., opening a file, allocating memory, creating a process). The program calls a library stub that places parameters in registers, executes a **trap** instruction to switch to kernel mode, the kernel dispatches to the handler, executes, and returns control + status to user mode.

### 6.2 Five categories of system calls

| Category | Purpose | Example calls |
|---|---|---|
| Process control | Direct processes | create, load, abort, end, execute, terminate, wait |
| File management | Handle files | create, delete, open, close, read, write |
| Device management | Deal with devices | request, release, read, write, get/set device attributes |
| Information maintenance | Maintain info | get/set time or date, get/set system data, getpid |
| Communication | Exchange data | create/delete connection, send, receive, status |

### 6.3 Performance impact (QB Q16)

Every system call costs a mode switch (user -> kernel -> user), register save/restore, and validation. Frequent calls add overhead. Alternatives/mitigations: batched calls (writev), memory-mapped I/O instead of read/write loops, shared memory instead of message passing, vDSO-style in-user-mode fast paths, syscall caching. Trade-off: alternatives reduce protection or flexibility.

### 6.4 System programs

Software that works with the OS to manage hardware and resources; they sit between the user interface and system calls, providing convenient program development and execution. Examples: OS itself, device drivers, middleware, utilities, networking systems, web/backup servers, language interpreters.

---

## 7. Interrupts and interrupt handling

**Definition:** an interrupt is a signal emitted by a hardware device or a program that makes the OS stop the current work, figure out what happened, and respond. It temporarily pauses or terminates the current service/process.

### IRQ lifecycle (7 steps, draw as flowchart)

```text
[Device/program raises IRQ]
        |
        v
[1. Interrupt raised (I/O or system interrupt)]
        |
        v
[2. Save current state: registers + program counter]
        |
        v
[3. Identify interrupt via interrupt vector table]
        |
        v
[4. Control shifts to interrupt handler in kernel space]
        |
        v
[5. ISR performs the required tasks]
        |
        v
[6. Restore saved state of interrupted process]
        |
        v
[7. Control returns; normal execution resumes]
```

Practical scenario: while a document prints, a keyboard key press raises an interrupt; the CPU saves the print job's state, the vector table routes control to the keyboard handler, the ISR reads the key into the buffer, state is restored, and printing continues.

---

## 8. Kernel space and user space

| Aspect | User space | Kernel space |
|---|---|---|
| Mode bit | 1 (user mode) | 0 (kernel/supervisor mode) |
| Who runs | Application programs, system utilities | Kernel: process/memory/device/file management, ISRs |
| Privileges | Restricted: no direct hardware or other process memory | Full hardware access; privileged instructions allowed |
| Crash effect | One application crashes; OS survives | Kernel crash = system crash |
| Transition | Into kernel via system calls, interrupts, or traps | Back via interrupt return (iret) |

**Interaction flow (QB Q8):** application -> library stub -> trap (mode switch to kernel) -> kernel validates and executes service -> results + mode switch back -> application continues. This dual mode protects hardware and processes from faulty/malicious user code.

---

## 9. System boot, OS generation, and virtual machines

### 9.1 Booting

**Booting** is the process that loads the OS from secondary storage into main memory when the computer powers on, making it operational.

**POST (Power-On Self-Test):** the initial diagnostic run at power-on; checks CPU, memory, storage, and peripherals; reports errors via messages/beep codes; on success, the loader proceeds to load the OS.

| Type | When | Behavior |
|---|---|---|
| Cold/hard boot | Computer fully powered off | Full POST; initializes all hardware; loads OS from scratch |
| Soft/warm boot | Restart command or key combo | Skips some hardware initialization (power stays on); faster |

### 9.2 OS generation

The OS is generated (configured/built) for a specific site/hardware: selecting kernel components, device drivers, and system parameters, then compiling/linking or configuring a prebuilt kernel (e.g., Linux kernel compilation, Windows hardware abstraction setup).

### 9.3 Virtual machine

A VM is an **emulation of a computer system**: it presents the interface of physical hardware and runs its own OS, implemented via specialized software (hypervisors such as VMware/VirtualBox), hardware support, or both. Benefits: multiple OS environments on one machine, isolation, testing, efficient resource use.

---

# PART B: PROCESS MANAGEMENT

## 10. The process concept

### 10.1 Definitions

- A **process** is a program under execution; an instance of a program.
- It is the unit of execution and the schedulable/dispatch unit for the CPU.
- Program = passive file on disk; process = active entity with resources and state.

### 10.2 Three views of a process (syllabus)

| View | What it sees |
|---|---|
| User view | A running application (e.g., the browser you opened) |
| System programmer's view | An executable image laid out in memory segments plus CPU state |
| OS view | An entry in the process table: a PCB holding state, PID, registers, resources |

### 10.3 Process in memory (virtual address space)

```text
High addresses
+------------------+
|      Stack       |  function calls, local variables (grows down)
|        |         |
|        v         |
+------------------+
|       (free)     |
|        ^         |
|        |         |
+------------------+
|       Heap       |  dynamic allocation (grows up)
+------------------+
|       Data       |  global/static variables
+------------------+
|      Text        |  executable code (read-only)
+------------------+
Low addresses
```

### 10.4 Process as a data structure

- **Representation:** virtual address space + PCB entry.
- **Operations:** create, schedule/run, wait/block, suspend/resume, terminate.
- **Attributes:** all state kept in the PCB.

---

## 11. Process Control Block (PCB)

**Definition:** a data structure the OS uses to store all information about a process, needed to manage, schedule, and execute it. **Without the PCB, multitasking is impossible.**

| Field | Purpose |
|---|---|
| Pointer | Stack pointer saved on state switch to retain the process position |
| Process state | New / Ready / Running / Waiting / Exit |
| Process number (PID) | Unique identifier |
| Program counter | Address of the next instruction to execute |
| Registers | Saved CPU register values when the time slice expires |
| Memory limits | Memory-management info (base/limit, page tables) |
| List of open files | File descriptors opened by the process |

Key facts:

- OS maintains **one PCB per process**; the **process table** is an array of PCBs for all active processes.
- The collective contents of a PCB = the **context** of the process.
- Advantage of process table: easy tracking, scheduling, management. Cost: extra memory and slower operations.

---

## 12. Process operations and multiprogramming modes

Operations: **create** (allocate space, make PCB), **schedule/run** (dispatch), **wait/block** (I/O or event), **suspend/resume** (swap out/in), **terminate** (free space, remove PCB).

| Mode | Behavior |
|---|---|
| Preemptive | The OS can forcibly remove a running process from the CPU (time-sharing/multitasking) |
| Non-preemptive | Once on the CPU, a process leaves only voluntarily: by terminating or waiting for I/O |

---

## 13. Process states

### 13.1 Five states (preemptive model)

| State | Description |
|---|---|
| New | Process created, PCB allocated, not yet in main memory |
| Ready | In memory, waiting for the CPU |
| Running | Executing on the CPU (only one process at a time) |
| Blocked/Waiting | Cannot continue; waiting for I/O or an event |
| Exit/Terminate | Finished or stopped; OS releases it and removes it from memory |

```text
        admit                dispatch
 NEW ---------> READY <---------------> RUNNING ---------> EXIT
                  ^    preempt (time slice)|   |
                  |                        |   | I/O or event wait
                  |   I/O complete         v   v
                  +------- BLOCKED <-------+
```

Transitions to memorize:

- New -> Ready: admitted, loaded.
- Ready -> Running: dispatched by the short-term scheduler.
- Running -> Ready: preempted (time slice ends, higher priority arrives).
- Running -> Blocked: requests I/O or waits for an event.
- Blocked -> Ready: I/O/event completes.
- Running -> Exit: finishes or is killed.

### 13.2 Non-preemptive variant

Same states, but no Running -> Ready preemption transition: a running process exits only to Blocked or Exit.

Note: PCBs exist in Running, Ready, and Waiting states; in all three the process is in main memory.

---

## 14. Process creation and termination: fork, exec, wait, exit (standard Unix model; syllabus topic)

| Call | What it does |
|---|---|
| `fork()` | Creates a child by duplicating the parent: child gets a copy of the address space (copy-on-write), its own PID, and a copy of the PCB. Returns 0 to the child, child's PID to the parent, -1 on error |
| `exec()` | Replaces the current process image with a new program; same PID, new code. Used after fork to make the child run a different program |
| `wait()` | Parent blocks until a child terminates; collects the child's exit status and lets the OS free the child's PCB |
| `exit()` | Terminates the calling process, releases resources, sets an exit status for the parent |

**Process hierarchy:** every process has a parent; children form a tree rooted at init (PID 1). A shell forks, the child execs your command, the shell waits; when the command exits, the shell resumes.

| Situation | Name | What happens |
|---|---|---|
| Child terminated, parent has not called wait | **Zombie** | Child's PCB entry lingers holding the exit status until reaped |
| Parent terminated first | **Orphan** | Child is re-parented to init, which reaps it eventually |

---

## 15. Context switching

**Definition:** saving the current running process's CPU register values into its PCB, then loading another process's context into the CPU registers.

When it happens:

- time slice expires (preemptive),
- process blocks for I/O,
- interrupt occurs,
- higher-priority process becomes ready.

Overhead: **pure overhead**, meaning no useful user work happens during the switch; the cost includes saving/restoring PC and registers, memory-management info, cache pollution, and pipeline flush.

Minimization techniques: threaded kernels, fewer registers to save, hardware support for fast save/restore, choosing larger quanta (fewer switches per second), batching system work.

---

## 16. Schedulers and queues

| Scheduler | Moves process | Queue it feeds | Speed/frequency |
|---|---|---|---|
| Long-term (job) | New -> Ready (admission control) | Job queue (all new processes) | Slow; runs rarely; controls degree of multiprogramming |
| Short-term (CPU) | Ready -> Running (dispatches) | Ready queue | Fast; runs every few ms |
| Medium-term | Ready <-> Suspended (swapping) | Suspended/device queues | Occasionally; frees memory by swapping processes out |

Queues: **job queue** (new processes), **ready queue** (ready processes), **device queue** (blocked processes waiting for each device).

---

## 17. CPU scheduling: terminology and criteria

### 17.1 Core formulas (memorize)

| Term | Meaning | Formula |
|---|---|---|
| Arrival Time (AT) | When the process enters the ready queue | - |
| Burst Time (BT) | CPU time required to execute | - |
| Completion Time (CT) | When execution finishes | - |
| Turnaround Time (TAT) | Total time in the system | **TAT = CT - AT** |
| Waiting Time (WT) | Time waiting in the ready queue | **WT = TAT - BT** |
| Response Time | Arrival to first CPU access | first response - AT |
| Scheduling length | Span of the schedule | max(CT) - min(AT) |
| Throughput | Processes per unit time | n / total time |

### 17.2 Scheduling criteria (optimize these)

1. CPU utilization (keep CPU busy, 40-90%),
2. throughput (maximize),
3. turnaround time (minimize),
4. waiting time (minimize),
5. response time (minimize, interactive systems).

---

## 18. Scheduling algorithms

### 18.1 FCFS (First Come, First Serve) - non-preemptive

The process that requests the CPU first gets it first; ties break to the smaller PID.

- Advantages: simple, easy queue implementation, no starvation.
- Disadvantages: ignores priority/burst time; suffers the **convoy effect** (short processes wait behind one long process).
- Real-world analogs: billing counters, ticket queues, banking, toll booths.

### 18.2 SJF (Shortest Job First) - non-preemptive

Among available processes, the smallest burst time runs first; ties break by FCFS.

- Advantages: minimum average waiting time among non-preemptive algorithms; better throughput in continuous execution; no convoy effect.
- Disadvantages: burst time is unknown in advance (impractical to implement exactly); starvation of long jobs; no priorities; poor response time for long jobs.

### 18.3 SRTF (Shortest Remaining Time First) - preemptive SJF

If a new process arrives with a burst shorter than the running process's **remaining** time, the CPU preempts. Gives the provably minimum average waiting time but the most preemptions.

### 18.4 Priority scheduling - preemptive or non-preemptive

Highest-priority process runs first; ties break by FCFS. Lower number = higher priority (course convention).

- Problem: **starvation** of low-priority processes.
- Solution: **aging** (gradually raise the priority of waiting processes).

### 18.5 Round Robin (RR) - preemptive

Each process runs at most one **quantum (time slice)**; if unfinished, it is preempted and re-queued at the tail.

- Advantages: fair, good response time, no starvation.
- Disadvantages: many context switches if quantum is small; degenerates to FCFS if quantum is too large.

### 18.6 Algorithm comparison table (exam-ready)

| Criterion | FCFS | SJF | SRTF | Priority | RR |
|---|---|---|---|---|---|
| Mode | Non-preemptive | Non-preemptive | Preemptive | Both | Preemptive |
| Selection key | Arrival order | Shortest burst | Shortest remaining | Highest priority | Quantum rotation |
| Starvation | No | Yes (long jobs) | Yes (long jobs) | Yes (low priority; fix with aging) | No |
| Convoy effect | Yes | No | No | Possible | No |
| Best metric | Fairness | Min avg WT | Min avg WT | Urgency | Response time |
| Overhead | Lowest | Low | High (preemptions) | Medium | High (context switches) |

---

## 19. Solving scheduling numericals (method + worked solutions)

### 19.1 Universal method

```text
1. Sort events by time; build the Gantt chart slice by slice.
   Non-preemptive: at each completion, pick by the algorithm's key among ARRIVED processes.
   Preemptive: at each arrival AND each completion, compare by the key; switch if the new/other process wins.
2. Read CT for each process from the Gantt.
3. TAT = CT - AT   (for every process)
4. WT  = TAT - BT
5. Average TAT = sum(TAT)/n ; Average WT = sum(WT)/n
6. Throughput = n / (max CT - min AT)   [total scheduling length]
```

---

### 19.2 Worked Problem A (QB 30, TA Q2A): FCFS

Smart factory robotic arms: P1 (AT=0, BT=10), P2 (AT=2, BT=5), P3 (AT=4, BT=8).

**Gantt chart:**

```text
| P1 | P2 | P3 |
0    10   15   23
```

FCFS runs P1 (arrived first) to completion, then P2, then P3.

| Process | AT | BT | CT | TAT = CT-AT | WT = TAT-BT |
|---|---|---|---|---|---|
| P1 | 0 | 10 | 10 | 10 | 0 |
| P2 | 2 | 5 | 15 | 13 | 8 |
| P3 | 4 | 8 | 23 | 19 | 11 |

- Average TAT = (10+13+19)/3 = **14 ms**
- Average WT = (0+8+11)/3 = **6.33 ms**
- Throughput = 3/23 = **0.13 processes/ms**

---

### 19.3 Worked Problem B (QB 33): Preemptive SJF (SRTF)

P1 (AT=0, BT=7), P2 (AT=2, BT=4), P3 (AT=3, BT=2), P4 (AT=5, BT=6).

**Event-by-event reasoning:**

```text
t=0: only P1 -> P1 runs.
t=2: P2 arrives. P1 remaining = 5, P2 = 4. 4 < 5 -> preempt; P2 runs.
t=3: P3 arrives. P2 remaining = 3, P3 = 2. 2 < 3 -> preempt; P3 runs.
t=5: P3 done (CT=5). P4 arrives. Ready: P1(5), P2(3), P4(6). Smallest = P2 -> P2 runs.
t=8: P2 done (CT=8). Ready: P1(5), P4(6) -> P1 runs.
t=13: P1 done (CT=13). P4 runs.
t=19: P4 done (CT=19).
```

**Gantt chart:**

```text
| P1 | P2 | P3 | P2 |  P1  |  P4  |
0    2    3    5    8     13     19
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 13 | 13 | 6 |
| P2 | 2 | 4 | 8 | 6 | 2 |
| P3 | 3 | 2 | 5 | 2 | 0 |
| P4 | 5 | 6 | 19 | 14 | 8 |

- Average TAT = (13+6+2+14)/4 = 35/4 = **8.75 ms**
- Average WT = (6+2+0+8)/4 = 16/4 = **4 ms**
- Throughput = 4/19 = **0.21 processes/ms**

---

### 19.4 Worked Problem C (QB 34): Non-preemptive SJF

Quantum-processor tasks: T1 (AT=1, BT=6), T2 (AT=3, BT=2), T3 (AT=5, BT=8), T4 (AT=6, BT=3).

```text
t=1: only T1 -> runs to completion at t=7 (non-preemptive).
t=7: ready: T2(2), T3(8), T4(3) -> T2 runs 7-9 (CT=9).
t=9: ready: T3(8), T4(3) -> T4 runs 9-12 (CT=12).
t=12: T3 runs 12-20 (CT=20).
```

**Gantt chart:**

```text
| idle |  T1  | T2 | T4 |  T3  |
0      1      7    9    12     20
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| T1 | 1 | 6 | 7 | 6 | 0 |
| T2 | 3 | 2 | 9 | 6 | 4 |
| T3 | 5 | 8 | 20 | 15 | 7 |
| T4 | 6 | 3 | 12 | 6 | 3 |

- Average TAT = (6+6+15+6)/4 = 33/4 = **8.25 ms**
- Average WT = (0+4+7+3)/4 = 14/4 = **3.5 ms**
- Throughput = 4/20 = **0.2 processes/ms**

---

### 19.5 Worked Problem D (QB 37, TA Q2B): Round Robin, Q = 4

P1 (AT=0, BT=10), P2 (AT=2, BT=5), P3 (AT=4, BT=8).

**Convention used (state it in your answer):** a process arriving at time t joins the ready queue before a process preempted at the same instant t; a preempted process re-joins at the tail.

```text
t=0-4:  P1 (rem 6). P2 joined queue at t=2.
t=4:    P3 arrives and joins; P1 re-joins after it. Queue: [P2, P3, P1].
t=4-8:  P2 (rem 1 -> re-queued). Queue: [P3, P1, P2].
t=8-12: P3 (rem 4 -> re-queued). Queue: [P1, P2, P3].
t=12-16: P1 (rem 2 -> re-queued). Queue: [P2, P3, P1].
t=16-17: P2 completes (CT=17).
t=17-21: P3 completes (CT=21).
t=21-23: P1 completes (CT=23).
```

**Gantt chart:**

```text
| P1 | P2 | P3 | P1 | P2 | P3 | P1 |
0    4    8    12   16   17   21   23
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 10 | 23 | 23 | 13 |
| P2 | 2 | 5 | 17 | 15 | 10 |
| P3 | 4 | 8 | 21 | 17 | 9 |

- Average TAT = (23+15+17)/3 = 55/3 = **18.33 ms**
- Average WT = (13+10+9)/3 = 32/3 = **10.67 ms**
- Throughput = 3/23 = **0.13 processes/ms**

**Convention warning:** some textbooks enqueue the preempted process before same-instant arrivals. That swaps two slices (P3 and P1) and slightly shifts the averages (Avg WT = 10 ms, Avg TAT = 17.67 ms under the other convention). Both are accepted **if you state the convention**. For TA Q2B (same data, Q=4), use this method and show the queue contents at each switch.

---

### 19.6 Worked Problem E (QB 39): Priority scheduling, lower number = higher priority

P1 (AT=0, BT=10, Pri=2), P2 (AT=3, BT=6, Pri=1), P3 (AT=5, BT=8, Pri=3), P4 (AT=7, BT=4, Pri=4).

**Non-preemptive:**

```text
t=0: only P1 -> runs to completion (0-10).
t=10: ready: P2(1), P3(3), P4(4) -> P2 (10-16), then P3 (16-24), then P4 (24-28).
```

```text
|   P1   | P2 |    P3    |  P4  |
0        10   16         24     28
```

| Process | AT | BT | Pri | CT | TAT | WT |
|---|---|---|---|---|---|---|
| P1 | 0 | 10 | 2 | 10 | 10 | 0 |
| P2 | 3 | 6 | 1 | 16 | 13 | 7 |
| P3 | 5 | 8 | 3 | 24 | 19 | 11 |
| P4 | 7 | 4 | 4 | 28 | 21 | 17 |

Average TAT = 63/4 = **15.75 ms**; Average WT = 35/4 = **8.75 ms**; Throughput = 4/28 = **0.143 processes/ms**.

**Preemptive:**

```text
t=0-3: P1 runs. t=3: P2 arrives with priority 1 < 2 -> P1 preempted; P2 runs 3-9 (CT=9).
t=9: ready: P1(rem 7, pri 2), P3(3), P4(4) -> P1 runs 9-16 (CT=16).
t=16: P3 runs 16-24; t=24: P4 runs 24-28.
```

```text
| P1 | P2 |  P1  |    P3    |  P4  |
0    3    9     16         24     28
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 10 | 16 | 16 | 6 |
| P2 | 3 | 6 | 9 | 6 | 0 |
| P3 | 5 | 8 | 24 | 19 | 11 |
| P4 | 7 | 4 | 28 | 21 | 17 |

Average TAT = 62/4 = **15.5 ms**; Average WT = 34/4 = **8.5 ms**; Throughput = 4/28 = **0.143 processes/ms**.

---

### 19.7 Practice set (solve yourself; answers to verify)

| QB # | Algorithm | Processes | Check answer |
|---|---|---|---|
| 31 | FCFS | (1,12),(3,6),(6,3),(8,7) | Avg TAT = 24.5, Avg WT = 16 |
| 32 | FCFS | (0,15),(2,10),(5,12),(10,8) | Avg TAT = 25.25, Avg WT = 13 |
| 35 | SRTF | (0,5),(1,3),(2,8),(3,6) | Avg TAT = 10.5, Avg WT = 5 |
| 36 | Non-preemptive SJF | image(0,6), sensor(2,4), decision(3,2), navigation(5,5) | Avg TAT = 8.25, Avg WT = 4 |
| 38 | RR, Q=6 | (0,10),(2,5),(4,8) | Avg TAT = 16.33, Avg WT = 8.67 |
| 40 | Priority | (0,12,3),(2,4,1),(4,6,5),(5,8,4),(7,3,2) | Work it step by step |

---

## 20. Scenario answer frameworks (QB design questions)

### 20.1 Choosing an OS architecture for autonomous vehicles (QB 10)

```text
1. Requirements: safety, fast response, isolation of sensors/planning modules, updates.
2. Compare: monolithic (fast but a driver bug kills everything), layered (ordered but slow),
   microkernel (isolated services, verified small kernel, message passing).
3. Decide: microkernel (or layered microkernel hybrid): safety-critical isolation wins;
   performance of modern hardware covers message overhead.
4. Justify with the Q1B comparison table + real-time scheduling need.
```

### 20.2 RT OS vs time-sharing - which is more efficient? (QB 19)

```text
Efficiency depends on the metric:
- Deadline miss cost high -> RT OS: predictable worst-case latency, priority preemption.
- Many interactive users -> time-sharing: fairness and throughput via quanta.
Conclusion: neither is universally more efficient; match to workload.
Give one example each (airbag vs university server).
```

### 20.3 Hybrid RR + priority scheduling (QB 29)

```text
Proposal: multi-level queue with RR inside priority levels + aging.
1. Classify processes into 2-3 priority bands (system, interactive, background).
2. Within each band: RR with a suitable quantum (fairness, response time).
3. Higher bands preempt lower bands; aging promotes starved processes.
Benefit: RR's fairness + priority's urgency, bounded starvation.
```

### 20.4 Secure user authentication inside an OS (QB 13)

```text
1. Identity: unique user IDs; strong credential storage (salted hashes, never plaintext).
2. Verification: passwords + MFA (OTP/biometric via kernel drivers).
3. Authorization: map authenticated ID to RBAC permissions on files/devices.
4. Protection: lockout, encrypted credential exchange, audit logs of login attempts.
5. Kernel enforcement: mode bit ensures only the kernel checks and grants access.
```

### 20.5 Eco-friendly OS / AI-driven OS (QB 20-21) - generic design template

```text
1. Objective + metric (energy per task, prediction accuracy).
2. Sensing layer (telemetry: CPU load, user habits, battery, thermal).
3. Decision layer (scheduler/power governor tuned by ML; prediction of next app).
4. Enforcement (DVFS, core parking, task batching, adaptive quanta).
5. Safeguards (fall back to defaults, privacy of telemetry, manual override).
```

---

## 21. Common exam mistakes

1. Forgetting WT = TAT - BT and writing WT = CT - BT.
2. Drawing the Gantt but not completing CT/TAT/WT/averages/throughput (marks are split across all steps).
3. Letting a non-preemptive algorithm preempt (SJF runs to completion once started).
4. In SRTF, comparing with original BT instead of REMAINING time.
5. In RR, forgetting processes that arrive during a slice join the queue before the preempted one.
6. Claiming RR has starvation or SJF has no starvation (both backwards).
7. Mixing PCB fields: program counter = next instruction address; registers = saved CPU values.
8. Saying context switching is useful work; it is pure overhead.
9. Assigning the medium-term scheduler to the wrong queue; it does swapping (suspend/resume).
10. In the 5-state diagram, omitting the Running -> Ready preemption arrow.
11. Confusing zombie (dead child, parent has not waited) with orphan (parent died first).
12. In monolithic vs microkernel answers, skipping the message-passing overhead point.

---

## 22. Rapid revision

### 22.1 One-line definitions

| Term | Definition |
|---|---|
| Operating system | System software interfacing user and hardware; resource allocator + control program |
| Batch OS | Jobs grouped and run without interaction |
| Multiprogramming | Multiple processes in RAM; CPU switches when one blocks |
| Time-sharing | Quantum-based CPU rotation among tasks |
| Real-time OS | Deadline-guaranteed processing (hard/soft) |
| Monolithic kernel | All OS services in one kernel address space (fast, fragile) |
| Microkernel | Minimal kernel; services in user space; message passing |
| Layered OS | Functionality in hierarchical layers (Windows NT) |
| System call | User's request interface to kernel services via trap |
| Interrupt | Signal that pauses the CPU for a handler (via vector table + ISR) |
| POST | Power-on self-test diagnostics before OS load |
| Cold/warm boot | Full power-on initialization vs restart without full init |
| Virtual machine | Emulated computer running its own OS on a hypervisor |
| Process | Program under execution; unit of CPU scheduling |
| PCB | Per-process data structure holding state, PID, PC, registers, memory, open files |
| Context | The collective contents of a PCB |
| Context switch | Save current process state to PCB; load another's |
| Long-term scheduler | New -> Ready admission; controls multiprogramming degree |
| Short-term scheduler | Ready -> Running dispatcher; runs frequently |
| Medium-term scheduler | Handles swapping: suspend/resume |
| TAT / WT | TAT = CT - AT; WT = TAT - BT |
| Throughput | Processes completed per unit time |
| Convoy effect | Short jobs stuck behind a long job (FCFS) |
| Aging | Gradually raising priority of waiting processes (fixes starvation) |
| Zombie | Terminated child not yet reaped by parent's wait |
| Orphan | Child whose parent died; re-parented to init |

### 22.2 Mnemonics

- Process states: **N-R-R-B-E** = "New Reindeer Run Behind Elves" (New, Ready, Running, Blocked, Exit).
- Schedulers: **L-S-M** = Long (admit), Short (dispatch), Medium (swap).
- 5 system-call categories: **P-F-D-I-C** = Process, File, Device, Info, Communication.
- OS structure evolution: **"DOS grows Layers, then shrinks to Micro"** = Simple, Monolithic, Layered, Microkernel.
- Formulas: **"TAT = CT - AT; WT = TAT - BT; n over span = throughput."**

### 22.3 Quick reference diagrams

```text
5-state model:
NEW -> READY -> RUNNING -> EXIT
         ^  ^-preempt-|  |-> BLOCKED -> READY (on I/O done)
         +-----------(I/O wait)---+

IRQ flow:
raise -> save state -> vector table -> handler -> ISR -> restore -> resume

Boot: power on -> POST -> loader -> kernel into RAM -> init -> login
```

---

## 23. Practice questions

### 23.1 MCQs

1. An OS is best defined as:
   - A) application software
   - B) system software interfacing user and hardware
   - C) a compiler
   - D) a device

2. Which OS type gives each task a fixed time slice?
   - A) batch
   - B) time-sharing
   - C) distributed
   - D) embedded

3. The convoy effect belongs to:
   - A) RR
   - B) SJF
   - C) FCFS
   - D) SRTF

4. Which algorithm gives minimum average waiting time (non-preemptive)?
   - A) FCFS
   - B) SJF
   - C) RR
   - D) Priority

5. Starvation of low-priority jobs in priority scheduling is fixed by:
   - A) longer quantum
   - B) aging
   - C) convoy effect
   - D) batching

6. The PCB does NOT store:
   - A) program counter
   - B) process state
   - C) open file list
   - D) source code of the program

7. Which scheduler controls the degree of multiprogramming?
   - A) short-term
   - B) medium-term
   - C) long-term
   - D) dispatcher

8. Context switching is:
   - A) useful user work
   - B) pure overhead
   - C) I/O
   - D) scheduling

9. A process in the Blocked state moves to Ready when:
   - A) it is dispatched
   - B) I/O completes
   - C) it is created
   - D) it terminates

10. In microkernels, kernel-user service communication happens via:
    - A) shared registers
    - B) message passing
    - C) DMA
    - D) pipes only

11. Which structure does MS-DOS represent?
    - A) layered
    - B) microkernel
    - C) simple/monolithic
    - D) client-server

12. POST runs during:
    - A) warm boot only
    - B) cold boot
    - C) shutdown
    - D) hibernate

13. fork() returns to the parent:
    - A) 0
    - B) child's PID
    - C) -1
    - D) parent's PID

14. A terminated child whose parent has not called wait() is a:
    - A) orphan
    - B) zombie
    - C) daemon
    - D) thread

15. TAT for a process with AT=3, BT=6, CT=15 is:
    - A) 12
    - B) 9
    - C) 6
    - D) 18

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Interface definition |
| 2 | B | Quantum-based rotation |
| 3 | C | FCFS convoy effect |
| 4 | B | SJF minimizes avg WT |
| 5 | B | Aging raises waiting priority |
| 6 | D | PCB holds metadata, not code |
| 7 | C | Long-term admits new processes |
| 8 | B | No useful work during switch |
| 9 | B | I/O completion unblocks |
| 10 | B | Microkernel message passing |
| 11 | C | MS-DOS = simple structure |
| 12 | B | Cold boot runs full POST |
| 13 | B | Parent gets child's PID |
| 14 | B | Zombie = unreaped terminated child |
| 15 | A | TAT = 15 - 3 = 12 |

---

### 23.2 Short-answer questions

**Q1. Define an OS and give its two other names/roles.**

**Answer:** System software acting as an interface between user and hardware; it is also a resource allocator (manages/allocates resources) and a control program (controls execution of user programs and I/O devices).

---

**Q2. List any four services of an OS.**

**Answer:** Resource management, process management, memory management, security (also: file/device management, networking, UI, backup/recovery, virtualization, job accounting).

---

**Q3. Differentiate preemptive and non-preemptive multiprogramming.**

**Answer:** In preemptive mode the OS can forcibly remove a running process (time-sharing); in non-preemptive mode a process keeps the CPU until it terminates or blocks voluntarily.

---

**Q4. What is a PCB and why is it essential?**

**Answer:** A per-process data structure storing state, PID, program counter, registers, memory limits, and open files. Without it the OS cannot save/restore processes, so multitasking is impossible.

---

**Q5. When does a context switch occur, and what is its cost?**

**Answer:** On time-slice expiry, I/O blocking, interrupts, or a higher-priority arrival. Cost: pure overhead of saving/restoring registers and PC, memory-management info, and cache pollution; no useful user work occurs.

---

**Q6. Compare hard and soft real-time systems.**

**Answer:** Hard RT: missing a deadline is total failure (airbag, pacemaker). Soft RT: deadline miss degrades quality only (video streaming). Both need predictable scheduling, but hard RT requires formal deadline guarantees.

---

**Q7. What are zombie and orphan processes?**

**Answer:** Zombie: a terminated child not yet reaped by the parent's wait; its PCB entry holds the exit status. Orphan: a child whose parent terminated first; it is re-parented to init.

---

**Q8. Why does the microkernel improve reliability but reduce performance?**

**Answer:** Services run in separate user-space address spaces, so a service crash cannot corrupt the kernel (reliability), but every service request crosses kernel boundaries via message passing, adding overhead (lower performance).

---

### 23.3 Long-answer questions

**Q1. Explain the evolution of operating systems with respect to hardware advancements and user requirements (TA Q1A, 5 marks).**

**Answer:** Write the five-generation table (Section 1.2) with hardware driver, OS development, and one example per generation, ending with the milestone timeline (Section 1.1). Close with: each generation removed the previous bottleneck - batch removed setup time, multiprogramming removed CPU idle time, time-sharing removed non-interactivity, GUI removed command-line difficulty, mobile/cloud removed location constraints.

---

**Q2. Compare monolithic and microkernel architectures in performance, security, and complexity (TA Q1B, 5 marks).**

**Answer:** Use the Section 5.5 table; conclude with the exam line: monolithic trades reliability for speed, microkernel trades message-passing speed for isolation and extensibility; safety-critical systems choose microkernels.

---

**Q3. Explain process states with a diagram and real-world transitions (QB 24).**

**Answer:** Draw the 5-state diagram (Section 13.1); give a real-world example per transition (e.g., opening Chrome = New->Ready; Chrome scheduled = Ready->Running; loading a page = Running->Blocked; page loaded = Blocked->Ready; tab switched out = Running->Ready via preemption; closing = Exit).

---

**Q4. Explain the structure and significance of the PCB (QB 23).**

**Answer:** Define PCB, tabulate the 7 fields (Section 11), explain the process table, context concept, and how PCB enables context switching and multitasking; mention the one-PCB-per-process rule.

---

**Q5. Describe the three schedulers and their queues (QB 25).**

**Answer:** Use Section 16's table plus the queue definitions; add degree-of-multiprogramming control (long-term) and swapping (medium-term); note the short-term scheduler is the only one that must be fast.

---

**Q6. Working FCFS + RR numericals (TA Q2A/Q2B).**

**Answer:** Reproduce Problems A and D from Section 19 including method, Gantt, table, averages, throughput, and the stated RR convention.

---

**Q7. Interrupt handling with a practical scenario (QB 7).**

**Answer:** Define interrupts, draw the 7-step IRQ flowchart (Section 7), walk the keyboard-during-printing scenario.

---

**Q8. How do kernel and user space interact? Illustrate the process flow (QB 8).**

**Answer:** Explain mode bit, then the trap flow: application -> system call -> mode switch -> kernel executes -> return. Add: interrupts also force the transition; the dual mode protects hardware and processes (Section 8).

---

## 24. Glossary

| Term | Meaning |
|---|---|
| JCL | Job Control Language: 2nd-generation batch job control |
| Multiprogramming degree | Number of processes in main memory |
| Quantum | Max uninterrupted CPU time per turn in RR |
| Dispatcher | Module that gives CPU control to the chosen process |
| Copy-on-write | fork optimization: parent/child share pages until one writes |
| Trap | Instruction switching to kernel mode for a system call |
| Interrupt vector table | Maps interrupt numbers to handler addresses |
| ISR | Interrupt service routine executed for an interrupt |
| Ready queue | Queue of processes waiting for the CPU |
| Device queue | Queue of processes waiting for a device |
| Starvation | Indefinite postponement of a process |
| Throughput | Processes completed per unit time |
| Response time | Arrival to first CPU response |
| Scheduling length | max(CT) - min(AT) |

---

## 25. Unit 1 checklist

- [ ] Recite the 5-generation evolution table with one OS development each.
- [ ] Give all three OS definitions + resource allocator/control program roles.
- [ ] List 8+ OS services and 6 OS goals.
- [ ] Compare all 8 OS types with advantages, disadvantages, examples.
- [ ] Write the monolithic vs microkernel table from memory (TA Q1B).
- [ ] Draw the 7-step IRQ flowchart and explain POST, cold vs warm boot.
- [ ] Explain user/kernel mode with the system-call trap flow.
- [ ] Tabulate the 7 PCB fields and explain the process table.
- [ ] Draw the 5-state diagram with all 6 transitions.
- [ ] Explain fork/exec/wait/exit and identify zombie vs orphan.
- [ ] Tabulate the 3 schedulers + 3 queues.
- [ ] Write TAT, WT, throughput formulas from memory.
- [ ] Solve FCFS, SJF, SRTF, Priority, and RR numericals with full Gantt + tables.
- [ ] Answer the QB design scenarios (architecture choice, hybrid scheduling, authentication).

---

**Next chapter when you are ready:** Unit 2 - Process Synchronization and Deadlocks (Banker's algorithm, critical section, Peterson's solution, semaphores, readers-writers - as seen in the TA-II sample).
