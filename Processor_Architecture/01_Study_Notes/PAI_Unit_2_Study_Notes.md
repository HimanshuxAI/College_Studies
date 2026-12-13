# Unit 2: 8086 Microprocessor and Addressing Modes

**Course:** 23CSE1007 - Processor Architecture and Interfacing  
**Unit:** II - 8086 Microprocessor  
**Prepared from:** `PAI Unit - 2 Part-1.pptx.pdf` (24 pages) and `PAI Unit - 2 Part-2.pptx.pdf` (16 pages, addressing modes).

**Syllabus (Unit II):** introduction to microprocessors (8-bit and 16-bit) - 8086 architecture functional diagram - register organization - programming model - physical memory organization - signal descriptions - addressing modes - instruction format and instruction set - 8086 ALP sample programs.

---

## 0. How to use these notes

1. Read Sections 1-4 for architecture, registers, and memory organization.
2. Master Section 5: the 12 addressing modes with their effective-address and physical-address calculations. This is the numerical heart of the unit.
3. Learn the flag register bit layout and each flag's trigger condition - direct theory questions.
4. Use Section 10 for revision and Section 11 for practice.

---

## 1. 8086 overview

| Fact | Value |
|---|---|
| Generation | Intel's **first 16-bit processor**, released **1978** |
| Fabrication | Originally HMOS, now HMOS III |
| Transistors | ~29,000 |
| Package | 40-pin DIP |
| Supply | 5 V |
| Clock | No internal clock; external asymmetric source with **33% duty cycle** |
| Address width | **20-bit address** -> addresses 2^20 = **1 MB** of memory |
| Data width | 16-bit |

### 1.1 8-bit vs 16-bit microprocessors (syllabus; enrichment beyond slides)

| Aspect | 8-bit (e.g., 8085) | 16-bit (8086) |
|---|---|---|
| Data bus | 8 bits | 16 bits |
| Address bus | 16 bits (64 KB) | 20 bits (1 MB) |
| Registers | 8-bit | 16-bit (splittable into 8-bit halves) |
| Multiplication/division | Not native | Native MUL/DIV instructions |
| Segmentation/pipelining | None | Segments + 6-byte prefetch queue |
| Typical use | Simple appliances, toys | PCs, multi-user systems |

## 2. 8086 architecture: BIU and EU

The 8086 is internally split into two units that **work independently**:

| Unit | Does | Contains |
|---|---|---|
| **BIU** (Bus Interface Unit) | Fetches instructions, reads data from memory and I/O ports, writes data to memory and I/O ports | Segment registers (CS, DS, SS, ES), Instruction Pointer (IP), dedicated **20-bit address adder**, 6-byte instruction queue |
| **EU** (Execution Unit) | Decodes and executes the instructions already fetched by the BIU | 16-bit ALU + decoder/control system, general registers AX/BX/CX/DX, pointers SP/BP, index registers SI/DI, flag register |

### 2.1 Instruction queue and pipelining

- The BIU prefetches up to **6 bytes** of instruction code into a **FIFO queue**, ahead of time.
- Overlapping fetch with execution = **pipelining** -> speeds up the processor.
- When the EU needs an instruction, it takes it from the queue; the BIU refills the queue during idle bus cycles.

```text
BIU:  fetch -> [ 6-byte FIFO queue ] -> EU: decode + execute
      (overlap of fetch and execute = pipelining)
```

## 3. Register organization (programming model)

### 3.1 Register groups

| # | Type | Width | Registers |
|---|---|---|---|
| 1 | General purpose | 16-bit | AX, BX, CX, DX |
| 1a | (as 8-bit halves) | 8-bit | AL, AH, BL, BH, CL, CH, DL, DH |
| 2 | Pointer | 16-bit | SP, BP |
| 3 | Index | 16-bit | SI, DI |
| 4 | Instruction pointer | 16-bit | IP |
| 5 | Segment | 16-bit | CS, DS, SS, ES |
| 6 | Flag (PSW) | 16-bit | Flag register (9 used bits) |

```text
        16-bit register split into two 8-bit halves:
        +----+----+
        | AH | AL |   = AX   (AH = high byte, AL = low byte)
        +----+----+
        (same pattern: BX = BH/BL, CX = CH/CL, DX = DH/DL)
```

### 3.2 Segment registers and IP (BIU)

| Register | Points to | Offset used with | Notes |
|---|---|---|---|
| **CS** | Base of the current CODE segment | IP | All instructions are relative to CS x 10H plus IP's offset |
| **DS** | Current DATA segment (most operands) | SI, DI, or a 16-bit displacement | Default segment for memory data |
| **SS** | Current STACK segment | SP (for PUSH/POP), BP (in based addressing) | Stack operations use SS:SP |
| **ES** | EXTRA segment (data beyond the 64 KB of DS) | DI for string destinations | String instructions use ES:DI for destination |
| **IP** | Next instruction within the current code segment | - | 16-bit offset into the 64 KB code segment; auto-incremented |

**Segment size rule:** the 1 MB memory is divided into segments of up to **64 KB** each; the 8086 directly addresses **four segments at a time** (CS, DS, SS, ES) = 256 KB active out of 1 MB.

### 3.3 General registers and their special functions (EU)

| Register | Name | Special function |
|---|---|---|
| AX (AH:AL) | Accumulator | 16/8-bit results of arithmetic-logic; I/O instructions use AX/AL; MUL/DIV use AX/AL |
| BX (BH:BL) | Base | The ONLY general register usable for memory addressing (base addressing); default segment DS |
| CX (CH:CL) | Count | Counter for SHIFT, ROTATE, LOOP (e.g., `LOOP START` decrements CX without affecting flags; jumps while CX != 0) |
| DX (DH:DL) | Data | Holds high 16-bit result in 16x16 MUL; high 16 bits of the 32-bit dividend and 16-bit remainder in DIV; also I/O port address in indirect port addressing |
| SP | Stack pointer | Offset of the TOP of the stack (SS:SP); auto-updated by PUSH/POP |
| BP | Base pointer | Offset into the stack segment for based addressing (SS:BP) |
| SI | Source index | Index of the SOURCE operand for string instructions (with DS) |
| DI | Destination index | Index of the DESTINATION operand for string instructions (with ES) |

### 3.4 Flag register (PSW): bit layout and meanings

```text
Bit:  15 14 13 12  11 10  9  8  7  6  5  4  3  2  1  0
      X  X  X  X  OF DF IF TF SF ZF  X AF  X PF  X CF
      (bits 1, 3, 5 and 12-15 are unused/reserved)
```

| Flag | Bit | Set when |
|---|---|---|
| CF (Carry) | 0 | Carry out of the MSB in addition, or borrow in subtraction |
| PF (Parity) | 2 | Lower byte of the result has an EVEN number of 1s (cleared for odd) |
| AF (Auxiliary carry) | 4 | Carry from bit 3 to bit 4 (lowest nibble) in addition, or borrow in subtraction - used by BCD arithmetic |
| ZF (Zero) | 6 | Result of the computation/comparison is zero |
| SF (Sign) | 7 | Result is negative (MSB = 1) |
| TF (Trap) | 8 | Processor single-steps: internal interrupt after each instruction |
| IF (Interrupt) | 9 | Enables recognition of external maskable interrupts (clearing IF disables them) |
| DF (Direction) | 10 | String direction: DF=0 -> lowest to highest address (auto-increment SI/DI); DF=1 -> highest to lowest (auto-decrement) |
| OF (Overflow) | 11 | Signed result overflow: exceeds 7 bits (8-bit signed ops) or 15 bits (16-bit signed ops) |

Mnemonic for the bit order (bit 11 down to 0): **"Old Dogs Often Take Strange Zebras Across Pretty Corners"** = OF DF IF TF SF ZF (gap) AF (gap) PF (gap) CF.

---

## 4. Physical memory organization

### 4.1 The segmentation model

- 20 address lines -> 2^20 = 1 MB addressable.
- Largest register is only 16 bits, so every memory reference is written as **Segment : Offset** (e.g., 89AB:F012).
- **Physical address (PA)** = the actual address on the address bus, computed as:

```text
PA = Segment x 10H  +  Offset
     (segment shifted 4 bits left = paragraph to byte conversion,
      offset already in byte units)
```

**Worked example (from the slides):**

```text
  89AB : F012
  89AB0     (89AB x 10H)
+ 0F012     (offset, byte units)
-------
  98AC2     physical address
```

**Practice drill (do these):**

| Segment : Offset | PA |
|---|---|
| 1000 : 1234 | 10000 + 1234 = **11234H** |
| 89AB : F012 | **98AC2H** |
| 2000 : 0F0F | **20F0FH** |
| F000 : FFFF | F0000 + FFFF = **FFFFFH** (top of 1 MB) |

Note: many segment:offset pairs map to the same physical address (e.g., 1000:2345 = 1234:0000 = 12345H) - overlapping segments are legal.

### 4.2 Sign extension (needed by several addressing modes)

An 8-bit displacement is **sign-extended to 16 bits** before adding:

```text
Unsigned extension:  A8H = 1010 1000B  ->  0000 0000 1010 1000B = 00A8H
Signed extension:    A8H = 1010 1000B  ->  1111 1111 1010 1000B = FFA8H
                     (sign bit = MSB; magnitude bits copied into the extension)
```

### 4.3 Even and odd memory banks (syllabus topic; enrichment beyond slides)

The 1 MB memory is organized as two 512 KB banks so the 16-bit data bus can serve both bytes and words:

| Bank | Connected to | Selected by | Holds |
|---|---|---|---|
| Even bank (lower) | D0-D7 | A0 = 0 | Even-addressed bytes |
| Odd bank (upper) | D8-D15 | BHE = 0 | Odd-addressed bytes |

| Transfer | A0 | BHE |
|---|---|---|
| One byte from even address | 0 | 1 |
| One byte from odd address | 1 | 0 |
| One word from even address (aligned) | 0 | 0 (single cycle) |
| One word from odd address | 1 | 0 then 0 | 1 (two cycles) |

## 5. Addressing modes of 8086 (12 modes, 5 groups)

**Definition:** the different ways in which a source operand is denoted in an instruction are called addressing modes.

| Group | Modes |
|---|---|
| I. Register and immediate data | 1. Register, 2. Immediate |
| II. Memory data | 3. Direct, 4. Register indirect, 5. Based, 6. Indexed, 7. Based-index, 8. String |
| III. I/O ports | 9. Direct port, 10. Indirect port |
| IV. Relative | 11. Relative |
| V. Implied | 12. Implied |

Notation: a register/memory enclosed in **[brackets] refers to its CONTENTS**.

### 5.1 Register addressing (Group I)

The instruction names the register holding the data.

```text
MOV CL, DH        ; (CL) <- (DH): 8-bit register to 8-bit register
```

### 5.2 Immediate addressing (Group I)

An 8-bit or 16-bit constant is part of the instruction itself.

```text
MOV DL, 08H       ; (DL) <- 08H
MOV AX, 0A9FH     ; (AX) <- 0A9FH
```

### 5.3 Direct addressing (Group II)

The 16-bit **effective address (EA)** of the operand is written directly in the instruction (displacement from the segment base).

```text
MOV BX, [1354H]   ; (BX) <- contents of memory at DS:1354H
MOV BL, [0400H]

EA = 1354H;  BA = (DS) x 10H;  MA = BA + EA
```

### 5.4 Register indirect addressing (Group II)

A register holds the EA; only **BX, BP, DI, SI** may do this. Default base: DS (with BX, SI, DI) or SS (with BP).

```text
MOV CX, [BX]
EA = (BX)
BA = (DS) x 10H
MA = BA + EA
(CX) <- (MA), or (CL) <- (MA) and (CH) <- (MA+1)
```

### 5.5 Based addressing (Group II)

BX or BP holds a base value; the instruction adds a **signed 8-bit or unsigned 16-bit displacement** (8-bit displacements are sign-extended first). Base BX pairs with **DS**; base BP pairs with **SS**.

```text
MOV AX, [BX + 08H]
EA = (BX) + 0008H          ; 08H sign-extended to 0008H
BA = (DS) x 10H
MA = BA + EA
(AX) <- (MA), or (AL) <- (MA), (AH) <- (MA+1)
```

### 5.6 Indexed addressing (Group II)

SI or DI holds an index value; a displacement is added to form the EA (default base DS).

```text
MOV CX, [SI + A2H]
EA = (SI) + FFA2H          ; A2H SIGN-extended to FFA2H
BA = (DS) x 10H
MA = BA + EA
(CX) <- (MA), or (CL) <- (MA), (CH) <- (MA+1)
```

### 5.7 Based-index addressing (Group II)

EA = base register (BX or BP) + index register (SI or DI) + optional displacement.

```text
MOV DX, [BX + SI + 0AH]
EA = (BX) + (SI) + 000AH
BA = (DS) x 10H
MA = BA + EA
(DX) <- (MA), or (DL) <- (MA), (DH) <- (MA+1)
```

### 5.8 String addressing (Group II)

Used by string instructions. The source EA is in **SI** (base **DS**) and the destination EA is in **DI** (base **ES**). After the operation, SI and DI auto-update by +/-1 (byte) or +/-2 (word) according to **DF**:

```text
MOVS BYTE
Source :  EA = (SI),  BA = (DS) x 10H,  MA = BA + EA
Dest   :  EAE = (DI), BAE = (ES) x 10H, MAE = BAE + EAE
DF = 0 :  (SI)+1, (DI)+1   (lowest -> highest address)
DF = 1 :  (SI)-1, (DI)-1   (highest -> lowest address)
```

### 5.9 Direct port addressing (Group III)

An **8-bit port address** is written directly in the instruction (ports 00H-FFH).

```text
IN AL, [09H]
PORTaddr = 09H;  (AL) <- (PORT): the port's content moves into AL
```

### 5.10 Indirect port addressing (Group III)

The port address (16 bits, up to FFFFH) is held in **DX**.

```text
OUT [DX], AX
PORTaddr = (DX);  (PORT) <- (AX)
```

### 5.11 Relative addressing (Group IV)

The EA of the next instruction is specified **relative to IP** by a signed 8-bit displacement - used by conditional jumps.

```text
JZ 0AH
If ZF = 1: EA = (IP) + 000AH (sign-extended); BA = (CS) x 10H; MA = BA + EA -> jump
If ZF = 0: no jump; the next sequential instruction executes
```

### 5.12 Implied addressing (Group V)

The instruction has **no operands**; the operation is implied by the opcode itself.

```text
CLC     ; clear carry flag (CF = 0)
```

### 5.13 Mode identification drill (exam classic)

| Instruction | Mode | EA / action |
|---|---|---|
| `MOV CL, DH` | Register | (CL) <- (DH) |
| `MOV AX, 1234H` | Immediate | constant into AX |
| `MOV BL, [0400H]` | Direct | EA = 0400H |
| `MOV CX, [SI]` | Register indirect | EA = (SI) |
| `MOV AX, [BX+08H]` | Based | EA = (BX)+0008H, DS |
| `MOV CX, [SI+A2H]` | Indexed | EA = (SI)+FFA2H, DS |
| `MOV DX, [BX+SI+0AH]` | Based-index | EA = (BX)+(SI)+000AH |
| `MOVS BYTE` | String | DS:SI -> ES:DI, auto-update |
| `IN AL, [09H]` | Direct port | port 09H -> AL |
| `OUT [DX], AX` | Indirect port | AX -> port (DX) |
| `JZ 0AH` | Relative | EA = (IP)+000AH if ZF=1 |
| `CLC` | Implied | CF <- 0 |

---

## 6. Instruction format and instruction set

### 6.1 Instruction format (syllabus; enrichment beyond slides)

An 8086 instruction is 1 to 6 bytes: opcode byte(s) + addressing-mode byte (mod-reg-r/m) + optional displacement (1-2 bytes) + optional immediate data (1-2 bytes).

### 6.2 Instruction set categories

| Category | Representative instructions |
|---|---|
| Data transfer | MOV, XCHG, IN, OUT, LEA, LDS/LES, PUSH, POP |
| Arithmetic | ADD, ADC, SUB, SBB, MUL, IMUL, DIV, IDIV, INC, DEC, NEG, CMP |
| Logical / bit | AND, OR, XOR, NOT, TEST, SHL/SHR, ROL/ROR, RCL/RCR |
| String | MOVS, CMPS, SCAS, LODS, STOS (+ REP prefixes) |
| Branch / control | JMP, Jcc (JZ, JNZ, JC...), LOOP, CALL, RET, INT, IRET |
| Processor control | STC, CLC, CMC, STD, CLD, STI, CLI, NOP, HLT, WAIT, ESC, LOCK |

### 6.3 Processor control instructions (from the slides)

| Mnemonic | Action |
|---|---|
| STC | Set carry flag: CF <- 1 |
| CLC | Clear carry flag: CF <- 0 |
| CMC | Complement carry: CF <- CF' |
| STD | Set direction flag: DF <- 1 (auto-decrement strings) |
| CLD | Clear direction flag: DF <- 0 (auto-increment strings) |
| STI | Set interrupt enable: IF <- 1 |
| CLI | Clear interrupt enable: IF <- 0 |
| NOP | No operation |
| HLT | Halt until an interrupt occurs |
| WAIT | Wait for the TEST pin to become active |
| ESC | Pass an instruction to a coprocessor sharing the address/data bus |
| LOCK | Lock the bus during the next instruction |

### 6.4 Sample 8086 programs (syllabus; enrichment beyond slides)

**Program 1: add two 16-bit numbers**

```nasm
MOV AX, 2345H       ; first number
MOV BX, 5678H       ; second number
ADD AX, BX          ; AX = AX + BX (result 79BDH)
HLT
```

**Program 2: add an array of 5 numbers (LOOP + CX)**

```nasm
MOV CX, 05H         ; count = 5
MOV SI, 0200H       ; array base (DS:0200H)
MOV AX, 0000H       ; clear sum
BACK: ADD AX, [SI]  ; add element pointed by SI
      INC SI        ; next byte... (use ADD SI,2 for words)
      INC SI
      DEC CX        ; CX = CX - 1 (affects flags)
      JNZ BACK      ; repeat while CX != 0
HLT                 ; AX holds the sum
```

---

## 7. Signal descriptions (syllabus pointer)

The slides for this unit do not detail the pin signals; the standard summary to know for the exam: 40-pin DIP with **AD0-AD15** (multiplexed address/data), **A16/S3-A19/S6** (high address / status), **BHE/S7** (bus high enable), RD, WR, ALE, M/IO, DT/R, DEN, READY (wait-state insertion), INTR (maskable), NMI (non-maskable), INTA, RESET, MN/MX (minimum vs maximum mode), HOLD/HLDA, CLK (33% duty cycle), VCC/GND. (Deep coverage belongs to the detailed architecture lectures; quote common-function signals if asked.)

---

## 8. Scenario answer frameworks

### 8.1 Given an instruction: identify the mode and compute the PA

```text
1. Operand is a constant?               -> Immediate
2. Operand is a register name?          -> Register
3. Operand is [16-bit number]?          -> Direct (EA = that number)
4. Operand is [reg]?                    -> Register indirect (reg in BX/BP/SI/DI)
5. Operand is [BX+disp] or [BP+disp]?   -> Based (DS for BX, SS for BP)
6. Operand is [SI+disp] or [DI+disp]?   -> Indexed (DS default)
7. Operand is [base+index+disp]?        -> Based-index
8. IN/OUT with a number?                -> Direct port; with DX? -> Indirect port
9. Jump with a displacement?            -> Relative
10. No operand?                         -> Implied
Then: EA per the mode; BA = (default segment) x 10H; PA = BA + EA.
```

### 8.2 Worked PA drill

Assume DS = 2000H, SS = 3000H, BX = 1000H, SI = 0200H, BP = 0500H.

| Instruction | Mode | EA | PA |
|---|---|---|---|
| `MOV AL, [1234H]` | Direct | 1234H | 20000+1234 = **21234H** |
| `MOV AX, [BX]` | Register indirect | 1000H | 20000+1000 = **21000H** |
| `MOV AX, [BX+08H]` | Based | 1008H | **21008H** |
| `MOV CX, [SI+A2H]` | Indexed | 0200+FFA2 = 01A2H* | 20000+01A2 = **201A2H** (mod 64 KB wraparound) |
| `MOV DX, [BX+SI+0AH]` | Based-index | 1000+0200+000A = 120AH | **2120AH** |
| `MOV AL, [BP+04H]` | Based (BP -> SS) | 0504H | 30000+0504 = **30504H** |

*FA2H? No: 0200H + FFA2H = 101A2H; the EA is the low 16 bits = 01A2H (carry out of bit 15 is dropped within the 16-bit EA; the segment arithmetic stays 20-bit). Show this wraparound awareness in answers.

---

## 9. Common exam mistakes

1. Writing PA = Segment + Offset without the x 10H shift (must shift CS/DS/SS/ES one hex place left).
2. Forgetting that only BX, BP, SI, DI can hold an EA in register indirect mode (not AX/CX/DX).
3. Using DS with BP - based addressing with BP defaults to SS.
4. Not sign-extending 8-bit displacements (A2H -> FFA2H, not 00A2H) in indexed/based modes.
5. Confusing based (BX/BP + displacement) with indexed (SI/DI + displacement).
6. String mode: source is DS:SI but destination is ES:DI - mixing the segments loses marks.
7. Saying DF=1 means auto-increment; DF=1 is auto-DECREMENT (highest to lowest).
8. Direct port addressing is 8-bit only (00H-FFH); 16-bit port addresses require DX (indirect).
9. Flag layout errors: OF is bit 11, CF bit 0; AF triggers at nibble boundary (bit 3 carry).
10. Saying the 8086 has an internal clock - it needs an external 33% duty-cycle clock source.
11. Quoting 640 KB instead of 1 MB of addressable memory (2^20 = 1 MB; 640 KB was DOS's RAM limit convention).
12. Forgetting the queue: 6 bytes, FIFO, enabling pipelining.

---

## 10. Rapid revision

### 10.1 One-line definitions

| Term | Definition |
|---|---|
| 8086 | Intel's first 16-bit CPU (1978); 29,000 transistors, 40-pin DIP, 5 V, 20-bit address = 1 MB |
| BIU | Bus Interface Unit: fetches instructions, does all bus reads/writes, holds segments + IP + 6-byte queue |
| EU | Execution Unit: decodes/executes; 16-bit ALU + general/pointer/index registers + flags |
| Pipelining | Overlapping instruction fetch (BIU) with execution (EU) via the 6-byte FIFO queue |
| Segment | Up to 64 KB region of the 1 MB space; four (CS/DS/SS/ES) active at once |
| CS:IP | Code segment base : offset of the next instruction |
| SS:SP / SS:BP | Stack top / stack base-offset for based addressing |
| DS / ES | Default data segment / extra segment (string destinations via ES:DI) |
| AX, BX, CX, DX | Accumulator, Base (only address-capable GP register), Count (LOOP/SHIFT/ROTATE), Data (MUL/DIV) |
| SI / DI | Source/Destination index registers for strings |
| Flags (9) | OF DF IF TF SF ZF AF PF CF (bits 11,10,9,8,7,6,4,2,0) |
| PA formula | PA = Segment x 10H + Offset |
| Sign extension | 8-bit displacement widened to 16 bits by copying the sign bit (A8H -> FFA8H) |
| Addressing mode | The way a source operand is denoted in an instruction (12 modes) |
| Register indirect | EA held in BX/BP/SI/DI: `MOV CX,[BX]` |
| Based / indexed | EA = (BX or BP)/(SI or DI) + displacement |
| Based-index | EA = base + index + displacement |
| String addressing | Source DS:SI, destination ES:DI, auto-update by DF |
| Direct/indirect port | 8-bit port in instruction / 16-bit port in DX |
| Relative addressing | EA = (IP) + signed 8-bit displacement (conditional jumps) |
| Implied addressing | No operands; operation implied (CLC, STC, NOP, HLT) |

### 10.2 Mnemonics

- Register groups: **G-P-I-I-S-F** = "Great Programmers Implement Interesting, Solid Firmware" (General, Pointer, Index, IP, Segment, Flag).
- Flags bit order: **"Old Dogs Often Take Strange Zebras Across Pretty Corners"** (OF DF IF TF SF ZF ... AF ... PF ... CF).
- EA registers: **"BIPS can hold addresses"** = BX, IP(no) - better: **"B-S-BP-SI-DI"** = BX, SI, DI (DS) and BP (SS).
- Addressing groups: **R-I-M-P-Im** = Register/Immediate, Memory (6), Ports (2), Relative, Implied.
- PA: **"Shift segment, add offset."**

### 10.3 Quick reference

```text
PA        : (SEG x 10H) + OFFSET
EA rules  : [num]=direct | [BX/BP/SI/DI]=indirect | [BX/BP+d]=based
            [SI/DI+d]=indexed | [BX/BP+SI/DI+d]=based-index
Defaults  : BX,SI,DI -> DS;  BP,SP -> SS;  string dest -> ES;  code -> CS
Queue     : 6-byte FIFO prefetch -> pipelining
Clock     : external, 33% duty cycle
```

---

## 11. Practice questions

### 11.1 MCQs

1. The 8086 address bus is:
   - A) 16-bit
   - B) 20-bit
   - C) 24-bit
   - D) 8-bit

2. The BIU's instruction queue holds up to:
   - A) 4 bytes
   - B) 6 bytes
   - C) 8 bytes
   - D) 16 bytes

3. Which register CANNOT hold an effective address?
   - A) BX
   - B) BP
   - C) DI
   - D) AX

4. `MOV AX, [BX + 08H]` uses which default segment?
   - A) CS
   - B) DS
   - C) SS
   - D) ES

5. Based addressing with BP defaults to segment:
   - A) DS
   - B) ES
   - C) SS
   - D) CS

6. In string operations, the destination address comes from:
   - A) DS:SI
   - B) ES:DI
   - C) CS:IP
   - D) SS:SP

7. DF = 1 means string processing:
   - A) lowest to highest address
   - B) highest to lowest address
   - C) is disabled
   - D) uses words only

8. The 8086 flag register has how many usable flags?
   - A) 8
   - B) 9
   - C) 10
   - D) 16

9. AF is set on a carry from bit:
   - A) 0
   - B) 3
   - C) 7
   - D) 15

10. The overlap of fetch and execution in the 8086 is called:
    - A) segmentation
    - B) pipelining
    - C) paging
    - D) emulation

11. `IN AL, [09H]` is which addressing mode?
    - A) indirect port
    - B) direct port
    - C) direct memory
    - D) immediate

12. 16-bit port addresses in I/O instructions must be held in:
    - A) AX
    - B) BX
    - C) DX
    - D) CX

13. For CS = 1000H and IP = 1234H, the physical address is:
    - A) 11234H
    - B) 21234H
    - C) 1000H
    - D) 2234H

14. The 8086 clock:
    - A) is generated internally
    - B) comes from an external source with 33% duty cycle
    - C) is 50% duty cycle internally
    - D) is not needed

15. `LOOP START` decrements which register?
    - A) BP
    - B) CX
    - C) SI
    - D) DI

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | 20 address lines -> 1 MB |
| 2 | B | 6-byte FIFO prefetch queue |
| 3 | D | Only BX/BP/SI/DI hold EAs |
| 4 | B | BX-based memory access defaults to DS |
| 5 | C | BP pairs with SS |
| 6 | B | Strings: source DS:SI, destination ES:DI |
| 7 | B | DF=1 -> auto-decrement |
| 8 | B | 9 flags used |
| 9 | B | AF = nibble carry (bit 3 to 4) |
| 10 | B | Queue overlap = pipelining |
| 11 | B | 8-bit port written in the instruction |
| 12 | C | DX holds 16-bit port addresses |
| 13 | A | 10000H + 1234H = 11234H |
| 14 | B | External 33% duty-cycle clock |
| 15 | B | CX is the LOOP counter |

---

### 11.2 Short-answer questions

**Q1. List the four groups of 8086 registers with their members.**

**Answer:** General: AX, BX, CX, DX (16-bit; splittable into AH/AL etc.). Pointer: SP, BP. Index: SI, DI. Segment: CS, DS, SS, ES - plus IP and the flag register, giving the six-group classification.

---

**Q2. Why is BX special among general registers?**

**Answer:** It is the only general-purpose register whose contents can be used for addressing memory (base addressing); memory references using BX default to DS.

---

**Q3. Compute the physical address for 89AB:F012.**

**Answer:** PA = 89AB0H + 0F012H = 98AC2H (segment x 10H + offset).

---

**Q4. What is the instruction queue and why does it speed execution?**

**Answer:** A 6-byte FIFO in the BIU that prefetches instruction bytes ahead of time; because the BIU and EU work independently, fetching overlaps execution - this mechanism is pipelining.

---

**Q5. When is the overflow flag set?**

**Answer:** When a SIGNED result does not fit the destination: magnitude exceeds 7 bits for 8-bit signed operations or 15 bits for 16-bit signed operations.

---

**Q6. Differentiate direct and indirect port addressing.**

**Answer:** Direct: an 8-bit port address is written in the instruction itself (`IN AL,[09H]`); indirect: the 16-bit port address is held in DX (`OUT [DX],AX`), allowing access to 65,536 ports.

---

**Q7. How does DF control string direction?**

**Answer:** DF=0 processes strings from lowest to highest address (SI/DI auto-increment); DF=1 processes from highest to lowest (auto-decrement). Set/clear with STD/CLD.

---

**Q8. What is sign extension and when is it needed?**

**Answer:** Widening an 8-bit signed displacement to 16 bits by replicating its sign bit (A8H -> FFA8H); required before adding 8-bit displacements in based/indexed addressing and relative jumps.

---

### 11.3 Long-answer questions

**Q1. Explain the architecture of the 8086 with the BIU/EU division and the instruction queue.**

**Answer:** Draw the functional block diagram; describe the BIU (segment registers, IP, 20-bit adder, 6-byte queue, all bus operations) and EU (decoder, ALU, registers, flags); explain their independent operation and pipelining; add the segment-architecture rule (4 x 64 KB active in 1 MB).

---

**Q2. Explain the register organization of the 8086 with special functions.**

**Answer:** Give the six-group table, the AX/BX/CX/DX split halves, and the special-function table (Section 3.3): AX for I/O and MUL/DIV, BX for base addressing, CX for LOOP/SHIFT/ROTATE counts, DX for MUL/DIV data, SP/BP for stack, SI/DI for strings, IP for the next instruction.

---

**Q3. Explain the flag register of the 8086 with each flag's condition.**

**Answer:** Draw the bit layout (Section 3.4) and define all 9 flags (CF, PF, AF, ZF, SF, TF, IF, DF, OF) with set/clear conditions and the DF direction rule.

---

**Q4. Explain physical memory organization and PA calculation with examples.**

**Answer:** 1 MB via 20 lines; 16-bit registers force segment:offset form; PA = Seg x 10H + Offset; work 89AB:F012 = 98AC2H plus two drills; mention overlapping segments and (enrichment) even/odd banks with A0/BHE selection.

---

**Q5. Explain all 12 addressing modes of the 8086 with one example each.**

**Answer:** Follow Section 5: definition of addressing modes; Group I (register, immediate), Group II (direct, register indirect, based, indexed, based-index, string - with EA/BA/MA operation lines), Group III (direct/indirect ports), Group IV (relative with JZ 0AH), Group V (implied with CLC).

---

**Q6. For given instructions, identify the mode and compute the physical address.**

**Answer:** Use the Section 8.2 drill: state the mode, the EA, the default segment, and the PA; highlight the sign-extension and BP->SS cases.

---

**Q7. Write 8086 programs to (a) add two 16-bit numbers and (b) sum an array using LOOP.**

**Answer:** Section 6.4 programs with a line-by-line explanation (CX count, SI pointer, flags behavior of DEC/JNZ vs LOOP).

---

**Q8. Describe the processor-control instructions of the 8086.**

**Answer:** Section 6.3 table: flag manipulations (STC/CLC/CMC/STD/CLD/STI/CLI), NOP, HLT, WAIT (TEST pin), ESC (coprocessor handoff), LOCK (bus lock).

---

## 12. Glossary

| Term | Meaning |
|---|---|
| BIU | Bus Interface Unit: fetch/decode-free bus master with segment registers and queue |
| EU | Execution Unit: decoder, 16-bit ALU, GP/pointer/index registers, flags |
| Paragraph | 16-byte unit of memory; a segment register value = paragraph number |
| Effective address (EA) | 16-bit offset of an operand within its segment |
| Base address (BA) | Segment register contents x 10H |
| Physical address (PA) | 20-bit actual address: BA + EA |
| Even/odd banks | Two 512 KB banks selected by A0 and BHE for byte/word transfers |
| BHE | Bus High Enable: enables the odd bank (D8-D15) |
| Pipelining | Fetch overlapped with execution through the prefetch queue |
| PSW | Program status word = flag register |
| Sign extension | Copying an 8-bit value's sign bit into a 16-bit form |
| Coprocessor | Companion chip (e.g., 8087) receiving instructions via ESC |
| Mnemonic | Symbolic instruction name (MOV, ADD, JZ) |
| Offset | Distance of a location from its segment base |

---

## 13. Unit 2 checklist

- [ ] Recite the 8086 fact table (year, transistors, pins, clock, 1 MB).
- [ ] Explain BIU vs EU and the 6-byte queue/pipelining.
- [ ] Draw the register programming model (GP/pointer/index/segment/IP/flags).
- [ ] State each register's special function (AX, BX, CX, DX, SP, BP, SI, DI).
- [ ] Draw the flag bit layout and define all 9 flags.
- [ ] Compute PA = Seg x 10H + Offset for any segment:offset pair.
- [ ] Sign-extend 8-bit displacements correctly.
- [ ] Identify all 12 addressing modes for a given instruction.
- [ ] Compute EA and PA for every memory addressing mode (including BP -> SS).
- [ ] Explain string addressing with DS:SI, ES:DI, and DF direction.
- [ ] Distinguish direct vs indirect port addressing.
- [ ] Write the two sample programs (16-bit add; array sum with LOOP).

---

**Next chapter when you are ready:** Unit 3 - 80386 Microprocessor (8086 vs 80386 differences, features, architecture, register set, real-mode segmentation and address translation, real-mode instruction set, pin descriptions - including the "Imp 80386" important-questions file).
