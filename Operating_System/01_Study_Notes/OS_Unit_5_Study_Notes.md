# Unit 5: Advanced Operating Systems (Distributed, RTOS, Virtualization, Linux, Android)

**Course:** 23CSE3004 - Operating System  
**Unit:** V - Advanced Operating System  
**Course outcome focus:** CO5  
**Prepared from:** `PPT_Unit-V.pdf` (96 pages), `Operating System V Unit Question Bank.pdf` (55 questions), and the end-semester question paper.

---

## 0. How to use these notes

1. Read Sections 1-5 (distributed), 6-7 (RTOS), 8 (virtualization), 9-11 (Linux), 12-13 (Android).
2. Learn the two comparison tables the exam loves: **RMS vs EDF** and **Android runtime (ART) vs JVM** (end-sem Q10B).
3. Practice the fork/exec demo and the RMS utilization test - both are direct 5-mark questions.
4. Use Section 16 for revision and Section 17 for practice.

**Exam pattern signal (end-sem paper):** CO5 questions are Q9A (justify load balancing with a real-world example, L5), Q9B (apply virtualization to isolated application testing, L5), Q10A (show fork() and exec() in Linux process creation, L5), Q10B (compare the Android runtime with the traditional JVM, L5). The QB adds RMS/EDF numericals and Android lifecycle/security questions.

---

# PART A: DISTRIBUTED OPERATING SYSTEMS

## 1. What a distributed OS is and why it matters

**Definition:** a Distributed Operating System (DOS) lets applications run across multiple interconnected computers while appearing to users as one typical centralized OS. It uses multiple CPUs for resource sharing (CPU, disks, network interfaces, nodes) and expands data accessibility across sites.

Importance (8 points):

| # | Benefit | Meaning |
|---|---|---|
| 1 | Resource sharing | CPUs, printers, storage shared across systems; better utilization |
| 2 | Scalability | Grows with users/devices/apps without major performance decline |
| 3 | Fault tolerance | Handles hardware/software failures; keeps the system reliable |
| 4 | Improved performance | Workload distributed across nodes; lower response time |
| 5 | Transparency | One coherent view; hides the distributed complexity |
| 6 | Cost-effectiveness | Many low-cost machines instead of one expensive mainframe |
| 7 | Collaboration | Seamless communication/data sharing across locations |
| 8 | High availability | Services survive node/network failures; minimal downtime |

### Transparency types (memorize all five - QB 1, 2)

| Type | What it hides |
|---|---|
| Access transparency | Identical operations regardless of local/remote resource |
| Location transparency | Where the resource physically lives |
| Replication transparency | That multiple copies of a resource exist |
| Concurrency transparency | That others are using the same resource simultaneously |
| Fault transparency | Hardware/software failures and recoveries |

**QB 2 (failure transparency example):** a user saves a file to "My Documents"; the primary server holding it has crashed; the system transparently fails over to a replica and the save succeeds - the user never saw the failure. **QB 1 (design a remote file access system):** expose normal open/read/write calls; middleware routes them to the node holding the file (access + location transparency); replicate data and fail over silently (fault + replication transparency).

### Real-world examples

- **Apache Hadoop:** distributed storage + processing on clusters; HDFS for fault-tolerant storage; MapReduce model; used for big data, warehousing, ML (Facebook, Yahoo, Twitter).
- **Google MapReduce:** Map (split work into subtasks) + Reduce (aggregate results); fault-tolerant and scalable; inspired Hadoop.

### QB 51: centralized vs distributed OS

| Aspect | Centralized OS | Distributed OS |
|---|---|---|
| Resources | One machine owns everything | Spread across nodes |
| Failure | Single point of failure | Node failures survivable |
| Scalability | Limited by one machine | Add nodes |
| User view | Direct | Transparent single-system image |
| Communication | Function calls/IPC | Message passing over network |

### QB 4: tightly vs loosely coupled

| Aspect | Tightly coupled | Loosely coupled |
|---|---|---|
| Hardware | Shared memory, common clock, multiprocessor | Independent computers networked together |
| Communication | Through shared memory | Message passing over network |
| Latency | Very low | Higher (network) |
| Failure impact | One failure can hit the whole system | Nodes fail independently |
| Example | Multiprocessor SMP systems | Clusters, grids, the Internet |

---

## 2. System architectures in distributed systems

| Architecture | Idea | Layers/components |
|---|---|---|
| Layered | Hierarchical layers, each serving the one above | Presentation -> Application -> Middleware -> Data access |
| Peer-to-peer | Every node is both client and server; no central server | Equal peers sharing files/compute |
| Three-tier client-server | Split into presentation, application (business logic), data tiers | Browser/app UI -> application server (e.g., Tomcat) -> DBMS |
| Service-oriented (SOA) | Systems expose reusable services over a network | Services with standard interfaces |

### 2.1 Layered architecture

Layers and functions:

| Layer | Function |
|---|---|
| Presentation | User interaction, rendering, sending requests |
| Application | Business logic, processing requests, applying rules |
| Middleware | Message passing, coordination, integration between components |
| Data access | Storage/retrieval, database queries, consistency |

Advantages: separation of concerns, modularity, reusability, independent scalability.
Disadvantages: performance overhead across layer hops, integration complexity, rigidity.

**Middleware (QB 6):** the glue layer providing transparent communication (RPC, message queues, naming, transactions) between nodes; it maintains consistency by brokering requests, managing replication, and coordinating distributed transactions so applications need not handle node differences themselves.

### 2.2 Peer-to-peer (P2P)

Every peer initiates and serves requests; no central server.

Features: decentralization (no single point of failure/bottleneck), resource sharing, easy scalability (add peers), self-organization (peers adapt connections).

**QB 9 (P2P for file sharing):** effective - scales with demand (more peers = more capacity), no central bottleneck, fault tolerant; but faces free-rider issues, content legality, and search/discovery overhead. **QB 5 (message passing: client-server vs P2P):** client-server routes all messages through a central server (single coordination point, easier management, bottleneck risk); P2P sends messages directly between peers (resilient, but discovery and consistency are harder).

### 2.3 Three-tier client-server

| Tier | Role | Components |
|---|---|---|
| Presentation (client) | UI and interaction | Browsers, mobile/desktop apps; collect inputs, forward requests |
| Application (business logic) | Core processing | Business rules + application server; mediates between tiers |
| Data | Storage and integrity | DBMS (MySQL, Oracle); queries and updates |

Interaction flow: client request -> business processing -> data retrieval/update -> response to client.

### 2.4 Load balancing (exam Q9A, QB 8)

**Load balancing** distributes incoming work across multiple nodes so no single node is overloaded.

Justification (write as argument):

1. **Prevents overload and hotspots** - requests spread across a cluster instead of one server.
2. **Improves response time and utilization** - every node works; users see faster pages.
3. **Enables fault tolerance** - a failing node is removed from rotation; users keep working (failover).
4. **Supports scalability** - add nodes behind the balancer without changing clients.

Real-world example: an e-commerce site during a festival sale (e.g., Flipkart Big Billion Days) receives millions of simultaneous requests; a load balancer (like a reverse proxy) spreads them across hundreds of application servers, checks health, and reroutes traffic away from failed servers - the sale continues smoothly. Other examples: DNS round-robin, cloud autoscaler + load balancer, bank transaction processing.

---

# PART B: REAL-TIME OPERATING SYSTEMS

## 3. RTOS overview (QB 43)

An **RTOS** processes external events quickly or within strict deadlines. Applications: industrial control, flight control, real-time simulations.

Types:

| Type | Deadline semantics | Examples |
|---|---|---|
| Hard real-time | Missing a deadline = serious consequence/system failure | Airbag deployment, pacemakers |
| Soft real-time | Occasional misses tolerable; better utilization and flexibility | Media players, video conferencing |

Characteristics (QB 43): time-bound processing within fixed deadlines; critical constraints (deadline misses cause failure); fast processing (tenths of seconds); predictable/deterministic timing.

**GPOS vs RTOS (course table):**

| Aspect | General-purpose OS | RTOS |
|---|---|---|
| Real-time suitability | Variable latency | Precise timing, low latency |
| Focus | Balances multitasking/versatility | Prioritizes real-time performance |
| Application choice | Broad computing needs | Embedded, time-critical systems |
| Selection basis | General needs | When deterministic timing is paramount |

## 4. Rate Monotonic Scheduling (RMS) (QB 10, 15, 41)

### 4.1 Principle (QB 41)

**RMS is a static-priority, preemptive scheduling algorithm: the shorter a task's period T, the higher its priority.** Priorities are fixed at design time; a higher-priority task may preempt a running lower-priority one.

### 4.2 Schedulability test (Liu and Layland bound)

For n periodic tasks with computation times C_i and periods T_i, the total utilization is:

```text
U = sum( C_i / T_i )
```

A sufficient (not necessary) schedulability condition for RMS:

```text
U <= n * ( 2^(1/n) - 1 )
```

Bounds to memorize: n=1 -> 1.0; n=2 -> 0.828; n=3 -> 0.780; n -> ln(2) = 0.693.

- If U <= bound -> the task set is definitely schedulable under RMS.
- If U > bound -> the test is inconclusive (RMS may still work; exact response-time analysis needed).

### 4.3 Worked example 1 (passes the test)

Tasks: T1 (C=1, T=4), T2 (C=1, T=5), T3 (C=2, T=10).

```text
U = 1/4 + 1/5 + 2/10 = 0.25 + 0.20 + 0.20 = 0.65
Bound (n=3) = 3 * (2^(1/3) - 1) = 3 * 0.2599 = 0.780
U = 0.65 <= 0.780  ->  SCHEDULABLE under RMS
```

Priority order: T1 (period 4, highest), T2 (period 5), T3 (period 10, lowest).

Timeline check (first hyperperiod steps):

```text
0-1: T1 | 1-2: T2 | 2-4: T3 | 4-5: T1 | 5-6: T2 | 6-8: T3 | 8-9: T1 ...
T1 completes every 4, T2 every 5, T3 by t=8 (needs 2 of its 10).
```

### 4.4 Worked example 2 (the slide's example - bound fails, task set still works)

Tasks: T1 (C=1, T=4, high), T2 (C=2, T=6, medium), T3 (C=2, T=8, low).

```text
U = 1/4 + 2/6 + 2/8 = 0.25 + 0.333 + 0.25 = 0.833
Bound (n=3) = 0.780
U > bound  ->  simple test CANNOT GUARANTEE schedulability
```

But RMS still schedules it (response-time analysis): T1 finishes in 1 <= 4; T2 needs 2 + at most one T1 slice = 3 <= 6; T3 needs 2 + T1 slices + T2 slices and converges at R = 6 <= 8. **Exam tip:** report U vs bound, state the bound is sufficient-only, and (if asked to "show") run the timeline.

### 4.5 RMS advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Easy to implement | Poor support for aperiodic/sporadic tasks |
| Optimal among STATIC priority schemes (if any static assignment meets deadlines, RMS does) | Not optimal when periods and deadlines differ |
| Predictable (fixed priorities from periods) | CPU may idle even when a dynamic scheme could run more |

**QB 15 (justify RMS for periodic tasks):** periodic workloads have fixed periods, so RMS's static priorities match the workload exactly, need no runtime deadline tracking, and give predictable, verifiable timing.

## 5. Earliest Deadline First (EDF) (QB 45, 49)

**Definition:** a **dynamic-priority** preemptive algorithm: at every scheduling point, the task with the **earliest absolute deadline** runs.

Characteristics:

1. Dynamic priority - changes as deadlines approach.
2. Preemptive - a newly released task with an earlier deadline interrupts the running one.
3. **Optimal on a uniprocessor:** all deadlines are met whenever total utilization <= 100%:

```text
U = sum( C_i / T_i ) <= 1   ->  EDF meets every deadline
```

**Slide example:** T1 (C=2, D=4), T2 (C=1, D=2), T3 (C=2, D=6).

```text
t=0: T2 runs (earliest deadline D=2); completes at t=1.
t=1: T1 runs (deadline 4); completes at t=3.
t=3: T3 runs (deadline 6); completes at t=5.
```

| EDF advantages | EDF disadvantages |
|---|---|
| Maximizes CPU utilization (up to 100%) | Frequent preemptions -> context-switch overhead |
| Simple and efficient on one processor | Overload: many deadlines missed together (domino effect) |
| Optimal: if a feasible schedule exists, EDF finds it | Not optimal on multiprocessors; needs extra handling |

### 5.1 RMS vs EDF (QB 12, 49) - exam-ready table

| Aspect | RMS | EDF |
|---|---|---|
| Priority type | Static (fixed by period) | Dynamic (by nearest deadline) |
| Priority rule | Shorter period = higher priority | Earlier deadline = higher priority |
| Schedulability bound | U <= n(2^(1/n) - 1) (sufficient only) | U <= 1 (exact on uniprocessor) |
| CPU utilization possible | Lower (idles below 100%) | Full 100% |
| Implementation | Simple; cheap runtime bookkeeping | Deadline tracking + sorting each dispatch |
| Overload behavior | Predictable degradation; high-priority tasks survive | Domino effect: many misses at once |
| Best for | Safety-critical periodic control loops | Dynamic/mixed workloads needing max utilization |

### 5.2 Static vs dynamic scheduling (QB 13)

| Static (RMS) | Dynamic (EDF) |
|---|---|
| Priorities fixed at design time | Priorities computed at runtime |
| Cheap runtime overhead | Runtime bookkeeping per task release |
| Predictable; certifiable | Adapts to task arrival patterns |
| Lower achievable utilization | Full utilization possible |

### 5.3 Priority inversion and related topics (QB 11, 14, 16, 33, 34)

**Priority inversion (QB 11):** a low-priority task L holds a mutex that high-priority task H needs; meanwhile medium-priority tasks preempt L, so H is indirectly blocked by M-tasks. Classic case: the Mars Pathfinder reboot loop. Fixes: **priority inheritance** (L temporarily inherits H's priority while holding the lock) or priority ceiling.

**QB 14 (preemption impact):** preemption improves responsiveness for urgent tasks but adds context-switch overhead, cache pollution, and timing jitter; in RTOS design the quantum/protocol must balance both.

**QB 16 (missing deadlines):** in hard systems a miss is a failure (safety, data loss); in soft systems quality degrades; repeated misses indicate overload and demand schedulability re-analysis or admission control.

**QB 33 (multiprocessor RT issues):** EDF loses optimality; need partitioned (assign tasks to CPUs) or global scheduling, migration costs, and cache-affinity concerns.

**QB 34 (justify preemptive scheduling):** preemption lets urgent tasks (interrupts, real-time deadlines, interactive input) respond within bounded time; non-preemptive systems suffer convoy effects and unpredictable latency; modern interactive/real-time correctness depends on bounded preemption.

---

# PART C: VIRTUALIZATION

## 6. Virtualization and hypervisors (QB 17-22, 42, 46)

**Definition (QB 42):** virtualization creates multiple isolated virtual machines (VMs), each with virtual CPU/RAM/storage, on one physical machine - so one system can run several OS instances at once (e.g., Linux on top of Windows via VirtualBox).

**Purposes (course list):**

1. Multiple isolated systems on one machine,
2. hardware optimization (virtual server pools),
3. system security,
4. data backup and recovery,
5. legacy applications alongside new ones,
6. disaster recovery (bring VMs back online fast),
7. remote access to deployed apps,
8. business continuity (minimize downtime),
9. testing and development environments.

**Hypervisor (VMM):** the technology hosting multiple virtual computers on one physical computer - it carves the host's resources into virtual CPU, RAM, and storage. Examples: VirtualBox (Oracle, open source, all OSes), VMware, Parallels Desktop, Microsoft Hyper-V, Citrix Hypervisor.

### 6.1 Type 1 vs Type 2 hypervisor (QB 20)

| Aspect | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | Directly on hardware (a light OS itself) | On top of a host OS, like an application |
| Performance | Higher, near-native | Lower (two OS layers) |
| Use case | Datacenters, servers | Desktops, learning, testing |
| Examples | VMware ESXi, Microsoft Hyper-V, Citrix | VirtualBox, VMware Workstation, Parallels Desktop |

**Hardware-assisted vs software-based (QB 20b):** software virtualization traps and binary-translates privileged instructions in software; hardware-assisted virtualization uses CPU extensions (Intel VT-x/AMD-V) so guest kernels run mostly natively with clean traps - faster and simpler, needs compatible CPUs.

**Containerization vs full virtualization (QB 19):** containers (Docker/LXC) virtualize at the OS level - processes share the host kernel, isolated by namespaces/cgroups, starting in seconds with minimal overhead; full VMs virtualize hardware and boot a whole guest OS per instance - stronger isolation, heavier weight. Deployment: containers for microservices/CI pipelines; VMs for different-kernel or strong-isolation needs.

**Security in multi-tenant systems (QB 21):** VM isolation contains breaches (one tenant's VM compromise does not reach others), but risks remain: hypervisor escape (rare), side channels between co-resident VMs, and misconfigured virtual networks; mitigations: patch the hypervisor, separate tenants on hardware, encrypt VM images.

**Kernel performance implications (QB 22):** virtualization adds a layer - trap-and-emulate overhead, extra page-table shadowing/nesting, and I/O virtualization costs; hardware-assist and paravirtualized drivers reduce it to single-digit percentages.

### 6.2 Applying virtualization (exam Q9B, QB 17, 18, 46)

**Q9B - isolated testing environments:**

```text
1. Install a hypervisor (VirtualBox/VMware) on the host.
2. Create one VM per configuration: Windows 11 + Chrome, Ubuntu + Firefox,
   legacy Windows 7 build - all on the same physical box.
3. Snapshot each VM before testing; after a test, roll back to the snapshot
   (instant clean state, no host pollution).
4. Clone VMs to run test suites in parallel; isolate malware/suspicious builds
   safely; move/export VM images between machines.
5. Benefit: reproducible, isolated, parallel, cheaply disposable environments.
```

**QB 18 (disaster recovery):** VM images + snapshots live as files; a failed host's VMs restart on another host (live migration/replication), turning recovery from days (rebuild metal) to minutes (restart image). **QB 46 (multiple OS instances):** same mechanism - one hypervisor, N guest OSes with dedicated virtual resources.

---

# PART D: LINUX

## 7. Linux overview, history, and design principles

- **Origin:** open-source OS created by **Linus Torvalds in 1991**; now powers PCs through the world's 500 fastest supercomputers. Chosen for versatility (desktops to embedded), security, and open-source customization.
- **History:** kernel 0.01 (May 1991): no networking, 80386-only, Minix file system. Linux 1.0 (1994): TCP/IP, BSD sockets, Ethernet drivers, enhanced file system, SCSI. 1.2 (1995): last PC-only kernel. 2.0 (1996): multiple architectures (64-bit Alpha), multiprocessors, better memory management, kernel threads for loadable modules.
- **Distributions:** precompiled package sets (kernel + utilities + package management). Early: SLS, Slackware; Red Hat (commercial) and Debian (community); RPM format enables cross-distribution compatibility.
- **Licensing:** GNU **GPL** - derivatives cannot become proprietary; no binary-only redistribution.
- **Design principles:** multiuser, multitasking, UNIX-compatible tools and file-system semantics; goals = **speed, efficiency, standardization**; POSIX compliance; SVR4 (not BSD) interface semantics.

**Components (three bodies of code):**

| Component | Role |
|---|---|
| Kernel | Maintains core abstractions; runs in kernel mode with full hardware access; all kernel code in ONE address space (monolithic) |
| System libraries | Standard functions (e.g., libc) apps use to reach the kernel; implement services not needing kernel privilege |
| System utilities | Individual management programs (shells, admin tools) |

**QB 32 (monolithic kernel advantages):** direct function calls = fast; all services in one address space; simpler data sharing inside the kernel; mature drivers - at the cost of one bug crashing everything (covered in Unit 1).

## 8. Linux process management (exam Q10A, QB 24-27, 47)

### 8.1 Process properties: identity, environment, context

| Group | Contents |
|---|---|
| Identity | **PID** (unique ID for signals/waits); **credentials** (user ID + group IDs for resource rights); **personality** (identifier tweaking system-call semantics for emulation of other UNIX flavors) |
| Environment | Inherited from parent: **argument vector** (argv: command-line args, starting with the program name) and **environment vector** (NAME=VALUE pairs) - per-process OS customization |
| Context | The changing execution state: **scheduling context** (what the scheduler saves/restores), **accounting** (resources used), **file table** (open files by index), **file-system context** (root/cwd for new opens), **signal-handler table**, **virtual-memory context** (the address space) |

**Processes and threads:** Linux uses ONE internal representation for both. `fork()` creates a new process with its own full context; `clone()` creates a new schedulable entity sharing selected parent data structures - fine-grained control over what is shared (that shared-address-space process is a thread). **QB 25 (user-level vs kernel-level threads):** user threads are managed by a library (fast create/switch, no kernel awareness - one blocking call can stall all), kernel threads are scheduled by the OS individually (true parallelism on SMP, slower management); Linux maps both onto kernel `task_struct`s via clone flags.

### 8.2 fork() and exec() demo (exam Q10A)

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();            /* 1. duplicate the caller */

    if (pid < 0) {                 /* fork failed */
        perror("fork");
        return 1;
    } else if (pid == 0) {         /* CHILD: pid == 0 here */
        /* 2. replace this child's program image with a new program */
        execlp("/bin/ls", "ls", "-l", (char *)NULL);
        _exit(1);                  /* reached ONLY if exec failed */
    } else {                       /* PARENT: pid == child's PID */
        wait(NULL);                /* 3. reap the child (no zombie) */
        printf("Child finished\n");
    }
    return 0;
}
```

Explanation to write in the exam:

1. `fork()` duplicates the calling process: the child gets a copy of the address space (copy-on-write), its own PID and PCB; fork returns **0 in the child** and the **child's PID in the parent**.
2. `exec()` (execlp/execvp family) **replaces the process image** with a new program - same PID, brand-new code/data; the old program never returns from a successful exec.
3. The parent `wait()`s, collecting the child's status (prevents zombies - Unit 1 link).
4. Together they implement UNIX process creation: shell `fork`s, child `exec`s your command, shell `wait`s.

**QB 47 (context switching in Linux):** on a quantum expiry/block, the scheduler saves the task's scheduling context (registers, PC) into its task_struct and loads the next task's; user->kernel entry happens via traps/interrupts, and kernel code is non-preemptible in older designs (below). **QB 27 (modify priorities):** `nice -n 10 ./task` starts with lower priority; `renice -n 5 -p PID` changes a running process; values -20 (highest) to 19 (lowest), root-only for lowering.

### 8.3 Linux scheduling (QB 28, 52)

Two scheduling domains, chosen by the process's **scheduling class**:

1. **Time-sharing (fair) class:** a prioritized, **credit-based** algorithm - credits factor in history and priority; interactive/I/O-bound processes earn credits back automatically, so they are prioritized without explicit hints. Modern kernels implement fairness via the **Completely Fair Scheduler (CFS)**: each runnable task accrues **vruntime**; the scheduler always runs the task with the least vruntime (kept in a red-black tree), giving each task its fair share of CPU.
2. **Real-time classes:** **FIFO** (run until exit/block) and **round-robin** (preempted after a slice, re-queued at its priority level) - in both, highest priority first; equal priorities: longest-waiting first.

**QB 52 (analyze Linux scheduling):** combine the two classes - RT tasks always beat normal tasks; normal tasks compete by vruntime fairness; I/O-bound tasks self-prioritize via the credit/vruntime mechanisms.

### 8.4 Kernel synchronization and interrupts

Kernel-mode execution happens via system calls/page faults AND via device-driver interrupts. Two protection techniques:

1. **Normal kernel code is non-preemptible:** a timer interrupt during a system service only sets the `need_resched` flag; the scheduler runs after the system call completes, on return to user mode.
2. **Critical sections in ISRs disable interrupts** on the processor, guaranteeing exclusive access to shared data.

To avoid long interrupt-disabled stretches, ISRs split into **top half** (normal ISR, runs with interrupts disabled, minimal work) and **bottom half** (run later with interrupts enabled by a mini-scheduler that prevents bottom halves interrupting themselves); foreground kernel code can disable selected bottom halves. **Interrupt protection levels:** each level may be interrupted only by higher levels - never by the same or lower; user processes can always be preempted by a time-sharing interrupt.

### 8.5 Linux memory management, I/O, and systemd (QB 23, 24, 29-31, 40)

- **QB 31/40 (Linux memory management):** per-process virtual address spaces via page tables; demand paging (Unit 3) with page faults; kernel allocators: the **buddy system** (physical frames in power-of-2 blocks) and the **slab allocator** (caches of common kernel objects); page cache for file data; swap for reclaiming pages.
- **QB 23 (MMU with paging):** CPU emits (p, d); MMU walks the page table -> frame f; physical = (f, d); TLB caches translations (cross-link Unit 3 Section 9).
- **QB 24 (IPC via shared memory):** two processes map the same physical pages (POSIX `shm_open` + `mmap`, or System V `shmget`/`shmat`); writes by one are instantly visible to the other; synchronize with a semaphore/mutex (Unit 2) - fastest IPC because no kernel copy per transfer.
- **QB 29 (init vs systemd):** `init` = traditional PID 1, runs `/etc/inittab` scripts sequentially through runlevels; **systemd** = modern PID 1 with unit files, parallel service startup, dependency graphs, cgroup tracking, `systemctl` control - faster boots and better supervision.
- **QB 30 (Linux vs Windows I/O):** Linux treats devices as files through a uniform VFS ("everything is a file": read/write/ioctl on device nodes); Windows uses an I/O manager dispatching IRPs through stacked drivers with distinct device objects - both buffer and cache, but Linux's uniform namespace simplifies scripting and portability.

---

# PART E: ANDROID

## 9. Android overview and origin

- **Android** is a Linux-based OS for mobile devices (smartphones, tablets), open source.
- Originally developed (2003, Palo Alto) by **Andy Rubin, Rich Miner, Nick Sears, Chris White** - first aimed at digital cameras.
- **Google acquired Android in August 2005 for ~50 million dollars**; **HTC Dream** was the first Android device (September 2008); Android now covers ~90% of the mobile OS market.
- **Open Handset Alliance (OHA):** an 84-firm consortium (HTC, Sony, Dell, Intel, Motorola, Qualcomm, Google, Samsung, LG, T-Mobile, NVIDIA) developing open standards for mobile devices (Nokia never joined - hence no Android Nokias early on).
- Android = **Linux kernel + rewritten (Java-based) shell/framework**: the creators took the Linux 2.6 kernel and built the rest of the OS around it.
- Features: 3G/4G, Wi-Fi (802.11), Bluetooth; SDK + Java emulator for easy app development; built-in services (GPS, SQL database, browser, maps); portability across hardware.

## 10. Android architecture (6 layers)

```text
+------------------------------------------+
| 1. Applications (Contacts, Camera, apps) |
+------------------------------------------+
| 2. Android Framework (APIs)              |
|    Activity/Content/Resource/Location/   |
|    Notification Managers                 |
+------------------------------------------+
| 3. Android Runtime (ART) + Core Libraries|
+------------------------------------------+
| 4. Native C/C++ Libraries                |
|    SQLite, OpenGL ES, WebKit, Libc       |
+------------------------------------------+
| 5. Hardware Abstraction Layer (HAL)      |
+------------------------------------------+
| 6. Linux Kernel (drivers, power, security)|
+------------------------------------------+
```

| Layer | Role |
|---|---|
| 1. Applications | User-facing apps (Contacts, Messaging, Camera, third-party); built in Java/Kotlin; talk through the framework |
| 2. Android Framework | API collection: **Activity Manager** (app lifecycle, navigation), **Content Providers** (data sharing between apps), **Resource Manager** (strings, layouts, drawables), **Location Manager**, **Notification Manager** |
| 3. Android Runtime (ART) | Runs apps; replaced the older **Dalvik VM (DVM)**; **AOT + JIT** compilation; garbage collection; core libraries (data, threading, networking) |
| 4. Native libraries | C/C++: **SQLite** (lightweight DB), **OpenGL ES** (2D/3D graphics), **WebKit** (web browsing), **Libc** (system functions) |
| 5. HAL | Standard interface between hardware drivers and the framework (Camera HAL, Audio HAL) |
| 6. Linux kernel | Memory management, process scheduling, power management, drivers (Wi-Fi, Bluetooth, camera), security via user permissions and file access controls |

### 10.1 App sandboxing and security (QB 37, 39)

**Sandboxing (QB 37):** every app runs as its own **Linux user (UID)** in its own process and VM instance; kernel-level user separation means app A physically cannot read app B's files or memory; apps talk only through the framework's controlled channels (IPC/Content Providers).

**Security mechanisms (QB 39):** per-app UID sandbox; **permission model** declaring needed capabilities (camera, contacts, location) granted at install/runtime; SELinux mandatory access control on modern versions; application signing (APKs signed by developer keys); encrypted storage; Google Play Protect scanning.

**QB 36 (apply permissions):** declare `<uses-permission android:name="android.permission.CAMERA"/>` in the manifest - without the grant, the camera API call fails, restricting the app to declared features only; runtime permissions (Android 6+) ask the user interactively.

### 10.2 Activity lifecycle (QB 35, 48)

An **Activity** is one user-facing screen. Its lifecycle callbacks:

```java
public class MainActivity extends Activity {
    onCreate(savedInstanceState);   // created: set layout, init UI
    onStart();                     // becoming visible
    onResume();                    // in foreground, interacting
    onPause();                     // losing focus (another screen covers it)
    onStop();                      // no longer visible
    onRestart();                   // coming back after stop
    onDestroy();                   // final cleanup before removal
}
```

Typical flow: launch -> onCreate -> onStart -> onResume; open another app -> onPause -> onStop; return -> onRestart -> onStart -> onResume; finish/back -> onDestroy. The system may kill stopped activities under memory pressure - save UI state in onSaveInstanceState.

---

## 11. ART vs traditional JVM (exam Q10B, QB 38)

**Context:** Android apps originally ran on the **Dalvik Virtual Machine (DVM)**; Android 5.0 replaced it with the **Android Runtime (ART)**. Compare ART with a desktop/server **JVM**:

| Aspect | Traditional JVM | Android Runtime (ART) |
|---|---|---|
| Bytecode | Java bytecode (.class/.jar), **stack-based** machine | **DEX bytecode** (.dex files), **register-based** - fewer instructions per operation, tuned for mobile |
| Compilation strategy | **JIT only**: interprets + compiles hot code at RUNTIME every run | **AOT + JIT hybrid**: compiles to native code at INSTALL (AOT, fast startup) plus JIT + profile-guided recompilation at runtime (Android 7+) |
| Startup speed | Slower cold start (interpret first) | Fast: native code already prepared at install |
| Memory/power | Designed for servers/desktops with ample RAM | Designed for battery/memory-constrained devices |
| Garbage collection | Various collectors (serial through G1) | Improved, concurrent/partial GC tuned for mobile; fewer pauses |
| Host environment | Runs on desktops/servers (Windows/Linux/macOS) | Runs on Android atop the Linux kernel, per-app instance |
| Purpose | Run general Java programs | Run sandboxed mobile apps with install-time optimization |

**Exam answer line:** the JVM executes stack-based Java bytecode with runtime-only JIT on general computers, while ART executes register-based DEX bytecode on mobile hardware and adds install-time AOT compilation (plus JIT with profiles) for faster startup, smoother execution, and mobile-tuned garbage collection; ART also replaced Dalvik to bring these improvements to Android.

---

## 12. Linux vs Android (QB 50) and Android's edge (QB 54, 55)

| Aspect | Linux (desktop/server) | Android |
|---|---|---|
| Base | Full Linux distro (kernel + GNU userland) | Linux kernel only as foundation + Android runtime/framework |
| UI | X11/Wayland desktops | Touch-first framework (Activities, Intents) |
| Apps | Native binaries via package managers | APK apps in Java/Kotlin on ART, sandboxed per-UID |
| Focus | General computing | Mobile: power management, sensors, telephony |
| Security | User accounts + sudo/root | Per-app sandbox UIDs + permission prompts + SELinux |

**QB 54/55 (why Android for mobile):** open source (free development), huge app ecosystem, Linux kernel gives proven power/security/driver base, ART optimizes for battery/memory, OHA hardware breadth, built-in services (GPS, SQLite, browser, maps), and per-app sandboxing suited to untrusted third-party apps.

---

## 13. Scenario answer frameworks

### 13.1 Load balancing justification (exam Q9A)

```text
1. Problem: one server = overload, slow responses, single point of failure.
2. Mechanism: balancer spreads requests across N nodes (round-robin/least-loaded),
   health-checks nodes, reroutes on failure.
3. Benefits: response time, utilization, fault tolerance, horizontal scalability.
4. Real-world example: festival-sale e-commerce traffic across server clusters,
   or a bank's transaction gateway.
5. Close: without it, traffic spikes cause outages; with it, capacity scales by
   adding nodes behind the same address.
```

### 13.2 Virtualization for testing (exam Q9B)

Use Section 6.2's five steps; close with: snapshots make every test reproducible and infections disposable.

### 13.3 fork/exec demo (exam Q10A)

Write the C code from Section 8.2, then the 4-point explanation (fork duplicate/COW, exec replace image, wait reap, shell pipeline analogy).

### 13.4 RMS numerical (QB 10)

```text
1. U = sum(Ci/Ti).
2. Compare with n(2^(1/n) - 1).
3. U <= bound -> schedulable. U > bound -> inconclusive (run the timeline).
4. Priority order = ascending periods.
```

---

## 14. Common exam mistakes

1. Saying EDF is optimal on multiprocessors (uniprocessor only).
2. Using RMS's bound as exact - it is sufficient-only; exceeding it does not prove failure.
3. Forgetting RMS priority = inverse of PERIOD, not of deadline or burst.
4. Confusing Type 1 (bare-metal) with Type 2 (hosted) hypervisors.
5. Saying containers boot guest OSes (they share the host kernel).
6. In fork/exec answers, forgetting that exec keeps the PID, and that wait() prevents zombies.
7. Mixing `fork` (new full context) with `clone` (shared structures = threads).
8. Claiming Android is NOT Linux-based, or that ART is a JVM port - ART runs DEX, not .class bytecode.
9. Writing ART does JIT only (it does AOT + JIT hybrid since Android 7).
10. Omitting the Android HAL layer or the Framework managers in architecture answers.
11. In distributed systems, forgetting all five transparency types (access, location, replication, concurrency, fault).
12. Confusing priority inversion with starvation (inversion = low task blocks high one via a lock).

---

## 15. Rapid revision

### 15.1 One-line definitions

| Term | Definition |
|---|---|
| Distributed OS | Multi-computer OS presenting a single-system image |
| Access/location/replication/concurrency/fault transparency | Hiding access method / physical site / copies / simultaneous users / failures |
| Middleware | Glue layer providing transparent communication and coordination between nodes |
| Layered / P2P / three-tier / SOA | Distributed architecture styles |
| Load balancing | Spreading requests across nodes for speed, utilization, and failover |
| Hadoop / MapReduce | Cluster storage+processing framework / map-then-reduce programming model |
| Tightly vs loosely coupled | Shared-memory multiprocessor vs networked independent computers |
| RTOS | OS guaranteeing processing within strict deadlines |
| Hard vs soft real-time | Miss = failure (airbag) vs miss = quality loss (video) |
| RMS | Static preemptive scheduling; shorter period = higher priority |
| RMS bound | U <= n(2^(1/n) - 1); sufficient-only schedulability test |
| EDF | Dynamic preemptive scheduling; earliest deadline first; optimal uniprocessor at U <= 1 |
| Priority inversion | High task blocked because low task holds a needed lock; fix = priority inheritance |
| Virtualization | Multiple isolated VMs on one physical machine via a hypervisor |
| Hypervisor Type 1 / 2 | Bare-metal / hosted-on-host-OS |
| Container | OS-level isolation sharing the host kernel (vs full hardware VM) |
| Linux components | Kernel + system libraries + system utilities |
| fork / exec / clone | Duplicate process / replace image / create sharing process (thread) |
| Process identity/environment/context | PID+credentials+personality / argv+env / scheduling+accounting+files+signals+VM |
| CFS | Linux fair scheduler running the least-vruntime task |
| Top half / bottom half | ISR split: minimal disabled-interrupt part vs deferred enabled part |
| need_resched | Flag deferring scheduler invocation to system-call exit |
| Android architecture | Apps -> Framework -> ART -> Native libs -> HAL -> Linux kernel |
| ART | Android Runtime: DEX bytecode with AOT+JIT; replaced Dalvik |
| Activity lifecycle | onCreate, onStart, onResume, onPause, onStop, onDestroy |
| OHA | 84-firm Open Handset Alliance developing open mobile standards |

### 15.2 Mnemonics

- Transparency: **A-L-R-C-F** = "All Layers Reduce Confusion Faults" (Access, Location, Replication, Concurrency, Fault).
- RMS bound numbers: **1.0, 0.828, 0.780 -> 0.693** (n = 1, 2, 3, infinity).
- Android layers: **A-F-R-N-H-K** = "Apps Frame Runtime Native HAL Kernel."
- fork/exec: **"fork copies, exec replaces, wait reaps."**
- Linux three parts: **K-L-U** = Kernel, Libraries, Utilities.

### 15.3 Quick reference

```text
RMS  : priority = 1/period;  U vs n(2^(1/n)-1)
EDF  : priority = nearest deadline;  schedulable iff U <= 1 (single CPU)
Hypervisor: Type1 bare-metal | Type2 hosted
fork : 0 in child, childPID in parent;  exec: new image, same PID
ART  : DEX + AOT + JIT + mobile GC   (JVM: .class + JIT only)
Android: Apps/Framework/ART/NativeLibs/HAL/LinuxKernel
```

---

## 16. Practice questions

### 16.1 MCQs

1. Which transparency hides that a resource is a replica?
   - A) access
   - B) location
   - C) replication
   - D) concurrency

2. In a P2P system, each node acts as:
   - A) client only
   - B) server only
   - C) both client and server
   - D) router only

3. The middleware layer's job is:
   - A) rendering UI
   - B) business rules
   - C) inter-component communication and coordination
   - D) disk formatting

4. RMS assigns priorities by:
   - A) deadline
   - B) period (shorter = higher)
   - C) arrival time
   - D) burst time

5. For n=3, the RMS utilization bound is about:
   - A) 1.0
   - B) 0.828
   - C) 0.780
   - D) 0.693

6. EDF is optimal on:
   - A) multiprocessors
   - B) uniprocessors
   - C) distributed systems
   - D) GPUs

7. Priority inversion is fixed by:
   - A) aging
   - B) priority inheritance
   - C) longer quanta
   - D) spooling

8. A Type 1 hypervisor runs:
   - A) inside Windows
   - B) directly on hardware
   - C) inside a browser
   - D) only in the cloud

9. Containers differ from VMs because containers:
   - A) boot a full guest OS
   - B) share the host kernel
   - C) need VT-x
   - D) cannot be isolated

10. Linux kernel code and data structures live in:
    - A) one single address space
    - B) separate per-module spaces
    - C) user space
    - D) swap space

11. fork() returns to the PARENT:
    - A) 0
    - B) the child's PID
    - C) -1 always
    - D) the parent's PID

12. Which call creates a thread-like process sharing parent data structures?
    - A) fork
    - B) exec
    - C) clone
    - D) wait

13. CFS schedules the task with the:
    - A) highest nice value
    - B) least vruntime
    - C) longest period
    - D) earliest deadline

14. In an ISR split, the bottom half runs:
    - A) with interrupts disabled
    - B) with interrupts enabled, deferred
    - C) in user mode
    - D) only at boot

15. ART compiles apps:
    - A) JIT only
    - B) AOT only
    - C) AOT + JIT hybrid
    - D) never compiles

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | C | Replication transparency hides copies |
| 2 | C | Peers are equal clients+servers |
| 3 | C | Middleware glues components |
| 4 | B | RMS = rate monotonic (period-based) |
| 5 | C | 3(2^(1/3)-1) = 0.780 |
| 6 | B | EDF optimal on uniprocessor |
| 7 | B | Inherit the high priority while holding |
| 8 | B | Type 1 = bare-metal |
| 9 | B | Containers share the host kernel |
| 10 | A | Monolithic single address space |
| 11 | B | Parent receives child's PID |
| 12 | C | clone shares parent structures |
| 13 | B | CFS = least vruntime first |
| 14 | B | Bottom halves defer work enabled |
| 15 | C | ART hybrid AOT+JIT |

---

### 16.2 Short-answer questions

**Q1. Define a distributed OS and list four benefits.**

**Answer:** An OS letting applications run across interconnected computers with a single-system image. Benefits: resource sharing, scalability, fault tolerance, transparency (also performance, cost, collaboration, availability).

---

**Q2. What is an RTOS? Give its two types with examples.**

**Answer:** An OS that processes events within strict deadlines. Hard RT: deadline miss = failure (airbag, pacemaker). Soft RT: occasional misses tolerable (video streaming, conferencing).

---

**Q3. State the RMS principle and its bound for n=3.**

**Answer:** Static preemptive scheduling where priority is inversely proportional to the period; a set is schedulable if U = sum(Ci/Ti) <= n(2^(1/n) - 1) = 0.780 for n = 3 (sufficient condition).

---

**Q4. Why is EDF called dynamic?**

**Answer:** Priorities are recomputed at every scheduling point by remaining deadline, so a task's priority changes over time and newer earlier-deadline tasks preempt running ones.

---

**Q5. Define virtualization and name two hypervisor examples.**

**Answer:** Creating multiple isolated VMs (virtual CPU/RAM/storage) on one physical machine via a hypervisor; examples: VirtualBox, VMware, Hyper-V, Citrix.

---

**Q6. Differentiate fork() and exec().**

**Answer:** fork() duplicates the calling process (child gets copied address space; 0 to child, child's PID to parent); exec() replaces the current process image with a new program keeping the same PID.

---

**Q7. What is top half / bottom half splitting?**

**Answer:** ISR split for shorter disabled-interrupt windows: the top half does minimal urgent work with interrupts disabled; the bottom half runs deferred with interrupts enabled via a mini-scheduler that stops bottom halves interrupting each other.

---

**Q8. Name the six Android architecture layers.**

**Answer:** Applications, Android Framework, Android Runtime (ART), Native C/C++ libraries, Hardware Abstraction Layer, Linux kernel.

---

### 16.3 Long-answer questions

**Q1. Justify load balancing in distributed systems with a real-world example (exam Q9A).**

**Answer:** Use the Section 13.1 framework: problem -> mechanism -> four benefits -> festival-sale e-commerce example -> conclusion.

---

**Q2. Apply virtualization to set up isolated application-testing environments (exam Q9B).**

**Answer:** Use Section 6.2: hypervisor install, one VM per OS/browser configuration, snapshot + rollback for clean state, parallel clones, safe malware testing, exportable images; close with reproducibility + host-protection benefits.

---

**Q3. Show how fork() and exec() create processes in Linux (exam Q10A).**

**Answer:** Section 8.2 code + explanation: fork duplicates (COW, return values), exec replaces the image keeping the PID, wait reaps; mention clone for threads and the zombie-prevention role of wait.

---

**Q4. Compare the Android runtime environment with the traditional JVM (exam Q10B).**

**Answer:** Section 11 table: bytecode (stack .class vs register DEX), compilation (JIT vs AOT+JIT hybrid), startup, memory/power tuning, GC, host; conclude with the ART-replaced-Dalvik improvement line.

---

**Q5. Apply RMS to a task set and determine schedulability (QB 10).**

**Answer:** Section 4 method: compute U, compare with n(2^(1/n)-1), decide or run the timeline; demonstrate with the pass example (U = 0.65 <= 0.780) and note the slide example (U = 0.833 > 0.780) is inconclusive-but-schedulable.

---

**Q6. Compare RMS and EDF (QB 12, 49).**

**Answer:** Section 5.1 table: static vs dynamic priorities, bounds (0.780-ish vs 1.0), overhead, overload behavior, workload fit.

---

**Q7. Analyze Android's security mechanisms for app isolation (QB 37, 39).**

**Answer:** Per-app UID sandbox at kernel level; permission model (manifest + runtime prompts); SELinux; APK signing; sandboxed IPC via Content Providers; storage encryption.

---

**Q8. Explain the Android Activity lifecycle with code (QB 35, 48).**

**Answer:** Callback list and typical flows (launch, background, return, destroy) from Section 10.2; include onSaveInstanceState note for process-death restoration.

---

**Q9. Analyze Linux memory management (QB 31, 40).**

**Answer:** Virtual address spaces per process; page tables + MMU + TLB (Unit 3 link); demand paging; buddy allocator for frames; slab allocator for kernel objects; page cache; swap.

---

**Q10. Evaluate Linux as a distributed OS platform (QB 53).**

**Answer:** Strengths: free/standardized networking stack, cluster software (Hadoop runs on Linux), containers (Docker/LXC), NFS, no per-node licensing; weaknesses: no single-system-image OS by default (needs clustering middleware); conclusion: excellent platform basis for distributed systems.

---

## 17. Glossary

| Term | Meaning |
|---|---|
| Single-system image | Distributed system appearing as one centralized OS |
| Three-tier | Presentation/application/data separation |
| SOA | Service-oriented architecture: reusable network-exposed services |
| Domino effect | Overloaded EDF missing many deadlines together |
| Response-time analysis | Exact RT schedulability check: R = C + interference of higher tasks |
| VMM | Virtual machine monitor = hypervisor |
| Paravirtualization | Guest modified to cooperate with the hypervisor for speed |
| COW | Copy-on-write: fork shares pages until one side writes |
| Personality | Linux per-process flag altering system-call semantics for emulation |
| vruntime | CFS virtual runtime: fair-share accounting variable |
| swap map | 4.3BSD structure tracking swap-space usage per process |
| DVM | Dalvik Virtual Machine: ART's register-based predecessor |
| AOT | Ahead-of-time compilation to native code at install |
| HAL | Hardware abstraction layer standardizing driver interfaces |
| Sandbox | Isolated execution domain (Android: one Linux UID per app) |

---

## 18. Full-course checklist (OS Units 1-5)

- [ ] **U1:** evolution, OS types, monolithic vs microkernel, system calls/interrupts/boot, PCB, 5 states, fork/exec/wait, 3 schedulers, solve FCFS/SJF/SRTF/priority/RR with Gantt charts.
- [ ] **U2:** M-P-B + Peterson's proof, semaphores (binary vs counting), 4 classic problems, IPC, Coffman conditions, prevention/avoidance/detection/recovery, run the Banker's algorithm end to end, RAG cycle rules.
- [ ] **U3:** logical vs physical, contiguous fixed/variable + First/Best/Worst Fit, fragmentation + compaction, paging vs segmentation, demand paging 8 steps, solve FIFO/LRU/OPT simulations, Belady's anomaly, thrashing.
- [ ] **U4:** FCB, access methods, directory structures + implementations, mounting, sharing/protection (RWX), VFS, 3 allocation methods + 4 free-space techniques, disk structure, solve FCFS/SSTF/SCAN with conventions.
- [ ] **U5:** transparency types + architectures + load balancing, RMS bound + EDF optimality, hypervisor types + container vs VM, Linux process model + fork/exec demo + CFS + top/bottom halves, Android architecture + Activity lifecycle + ART vs JVM.

---

**Congratulations: the OS course is complete.** All five units now live in `College_Studies/Operating_System/01_Study_Notes/`, matching the Data Engineering set in `College_Studies/Data_Engineering/01_Study_Notes/`.
