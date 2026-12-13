# Unit 3: 80386 Microprocessor

**Course:** 23CSE1007 - Processor Architecture and Interfacing  
**Unit:** III - 80386 Microprocessor (6 hours)  
**Prepared from:** `PAI_Unit 03 _AAD PPT.pptx.pdf` (73 pages) + `Imp 80386_Humanized.pptx.pdf` (image-only deck, recovered via OCR - analogy-based memory hooks, included as memory hooks below).

**Syllabus (Unit III):** difference between 8086 and 80386 - 80386 features, architecture, register set - real-mode segmentation, address translation and addressing modes - real-mode instruction set - pin description.

---

## 0. How to use these notes

1. The **8086 vs 80386 table** (Section 2) is the most predictable exam question - memorize every row.
2. Master the **EA formula** (Base + Index x Scale + Displacement) and the **11 addressing modes** (Section 7).
3. Learn the register-set categories (Section 5) - the MM/control/debug/test registers are classic 2-3 mark questions.
4. Work the real-mode address-translation example (Section 6) until automatic.
5. Use Section 13 for revision and Section 14 for practice.

---

## 1. Brief history of Intel processors (context)

| Year | Processor | Milestone |
|---|---|---|
| 1971 | 4004 | First microprocessor: all CPU components on one chip, 4-bit, single core |
| 1972 | 8008 | 8-bit, single core; both designed for specific applications |
| 1974 | 8080 | Intel's first general-purpose microprocessor (8-bit) |
| 1978 | 8086 | Much more powerful; 16-bit; instruction cache/prefetch (the 8088, 8-bit external bus, powered the first IBM PC) |
| 1982 | 80286 | 16-bit |
| 1985 | **80386** | **32-bit; support for multitasking** |
| 1989 | 80486 | Sophisticated cache + instruction pipelining; built-in math coprocessor |
| 1993 | Pentium | Superscalar: multiple instructions executed in parallel |
| 1995 | Pentium Pro | Register renaming, branch prediction, data-flow analysis, speculative execution |
| 1997 | Pentium II | MMX technology (graphics, video, audio) |
| 1999 | Pentium III | Floating-point (SSE) instructions for 3D graphics |
| 2000 | Pentium 4 | Further FP/multimedia enhancements |
| 2005-06 | Core / Core 2 | First x86 dual core; Core 2 = 64-bit architecture; Core 2 Quad: 4 processors, 820 million transistors |

---

## 2. Difference between 8086 and 80386 (guaranteed exam table)

| Architectural attribute | Intel 8086 | Intel 80386 |
|---|---|---|
| Internal/external data bus | 16-bit data path | 32-bit data path |
| Address bus width | 20-bit | 32-bit |
| Physical address space | Max 1 MB | Direct addressing up to **4 GB** |
| Virtual memory space | None (no virtual addressing logic) | Up to **64 TB** via segmented paging |
| Operating modes | Real mode only | **Real, Protected, Virtual 8086 (V86)** modes |
| Paging support | Completely absent | Integrated on-chip hardware paging unit |
| General register size | 16-bit (AX, BX, ...) | 32-bit extended (**EAX, EBX**, ...) |
| Pipeline | 2-stage (fetch + execute) | **6-stage concurrent hardware pipeline** |
| Memory segment limits | Fixed at exactly 64 KB | Variable boundaries up to 4 GB |

**Exam line:** the 80386 is the 32-bit leap that made modern operating systems practical - 4 GB physical, 64 TB virtual, on-chip MMU with paging, protection, and multitasking support.

---

## 3. Features of the 80386DX

- Flexible 32-bit microprocessor: 8/16/32-bit data types; 8 general-purpose 32-bit registers; 32-bit ALU; 32-bit data bus (**4 memory banks**); 32-bit address bus (4 GB memory).
- Very large address space: **4 GB physical, 64 TB virtual, 4 GB maximum segment size**.
- **Integrated memory management unit:** segmentation + paging; **4 levels of protection**; fully compatible with 80286.
- Hardware debugging support; instruction pipeline (the comparison table cites a 6-stage concurrent pipeline; the features slide lists 3 stages - quote the comparison table in exams).
- **Multitasking** support.
- Operating speeds: 16, 20, 25, 33 MHz.
- Variants: **SX** (16-bit data bus) vs **DX** (32-bit data bus).

---

## 4. 80386DX architecture

The Intel386DX consists of three major blocks:

```text
+---------------------------------------------+
|      Central Processing Unit (CPU)          |
|   Execution unit      Instruction unit      |
|   (8 GP regs, 64-bit  (decodes opcodes into |
|    barrel shifter)     the decoded queue)   |
+------------------+--------------------------+
|   Memory Management Unit                    |
|   Segmentation unit  |  Paging unit         |
+------------------+--------------------------+
|   Bus Interface Unit                        |
|   (address pipelining, dynamic data bus     |
|    sizing, byte-enable signals)             |
+---------------------------------------------+
```

| Block | Details |
|---|---|
| **Execution unit** | Eight 32-bit general registers (address calculation + data operations); a **64-bit barrel shifter** speeds shift/rotate/multiply/divide; multiply/divide logic uses a 1-bit-per-cycle algorithm and stops early when the multiplier's MSBs are all zero - typical 32-bit multiplies finish in **under one microsecond** |
| **Instruction unit** | Decodes instruction opcodes and stores them in the **decoded instruction queue** for immediate use by the execution unit |
| **Segmentation unit** | Manages the logical address space: easy code/data **relocatability** and efficient **sharing** |
| **Paging unit** | Operates beneath and is **transparent to** segmentation, managing the physical space; each segment divides into one or more **4 KB pages** |
| **Bus interface** | Offers **address pipelining, dynamic data bus sizing**, and direct **byte-enable signals** for each byte of the data bus |

### 4.1 Effective-address calculation (learn this formula)

```text
EA = Base + (Index x Scale) + Displacement
Linear address = segment base address + EA
```

| Element | What it is |
|---|---|
| Displacement | An 8-, 16-, or 32-bit immediate value |
| Base | Contents of ANY general-purpose register (compilers point it at the local-variable area) |
| Index | Contents of any general register **except ESP**; accesses array elements/strings |
| Scale | Multiplier on the index: 1, 2, 4, or 8 - the **scaled index mode** is ideal for arrays/structures |

---

## 5. Register set of the 80386

| Category | Registers |
|---|---|
| General purpose (32-bit) | **EAX, EBX, ECX, EDX, ESI, EDI, EBP, ESP** |
| Segment (selector) registers | **CS, SS, DS, ES, FS, GS** (FS and GS are NEW data segments added by the 80386) |
| Instruction pointer | **EIP** (32-bit) |
| Flags | **EFLAGS**: CF, PF, AF, ZF, SF, TF, IF, DF, OF (8086 flags) **+ IOPL, NT, RF, VM** (new) |
| Memory-management registers | **GDTR** (Global Descriptor Table Register), **LDTR** (Local Descriptor Table Register) - point to the GDT/LDT segment descriptor tables; **IDTR** (Interrupt Descriptor Table Register) - points to interrupt-handler entry points (IDT); **TR** (Task Register) - points to the information defining the current task |
| Control registers | **CR0, CR1 (reserved), CR2, CR3** (paging control: CR2 = page-fault linear address, CR3 = page-directory base) |
| Debug registers | **DR0-DR3** (debug address registers), **DR6** (debug status), **DR7** (debug control) - control the debug features, accessed by MOV variants; privileged resources |
| Test registers | **TR6** (test command), **TR7** (test data) - for testing; MOV access allowed only at privilege level 0 in protected mode |

**New vs 8086:** 32-bit E-registers, FS/GS segments, EFLAGS system flags (IOPL, NT, RF, VM), and the MM/control/debug/test register groups.

---

## 6. Processing modes of the 80386

| Mode | Description |
|---|---|
| **Real Address Mode (Real mode)** | Power-on default mode (mode right after RESET); upward compatibility - the processor acts as a **very fast 8086** with optional 32-bit extensions; protection and paging units are OFF |
| **Protected mode** | The natural 32-bit environment where ALL instructions and features are available: sophisticated memory management, paging, privilege capabilities |
| **Virtual 8086 mode (V86)** | A dynamic mode WITHIN protected mode: the processor repeatedly and rapidly switches between V86 and protected mode - enter V86 to execute an 8086 program, leave it to continue a native 80386 program |

### 6.1 Real-mode segmentation and address translation (numerical)

In real mode:

- Boots in real address mode; protection/paging off; acts like a high-speed 8086.
- Physical address bus limited to **20 bits** -> exactly **1 MB** (00000H to FFFFFH).
- Segments limited to a maximum of **64 KB**; a logical address is always a **16-bit segment : 16-bit offset** pair.
- Translation: shift the segment left by 4 bits (multiply by 10H), then add the 16-bit offset.

**Worked example (from the slides):**

```text
Given logical address:  2500H : 4500H
Step 1: shift segment left 4 bits -> segment base = 25000H
Step 2: add the offset            -> 25000H + 4500H = 29500H
Physical address = 29500H
```

**Memory hooks (from the course's humanized deck):**

- **Segment = the building; offset = the flat number.** A memory address of just "Flat 101" is lost - the CPU needs the segment (building) plus the offset (flat).
- **Address-translation pipeline:** logical address -> (segmentation) -> linear address -> (paging) -> physical address.
- **The 10H shift makes 1 MB from 64 KB:** a 16-bit register holds 64 KB; shifting left 4 bits widens it to a 20-bit value covering 1 MB.
- **Overlapping segments:** because a new segment starts every 16 bytes (a paragraph), segments overlap heavily: `1000:0010` and `1001:0000` are the SAME physical address (10010H). Different offsets, exactly the same location.
- **Pointer = location, not data:** a pointer stores where the data lives, like a house number without the city - the segment supplies the city.

---

## 7. 80386 addressing modes (11 modes)

**Definition:** the method by which the address of the source data and the destination address of the result are given in the instruction is called an addressing mode. The 80386 provides **11 addressing modes**.

| # | Mode | Rule | Slide example |
|---|---|---|---|
| 1 | Register | Data sits in a register named in the instruction (all registers except IP usable; 8/16/32-bit) | `ADD EAX, EBX` |
| 2 | Immediate | 8/16/32-bit constant is part of the instruction | `MOV AX, 0020H` |
| 3 | Direct | Operand's offset (8/16/32-bit displacement) is in the instruction | `MOV AX, [5000H]` |
| 4 | Register indirect | A BASE register contains the operand's address | `MOV EAX, [EBX]` |
| 5 | Based | EA = base register + displacement | `MOV ECX, [EAX+24]` |
| 6 | Index | EA = index register + displacement | `ADD EAX, TABLE[ESI]` |
| 7 | Scaled index | EA = (index x scale) + displacement | `IMUL EBX, TABLE[ESI*4], 7` |
| 8 | Based index | EA = base + index | `MOV EAX, [ESI][EBX]` |
| 9 | Based scaled index | EA = base + (index x scale) | `MOV ECX, [EDX*8][EAX]` |
| 10 | Based index with displacement | EA = base + index + displacement | `ADD EDX, [ESI][EBP+00FFFFF0H]` |
| 11 | Based scaled index with displacement | EA = base + (index x scale) + displacement | `MOV EAX, LOCALTABLE[EDI*4][EBP+80]` |

All 11 are special cases of the general formula: **EA = Base + (Index x Scale) + Displacement.**

---

## 8. Real-mode instruction set of the 80386

The instruction set divides into 11 classes: data movement, binary arithmetic, decimal arithmetic, logical, control transfer, string/character translation, block-structured-language support, flag control, coprocessor interface, segment register instructions, and miscellaneous.

### 8.1 Data movement instructions

Move bytes, words, or doublewords between memory and registers. Classes: general purpose, stack manipulation, type conversion.

- **MOV:** transfers byte/word/doubleword source -> destination (register<-memory, memory<-register, register<-register, immediate->register/memory). **Memory-to-memory and segment-to-segment moves are NOT allowed.** (MOVS is the string instruction for memory-to-memory.) Example: `MOV EAX, EBX`.
- **XCHG:** swaps two operands (two registers, or register-memory) without a temporary location. Example: `XCHG EAX, EBX`.
- Stack: **PUSH, POP, PUSHA, POPA**.
- Type conversion (for signed integers):

| Instruction | Conversion |
|---|---|
| CBW | byte AL -> word AX |
| CWD | word AX -> doubleword DX:AX |
| CDQ | doubleword EAX -> quadword EDX:EAX |
| CWDE | word AX -> doubleword EAX |
| MOVSX | move with SIGN extension (8->16; 8/16->32) |
| MOVZX | move with ZERO extension |

### 8.2 Binary arithmetic

Add/subtract: **ADD, ADC (with carry), INC, SUB, SBB (with borrow), DEC**. Compare and sign change: **CMP (compare), NEG (negate: subtract from zero)**.

**Multiplication (MUL unsigned, IMUL signed)** - operand/register combinations:

| Source size (multiplier) | Multiplicand | Result (double-length product) |
|---|---|---|
| 8-bit | AL | AX |
| 16-bit | AX | DX:AX |
| 32-bit | EAX | EDX:EAX |

IMUL has one-, two-, and three-operand forms.

**Division (DIV unsigned, IDIV signed)** - same register combinations:

| Divisor size | Dividend | Quotient | Remainder |
|---|---|---|---|
| 8-bit | AX | AL | AH |
| 16-bit | DX:AX | AX | DX |
| 32-bit | EDX:EAX | EAX | EDX |

### 8.3 Decimal arithmetic (BCD adjust)

Used with binary arithmetic to produce valid packed/unpacked decimal results:

| Type | Instructions |
|---|---|
| Packed BCD | **DAA** (decimal adjust after addition), **DAS** (after subtraction) |
| Unpacked BCD | **AAA** (ASCII adjust after addition), **AAS** (after subtraction), **AAM** (after multiplication), **AAD** (before division) |

### 8.4 Logical instructions

Five sub-groups: Boolean operations, bit test/modify, bit scan, rotate/shift, byte set on condition.

- Boolean: **NOT, AND, OR, XOR** (plus **TEST**, which performs a logical AND and sets flags without storing).
- Bit test and modify (single bit, offset from the low-order end; result of the old bit lands in CF):

| Instruction | CF | Selected bit |
|---|---|---|
| BT (bit test) | CF <- BIT | unchanged |
| BTS (test and set) | CF <- BIT | BIT <- 1 |
| BTR (test and reset) | CF <- BIT | BIT <- 0 |
| BTC (test and complement) | CF <- BIT | BIT <- NOT(BIT) |

- Bit scan: **BSF** (forward), **BSR** (reverse) - scan a word/doubleword for a 1-bit and store its index in a register; ZF is set if the whole operand is zero.
- Shifts: **SAL, SHL** (left), **SHR** (logical right), **SAR** (arithmetic right); double shifts **SHLD, SHRD**; rotates **ROL, ROR, RCL, RCR**.
- Byte set on condition: **SETcc** - sets a byte to 0 or 1 per any of the 16 flag conditions.

### 8.5 Control transfer instructions

- Unconditional (near and far): **JMP** (one-way transfer), **CALL**, **RET**, **IRET** (return from interrupt).
- Conditional jump instructions (Jcc family).
- Software interrupts: **INT n**, **INTO** (interrupt on overflow), **BOUND** (detects a signed array index outside the upper/lower bounds held in a memory block).
- Loops (decrement **ECX** before testing): **LOOP** (while ECX != 0), **LOOPE/LOOPZ** (while equal/zero), **LOOPNE/LOOPNZ** (while not equal/zero), **JCXZ** (jump if ECX = 0 - executing a loop zero times).

### 8.6 String and character translation

- Repeat prefixes: **REP** (while ECX != 0), **REPE/REPZ** (while equal/zero), **REPNE/REPNZ** (while not equal/not zero).
- Primitive string instructions (byte/word/doubleword): **MOVS** (move), **CMPS** (compare), **SCAS** (scan), **LODS** (load), **STOS** (store).
- Use indirect indexed addressing with auto-increment/decrement of **ESI/EDI** controlled by **DF** (via CLD/STD) - exactly the Unit 2 string model, widened to 32 bits.

### 8.7 Block-structured language support

- **ENTER:** creates the stack frame required by block-structured high-level languages.
- **LEAVE:** reverses ENTER by copying the frame pointer to the stack pointer, releasing the procedure's local-variable stack space.

### 8.8 Flag control instructions

- Carry/direction control: CLC, STC, CMC, CLD, STD (Unit 2 table still applies).
- Flag transfer: **LAHF** (load AH from flags), **SAHF** (store AH into flags), **PUSHF** (push flags), **POPF** (pop flags).

### 8.9 Segment register instructions

- Segment-register transfer: MOV, PUSH, POP with segment registers.
- Far control transfer: direct far JMP, indirect far JMP, far CALL, far RET.
- Data pointer instructions: **LDS, LES, LFS, LGS, LSS** (load a far pointer: offset into the register, segment into DS/ES/FS/GS/SS).

### 8.10 Miscellaneous

- **LEA** (load effective address - address calculation), **NOP** (no operation), **XLAT** (translate: table lookup via AL).

---

## 9. Pin description of the 80386 (syllabus pointer)

The slide's pin diagram/description pages are images; the standard facts to quote: the 80386DX comes in a **132-pin ceramic PGA** package with **34 address lines (A2-A31 + byte enables)**, **32 data lines (D0-D31)**, and control groups:

| Signal group | Pins | Purpose |
|---|---|---|
| Address | A2-A31 | 32-bit address (A0/A1 encoded inside BE signals) |
| Byte enables | BE0#-BE3# | Select which byte(s) of the 32-bit bus participate (replaces A0/A1/BHE) |
| Data | D0-D31 | 32-bit bidirectional data bus |
| Bus-cycle definition | W/R#, D/C#, M/IO# | Write-read, data-code, memory-IO |
| Bus control | ADS#, READY#, NA#, BS16# | Address strobe; wait-state control; next-address (pipelining); 16-bit bus sizing |
| Interrupts | INTR, NMI, RESET | Maskable, non-maskable, system reset |
| Bus arbitration | HOLD, HLDA | DMA/host takeover |
| Coprocessor | PEREQ, BUSY#, ERROR# | 80287/80387 interface |
| Clock | CLK2 | Doubled clock (internally divided by 2) |

---

## 10. Scenario answer frameworks

### 10.1 Compute the real-mode physical address

```text
1. Split the logical address into segment : offset.
2. Shift the segment left 4 bits (append one hex 0).
3. Add the 16-bit offset.
4. PA stays within 00000H-FFFFFH (1 MB) in real mode.
```

Drill:

| Logical | PA |
|---|---|
| 2500H : 4500H | 25000 + 4500 = **29500H** |
| 1000H : 2345H | **12345H** |
| FFFFH : FFFFH | FFFF0 + FFFF = 10FFEFH -> wraps within the 1 MB + 64 KB real-mode space (HMA concept; in pure 8086-style real mode, quote FFFEFH wraparound) |

### 10.2 Identify the addressing mode (80386)

```text
1. Register name only?          -> Register
2. Constant?                    -> Immediate
3. [number]?                    -> Direct
4. [reg]?                       -> Register indirect
5. [base + disp]?               -> Based
6. [index + disp] or T[label]?  -> Index
7. [index*scale + disp]?        -> Scaled index
8. [base + index]?              -> Based index
9. [index*scale + base]?        -> Based scaled index
10. [base + index + disp]?      -> Based index with displacement
11. [base + index*scale + disp] -> Based scaled index with displacement
Map to EA = Base + (Index x Scale) + Displacement.
```

### 10.3 8086 vs 80386 answer skeleton

```text
1. Quote the 9-row table (Section 2).
2. Close with: 4 GB physical + 64 TB virtual + on-chip MMU/paging + 4-level
   protection + multitasking = the processor that made modern OSes practical.
```

---

## 11. Common exam mistakes

1. Writing 80386 virtual memory as 4 GB - 4 GB is PHYSICAL; virtual is 64 TB (segmented paging).
2. Saying the 80386 has no paging - paging is integrated ON-CHIP (absent only in the 8086).
3. Forgetting the new registers: FS, GS (segments), EFLAGS system flags (IOPL, NT, RF, VM), and the MM/control/debug/test groups.
4. Register-indirect error: using ESP as an index register (ESP is the only forbidden index).
5. Scale factors other than 1/2/4/8.
6. Confusing barrel shifter width (64-bit) with the ALU width (32-bit).
7. Claiming real mode enables protection/paging - real mode boots with both OFF.
8. V86 described as a startup mode - it is a dynamic sub-mode WITHIN protected mode.
9. MUL/DIV register misuse (product always doubles the size: AL->AX, AX->DX:AX, EAX->EDX:EAX).
10. Saying DAA/DAS work on unpacked BCD (they are packed; AAA/AAS/AAM/AAD are unpacked).
11. Forgetting LOOP decrements ECX BEFORE testing, and that JCXZ tests without decrementing.
12. Writing 2-stage pipeline for the 80386 (that is the 8086; the course table cites a 6-stage concurrent pipeline).

---

## 12. Rapid revision

### 12.1 One-line definitions

| Term | Definition |
|---|---|
| 80386DX | Intel's 32-bit processor: 32-bit buses, 4 GB physical, 64 TB virtual, on-chip MMU, multitasking |
| 80386SX | Cost-reduced variant with a 16-bit external data bus (DX = full 32-bit) |
| Barrel shifter | 64-bit shifter in the EU accelerating shift/rotate/multiply/divide |
| Instruction unit | Decodes opcodes into the decoded instruction queue |
| Segmentation unit | Manages the logical address space: relocatability + sharing |
| Paging unit | Transparent layer under segmentation; divides segments into 4 KB pages |
| EFLAGS | 32-bit flags: 8086's 9 flags + IOPL, NT, RF, VM |
| GDTR / LDTR | Point to the Global/Local Descriptor Tables |
| IDTR | Points to the Interrupt Descriptor Table (handler entry points) |
| TR | Task Register: defines the current task's state |
| CR0-CR3 | Control registers (machine control + paging: CR2 fault address, CR3 page-directory base) |
| DR0-DR7 | Debug address/status/control registers (privileged) |
| TR6/TR7 | Test command and test data registers (privilege level 0 access) |
| Real mode | Reset default; fast 8086, 20-bit PA, 64 KB segments, no protection/paging |
| Protected mode | Natural 32-bit mode: all features, paging, privileges |
| V86 mode | Dynamic mode inside protected mode for running 8086 programs |
| EA formula | EA = Base + (Index x Scale) + Displacement |
| Scaled index | Index x {1, 2, 4, 8} - ideal for arrays/structures |
| MOVSX / MOVZX | Move with sign / zero extension |
| ENTER / LEAVE | Create / release a stack frame for block-structured languages |
| BSF / BSR | Bit scan forward/reverse; ZF set if operand is zero |
| SETcc | Set a byte to 0/1 per one of 16 flag conditions |
| BOUND | Interrupt if a signed array index leaves its bounds |
| LDS/LES/LFS/LGS/LSS | Load far pointers (offset + segment) |
| XLAT | Table-translate AL through a lookup table |

### 12.2 Mnemonics

- 8086 vs 386 rows: **B-A-P-V-M-P-R-P-S** = "Big Addresses Permit Very Much Protection, Register Pipelining, Segments" (Bus, Address, Physical, Virtual, Modes, Paging, Registers, Pipeline, Segments).
- Mode count: **11 modes = 2 + 6 + 3** memory formula family (all special cases of EA = Base + Index x Scale + Displacement).
- New segments: **"386 gains F and G"** (FS, GS after 8086's CS/DS/SS/ES).
- MM registers: **G-L-I-T** = GDTR, LDTR, IDTR, TR.
- Decimal adjusts: **Packed = DA (DAA/DAS); Unpacked = AAA/AAS/AAM/AAD.**
- Mode pipeline: **logical -> linear -> physical** (segmentation -> paging).

### 12.3 Quick reference

```text
Buses   : 32 data | 32 address | 4 GB phys | 64 TB virtual
Speeds  : 16/20/25/33 MHz;  SX = 16-bit bus, DX = 32-bit bus
EA      : Base + (Index x Scale) + Displacement;  Scale in {1,2,4,8}
Real PA : (Seg x 10H) + Offset  (20-bit, 64 KB segments)
MUL     : AL->AX | AX->DX:AX | EAX->EDX:EAX
DIV     : AX->AL,AH | DX:AX->AX,DX | EDX:EAX->EAX,EDX
Pages   : 4 KB per page;  protection: 4 levels
```

---

## 13. Practice questions

### 13.1 MCQs

1. The 80386's physical address space is:
   - A) 1 MB
   - B) 16 MB
   - C) 4 GB
   - D) 64 TB

2. The 80386's virtual address space is:
   - A) 1 MB
   - B) 4 GB
   - C) 64 TB
   - D) 4 TB

3. Which is NOT an 80386 operating mode?
   - A) Real mode
   - B) Protected mode
   - C) V86 mode
   - D) SMM mode

4. The 80386 register set adds which new segment registers over the 8086?
   - A) FS and GS
   - B) HS and IS
   - C) SS and ES
   - D) CS and DS

5. The barrel shifter in the 80386 EU is:
   - A) 16-bit
   - B) 32-bit
   - C) 64-bit
   - D) 128-bit

6. Which register CANNOT be used as an index register?
   - A) EBX
   - B) ESI
   - C) ESP
   - D) EDI

7. Valid scale factors are:
   - A) 1, 3, 5, 7
   - B) 1, 2, 4, 8
   - C) 2, 4, 6, 8
   - D) 0, 1, 2, 4

8. The paging unit divides each segment into pages of:
   - A) 1 KB
   - B) 2 KB
   - C) 4 KB
   - D) 16 KB

9. Which register points to the Global Descriptor Table?
   - A) LDTR
   - B) IDTR
   - C) GDTR
   - D) TR

10. TR6 and TR7 are:
    - A) debug registers
    - B) test registers
    - C) control registers
    - D) segment registers

11. After RESET, the 80386 starts in:
    - A) protected mode
    - B) V86 mode
    - C) real mode
    - D) SMM

12. `MOV EAX, [EDX*8][EAX]` is which addressing mode?
    - A) based index
    - B) based scaled index
    - C) scaled index with displacement
    - D) based scaled index with displacement

13. For a 16-bit MUL, the product is stored in:
    - A) AX
    - B) DX:AX
    - C) EDX:EAX
    - D) CX

14. Which instruction creates a stack frame for high-level languages?
    - A) LEAVE
    - B) ENTER
    - C) XLAT
    - D) BOUND

15. For 2500H:4500H in real mode, the physical address is:
    - A) 2A500H
    - B) 29500H
    - C) 6A00H
    - D) 2504500H

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | C | 32-bit address bus = 4 GB |
| 2 | C | 64 TB via segmented paging |
| 3 | D | SMM is a later (486+) mode |
| 4 | A | FS and GS are new data segments |
| 5 | C | 64-bit barrel shifter |
| 6 | C | ESP is the forbidden index |
| 7 | B | Scale in {1, 2, 4, 8} |
| 8 | C | 4 KB pages |
| 9 | C | GDTR -> GDT |
| 10 | B | TR6 command, TR7 data |
| 11 | C | Real mode is the reset default |
| 12 | B | Base (EAX) + scaled index (EDX*8) |
| 13 | B | 16-bit product goes to DX:AX |
| 14 | B | ENTER creates the frame |
| 15 | B | 25000H + 4500H = 29500H |

---

### 13.2 Short-answer questions

**Q1. Give four differences between the 8086 and 80386.**

**Answer:** Data bus 16 vs 32 bits; address bus 20 vs 32 bits (1 MB vs 4 GB); no virtual memory vs 64 TB via segmented paging; real mode only vs real/protected/V86; 16-bit vs 32-bit (E-)registers; 2-stage vs 6-stage pipeline; 64 KB fixed vs up to 4 GB variable segments (quote any four plus the Section 2 table).

---

**Q2. List the 80386DX features.**

**Answer:** 32-bit ALU/registers with 8/16/32-bit data types; 32-bit data and address buses (4 banks, 4 GB); 64 TB virtual; 4 GB max segment; integrated MMU (segmentation + paging); 4 protection levels; 80286 compatibility; hardware debugging; pipeline; multitasking; 16/20/25/33 MHz; SX/DX variants.

---

**Q3. Name the memory-management registers and their roles.**

**Answer:** GDTR/LDTR point to the GDT/LDT segment descriptor tables; IDTR points to the interrupt descriptor table; TR points to the current task's state information.

---

**Q4. What are debug and test registers?**

**Answer:** Debug: DR0-DR3 (breakpoint addresses), DR6 (status), DR7 (control) - privileged, accessed by MOV variants. Test: TR6 (command) and TR7 (data) for testing; MOV access only at privilege level 0 in protected mode.

---

**Q5. Describe the three operating modes of the 80386.**

**Answer:** Real mode: reset default, fast 8086 (20-bit PA, 64 KB segments, no protection/paging). Protected mode: full 32-bit environment with memory management, paging, privileges. V86: dynamic sub-mode inside protected mode for rapidly switching to execute 8086 programs.

---

**Q6. Write the 80386 effective-address formula and name its four elements.**

**Answer:** EA = Base + (Index x Scale) + Displacement. Base: any GP register; Index: any GP register except ESP; Scale: 1/2/4/8; Displacement: 8/16/32-bit immediate. Linear address = segment base + EA.

---

**Q7. List the packed and unpacked BCD adjust instructions.**

**Answer:** Packed: DAA, DAS (after addition/subtraction). Unpacked: AAA, AAS (after add/subtract), AAM (after multiply), AAD (before division).

---

**Q8. What do ENTER and LEAVE do?**

**Answer:** ENTER creates the stack frame used by block-structured high-level languages (locals + display); LEAVE reverses it by copying the frame pointer into the stack pointer, releasing the local-variable space.

---

### 13.3 Long-answer questions

**Q1. Differentiate the 8086 and 80386 in tabular form.**

**Answer:** Section 2's nine-row table + the closing exam line (32-bit leap, modern OSes practical).

---

**Q2. Explain the architecture of the 80386DX with a block diagram.**

**Answer:** Section 4 diagram: CPU (execution unit with 8 GP registers + 64-bit barrel shifter and early-stop multiply; instruction unit with decoded queue), MMU (segmentation + transparent 4 KB paging), bus interface (address pipelining, dynamic data bus sizing, byte enables).

---

**Q3. Explain the complete register set of the 80386.**

**Answer:** Section 5: 8 E-registers; 6 segment registers (FS/GS new); EFLAGS with the 4 new system flags; GDTR/LDTR/IDTR/TR; CR0-CR3; DR0-DR7; TR6/TR7 - grouped exactly as the slides list them.

---

**Q4. Explain 80386 real-mode segmentation and address translation with an example.**

**Answer:** Real-mode rules (Section 6.1): reset default, 20-bit PA, 64 KB segments, 16:16 logical addresses; translation shift+add; worked example 2500H:4500H = 29500H; add the overlapping-segments hook (1000:0010 = 1001:0000).

---

**Q5. Explain the 11 addressing modes of the 80386 with examples.**

**Answer:** Section 7 table with each slide example; tie every mode back to EA = Base + (Index x Scale) + Displacement.

---

**Q6. Explain the real-mode instruction set of the 80386 by category.**

**Answer:** Section 8's 11 classes: data movement (MOV/XCHG rules, stack ops, CBW/CWD/CDQ/CWDE/MOVSX/MOVZX), binary arithmetic (ADD family; MUL/DIV register tables), decimal adjust (DAA/DAS, AAA/AAS/AAM/AAD), logical (Boolean, BT/BTS/BTR/BTC, BSF/BSR, shifts/rotates, SETcc, TEST), control transfer (JMP/CALL/RET/IRET, Jcc, INT n/INTO/BOUND, LOOP family/JCXZ), strings (REP prefixes + MOVS/CMPS/SCAS/LODS/STOS), ENTER/LEAVE, flag control (LAHF/SAHF/PUSHF/POPF), segment instructions + far transfers + LDS/LES/LFS/LGS/LSS, and LEA/NOP/XLAT.

---

**Q7. Describe the pin description of the 80386DX.**

**Answer:** 132-pin PGA; A2-A31 + BE0#-BE3# (byte enables replace A0/A1/BHE); D0-D31; W/R#, D/C#, M/IO#; ADS#/READY#/NA#/BS16#; INTR/NMI/RESET; HOLD/HLDA; coprocessor PEREQ/BUSY#/ERROR#; CLK2 (Section 9 table).

---

**Q8. Compare real mode and protected mode of the 80386.**

**Answer:** Real: reset default, 20-bit PA/1 MB, 64 KB segments, no protection/paging, 8086-compatible. Protected: natural 32-bit, 4 GB, paging, 4 privilege levels, all instructions; V86 bridges them dynamically for 8086 software.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| DX / SX | 32-bit / 16-bit external data bus variants of the 80386 |
| Multitasking | Running several tasks concurrently under OS control (hardware-supported task switching) |
| Descriptor table | GDT/LDT: tables of segment descriptors (base, limit, rights) |
| IDT | Interrupt Descriptor Table: entry points of interrupt handlers |
| IOPL | I/O privilege level (EFLAGS field, protected mode) |
| NT / RF / VM | Nested task / resume / virtual-8086 EFLAGS flags |
| Barrel shifter | 64-bit hardware shifting multiple bit positions in one pass |
| Byte enable | BE0#-BE3#: selects which byte lane(s) of the 32-bit bus transfer |
| Dynamic bus sizing | 32-bit or 16-bit bus width per cycle (via BS16#) |
| Address pipelining | Next address offered before the current cycle completes (via NA#) |
| Page | 4 KB unit of the paging unit, transparent under segmentation |
| Linear address | Intermediate address between segmentation and paging |
| Protected mode | Native 32-bit mode with MMU, paging, and 4 privilege rings |
| V86 mode | Virtual 8086 task mode inside protected mode |
| Privilege level 0 | Highest-protection kernel level; required to touch TR6/TR7 and debug registers |

---

## 15. Unit 3 checklist

- [ ] Recite the 9-row 8086 vs 80386 table from memory.
- [ ] List the 80386DX features including 4 GB / 64 TB / 4 KB pages / 4 protection levels.
- [ ] Draw the CPU + MMU + bus-interface block diagram with sub-blocks.
- [ ] Explain the 64-bit barrel shifter and the early-stop multiply algorithm.
- [ ] Write EA = Base + (Index x Scale) + Displacement and all four element rules.
- [ ] Name all register groups: E-registers, CS/SS/DS/ES/FS/GS, EFLAGS (+IOPL/NT/RF/VM), GDTR/LDTR/IDTR/TR, CR0-CR3, DR0-DR7, TR6/TR7.
- [ ] Describe real, protected, and V86 modes.
- [ ] Compute real-mode PA from any logical address (2500:4500 = 29500H).
- [ ] Identify all 11 addressing modes and map them to the EA formula.
- [ ] Quote MUL/DIV register combinations for 8/16/32-bit operands.
- [ ] List BT/BTS/BTR/BTC effects and the decimal-adjust instructions.
- [ ] Explain ENTER/LEAVE, the LOOP family, string instructions with REP prefixes.
- [ ] Sketch the 80386DX pin groups (A2-A31, BE0#-BE3#, D0-D31, control signals).
- [ ] Use the humanized memory hooks: segment = building, offset = flat; logical -> linear -> physical.

---

**Next chapter when you are ready:** Unit 4 - Introduction to Microcontrollers (microprocessor vs microcontroller, AVR ATmega328P architecture and instruction set, Arduino UNO board, Arduino IDE and Tinkercad, Arduino programming basics).
