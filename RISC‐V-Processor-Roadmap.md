# Single-Cycle RV32I Processor Roadmap

## Project Goal
Design a modular, synthesizable, board-independent RV32I single-cycle processor in Verilog. The processor will be verified through simulation, with FPGA-specific wrapper modules added in the future.

---

## Before RTL Implementation
Before any Verilog RTL is written, the team will reach a common understanding of the processor architecture.

### 1. RV32I ISA
* **Study:** Instruction formats (R, I, S, SB, U, UJ), instruction encoding, opcodes, `funct3`, `funct7`, register conventions (`x0`-`x31`), and immediate generation.
* > **Goal:** Be able to manually decode any RV32I instruction.

### 2. Final Single-Cycle Datapath
* **Understand:** The purpose, inputs, outputs, and data flow through every block in the final single-cycle datapath.
* > **Goal:** Every team member should be able to trace `ADD`, `LW`, `SW`, `BEQ`, and `JAL` through the datapath.

### 3. Control Logic
* **Understand:** `RegWrite`, `ALUSrc`, `MemRead`, `MemWrite`, `MemToReg`, `Branch`, `Jump`, `ALUOp`.
* > **Goal:** Create a complete control signal table for all implemented instructions.

### 4. Module Interfaces
* **Define for every module:** Inputs, Outputs, Bit widths, Clock/Reset behavior.
* **Modules:** PC, Instruction Memory, Register File, Immediate Generator, ALU, ALU Control, Control Unit, Data Memory.
* > **Goal:** Every module can be developed independently and integrated without interface mismatches.

### 5. Architecture Freeze
* **Finalize:** Coding conventions, team responsibilities, repository structure, module interfaces, instruction set scope, and final datapath.
* > **Goal:** Freeze the architecture before implementation begins.

---

## Reference Diagrams

### Target Datapath
*
<img width="1005" height="722" alt="RV32I Single-Cycle Processor Datapath" src="https://github.com/user-attachments/assets/2591f454-2e3d-42e4-9229-ef5ae34a9a7a" />


### RV32I Instruction Set Reference
*
<img width="851" height="740" alt="RV32I ISA Reference" src="https://github.com/user-attachments/assets/d0b79b61-1d27-45ea-8b60-303b587c75db" />


---

## Coding Conventions
For the naming conventions for registers, refer to **Chapter 2 of The RISC-V Instruction Set Manual (page 16)**.

---

## Instruction Implementation Plan
We will progressively implement the RV32I Base Integer ISA. The project targets 37 core computational instructions (excluding `FENCE`/`FENCE.I` initially). Floating-point, multiplication/division (M extension), and compressed (C extension) instructions are not included.

* **Milestone 1:** * Arithmetic: `ADD`, `SUB`, `ADDI`
    * Memory: `LW`, `SW`
    * Branch: `BEQ`
    * Jump: `JAL`
* **Milestone 2:** * Remaining ALU: `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU`
    * Immediate: `ANDI`, `ORI`, `XORI`, `SLLI`, `SRLI`, `SRAI`, `SLTI`, `SLTIU`
* **Milestone 3:** * Remaining Memory: `LB`, `LH`, `LBU`, `LHU`, `SB`, `SH`
* **Milestone 4:** * Remaining Control Flow: `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `JALR`
* **Milestone 5:** * Upper Immediate: `LUI`, `AUIPC`

### Final Target
* [x] 37 RV32I base instructions
* [ ] No Floating Point (F/D extensions)
* [ ] No Multiplication/Division (M extension)
* [ ] No Compressed Instructions (C extension)

---

## Team Work Division

### Kishora – Instruction Fetch Unit (IF)
* **Modules:**
    * Program Counter (PC)
    * PC + 4 Adder
    * Next PC Logic / PC MUX
    * Instruction Memory
* **Responsibilities:**
    * Fetch instructions.
    * Sequential PC updates (PC + 4).
    * Branch/Jump PC selection.
    * Instruction memory initialization (`$readmemh`).

### Vaishnavi – Execute Unit (EX)
* **Modules:**
    * Register File
    * ALU
    * ALU Control
* **Responsibilities:**
    * Register read/write.
    * Arithmetic and logical operations.
    * ALU operation decoding.

### Shaswath – Decode & Control Unit (ID)
* **Modules:**
    * Main Control Unit
    * Immediate Generator
    * Branch Logic
    * Jump Logic
* **Responsibilities:**
    * Decode instructions.
    * Generate control signals.
    * Generate immediates.
    * Branch and jump decision logic.

### Namaswi – Memory & Writeback Unit (MEM/WB)
* **Modules:**
    * Data Memory
    * Load/Store Logic
    * Writeback (MemToReg MUX)
    * Load Data Extension (Sign/Zero Extension, if implemented separately)
* **Responsibilities:**
    * Memory read/write operations.
    * Support byte/halfword/word loads and stores.
    * Select the correct value to write back into the register file.

---

## Shared Responsibilities
* Integration of all modules into `cpu_top.v`
* Processor-level debugging
* Unit testing of assigned modules
* Integration testing
* Documentation and GitHub Wiki

---

## Timeline
*Learn Verilog fundamentals and have an overview of the entire datapath of a single cycle processor by 7/7/26.
