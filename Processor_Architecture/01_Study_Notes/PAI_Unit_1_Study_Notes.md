# Unit 1: Assembly Language Programming

**Course:** 23CSE1007 - Processor Architecture and Interfacing  
**Unit:** I - Assembly Language Programming  
**Prepared from:** `UNIT I ASSEMBLY LANGUAGE PROGRAMMING.pptx.pdf` (100 pages). No question bank was present in the folder for this unit, so the practice section targets the syllabus topics directly.

**Course outcomes this unit feeds:** write ALP for arithmetic/string operations; describe 8086/80386 architecture; explain memory organization, addressing modes, and instruction sets; use ATmega328P for interfacing.

**Syllabus (Unit I):** introduction to microcomputer (CPU, memory, I/O; Von Neumann, Harvard, CISC, RISC; program memory vs data memory) - introduction to ALP - ALP tools (assembler, linker, loader, debugger, emulator) - assembler directives - far and near procedures, macros - Linux installation and basics - NASM - Linux internals and system functions - debugging with GNU debugger.

---

## 0. How to use these notes

1. Read Sections 1-3 for architecture fundamentals (definition questions come from here).
2. Learn Section 5's ALP-tool chain cold: assembler -> linker -> loader -> locator -> debugger -> emulator.
3. Memorize the directive tables in Sections 7-8; DB/DW ranges and DUP are classic 2-3 mark questions.
4. Master NEAR vs FAR procedures and procedure vs macro (Section 9) - guaranteed comparison questions.
5. Use Section 13 for revision and Section 14 for practice.

---

## 1. Microcomputer fundamentals

### 1.1 What a computer is

A computer performs **data processing** and **data storage**. Its major components:

```text
        +------------------------------------+
        |                CPU                 |
  IN -->|  (ALU + Control + Registers)       |--> OUT
        +----+--------------------------+----+
             |        SYSTEM BUS        |
        +----v--------------------------v----+
        |              MEMORY                |
        +------------------------------------+
```

- **CPU:** executes instructions (fetch, decode, execute; generates control signals).
- **Memory:** stores programs and data.
- **I/O devices:** input buffers and output latches interface the outside world.
- **System bus:** carries address, data, and control signals between the parts.

### 1.2 Types of computers

| Type | Scale | CPUs | Word length | Use | Examples |
|---|---|---|---|---|---|
| Mainframe | Largest, most powerful | 2 or more | 64 bits or more | Complex scientific calculation, large data processing, military control | IBM 4381, Honeywell DPS8 (fastest mainframes = supercomputers) |
| Minicomputer | Scaled-down mainframe | Few | 32-bit words | Scientific calculation, research, data processing | DEC VAX 6360, Data General MV/8000II |
| Microcomputer | Smallest | 1 (CPU = MPU) | 4, 8, 16, 32 bits | Small/process control where speed and storage needs are moderate | Intel 8051 |

### 1.3 Microprocessor, microcomputer, microcontroller

| Term | Definition |
|---|---|
| Microprocessor (MPU) | A CPU on a single chip - a general-purpose digital processor. It is NOT a computer by itself: it needs external memory, I/O, and support logic |
| Microcomputer | MPU + memory + I/O + system bus assembled into a working system |
| Microcontroller | A single chip integrating CPU, memory (RAM/ROM/Flash), and I/O peripherals for dedicated control tasks (covered in Unit 4: ATmega328P) |

### 1.4 Microcomputer block diagram

```text
+------------------+
|       CPU        |  ALU, PC, registers; fetching, decoding,
|                  |  control-signal generation
+---+----------+---+
    |          |
+---v---+  +---v--------+  +-------------+
| Input |  |   Memory   |  |   Output    |
| buffer|  | (RAM/ROM)  |  |   latch     |
+-------+  +------------+  +-------------+
```

Input uses **buffers**, output uses **latches**.

### 1.5 Hardware, software, firmware

| Term | Meaning |
|---|---|
| Hardware | Physical components (CPU, memory, boards) |
| Software | Programs executed by the hardware |
| Firmware | Software stored permanently in hardware (ROM/Flash), e.g., BIOS |

---

## 2. Von Neumann vs Harvard architecture (program memory vs data memory)

### 2.1 Von Neumann (Princeton) architecture

- Uses the **stored-program concept**: program and data share ONE memory unit.
- Program memory = EPROM, data memory = RAM conceptually, but both live in the same address space.
- Each memory location is independently addressable; instructions execute sequentially, one after another.
- CPU parts: control unit, ALU, registers (PC, IR, general-purpose registers).
- One bus system: the CPU can read an instruction OR access data, **never both at the same time** (the von Neumann bottleneck).
- Example: **80x86** family.

### 2.2 Harvard architecture

- **Physically separate storage and signal pathways for instructions and data** (origin: Harvard Mark I - instructions on punched tape, data in electromechanical counters).
- The CPU can **fetch an instruction and access data at the same time**, even without a cache -> faster for the same circuit complexity (no contention on one pathway).
- The two memories need not share characteristics: instruction memory is often ROM (wider words), data memory is RAM; word width, timing, and technology can all differ.
- Loading/modifying programs is an offline operation (program storage is not readable as data).

### 2.3 Comparison table (exam-ready)

| Aspect | Von Neumann | Harvard |
|---|---|---|
| Memory layout | One shared memory for code + data | Separate program memory and data memory |
| Buses | Single bus for instructions and data | Separate instruction and data pathways |
| Concurrent fetch + data access | Impossible (one bus) | Possible (two pathways) |
| Speed for given complexity | Slower (bus contention) | Faster |
| Memory design | Uniform | Instruction memory can be ROM/wider; data memory RAM |
| Self-modifying code | Possible (code readable as data) | Not possible (instruction storage not accessible as data) |
| Example | 80x86, most general-purpose CPUs | AVR/ATmega microcontrollers, DSPs |

---

## 3. CISC vs RISC

### 3.1 Features

| Feature | CISC (Complex Instruction Set Computer) | RISC (Reduced Instruction Set Computer) |
|---|---|---|
| Instruction count | Large (~200-300) | Few (~50) |
| Instruction style | Specialized, complex | Basic, simple |
| Addressing modes | Many | Relatively few |
| Instruction format | Variable length | Fixed length |
| Memory access | Memory-to-memory instructions allowed | Only load/store touch memory |
| Registers | Fewer | Large number of registers |
| Control | Microprogrammed | Hardwired |
| Examples | 68000, 80x86 | MIPS, Alpha, ARM |

### 3.2 Trade-offs (exam-ready)

| CISC advantages | CISC disadvantages |
|---|---|
| Cheaper control unit (microcode, no hardwiring) | Hardware grows complex every generation (backward subsets) |
| Upward compatibility (superset instruction sets) | Variable-length instructions: different execution times |
| Fewer instructions per task -> better code density | Most instructions rarely used (~20% used typically) |
| Simpler compiler (microcode matches HLL constructs) | |
| More instructions fit in cache (variable size) | |

| RISC advantages | RISC disadvantages |
|---|---|
| Faster execution | Programmer must schedule instructions carefully |
| Simple hardware | Debugging harder (instruction scheduling) |
| Shorter design cycle, smaller die, lower power | Needs very fast memory to feed instructions |

**Exam line:** CISC buys high code density (fewer instructions per algorithm); RISC buys simpler, faster silicon with easier compilers - modern chips (Pentium onwards) are hybrid RISC/CISC superscalar designs. Architecture examples by vendor: Intel 80x86 and Motorola 680x0 (CISC); Sun SPARC, SGI MIPS, HP PA-RISC, IBM PowerPC, Compaq Alpha (RISC).

---

## 4. Assembly language and the language hierarchy

### 4.1 Why assembly exists

Each processor family has its own instruction set - its **machine language**, strings of 1s and 0s. Machine language is too obscure for development, so **assembly language** represents each machine instruction as a symbolic **mnemonic** for that specific processor family.

### 4.2 Machine vs assembly vs high-level language (exam-ready table)

| Aspect | Machine language | Assembly language | High-level language |
|---|---|---|---|
| Form | Binary codes | Mnemonics | English-like statements |
| Processor dependence | Dependent | Dependent | Independent |
| Memory needed | Least | Least | More |
| Execution time | Least | Least | More |
| Development | Difficult | Simpler than machine | Easy |
| User friendliness | Not user friendly | Less user friendly | User friendly |
| Examples | 10110000 01100001 | MOV EAX, 12H | BASIC, PASCAL, C |

**Slide example (machine code):**

```text
Addr     Binary     Hex   Meaning
00100H   11100100   E4    IN from port 05
00101H   00000101   05
00102H   00000100   04    ADD
00103H   00000111   07    07H
00104H   11100110   E6    OUT to port 02
00105H   00000010   02

Same job in assembly:  MOV EAX, 12H / MOV EBX, 13H / ADD AX, BX
```

### 4.3 Advantages of knowing/writing assembly

- Reveals how programs interface with the OS, processor, and BIOS.
- Shows how data is represented in memory and external devices.
- Shows how the processor accesses and executes instructions.
- Requires **less memory and execution time**.
- Enables hardware-specific jobs easily.
- Ideal for **time-critical jobs, interrupt service routines, and memory-resident programs**.

---

## 5. ALP tools: assembler to emulator (the tool chain)

```text
source.asm -> [ASSEMBLER] -> object.obj + list.lst
           -> [LINKER]    -> executable (.exe) + link map (.map)
           -> [LOADER]    -> program loaded into memory
           -> [DEBUGGER / EMULATOR] -> run, test, debug
```

### 5.1 Assembler (two passes)

Translates the source file into binary/object code, reading the source from disk and generating two files:

- **Object file:** binary codes of the instructions + address information.
- **List file:** assembly statements + binary codes + offset for each instruction.

| Pass | Operations |
|---|---|
| First pass | Read source program; create the **symbol table**; replace mnemonics with binary codes; detect syntax errors; assign relative addresses to instructions and data |
| Second pass | Replace symbols in operand fields with addresses from the symbol table |

### 5.2 Linker

- Joins several object files into one large object file.
- Produces the **link file** (binary codes of all combined modules) and the **link map** (address information).
- Output is a **relocatable** program placeable anywhere in memory; generates `.exe` and `.map` files.

### 5.3 Loader

Part of the OS that brings the executable from disk into memory; responsible for **loading and relocation**.

| Type | Behavior |
|---|---|
| Absolute loader | Loads at the location named in the file's header; passes control; does NO relocation or linking |
| Relocating loader | Relocates the program in memory (computes relative offsets, costing some delay) |

### 5.4 Locator

Assigns the specific addresses where segments of object code load into memory. Example: IBM PC DOS's **EXE2BIN** converts a `.EXE` into a `.BIN` file with physical addresses.

### 5.5 Debugger

Loads the object program into memory, executes it, and helps debug: stop after each instruction, check/alter memory and register contents, set breakpoints anywhere.

### 5.6 Emulator

A **hardware + software** combination used to test and debug an external (target) system: a multi-wire cable connects the host to the target; object code downloads into the target's RAM and runs under the emulator's software; it also debugs and stores **trace data** of execution for future reference.

---

## 6. NASM basics: sections, syntax, and the first program

### 6.1 Assembly environments

Assemblers: Microsoft **MASM**, Borland **TASM**, GNU **GAS**, and **NASM** (Netwide Assembler). The course uses **NASM**: free, well documented, works on Linux and Windows, supports 16-bit, 32-bit (IA-32), and 64-bit (x86-64) programs; originally by Simon Tatham with Julian Hall, now maintained by a team led by H. Peter Anvin.

**Installing NASM on Ubuntu:**

```bash
sudo apt-get update          # refresh package lists from repositories
sudo apt-get install nasm    # install NASM
nasm -v                      # verify version
```

Source-build alternative: `sudo apt-get remove nasm`, extract the NASM tarball, then `./configure`, `make`, `sudo make install`.

### 6.2 The three sections of an assembly program

| Section | Purpose | Declared with |
|---|---|---|
| `.data` | Initialized data/constants (does not change at runtime) | `section .data` |
| `.bss` | Uninitialized variables/buffers (zero-filled, static) | `section .bss` |
| `.text` | Actual code; must expose the entry point | `section .text` + `global _start` + `_start:` |

`global _start` tells the kernel where execution begins.

**Comments** start with a semicolon: `add eax, ebx ; adds ebx to eax`.

### 6.3 Statement format

```text
[label]  mnemonic  [operands]  [;comment]
```

Examples from the slides:

```text
INC  COUNT        ; increment memory variable COUNT
MOV  TOTAL, 48    ; transfer 48 into memory variable TOTAL
ADD  AH, BH       ; add BH into AH
AND  MASK1, 128   ; AND MASK1 with 128
```

Three statement types: **executable instructions** (one machine instruction each), **assembler directives/pseudo-ops** (non-executable, guide the assembler), and **macros** (text substitution).

### 6.4 Memory segments mapping

| Segment | Sections | Nature |
|---|---|---|
| Data segment | `.data` and `.bss` | Static; `.data` cannot expand after declaration; `.bss` is zero-filled buffers |
| Code segment | `.text` | Fixed area holding instruction codes |
| Stack segment | (runtime stack) | Holds values passed to functions/procedures |

**Beyond-slides enrichment (in the syllabus: "Linux basics, system functions"):** a minimal NASM program for 64-bit Linux and the assemble-link-run workflow:

```nasm
section .data
    msg db "Hello, World!", 10   ; 10 = newline
    len equ $ - msg              ; length = current offset - start

section .text
    global _start
_start:
    mov rax, 1                   ; sys_write
    mov rdi, 1                   ; fd = stdout
    mov rsi, msg                 ; buffer address
    mov rdx, len                 ; length
    syscall                      ; invoke the kernel
    mov rax, 60                  ; sys_exit
    xor rdi, rdi                 ; exit code 0
    syscall
```

```bash
nasm -f elf64 hello.asm -o hello.o   # assemble
ld hello.o -o hello                  # link
./hello                              # run
```

**Debugging with GNU debugger (gdb) - syllabus topic:**

```bash
nasm -f elf64 -g -F dwarf hello.asm -o hello.o   # assemble with debug info
ld hello.o -o hello
gdb ./hello
```

Useful gdb commands: `break _start` (breakpoint), `run`, `stepi`/`nexti` (step one instruction), `info registers` (view registers), `x/5xb msg` (examine 5 hex bytes at msg), `disassemble` (view machine code), `quit`.

---

## 7. Variables: define and reserve directives

### 7.1 Initialized data: the five define directives

Syntax: `[variable-name] define-directive initial-value [, initial-value]...` - the assembler assigns each name an offset in the data segment.

| Directive | Purpose | Storage | Range (signed / unsigned) | Example |
|---|---|---|---|---|
| DB | Define Byte | 1 byte | -128..+127 / 0..255 | `List DB 08H` |
| DW | Define Word | 2 bytes | -32,768..+32,767 / 0..65,535 | `List DW 2534H` |
| DD | Define Doubleword | 4 bytes | 32-bit values | `List DD ?` |
| DQ | Define Quadword | 8 bytes (4 words) | up to 16 hex digits | `List DQ 1234567898765432H` |
| DT | Define Ten Bytes | 10 bytes | stores DECIMAL directly (unlike the others) | `List DT 1234567890` |

Facts to quote: decimal values convert automatically to binary/hex; the processor uses **little-endian** byte ordering (low byte at the low address); negative numbers are stored in **2's complement**; floating point uses 32 bits (short) or 64 bits (long); `?` reserves the space without initializing.

### 7.2 Uninitialized data: the reserve directives

Syntax: `[name] reserve-directive count` - takes one operand: the number of units to reserve (used in `.bss`).

| Directive | Purpose |
|---|---|
| RESB | Reserve a Byte |
| RESW | Reserve a Word (2 bytes) |
| RESD | Reserve a Doubleword (4 bytes) |
| RESQ | Reserve a Quadword (8 bytes) |
| REST | Reserve Ten Bytes (10 bytes) |

Example: `buffer RESB 64` reserves 64 uninitialized bytes.

### 7.3 DUP operator

Format: `[name] data-type number DUP (value)` - repeats values for arrays/tables; works after DB/DW/DD/DQ/DT; can be nested.

```text
List DB 20 DUP(0)              ; 20 bytes, each = 0
Table DW 10 DUP(5 DUP(1))      ; nested DUP: 10 groups of 5 words, each word = 1
```

---

## 8. Assembler directives (pseudo-ops)

**Definition:** statements that control how the source program assembles and lists. They act only during assembly and **generate no machine-executable code**.

### 8.1 Segment directives

| Directive | Format | Purpose |
|---|---|---|
| .CODE | `.CODE [name]` | Begins the code segment (NASM: `section .text`, `global _start`, `_start:`) |
| .DATA | `.DATA` | Begins the data segment (NASM: `section .data`) |
| .STACK | `.STACK [size]` | Defines the stack; default 1024 bytes (e.g., `.STACK 200` reserves 200 bytes) |

MASM-style full segment initialization: `ASSUME CS:CODE, DS:DATA, SS:STACK` with `STACK SEGMENT ... STACK ENDS`.

### 8.2 Data definition and constants

| Directive | Format | Notes |
|---|---|---|
| DB / DW / DD / DQ / DT | `[name] directive value` | See Section 7.1 table |
| DUP | `[name] type n DUP(value)` | Repeats/nests for arrays (Section 7.3) |
| EQU | `[name] EQU value` | Names a value; the assembler substitutes it everywhere; **cannot be redefined**; written at program start (e.g., `FACTORIAL EQU 05H`) |
| %assign | `%assign TOTAL 10` | Numeric constants like EQU but **redefinable** later (`%assign TOTAL 20`); case-sensitive |
| %define | `%define PTR [EBP+4]` | Numeric AND string constants, like C's `#define`; redefinable; case-sensitive |

### 8.3 Multi-module directives (EXTRN, PUBLIC, GLOBAL)

| Directive | Meaning | Example |
|---|---|---|
| EXTRN | The names that follow live in another assembly module; lets the linker connect modules | `EXTRN DISP: FAR` |
| PUBLIC | Marks variables/labels as available to other linked modules | `PUBLIC MULTIPLIER, DIVISOR` |
| GLOBAL | Works as either PUBLIC or EXTERN; makes a symbol available to all linked modules | `GLOBAL FACTOR` |

**Cross-module call pattern (slides):** File1.asm declares `EXTRN ROUTINE:FAR`; File2.asm defines `PUBLIC ROUTINE PROC FAR ... ROUTINE ENDP`; the linker connects the call across modules.

### 8.4 Operators and location control

| Item | Meaning | Example |
|---|---|---|
| LENGTH | Number of elements in a named data item (string/array); stored in hex by the 8086 | `MOV CX, LENGTH STRING` |
| OFFSET | Offset/displacement of a named data item (or procedure) from its segment start | `MOV AX, OFFSET NUM` |
| ORG | Sets the location counter (LC) to any value; LC starts at 0000H per segment | `ORG 500H` |
| $ | The current LC value = next available byte location; used for relative jumps | `ORG $+50` skips 50 bytes |

### 8.5 PROC and ENDP

```text
FACT PROC NEAR        ; start of procedure
    ; statements
FACT ENDP             ; end of procedure
... 
CALL FACT             ; invoked by CALL with the procedure name
```

(The slides also show MASM-style high-level control directives `.WHILE/.IF/.ELSE/.BREAK/.ENDIF` used inside procedures.)

---

## 9. Procedures and macros

### 9.1 NEAR vs FAR procedures (guaranteed exam comparison)

| Aspect | NEAR procedure | FAR procedure |
|---|---|---|
| Location | Declared in the SAME segment as the main program | Declared in a DIFFERENT segment |
| Stack on call | Only IP pushed (CS unchanged) | Both IP and CS pushed |
| Stack memory | Less required | More required |
| Call type | Intra-segment call | Inter-segment call |

### 9.2 Reentrant and recursive procedures

| Type | Meaning |
|---|---|
| Reentrant | Can be interrupted and called again (main -> P1 -> P2 -> P1) while the earlier call is still active; works because each invocation keeps its data on the stack |
| Recursive | A procedure that calls ITSELF (main -> P -> P -> P), with returns unwinding in reverse order |

### 9.3 Macros (NASM)

Purpose: simplify/reduce repetitive coding, reduce repetition errors, improve readability, and execute **faster** (no CALL/RET overhead).

```nasm
%macro SUMTwo 2            ; macro name, 2 parameters
    mov eax, %1            ; %1 = first parameter
    add eax, %2            ; %2 = second parameter
%endmacro

_start:
    SUMTwo 5, 7            ; expands to: mov eax,5 / add eax,7
```

### 9.4 Procedure vs macro (guaranteed exam comparison)

| Aspect | Procedure | Macro |
|---|---|---|
| Machine code in memory | Stored ONCE; executed via CALL/RET | Generated EVERY time the macro is invoked |
| Memory needed | Less | More |
| Access during execution | CALL and RET instructions | By its name, expanded at assembly time |
| Parameter passing | Registers, pointers, memory, or stack | As part of the calling statement |
| Execution speed | Slightly slower (call/ret overhead) | Faster (straight-line code) |

---

## 10. Scenario answer frameworks

### 10.1 Explain the program-development flow

```text
1. Specify the problem -> 2. design the solution (algorithm) ->
3. code it in assembly -> 4. debug it.
Tools then transform the code: assembler (obj + list) -> linker (.exe/.map)
-> loader (into memory) -> locator (fixed addresses) -> debugger/emulator (test).
```

### 10.2 Why assembly for embedded/time-critical work

```text
1. Least memory and fastest execution (no runtime layers).
2. Direct hardware access (ports, registers, ISRs).
3. Deterministic timing for interrupt service routines.
4. Trade-off: processor-dependent and slower to develop -> use only where needed.
```

### 10.3 Choosing Von Neumann vs Harvard for a design

```text
1. Need flexible self-modifying/unified memory + big programs -> Von Neumann.
2. Need simultaneous fetch+data access, deterministic timing (DSP/AVR) -> Harvard.
3. Quote the two comparison tables (Sections 2.3, 3.2) and pick by workload.
```

---

## 11. Common exam mistakes

1. Saying a microprocessor alone is a computer - it lacks memory/IO/support logic.
2. Mixing up the two assembler passes: pass 1 builds the symbol table; pass 2 substitutes addresses.
3. Confusing linker (joins object files, .exe/.map) with loader (brings the executable into memory).
4. Saying the absolute loader relocates (only the relocating loader does).
5. Forgetting that assembler directives generate NO machine code.
6. DB range errors: signed -128..+127, unsigned 0..255; DW: signed -32,768..+32,767, unsigned 0..65,535.
7. Claiming DT stores hex like the others - DT stores decimal directly.
8. EQU vs %assign: EQU cannot be redefined; %assign/%define can (and are case-sensitive).
9. NEAR vs FAR stack behavior: NEAR pushes IP only; FAR pushes IP + CS.
10. Saying macros execute faster because they are in memory once - that is PROCEDURES; macros are faster because there is no CALL/RET, but they consume more memory.
11. Forgetting `global _start` in the `.text` section - the program has no entry point.
12. Confusing `LENGTH` (element count) with `OFFSET` (displacement from segment start).

---

## 12. Rapid revision

### 12.1 One-line definitions

| Term | Definition |
|---|---|
| Microprocessor | CPU on a chip; needs external memory/IO to be a computer |
| Microcomputer | MPU + memory + I/O on a system bus |
| Microcontroller | CPU + memory + I/O integrated on one chip for dedicated control |
| Von Neumann architecture | Shared memory + single bus for code and data (80x86) |
| Harvard architecture | Separate program/data memories and pathways (AVR, DSPs) |
| CISC | Many complex variable-length instructions, memory-to-memory, microcoded |
| RISC | Few simple fixed-length instructions, load/store only, hardwired, many registers |
| Assembly language | Symbolic (mnemonic) representation of a processor's machine code |
| Assembler | Two-pass translator: source -> object + list files; builds the symbol table |
| Linker | Joins object files into a relocatable executable (.exe/.map) |
| Loader | OS part that loads the executable into memory (absolute or relocating) |
| Locator | Assigns final segment addresses (EXE2BIN: .EXE -> .BIN) |
| Debugger | Load, run, step, breakpoint, inspect registers/memory |
| Emulator | Hardware + software testing rig with trace capture for a target system |
| section .data / .bss / .text | Initialized data / zero-filled buffers / code with `_start` |
| DB, DW, DD, DQ, DT | Define 1, 2, 4, 8, 10 bytes (DT stores decimal) |
| RESB..REST | Reserve uninitialized storage in .bss |
| DUP | Repeats/nests storage values for arrays |
| EQU / %assign / %define | Fixed name-binding / redefinable numeric / redefinable numeric+string |
| EXTRN / PUBLIC / GLOBAL | External symbols / exported symbols / either |
| ORG, $ | Set the location counter / current location-counter value |
| PROC/ENDP, NEAR/FAR | Procedure bounds; same-segment (IP only) vs cross-segment (IP+CS) call |
| Reentrant / recursive | Callable while active / calls itself |
| Macro | Text-substitution template (%macro/%endmacro); expanded at assembly time |

### 12.2 Mnemonics

- Computer parts: **C-M-I-B** = CPU, Memory, I/O, Bus.
- Tool chain: **"AL loaders Love Debugging Emulators"** = Assembler, Linker, loader, Locator, Debugger, Emulator.
- Define directives by size: **B-W-D-Q-T** = 1-2-4-8-10 bytes ("Big Words Double Quick, Ten").
- Passes: **P1 = Prepare symbols; P2 = Plug addresses.**
- Procedure types: **NEAR = Near segment (IP only); FAR = Far segment (IP+CS).**

### 12.3 Quick reference

```text
Statement : [label] mnemonic [operands] [;comment]
Sections  : .data (init) | .bss (buffers) | .text + global _start
Sizes     : DB 1 | DW 2 | DD 4 | DQ 8 | DT 10 bytes
Endianness: little-endian; negatives in 2's complement
Stack     : .STACK default 1024 bytes
Macro     : %macro NAME n ... %endmacro   (params %1..%n)
```

---

## 13. Practice questions

### 13.1 MCQs

1. A microprocessor by itself is:
   - A) a complete computer
   - B) only the CPU of a computer
   - C) a controller
   - D) an operating system

2. Which architecture uses separate pathways for instructions and data?
   - A) Von Neumann
   - B) Harvard
   - C) CISC
   - D) Microprogrammed

3. 80x86 follows which architecture?
   - A) Harvard
   - B) Von Neumann
   - C) Both
   - D) Neither

4. Typical RISC instruction count is about:
   - A) 300
   - B) 50
   - C) 150
   - D) unlimited

5. Which RISC rule is true?
   - A) memory-to-memory ALU ops
   - B) only load/store touch memory
   - C) variable-length instructions
   - D) microcoded control

6. The assembler's first pass creates:
   - A) the .exe file
   - B) the symbol table
   - C) the link map
   - D) trace data

7. Which tool joins several object files?
   - A) loader
   - B) linker
   - C) locator
   - D) emulator

8. EXE2BIN is an example of a:
   - A) debugger
   - B) loader
   - C) locator
   - D) assembler

9. NASM's code section is declared with:
   - A) section .data
   - B) section .bss
   - C) section .text + global _start
   - D) .STACK

10. DW allocates:
    - A) 1 byte
    - B) 2 bytes
    - C) 4 bytes
    - D) 8 bytes

11. `List DB 20 DUP(0)` reserves:
    - A) 20 words of zeros
    - B) 20 bytes, each 0
    - C) one byte 20 times larger
    - D) 20 uninitialized bytes

12. Which directive CANNOT be redefined?
    - A) %assign
    - B) %define
    - C) EQU
    - D) MOV

13. A NEAR call pushes:
    - A) IP only
    - B) CS only
    - C) IP and CS
    - D) flags only

14. Which is TRUE of macros?
    - A) one copy in memory, called by CALL
    - B) code generated at each invocation; faster execution
    - C) slower than procedures
    - D) require stack for parameters

15. `ORG $+50` means:
    - A) start at absolute 50H
    - B) move the location counter 50 bytes past its current value
    - C) define 50 variables
    - D) set offset to 50H

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | MPU = CPU on a chip |
| 2 | B | Harvard = separate pathways |
| 3 | B | 80x86 = stored program, shared memory |
| 4 | B | ~50 simple instructions |
| 5 | B | Load/store only access memory |
| 6 | B | Pass 1 builds the symbol table |
| 7 | B | Linker joins object files |
| 8 | C | Locator assigns physical addresses |
| 9 | C | Text section + entry point |
| 10 | B | DW = define word = 2 bytes |
| 11 | B | 20 bytes each initialized to 0 |
| 12 | C | EQU is fixed; %assign/%define redefine |
| 13 | A | Intra-segment: IP only |
| 14 | B | Macro expands inline; no CALL/RET |
| 15 | B | $ = current location counter |

---

### 13.2 Short-answer questions

**Q1. Define a microprocessor. Why is it not a computer?**

**Answer:** A CPU on a single chip - a general-purpose digital processor. It is not a computer because it lacks memory, I/O devices, and support logic; adding those makes a microcomputer.

---

**Q2. Differentiate Von Neumann and Harvard architectures.**

**Answer:** Von Neumann: single shared memory + one bus for code and data; sequential fetch/access; code readable as data (80x86). Harvard: separate program/data memories and pathways; simultaneous fetch + data access; instruction memory can be ROM/wider (AVR, DSPs).

---

**Q3. List four advantages of assembly language.**

**Answer:** Least memory and execution time; direct hardware-specific control; ideal for time-critical jobs and ISRs; reveals how programs interface with the OS/BIOS/processor.

---

**Q4. What does the assembler produce, and what is a list file?**

**Answer:** An object file (binary codes + address info) and a list file (assembly statements + binary codes + each instruction's offset) - produced over two passes.

---

**Q5. Differentiate absolute and relocating loaders.**

**Answer:** Absolute loader: places the program at the header-specified location and passes control - no relocation or linking. Relocating loader: adjusts relative offsets to place the program anywhere (costs a small delay).

---

**Q6. What does EQU do, and how does it differ from %assign?**

**Answer:** EQU binds a name to a value and substitutes it throughout assembly, without redefinition; %assign defines redefinable numeric constants (case-sensitive).

---

**Q7. When is a procedure reentrant?**

**Answer:** When it can be interrupted and re-entered while the first invocation is still active (main -> P1 -> P2 -> P1), because each activation keeps its locals/return data on the stack.

---

**Q8. Why do macros execute faster than procedures?**

**Answer:** A macro expands to straight-line code at assembly time - no CALL/RET or stack work at runtime - at the cost of more memory (code duplicated per invocation).

---

### 13.3 Long-answer questions

**Q1. Explain the Von Neumann and Harvard architectures with diagrams and a comparison.**

**Answer:** Draw both block diagrams (Sections 2.1-2.2), then give the Section 2.3 table: memory layout, buses, concurrent fetch, speed, memory design freedom, self-modifying code, examples (80x86 vs AVR/DSP).

---

**Q2. Compare CISC and RISC with features, advantages, disadvantages, and examples.**

**Answer:** Feature table (instruction count/format, addressing modes, memory access, registers, control), the two advantage/disadvantage lists, the code-density vs silicon-speed exam line, and vendor examples (80x86/68000 vs MIPS/ARM/SPARC/Alpha/PowerPC).

---

**Q3. Explain the ALP tool chain: assembler, linker, loader, locator, debugger, emulator.**

**Answer:** Section 5 flow diagram + one definition paragraph each: two assembler passes and outputs; linker outputs (.exe/.map, relocatable); loader types; EXE2BIN locator; debugger features; emulator hardware+software with trace data.

---

**Q4. Explain NASM program structure and the define/reserve directives with ranges.**

**Answer:** Three sections + `global _start`; statement format; then the DB/DW/DD/DQ/DT table (sizes, ranges, examples), reserve directives, little-endian + 2's complement + floating-point notes, and DUP (with nesting).

---

**Q5. Explain assembler directives: .CODE, .DATA, .STACK, EQU, EXTRN, PUBLIC, ORG with examples.**

**Answer:** Section 8 tables: segment directives (with .STACK default 1024), EQU (no redefine) vs %assign/%define (redefinable, case-sensitive), multi-module EXTRN/PUBLIC/GLOBAL with the two-file ROUTINE:FAR pattern, ORG/$ location-counter control, PROC/ENDP.

---

**Q6. Differentiate NEAR and FAR procedures; explain reentrant and recursive procedures.**

**Answer:** Section 9.1 table (segment, IP vs IP+CS, stack size, intra vs inter segment) + Section 9.2 call-chain diagrams (main -> P1 -> P2 -> P1 reentrancy; self-calling recursion with unwinding returns).

---

**Q7. Differentiate procedures and macros. When would you use each?**

**Answer:** Section 9.4 table; usage rule: procedures for large frequently-called bodies (memory economy), macros for tiny, time-critical snippets (speed, no call overhead).

---

**Q8. Write and explain a minimal NASM program for Linux, and describe debugging it with gdb.**

**Answer:** Section 6.4 hello-world listing: sys_write (rax=1, rdi=1, rsi=msg, rdx=len, syscall) and sys_exit (rax=60); assemble with `nasm -f elf64 -g -F dwarf`, link with `ld`, run; then gdb: break _start, run, stepi, info registers, x/xb memory inspection.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| System bus | Address/data/control lines connecting CPU, memory, I/O |
| MPU | Microprocessor unit: CPU on one chip |
| Firmware | Software burned into ROM/Flash |
| Stored program concept | Program instructions held in memory like data (von Neumann) |
| Mnemonic | Symbolic name of a machine instruction (MOV, ADD) |
| Opcode | The binary operation code within an instruction |
| Pseudo-op | Assembler directive: guides assembly, generates no machine code |
| Symbol table | Pass-1 structure mapping names -> relative addresses |
| Link map | Linker output listing final addresses of combined modules |
| Relocatable code | Code that runs correctly from any base address |
| Location counter (LC) | Assembler's running byte counter within a segment ($ = current) |
| Little-endian | Low byte stored at the low address |
| 2's complement | Binary encoding of negative numbers |
| Intra/inter segment call | NEAR (same segment) / FAR (different segment) procedure call |
| Trace data | Emulator's recorded execution history |

---

## 15. Unit 1 checklist

- [ ] Draw the microcomputer block diagram (CPU/memory/IO/bus, buffers/latches).
- [ ] Tabulate mainframe vs minicomputer vs microcomputer.
- [ ] Explain microprocessor vs microcomputer vs microcontroller.
- [ ] Compare Von Neumann and Harvard with diagrams and the full table.
- [ ] Compare CISC and RISC with features, trade-offs, and vendor examples.
- [ ] Write the machine/assembly/HLL comparison table.
- [ ] Explain all six ALP tools including the two assembler passes and loader types.
- [ ] Write the NASM section skeleton and statement format.
- [ ] Recite DB/DW/DD/DQ/DT sizes and ranges; use DUP (nested).
- [ ] Use EQU vs %assign vs %define correctly.
- [ ] Explain EXTRN/PUBLIC/GLOBAL with a two-module example.
- [ ] Use ORG and $; distinguish LENGTH from OFFSET.
- [ ] Tabulate NEAR vs FAR; draw reentrant/recursive call chains.
- [ ] Write the procedure-vs-macro table and a %macro example.
- [ ] Assemble, link, run, and gdb-debug a NASM program on Linux.

---

**Next chapter when you are ready:** Unit 2 - 8086 Microprocessor (architecture, register organization, memory organization, signals, and addressing modes - the QB pattern suggests heavy numerical/path-based questions).
