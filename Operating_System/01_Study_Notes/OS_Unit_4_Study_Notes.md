# Unit 4: Storage Management (File Systems and Disks)

**Course:** 23CSE3004 - Operating System  
**Unit:** IV - Storage Management  
**Course outcome focus:** CO4  
**Prepared from:** `PPT_Unit - IV.pptx` (114 slides), `Unit IV.pdf` (32-question bank), and the 23CSE3004 end-semester question paper.

---

## 0. How to use these notes

1. Read Sections 1-10 for the file-system theory and Sections 11-14 for disks.
2. Learn the three allocation-method comparisons and the four free-space techniques - the QB asks both as direct comparisons.
3. Master the disk-scheduling numerical method in Section 13. The exam gives 5 marks for one SCAN simulation; the QB has FCFS, SSTF, and SCAN questions.
4. Use Section 17 for revision and Section 18 for practice.

**Exam pattern signal (end-sem paper):** CO4 questions are Q7A (mounting vs unmounting, L3), Q7B (directory implementation methods, L4), Q8A (hard disk structure, L3), Q8B (SCAN disk-scheduling numerical, L5). Prepare both the theory tables and the scheduling method.

---

# PART A: FILE-SYSTEM INTERFACE

## 1. File concept, attributes, and operations

### 1.1 What a file is

A **file** is a logical storage unit that stores data, information, or program instructions on a storage device (disk, SSD, flash). The OS manages files through the file system, which organizes, retrieves, and controls access.

Characteristics:

- **Persistent:** data survives after the program terminates.
- **Named:** identified by a unique name within a directory.
- **Structured:** data in a specific format (text, binary, and so on).
- **OS-managed:** access, security, and organization controlled by the OS.

### 1.2 File attributes (stored in the directory structure on disk)

| Attribute | Meaning |
|---|---|
| Name | The only human-readable information |
| Identifier | Unique tag (number) inside the file system |
| Type | Needed by systems supporting multiple types |
| Location | Pointer to the file's position on the device |
| Size | Current file size |
| Protection | Controls who can read/write/execute |
| Time, date, user ID | For protection, security, usage monitoring |

### 1.3 File Control Block - FCB (QB 4)

The **FCB** is the storage structure holding all information about an open file (UNIX calls it an inode). Purpose: let the OS manage, locate, and protect the file.

| FCB component | Purpose |
|---|---|
| File permissions (protection info) | Who can read/write/execute |
| Dates | Creation, last access, last modification |
| Owner and group IDs | For access control and accounting |
| File size | Current length |
| Data block pointers | Where the file's blocks live on disk |
| Open count | How many processes have the file open |

### 1.4 File types and operations

| Type | Examples |
|---|---|
| Text | .txt, .log |
| Binary | .exe, .bin |
| Executable | .exe, .sh |
| System | .dll, .sys |
| Multimedia | .mp3, .jpg |
| Database | .db, .sql |

Operations (a file is an abstract data type): **create, open** (find directory entry, load into memory), **write** (at write pointer), **read** (at read pointer), **reposition/seek**, **delete, truncate, close** (copy updated entry back to disk).

---

## 2. Access methods (QB 2, 9, 29, 30, 31)

| Method | How it works | Best for |
|---|---|---|
| **Sequential access** | Read/write one record after another in linear order; the pointer moves sequentially | Text files, log files, tape-like processing |
| **Direct (random) access** | Jump to any position via `seek(n)`; no need to read earlier data | Databases, binary files, large unstructured datasets |
| **Indexed access** | An index table stores byte offsets/keys pointing to records; look up the index, then fetch | DBMS record lookup, large files with keyed records |

**Applying them (QB 2, 9):** media streaming = sequential access (playback reads frames in order); database lookup = indexed; editing a specific record = direct. **QB 29 (direct-access limits on large unstructured files):** the application must manage record placement itself (no built-in ordering), search costs grow without an index, and random access to cold regions causes many seeks. **QB 30/31 (performance):** sequential reads exploit prefetching and are fastest for bulk scans; random access to large datasets pays a seek per access unless grouped/indexed.

---

## 3. Directory structures

### 3.1 Basics

A **directory** is a collection of nodes (entries) containing information about all files; both directories and files reside on disk. Disks subdivide into **partitions** (minidisks/slices), which may be raw (no file system) or formatted; the entity containing a file system is a **volume**, tracked by the device directory / volume table of contents.

**Directory operations:** search for a file, create a file, delete a file, list a directory, rename a file, traverse the file system.

**Organization goals:** efficiency (fast locating), naming convenience (two users may name different files identically; one file may have several names), grouping (logical grouping by property).

### 3.2 The four directory structures (QB 3, 5, 10)

| Structure | How it works | Advantages | Problems |
|---|---|---|---|
| **Single-level** | One directory holds all files for all users | Simple | Naming collisions across users; hard to group; searching long lists |
| **Two-level** | One master directory; one separate user directory (UFD) per user | Solves name conflicts between users; some protection | Still no grouping within a user; isolates users from each other |
| **Tree (hierarchical)** | Directories contain files and subdirectories; one root | Efficient searching, grouping capability, absolute/relative paths, current working directory (`cd /spell/mail/prog`, `mkdir`, `rm`) | Deleting a directory deletes its whole subtree; files belong to exactly one parent |
| **Acyclic graph** | Tree + shared subdirectories/files (links/aliases) | Sharing: one file, several names (aliasing) | Deleting a shared file creates dangling pointers; fixes: backpointers, entry-hold-count, or `link` entries resolved by following the pointer |
| **General graph** | Arbitrary graph with cycles possible | Maximum flexibility | Cycles break searches/deletions; guarantee acyclicity by allowing links only to files, or garbage collection, or cycle detection on each new link |

**QB 1/10 (university hierarchy):** root -> Departments -> each Department -> Courses -> Student records; each student's files nest under their course folder, giving unique paths, grouping, and fast subtree operations. **QB 3 (two-level prevents conflicts):** user A's `report.txt` lives in A's UFD, user B's different `report.txt` in B's UFD; the full path (A/report.txt vs B/report.txt) disambiguates.

### 3.3 Directory implementation (exam Q7B)

| Method | How it works | Advantages | Disadvantages |
|---|---|---|---|
| **Linear list** | List of file-name entries, each with a pointer to the data blocks | Simple to program | Linear search is time-consuming; sorted variants (linked list, B+ tree) speed it up |
| **Hash table** | Hash of the file name -> entry in the linear list | Much faster search | Collisions (two names hash to the same slot) need chained overflow; fixed entry sizes; hard to order alphabetically |

**Answer line (exam Q7B):** linear list for simplicity, hash table for speed; real systems combine (hash into a sorted structure) and B+ trees when ordered listing matters.

---

## 4. File-system mounting (exam Q7A)

A file system must be **mounted** before its files are accessible. Mounting attaches the file system at a **mount point** (an existing directory), merging its volume directory tree into the namespace.

| Aspect | Mounting | Unmounting |
|---|---|---|
| When | Before first access, at boot or on demand (`mount` command) | At shutdown or administratively (`umount`) |
| Action | Consistency check of metadata; add to the mount table; make files visible | Flush dirty buffers, remove from mount table, detach the tree |
| Effect | The mounted volume's root appears at the mount point | Files under the mount point become inaccessible until remounted |

Exam line: mounting connects a volume's tree at a mount point and registers it in the mount table after a metadata consistency check; unmounting flushes buffers, removes it from the mount table, and detaches the tree safely.

---

## 5. File sharing and protection

### 5.1 Sharing

- Multi-user systems share files via **user IDs** (per-user permissions) and **group IDs** (group access rights); each file has an owner and a group.
- **Remote file systems:** manual (FTP), semi-automatic (WWW), or seamless distributed file systems. Client-server model: clients mount remote file systems. **NFS** = standard UNIX protocol; **CIFS** = standard Windows protocol. Distributed information systems (LDAP, DNS, NIS, Active Directory) unify the needed naming/identity info.
- **Failure modes:** local: metadata corruption; remote adds network/server failures. **Stateless protocols** (NFS v3) carry all request info, easing recovery but with less security; stateful protocols keep per-request state.
- **Consistency semantics:** define how simultaneous multi-user access behaves. UNIX UFS: writes to an open file are immediately visible to other users of the same open file (shared file pointer). Andrew File System (AFS): **session semantics** - writes become visible only to sessions that open the file after it is closed.

**Local vs remote sharing (QB 17):** local sharing happens within one machine through the same file system and protection scheme; remote sharing crosses a network via protocols (NFS/CIFS), adding identity mapping, latency, network/server failure modes, and consistency-semantics issues.

### 5.2 Protection (QB 7, 19)

The owner controls **what can be done** (access types: read, write, execute, append, delete, list) and **by whom**.

UNIX model - mode bits RWX per class:

```text
             RWX
owner access   7  = 1 1 1
group access   6  = 1 1 0
public access  1  = 0 0 1

chgrp  G  game        // attach group G to file "game"
chmod  761  game      // set owner/group/public modes
```

Windows uses **access-control lists (ACLs)** per object. **Single-user vs multi-user (QB 19):** single-user systems need only simple per-file flags (no identity), while multi-user systems require user/group identity, per-class permission bits or ACLs, ownership, and audit trails.

**How protection mechanisms work (QB 7):** the OS checks the requester's identity against the file's permission data on every open/access; unauthorized operations are denied at the system-call boundary in kernel mode.

---

# PART B: FILE-SYSTEM IMPLEMENTATION

## 6. File-system structure and implementation

Layered view (top to bottom): application programs -> logical file system (manages metadata/FCBs) -> file-organization module (allocation, free-space manager) -> basic file system (issues generic commands) -> I/O control (device drivers, interrupts) -> devices.

Implementation facts worth writing in exams:

- The OS keeps a **mount table** (mounts, mount points, file-system types).
- **Open()** searches the directory, loads the FCB into the open-file table, and returns a **file handle**; buffers hold data blocks from secondary storage; **read()** eventually copies data into the user process's memory.
- A partition is a volume (cooked, with a file system) or raw. The **boot block** holds enough code to load the kernel (or a multi-OS boot manager). The **root partition** contains the OS and mounts at boot; other partitions mount automatically or manually.

### Virtual File System - VFS (QB 16)

VFS provides an object-oriented layer that lets the **same system-call interface** work for many file-system types (local and network). It separates generic operations from implementation details, implements **vnodes** (holding inodes or network file details), and dispatches each operation to the correct file-system routine through function tables.

Linux VFS defines four object types: **inode, file, superblock, dentry**; every object carries a pointer to a function table (addresses of the routines implementing that operation). Benefit (QB 16): one API over multiple file systems = abstraction and easy addition of new file systems.

---

## 7. Allocation methods (QB 8, 11, 14, 18, 20, 21, 22, 25, 26, 28)

### 7.1 Contiguous allocation

Each file occupies a set of **contiguous** blocks; the directory records only the starting block number and length.

- Advantages: simple; supports random access directly (start + offset).
- Disadvantages: wasteful (dynamic storage-allocation problem: external fragmentation); **files cannot grow** easily.

**Extent-based systems** (newer file systems, e.g., Veritas) relax this: a file consists of one or more **extents** (contiguous block runs), keeping most contiguous benefits with more flexibility.

### 7.2 Linked allocation

Each file is a **linked list of disk blocks** scattered anywhere; each block holds a pointer to the next; the last pointer is nil.

- Advantages: no external fragmentation; files grow freely; no compaction.
- Disadvantages: sequential traversal only - locating block i takes i reads (many I/Os and seeks); pointer storage per block; **reliability problem** (one lost pointer breaks the chain); clustering helps speed but adds internal fragmentation.

**FAT (File Allocation Table) variation:** one table at the volume start, indexed by block number, chaining the file's blocks; like a linked list but **faster on disk and cacheable**, and allocation of a new block is simple.

### 7.3 Indexed allocation

Each file gets an **index block**: an array of pointers to its data blocks.

- Advantages: direct/random access without external fragmentation; supports dynamic file growth.
- Disadvantages: index-block overhead; small files waste most of an index block; huge files need linked index blocks or multi-level indexes.

**Sizing example (QB 20):** a file of 800 KB stored in 4 KB blocks needs 800/4 = **200 data blocks**. A 4 KB index block holding 4-byte pointers stores 4096/4 = **1024 pointers**, so **one index block is enough**; the block structure is: one index block listing pointers 0..199 to the 200 data blocks. (Slides' sizing example: 256 KB file with 512-byte blocks = 512 pointers -> one 512-byte-per-entry index block suffices; two-level index with 4 KB blocks stores 1,024 four-byte pointers -> up to 1,048,576 data blocks = 4 GB files.)

**UNIX combined scheme (UFS):** inode holds 12 direct pointers + single, double, and triple indirect pointers - small files need only direct pointers, huge files use indirect levels.

### 7.4 The big comparison table (QB 14, 18, 25)

| Criterion | Contiguous | Linked | Indexed |
|---|---|---|---|
| Access speed (random) | Excellent (direct) | Poor (i reads for block i) | Good (index lookup + 1 read) |
| Sequential access | Excellent | Good | Good |
| External fragmentation | Yes (dynamic allocation problem) | None | None |
| Internal fragmentation | No | Clustering adds some | Index-block waste for small files |
| File growth | Hard (may need relocation) | Easy | Easy (free index slots) |
| Metadata overhead | Start + length only | Pointer per block | One or more index blocks |
| Reliability | High (no pointers) | Weak (lost pointer breaks chain) | Good (lose index = lose file) |
| Best for | Fixed-size, sequential media | Append-heavy logs | **Small, random-access files (QB 26, 28)** |

**Verdict for small random-access files (QB 26, 28):** indexed allocation - direct access through the index without traversing blocks, no external fragmentation, and growth support; contiguous fails to grow, linked requires traversal per access.

---

## 8. Free-space management (QB 12, 13, 15, 23, 24, 27)

The free-space list tracks which disk blocks are free. Four classic techniques:

### 8.1 Bitmap (bit vector)

One bit per disk block: **1 = free, 0 = occupied** (course convention; some texts invert it). A 16-block disk where blocks 1,2,7,8,15,16 are occupied reads: `0 0 1 1 1 1 0 0 1 1 1 1 1 1 0 0` (bits for blocks 0-15).

- Advantages: simple; low memory; easy to find free runs.
- Disadvantages: scanning the whole vector is inefficient for huge disks (unless tuned word-wise).

### 8.2 Linked list

All free blocks chained: the free-list head points to the first free block; each free block stores the next free block's address; the last holds null. (Example: head -> block 5 -> 6 -> ... -> null.)

- Advantages: no wasted space beyond pointers; dynamic growth is easy.
- Disadvantages: traversal needs reading each block (I/O time); pointer maintenance grows with list size; not efficient for iteration.

**Bitmap vs linked list (QB 12, 27):** bitmap gives O(1)-ish lookup of free runs and compact storage but scales poorly to huge disks; linked list scales storage to the number of free blocks but every allocation decision may cost multiple I/Os - performance depends on workload (allocation-heavy workloads prefer bitmaps kept in memory).

### 8.3 Grouping

A modification of the linked list: the **first free block stores the addresses of n free blocks**, and the last of those n points to the next group of n free-block addresses.

**Course example:** free blocks 3,4,5,6,9,10,11,12,13,14; occupied 1,2,7,8,15,16. Block 3 stores the addresses of 4, 5, 6 (and so on per group size).

- Advantage: addresses of a large number of free blocks are found quickly.
- Disadvantage: one block becoming occupied may force changes through the list.

### 8.4 Counting

Exploits the fact that frees/allocations often happen in contiguous runs: each free-list entry stores only the **address of the first free block + the count n** of following free blocks.

**Course example (16-block disk):** an entry (address 3, count 4) represents free blocks 3, 4, 5, 6 - wait, per the slides: block 3 is the first free block representing 4 free blocks together; the first occupied block (9) similarly represents the 6 occupied ones.

- Advantage: allocating/releasing a bunch of contiguous blocks is fast; the list stays tiny (minimizes metadata - QB 24).
- Disadvantage: needs contiguous-run patterns; per-entry storage is larger.

**Comparison (QB 15):** bitmap = simple and fast lookup, memory grows with disk size; grouping = fast bulk discovery of free blocks, but list updates on any single allocation; counting = smallest list and fastest bulk operations under contiguous patterns. Also: **ZFS space maps** (metaslabs + counting-format logs) and **Volume Shadow Copy** (Windows backup copies for recovery) round out modern practice.

**Consistency protection (slides):** the free-list pointer/bitmap must match disk and memory; the safe order is: set the disk bit, allocate the block, then set the memory bit.

---

## 9. Efficiency, performance, and recovery

- **Efficiency** depends on: allocation and directory algorithms, the data kept in directory entries, pre-allocation vs as-needed metadata, and fixed vs varying data-structure sizes.
- **Performance:** keep data and metadata close; use a **buffer cache** for frequent blocks; **synchronous writes** must hit disk before acknowledgment (safer, slower); **asynchronous writes** are buffered and faster (common); **free-behind and read-ahead** optimize sequential access; reads are often slower than writes.
- **Recovery:** **consistency checking** (fsck-style: compare directory/metadata with data blocks, attempt fixes - slow, sometimes fails) plus **backups** (disk to tape/other media) with restore to recover lost files or whole disks.

---

# PART C: MASS-STORAGE STRUCTURE

## 10. Disk structure (exam Q8A)

### 10.1 Physical components (draw this)

```text
             spindle (rotation)
                |
      +---------------------+
   ---| platter 0 (surface) |---   <- read-write head on each surface
      |  track oooooo       |
      |   sector[]          |
      +---------------------+
   ---| platter 1           |---
      +---------------------+
```

| Component | Meaning |
|---|---|
| Platter | Circular metal/glass recording surface; a disk has several |
| Surface | Top/bottom of a platter; each has its own read-write head |
| Track | Concentric ring on a surface |
| Sector | Smallest addressable unit of a track (transfer unit; often 512 bytes) |
| Cylinder | The set of tracks at the same radius across all surfaces |
| Spindle + actuator | Rotates platters (60-200 rotations/sec); moves the arm holding heads |
| Head crash | Head contacting the disk surface -> data destruction |

### 10.2 Key terms

- **Transfer rate:** rate of data flow between drive and computer.
- **Positioning time (random-access time)** = **seek time** (move arm to the cylinder) + **rotational latency** (wait for the sector to rotate under the head).
- Disks are addressed as a **1-D array of logical blocks** (smallest transfer unit), mapped sequentially: sector 0 = first sector of the first track of the outermost cylinder, then through that cylinder's tracks, then outward-in through the cylinders.
- Drives attach via I/O buses: EIDE, ATA, SATA, USB, Fibre Channel, SCSI.

**Exam answer skeleton (Q8A):** platters/surfaces -> tracks -> sectors; cylinders; spindle rotation 60-200 rps; heads on an actuator arm; access time = seek + rotational latency (+transfer); head crash risk; logical block mapping; bus types.

## 11. Disk scheduling

**Goal:** use the hardware efficiently - fast access time and disk bandwidth. Since **seek time ~ seek distance**, scheduling algorithms order pending requests to minimize head movement.

The six algorithms (case study):

| Algorithm | Rule | Pros | Cons |
|---|---|---|---|
| **FCFS** | Serve in arrival order | Fair, simple | High seek time when requests scatter |
| **SSTF** | Serve the request closest to the current head | Low average seek time | Starvation of far requests; direction changes |
| **SCAN** (elevator) | Move in one direction serving requests, reach the disk END, reverse | Fairer than SSTF; no starvation | Requests at extremes wait for a full sweep; goes to disk end needlessly |
| **C-SCAN** | Like SCAN but, after reaching the end, jump to the other end and sweep the same direction again | Uniform wait time (circular service) | More movement than SCAN |
| **LOOK** | Like SCAN but reverse at the LAST REQUEST (no trip to the end) | Avoids useless end-to-end travel | Still directional swings |
| **C-LOOK** | Like C-SCAN but jumps only to the LOWEST request (not the end) | Reduces unnecessary movement | Slightly more complex |

**Selection guidance (slides):** SSTF is common and appealing; SCAN/C-SCAN suit heavy disk loads; performance depends on the number and types of requests and on the file-allocation method; keep the scheduler a replaceable module; **SSTF or LOOK is a reasonable default**. For modern SSDs, seek time is negligible - wear leveling and other optimizations matter instead.

---

## 12. Swap-space management

**Swap space:** disk space used by virtual memory as an extension of main memory. It can be carved out of the normal file system or (more commonly) placed in a separate raw partition for faster I/O.

- **4.3BSD:** allocates swap space when a process starts (holding text and data segments); the kernel tracks usage with **swap maps**.
- **Solaris 2:** allocates swap space only when a page is actually forced out of physical memory, not at page creation.

---

## 13. Worked disk-scheduling numericals (step by step)

### 13.1 Universal method

```text
1. Note: initial head position, direction (if any), and the disk range
   (assume 0-199 unless the question states otherwise - STATE YOUR ASSUMPTION).
2. FCFS   : total = sum of |consecutive differences| in arrival order.
3. SSTF   : repeatedly service the unserviced request closest to the head;
            update the head; sum the jumps.
4. SCAN   : sweep in the given direction to the DISK END, servicing requests
            on the way; reverse; service the rest. Total = sum of jumps
            (including the travel to the end).
            (LOOK variant: reverse at the LAST REQUEST instead - state which
             convention you use.)
5. C-SCAN : sweep in one direction to the disk end, JUMP to the opposite end,
            continue in the SAME direction.
6. LOOK / C-LOOK : same sweeps but turn/jump at the extreme REQUESTS.
7. Report: servicing order + total head movement (cylinders).
```

### 13.2 Worked Problem A (QB 32): FCFS

Queue [82, 170, 43, 140, 24, 16, 190], head at 61.

```text
61 -> 82 -> 170 -> 43 -> 140 -> 24 -> 16 -> 190
Jumps: 21 + 88 + 127 + 97 + 116 + 8 + 174 = 631
```

**Total head movement = 631 cylinders.**

### 13.3 Worked Problem B (QB 33): FCFS

Queue [30, 110, 25, 75, 15, 60], head at 40.

```text
Jumps: |40-30|=10, |30-110|=80, |110-25|=85, |25-75|=50, |75-15|=60, |15-60|=45
Total = 10+80+85+50+60+45 = 330
```

**Total seek distance = 330 cylinders.**

### 13.4 Worked Problem C (QB 34): FCFS

Queue [45, 10, 130, 150, 35], head at 100.

```text
Jumps: 55 + 35 + 120 + 20 + 115 = 345
```

**Total head travel = 345 cylinders.**

### 13.5 Worked Problem D (QB 35): SSTF

Queue [30, 110, 25, 75, 15, 60], head at 40.

```text
From 40: distances 30->10, 25->15, 60->20, 75->35, 15->25, 110->70
Serve 30 (10). From 30: 25 (5).  From 25: 15 (10). From 15: 60 (45).
From 60: 75 (15). From 75: 110 (35).
Order: 40 -> 30 -> 25 -> 15 -> 60 -> 75 -> 110
Total = 10+5+10+45+15+35 = 120
```

**Total head movement = 120 cylinders.**

### 13.6 Worked Problem E (QB 36): SSTF

Queue [45, 10, 130, 150, 35], head at 100.

```text
From 100: 130 (30) closest -> serve 130. From 130: 150 (20).
From 150: 45 (105). From 45: 35 (10). From 35: 10 (25).
Order: 100 -> 130 -> 150 -> 45 -> 35 -> 10
Total = 30+20+105+10+25 = 190
```

**Total seek distance = 190 cylinders.**

### 13.7 Worked Problem F (QB 37): SSTF

Queue [25, 60, 15, 95, 130], head at 50.

```text
From 50: 60 (10) -> 25 (35) -> 15 (10) -> 95 (80) -> 130 (35)
Order: 50 -> 60 -> 25 -> 15 -> 95 -> 130
Total = 10+35+10+80+35 = 170
```

**Total head movement = 170 cylinders.**

### 13.8 Worked Problem G (PPT case study): FCFS, SSTF, SCAN compared

Queue [98, 183, 37, 122, 14, 124, 65, 67], head at 53, disk 0-199.

**FCFS:**

```text
53 -> 98 -> 183 -> 37 -> 122 -> 14 -> 124 -> 65 -> 67
Jumps: 45+85+146+85+108+110+59+2 = 640
```

**Total = 640 cylinders** (matches the slide).

**SSTF:**

```text
From 53: closest is 65 (12). Then 67 (2), 37 (30), 14 (23), 98 (84),
         122 (24), 124 (2), 183 (59).
Order: 53 -> 65 -> 67 -> 37 -> 14 -> 98 -> 122 -> 124 -> 183
Total = 12+2+30+23+84+24+2+59 = 236
```

**Total = 236 cylinders** (matches the slide).

**SCAN - direction toward 0 first (Silberschatz convention):**

```text
Down: 53 -> 37 -> 14 -> 0 (disk end)     [53 cylinders]
Up:   0 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183   [183 cylinders]
Order: 53 -> 37 -> 14 -> 0 -> 65 -> 67 -> 98 -> 122 -> 124 -> 183
Total = 53 + 183 = 236 cylinders (strict SCAN)
```

**LOOK-style variant** (reverse at the lowest request 14 instead of the disk end): total = (53-14) + (183-14) = 39 + 169 = **208 cylinders** - this is the number many textbook solutions quote for this example. **State your convention and disk range in the exam.** (Up-first strict SCAN would be (199-53) + (199-14) = 146 + 185 = 331.)

### 13.9 Worked Problem H (QB 38): SCAN, direction right

Queue [25, 140, 65, 10, 90, 170, 45], head at 80, disk 0-199.

```text
Right: 80 -> 90 -> 140 -> 170 -> 199 (end)   [119]
Left:  199 -> 65 -> 45 -> 25 -> 10           [189]
Order: 90, 140, 170, (199), 65, 45, 25, 10
Total = 119 + 189 = 308
```

**Total head movement = 308 cylinders** (strict SCAN; LOOK-style reverse at 170 gives 250).

### 13.10 Worked Problem I (QB 39): SCAN, direction left

Queue [22, 75, 120, 35, 180, 95, 10], head at 60, disk 0-199.

```text
Left:  60 -> 35 -> 22 -> 10 -> 0 (end)       [60]
Right: 0 -> 75 -> 95 -> 120 -> 180           [180]
Order: 35, 22, 10, (0), 75, 95, 120, 180
Total = 60 + 180 = 240
```

**Total head movement = 240 cylinders** (LOOK-style reverse at 10 gives 220).

### 13.11 Worked Problem J (QB 40): SCAN, direction right

Queue [25, 90, 140, 60, 180], head at 120, disk 0-199.

```text
Right: 120 -> 140 -> 180 -> 199 (end)        [79]
Left:  199 -> 90 -> 60 -> 25                 [174]
Order: 140, 180, (199), 90, 60, 25
Total = 79 + 174 = 253
```

**Total head movement = 253 cylinders** (LOOK-style reverse at 180 gives 215).

### 13.12 Worked Problem K (exam Q8B): SCAN, toward 0 first

Requests [53, 44, 88, 80, 40, 100, 150, 25], head at 36, disk 0-199, moving toward 0 first.

```text
Left:  36 -> 25 -> 0 (end)                   [36]
Right: 0 -> 40 -> 44 -> 53 -> 80 -> 88 -> 100 -> 150   [150]
Order: 25, (0), 40, 44, 53, 80, 88, 100, 150
Total = 36 + 150 = 186
```

**Total head movement = 186 cylinders.**

---

## 14. Scenario answer frameworks

### 14.1 Choosing an allocation method (QB 25, 26, 28)

```text
1. Workload: file sizes, growth pattern, access pattern (sequential vs random).
2. Contiguous: fastest random access, but no growth + external fragmentation.
3. Linked: grows freely, no external fragmentation, but i I/Os for block i.
4. Indexed: index gives direct access + growth; costs index overhead.
5. Verdict by workload:
   - small random-access files -> indexed
   - fixed-size sequential media -> contiguous
   - append-only logs -> linked/FAT
```

### 14.2 Free-space technique choice (QB 27)

```text
1. Bitmap: in-memory vector, instant run-finding -> allocation-heavy workloads,
   moderate disk sizes.
2. Linked list: zero wasted space, scales with free blocks -> allocation-light
   disks, but traversal I/O hurts allocation speed.
3. Grouping: bulk discovery of free addresses -> large free regions.
4. Counting: minimal metadata under contiguous allocation patterns.
5. Tie the recommendation to workload + disk size + metadata I/O budget.
```

### 14.3 Algorithm selection for a disk workload

```text
1. Heavy load, many requests -> SCAN/C-SCAN (fairness, no starvation).
2. Light load -> SSTF or LOOK (low seek).
3. Uniform-wait requirement -> C-SCAN/C-LOOK.
4. SSD -> scheduling nearly moot; optimize wear leveling instead.
5. Always mention: keep the scheduler a swappable module.
```

---

## 15. Common exam mistakes

1. Forgetting that SCAN goes to the DISK END; stopping at the last request turns it into LOOK. State the convention and disk range.
2. In SSTF, picking the closest in the ORIGINAL queue instead of re-evaluating after every move.
3. Summing signed differences in FCFS/SCAN; head movement is always |difference|.
4. Confusing internal/external file fragmentation with memory fragmentation types (same ideas, different unit).
5. Saying linked allocation supports random access (it does not, unless you count i reads).
6. Mixing FAT (a table at the volume start) with per-block linked pointers.
7. Bitmap bit meanings: this course uses 1 = free, 0 = occupied; state your convention.
8. Counting vs grouping: counting stores (first address, n); grouping stores n addresses in the first free block.
9. Forgetting the FCB's data-block pointers when listing FCB contents.
10. Mounting/unmounting: forgetting the consistency check at mount and buffer flush at unmount.
11. In protection answers, writing only "permissions"; name RWX classes (owner/group/public) and ACLs.
12. In disk-structure answers, drawing the platter but skipping cylinders and the access-time components.

---

## 16. Rapid revision

### 16.1 One-line definitions

| Term | Definition |
|---|---|
| File | Named, persistent logical storage unit managed by the OS |
| FCB / inode | Structure holding a file's metadata and block pointers |
| Sequential access | Linear record-by-record access |
| Direct access | Position anywhere via seek() |
| Indexed access | Index table maps keys/offsets to records |
| Single-level directory | One directory for all users (name collisions) |
| Two-level directory | Master directory + per-user UFDs (no cross-user conflicts) |
| Tree directory | Hierarchical; absolute/relative paths; current directory |
| Acyclic graph directory | Shared files/subdirectories via links (aliasing) |
| Mounting | Attaching a volume's tree at a mount point after a consistency check |
| NFS / CIFS | UNIX / Windows remote file-sharing protocols |
| Session semantics (AFS) | Writes visible only to sessions opening after close |
| Protection | Owner-controlled access types; RWX bits; ACLs |
| VFS | Object-oriented layer giving one API over many file systems |
| Contiguous allocation | File in consecutive blocks; start + length; no growth |
| Extent | Contiguous block run; extent-based allocation |
| Linked allocation | Per-block next-pointers; no external fragmentation; slow random |
| FAT | Volume-start table indexing block chains; cacheable |
| Indexed allocation | Per-file index block of pointers; direct access |
| Direct / double index | Linked or two-level index blocks for large files |
| Bitmap free space | 1 bit per block (course: 1 = free) |
| Grouping | First free block holds n free-block addresses |
| Counting | Entry = (first free address, count of contiguous free blocks) |
| Buffer cache | Memory cache of frequently used disk blocks |
| Consistency checking | Compare metadata vs data blocks; repair (fsck) |
| Seek time / rotational latency | Arm movement time / sector-under-head wait |
| Cylinder | Same-radius tracks across surfaces |
| FCFS / SSTF | Arrival order / closest-first disk scheduling |
| SCAN / C-SCAN | Sweep to end and reverse / sweep with circular wrap |
| LOOK / C-LOOK | SCAN/C-SCAN turning at the last request |
| Swap space | Disk extension of main memory for virtual memory |

### 16.2 Mnemonics

- Allocation methods: **C-L-I** = "Contiguous is Clueless about growth, Linked is Lazy, Indexed is Instant."
- Free-space techniques: **B-L-G-C** = "Bitmap Looks, Grouping Gathers, Counting Counts."
- Disk access time: **S-R-T** = Seek + Rotation + Transfer.
- Scheduling family: **"F-SS-SC-CC-L-CL"** = FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK.
- Directory evolution: **"One, Two, Tree, Graph"** (single, two-level, tree, acyclic/general graph).

### 16.3 Quick reference

```text
Open()   : dir search -> FCB to open-file table -> return handle
Mount    : check metadata -> add to mount table -> visible at mount point
Contig   : dir = (start, length);  random = start + offset
Indexed  : 800 KB / 4 KB = 200 blocks;  4 KB index @ 4 B ptr = 1024 ptrs -> 1 block
Bitmap   : bit/block;  1 = free (course convention)
SCAN     : to disk END then reverse;  LOOK: reverse at last request
Total mv : sum of |head jumps|
```

---

## 17. Practice questions

### 17.1 MCQs

1. A file is best described as:
   - A) a RAM structure
   - B) a named, persistent logical storage unit
   - C) a process
   - D) a directory

2. Which is NOT stored in the FCB?
   - A) file permissions
   - B) data block pointers
   - C) file size
   - D) file contents

3. Which access method suits video streaming?
   - A) sequential
   - B) indexed
   - C) random-write
   - D) hashed

4. A two-level directory prevents:
   - A) file sharing
   - B) cross-user name conflicts
   - C) tree paths
   - D) mounting

5. Deleting a shared file in an acyclic-graph directory can create:
   - A) a cycle
   - B) a dangling pointer
   - C) an inode
   - D) a mount point

6. NFS is:
   - A) a Windows protocol
   - B) the standard UNIX remote file-sharing protocol
   - C) a disk format
   - D) an access method

7. VFS allows:
   - A) one API over many file systems
   - B) faster disks
   - C) larger files only
   - D) raw partitions

8. Which allocation supports direct random access with growth?
   - A) contiguous
   - B) linked
   - C) indexed
   - D) spooled

9. FAT stores its chain table:
   - A) per block
   - B) at the volume start
   - C) per file inode
   - D) in cache only

10. A 4 KB index block with 4-byte pointers holds how many pointers?
    - A) 512
    - B) 1024
    - C) 2048
    - D) 4096

11. In this course's bitmap convention, a 1 bit means the block is:
    - A) occupied
    - B) free
    - C) cached
    - D) bad

12. The counting method stores:
    - A) all free addresses
    - B) (first free address, count of contiguous free blocks)
    - C) a bit per block
    - D) grouped addresses only

13. Seek time is the time to:
    - A) rotate the sector under the head
    - B) move the arm to the cylinder
    - C) transfer the block
    - D) boot the disk

14. SSTF can cause:
    - A) head crashes
    - B) starvation of far requests
    - C) external fragmentation
    - D) mounting errors

15. SCAN differs from LOOK because SCAN:
    - A) reverses at the last request
    - B) goes to the disk end before reversing
    - C) jumps circularly
    - D) serves the closest request

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | File definition |
| 2 | D | FCB holds metadata, not contents |
| 3 | A | Frames consumed in order |
| 4 | B | Per-user UFDs isolate names |
| 5 | B | Alias points to a deleted file |
| 6 | B | NFS = UNIX client-server FS protocol |
| 7 | A | VFS abstracts implementations |
| 8 | C | Index gives direct access + growth |
| 9 | B | FAT table sits at volume start |
| 10 | B | 4096/4 = 1024 |
| 11 | B | Course convention: 1 = free |
| 12 | B | Counting entry definition |
| 13 | B | Seek = arm movement |
| 14 | B | Far requests may starve |
| 15 | B | SCAN sweeps to the disk end |

---

### 17.2 Short-answer questions

**Q1. List five file attributes.**

**Answer:** Name, identifier, type, location, size (also protection; time/date/user ID).

---

**Q2. What is an FCB? (QB 4)**

**Answer:** The storage structure describing an open file: permissions, dates, owner/group, size, data-block pointers, open count; the OS uses it to locate, manage, and protect the file (inode in UNIX).

---

**Q3. Sequential vs direct access.**

**Answer:** Sequential reads/writes record-by-record in order (logs, text); direct jumps to any position via seek() (databases, binary files) without reading earlier data.

---

**Q4. How does a two-level directory differ from a single-level one? (QB 5)**

**Answer:** Single-level: one global directory holding everyone's files, so names collide and searching is slow. Two-level: a master directory plus one UFD per user, so identical names in different UFDs coexist and users gain basic isolation.

---

**Q5. Mounting vs unmounting (exam Q7A).**

**Answer:** Mounting attaches a file system at a mount point: check metadata consistency, add to the mount table, expose files. Unmounting flushes dirty buffers, removes it from the mount table, and detaches the tree (files under the point become inaccessible until remounted).

---

**Q6. Compare linked and indexed allocation (QB 8).**

**Answer:** Linked: per-block next-pointers; no external fragmentation and free growth, but block i needs i reads and a lost pointer breaks the chain. Indexed: one index block of pointers per file; direct access and growth, but index overhead wastes space for small files.

---

**Q7. How does the OS manage free space with a bitmap? (QB 13)**

**Answer:** Keep one bit per block (course: 1 = free, 0 = occupied) in a vector stored on disk and mirrored in memory; allocation searches for a 1 bit, allocation/deletion flips bits; simple and compact but scanning is slow on huge disks.

---

**Q8. What is a virtual file system? (QB 16)**

**Answer:** A VFS layer provides one object-oriented system-call interface over many file-system types: it holds vnodes (inodes or network details), separates generic operations from implementations, and dispatches each operation via per-object function tables.

---

### 17.3 Long-answer questions

**Q1. Compare contiguous, linked, and indexed allocation (QB 14, 18, 25).**

**Answer:** Section 7.4 table + a verdict paragraph (indexed for random access; contiguous for fixed media; linked/FAT for append-heavy workloads), plus the sizing example (QB 20).

---

**Q2. Apply indexed allocation to an 800 KB file with 4 KB blocks (QB 20).**

**Answer:** 200 data blocks needed; a 4 KB index block holds 1024 four-byte pointers, so a single index block lists pointers 0..199; drawing: index block -> 200 data blocks; direct access = look up pointer i, one read.

---

**Q3. Compare free-space management techniques (QB 15, 27).**

**Answer:** Bitmap vs linked list vs grouping vs counting (Sections 8.1-8.4), with the course examples and a workload-based recommendation.

---

**Q4. Explain the structure of a typical hard disk (exam Q8A).**

**Answer:** Section 10 diagram + component table + access-time components (seek, rotational latency, transfer) + logical-block mapping + head crash + buses.

---

**Q5. SCAN numerical (exam Q8B / QB 38-40).**

**Answer:** Use the Section 13 method: order, direction, disk-end sweep, reversal, sum of |jumps|. Q8B = 186 cylinders (show the two sweeps explicitly and state the 0-199 assumption).

---

**Q6. Compare all six disk-scheduling algorithms using the classic example.**

**Answer:** Queue [98,183,37,122,14,124,65,67], head 53: FCFS = 640, SSTF = 236 (order 65,67,37,14,98,122,124,183), strict SCAN (toward 0) = 236, LOOK-style SCAN = 208; then C-SCAN/C-LOOK methods and the selection guidance (SSTF/LOOK default; SCAN/C-SCAN under heavy load).

---

**Q7. File protection mechanisms (QB 7, 19).**

**Answer:** Access types (read/write/execute/append/delete/list); UNIX RWX bits over owner/group/public with the 761 example and chgrp; ACLs (Windows); kernel-enforced checks at open/access; single-user (simple flags) vs multi-user (identity + per-class bits) comparison.

---

**Q8. Directory structures with scenarios (QB 1, 3, 10).**

**Answer:** Single/two-level/tree/acyclic/general-graph table; the university hierarchy example; the two-level name-conflict simulation; sharing and dangling-pointer handling (backpointers, entry-hold-count, links).

---

## 18. Glossary

| Term | Meaning |
|---|---|
| Volume | Entity (disk/partition) containing a file system |
| Raw partition | Partition used without a file system |
| Boot block | Block(s) with code to load the kernel/boot loader |
| Mount table | OS table of mounted file systems, points, and types |
| Vnode | VFS representation of a file (inode or network details) |
| Dentry | VFS directory-entry object |
| Superblock | VFS/filesystem object describing the whole file system |
| Dangling pointer | Directory entry pointing to a deleted shared file |
| Entry-hold-count | Solution counting links to a shared file before deletion |
| Extent | Contiguous run of disk blocks allocated together |
| Clustering | Allocating multiple blocks per pointer to cut pointer overhead |
| Space map (ZFS) | Metaslab-level counting-format log of block activity |
| Volume Shadow Copy | Windows backup copies of files/volumes for recovery |
| Stateless protocol | Each request carries full info (NFS v3) for easy recovery |
| Free-behind / read-ahead | Sequential-access optimizations (drop passed blocks / prefetch ahead) |
| Synchronous write | Write that must reach disk before acknowledgment |
| C-SCAN | Circular sweep: end -> jump to opposite end -> same direction |
| Head crash | Head-surface contact destroying data |

---

## 19. Unit 4 checklist

- [ ] Define a file; list 7 attributes and 9 operations; explain the FCB.
- [ ] Map access methods to workloads (streaming, DBMS, record edits).
- [ ] Draw/compare single, two-level, tree, acyclic, and general-graph directories.
- [ ] Write the mounting vs unmounting answer (exam Q7A).
- [ ] Explain file sharing (UID/GID, NFS/CIFS, failure modes, consistency semantics) and protection (RWX, chgrp, ACLs).
- [ ] Describe the layered file-system implementation, open()/read() path, and VFS objects.
- [ ] Compare linear list vs hash table directory implementation (exam Q7B).
- [ ] Compare contiguous vs linked vs indexed allocation with the sizing example.
- [ ] Explain bitmap, linked list, grouping, and counting free-space techniques.
- [ ] Describe disk structure (platter/track/sector/cylinder) + access-time components (exam Q8A).
- [ ] Solve FCFS, SSTF, and SCAN numericals with orders and totals (exam Q8B).
- [ ] Distinguish SCAN vs LOOK and C-SCAN vs C-LOOK; state conventions.
- [ ] Explain swap-space management (4.3BSD vs Solaris).

---

**Next chapter when you are ready:** Unit 5 - Distributed Systems, Virtualization, and the Android Runtime (per the end-sem paper Q9/Q10: load balancing, virtualization, fork()/exec() in Linux, Android vs JVM).
